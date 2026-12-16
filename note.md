# Genesys Cloud Trunk Monitoring: SPL Queries

**Environment:** Splunk `index=telecom`, data from Genesys Cloud through Amazon EventBridge  
**Prepared:** 16 Dec 2026

## Before you start

- **Environment:** The queries use production (`Environment="Genesys-bcbsmprd"`). For QA or DEV, change it to `Genesys-bcbsmqa` or `Genesys-bcbsmdev`.
- **Dates:** Dates are hardcoded so they're easy to edit, e.g. `earliest="12/16/2026:00:00:00" latest="12/17/2026:00:00:00"`. They follow your Splunk user time zone.
- **Filter:** Events are filtered on `detail-type`, which holds the topic name with literal `{id}` placeholders.
- **Field check:** Field paths under `detail.eventBody` come from Genesys examples. Before going live, run `index=telecom detail-type="v2.telephony.providers.edges.trunks.{id}.metrics" | head 1` and confirm them.

## EventBridge topics needed

| Topic | Priority | Used by |
|---|---|---|
| `v2.telephony.providers.edges.trunks.{id}.metrics` | Required | Report 1, 2, 3, 4, 5, 6 |
| `v2.telephony.providers.edges.trunks.{id}` | Recommended | Report 8 |
| `v2.detail.events.conversation.{id}.customer.start` | Required for report 7 | Report 7 |
| Genesys Cloud Add-on for Splunk – Conversations Details input (not EventBridge) | Required for MOS in report 7 | Report 7 |
| `v2.telephony.providers.edges.{id}` | Optional | Edge health (not used by these reports) |

## Lookup files (create once)

**`genesys_trunks.csv`**: trunk ID to trunk name and channel capacity. Add one row per trunk ID, because one trunk has a separate ID per Edge.

```csv
trunkId,trunkName,capacity
0a1b2c3d-1111-2222-3333-444455556666,BYOC-Carrier-Primary,30
```

**`did_trunk.csv`**: DID (digits only, without `tel:` or `+`) to trunk name. Used by report 7.

```csv
did,trunkName
13135550100,BYOC-Carrier-Primary
```

*(Example rows only. Replace them with real values from Genesys Admin > Telephony > Trunks.)*

## Summary

| # | Report | Type | Schedule | Alert condition |
|---|---|---|---|---|
| 1 | Live calls per trunk | Real-time snapshot | Dashboard panel, refresh every 1 min | — |
| 2 | Trunk usage trend for the day | Report | Dashboard panel / daily report; dates are easy to edit in the query | — |
| 3 | Daily peak and capacity use | Report (capacity planning) | Weekly scheduled report (email / PDF) | Review trunks with peak use above 80% |
| 4 | Capacity alert | Alert | Scheduled alert every 5 min; throttle 30 min per trunk | Utilisation > 80% of capacity |
| 5 | QoS mismatches per trunk | Report / alert | Daily report or hourly check | qos.mismatchCount > 0 |
| 6 | Silent trunk alert | Alert | Alert every 15 min, business hours only (cron */15 9-18 * * 1-5) | 0 calls in last 60 min on a trunk that should be busy |
| 7 | Exact call counts and call quality per trunk | Report | Daily / weekly scheduled report | Poor call % > 5% |
| 8 | Trunk down alert (recommended addition) | Alert | Alert every 5 min | connected = false OR inService = false OR state ≠ active |

## 1. Live calls per trunk

**What it shows:** Shows how many inbound and outbound calls are on each trunk right now, and how full each trunk is against its channel capacity.  
**Used by:** NOC / Telephony team; supervisors during incidents  
**Topic:** v2.telephony.providers.edges.trunks.{id}.metrics  
**Schedule:** Dashboard panel, refresh every 1 min  
**Output:** Table / single-value tiles per trunk  
**Note:** Snapshot only: Genesys sends current concurrent calls, not a running total.

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.telephony.providers.edges.trunks.{id}.metrics" earliest=-15m
| spath output=trunkId  path=detail.eventBody.trunk.id
| spath output=inbound  path=detail.eventBody.calls.inboundCallCount
| spath output=outbound path=detail.eventBody.calls.outboundCallCount
| dedup trunkId sortby -_time
| lookup genesys_trunks.csv trunkId OUTPUT trunkName capacity
| eval trunkName=coalesce(trunkName,trunkId)
| stats sum(inbound) AS inbound sum(outbound) AS outbound max(capacity) AS capacity BY trunkName
| eval total=inbound+outbound, util_pct=round(total/capacity*100,1)
| table trunkName inbound outbound total capacity util_pct
```

## 2. Trunk usage trend for the day

**What it shows:** Plots concurrent calls per trunk in 5-minute steps across the day, so busy periods and unusual drops stand out.  
**Used by:** Telephony team, operations managers  
**Topic:** v2.telephony.providers.edges.trunks.{id}.metrics  
**Schedule:** Dashboard panel / daily report; dates are easy to edit in the query  
**Output:** Line chart, one line per trunk  
**Note:** If a 5-minute step has no event, the last value is carried forward (filldown).

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.telephony.providers.edges.trunks.{id}.metrics" earliest="12/16/2026:00:00:00" latest="12/17/2026:00:00:00"
| spath output=trunkId  path=detail.eventBody.trunk.id
| spath output=inbound  path=detail.eventBody.calls.inboundCallCount
| spath output=outbound path=detail.eventBody.calls.outboundCallCount
| eval total=inbound+outbound
| lookup genesys_trunks.csv trunkId OUTPUT trunkName
| eval trunkName=coalesce(trunkName,trunkId)
| bin _time span=5m
| stats latest(total) AS total BY _time trunkId trunkName
| stats sum(total) AS calls BY _time trunkName
| xyseries _time trunkName calls
| filldown
```

## 3. Daily peak and capacity use

**What it shows:** Gives the highest number of concurrent calls per trunk for each day, the time of that peak, and the % of capacity used. Run for a week or month to plan channel purchases.  
**Used by:** Telephony / capacity planning, carrier management  
**Topic:** v2.telephony.providers.edges.trunks.{id}.metrics  
**Schedule:** Weekly scheduled report (email / PDF)  
**Output:** Table + column chart of peak utilisation  
**Alert condition:** Review trunks with peak use above 80%  
**Note:** Peaks are measured at 5-minute resolution, so a very short spike can be missed.

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.telephony.providers.edges.trunks.{id}.metrics" earliest="12/10/2026:00:00:00" latest="12/17/2026:00:00:00"
| spath output=trunkId  path=detail.eventBody.trunk.id
| spath output=inbound  path=detail.eventBody.calls.inboundCallCount
| spath output=outbound path=detail.eventBody.calls.outboundCallCount
| eval total=inbound+outbound
| lookup genesys_trunks.csv trunkId OUTPUT trunkName capacity
| eval trunkName=coalesce(trunkName,trunkId)
| bin _time span=5m
| stats latest(total) AS total max(capacity) AS capacity BY _time trunkId trunkName
| stats sum(total) AS calls max(capacity) AS capacity BY _time trunkName
| eval day=strftime(_time,"%d-%m-%Y"), peak_time=strftime(_time,"%H:%M")
| sort 0 - calls
| dedup day trunkName
| eval peak_util_pct=round(calls/capacity*100,1)
| table day trunkName calls peak_time capacity peak_util_pct
| sort day trunkName
```

## 4. Capacity alert

**What it shows:** Warns when a trunk is close to full, before callers start getting busy tones or failed calls.  
**Used by:** NOC / on-call telephony engineer  
**Topic:** v2.telephony.providers.edges.trunks.{id}.metrics  
**Schedule:** Scheduled alert every 5 min; throttle 30 min per trunk  
**Output:** Email / Teams / ServiceNow alert  
**Alert condition:** Utilisation > 80% of capacity  
**Note:** Threshold is a starting point; agree with the client.

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.telephony.providers.edges.trunks.{id}.metrics" earliest=-15m
| spath output=trunkId  path=detail.eventBody.trunk.id
| spath output=inbound  path=detail.eventBody.calls.inboundCallCount
| spath output=outbound path=detail.eventBody.calls.outboundCallCount
| eval total=inbound+outbound
| dedup trunkId sortby -_time
| lookup genesys_trunks.csv trunkId OUTPUT trunkName capacity
| stats sum(total) AS calls max(capacity) AS capacity BY trunkName
| eval util_pct=round(calls/capacity*100,1)
| where util_pct>80
```

**Alert setup:** Save As > Alert, run on cron `*/5 * * * *`, trigger when the number of results is greater than 0, and throttle for 30 minutes per `trunkName`.

## 5. QoS mismatches per trunk

**What it shows:** Lists trunks with QoS (network marking) mismatches over the last 24 hours, which can explain poor audio on calls.  
**Used by:** Network / telephony team  
**Topic:** v2.telephony.providers.edges.trunks.{id}.metrics  
**Schedule:** Daily report or hourly check  
**Output:** Table  
**Alert condition:** qos.mismatchCount > 0  
**Note:** 24-hour sliding window. Genesys has removed QoS for BYOC trunks, so this may be empty for BYOC.

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.telephony.providers.edges.trunks.{id}.metrics" earliest=-30m
| spath output=trunkId path=detail.eventBody.trunk.id
| spath output=qos     path=detail.eventBody.qos.mismatchCount
| dedup trunkId sortby -_time
| lookup genesys_trunks.csv trunkId OUTPUT trunkName
| eval trunkName=coalesce(trunkName,trunkId)
| where tonumber(qos)>0
| table _time trunkName trunkId qos
```

## 6. Silent trunk alert

**What it shows:** Flags a trunk with zero calls for 60 minutes during business hours, which usually points to a carrier, routing or trunk problem.  
**Used by:** NOC / on-call telephony engineer  
**Topic:** v2.telephony.providers.edges.trunks.{id}.metrics  
**Schedule:** Alert every 15 min, business hours only (cron */15 9-18 * * 1-5)  
**Output:** Email / Teams / ServiceNow alert  
**Alert condition:** 0 calls in last 60 min on a trunk that should be busy  
**Note:** Uses the trunk lookup as the master list, so a trunk that sends no events at all is still caught.

```spl
| inputlookup genesys_trunks.csv
| fields trunkName
| dedup trunkName
| join type=left trunkName
    [ search index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.telephony.providers.edges.trunks.{id}.metrics" earliest=-60m
      | spath output=trunkId  path=detail.eventBody.trunk.id
      | spath output=inbound  path=detail.eventBody.calls.inboundCallCount
      | spath output=outbound path=detail.eventBody.calls.outboundCallCount
      | eval total=inbound+outbound
      | lookup genesys_trunks.csv trunkId OUTPUT trunkName
      | stats max(total) AS max_calls BY trunkName ]
| fillnull value=0 max_calls
| where max_calls=0
```

**Alert setup:** Run on cron `*/15 9-18 * * 1-5`, trigger when the number of results is greater than 0, and throttle for 60 minutes per `trunkName`.

## 7. Exact call counts and call quality per trunk

**What it shows:** Gives the exact number of calls per trunk (not snapshots) and the average audio quality (MOS), with the count of poor calls (MOS < 3.5).  
**Used by:** Telephony team, carrier reviews, management  
**Topic:** v2.detail.events.conversation.{id}.customer.start  (call counts) + Genesys Cloud Add-on: Conversations Details input  (MOS)  
**Schedule:** Daily / weekly scheduled report  
**Output:** Table + bar chart (calls and avg MOS per trunk)  
**Alert condition:** Poor call % > 5%  
**Note:** Calls are mapped to trunks through a DID-to-trunk lookup. Call quality (MOS) is not available on EventBridge; it needs the API (Genesys Cloud Add-on).

**7A. Exact call count per trunk (EventBridge)**

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.detail.events.conversation.{id}.customer.start" earliest="12/16/2026:00:00:00" latest="12/17/2026:00:00:00"
| spath output=cid   path=detail.eventBody.conversationId
| spath output=dnis  path=detail.eventBody.dnis
| spath output=mtype path=detail.eventBody.mediaType
| where lower(mtype)="voice"
| eval did=replace(dnis,"^tel:\+?","")
| lookup did_trunk.csv did OUTPUT trunkName
| stats dc(cid) AS calls BY trunkName
| sort - calls
```

**7B. Call quality (MOS) per trunk (Genesys Cloud Add-on).** Replace `<addon_index>` with the index your add-on writes to.

```spl
index=<addon_index> sourcetype="genesyscloud:analytics:conversations:details" earliest="12/16/2026:00:00:00" latest="12/17/2026:00:00:00"
| dedup conversationId sortby -_time
| eval mos=tonumber(mediaStatsMinConversationMos)
| where isnotnull(mos)
| eval did=replace(mvindex(mvdedup('participants{}.sessions{}.dnis'),0),"^tel:\+?","")
| lookup did_trunk.csv did OUTPUT trunkName
| stats dc(conversationId) AS calls avg(mos) AS avg_mos count(eval(mos<3.5)) AS poor_calls BY trunkName
| eval avg_mos=round(avg_mos,2), poor_pct=round(poor_calls/calls*100,1)
```

## 8. Trunk down alert (recommended addition)

**What it shows:** Alerts when a trunk goes disconnected, out of service or inactive.  
**Used by:** NOC / on-call telephony engineer  
**Topic:** v2.telephony.providers.edges.trunks.{id}  
**Schedule:** Alert every 5 min  
**Output:** Email / Teams / ServiceNow alert  
**Alert condition:** connected = false OR inService = false OR state ≠ active  
**Note:** Event is sent when the trunk changes, so the alert reacts to status changes.

```spl
index=telecom Environment="Genesys-bcbsmprd" detail-type="v2.telephony.providers.edges.trunks.{id}" earliest=-24h
| spath output=trunkId   path=detail.eventBody.id
| spath output=trunkName path=detail.eventBody.name
| spath output=state     path=detail.eventBody.state
| spath output=inService path=detail.eventBody.inService
| spath output=connected path=detail.eventBody.connectedStatus.connected
| dedup trunkId sortby -_time
| where connected="false" OR inService="false" OR state!="active"
| table _time trunkName trunkId state inService connected
```

**Alert setup:** Run on cron `*/5 * * * *`, trigger when the number of results is greater than 0, and throttle for 30 minutes per `trunkId`.
