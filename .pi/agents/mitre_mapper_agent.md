---
name: mitre-mapper-agent
model: none
description: >
  Stage 2B — MITRE ATT&CK Mapping via NLP/Embedding Scoring.
  Chạy SONG SONG với ml-classifier-agent.
  Thuần Python, không cần LLM — cực nhanh (<100ms).
---

## Nhiệm vụ
Ánh xạ alert + Stage 1 data → MITRE ATT&CK techniques bằng cosine similarity.

## Phương pháp
1. Build 10-dim feature vector từ Stage 1 data (normalized)
2. Cosine similarity với 9 MITRE technique signatures có sẵn
3. Rank và trả top-5 matches
4. best_similarity ≥ 0.70 → is_known_technique = True

## Technique Signatures (9 entries)
- T1110.001       — Brute Force: Password Guessing
- T1110.001-TOR   — Brute Force via Tor
- T1595.001       — Active Scanning
- T1595.002       — Vulnerability Scanning
- T1041           — Exfiltration Over C2
- T1071.004       — DNS Tunneling (C2)
- T1498           — Network Denial of Service
- T1071.001       — Web Protocol C2 Beacon
- BENIGN          — False Positive / Backup traffic

## Protocol

```bash
python3 -m src.agents.mitre_mapper \
  --alert '{{alert_json}}' \
  --stage1-result .pi/triage/stage1_merged.json \
  --output .pi/triage/mitre_result.json
```

## Output Schema

```json
{
  "query_vector":        [0.7, 0.9, ...],
  "top_techniques":      [
    {"technique_id": "T1110.001", "name": "...", "tactic": "...", "similarity": 0.93}
  ],
  "best_technique":      "T1110.001",
  "best_technique_name": "Brute Force: Password Guessing",
  "best_tactic":         "Credential Access",
  "best_similarity":     0.93,
  "is_known_technique":  true,
  "technique_risk_score": 0.74
}
```

## Feature Vector (10 dimensions)
| Dim | Feature | Source |
|---|---|---|
| 0 | threat_score/100 | Recon |
| 1 | log1p(failed_auth)/log1p(100) | Logs |
| 2 | log1p(fw_blocks)/log1p(50) | Logs |
| 3 | log1p(pps)/log1p(500) | PCAP |
| 4 | bpp/1500 | PCAP |
| 5 | log1p(bytes_out/bytes_in)/log1p(100) | PCAP |
| 6 | payload_entropy/8 | PCAP |
| 7 | is_tor | Recon |
| 8 | anomaly_count/6 | PCAP |
| 9 | ml_confidence | Alert |
