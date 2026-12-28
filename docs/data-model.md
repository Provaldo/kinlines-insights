# Data model (PostgreSQL)

The source of truth for every table is its Flyway migration in `backend/src/main/resources/db/migration/`; this page
explains them. Hibernate only checks that the entities match (`ddl-auto: validate`), it never changes the schema
(ADR-0004). D1's own tables (Kinlines `services/usage-api/migrations/`) are read, never changed; `installs`
(public keys) is not imported at all: the tool doesn't need it.

## Usage reports (F-001)
The original JSON is kept (`raw`) and also split into tables, so the insights are plain SQL with joins and
`GROUP BY` instead of JSON functions.

| Table | Key | Columns | Notes |
|---|---|---|---|
| `usage_report` | (`report_id`, `until`) | `report_id uuid`, `until date`, `since date null`, `format smallint`, `app text null`, `platform text`, `lang text`, `people int`, `circles int`, `open_reconnects int`, `appearance text null`, `colors text null`, `comment text null`, `flags text[]`, `received_at timestamptz`, `raw jsonb`, `import_run_id` | Same key as D1, so a resend replaces (T2). `received_at` is D1's, in UTC. |
| `usage_week` | (`report_id`, `until`, `w`) | `days smallint`, `of_days smallint` | `of` is a reserved word in SQL, hence `of_days`. |
| `usage_count` | (`report_id`, `until`, `w`, `key`) | `count int` | Tabs and features, per week. |
| `setting_change` | (`report_id`, `until`, `key`) | `count int` | Over the whole period. |
| `feedback_rating` | (`report_id`, `until`, `part`) | `rating text` | Only parts present in the report. |

Child tables reference `usage_report` with `ON DELETE CASCADE`: deleting a report (replace, mirror, retention,
forget) removes its children in the same statement.

## Reference data
| Table | Key | Columns | Notes |
|---|---|---|---|
| `feature_key` | `key` | `grp text` (`app`, `tab`, `feature`, `setting`) | Seeded by a migration from Kinlines `usage.dart` (`UsageKey`). A key the app adds later is still imported ("unknown"); a new migration adds it to the list. |
| `feedback_part` | `part` | `position smallint` | The 8 parts, in the app's order. |

## Bookkeeping
| Table | Key | Columns | Notes |
|---|---|---|---|
| `import_run` | `id bigint` (identity) | `source` (`d1`, `file`), `started_at`, `finished_at`, `status` (`running`, `ok`, `mirror_skipped`, `failed`), `seen`, `added`, `replaced`, `unchanged`, `refused`, `mirrored_away`, `watermark_usage timestamptz null`, `error_code text null` | No report data. `error_code` is a short code, never a response body. |
| `refused_row` | `id bigint` (identity) | `import_run_id`, `kind` (`usage`, later `crash`), `source_key text` (`report|until` or the D1 crash id), `report_id uuid null`, `reason text`, `received_at timestamptz null`, `raw text` | Kept for inspection; deleted by retention and forget like reports. `raw` is untrusted text. |
| `excluded_report` | `report_id uuid` | `note text`, `created_at` | The owner's own and test installs. Removed by forget. |

## Crash reports (F-002, milestone 4, outline)
`crash_report` (key: D1 `id`; `report_id`, `sent`, `app`, `flavor`, `platform`, `os`, `comment`, `flags`,
`received_at`, `raw`), `crash_problem` (`crash_report_id`, `idx`, `type`, `count`, `first_day`, `last_day`, `app`),
`crash_frame` (`crash_report_id`, `problem_idx`, `pos`, `frame`). Designed in F-002.

## Retention
Everything that holds report data (`usage_report` and children, `refused_row`, later `crash_*`) is deleted 6 months
after its `received_at` (for a refused row without one, the time it was imported), like the Worker's daily job (Kinlines threat model Q4). `import_run` holds no report data
and is kept.
