# Teia Cosmos — System Architecture

```
TEIA COSMOS v1.0
├── LAYER 1: HONEYPOT SURFACE
│   ├── Conpot (industrial protocol emulation)
│   ├── Cowrie (SSH/Telnet interaction logging)
│   └── Custom decoy services (LGPD-compliant data traps)
├── LAYER 2: DETECTION
│   ├── Suricata (IDS/IPS ruleset)
│   └── Custom signature packs (Sara Shield signatures)
├── LAYER 3: FORENSIC ORCHESTRATION
│   ├── Sara Shield v5.1
│   │   ├── HMAC-SHA-256 integrity verification
│   │   ├── morse_webhook.py (forensic log ingestion)
│   │   ├── morse_detection.py (pattern analysis)
│   │   └── Patrulha mode (4-repo audit cycle)
│   └── forenselog.jsonl (append-only audit trail)
└── LAYER 4: COMPLIANCE & RESPONSE
    ├── LGPD data-handling module
    ├── Automated incident reports
    └── Extrajudicial notification generator
```

## Design Principles

1. **Defense in depth** — each layer fails independently without cascading
2. **Zero-trust logging** — every event cryptographically signed
3. **Brazilian-first** — calibrated to national threat patterns and LGPD
4. **Editorial, not neon** — dark chrome aesthetic, night-desk operational mood

## Related Repositories

- `brasil-soberano` — Sara Shield source, SARA.md persona definition
- `teia-cosmos-juridico` — legal docs, INPI filings, notifications
- `validador-cpf-brasileiro` — open-source CPF validation (MIT)
- `mapa-genetico-str` — private genetic forensics toolkit
