# Portfolio recovery and consolidated narratives

## Scope of this review

This branch restores the prior full Astro portfolio snapshot from commit `447e8e0` and groups newer engineering achievements into the existing AI operations and infrastructure case study. It is a **draft for owner approval**, not a deployment instruction.

## Editorial architecture

- **Professional work** (`/work/`): cross-functional product leadership, notice workflow modernization, portal strategy, data integration and applied AI governance. Existing career cases remain the source of these claims.
- **Governed AI and resilient infrastructure** (`/projects/ai-sysadmin/`): cluster migration, local inference, constrained AI operations, monitoring, backup consistency, recovery and phased modernization. These are milestones within one continuing system, not separate project launches.
- **Human-centered automation** (`/projects/home-assistant/`): interaction requirements, device abstraction, feedback and validation. The walkthrough remains explicitly illustrative.

## Evidence boundaries

Descriptions are based on reported project milestones from October–December 2026 conversations. Monitoring pilot event counts and the maintenance capture outcome are reported tests, **not** independent production reliability measurements. Do not claim autonomous end-to-end incident repair, proven disaster restoration, live infrastructure provisioning or completed network migration. Career metrics retain the earlier source-of-truth cautions in `docs/content-evidence.md`.

## Publication and recovery gates

1. Review the restored website against the **currently published** site and confirm the desired canonical content.
2. Review information disclosure, including any pre-existing node-specific narratives and employment descriptions outside the changed files.
3. Inspect CI build/preview artifacts and review the large restoration diff.
4. Resolve the recurring branch-reset problem and decide whether to add protected branch rules.
5. Merge only after explicit owner approval. **A merge to main triggers the existing publishing workflow.**
6. Validate the deployment and a rollback path before merging.

This branch deliberately does not modify deployment workflows, hosting settings or `main`.
