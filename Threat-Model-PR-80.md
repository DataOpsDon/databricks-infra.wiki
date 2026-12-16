# Threat model: PR #80

- Run: https://github.com/DataOpsDon/databricks-infra/actions/runs/49750405344
- PR: https://github.com/DataOpsDon/databricks-infra/pull/80
- Generated: 2026-12-16T08:14Z
- Full baseline report: https://github.com/DataOpsDon/databricks-infra/wiki/Threat-Model-Baseline
- Gate: FAIL

## Summary

| Severity | Count |
| --- | --- |
| Critical | 0 |
| Important | 4 |
| Moderate | 13 |
| Low | 4 |

## Action required (fix or waive before merge)

- **FIND-01** (Important, E): Branch and PR workflows run unreviewed Terraform with cloud credentials in `.github/workflows/hub.yml`
- **FIND-02** (Important, I): Terraform state account allows public access and holds plaintext VM admin passwords in `bootstrap`
- **FIND-03** (Important, T): Shared pipeline and Terraform dependencies resolve from mutable references in `templates`
- **FIND-17** (Important, E): Deploy identity and bootstrap credentials hold unconstrained high privilege in `bootstrap`

## All findings

| ID | Severity | Status | STRIDE | Component | Title | File |
| --- | --- | --- | --- | --- | --- | --- |
| FIND-01 | Important | still_present | E | StackWorkflows | Branch and PR workflows run unreviewed Terraform with cloud credentials | .github/workflows/hub.yml |
| FIND-02 | Important | still_present | I | TerraformStateStorage | Terraform state account allows public access and holds plaintext VM admin passwords | bootstrap |
| FIND-03 | Important | still_present | T | SharedCICDPipeline | Shared pipeline and Terraform dependencies resolve from mutable references | templates |
| FIND-04 | Moderate | still_present | I | SpokeDatabricksWorkspace | Databricks workspaces keep public network access enabled next to private endpoints | stacks |
| FIND-05 | Moderate | still_present | I | SpokeDataLake | Data lake and CSV storage accounts allow public network access with default Allow | stacks |
| FIND-06 | Moderate | still_present | E | GitHubRepository | Repository guardrails leave merge and apply approvals weak | CODEOWNERS |
| FIND-07 | Moderate | still_present | T | SharedSQLVM | Peered VNets are flat: key subnets have no NSG and traffic is forwarded between all spokes | stacks |
| FIND-08 | Moderate | still_present | I | SpokeDatabricksWorkspace | Cluster and jump box egress via NAT gateways is unrestricted | stacks |
| FIND-09 | Moderate | still_present | T | GitHubRepository | Unreviewable binaries and unpinned tooling feed the developer environment | scripts |
| FIND-10 | Moderate | still_present | E | HubBastion | Bastion IP connect and tunnelling widen reach to every peered address | stacks |
| FIND-11 | Moderate | still_present | E | SpokeDatabricksWorkspace | Broad Unity Catalog, workspace and app permissions granted to a single admin group | stacks |
| FIND-12 | Moderate | still_present | E | DatabricksApp | Key Vault secret scope module grants MANAGE to all workspace users | templates/modules |
| FIND-13 | Moderate | still_present | T | SpokeDatabricksWorkspace | Cluster policies and templates weaken Unity Catalog filtering and disk encryption | templates/modules |
| FIND-14 | Moderate | still_present | R | AzureResourceManager | No diagnostic logging, audit export or alerting is defined for any layer | stacks |
| FIND-15 | Low | still_present | D | HubPrivateDNSResolver | Private DNS resolver address is hard-coded in four places with a single inbound endpoint | stacks |
| FIND-16 | Low | still_present | I | GitHubRepository | Identifiers and a personal email are committed in configuration | stacks |
| FIND-17 | Important | still_present | E | DeployManagedIdentity | Deploy identity and bootstrap credentials hold unconstrained high privilege | bootstrap |
| FIND-18 | Moderate | still_present | E | PlatformScripts | Legacy Azure DevOps scripts create tenant-root Owner principals and destroy without confirmation | scripts |
| FIND-19 | Moderate | still_present | I | SharedJumpbox | Generated VM admin passwords sit in state and sensitive outputs | stacks |
| FIND-20 | Low | still_present | T | SharedSQLVM | VM hardening gaps: no encryption at host, no backup and a Developer SQL edition | stacks |
| FIND-21 | Low | still_present | A | PlatformScripts | Cleanup script force-deletes catalogs with a hard-coded workspace profile | scripts |

## Reviewer notes (from the PR comment)

## Threat model review: no new findings, 21 baseline findings still present

The PR changes `.github/workflows/threat-model-pr.md` and its lock file. It adds `|| true` guards on `grep` in the gate step and sets `report-failed-jobs: false`. The README edit is cosmetic. None of this introduces a new threat.

- **Gate behaviour:** it still fails closed. A missing or invalid `tm-findings` block still fails the run, and the guards only stop `grep` exit codes from aborting the summary steps.
- **Observability:** disabling the failed-jobs report step slightly reduces diagnostics. This is not a security finding.

**Counts:** new 0. Still present 21 (Critical 0, Important 4, Moderate 12, Low 5). Resolved 0. The baseline is `threat-model-20261215-101119`. No waivers apply, because `threat-model/waivers.json` is empty. Only the PR diff was re-checked against the baseline. The skill was not re-run in full.

| ID | Severity | Component | Title |
| --- | --- | --- | --- |
| FIND-01 | Important | StackWorkflows | Branch and PR workflows run unreviewed Terraform with cloud credentials |
| FIND-02 | Important | TerraformStateStorage | State account allows public access and holds plaintext VM admin passwords |
| FIND-03 | Important | SharedCICDPipeline | Pipeline and Terraform dependencies resolve from mutable references |
| FIND-17 | Important | DeployManagedIdentity | Deploy identity and bootstrap credentials hold unconstrained high privilege |
| FIND-04 to FIND-14, FIND-18, FIND-19 | Moderate | various | See the baseline report |
| FIND-15, FIND-16, FIND-20, FIND-21 | Low | various | See the baseline report |

None of these findings is in a file this PR touches, so no new issues were raised.

**Remediation for the Important findings (existing, not caused by this PR):**

- **FIND-01:** require approval or environment protection before PR and branch workflows run Terraform with cloud credentials.
- **FIND-02:** disable public access on the state account and stop writing plaintext VM passwords to state.
- **FIND-03:** pin the shared pipeline and Terraform dependencies to commit SHAs or exact versions.
- **FIND-17:** scope the deploy identity and bootstrap credentials to least privilege.

Critical and Important findings must be fixed or waived before merge. The run fails until they are.

Links: [wiki](https://github.com/DataOpsDon/databricks-infra/wiki/Threat-Model-Latest) · the run page has the `threat-model-report` artifact and job summary.


> Generated by [Threat Model PR Review](https://github.com/DataOpsDon/databricks-infra/actions/runs/49750405344) for #80 · copilot · auto (Claude Sonnet 5.5) · \~26 AIC · ⌖ \~1 AIC · ⊞ 5.2K · [◷](https://github.com/search?q=repo%3ADataOpsDon%2Fdatabricks-infra+%22gh-aw-workflow-call-id%3A+DataOpsDon%2Fdatabricks-infra%2Fthreat-model-pr%22&type=issues)



