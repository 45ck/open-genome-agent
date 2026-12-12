# Docs

Use this directory as the stable entrypoint for repository documentation.

## Start Here

- repo overview: [README.md](../README.md)
- confidence model: [confidence-model.md](confidence-model.md)
- active roadmap: [ROADMAP.md](../ROADMAP.md)
- safety and scope boundaries: [safety-model.md](safety-model.md)
- reporting contract: [reporting-spec.md](reporting-spec.md)

## User-Facing Guides

- what the repo can often tell you: [confidence-model.md](confidence-model.md)
- what the repo does not claim: [what-we-do-not-claim.md](what-we-do-not-claim.md)
- privacy context for public demos: [public-demo-privacy.md](public-demo-privacy.md)

### Before you rely on a result

1. Identify what was observed in the input and what the report inferred. If the sample, build or annotation is unclear, leave the interpretation unresolved.
2. Check the [confidence model](confidence-model.md) for the type of evidence. A population estimate and a finding in one record answer different questions.
3. Read the [limits of interpretation](what-we-do-not-claim.md). A reproducible calculation alone cannot establish a diagnosis or an individual treatment response.
4. Keep source files and identifying details local. Use the [public demo guide](public-demo-privacy.md) before sharing an example.

## Workflow Guides

- public-demo intake: [public-demo-ingestion.md](public-demo-ingestion.md)
- optional raw-data route: [raw-data-route.md](raw-data-route.md)
- CLI provenance example: [cli-provenance-demo.md](cli-provenance-demo.md)
- harness differences: [harness-matrix.md](harness-matrix.md)
- architecture notes: [architecture.md](architecture.md)

## Planning And Tracking

- the active plan lives in [ROADMAP.md](../ROADMAP.md)
- the active execution backlog lives in Beads: `bd ready` or `bd show open-genome-agent-yqv`
- the OSS-readable backlog snapshot is `.beads/issues.jsonl`
- [DEMO_BACKLOG.md](../DEMO_BACKLOG.md) is kept as backlog-shaping context, not the live tracker
