# context.md — platform-dags

## What this repo owns
Airflow orchestration: the DAGs that schedule ingestion jobs owned by other
repos. This is the `airflow-orchestration` repo in the `positions-ingestion`
app's manifest (and, in principle, other apps' too — for this POC only
`positions-ingestion` is onboarded).

## When this repo changes
- A NEW dataset is onboarded in a code-tier repo (e.g. `positions-ingest-code`)
  → a new DAG file is added here.
- An EXISTING dataset's schedule or upstream dependency changes → the
  existing DAG file is edited here.
- Pure transform-logic changes with no new dataset and no schedule change do
  NOT require a change here — see the manifest's `task_routing`.

## Definition of Ready (REJECT the story with a comment if any are unmet)
- The dataset name and owning code-tier repo are identified (so the DAG can
  be named and can reference the right job)
- A schedule is specified, or the app config's default schedule
  (`airflow.schedule` in `config/app-config.yaml`) is acceptable

## DAG naming + template contract
- DAG id: `{app}_{dataset}_dag` per the app config's `airflow.dag_naming`
  template (read from `manifest-repo/config/app-config.yaml`, not hardcoded).
- Every new DAG must be generated from `templates/dag_template.py.j2` by
  filling its slots — do not hand-roll a DAG file structure that diverges
  from the template.
- Output path: `dags/{dag_id}.py`.

## Cross-repo coupling
The DAG here calls into the job defined in the code-tier repo (e.g.
`positions-ingest-code`). If the code-tier repo's `context.md` says a story
needs a new DAG, that confirms this repo is in scope — do not add a DAG
speculatively if the code-tier repo's story doesn't call for one.
