# PathReview Journal — Module 3

## Week 7 — Issue selection

**Issue link:** https://github.com/ascherj/pathreview/issues/53

**Issue title:** Implement a DependencyAuditTool that flags outdated major dependencies in project repos

**Tier:** [ ] Tier 1  [x] Tier 2  [ ] Tier 3

**Problem summary:**
PathReview’s agent can analyze GitHub repos and score READMEs, but it does not check whether a submitted project’s dependencies are outdated. There is no tool today that reads `requirements.txt`, `package.json`, or `pyproject.toml` and compares declared versions against current releases. A successful fix adds a `DependencyAuditTool` under `agent/tools/`, wires it into `agent/orchestrator.py`, and reports packages that are more than one major version behind so portfolio reviews can surface dependency health.

**Branch name:** feat/53-dependency-audit-tool

**Setup confirmation:** [x] App runs locally at localhost:5173

**Cohort ledger:** [x] Issue added to cohort ledger
