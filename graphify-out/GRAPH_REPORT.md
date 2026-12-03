# Graph Report - superpowers  (2026-12-03)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 733 nodes · 1130 edges · 76 communities (44 shown, 32 thin omitted)
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 23 edges (avg confidence: 0.75)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `22f0b463`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21
- Community 22
- Community 23
- Community 24
- Community 25
- Community 26
- Community 27
- Community 28
- Community 29
- Community 30
- Community 31
- Community 32
- Community 33
- Community 34
- Community 35
- Community 36
- Community 37
- Community 38
- Community 39
- Community 40
- Community 42
- Community 44
- Community 45
- Community 46
- Community 47
- Community 48
- Community 49
- Community 50
- Community 52
- Community 53
- Community 54
- Community 55
- Community 61
- Community 62
- Community 63
- Community 64
- Community 65
- Community 66
- Community 67
- Community 68
- Community 69
- Community 70
- Community 71
- Community 72
- Community 73
- Community 74

## God Nodes (most connected - your core abstractions)
1. `main()` - 27 edges
2. `runTests()` - 16 edges
3. `runTests()` - 16 edges
4. `main()` - 16 edges
5. `handleRequest()` - 14 edges
6. `_load_plugin()` - 13 edges
7. `runTests()` - 13 edges
8. `sync-to-codex-plugin.sh script` - 12 edges
9. `startServer()` - 11 edges
10. `test-package-codex-plugin.sh script` - 11 edges

## Surprising Connections (you probably didn't know these)
- `run_and_check()` --calls--> `cleanup_test_project()`  [EXTRACTED]
  tests/claude-code/test-worktree-native-preference.sh → tests/claude-code/test-helpers.sh
- `test-subagent-driven-development.sh script` --calls--> `assert_contains()`  [EXTRACTED]
  tests/claude-code/test-subagent-driven-development.sh → tests/claude-code/test-helpers.sh
- `test-subagent-driven-development.sh script` --calls--> `assert_order()`  [EXTRACTED]
  tests/claude-code/test-subagent-driven-development.sh → tests/claude-code/test-helpers.sh
- `test-subagent-driven-development-integration.sh script` --calls--> `create_test_project()`  [EXTRACTED]
  tests/claude-code/test-subagent-driven-development-integration.sh → tests/claude-code/test-helpers.sh
- `run_and_check()` --calls--> `create_test_project()`  [EXTRACTED]
  tests/claude-code/test-worktree-native-preference.sh → tests/claude-code/test-helpers.sh

## Import Cycles
- None detected.

## Communities (76 total, 32 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.05
Nodes (57): bootstrapPage(), brandMarkup(), broadcast(), browserLauncherForPlatform(), chmodOwnerOnly(), RFC-6455, clients, companionUrl() (+49 more)

### Community 1 - "Community 1"
Cohesion: 0.07
Nodes (12): _build_bootstrap(), _frontmatter_value(), register(), _skills_dir(), _strip_frontmatter(), mock_ctx(), _fire_pre_llm(), _load_plugin() (+4 more)

### Community 2 - "Community 2"
Cohesion: 0.15
Nodes (31): add_openai_agent_metadata_fixture(), assert_branch_absent(), assert_contains(), assert_current_branch(), assert_equals(), assert_file_equals(), assert_matches(), assert_not_contains() (+23 more)

### Community 3 - "Community 3"
Cohesion: 0.11
Nodes (28): ws, assert, firstServerStarted(), fs, httpStatus(), isWindowsLikeShell(), killAndWait(), makeShellTempDir() (+20 more)

### Community 4 - "Community 4"
Cohesion: 0.11
Nodes (9): analyze_main_session(), calculate_cost(), format_tokens(), main(), _bootstrap(), _load(), TestBootstrapContent, TestSkillsDirResolution (+1 more)

### Community 5 - "Community 5"
Cohesion: 0.14
Nodes (23): assert, assertStartedOnExpectedPort(), cleanup(), CONTENT_DIR, ensureSymlinkWorks(), fetch(), fs, http (+15 more)

### Community 6 - "Community 6"
Cohesion: 0.17
Nodes (24): assert, assertBrandedFallbackText(), assertBrandedWithLogo(), assertFramedLogoSupportsDarkTheme(), assertFramedScreenUsesBrandHeader(), assertHeaderAvoidsNarrowOverlap(), assertLogoKeepsTransparentBackground(), assertTelemetryImage() (+16 more)

### Community 7 - "Community 7"
Cohesion: 0.11
Nodes (17): HOME, OPENCODE_CONFIG_DIR, setup.sh script, XDG_CONFIG_HOME, run_missing_file_check(), run_present_file_check(), test-bootstrap-caching.sh script, test-plugin-loading.sh script (+9 more)

### Community 8 - "Community 8"
Cohesion: 0.15
Nodes (20): assert, assertSecurityHeaders(), assertStartedOnExpectedPort(), cleanup(), CONTENT_DIR, EXPECTED_SECURITY_HEADERS, fs, get() (+12 more)

### Community 9 - "Community 9"
Cohesion: 0.10
Nodes (14): checkpoint, childEvent, empty, freshRootEvent, newPromptAfterCheckpoint, originalChild, originalRetainedUserChild, pluginURL (+6 more)

### Community 10 - "Community 10"
Cohesion: 0.21
Nodes (17): append_git_ignored_directory_excludes(), append_git_ignored_file_excludes(), apply_to_preview_checkout(), confirm(), copy_local_destination_overlay(), copy_preserved_destination_metadata(), die(), ignored_directory_has_tracked_descendants() (+9 more)

### Community 11 - "Community 11"
Cohesion: 0.18
Nodes (10): assert_contains(), assert_order(), cleanup_test_project(), create_test_project(), run_claude(), test-helpers.sh script, test-subagent-driven-development-integration.sh script, test-subagent-driven-development.sh script (+2 more)

### Community 12 - "Community 12"
Cohesion: 0.12
Nodes (6): afterFirst, afterSecond, firstOutput, mappingFailures, result, secondOutput

### Community 13 - "Community 13"
Cohesion: 0.30
Nodes (12): cmd_audit(), cmd_bump(), cmd_check(), preflight_manifests(), read_json_field(), read_manifest_field(), read_yaml_field(), require_tool() (+4 more)

### Community 14 - "Community 14"
Cohesion: 0.22
Nodes (12): _bootstrapCache, _cacheChildSession(), _childSessionCache, __dirname, extractAndStripFrontmatter(), getBootstrapContent(), isChildSession(), setup() (+4 more)

### Community 15 - "Community 15"
Cohesion: 0.15
Nodes (5): __dirname, extensionPath, packageJsonPath, piToolsPath, repoRoot

### Community 16 - "Community 16"
Cohesion: 0.38
Nodes (12): add_shell_file(), collect_all_shell_files(), collect_changed_shell_files(), collect_requested_shell_files(), die(), ensure_git_work_tree(), is_shell_file(), require_tool() (+4 more)

### Community 17 - "Community 17"
Cohesion: 0.36
Nodes (11): assert_contains(), assert_equals(), assert_not_matches(), extract_archive(), fail(), list_archive(), normalize_archive_paths(), pass() (+3 more)

### Community 18 - "Community 18"
Cohesion: 0.24
Nodes (10): bootstrapSkillPath, extensionDir, firstNonCompactionSummaryIndex(), getBootstrapContent(), messageContainsBootstrap(), packageRoot, piToolMapping(), skillsDir (+2 more)

### Community 19 - "Community 19"
Cohesion: 0.17
Nodes (8): added, failures, fixtureRoot, frontmatterFixtures, pluginPath, result, skillsDir, survived

### Community 20 - "Community 20"
Cohesion: 0.20
Nodes (6): assert, crypto, RFC-6455, path, runTests(), SERVER_PATH

### Community 21 - "Community 21"
Cohesion: 0.40
Nodes (9): assert_contains(), assert_not_contains(), configure_git_identity(), fail(), make_fixture_repo(), pass(), run_lint_shell(), test-lint-shell.sh script (+1 more)

### Community 22 - "Community 22"
Cohesion: 0.20
Nodes (9): description, keywords, main, name, pi, extensions, skills, type (+1 more)

### Community 23 - "Community 23"
Cohesion: 0.20
Nodes (9): entry, files, id, language, name, pass_filenames, repos, hooks (+1 more)

### Community 24 - "Community 24"
Cohesion: 0.20
Nodes (6): assert, fs, HELPER, moduleShim, path, src

### Community 25 - "Community 25"
Cohesion: 0.36
Nodes (8): fail(), get_key_from_info(), get_port_from_info(), http_check(), pass(), windows-lifecycle.test.sh script, skip(), wait_for_server_info()

### Community 26 - "Community 26"
Cohesion: 0.42
Nodes (7): connect(), nextReconnectDelay(), reloadAfterRecovery(), sessionKey(), setStatus(), showTombstone(), websocketUrl()

### Community 27 - "Community 27"
Cohesion: 0.39
Nodes (7): bad(), new_server_id(), ok(), stop-server.test.sh script, track_dir(), track_pid(), untrack_pid()

### Community 28 - "Community 28"
Cohesion: 0.39
Nodes (7): fail(), fake_bash(), junction(), make_plugin(), pass(), run_hook(), test-run-hook-cmd-windows.sh script

### Community 30 - "Community 30"
Cohesion: 0.46
Nodes (6): die(), infer_format_from_output(), metadata_root_from_dir(), prepare_metadata_root(), package-codex-plugin.sh script, usage()

### Community 31 - "Community 31"
Cohesion: 0.43
Nodes (6): fail(), main(), native_readable(), pass(), physical_path(), test-sdd-workspace.sh script

### Community 32 - "Community 32"
Cohesion: 0.57
Nodes (6): assert_closed_stdout(), assert_command_output(), fail(), make_home(), pass(), test-session-start.sh script

### Community 33 - "Community 33"
Cohesion: 0.43
Nodes (6): assert_contains(), fail(), pass(), run_polluter(), setup_project(), test-find-polluter.sh script

### Community 34 - "Community 34"
Cohesion: 0.52
Nodes (6): command_has_server_id(), command_line_for_pid(), is_brainstorm_server(), mark_stopped(), read_expected_server_id(), stop-server.sh script

### Community 35 - "Community 35"
Cohesion: 0.67
Nodes (5): assert_contains(), assert_not_contains(), fail(), pass(), test-render-graphs.sh script

### Community 36 - "Community 36"
Cohesion: 0.33
Nodes (5): blank_issues_enabled, contact_links, about, name, url

### Community 37 - "Community 37"
Cohesion: 0.33
Nodes (5): author, description, name, provides_hooks, version

### Community 38 - "Community 38"
Cohesion: 0.60
Nodes (5): combineGraphs(), extractDotBlocks(), extractGraphBody(), main(), renderToSvg()

### Community 39 - "Community 39"
Cohesion: 0.53
Nodes (4): fail(), make_fake_uname(), pass(), start-server.test.sh script

### Community 40 - "Community 40"
Cohesion: 0.53
Nodes (4): fail(), main(), pass(), test-executing-plans-scripts.sh script

### Community 42 - "Community 42"
Cohesion: 0.60
Nodes (3): fail(), make_fixture(), test-bump-version.sh script

### Community 45 - "Community 45"
Cohesion: 0.83
Nodes (3): die(), render-antigravity-logo.sh script, usage()

### Community 46 - "Community 46"
Cohesion: 0.83
Nodes (3): assert_contains(), assert_not_contains(), test-worktree-path-policy.sh script

### Community 47 - "Community 47"
Cohesion: 0.83
Nodes (3): fail(), pass(), test-skill-structure.sh script

## Knowledge Gaps
- **5 isolated node(s):** `RFC-6455`, `RFC-6455`, `HOME`, `OPENCODE_CONFIG_DIR`, `XDG_CONFIG_HOME`
  These have ≤1 connection - possible missing edges. (Counts symbols only; 265 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **32 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `ws` connect `Community 3` to `Community 8`, `Community 5`?**
  _High betweenness centrality (0.007) - this node is a cross-community bridge._
- **What connects `RFC-6455`, `RFC-6455`, `HOME` to the rest of the system?**
  _5 weakly-connected nodes found - possible missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.05499735589635114 - nodes in this community are weakly interconnected._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.06914893617021277 - nodes in this community are weakly interconnected._
- **Should `Community 3` be split into smaller, more focused modules?**
  _Cohesion score 0.1053763440860215 - nodes in this community are weakly interconnected._
- **Should `Community 4` be split into smaller, more focused modules?**
  _Cohesion score 0.11330049261083744 - nodes in this community are weakly interconnected._
- **Should `Community 5` be split into smaller, more focused modules?**
  _Cohesion score 0.13538461538461538 - nodes in this community are weakly interconnected._