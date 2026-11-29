# Phishing URL Investigation

**LetsDefend SOC141 · Event 86 · High severity · True Positive**

I investigated a proxy alert for an outbound request to a suspected phishing URL. I correlated firewall and proxy records, checked the URL's reputation, used endpoint inventory to identify the source host, and contained that host in the lab. I submitted a **True Positive** verdict and confirmed that the alert appeared under Closed Alerts.

## Alert triage

The alert recorded an HTTP request to `mogagrocol[.]ru` from `EmilyComp` (`172.16.17.49`). The alert's **Device Action** field showed **Allowed**. Its User-Agent reported Chrome 79 and Windows NT 6.1, while the endpoint inventory listed Windows 10. I treated the header as client-reported metadata. The alert username matched the email identifier in the URL query string. Endpoint inventory listed a different primary user, so the person who initiated the request remained unknown.

![Expanded alert showing Event 86, the source host, and the Allowed device action](evidence/01-alert.png)

## Timeline and log correlation

I matched the source and destination IPs and ports across the firewall and proxy records. The flow was `172.16.17.49:55662` to `91.189.114.8:80`.

| Source | Time shown on March 22, 2021 | Evidence |
| --- | --- | --- |
| SOC Monitoring | 21:23:12 UTC+03:00 | High-severity SOC141 alert. Device Action was Allowed. This timestamp converts to 14:23:12 EDT. |
| Firewall | 14:23:16 | Matching flow. The expanded record did not show an allow or deny field. |
| Proxy | 14:23:54 | Matching flow and request URL, including the path and email query parameter. The expanded record did not show an HTTP response code. |

The Log Management rows did not display a timezone. I used the matching network fields and the close timestamps after converting the alert time to EDT to correlate the records. A domain search returned one matching proxy event in the available results, from the same source IP.

![Firewall and proxy records with matching IP addresses and ports highlighted](evidence/02-log-correlation.png)

## Delivery and endpoint checks

I searched Email Security for the address in the request URL. The only result was from April 26, 2021, after the March 22 alert. EmilyComp's available browser history showed December 2020 entries, so it could not corroborate the March request. The delivery channel and the person who initiated the request remained unverified.

![Recipient search returning an April 26 email after the March 22 alert](evidence/03-email-search.png)

## URL reputation

VirusTotal showed **11 of 93 vendors** flagged the root URL, including several phishing classifications. The recent report showed `195.24.68.4`, while the historical proxy event recorded the specific path at `91.189.114.8`. I used the report as supporting reputation evidence for the domain. The recent scan's HTTP 200 applied to the root URL at scan time. The 2021 request's response remained unknown.

![VirusTotal root URL report highlighting 11 of 93 detections and the IP shown in the report](evidence/04-reputation.png)

## Containment and disposition

I enabled containment for `EmilyComp` in LetsDefend Endpoint Security and verified **Host Contained**. I recorded the observed request URL and destination IP as case artifacts and documented the available evidence in the analyst note.

![Endpoint Security confirming EmilyComp was contained](evidence/05-containment.png)

I submitted **True Positive** because the alert identified an allowed request to a domain with phishing reputation evidence. The lab evidence established the request and the recorded device action. Page rendering, credential submission, and account compromise remained unverified.

![True Positive selected in the review screen](evidence/06-verdict.png)

![SOC141 Event 86 listed under Closed Alerts](evidence/07-closure.png)

## What I would check next

With additional telemetry, I would look for the HTTP response and any follow-up requests, review sign-in and session activity for the account identified in the alert, and check endpoint process or download events around the request time. Those checks would help determine whether the alert reflected exposure alone or a broader incident.

[Original LetsDefend exercise](https://app.letsdefend.io/alerts/phishing-url-detected-86)
