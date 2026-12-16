# Db2 LUW — DBA Handbook, Audio Course and HADR Laboratory

[Technical Portfolio](../../README.md) · Learning & practical engineering · December 2026

## Objective

Refresh established enterprise Db2 administration experience while consolidating production-oriented knowledge into a structured, practical learning resource. This is a technical refresher complementing the modern database migration and data-platform work in the portfolio.

## Deliverables

| Component | Completed work |
| --- | --- |
| English DBA handbook | 69 pages, 25 chapters; practical command explanations, production troubleshooting scenarios and references |
| Practical course | 22 hands-on exercises plus an introductory lab; documented motivation, hints, worked resolutions and acceptance criteria |
| Audio course | 25 MP3 chapters, approximately 2 hours 58 minutes, with transcripts, playlist and automated validation |
| HADR laboratory | Docker Compose definitions and guided manual primary/standby setup, backup/restore, log shipping, monitoring and planned takeover |

The handbook and audio course were prepared with AI assistance, then structured and reviewed as owner-controlled learning deliverables. The DB2 audiobook generation report recorded 316 automated checks passing; this is media/structure validation, not a Db2 runtime or independent educational quality certification.

## Technical coverage

- Instance and database administration, catalog and configuration
- Backup, restore, rollforward recovery, transaction logging and recovery planning
- HADR architecture, monitoring, planned role changes and incident response
- Locking, concurrency and SQL performance analysis
- Storage, memory, security and federation
- A local manual dual-instance HADR laboratory using Db2 LUW Community Edition 12.1.4.0, Docker Compose and Linux

~~~mermaid
flowchart LR
    A["Db2 PRIMARY"] -->|"HADR log shipping"| B["Db2 STANDBY"]
    A -. "Initial backup / restore" .-> B
    A --- V1[("Independent data volume")]
    B --- V2[("Independent data volume")]
~~~

The two instances share a host, not a failure-independent deployment. Lab documentation and procedures are prepared; actual runtime qualification was not established in the available evidence. Manual planned takeover is not automatic failover or disaster recovery validation.

## Availability and next steps

The handbook, audio and lab sources remain private. Any public excerpt or demonstration will require a content, licensing and technical review. A possible next step is to execute selected lab scenarios on the actual local environment and record the results.

[Return to Technical Portfolio](../../README.md)
