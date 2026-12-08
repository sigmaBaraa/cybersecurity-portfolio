# Suricata Network Security Monitoring with Elastic Stack

> **[Open Full Technical Report (PDF)](./Suricata_Network_Security_Monitoring_Elastic_Stack.pdf)** *(Concise technical implementation report converted from original project slides)*

## Overview
Technical project report documenting the practical deployment of **Suricata** in Intrusion Detection System (IDS) mode on Ubuntu Server integrated with a containerized **Elastic Stack** (**Filebeat**, **Elasticsearch**, and **Kibana** running in Docker) by **Al-Baraa Ghurab**.

## Objectives
- Deploy Suricata in passive IDS mode for both live interface inspection (`eth0`) and reproducible offline `.pcap` analysis.
- Ship structured JSON event telemetry (`/var/log/suricata/eve.json`) into Elasticsearch through containerized Filebeat log collection.
- Surface alert severity, rule signatures, communicating IPs, protocol metadata, and time-series visualizations inside Kibana using KQL filters.

## Tools & Technologies
- `Ubuntu Server`, `Suricata` (IDS mode — `/etc/suricata/suricata.yaml`)
- `Docker` containers: `Filebeat`, `Elasticsearch`, `Kibana` (`filebeat-*` data view)
- Querying & Formats: `eve.json`, `fast.log`, `stats.log`, Kibana Query Language (`KQL`)

## Practical Pipeline Architecture
`Network Traffic / PCAP` &rarr; `Suricata (IDS Mode)` &rarr; `/var/log/suricata/eve.json` &rarr; `Filebeat (Docker)` &rarr; `Elasticsearch (Docker)` &rarr; `Kibana (Docker: filebeat-*, event_type : "alert")`

## Outcomes & Environment Note
- Validated end-to-end ingestion from live `eth0` captures (`-D` daemon mode) and offline PCAPs (`-r file.pcap -k none`) through `filebeat-*` into Kibana dashboards tracking `alert.signature`, `alert.category`, `alert.severity`, `src_ip`, and `dest_ip`.
- *Scope Notice:* The original external server and Docker environment are no longer online; this report preserves strictly the verified architecture, operational commands, and outcomes without synthetic metrics or illustrative screenshots.
