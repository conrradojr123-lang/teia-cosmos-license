# validador-cpf-brasileiro — Overview

Multi-language CPF validator for Brazil. Validates the 11-digit CPF with check digits (módulo 11), rejects known invalid patterns (000.000.000-00 etc.), and returns structured results.

## Languages

- **Python** — `validador.py`, CLI + library
- **JavaScript** — `validador.js`, browser + Node
- **Java** — `ValidadorCPF.java`
- **PHP** — `validador.php`

## Algorithm

1. Strip non-digits
2. Reject if length != 11 or all digits equal
3. Compute first check digit: sum of first 9 digits weighted 10..2, mod 11
4. Compute second check digit: sum of first 10 digits weighted 11..2, mod 11
5. Compare against digits 10 and 11

## Monetization models (proposed)

- Free core library (MIT)
- Paid SaaS API endpoint with rate limits
- White-label SDK for fintechs and govtech
- Enterprise on-premise deployment

See the validador-cpf-brasileiro repo for source.