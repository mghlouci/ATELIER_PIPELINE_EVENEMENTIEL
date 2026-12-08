# 📜 Contrat d'interface — v1

> Source de vérité partagée par l'API, le worker, la plateforme et la CI.
> Toute modification ultérieure passe par une PR relue par les rôles concernés.
>
> Validé par : API ☐ · Worker ☐ · Plateforme ☐ · CI & Ops ☐

## Ressources AWS (Floci)

| Élément | Valeur |
|---|---|
| Endpoint (dans le réseau Docker) | `http://floci:4566` |
| Région | `us-east-1` |
| Bucket S3 | `uploads` |
| Queue SQS | `jobs` |
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount=3` (RedrivePolicy sur `jobs`) |
| Table DynamoDB | `results`, clé de partition `job_id` (type `S`), `PAY_PER_REQUEST` |
| Clé S3 d'un fichier | `<job_id>/<filename>` (`filename` passé par `secure_filename`, `fichier` par défaut) |

Ressources créées par `infra/init/init-aws.sh` (idempotent), rôle Plateforme.

## Message SQS (JSON, publié par l'API)

```json
{
  "job_id": "3f2b8c1e-5d4a-4e6b-9a7c-1b2d3e4f5a6b",
  "bucket": "uploads",
  "key": "3f2b8c1e-5d4a-4e6b-9a7c-1b2d3e4f5a6b/rapport.txt",
  "submitted_at": "2026-12-08T14:03:12.123456+00:00"
}
```

| Champ | Type | Description |
|---|---|---|
| `job_id` | string | UUID v4 généré par l'API |
| `bucket` | string | bucket S3 du fichier |
| `key` | string | clé S3 du fichier ; le worker en déduit `filename` (après le `/`) |
| `submitted_at` | string | date ISO 8601 UTC du dépôt |

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API | clé de partition |
| `status` | S | API puis worker | valeurs possibles : `PENDING` (API), `DONE` ou `FAILED` (worker) |
| `filename` | S | API puis worker | nom du fichier déposé |
| `submitted_at` | S | API | ISO 8601 UTC |
| `processed_at` | S | worker | ISO 8601 UTC, si `DONE` ou `FAILED` |
| `lines` | N | worker | nombre de lignes (`str.splitlines`), si `DONE` |
| `words` | N | worker | nombre de mots (`str.split`), si `DONE` |
| `bytes` | N | worker | taille en octets, si `DONE` |
| `sha256` | S | worker | empreinte hexadécimale (64 caractères), si `DONE` |
| `error` | S | worker | message d'erreur, si `FAILED` (contient « introuvable » si fichier absent) |

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | `multipart/form-data`, champ `file` (10 Mo max) | `202 {"job_id": "<uuid>"}` · `400 {"error": ...}` si `file` absent · `413` si > 10 Mo |
| `GET /status/<job_id>` | — | `200` item DynamoDB en JSON (nombres en entiers) · `404 {"error": ...}` si inconnu |
| `GET /healthz` | — | `200 {"status": "ok", "version": "<APP_VERSION>"}` si Floci joignable · `503 {"status": "error"}` sinon |
| `GET /metrics` | — | `200`, format texte Prometheus |

Ordre d'écriture de `POST /upload` : **S3 → DynamoDB `PENDING` → SQS**, puis `202`.

## Gestion des erreurs du worker

| Cas | Décision |
|---|---|
| Succès | item `DONE` + statistiques, `delete_message`, `jobs_processed_total` +1 |
| Fichier S3 absent (`NoSuchKey`) | erreur définitive : item `FAILED` avec `error`, `delete_message`, `jobs_failed_total` +1 |
| Message illisible (JSON invalide, autre exception) | erreur passagère : `change_message_visibility(VisibilityTimeout=0)`, `jobs_failed_total` +1 ; après 3 réceptions, SQS le déplace dans `jobs-dlq` |

Le worker ne plante **jamais** à cause d'un message. Sur `SIGTERM`, il termine le message en cours puis s'arrête (< 15 s).

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | `8000` (`/metrics`) | `uploads_total` (Counter), `http_requests_total{route,code}` (Counter), `upload_bytes` (Histogram, de 100 o à 10 Mo) |
| Worker | `9100` (`/metrics`) | `jobs_processed_total` (Counter), `jobs_failed_total` (Counter), `job_processing_seconds` (Histogram) |

Jobs Prometheus : `api` et `worker` (compose : `api:8000`, `worker:9100` ; Swarm : `tasks.api`, `tasks.worker`).

## Configuration commune

| Variable | Défaut |
|---|---|
| `AWS_ENDPOINT_URL` | `http://floci:4566` |
| `AWS_DEFAULT_REGION` | `us-east-1` |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | `test` / `test` (compose uniquement) |
| `BUCKET_NAME` | `uploads` |
| `QUEUE_NAME` | `jobs` (la DLQ s'appelle `${QUEUE_NAME}-dlq`) |
| `TABLE_NAME` | `results` |
| `METRICS_PORT` (worker) | `9100` |
| `SECRETS_DIR` | `/run/secrets` |
| `APP_VERSION` (API, build arg) | `${TAG:-1.0.0}` |

**Secrets** : Docker secrets `aws_access_key_id` et `aws_secret_access_key` (Swarm uniquement),
consommés par `init`, `api` et `worker`, lus dans `/run/secrets/<nom>`. S'ils sont absents
(mode compose), repli sur les variables d'environnement `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`.
