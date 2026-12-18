# Junior Silva

**Senior Systems Analyst · Production Operations · SRE · Change Manager**
Curitiba, Brazil · [Resume](https://juniorze.github.io) · [LinkedIn](https://www.linkedin.com/in/jose-wilson-jr/)

I've spent the last 7 years in production support for critical systems in the financial and automotive sectors: incidents, monitoring, troubleshooting, war rooms, root cause analysis, and change management. Most of what I write here comes out of that work. If a task keeps landing on someone during a shift, I try to turn it into a script or a tool.

## What I'm building

### [Nagstamon fork for Nagios and Zabbix](https://github.com/juniorze/Nagstamon)

Nagstamon has been on my desktop through most of my years in operations. The original project, by Henri Wahl and contributors, supports a long list of monitoring servers; I only need Nagios and Zabbix, so I forked it, removed the rest, and started adding what I kept missing during incidents.

- Local alert history with timeline and search, plus shift, recurrence, response time, and availability reports (CSV, JSON, PDF)
- P1–P5 priority columns from your own rules, with time left to acknowledge and resolve
- Alert owner and shift handover notes
- Automatic downtime for selected WARNING alerts and for up to three maintenance windows (GMUD)
- Local scripts on alert transitions, a signed JSON webhook, Telegram notifications and commands
- Local MCP integration to query problems and request acknowledgements, downtime, and rechecks

Python and Qt, Windows 11 first, GPLv2. Dynatrace support (Problems API v2) is experimental. No installer yet; it runs from source and reuses existing Nagstamon profiles.

## Day to day

| Area | Tools |
| --- | --- |
| Monitoring | Nagios, Zabbix, Dynatrace, Elastic |
| Platforms | Linux, Windows, AWS, Rancher |
| Messaging and jobs | RabbitMQ, ActiveMQ, Jenkins, Rundeck |
| Data | PostgreSQL, Oracle, SQL Server |
| Automation | Python, Shell Script |
| Process | Incident and problem management, RCA, change management (GMUD, CAB), Jira |

## Results I can point to

- Recurring tickets cut from about 230 a month to 10–15 through root cause work.
- CDB closing process automated from roughly 3 hours to 20–30 minutes, with checkpoints, logging, failure recovery, and S3 integration.

## Contact

[LinkedIn](https://www.linkedin.com/in/jose-wilson-jr/) · [Email](mailto:junior.ze.jw@gmail.com)
