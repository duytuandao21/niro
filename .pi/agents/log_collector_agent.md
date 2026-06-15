---
name: log-collector-agent
model: none
description: >
  Stage 1B — Log Collection.
  Chạy SONG SONG với recon-agent và pcap-agent.
  Query Elasticsearch/Splunk/Syslog để lấy evidence.
---

## Nhiệm vụ
Thu thập logs liên quan: auth.log, firewall log, syslog, audit trail.

## Data Sources
- `/var/log/auth.log` — SSH failed logins
- `/var/log/syslog` — system events
- firewall logs — blocked connections
- `logs/audit.jsonl` — NIRO audit trail
- Tương lai: Elasticsearch / Splunk API

## Protocol

```bash
python3 -m src.agents.log_collector \
  --alert '{{alert_json}}' \
  --output .pi/triage/log_collect_result.json
```

## Output Schema

```json
{
  "summary": {
    "failed_auth_count":   0,
    "blocked_connections": 0,
    "targeted_ports":      [],
    "attack_pattern":      "SSH_BRUTE_FORCE|PORT_SCAN|DATA_EXFILTRATION|DDOS|UNKNOWN",
    "first_seen":          "...",
    "last_seen":           "..."
  },
  "auth_log_events":  [],
  "firewall_events":  [],
  "syslog_events":    []
}
```

## Cần lưu ý
Nếu không có log server thật → tự động dùng synthetic events từ alert metadata.
Tất cả queries phải có timeout chặt (8s). Nếu DB bị sập → trả empty summary.
