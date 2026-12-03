# 📁 Full Project Tree

> Click any folder or file below to open its source code directly on GitHub.

<pre>
<a href="https://github.com/SAADX25/cortex-manager">Cortex Manager/</a>
│
├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/package.json">package.json</a>                       # Project metadata, dependencies & npm scripts
├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/package-lock.json">package-lock.json</a>                  # Locked dependency versions
├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/Start-Cortex-Manager.cmd">Start-Cortex-Manager.cmd</a>           # Windows double-click app launcher
├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/README.md">README.md</a>                          # Full project tree & repository map
├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/PROPOSED_CHANGES.md">PROPOSED_CHANGES.md</a>                # Reviewed Arabic server layout proposal
├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/CONTRIBUTING.md">CONTRIBUTING.md</a>                    # Development, check & localization guide
├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/.gitignore">.gitignore</a>                         # Excluded local state, binaries & local tests
├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/.prettierrc.json">.prettierrc.json</a>                   # Prettier formatting rules
├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/.prettierignore">.prettierignore</a>                    # Files excluded from Prettier formatting
├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/.editorconfig">.editorconfig</a>                      # Shared editor indentation & line-ending rules
├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/.gitattributes">.gitattributes</a>                     # Consistent Git line endings & text attributes
│
├── 📁 <a href="https://github.com/SAADX25/cortex-manager/tree/main/.github">.github/</a>                           # GitHub Actions automation
│   └── 📁 <a href="https://github.com/SAADX25/cortex-manager/tree/main/.github/workflows">workflows/</a>                     # Manual CI & server redesign workflows
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/.github/workflows/desktop-build.yml">desktop-build.yml</a>          # Manual Windows desktop package build
│       └── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/.github/workflows/discord-setup.yml">discord-setup.yml</a>          # Manual preview & confirmed server rebuild
│
├── 📁 <a href="https://github.com/SAADX25/cortex-manager/tree/main/assets">assets/</a>                            # Static bundled runtime assets
│   └── 📁 <a href="https://github.com/SAADX25/cortex-manager/tree/main/assets/welcome">welcome/</a>                       # Fonts & licenses for welcome/kick PNG cards
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/assets/welcome/NotoSans.ttf">NotoSans.ttf</a>               # Latin UI & card font
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/assets/welcome/NotoSansArabic.ttf">NotoSansArabic.ttf</a>         # Arabic card font
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/assets/welcome/NotoEmoji.ttf">NotoEmoji.ttf</a>              # Emoji fallback font
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/assets/welcome/OFL-Latin.txt">OFL-Latin.txt</a>              # SIL Open Font License (Latin)
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/assets/welcome/OFL-Arabic.txt">OFL-Arabic.txt</a>             # SIL Open Font License (Arabic)
│       └── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/assets/welcome/OFL-Emoji.txt">OFL-Emoji.txt</a>              # SIL Open Font License (Emoji)
│
├── 📁 <a href="https://github.com/SAADX25/cortex-manager/tree/main/deploy">deploy/</a>                            # Discloud hosting documentation & templates
│   ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/deploy/Discloud.md">Discloud.md</a>                    # Bilingual Discloud deployment & hosting guide
│   └── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/deploy/ENVIRONMENT.example">ENVIRONMENT.example</a>            # Required hosting environment variables template
│
├── 📁 <a href="https://github.com/SAADX25/cortex-manager/tree/main/desktop">desktop/</a>                           # Windows desktop launcher & dashboard UI
│   ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/ModernLauncher.cs">ModernLauncher.cs</a>              # C# Edge app-mode window & Node lifecycle host
│   ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/Launch.ps1">Launch.ps1</a>                     # Builds & launches CortexManager.exe
│   ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/Create-Icon.ps1">Create-Icon.ps1</a>                # Generates application icon (CortexManager.ico)
│   ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/CredentialVault.ps1">CredentialVault.ps1</a>            # Windows DPAPI token protection helper
│   ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/README.ar.md">README.ar.md</a>                   # Arabic Windows desktop user guide
│   │
│   └── 📁 <a href="https://github.com/SAADX25/cortex-manager/tree/main/desktop/web">web/</a>                           # Modern bilingual dashboard frontend
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/index.html">index.html</a>                 # Single-page app shell & SVG icon sprite
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/styles.css">styles.css</a>                 # Dashboard theme, layout & RTL/LTR styles
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/favicon.svg">favicon.svg</a>                # App window & browser tab icon
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/app.js">app.js</a>                     # Main dashboard controller & server inspectors
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/i18n.js">i18n.js</a>                    # Runtime Arabic/English switcher & DOM translator
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/desktop-ui.js">desktop-ui.js</a>              # Local UI density & appearance preferences
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/arrange.js">arrange.js</a>                 # Drag-and-drop channel & role ordering
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/designer.js">designer.js</a>                # Custom blueprint designer & template editor
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/role-translation.js">role-translation.js</a>        # Conservative Arabic-to-English role name drafts
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/workspace-drafts.js">workspace-drafts.js</a>        # Client-side autosave & multi-edit draft store
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/workbench-ui.js">workbench-ui.js</a>            # Batch change review & execution workbench
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/social-ui.js">social-ui.js</a>               # Social notification sources & manual post UI
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/welcome-ui.js">welcome-ui.js</a>              # Welcome, farewell & kick card configuration UI
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/ticket-ui.js">ticket-ui.js</a>               # Support tickets settings & panel preview UI
│       ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/deployment-ui.js">deployment-ui.js</a>           # Central Discloud ZIP builder & download page
│       │
│       └── 📁 <a href="https://github.com/SAADX25/cortex-manager/tree/main/desktop/web/locales">locales/</a>                   # Bilingual translation catalogs
│           ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/locales/ar.js">ar.js</a>                  # Arabic interface messages
│           ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/locales/en.js">en.js</a>                  # English interface messages
│           └── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/desktop/web/locales/patterns.js">patterns.js</a>            # Dynamic legacy counter & label patterns
│
├── 📁 <a href="https://github.com/SAADX25/cortex-manager/tree/main/docs">docs/</a>                              # Technical architecture documentation
│   └── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/docs/ARCHITECTURE.md">ARCHITECTURE.md</a>                # Runtime boundaries, flows & module map
│
├── 📁 <a href="https://github.com/SAADX25/cortex-manager/tree/main/scripts">scripts/</a>                           # Maintenance & packaging scripts
│   ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/scripts/build-discloud.mjs">build-discloud.mjs</a>             # CLI entrypoint to build Discloud ZIP archive
│   └── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/scripts/check.mjs">check.mjs</a>                      # Offline syntax, formatting & localization check
│
└── 📁 <a href="https://github.com/SAADX25/cortex-manager/tree/main/src">src/</a>                               # Core Node.js backend, Discord API & hosted bot
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/api.mjs">api.mjs</a>                        # Serialized Discord REST client & rate-limit queue
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/gateway.mjs">gateway.mjs</a>                    # Discord Gateway WebSocket & reconnect manager
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/cli.mjs">cli.mjs</a>                        # CLI for snapshot, preview & confirmed rebuild
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/desktop-server.mjs">desktop-server.mjs</a>             # Authenticated loopback HTTP bridge for desktop UI
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/desktop-worker.mjs">desktop-worker.mjs</a>             # Isolated Discord worker receiving secrets via stdin
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/credentials.mjs">credentials.mjs</a>                # DPAPI-backed local credential vault wrapper
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/server-profiles.mjs">server-profiles.mjs</a>            # Local saved Discord server cards & icon cache
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/workspace-store.mjs">workspace-store.mjs</a>            # Persistent per-server local draft storage
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/editor.mjs">editor.mjs</a>                     # Single-entity reviewed channel/role/guild editor
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/batch-editor.mjs">batch-editor.mjs</a>               # Sequential multi-change review & apply engine
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/role-grants.mjs">role-grants.mjs</a>                # Reviewed single-member role grant & removal
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/member-counts.mjs">member-counts.mjs</a>              # Read-only guild & per-role member count queries
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/messages.mjs">messages.mjs</a>                   # Reviewed bot messages & ticket panel publishing
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/message-image.mjs">message-image.mjs</a>              # Message image attachment validation & hashing
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/permissions.mjs">permissions.mjs</a>                # Permission bitfields, hierarchy & overwrite rules
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/permission-simulator.mjs">permission-simulator.mjs</a>       # Read-only effective channel permission simulator
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/design.mjs">design.mjs</a>                     # Default Arabic server design & role migration map
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/design-presets.mjs">design-presets.mjs</a>             # Five bilingual server layout templates
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/custom-design.mjs">custom-design.mjs</a>              # Custom blueprint schema & validation rules
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/plan.mjs">plan.mjs</a>                       # Redesign diff planner & Markdown preview renderer
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/rebuild.mjs">rebuild.mjs</a>                    # Guarded create, migrate & delete rebuild engine
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/safety.mjs">safety.mjs</a>                     # Protection policy, approval hashes & write allowlist
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/hosted-bot.mjs">hosted-bot.mjs</a>                 # Standalone Discloud bot entrypoint & recovery loop
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/deployment-package.mjs">deployment-package.mjs</a>         # Shared Discloud ZIP builder & verification report
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/social-package.mjs">social-package.mjs</a>             # Hosted archive allowlist & discloud.config writer
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/social-config.mjs">social-config.mjs</a>              # Social feeds validation & atomic config store
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/social-engine.mjs">social-engine.mjs</a>              # Sequential social polling & durable delivery dedupe
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/social-providers.mjs">social-providers.mjs</a>           # YouTube, Kick, Instagram & TikTok feed fetchers
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/social-links.mjs">social-links.mjs</a>               # Manual media link preview & confirmation flow
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/youtube-source.mjs">youtube-source.mjs</a>             # YouTube @handle resolver & channel ID validation
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/instagram-rss.mjs">instagram-rss.mjs</a>              # Instagram RSS.app XML feed parser & validator
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/instagram-thumbnail.mjs">instagram-thumbnail.mjs</a>        # Public Instagram post thumbnail extractor
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/welcome-config.mjs">welcome-config.mjs</a>             # Welcome, farewell & kick notification config store
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/welcome-engine.mjs">welcome-engine.mjs</a>             # Member join/leave event handler & delivery dedupe
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/welcome-assets.mjs">welcome-assets.mjs</a>             # Per-server welcome background image library
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/welcome-card.mjs">welcome-card.mjs</a>               # PNG welcome/farewell card renderer (@napi-rs/canvas)
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/welcome-card-style.mjs">welcome-card-style.mjs</a>         # Card visual style defaults & validation
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/kick-notifications.mjs">kick-notifications.mjs</a>         # Confirmed audit-log kick listener & reporter
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/kick-card.mjs">kick-card.mjs</a>                  # PNG kick notification card renderer
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/notification-locales.mjs">notification-locales.mjs</a>       # Arabic & English hosted notification templates
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/ticket-config.mjs">ticket-config.mjs</a>              # Support ticket configuration schema & store
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/ticket-engine.mjs">ticket-engine.mjs</a>              # Ticket commands, buttons & durable channel creation
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/ticket-intake.mjs">ticket-intake.mjs</a>              # Language picker & demographic intake modal flow
    ├── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/ticket-status.mjs">ticket-status.mjs</a>              # Components V2 ticket cards & status transitions
    └── 📄 <a href="https://github.com/SAADX25/cortex-manager/blob/main/src/ticket-locales.mjs">ticket-locales.mjs</a>             # Arabic & English support ticket copy & labels
</pre>
