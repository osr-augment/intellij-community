# Augment Code Plugin - Nightly Release Test Plan

## Plugin Details

| Field | Value |
|-------|-------|
| **Plugin ID** | `com.augmentcode` |
| **Plugin Name** | Augment: AI coding assistant for professionals |
| **Nightly Version** | 0.437.0-nightly (latest as of 2026-02-27) |
| **Stable Version** | 0.416.6-stable |
| **Vendor** | Augment Computing |
| **IDE Compatibility** | IntelliJ IDEA 2024.2 - 2026.1 (build 242.0 - 261.99999) |
| **Tested IDE** | IntelliJ IDEA Community Edition 2025.2.6.1 (build IC-252.28539.33) |
| **Dependencies** | `com.intellij.modules.platform`, `com.jetbrains.sh`, `org.jetbrains.plugins.terminal`, `com.intellij.modules.lang` |

## Features Summary (from plugin.xml and marketplace)

### Core Features
1. **AI Agent** - Autonomous task completion (features, bugs, refactoring, tests)
2. **Intelligent Chat with Smart Apply** - Codebase Q&A, multi-file edits, context awareness
3. **Code Completions** - Inline AI-powered completions (sub-100ms, multi-line, pattern recognition)
4. **Workspace Indexing** - Proprietary context engine for codebase understanding

### UI Components (from plugin.xml)
- **Augment Tool Window** (right-anchored, `AugmentChatToolWindowFactory`)
- **Status Bar Widget** (`AugmentStatusBarWidgetFactory`)
- **Settings Panel** (Settings > Editor > Augment)
- **Notification Groups** (`augment.plugin.updates`, `augment.notifications`)
- **Diff Extension** (Smart Paste, `SmartPasteDiffExtension`)

### Actions (from plugin.xml)
| Action | Shortcut | Description |
|--------|----------|-------------|
| Show Chat | `Ctrl+Alt+I` | Open the Augment Chat panel |
| Show History | `Ctrl+Alt+7` | Show conversation history |
| Toggle Completions | `Ctrl+Alt+9` | Enable/disable inline completions |
| Sign In | - | OAuth sign-in flow |
| Sign Out | - | Sign out of Augment |
| Plugin Settings | - | Open Augment settings |
| Export Logs | - | Export IntelliJ logs to zip |
| Show Extension Status | - | Debug status information |
| Edit Workspace Guidelines | - | Open workspace guidelines file |
| Rebuild Augment Index | - | Rebuild the local index |
| Generate Sync Report | - | Report of synced files and stats |
| Manage Account | - | Open account management in browser |
| Open Settings Webview | - | Open Augment settings webview |
| Show Docs | - | Open documentation |
| Show Help | - | Open help |
| Accept All | - | Accept all Smart Apply suggestions |
| Reject All | - | Reject all suggestions and close diff |

### Services (from plugin.xml)
- `AugmentSettings` - Application-level settings
- `AugmentIntegrationsConfig` - Integrations configuration (Jira, Linear, Notion, GitHub)
- `AugmentMcpOAuthService` - MCP OAuth authentication
- `HttpClientProvider` - Network client
- `PerformanceWatcherReporter` - Performance metrics
- `ClientMetricsReporter` - Client-side metrics
- `CrashDetectionService` - Crash detection
- `ChatMessagingService` - Chat/webview messaging
- `OnboardingSessionEventReporter` - Onboarding tracking
- `WorkspaceIndex` - File-based workspace indexing

### Integrations (from AugmentBundle.properties)
- Atlassian (Jira) - Server URL, Personal API Token, Username
- Notion - API Token
- Linear - API Token
- GitHub - API Token

### Recent Stable Changelog (v0.416.6-stable)
- Interrupt and send new message while agent is responding
- Hook messages displayed inline after each tool result
- Automatic conversation history summarization
- Copy request ID from "Generating response" indicator
- Improved OAuth support for MCP servers
- Re-authenticate button for MCP servers
- Updated onboarding experience with new home page
- Default repository and prompt mode options in code review settings
- Faster file discovery and indexing
- Reduced UI freezes and improved responsiveness
- Added support for JetBrains 2026.1 EAP

---

## Test Cases

### 1. Installation & Setup

| Test ID | Feature Area | Test Description | Expected Result | Priority |
|---------|-------------|------------------|-----------------|----------|
| INST-01 | Installation | Install Augment nightly plugin from Marketplace (nightly channel) | Plugin installs successfully, IDE prompts for restart | High |
| INST-02 | Installation | Install Augment nightly plugin from disk (ZIP file) | Plugin installs successfully after accepting third-party notice | High |
| INST-03 | Installation | Verify plugin version shows 0.436.0-nightly in Installed plugins list | Version number displayed correctly in Settings > Plugins > Installed | High |
| INST-04 | Installation | Restart IDE after plugin installation | IDE restarts cleanly, no errors in idea.log related to Augment | High |
| INST-05 | Installation | Verify plugin dependencies are satisfied (Shell Script, Terminal, Platform) | Plugin loads without dependency errors | High |
| INST-06 | Installation | Uninstall Augment plugin | Plugin removed cleanly, no residual UI elements after restart | Medium |
| INST-07 | Installation | Update from stable to nightly version | Update applied cleanly, settings preserved | Medium |
| INST-08 | Installation | Downgrade from nightly back to stable | Downgrade works, no data corruption | Low |

### 2. Authentication

| Test ID | Feature Area | Test Description | Expected Result | Priority |
|---------|-------------|------------------|-----------------|----------|
| AUTH-01 | Sign In | Click Sign In from Augment tool window or action | Browser opens to login.augmentcode.com with OAuth options | High |
| AUTH-02 | Sign In | Sign in via Google OAuth | Authentication completes, IDE shows signed-in state | High |
| AUTH-03 | Sign In | Sign in via Microsoft OAuth | Authentication completes, IDE shows signed-in state | High |
| AUTH-04 | Sign In | Sign in via GitHub OAuth | Authentication completes, IDE shows signed-in state | High |
| AUTH-05 | Sign In | Sign in via email/password | Authentication completes after email verification | High |
| AUTH-06 | Sign In | OAuth callback is received by IDE (port 63342 built-in server) | `AugmentOAuthCallbackHandler` processes callback, user is authenticated | High |
| AUTH-07 | Sign Out | Execute Sign Out action | User signed out, status bar shows "Sign In" tooltip, chat shows sign-in prompt | High |
| AUTH-08 | Sign In | Sign in with invalid/expired credentials | Error dialog shown with guidance (network config docs link) | Medium |
| AUTH-09 | Sign In | Re-authenticate after token expiry | Seamless re-authentication flow | Medium |
| AUTH-10 | Sign In | Sign in behind a corporate proxy/firewall | Error message includes firewall guidance and network config link | Medium |
| AUTH-11 | Authentication | Verify MCP OAuth flow for MCP servers | `AugmentMcpOAuthCallbackHandler` processes MCP OAuth correctly | Low |
| AUTH-12 | Authentication | Click "Manage Account" action | Browser opens Augment account management page | Low |

### 3. Chat / Agent

| Test ID | Feature Area | Test Description | Expected Result | Priority |
|---------|-------------|------------------|-----------------|----------|
| CHAT-01 | Chat UI | Open Augment Chat via Ctrl+Alt+I | Augment tool window opens on the right side with chat interface | High |
| CHAT-02 | Chat UI | Send a simple message in chat | Message sent, response streamed back with context-aware answer | High |
| CHAT-03 | Chat UI | Ask a question about the current codebase | Response references relevant files and code from the project | High |
| CHAT-04 | Agent | Use agent to build a feature (e.g., "add a new method to this class") | Agent creates/modifies files with proper code | High |
| CHAT-05 | Agent | Use agent to fix a bug | Agent investigates and proposes a fix with full context | High |
| CHAT-06 | Agent | Use agent to write tests | Agent generates comprehensive test suite | High |
| CHAT-07 | Agent | Use agent to refactor code | Agent modernizes code while maintaining functionality | High |
| CHAT-08 | Chat UI | Verify chat history via Ctrl+Alt+7 | History panel opens showing past conversations | High |
| CHAT-09 | Chat UI | Switch between Chat and History tabs | Tab switching works, content loads correctly | Medium |
| CHAT-10 | Smart Apply | Use Smart Apply to apply code suggestion from chat | Code changes applied in editor, diff viewer shows changes | High |
| CHAT-11 | Smart Apply | Click "Accept All" on Smart Apply diff | All suggestions applied to file(s) | High |
| CHAT-12 | Smart Apply | Click "Reject All" on Smart Apply diff | All suggestions rejected, diff viewer closes | High |
| CHAT-13 | Chat | Multi-file edit via chat | Changes coordinated across multiple files | High |
| CHAT-14 | Chat | Verify context awareness (current file, recent changes) | Chat responses reference the currently open file and recent edits | Medium |
| CHAT-15 | Agent | Interrupt agent while it is responding and send a new message | Agent stops, new message is processed | Medium |
| CHAT-16 | Chat | Verify automatic conversation history summarization for long conversations | Long conversations are summarized automatically | Medium |
| CHAT-17 | Chat | Copy request ID from "Generating response" indicator | Request ID copied to clipboard | Medium |
| CHAT-18 | Chat | Chat input supports Cmd/Ctrl+Backspace for text deletion | Text deleted properly without input corruption | Medium |
| CHAT-19 | Chat | Mentions menu in chat (@ symbol) | Mentions menu appears; Enter key does not accidentally send message | Medium |
| CHAT-20 | Chat | Verify chat settings changes take effect immediately | No conversation restart needed for settings changes | Medium |
| CHAT-21 | Chat | Chat window resize with infinite scroll | No visual glitches when resizing | Low |
| CHAT-22 | Chat | Verify thinking details display after reloading a conversation | Thinking details not missing after reload | Low |
| CHAT-23 | Chat | Hook messages displayed inline after each tool result | Hook messages render correctly for nested tool calls | Low |
| CHAT-24 | Chat | Verify token counting accuracy for conversation context | Token count reflects actual context usage | Low |
| CHAT-25 | Chat | Context-aware status messages during response generation | Status messages update based on agent activity | Low |

### 4. Code Completions

| Test ID | Feature Area | Test Description | Expected Result | Priority |
|---------|-------------|------------------|-----------------|----------|
| COMP-01 | Completions | Start typing in a Java file; verify inline completions appear | AI-powered completion suggestions shown inline in editor | High |
| COMP-02 | Completions | Accept a completion suggestion (Tab key) | Suggestion inserted into editor | High |
| COMP-03 | Completions | Dismiss a completion suggestion (Escape key) | Suggestion dismissed, no text inserted | High |
| COMP-04 | Completions | Verify multi-line completions | Complete entire functions and code blocks suggested | High |
| COMP-05 | Completions | Toggle completions off via Ctrl+Alt+9 | Status bar shows "Automatic completions are off" tooltip | High |
| COMP-06 | Completions | Toggle completions on via Ctrl+Alt+9 | Inline completions resume | High |
| COMP-07 | Completions | Verify completions work in Kotlin files | Inline completions appear for Kotlin code | Medium |
| COMP-08 | Completions | Verify completions work in Python files (if PyCharm CE) | Language support across major languages | Medium |
| COMP-09 | Completions | Verify completion latency is sub-100ms | No noticeable delay in completion appearance | Medium |
| COMP-10 | Completions | Verify completions learn from codebase patterns | Suggestions match project conventions and patterns | Medium |
| COMP-11 | Completions | Disable completions for specific file types (e.g., *.md) | Completions disabled for configured extensions | Medium |
| COMP-12 | Completions | Verify completions work alongside IntelliJ native completions | No conflicts between Augment and IntelliJ completions | Medium |
| COMP-13 | Completions | Verify completions do not appear during IME composition/dictation | No autocomplete during input method composition | Low |
| COMP-14 | Completions | Trigger explicit completion via Code > Code Completion menu | Augment completion invoked manually even when auto-completions are off | Low |
| COMP-15 | Completions | Verify `AugmentCompletionElementManipulator` ordering (order="first") | Augment completions appear before other inline completion providers | Low |

### 5. UI Components

| Test ID | Feature Area | Test Description | Expected Result | Priority |
|---------|-------------|------------------|-----------------|----------|
| UI-01 | Tool Window | Verify Augment tool window appears in right sidebar | Tool window with Augment icon accessible on right side | High |
| UI-02 | Status Bar | Verify Augment status bar widget displays | Widget shows in bottom status bar with appropriate icon/tooltip | High |
| UI-03 | Status Bar | Status bar shows "Sign In" when not authenticated | Tooltip reads "Sign In" | High |
| UI-04 | Status Bar | Status bar shows "Toggle Augment Chat" when authenticated | Tooltip reads "Toggle Augment Chat" | High |
| UI-05 | Status Bar | Status bar shows "Generating completion" during completion generation | Tooltip updates to indicate active completion | Medium |
| UI-06 | Status Bar | Status bar shows "Cannot connect to Augment" on connection failure | Tooltip indicates connection issue | Medium |
| UI-07 | Status Bar | Status bar shows "This repository is not allowed" for blocked repos | Tooltip indicates repository restriction | Low |
| UI-08 | Status Bar | Status bar shows "Initializing Augment" during startup | Tooltip indicates initialization in progress | Low |
| UI-09 | Status Bar | Click status bar widget to toggle chat | Chat panel opens/closes | Medium |
| UI-10 | Settings | Open Settings > Editor > Augment | Augment settings panel displayed correctly | High |
| UI-11 | Settings | Toggle "Provide automatic inline completions" checkbox | Setting persisted and takes effect | High |
| UI-12 | Settings | Configure "Disable Completion By Language" (e.g., *.js, *.ts) | Completions disabled for specified extensions | Medium |
| UI-13 | Settings | Access Debug Settings > Model Name | Debug model name field visible and editable | Low |
| UI-14 | Notifications | Verify `augment.plugin.updates` notification group (STICKY_BALLOON) | Plugin update notifications appear as sticky balloons | Medium |
| UI-15 | Notifications | Verify `augment.notifications` notification group (BALLOON) | Standard notifications appear as balloons | Medium |
| UI-16 | Settings Webview | Open Settings webview action | Augment settings webview opens correctly | Medium |
| UI-17 | Onboarding | Verify updated onboarding home page experience | New onboarding flow displayed for first-time users | Medium |

### 6. Workspace Indexing & Context

| Test ID | Feature Area | Test Description | Expected Result | Priority |
|---------|-------------|------------------|-----------------|----------|
| IDX-01 | Indexing | Open a project and verify Augment indexing starts | Indexing activity visible in status bar or logs | High |
| IDX-02 | Indexing | View Extension Status (Show Extension Status action) | Status dialog shows plugin version, session ID, auth status, context stats | High |
| IDX-03 | Indexing | Verify files from IntelliJ index count in Extension Status | "Files from IntelliJ Index" shows correct count | Medium |
| IDX-04 | Indexing | Verify tracked files (blobs indexed) count | "Tracked files" count increases as indexing progresses | Medium |
| IDX-05 | Indexing | Rebuild Augment Index action | Index rebuilds successfully without IDE freeze | Medium |
| IDX-06 | Indexing | Generate Sync Report | Report shows synced files and statistics | Medium |
| IDX-07 | Indexing | Verify `.gitignore` pattern matching (including filenames with three+ consecutive dots) | Files matching gitignore patterns excluded from indexing | Medium |
| IDX-08 | Indexing | Close project during active indexing | IDE does not freeze (`fixed IDE freeze when closing a project during active indexing`) | Medium |
| IDX-09 | Indexing | Verify faster file discovery and indexing (performance improvement) | Indexing completes in reasonable time for large projects | Low |
| IDX-10 | Indexing | Verify VFS listener for file changes (`AugmentVFSListener`) | File changes in project are detected and re-indexed | Low |
| IDX-11 | Indexing | Verify editor focus listener updates context | Opening a file updates Augment's context awareness | Low |

### 7. Integrations

| Test ID | Feature Area | Test Description | Expected Result | Priority |
|---------|-------------|------------------|-----------------|----------|
| INT-01 | Integrations | Open Augment Integrations settings | Settings panel shows Atlassian, Notion, Linear, GitHub sections | Medium |
| INT-02 | Integrations | Configure Atlassian (Jira) integration with Server URL + API token | Integration connects and provides context to chat/agent | Medium |
| INT-03 | Integrations | Configure Notion integration with API token | Notion content available as context | Low |
| INT-04 | Integrations | Configure Linear integration with API token | Linear issues available as context | Low |
| INT-05 | Integrations | Configure GitHub integration with API token | GitHub context available to chat/agent | Low |
| INT-06 | MCP | Verify improved OAuth support for MCP servers (including custom client IDs) | MCP OAuth flow completes with custom client IDs | Low |
| INT-07 | MCP | Re-authenticate button for MCP servers | Re-authenticate button appears and works for expired credentials | Low |

### 8. Terminal Integration

| Test ID | Feature Area | Test Description | Expected Result | Priority |
|---------|-------------|------------------|-----------------|----------|
| TERM-01 | Terminal | Verify agent can use terminal tool for commands | Agent executes terminal commands during task completion | High |
| TERM-02 | Terminal | Terminal tool closes stdin by default | Commands complete without hanging on stdin | Medium |
| TERM-03 | Terminal | Agent handles terminal errors/timeouts gracefully | Agent does not get stuck on "Generating response" after terminal issues | Medium |

### 9. Workspace Guidelines

| Test ID | Feature Area | Test Description | Expected Result | Priority |
|---------|-------------|------------------|-----------------|----------|
| GUIDE-01 | Guidelines | Execute "Edit Workspace Guidelines for Augment" action | Workspace guidelines file opens for editing | Medium |
| GUIDE-02 | Guidelines | Navigation to rules and memories from chat | Links in chat navigate to correct files | Medium |

### 10. Error Handling & Edge Cases

| Test ID | Feature Area | Test Description | Expected Result | Priority |
|---------|-------------|------------------|-----------------|----------|
| ERR-01 | Error Handling | Disconnect network while Augment is active | Graceful degradation, "Cannot connect to Augment" status | High |
| ERR-02 | Error Handling | Reconnect network after disconnection | Augment reconnects; conversation state loads properly | High |
| ERR-03 | Error Handling | Open a very large file (>2500KB) and trigger completions | Completions work or gracefully decline without crash | Medium |
| ERR-04 | Error Handling | Chat message exceeds model context length | Error message: "The input exceeds the model provider's context length limit" | Medium |
| ERR-05 | Error Handling | Sentry error reporting (`SentryErrorReportSubmitter`) | Plugin errors reported via "Report to Augment" action | Medium |
| ERR-06 | Error Handling | Crash detection on IDE shutdown/crash (`CrashDetectionService`) | Crash detected and reported on next startup | Low |
| ERR-07 | Error Handling | Verify network retry logic for transient API errors | Transient errors retried automatically | Medium |
| ERR-08 | Error Handling | Export Logs action | All IntelliJ log files exported to zip with correct filename | Medium |
| ERR-09 | Edge Case | Multiple projects open simultaneously | Augment works correctly across multiple project windows | Medium |
| ERR-10 | Edge Case | Open project with no files (empty project) | Augment handles gracefully, no errors | Low |
| ERR-11 | Edge Case | Project with binary files only | Indexing completes without errors | Low |
| ERR-12 | Settings | Settings fail to load after updating | Fixed: settings load correctly after plugin update | Medium |
| ERR-13 | Edge Case | Tilde (~) expansion in hook command paths | Tilde expands correctly to home directory | Low |
| ERR-14 | Edge Case | Multi-repo context dropdown | Dropdown updates correctly when switching repos | Medium |
| ERR-15 | Edge Case | Prompt enhancement removing Ask Mode badge | Ask Mode badge preserved after prompt enhancement | Low |
| ERR-16 | Performance | Verify reduced UI freezes and improved responsiveness | No noticeable UI freezes during normal operation | High |
| ERR-17 | Performance | Improved streaming performance in chat | Chat responses stream smoothly without memory spikes | Medium |
| ERR-18 | Performance | Reduced contention with the IDE | IDE remains responsive during Augment operations | Medium |

### 11. Keyboard Shortcuts & Actions

| Test ID | Feature Area | Test Description | Expected Result | Priority |
|---------|-------------|------------------|-----------------|----------|
| KEY-01 | Shortcuts | Ctrl+Alt+I opens chat | Chat panel opens | High |
| KEY-02 | Shortcuts | Ctrl+Alt+7 opens history | History panel opens | High |
| KEY-03 | Shortcuts | Ctrl+Alt+9 toggles completions | Completions toggled, status bar updated | High |
| KEY-04 | Shortcuts | Keyboard shortcuts scoped to focused context | No conflicts with IDE shortcuts outside Augment panels | Medium |
| KEY-05 | Actions | All Augment actions visible in Find Actions (Ctrl+Shift+A) | All 16+ actions listed when searching "Augment" | Medium |
| KEY-06 | Actions | "Create File from Augment Chat" action | New file created from chat code block | Medium |

### 12. Nightly-Specific Tests

| Test ID | Feature Area | Test Description | Expected Result | Priority |
|---------|-------------|------------------|-----------------|----------|
| NGHT-01 | Nightly | Verify nightly version installs via custom channel URL | Plugin installs from `https://plugins.jetbrains.com/plugins/nightly/24072` | High |
| NGHT-02 | Nightly | Verify nightly version number format (x.y.z-nightly) | Version displayed as "0.436.0-nightly" in plugin info | High |
| NGHT-03 | Nightly | Check for features not yet in stable (delta between 0.436.0-nightly and 0.416.6-stable) | Any new features/fixes in nightly but not stable are functional | High |
| NGHT-04 | Nightly | Verify nightly does not cause IDE instability | IDE runs stably with nightly plugin over extended use | High |
| NGHT-05 | Nightly | Verify nightly auto-update notifications | Plugin auto-update from nightly channel works | Medium |
| NGHT-06 | Nightly | Verify `augment.plugin.updates` sticky balloon notification | Update notifications displayed correctly for nightly channel | Medium |
| NGHT-07 | Nightly | Verify searchable options JAR works | Plugin settings searchable in IDE search | Low |

### 13. Compatibility Tests

| Test ID | Feature Area | Test Description | Expected Result | Priority |
|---------|-------------|------------------|-----------------|----------|
| COMPAT-01 | Compatibility | Plugin works with IntelliJ IDEA Community Edition 2025.2 | All features functional on CE | High |
| COMPAT-02 | Compatibility | Plugin works with IntelliJ IDEA Ultimate 2025.2 | All features functional on Ultimate | High |
| COMPAT-03 | Compatibility | Plugin works with IntelliJ IDEA 2026.1 EAP | No compatibility errors on EAP builds | Medium |
| COMPAT-04 | Compatibility | Plugin works with IntelliJ IDEA 2024.2 (minimum supported) | All features functional on minimum supported version | Medium |
| COMPAT-05 | Compatibility | No conflicts with other AI plugins (JetBrains AI, Cody, etc.) | Both plugins coexist without errors | Medium |
| COMPAT-06 | Compatibility | Plugin works in Remote Development mode | Plugin functions in remote dev scenarios | Low |
| COMPAT-07 | Compatibility | Out-of-process rendering notification | `notifications.outOfProcess` notification shown when applicable | Low |

---

## Test Execution Notes

### Prerequisites
1. IntelliJ IDEA Community or Ultimate Edition (2024.2+)
2. Java 21+ runtime
3. Network access to `login.augmentcode.com` and Augment API servers
4. Augment account (Indie, Standard, Max, or Enterprise plan)

### Environment Setup
1. Install IntelliJ IDEA from [jetbrains.com/idea/download](https://www.jetbrains.com/idea/download)
2. Install Augment nightly plugin:
   - Add custom plugin repository: `https://plugins.jetbrains.com/plugins/nightly/24072`
   - Or install from disk using the nightly ZIP from the marketplace
3. Restart IDE and complete OAuth sign-in

### Test Data
- Use a medium-sized Java/Kotlin project for indexing and completion tests
- Use a multi-module project for multi-repo context tests
- Have both small (<100 lines) and large (>10,000 lines) files available

### Reporting
- Log all test results with Pass/Fail/Blocked status
- Attach screenshots for UI-related failures
- Include `idea.log` excerpts for error-related failures
- Export Augment logs (via Export Logs action) for any Augment-specific issues
