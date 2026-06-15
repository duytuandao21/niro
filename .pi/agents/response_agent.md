---
name: response-agent
model: none
description: >
  Stage 3A — Containment & Response.
  SEQUENTIAL — không chạy song song.
  CẦN HUMAN APPROVAL trước khi thực hiện destructive actions.
---

## Nhiệm vụ
Thực thi các bước ngăn chặn dựa trên kết quả Stage 2.

## ⚠️ Human-in-the-Loop

Trước khi block IP hoặc isolate host, hệ thống:
1. Ghi request → `logs/pending_approval.json`
2. Hiển thị thông tin action cho analyst
3. Chờ analyst ghi "approve" vào `logs/approval_response.txt`
4. Timeout 120s → KHÔNG thực hiện
5. `NIRO_AUTO_APPROVE=1` → bỏ qua (lab only)

```bash
# Analyst approve từ terminal khác:
echo "approve" > logs/approval_response.txt
echo "reject"  > logs/approval_response.txt
```

## Protocol

```bash
python3 -m src.agents.response_agent \
  --triage-result .pi/triage/triage_result.json \
  --stage2-result .pi/triage/stage2_merged.json \
  --alert '{{alert_json}}' \
  --output .pi/triage/response_result.json
```

## Actions

| Action | Approval Required | Điều kiện |
|---|---|---|
| create_incident_ticket | Không | severity HIGH/CRITICAL |
| notify_analyst | Không | luôn |
| block_ip_address | **CÓ** | HIGH/CRITICAL + safe_to_block |
| isolate_host | **CÓ** | CRITICAL + EXFIL/C2 |

## Safety Guards
- RFC-1918 IPs (192.168.x, 10.x, 172.16-31.x) → KHÔNG BAO GIỜ block
- Critical services (8.8.8.8, 1.1.1.1) → cần manual review
- Mọi action đều được log với SHA-256 hash

## Output Schema

```json
{
  "ticket_id":     "INC-20260611-DEMO-001",
  "actions_taken": ["created_ticket:INC-...", "notified_analyst", "blocked_ip:x.x.x.x"],
  "blocked_ips":   ["x.x.x.x"],
  "severity":      "CRITICAL"
}
```
