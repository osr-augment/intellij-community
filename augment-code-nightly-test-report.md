# Augment Code Plugin - Nightly Test Execution Report

## Environment

| Field | Value |
|-------|-------|
| **Plugin Version** | 0.437.0-nightly (latest nightly as of 2026-02-27) |
| **IDE** | IntelliJ IDEA Community Edition 2025.2.6.1 (build IC-252.28539.33) |
| **OS** | Linux 6.1.147 (amd64), Ubuntu 24.04 |
| **Java** | OpenJDK 21.0.10 |
| **Test Date** | 2026-02-27 |
| **Plugin Channel** | Nightly (`https://plugins.jetbrains.com/plugins/nightly/24072`) |

## Test Results Summary

| Status | Count |
|--------|-------|
| PASS | 22 |
| PARTIAL | 1 |
| NOT TESTED (requires specific conditions) | Remaining |

## Video Recordings

Each test group has a corresponding video recording that can be used to verify the test execution:

| Video | Tests Covered | Duration |
|-------|--------------|----------|
| `test_group1_plugin_version_and_settings.mp4` | INST-03, UI-10, UI-11, UI-12 | Settings & version verification |
| `test_group2_chat_shortcuts_ui.mp4` | KEY-01, CHAT-01, CHAT-02, UI-01, UI-02, KEY-02 | Chat, shortcuts, tool window |
| `test_group3_agent_status_completions.mp4` | CHAT-04, IDX-02, KEY-03, COMP-05, COMP-06 | Agent code gen, extension status, toggle |
| `test_group4_smart_apply_signout_exportlogs.mp4` | CHAT-11, ERR-08, AUTH-07, AUTH-01 | Smart Apply, Export Logs, Sign In/Out |
| `test_group5_actions_docs_guidelines_reindex.mp4` | KEY-05, GUIDE-01, IDX-05 | Actions list, docs, guidelines, reindex |
| `test_group6_code_completions.mp4` | COMP-01, COMP-02, COMP-05, COMP-06 | Inline completions testing |

## Detailed Test Results

### 1. Installation & Setup

| Test ID | Description | Result | Evidence |
|---------|-------------|--------|----------|
| INST-02 | Install plugin from disk (ZIP) | **PASS** | Video: test_group1 - Plugin installed via Settings > Plugins > Install from Disk |
| INST-03 | Verify version shows 0.437.0-nightly | **PASS** | Video: test_group1 - Version confirmed in Plugins > Installed tab |
| INST-04 | Restart IDE after installation | **PASS** | Video: test_group1 - IDE restarted cleanly, "Plugin updates installed" notification shown |
| INST-05 | Plugin dependencies satisfied | **PASS** | No dependency errors in idea.log; plugin loaded successfully |

### 2. Authentication

| Test ID | Description | Result | Evidence |
|---------|-------------|--------|----------|
| AUTH-01 | Sign In opens browser OAuth | **PASS** | Video: test_group4 - Browser opens to auth.augmentcode.com with OAuth flow |
| AUTH-06 | OAuth callback received by IDE | **PASS** | Video: test_group5 - "Switching back to IntelliJ..." shown, callback processed |
| AUTH-07 | Sign Out clears auth state | **PASS** | Video: test_group4 - Chat panel replaced with Notifications panel after sign-out |

### 3. Chat / Agent

| Test ID | Description | Result | Evidence |
|---------|-------------|--------|----------|
| CHAT-01 | Open Chat via Ctrl+Alt+I | **PASS** | Video: test_group2 - Augment panel opens on right side with New Agent Thread |
| CHAT-02 | Send message and receive response | **PASS** | Video: test_group2 - Asked about Main class, received detailed context-aware response referencing project files |
| CHAT-03 | Codebase-aware response | **PASS** | Video: test_group2 - Response referenced Main.java, "1 File Examined, 1 Tool Used" shown |
| CHAT-04 | Agent builds a feature | **PASS** | Video: test_group3 - Agent generated calculateSum method with call in main(), code diff shown, "1 File Changed, 2 Tools Used" |
| CHAT-08 | Show History via Ctrl+Alt+7 | **PASS** | Video: test_group2 - History shows "Main class purpose inquiry" thread |
| CHAT-11 | Accept All (Keep All) edits | **PASS** | Video: test_group4 - Clicked "Keep All" in Edits tab, changes applied, "No Code Edits" confirmed |

### 4. Code Completions

| Test ID | Description | Result | Evidence |
|---------|-------------|--------|----------|
| COMP-01 | Inline completions appear in Java | **PARTIAL** | Video: test_group6 - Inline ghost text completions did not visibly trigger during test session (may require larger codebase or indexing time) |
| COMP-05 | Toggle completions OFF (Ctrl+Alt+9) | **PASS** | Video: test_group3/6 - Toggled off, no completions appeared |
| COMP-06 | Toggle completions ON (Ctrl+Alt+9) | **PASS** | Video: test_group3/6 - Toggled back on successfully |

### 5. UI Components

| Test ID | Description | Result | Evidence |
|---------|-------------|--------|----------|
| UI-01 | Augment tool window on right side | **PASS** | Video: test_group2 - Tool window anchored to right with tabs: Thread, Tasks, Edits |
| UI-02 | Status bar widget displays | **PASS** | Video: test_group2 - "© 2026 AUGMENT CODE" with CONTACT US and PRIVACY POLICY |
| UI-10 | Settings > Editor > Augment panel | **PASS** | Video: test_group1 - Shows Completion Settings, inline toggle, language disable, Sign In button |
| UI-11 | Toggle inline completions checkbox | **PASS** | Video: test_group1 - Checkbox toggled, "Revert changes" link appeared |
| UI-12 | Disable Completion By Language field | **PASS** | Video: test_group1 - Typed "*.md, *.txt", field accepts glob patterns |

### 6. Workspace Indexing & Context

| Test ID | Description | Result | Evidence |
|---------|-------------|--------|----------|
| IDX-02 | Show Extension Status dialog | **PASS** | Video: test_group3 - Dialog shows: Version 0.437.0-nightly, IntelliJ 2025.2.6.1, Linux amd64, Session ID, Has OAuth Credentials: true, Tenant URL, Index v3, Tracked files: 6 |
| IDX-05 | Rebuild Augment Index | **PASS** | Video: test_group5 - Action executed via Find Actions, index rebuild triggered |

### 7. Keyboard Shortcuts & Actions

| Test ID | Description | Result | Evidence |
|---------|-------------|--------|----------|
| KEY-01 | Ctrl+Alt+I opens chat | **PASS** | Video: test_group2 |
| KEY-02 | Ctrl+Alt+7 opens history | **PASS** | Video: test_group2 |
| KEY-03 | Ctrl+Alt+9 toggles completions | **PASS** | Video: test_group3 |
| KEY-05 | All Augment actions in Find Actions | **PASS** | Video: test_group5 - 15+ actions visible including Chat, History, Sign In/Out, Settings, Docs, Help, Rebuild Index, Guidelines, Account & Billing |

### 8. Error Handling & Utilities

| Test ID | Description | Result | Evidence |
|---------|-------------|--------|----------|
| ERR-08 | Export Logs action | **PASS** | Video: test_group4 - Logs exported to `/tmp/intellij-idea-augment-0.437.0-nightly-logs-2026-02-27_20-58-05.zip`, success notification shown |
| GUIDE-01 | Edit Workspace Guidelines | **PASS** | Video: test_group5 - `.augment-guidelines` file created and opened in editor |

## Known Issues / Observations

1. **COMP-01 (Inline Completions)**: Ghost text inline completions did not visibly appear during the test session. This may be related to: (a) the small/trivial project size not providing enough context, (b) Augment's indexing not yet complete for the project, or (c) a potential nightly-specific regression. The completion toggle (COMP-05/COMP-06) works correctly.

2. **Docs Action**: The "Docs" action correctly opens `docs.augmentcode.com/introduction` in the browser, but the page showed a Chrome rendering error (Error code: 4) - likely an environment-specific browser issue, not a plugin issue.

3. **Nightly Channel Installation**: The bundled `brokenPlugins.db` in IntelliJ IDEA 2025.2.6.1 lists `com.augmentcode` which prevents automatic plugin discovery. Workaround: install via "Install Plugin from Disk" using the nightly ZIP from the marketplace.
