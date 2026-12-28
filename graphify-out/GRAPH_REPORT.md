# Graph Report - actup  (2026-12-28)

## Corpus Check
- 66 files · ~64,148 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 8 file(s) not represented in the graph (top: (none) 5, .toml 1, .lock 1)

## Summary
- 1022 nodes · 2658 edges · 53 communities (49 shown, 4 thin omitted)
- Extraction: 86% EXTRACTED · 14% INFERRED · 0% AMBIGUOUS · INFERRED: 363 edges (avg confidence: 0.85)
- Token cost: 106,596 input · 4,724 output

## Graph Freshness
- Built from commit: `ffe9c2a7`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- steps
- upgrader_test.go
- lockfile.go
- tui_test.go
- eventsAffect
- Release Workflow & Token Config
- go_pkg_testing
- registry_test.go
- testing.T
- root.go
- Homebrew Tap Automation
- Actup Manifest Action Declarations
- scanner_test.go
- main.go
- audit.go
- client_test.go
- Workflow Step Action Inputs
- Pre-Commit Configuration Schema
- CI Workflow Execution Steps
- Workflow Job Runners & Conditions
- GoReleaser Packaging Configuration
- Contributor Covenant Code of Conduct
- Cross-Platform Build Targets
- NFPM Linux Package Config
- Homebrew & Scoop Distribution
- bug_report.md
- feature_request.md
- Continuous Integration Workflow Triggers
- Docker Scan & Security Permissions
- OCI Container Image Metadata
- GoReleaser Changelog Formatting
- Multi-OS Build Matrix
- Secret Scanning & Gitleaks
- GoReleaser Archive Packaging
- Docker Multi-Arch Image Builder
- GitHub Release Draft Config
- mcp.json
- vulnscanner_test.go
- Static Analysis & Linter Workflow
- Vulnerability Check Job
- PULL_REQUEST_TEMPLATE.md
- Documentation & Branding Assets
- mcp_tools.go
- Go Module Package Declaration
- Repository Security Policy
- actup Reference
- audit.go
- parser.go
- tui.go
- parser_test.go
- vulnscanner.go

## God Nodes (most connected - your core abstractions)
1. `ActionRef` - 48 edges
2. `writeWorkflow()` - 39 edges
3. `with` - 30 edges
4. `doUse()` - 30 edges
5. `LoadDefault()` - 30 edges
6. `handleUpgradeActions()` - 28 edges
7. `doSync()` - 28 edges
8. `model` - 25 edges
9. `runAuditFix()` - 23 edges
10. `actions` - 20 edges

## Surprising Connections (you probably didn't know these)
- `Non-obvious rules` --references--> `Save()`  [INFERRED]
  CLAUDE.md → internal/config/config.go
- `Non-obvious rules` --references--> `confirmBreaking()`  [INFERRED]
  CLAUDE.md → cmd/common.go
- `Packages` --references--> `NewClientWithBaseURL()`  [INFERRED]
  CLAUDE.md → internal/github/client.go
- `Non-obvious rules` --references--> `runCheck()`  [INFERRED]
  CLAUDE.md → cmd/root.go
- `auditSiteVersion()` --references--> `ActionRef`  [EXTRACTED]
  cmd/audit.go → internal/parser/parser.go

## Import Cycles
- None detected.

## Communities (53 total, 4 thin omitted)

### Community 0 - "steps"
Cohesion: 0.05
Nodes (43): required, default, description, required, type, CHOCOLATEY_API_KEY, EVENT_NAME, GH_TOKEN (+35 more)

### Community 1 - "upgrader_test.go"
Cohesion: 0.11
Nodes (30): TestPrintUseDiffRendersSHAComment(), printUseDiff(), ApplyAllUpgrades(), replaceAllInFile(), replaceInFile(), showDryRunDiff(), captureStdout(), TestApplyAllUpgrades() (+22 more)

### Community 2 - "lockfile.go"
Cohesion: 0.19
Nodes (15): lockStatusString(), canonicalPinKey(), Load(), LoadForPaths(), lockSpecMatches(), TestLoadForPaths_GitHubDir(), TestLoadForPaths_MissingReturnsNil(), TestStatusForAction_NarrowedLockRef() (+7 more)

### Community 3 - "tui_test.go"
Cohesion: 0.07
Nodes (36): Sync(), TestSync_UsesExecSeam(), allAtLatest(), stripANSI(), TestAllAtLatest(), TestAllAtLatestMixed(), TestAllAtLatestSHA(), TestAllAtLatestSHA_Predicate() (+28 more)

### Community 4 - "eventsAffect"
Cohesion: 0.16
Nodes (15): boundedEvents(), buildIntervals(), compareVersions(), eventsAffect(), inInterval(), lastAffectedEnd(), lastKnownBoundEvent(), normalizeVersion() (+7 more)

### Community 5 - "Release Workflow & Token Config"
Cohesion: 0.05
Nodes (44): GH_TOKEN, GITHUB_TOKEN, HOMEBREW_TAP_GITHUB_TOKEN, TAG, jobs, publish-chocolatey, release, name (+36 more)

### Community 6 - "go_pkg_testing"
Cohesion: 0.15
Nodes (16): hookFilePath(), installHook(), runInstallHooks(), TestInstallHooks_CreatesHook(), TestInstallHooks_DryRun(), TestInstallHooks_ExistingHookForce(), TestInstallHooks_ExistingHookNoForce(), TestInstallHooks_Uninstall() (+8 more)

### Community 7 - "registry_test.go"
Cohesion: 0.12
Nodes (28): BreakingChange, Entry, Registry, breakingChangesFor(), confirmBreaking(), confirmBreakingAll(), dedupeInputs(), TestConfirmBreakingAll_UnionInputsFromMultipleSites() (+20 more)

### Community 8 - "testing.T"
Cohesion: 0.05
Nodes (105): isCommitSHA(), isTerminal(), mostCommonVersion(), parseActionSpec(), recordUpgrades(), savePin(), syncLockfile(), doInit() (+97 more)

### Community 9 - "root.go"
Cohesion: 0.15
Nodes (5): Execute(), appendPath(), discoverInDir(), main(), github-actions-updater Skill

### Community 10 - "Homebrew Tap Automation"
Cohesion: 0.08
Nodes (25): SHA, TAG, TAP_TOKEN, jobs, update-tap, name, on, push (+17 more)

### Community 11 - "Actup Manifest Action Declarations"
Cohesion: 0.08
Nodes (24): actions, actions/attest, actions/checkout, actions/dependency-review-action, actions/setup-go, actions/upload-artifact, anchore/sbom-action, aquasecurity/setup-trivy (+16 more)

### Community 12 - "scanner_test.go"
Cohesion: 0.31
Nodes (12): DiscoverWorkflows(), isWorkflowFile(), TestDiscoverWorkflows(), TestDiscoverWorkflows_Dedup(), TestDiscoverWorkflows_DefaultsIgnoreNonActionYAMLInActionsDir(), TestDiscoverWorkflows_DefaultsIncludeCompositeAndRootAction(), TestDiscoverWorkflows_DefaultsMissingActionsDir(), TestDiscoverWorkflows_ExplicitPathDoesNotAddDefaults() (+4 more)

### Community 13 - "main.go"
Cohesion: 0.31
Nodes (7): FormatVersion(), init(), SetVersionInfo(), TestRootVersionFlag(), TestVersionOutput(), TestVersionShortOutput(), TestVersionSubcommandRegistered()

### Community 14 - "audit.go"
Cohesion: 0.33
Nodes (3): auditJSONFinding, auditJSONVuln, fixTargetTooOldError

### Community 15 - "client_test.go"
Cohesion: 0.11
Nodes (24): AGENTS.md, Commands, External references, Packages, NewClientWithBaseURL(), resolveLatestTag(), resolvePin(), tagMajor() (+16 more)

### Community 16 - "Workflow Step Action Inputs"
Cohesion: 0.10
Nodes (21): with, advanced-security, annotations, args, cache, category, comment-summary-in-pr, dockerfile (+13 more)

### Community 18 - "Pre-Commit Configuration Schema"
Cohesion: 0.12
Nodes (16): default_install_hook_types, default_stages, always_run, args, description, entry, id, language (+8 more)

### Community 19 - "CI Workflow Execution Steps"
Cohesion: 0.24
Nodes (15): steps, steps, steps, steps, workflow-security, steps, steps, if (+7 more)

### Community 20 - "Workflow Job Runners & Conditions"
Cohesion: 0.14
Nodes (14): name, runs-on, if, name, runs-on, jobs, action-audit, dependency-review (+6 more)

### Community 22 - "GoReleaser Packaging Configuration"
Cohesion: 0.12
Nodes (15): before, hooks, checksum, algorithm, name_template, docker_signs, args, cmd (+7 more)

### Community 23 - "Contributor Covenant Code of Conduct"
Cohesion: 0.15
Nodes (12): 1. Correction, 2. Warning, 3. Temporary Ban, 4. Permanent Ban, Attribution, Contributor Covenant Code of Conduct, Enforcement, Enforcement Guidelines (+4 more)

### Community 24 - "Cross-Platform Build Targets"
Cohesion: 0.18
Nodes (11): builds, env, goarch, goarm, goos, id, ignore, ldflags (+3 more)

### Community 25 - "NFPM Linux Package Config"
Cohesion: 0.20
Nodes (10): nfpms, bindir, description, formats, homepage, id, license, maintainer (+2 more)

### Community 26 - "Homebrew & Scoop Distribution"
Cohesion: 0.20
Nodes (10): name, owner, token, scoops, commit_msg_template, description, homepage, license (+2 more)

### Community 27 - "bug_report.md"
Cohesion: 0.25
Nodes (7): Actual Behavior / Logs, Additional Context, Bug Description, Environment, Expected Behavior, Steps to Reproduce, Workflow File

### Community 28 - "feature_request.md"
Cohesion: 0.40
Nodes (4): Additional Context, Describe alternatives you've considered, Describe the solution you'd like, Is your feature request related to a problem? Please describe.

### Community 29 - "Continuous Integration Workflow Triggers"
Cohesion: 0.22
Nodes (8): name, on, pull_request, push, branches, paths-ignore, branches, paths-ignore

### Community 30 - "Docker Scan & Security Permissions"
Cohesion: 0.25
Nodes (9): name, permissions, runs-on, docker-scan, permissions, actions, contents, security-events (+1 more)

### Community 31 - "OCI Container Image Metadata"
Cohesion: 0.22
Nodes (9): org.opencontainers.image.created, org.opencontainers.image.description, org.opencontainers.image.licenses, org.opencontainers.image.revision, org.opencontainers.image.source, org.opencontainers.image.title, org.opencontainers.image.url, org.opencontainers.image.version (+1 more)

### Community 32 - "GoReleaser Changelog Formatting"
Cohesion: 0.22
Nodes (9): changelog, filters, groups, sort, use, exclude, order, regexp (+1 more)

### Community 33 - "Multi-OS Build Matrix"
Cohesion: 0.29
Nodes (7): name, needs, runs-on, strategy, build, os, matrix

### Community 34 - "Secret Scanning & Gitleaks"
Cohesion: 0.29
Nodes (7): GITHUB_TOKEN, GITLEAKS_ENABLE_COMMENTS, secret-scan, name, runs-on, steps, env

### Community 35 - "GoReleaser Archive Packaging"
Cohesion: 0.29
Nodes (7): archives, format_overrides, formats, id, name_template, formats, goos

### Community 36 - "Docker Multi-Arch Image Builder"
Cohesion: 0.33
Nodes (6): dockers_v2, dockerfile, flags, images, platforms, tags

### Community 37 - "GitHub Release Draft Config"
Cohesion: 0.29
Nodes (7): name, owner, release, draft, github, prerelease, replace_existing_artifacts

### Community 38 - "mcp.json"
Cohesion: 0.50
Nodes (3): uv, graphify, producthunt

### Community 39 - "vulnscanner_test.go"
Cohesion: 0.14
Nodes (23): multiIntervalVuln(), newMockOSV(), osvFromMap(), simpleVuln(), TestFixedFor_EarlierInterval(), TestFixedFor_MultiInterval(), TestFixedFor_NoFixedEvent(), TestFixedFor_VersionsOnly() (+15 more)

### Community 40 - "Static Analysis & Linter Workflow"
Cohesion: 0.40
Nodes (5): GO111MODULE, static-code-analysis, env, name, runs-on

### Community 41 - "Vulnerability Check Job"
Cohesion: 0.50
Nodes (4): vulnerability-check, name, runs-on, steps

### Community 42 - "PULL_REQUEST_TEMPLATE.md"
Cohesion: 0.40
Nodes (4): Checklist, Description, How Has This Been Tested?, Type of Change

### Community 43 - "Documentation & Branding Assets"
Cohesion: 0.50
Nodes (3): Changelog, actup TUI Demo, actup logo

### Community 48 - "mcp_tools.go"
Cohesion: 0.06
Nodes (81): Non-obvious rules, actionSpec, auditFindingsError(), auditMajor(), normalizedFixed(), resolveFixTarget(), runAudit(), runAuditFix() (+73 more)

### Community 53 - "actup Reference"
Cohesion: 0.11
Nodes (16): `actions.lock` Integration, actup Reference, `.actup.yaml` Manifest Semantics, Authentication & Installation, CLI Command & Flag Reference, Exit Codes, MCP Tool Schemas (`actup mcp`), Ref Resolution (`use` and `upgrade_actions`) (+8 more)

### Community 59 - "audit.go"
Cohesion: 0.12
Nodes (38): auditSiteVersion(), auditUpgrades(), auditVersionCompare(), auditVersionSegment(), maxAuditVersion(), minFixedFor(), outputAuditJSON(), planAuditFixes() (+30 more)

### Community 61 - "parser.go"
Cohesion: 0.67
Nodes (6): extractFromFile(), inputsForStep(), leadingIndent(), parseBlockMap(), parseWithValue(), trimMatchingQuotes()

### Community 62 - "tui.go"
Cohesion: 0.17
Nodes (6): runInit(), runLs(), runLsDetail(), runLsTable(), summarizeActionVersions(), runSync()

### Community 63 - "parser_test.go"
Cohesion: 0.16
Nodes (23): DistinctVersions(), ExtractActions(), parseActionRef(), assertInputs(), inputWorkflow(), TestDistinctVersions(), TestExtractActions(), TestExtractActionsConcurrent() (+15 more)

### Community 122 - "vulnscanner.go"
Cohesion: 0.12
Nodes (8): newMCPServer(), runMCPTransport(), TestMCPRunToleratesClientDisconnect(), nopCloseWriter, NewClient(), newClient(), osvQuery, osvQueryBatchRequest

## Knowledge Gaps
- **7 isolated node(s):** `uv`, `github.com/lynicis/actup`, `github-actions-updater Skill`, `Changelog`, `actup TUI Demo` (+2 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 314 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `ActionRef` connect `mcp_tools.go` to `upgrader_test.go`, `lockfile.go`, `tui_test.go`, `eventsAffect`, `registry_test.go`, `testing.T`, `audit.go`, `parser.go`, `tui.go`, `parser_test.go`?**
  _High betweenness centrality (0.018) - this node is a cross-community bridge._
- **Are the 21 inferred relationships involving `writeWorkflow()` (e.g. with `TestMCPAuditVulnerabilities()` and `TestMCPCheckOutdated()`) actually correct?**
  _`writeWorkflow()` has 21 INFERRED edges - model-reasoned connections that need verification._
- **What connects `uv`, `github.com/lynicis/actup`, `github-actions-updater Skill` to the rest of the system?**
  _7 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `steps` be split into smaller, more focused modules?**
  _Cohesion score 0.04756871035940803 - nodes in this community are weakly interconnected._
- **Why does `model` connect `tui_test.go` to `mcp_tools.go`, `tui.go`?**
  _High betweenness centrality (0.012) - this node is a cross-community bridge._
- **Should `upgrader_test.go` be split into smaller, more focused modules?**
  _Cohesion score 0.11290322580645161 - nodes in this community are weakly interconnected._
- **Why does `jobs` connect `Workflow Job Runners & Conditions` to `CI Workflow Execution Steps`, `Continuous Integration Workflow Triggers`, `Docker Scan & Security Permissions`, `Multi-OS Build Matrix`, `Secret Scanning & Gitleaks`, `Static Analysis & Linter Workflow`, `Vulnerability Check Job`?**
  _High betweenness centrality (0.007) - this node is a cross-community bridge._
