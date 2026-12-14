# Collecte et ingestion de données — M1 IA & Data (Ynov 2026-2027)

Travaux pratiques réalisés par Baptiste Baudry.

## Contenu

| Dossier / fichier | Séance | Description |
|---|---|---|
| `livrables-S1/` | S1 | Livret complété, schémas draw.io des cas A (VéloCité), B (SoundWave) et C (ChargeNet) |
| `docs/S2.md` | S2 | Journal : installation Kafka 4.4 KRaft, topics, partitions, offsets, consumer groups, réponses Q01–Q10 |
| `examples/` | S2 | Producteur et consommateur Kafka de démonstration (`s2.demo`) |
| `docs/S3.md` | S3 | Journal : PostgreSQL, API, pipeline Kafka → PostgreSQL, panne et rejeu sans doublon, réponses Q01–Q10 |
| `novamarket/` | S3 | API HTTP, producteur API → Kafka, consommateur Kafka → PostgreSQL idempotent |
| `infra/` | S2–S3 | Ports, variables d'environnement, configuration Kafka, scripts SQL, démarrage PostgreSQL |

## Environnement
Réalisé sur macOS (arm64) — adaptations par rapport au livret Ubuntu/WSL2 détaillées dans `docs/S2.md` et `docs/S3.md`.
Kafka 4.4.0 (KRaft, sans Docker), PostgreSQL 18.7, Python 3.14, confluent-kafka 2.16.2, psycopg 3.3.10.

## Relancer
```bash
source infra/env.sh
"$K/kafka-server-start.sh" .runtime/kafka.properties   # T1
bash infra/pg-start.sh                                 # T2
source .venv/bin/activate && python -m novamarket.api  # T4
```
Le dossier `.runtime/` (données, mot de passe) et `.venv/` ne sont pas versionnés.
