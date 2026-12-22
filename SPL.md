
```spl
index=telecom Environment="Genesys-bcbsmdev" detail-type="v2.operations.events.{id}" earliest=-24h
| spath output=entityEventId path=detail.eventBody.eventEntity.id
| spath output=bodyEventId path=detail.eventBody.id
| eval eventId=coalesce(entityEventId,bodyEventId,"NOT FOUND")
| stats count latest(_time) AS lastSeen latest(_raw) AS sample BY eventId
| convert ctime(lastSeen)
```
```spl
index=telecom Environment="Genesys-bcbsmdev" detail-type="v2.operations.events.{id}" earliest=-24h
| spath output=entityEventId path=detail.eventBody.eventEntity.id
| spath output=bodyEventId path=detail.eventBody.id
| spath output=eventName path=detail.eventBody.eventEntity.name
| spath output=entityName path=detail.eventBody.entityName
| spath output=entityId path=detail.eventBody.entityId
| spath output=conversationId path=detail.eventBody.conversationId
| eval eventId=coalesce(entityEventId,bodyEventId)
| search eventId IN ("AUDIOHOOK-0004","AUDIOHOOK-0005","AUDIOHOOK-0006","AUDIOHOOK-0008","AUDIOHOOK-0009","ARCHITECT-0002","INTEGRATION-0001","LIMIT-0001","LIMIT-0002","TELEPHONY-0005","TELEPHONY-0006","TELEPHONY-0007","TELEPHONY-0008","TELEPHONY-0009","TELEPHONY-0010")
| table _time eventId eventName entityName entityId conversationId
| sort - _time
```
```spl
index=telecom Environment="Genesys-bcbsmdev" detail-type="v2.operations.events.{id}" "AUDIOHOOK-0008" earliest=-24h
| spath output=eventId path=detail.eventBody.eventEntity.id
| spath output=eventName path=detail.eventBody.eventEntity.name
| spath output=description path=detail.eventBody.eventEntity.description
| spath output=entityName path=detail.eventBody.entityName
| spath output=conversationId path=detail.eventBody.conversationId
| where eventId="AUDIOHOOK-0008"
| eval entityName=coalesce(entityName,"unknown")
| stats count AS events latest(_time) AS lastSeen values(eventName) AS eventName values(description) AS description values(conversationId) AS conversationIds BY eventId entityName
| convert ctime(lastSeen)
```



# Genesys Cloud Operational Alerts: EventBridge Topic and SPL

**Environment:** Splunk `index=telecom`, data from Genesys Cloud through Amazon EventBridge  
**Prepared:** 22 Dec 2026  
**Status:** Written from Genesys documentation. Not yet run in Splunk.

## Answer

All 10 alerts have a matching Genesys operational event, and one EventBridge topic carries them all: `v2.operations.events.{id}`. Splunk separates them by event ID.

## Setup

1. In Genesys, open the Amazon EventBridge integration and add `v2.operations.events.{id}` under **Topic Filtering**, typed exactly like that. It sends every operational event for the organization.
2. In AWS, check that the EventBridge rule forwards this topic to Splunk. A rule that lists specific `detail-type` values needs this one added.
3. In Splunk, run the check below and confirm that events arrive and the field paths match.
4. Save each search as a scheduled alert with the settings in the summary table.

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.operations.events.{id}" earliest=-24h
| spath output=entityEventId path=detail.eventBody.eventEntity.id
| spath output=bodyEventId path=detail.eventBody.id
| eval eventId=coalesce(entityEventId,bodyEventId,"NOT FOUND")
| stats count latest(_time) AS lastSeen latest(_raw) AS sample BY eventId
| convert ctime(lastSeen)
```

If `eventId` shows `NOT FOUND`, the field paths differ from the Genesys examples. Correct them in all the searches before going live.

For QA or DEV, change `Environment` to `Genesys-bcbsmqa` or `Genesys-bcbsmdev`.

## Summary

Severity and schedule are suggestions to agree with your team.

| # | Alert | Event ID | Severity | Schedule | Trigger | Throttle |
|---|---|---|---|---|---|---|
| 1 | Audio Connector Failure | AUDIOHOOK-0008 | High | Every 5 min (`*/5 * * * *`) | Results > 0 | 60 min per `entityName` |
| 2 | Flow Instance Execution Error | ARCHITECT-0002 | High | Every 15 min (`*/15 * * * *`) | Results > 0 (5 or more errors per flow is already in the search) | 60 min per `flowId` |
| 3 | CSR Agent Assist AudioHook connection failure | AUDIOHOOK-0004 | High | Every 5 min (`*/5 * * * *`) | Results > 0 | 60 min per `entityName` |
| 4 | AudioHook connection throttled | AUDIOHOOK-0005 | Medium | Every 5 min (`*/5 * * * *`) | Results > 0 | 60 min per `entityName` |
| 5 | AudioHook protocol command timeout | AUDIOHOOK-0006 | Medium | Every 5 min (`*/5 * * * *`) | Results > 0 | 60 min per `entityName` |
| 6 | AudioHook protocol error | AUDIOHOOK-0009 | Medium | Every 5 min (`*/5 * * * *`) | Results > 0 | 60 min per `entityName` |
| 7 | Agent Assist AudioHook in error state | INTEGRATION-0001 | High | Every 5 min (`*/5 * * * *`) | Results > 0 | 60 min per `entityId` |
| 8 | Platform API rate limit 90% | LIMIT-0001 | Medium | Every 5 min (`*/5 * * * *`) | Results > 0 | 60 min per `entityName`, `entityId` |
| 9 | Counted limit 80% | LIMIT-0002 | Medium | Every 5 min (`*/5 * * * *`) | Results > 0 | None |
| 10 | Telephony WebRTC events | TELEPHONY-0005 to TELEPHONY-0010 | Medium | Every 15 min (`*/15 * * * *`) | Results > 0 (3 or more per entity per day is already in the search) | 24 h per `eventId`, `entityId` |

## Things to know

- **AudioHook counts are not failure counts.** Genesys sends these events when a problem first happens in a 1-hour window, then again in the next hour if it continues. Alert on the first event.
- **Late events are still caught.** Alerts 1 and 3 to 9 search by the time Splunk indexed the event, because Genesys can retry delivery for up to 4 days.
- **Known risk with ARCHITECT-0002.** One customer reported on the Genesys forum that this event did not reach EventBridge, and was told to open a case with Genesys Cloud Care. Test it by triggering a flow error in a non-production org.

## 1. Audio Connector Failure (AUDIOHOOK-0008)

The AudioHook server closed the connection because of an error on its side. Check that server's logs using the conversation ID. The event covers every AudioHook integration, so use `entityName` to see whether it is Audio Connector or Agent Assist.

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.operations.events.{id}" "AUDIOHOOK-0008" earliest=-4d _index_earliest=-5m@m _index_latest=@m
| spath output=eventId path=detail.eventBody.eventEntity.id
| spath output=eventName path=detail.eventBody.eventEntity.name
| spath output=description path=detail.eventBody.eventEntity.description
| spath output=entityId path=detail.eventBody.entityId
| spath output=entityName path=detail.eventBody.entityName
| spath output=conversationId path=detail.eventBody.conversationId
| where eventId="AUDIOHOOK-0008"
| eval entityName=coalesce(entityName,"unknown")
| stats count AS events latest(_time) AS lastSeen values(eventName) AS eventName values(description) AS description values(conversationId) AS conversationIds BY eventId entityName
| convert ctime(lastSeen)
```

## 2. Flow Instance Execution Error (ARCHITECT-0002)

A flow ended in an error. Genesys can send this for every failed call, so the search needs 5 errors per flow in 15 minutes. The 5 is a starting value to tune. Open the flow in Architect Replay to find the failing step.

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.operations.events.{id}" "ARCHITECT-0002" earliest=-15m@m latest=@m
| spath output=eventId path=detail.eventBody.eventEntity.id
| spath output=flowId path=detail.eventBody.parentEntity
| spath output=flowType path=detail.eventBody.entityType
| spath output=errorCode path=detail.eventBody.errorCode
| spath output=conversationId path=detail.eventBody.conversationId
| where eventId="ARCHITECT-0002"
| fillnull value="unknown" flowId flowType
| stats count AS errors dc(conversationId) AS conversations values(errorCode) AS errorCodes latest(_time) AS lastSeen BY flowId flowType
| where errors>=5
| convert ctime(lastSeen)
```

## 3. CSR Agent Assist AudioHook connection failure (AUDIOHOOK-0004)

The WebSocket connection to the AudioHook server failed.

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.operations.events.{id}" "AUDIOHOOK-0004" earliest=-4d _index_earliest=-5m@m _index_latest=@m
| spath output=eventId path=detail.eventBody.eventEntity.id
| spath output=eventName path=detail.eventBody.eventEntity.name
| spath output=description path=detail.eventBody.eventEntity.description
| spath output=entityId path=detail.eventBody.entityId
| spath output=entityName path=detail.eventBody.entityName
| spath output=conversationId path=detail.eventBody.conversationId
| where eventId="AUDIOHOOK-0004"
| eval entityName=coalesce(entityName,"unknown")
| stats count AS events latest(_time) AS lastSeen values(eventName) AS eventName values(description) AS description values(conversationId) AS conversationIds BY eventId entityName
| convert ctime(lastSeen)
```

## 4. AudioHook connection throttled (AUDIOHOOK-0005)

The WebSocket connection was throttled.

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.operations.events.{id}" "AUDIOHOOK-0005" earliest=-4d _index_earliest=-5m@m _index_latest=@m
| spath output=eventId path=detail.eventBody.eventEntity.id
| spath output=eventName path=detail.eventBody.eventEntity.name
| spath output=description path=detail.eventBody.eventEntity.description
| spath output=entityId path=detail.eventBody.entityId
| spath output=entityName path=detail.eventBody.entityName
| spath output=conversationId path=detail.eventBody.conversationId
| where eventId="AUDIOHOOK-0005"
| eval entityName=coalesce(entityName,"unknown")
| stats count AS events latest(_time) AS lastSeen values(eventName) AS eventName values(description) AS description values(conversationId) AS conversationIds BY eventId entityName
| convert ctime(lastSeen)
```

## 5. AudioHook protocol command timeout (AUDIOHOOK-0006)

An Open, Ping or Close command timed out.

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.operations.events.{id}" "AUDIOHOOK-0006" earliest=-4d _index_earliest=-5m@m _index_latest=@m
| spath output=eventId path=detail.eventBody.eventEntity.id
| spath output=eventName path=detail.eventBody.eventEntity.name
| spath output=description path=detail.eventBody.eventEntity.description
| spath output=entityId path=detail.eventBody.entityId
| spath output=entityName path=detail.eventBody.entityName
| spath output=conversationId path=detail.eventBody.conversationId
| where eventId="AUDIOHOOK-0006"
| eval entityName=coalesce(entityName,"unknown")
| stats count AS events latest(_time) AS lastSeen values(eventName) AS eventName values(description) AS description values(conversationId) AS conversationIds BY eventId entityName
| convert ctime(lastSeen)
```

## 6. AudioHook protocol error (AUDIOHOOK-0009)

The AudioHook server sent a bad message.

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.operations.events.{id}" "AUDIOHOOK-0009" earliest=-4d _index_earliest=-5m@m _index_latest=@m
| spath output=eventId path=detail.eventBody.eventEntity.id
| spath output=eventName path=detail.eventBody.eventEntity.name
| spath output=description path=detail.eventBody.eventEntity.description
| spath output=entityId path=detail.eventBody.entityId
| spath output=entityName path=detail.eventBody.entityName
| spath output=conversationId path=detail.eventBody.conversationId
| where eventId="AUDIOHOOK-0009"
| eval entityName=coalesce(entityName,"unknown")
| stats count AS events latest(_time) AS lastSeen values(eventName) AS eventName values(description) AS description values(conversationId) AS conversationIds BY eventId entityName
| convert ctime(lastSeen)
```

## 7. Agent Assist AudioHook in error state (INTEGRATION-0001)

The email gives no code; this one was matched on its wording. It fires for any integration. To limit it to Agent Assist, add `| search entityName="*<your integration name>*"` before the `stats` line. See the error text in Genesys under Admin > Integrations. Genesys marks this event's page as preview content, so confirm it arrives in your org.

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.operations.events.{id}" "INTEGRATION-0001" earliest=-4d _index_earliest=-5m@m _index_latest=@m
| spath output=eventId path=detail.eventBody.eventEntity.id
| spath output=eventName path=detail.eventBody.eventEntity.name
| spath output=description path=detail.eventBody.eventEntity.description
| spath output=entityId path=detail.eventBody.entityId
| spath output=entityName path=detail.eventBody.entityName
| where eventId="INTEGRATION-0001"
| eval entityName=coalesce(entityName,"unknown")
| stats count AS events latest(_time) AS lastSeen values(description) AS description BY eventId entityName entityId
| convert ctime(lastSeen)
```

## 8. Platform API rate limit 90% (LIMIT-0001)

API use passed 90% of a rate limit; `entityName` shows which one. The email's wording ("threshold configured for the organization") matches Genesys' newer custom-threshold event, LIMIT-0006. If your team set a custom threshold, create a second copy of this alert for LIMIT-0006.

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.operations.events.{id}" "LIMIT-0001" earliest=-4d _index_earliest=-5m@m _index_latest=@m
| spath output=eventId path=detail.eventBody.eventEntity.id
| spath output=eventName path=detail.eventBody.eventEntity.name
| spath output=description path=detail.eventBody.eventEntity.description
| spath output=entityId path=detail.eventBody.entityId
| spath output=entityName path=detail.eventBody.entityName
| spath output=currentValue path=detail.eventBody.currentValue
| where eventId="LIMIT-0001"
| fillnull value="unknown" entityName entityId
| stats count AS events latest(_time) AS lastSeen latest(currentValue) AS currentValue values(description) AS description BY eventId entityName entityId
| convert ctime(lastSeen)
```

## 9. Counted limit 80% (LIMIT-0002)

A counted limit passed 80%. Genesys sends this once and may not repeat it for 2 weeks, so do not throttle it. The email names `groups#team.members.max`; the search covers all counted limits. To limit it to that one, add `| search entityName="*team.members.max*"` before the `stats` line.

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.operations.events.{id}" "LIMIT-0002" earliest=-4d _index_earliest=-5m@m _index_latest=@m
| spath output=eventId path=detail.eventBody.eventEntity.id
| spath output=eventName path=detail.eventBody.eventEntity.name
| spath output=description path=detail.eventBody.eventEntity.description
| spath output=entityId path=detail.eventBody.entityId
| spath output=entityName path=detail.eventBody.entityName
| spath output=currentValue path=detail.eventBody.currentValue
| where eventId="LIMIT-0002"
| fillnull value="unknown" entityName entityId
| stats count AS events latest(_time) AS lastSeen latest(currentValue) AS currentValue values(description) AS description BY eventId entityName entityId
| convert ctime(lastSeen)
```

## 10. Telephony WebRTC events (TELEPHONY-0005 to TELEPHONY-0010)

Read as a range of six codes. If the email meant only "WebRTC Idle" and "Media Helper Required", keep just TELEPHONY-0010 and TELEPHONY-0009. Genesys suggests investigating Media Helper Required after 3 per user in a day; the same threshold is used here for the other five as a starting value.

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.operations.events.{id}" "TELEPHONY-00*" earliest=@d latest=now
| spath output=entityEventId path=detail.eventBody.eventEntity.id
| spath output=bodyEventId path=detail.eventBody.id
| spath output=entityId path=detail.eventBody.entityId
| eval eventId=coalesce(entityEventId,bodyEventId)
| where eventId IN ("TELEPHONY-0005","TELEPHONY-0006","TELEPHONY-0007","TELEPHONY-0008","TELEPHONY-0009","TELEPHONY-0010")
| fillnull value="unknown" entityId
| eval meaning=case(eventId="TELEPHONY-0005","ICE Negotiation Failed", eventId="TELEPHONY-0006","Dial Attempt Timeout", eventId="TELEPHONY-0007","Endpoint ICE Negotiation Failed", eventId="TELEPHONY-0008","WebRTC Remote Disconnect", eventId="TELEPHONY-0009","Media Helper Required", eventId="TELEPHONY-0010","WebRTC ICE Idle Detection")
| stats count AS events latest(_time) AS lastSeen BY eventId meaning entityId
| where events>=3
| convert ctime(lastSeen)
```

## Sources

- [Genesys operational event catalog](https://developer.genesys.cloud/platform/operational-event-catalog/)
- [EventBridge available topics](https://developer.genesys.cloud/notificationsalerts/notifications/available-topics)
- [Amazon EventBridge integration](https://developer.genesys.cloud/notificationsalerts/notifications/event-bridge)
- [Configure the EventBridge integration](https://help.genesys.cloud/228016)
- [Media Helper Required threshold](https://developer.genesys.cloud/platform/operational-event-catalog/telephony/telephony-0009)
- [LIMIT-0002 behaviour](https://developer.genesys.cloud/platform/operational-event-catalog/limit/limit-0002)
- [Forum report on ARCHITECT-0002](https://community.genesys.com/discussion/eventbridge-not-receiving-events-for-topic-v2operationseventsid)


