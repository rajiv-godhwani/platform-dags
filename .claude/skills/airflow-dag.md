# Skill: airflow-dag (repo tier — no org/app equivalent)

## House style
- Always generate new DAGs by filling `templates/dag_template.py.j2`'s slots
  (`dag_id`, `schedule`, `app`, `dataset`, `owner_repo`) — never hand-write a
  DAG structure that diverges from the template.
- Output to `dags/{dag_id}.py` where `dag_id` follows the app config's
  `airflow.dag_naming` template (`{app}_{dataset}_dag`).
- Pull `schedule` from the app config's `airflow.schedule` unless the story
  explicitly specifies a different one.

## Verification available to you
Airflow is not installed in this POC (see org `testing-and-verification`
skill) — "verified" here means the generated file parses as valid Python
(`python -m py_compile dags/<file>.py`). This does not prove the DAG runs
correctly in a real Airflow scheduler; say so in your status comment rather
than claiming more than a parse-lint proves.

## Do not
- Do not install `apache-airflow` or attempt to actually run/schedule the DAG.
- Do not invent a task structure beyond what the template provides — if the
  story needs something the template can't express, escalate instead of
  freelancing a new DAG shape.
