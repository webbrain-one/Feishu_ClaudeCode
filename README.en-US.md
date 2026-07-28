# Claude Code UI

A Claude Code Web interface based on [gaccode.com](https://gaccode.com), providing a complete access experience for both desktop and mobile devices.

## ✨ Core Features

- **📱 Responsive Design** - Perfect support for desktop, tablet, and mobile devices.
- **💬 Intelligent Chat** - Real-time streaming conversations, supporting Claude Sonnet 4.5.
- **🖥️ Integrated Terminal** - Built-in Shell terminal for direct access to the Claude Code CLI.
- **📁 File Management** - Interactive file tree with syntax highlighting and real-time editing.
- **🔄 Git Integration** - View, stage, and commit changes, and switch branches.
- **🎯 Session Management** - Restore conversations, manage multiple sessions, and track history.
- **🤖 Feishu Integration** - Access Feishu bots via HTTP Webhook mode, supporting private and group chats.
  - **Important**: HTTP Webhook mode must be used (do not use WebSocket long connections).
  - Feishu Backend Config: Events & Callbacks → Subscription Method: "Send events to the developer server".
  - Webhook Address: `https://your-domain/webhook`
  - File sending/Markdown to Feishu Doc: Executed directly without preamble prompts.
  - Message and file request deduplication: Skips duplicate `message_id` and implements cooldown for repetitive file requests in short intervals.
  - Intelligent path resolution: Automatically handles relative, absolute, and complex paths to prevent duplicate path concatenation.
  - Paper Literature Retrieval: Intelligently searches for academic papers and automatically downloads PDFs.
- **👨‍🏫 AI Teacher Bot** - Bot-to-Bot collaboration mode.
  - Menu-guided development: Select project templates through interactive menus.
  - Automated app generation: One-click generation and deployment of frontend/full-stack apps.
  - Session persistence: Supports multi-turn conversations and context retention.
  - Dynamic port allocation: Automatically manages user project ports (starting from 57001).

## 🏗️ Tech Stack

- **Backend:** Node.js + Express + HTTP Webhook + Feishu SDK (@larksuiteoapi/node-sdk v1.55.0)
- **Frontend:** React 18 + Vite + CodeMirror + Tailwind CSS
- **Integration:** Claude CLI (gaccode 2.0.37) + SQLite session management
- **AI Teacher:** Python Flask + Session persistence (Port 33301)
- **Deployment:** Nginx + PM2 + SSL (Let's Encrypt)

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Configure environment variables (refer below)
cp .env.example .env

# Development mode (starts both frontend and backend)
npm run dev

# Production mode
npm run build && npm run server
```

## ⚡ Common Commands Cheat Sheet

```bash
# === Service Startup ===
npm run server          # Main API service (Port 33300, includes Feishu Webhook)
cd teacher && python app.py  # AI Teacher (Port 33301)

# === PM2 Production Deployment ===
pm2 start npm --name "claude-code-ui" -- run server  # Includes Feishu Webhook
cd teacher && pm2 start ecosystem.config.cjs
pm2 save && pm2 startup  # Set to start on boot

# === Service Management ===
pm2 status              # View service status
pm2 logs [service]      # View real-time logs
pm2 restart all         # Restart all services
pm2 stop all            # Stop all services
pm2 delete all          # Delete all services

# === Testing ===
npm run test            # Server tests
npm run test:feishu     # Feishu integration tests
cd teacher && python -m pytest tests/  # AI Teacher tests

# === Database Management ===
sqlite3 server/database/auth.db "SELECT * FROM feishu_sessions;"
node server/show-processes.js --simple  # View Claude child processes

# === Utility Scripts ===
node server/send-all-pdf.js <directory> <chat_id>  # Bulk send PDF files to Feishu

# === Log Viewing ===
tail -f /home/ccp/teacher/feishu_bot.log  # AI Teacher logs
pm2 logs --lines 100                       # All PM2 logs
```

## 🔧 Production Deployment

```bash
# PM2 Management
pm2 start npm --name "claude-code-ui" -- run server  # Main service (Port 33300)
pm2 start npm --name "feishu" -- run feishu         # Feishu WebSocket service
cd teacher && pm2 start ecosystem.config.cjs         # AI Teacher (Port 33301)
pm2 save

# Common PM2 Commands
pm2 status              # View all service statuses
pm2 logs [service]      # View service logs
pm2 restart all         # Restart all services
pm2 stop all            # Stop all services

# Nginx Config Example (WebSocket support)
server {
    server_name your-domain.com;

    location / {
        proxy_pass http://127.0.0.1:63080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
    }
}
```

## 📋 Environment Variables

```bash
PORT=33300                              # Main service port
CLAUDE_CLI_PATH=claude                  # CLI path
ANTHROPIC_BASE_URL=https://gaccode.com/claudecode
FeishuCC_App_ID=cli_xxx                 # Feishu app config (WebSocket mode)
FeishuCC_App_Secret=xxx
Github_Token=github_pat_xxx             # GitHub Personal Access Token (for repo ops, PR mgmt, etc.)
DEEPSEEK_API_KEY=sk-xxx                 # DeepSeek API (for conversation summaries)
```

**Authentication Configuration Notes:**
- Claude authentication token is automatically read from `~/.claudecode/config` (requires `claude` CLI login first).
- GitHub Token: Configured via system environment variable `Github_Token`, used for Git repository operations and API calls.
- DeepSeek API Key: Used for the conversation summary feature.

## 🤖 Feishu Integration

- **WebSocket Long Connection Mode** (Stable, Real-time), supports private and group chats.
- Automatically creates independent session directories and Git repositories (`./feicc/user-{open_id}/`).
- Persists session history, supporting multi-turn conversation context.
- Direct response in private chats; requires @bot in group chats.

**Start Feishu Service:**
```bash
pm2 start npm --name "feishu" -- run feishu
pm2 logs feishu  # View logs
```

**Check Child Process Status:**
```bash
# Quick view (recommended)
node server/show-processes.js --simple

# Detailed information
node server/show-processes.js

# JSON format
node server/show-processes.js --json
```

### 🗂️ Working Directory Management (Important)

Each Feishu group chat is bound to a fixed working directory (`project_path`) stored in the database.

**Working Directory Protection Mechanism:**
- ✅ **cd command disabled** - Prevents runtime modification of the working directory to avoid state inconsistency.
- ✅ **Read-only principle** - `project_path` is determined at session creation and cannot be modified at runtime.
- ✅ **Sub-directory access** - Access sub-directories using relative paths (e.g., `ls subdir/`).

**Query Group Chat Working Directory:**
```bash
sqlite3 server/database/auth.db "SELECT conversation_id, project_path FROM feishu_sessions WHERE session_type='group';"
```

**Modify Working Directory (Requires manual database operation):**
```bash
# 1. Update database
sqlite3 server/database/auth.db "UPDATE feishu_sessions SET project_path = '/new/path' WHERE id = <session_id>;"

# 2. Move files
cp -r /old/path/* /new/path/

# 3. Restart service
pm2 restart feishu
```

### 📚 Paper Literature Retrieval Feature

The Feishu bot supports intelligent literature retrieval and PDF downloading via the `paper` command.

**Usage:**
```
paper {keyword}
```

**Workflow:**
1. Calls Claude to generate a literature review on the specified topic.
2. Returns a table of papers including author, year, paper name, citation count, journal, and Chinese translation.
3. Automatically downloads the paper PDF to the `./pdf` sub-directory of the current working directory.
4. Sends the successfully downloaded PDF file via Feishu message.

**Example:**
```
paper deep learning
paper application of reinforcement learning in robot control
```

**Technical Implementation:**
- Paper table parsing: `server/lib/paper-command-handler.js`
- PDF Downloader: `server/lib/paper-downloader.js`
- Python download script: `server/lib/download-paper.py`
- Supports multiple data sources including arXiv and Google Scholar.
- Concurrent downloads (up to 3) with an automatic retry mechanism.

**Notes:**
- Downloads may take 1-5 minutes depending on the number of papers and network conditions.
- Some papers may be unavailable due to access restrictions or copyright.
- PDF files are saved in the `pdf/` sub-directory of the session's working directory.

### 📤 Bulk PDF Send Tool

An independent command-line tool is provided to bulk send all PDF files from a specified directory to a Feishu chat.

**Usage:**
```bash
node server/send-all-pdf.js <directory> <chat_id>
```

**Example:**
```bash
# Send all PDFs to private chat (user open_id)
node server/send-all-pdf.js ./thinking-fast-slow-papers ou_a56e25820913cc1ee1e0ea35d9ffb497

# Send to group chat (group chat_id)
node server/send-all-pdf.js ./paper/lit/deep-learning/pdf oc_8623156bb41f217a3822aca12362b068
```

**Features:**
- Automatically scans all `.pdf` files in the directory.
- Displays file size and sending progress.
- Built-in rate limit protection (1.5s interval between files).
- Statistics on successful/failed sends.
- Automatically reads Feishu credentials from the database or environment variables.

**Notes:**
- Feishu app credentials (`FeishuCC_App_ID` and `FeishuCC_App_Secret`) must be configured first.
- Large or numerous files may take a significant amount of time.
- Ensure you have sufficient API call quotas.

### 📥 File Receiving Feature

When a user sends a file in the Feishu chat, the bot automatically downloads and saves it to the working directory.

**Supported File Types:**
- 📄 General files (PDF, Word, Excel, TXT, etc.)
- 🖼️ Images (PNG, JPG, GIF, etc.)
- 🎬 Video and audio files

**Usage:**
1. Send a file directly in the Feishu chat (drag and drop or click send).
2. The bot automatically downloads the file to the current session's working directory.
3. A confirmation message is received showing the filename, save path, and file size.

**Response Example:**
```
User: [sends report.pdf]

Bot: 📥 File received, downloading to working directory...

Bot: ✅ File saved to working directory:
📄 Filename: report.pdf
📂 Path: /home/ccp/feicc/user-ou_xxx/report.pdf
💾 Size: 1234.56 KB
```

**Technical Implementation:**
- File download: `server/lib/feishu-client.js:1170-1264`
  - `downloadFile()` - Download general files
  - `downloadImage()` - Download images
- Message handling: `server/lib/feishu-client.js:103-190`
- Feishu service integration: `server/feishu-ws.js:162-215`

**Notes:**
- File size is subject to Feishu API limits (typically 100MB per file).
- Image files are automatically given timestamped filenames (e.g., `image_1701234567890.png`).
- All files are saved to the session's independent working directory to ensure data isolation.

### 🔌 Bot-to-Bot Integration: AI Teacher ⭐ Important Bot Code

**Scenario:** Multiple Feishu bots collaborate in the same group. The AI Teacher acts as the entry point to guide the user, while "Xiao Liu" (the main bot) handles the actual development tasks.

**Architecture:**
```
User → AI Teacher (Menu guidance) → Xiao Liu API (Claude Code execution) → Group chat response
```

**Implementation:**
- AI Teacher calls Xiao Liu using an HTTP API (`/api/feishu-proxy/query`).
- Does not use the @ method (Feishu platform does not push messages between bots).
- Xiao Liu responds directly in the group after receiving the API request.

**AI Teacher Service Management:**
```bash
# Start service (Port 33301)
cd teacher && python app.py

# Or use PM2 for management
cd teacher && pm2 start ecosystem.config.cjs

# View logs
tail -f /home/ccp/teacher/feishu_bot.log
pm2 logs ai-teacher  # PM2 logs

# Run tests
cd teacher && python -m pytest tests/

# View configuration
cat teacher/port.csv      # Port allocation table
cat teacher/prompts.json  # Project template prompts
cat teacher/sessions.json # Session persistence data
```

**Technical Documentation:**
- [Bot-to-Bot Solution](docs/BOT_TO_BOT_SOLUTION.md)
- [AI Teacher Integration Code](docs/AI_TEACHER_INTEGRATION_CODE.md)
- [RCA Analysis](docs/RCA_BOT_TO_BOT_MESSAGE.md)

**Key Code Locations:**
- **Main Program:** `teacher/app.py` - Flask app entry point.
- **Message Handling:** `teacher/lib/ai_teacher_handler.py` - Menu and message routing.
- **Session Management:** `teacher/lib/session_manager.py` - Session persistence.
- **Feishu Client:** `teacher/lib/feishu_client.py` - API call encapsulation.
- **Xiao Liu API Endpoint:** `server/routes/feishu-proxy.js` - Bot-to-Bot interface.
- **Prompt Configuration:** `teacher/prompts.json`
  - Starting with `1/2` = Frontend Single Page App.
  - Starting with `3` = Full-stack App.
  - Domain rule: `https://s.linapp.fun/{user_pinyin}_{app_pinyin}.html`
  - File storage: `/mnt/www/{user_pinyin}_{app_pinyin}.html`

## 📂 Project Structure

```
/home/ccp/
├── server/                    # Backend core services
│   ├── index.js              # Main API server (Express + WebSocket)
│   ├── feishu-webhook.js     # Feishu Webhook handler (Deprecated)
│   ├── feishu-ws.js          # Feishu WebSocket service (Currently used)
│   ├── database/             # SQLite database
│   │   └── auth.db           # Session, message, and user data
│   ├── lib/                  # Core business logic
│   │   ├── feishu-client.js  # Feishu API wrapper
│   │   ├── feishu-session.js # Session management
│   │   ├── paper-command-handler.js  # Paper literature retrieval
│   │   ├── context-manager.js        # Hybrid context management
│   │   └── filter-claude-output.js   # Output filtering
│   └── routes/               # API routes
│       └── feishu-proxy.js   # Bot-to-Bot API endpoint
├── src/                      # React frontend source
├── dist/                     # Vite build output (Production)
├── feicc/                    # Feishu session workspace (Auto-created)
│   ├── user-*/               # Private chat working directory
│   └── group-*/              # Group chat working directory
├── teacher/                  # ⭐ AI Teacher Bot (Python Flask)
│   ├── app.py                # Flask app entry point
│   ├── lib/                  # Core modules
│   │   ├── ai_teacher_handler.py    # Message handling and menu routing
│   │   ├── session_manager.py       # Session persistence
│   │   └── feishu_client.py         # Feishu API client
│   ├── prompts.json          # Project template prompts
│   ├── port.csv              # Port allocation table
│   ├── sessions.json         # Session data persistence
│   └── tests/                # pytest tests
├── scripts/                  # Maintenance scripts
├── test/                     # Integration tests
├── docs/                     # Technical docs and RCA analysis
├── backups/                  # System backups (iptables, crontab)
├── logs/                     # Application logs
├── .claude/                  # Claude CLI configuration
├── .claude-logs/             # Claude temporary files (TMPDIR redirect)
└── .pm2/logs/                # PM2 service logs
```

## 🔗 Directory Coupling

**feicc/ directory:** Dynamically managed by the main application. An independent working directory and Git repository are automatically created for each Feishu conversation. The path is hardcoded in `server/lib/feishu-session.js` and must be moved together when migrating the project.

## 🔐 Git Management Rules

**Important: This project maintains only one Git repository.**

- ✅ **Sole Repository Location:** `/home/ccp/.git`
- ❌ **No Git in Sub-directories:** No independent Git repositories should be created in any sub-directories under `/home/ccp` (including `feicc/`, `server/`, `docs/`, etc.).
- 📤 **Push Rules:** All code commits and pushes must be performed through the root directory's Git repository.

**GitHub Configuration:**
```bash
# Remote Repository
Repository: https://github.com/7567491/Feishu_ClaudeCode.git

# Authentication
Use the system environment variable Github_Token for authentication
export Github_Token=github_pat_xxxxx

# Commit Example
git add .
git commit -m "feat: your commit message"
git push origin main
```

**Notes:**
- If `.git` files or directories are found in sub-directories, they should be deleted immediately.
- All code changes must be version-controlled under the `/home/ccp` directory.
- User session workspaces under the `feicc/` directory should not contain independent Git repositories.

## 🔄 Automated Maintenance

**Scheduled Cleanup:** Cron executes `scripts/cleanup-temp-files.sh` every day at 3:00 AM.
- Moves root directory iptables backups to `backups/`, keeping them for 7 days.
- Cleans up `.tmp*` temporary directories.
- Cleans up Claude CWD and `.lock` files.

**Manual Cleanup:** `bash /home/ccp/scripts/cleanup-temp-files.sh`

## 📝 File Generation Rules

All runtime files are automatically written to sub-directories to avoid polluting the root:
- **Database** → `server/database/auth.db`
- **Temporary Files** → `.claude-logs/` (via TMPDIR environment variable)
- **Logs** → `.pm2/logs/` or `logs/`
- **Backups** → `backups/` (Auto-archived)
- **Feishu Sessions** → `feicc/user-*/` or `feicc/group-*/`

**Exception:** `.claude.json` must be in the root directory (official Claude CLI requirement).

## 🛠️ Troubleshooting

```bash
# PM2 Service Management
pm2 status                            # Check all service statuses
pm2 logs claude-code-ui --lines 100   # Main service logs
pm2 logs feishu --lines 100           # Feishu service logs
pm2 logs ai-teacher --lines 100       # AI Teacher logs
pm2 restart all                       # Restart all services

# Check Claude child process status
node server/show-processes.js --simple

# Database Diagnostics
sqlite3 server/database/auth.db "SELECT * FROM feishu_sessions ORDER BY last_activity DESC LIMIT 10;"
sqlite3 server/database/auth.db "SELECT conversation_id, project_path FROM feishu_sessions WHERE session_type='group';"

# Check port occupancy
lsof -i :33300  # Main service
lsof -i :33301  # AI Teacher

# Clear expired sessions (Use with caution)
sqlite3 server/database/auth.db "UPDATE feishu_sessions SET claude_session_id = NULL WHERE last_activity < datetime('now', '-24 hours');"

# AI Teacher logs
tail -f /home/ccp/teacher/feishu_bot.log
```

## 🔧 Session Management & Stability Optimization ⭐ Latest

### Persistent Conversation Context Mechanism ✅ Verified

The system implements complete persistent conversation context through a **4-layer architecture**:

**Core Mechanism**
- ✅ **Database Layer**: SQLite stores `claude_session_id` and session metadata.
- ✅ **Session Management Layer**: Automatically creates/restores sessions with independent working directories (`./feicc/user-*/`).
- ✅ **Process Management Layer**: Uses Claude CLI's `--resume` parameter to restore historical context.
- ✅ **Message Flow Layer**: Supports dual mode with WebSocket + Proxy API.

**How it Works**
```bash
# First conversation
User Message → Create Session (claude_session_id = null)
             → spawn('claude', ['-p', 'prompt'])
             → Capture session_id → Save to database

# Subsequent conversations
User Message → Read Session (claude_session_id = 'abc-123')
             → spawn('claude', ['-p', '--resume=abc-123', 'prompt'])
             → Claude automatically loads historical context ✅
```

**Verification Results** (2025-11-28)
- ✅ Code implementation is complete (TDD test verified).
- ✅ Real Session ID records exist in the database.
- ✅ Current system success rate: **100%**.
- ✅ 27 active sessions, 5 with saved Session IDs.

### Process Lifecycle Management

Complete lifecycle management for Claude CLI child processes has been implemented:

**Signal Handling Enhancements**
- ✅ Fully handles process signals such as `SIGTERM`, `SIGINT`, and `SIGKILL`.
- ✅ Clear Chinese error prompts accurately reflecting the reason for termination.
- ✅ Process registration uses a pre-registration mechanism to eliminate race conditions.

**Session Recovery After Service Restart**
- ✅ Automatically cleans up expired `claude_session_id` (inactive for 24 hours) on startup.
- ✅ Verifies session validity at runtime and automatically handles invalid sessions.
- ✅ Database provides `clearOldClaudeSessionIds()` cleanup method.
- ✅ Invalid sessions are automatically cleaned, and a new session is created next time.

**Typical Fix Scenarios**
```bash
# Scenario 1: "SIGINT process interrupted by user" error in Feishu after PM2 restart
# Cause: Stale claude_session_id remaining in database
# Fix: Automatic cleanup on startup, no manual intervention needed

# Scenario 2: "exit code null" due to concurrent requests
# Cause: Race condition in process registration
# Fix: Pre-registration mechanism to ensure uniqueness

# Scenario 3: Success rate statistics showed 21.7%
# Cause: Mixed with historical data from a deprecated system
# Verification: Current system is actually running normally (100%)
```

### Related Technical Documents
- [RCA: Exit Code Null Error Analysis](docs/RCA_EXIT_CODE_NULL.md) - Race conditions and signal handling
- [RCA: SIGINT Error After Service Restart](docs/RCA_SIGINT_AFTER_RESTART.md) - Session lifecycle management
- [RCA: Server Restart Issue Analysis](docs/RCA_SERVER_RESTART_ISSUE.md) - Full diagnostic process
- [RCA: Success Rate 21.7% Analysis](docs/RCA_SUCCESS_RATE_21_PERCENT.md) - 5 Whys + TDD verification ⭐ New
- [Persistence Verification Report](test/VERIFICATION_SUMMARY.md) - Full TDD test verification
- [5 Whys Analysis](test/RCA_5_WHYS_ANALYSIS.md) - Detailed root cause analysis process

### Health Check Tools
```bash
# View all Claude child processes
node server/show-processes.js

# Check database session status
sqlite3 server/database/auth.db "SELECT conversation_id, claude_session_id, is_active FROM feishu_sessions;"

# View success rate statistics (Correct Method)
sqlite3 server/database/auth.db "
SELECT
  s.id,
  COUNT(CASE WHEN m.direction='incoming' THEN 1 END) as requests,
  COUNT(CASE WHEN m.direction='outgoing' THEN 1 END) as responses,
  ROUND(COUNT(CASE WHEN m.direction='outgoing' THEN 1 END) * 100.0 /
        NULLIF(COUNT(CASE WHEN m.direction='incoming' THEN 1 END), 0), 1) as rate
FROM feishu_sessions s
JOIN feishu_message_log m ON s.id = m.session_id
GROUP BY s.id
HAVING requests > 0
ORDER BY s.last_activity DESC
LIMIT 10;
"

# Manually clear expired sessions (Use with caution)
sqlite3 server/database/auth.db "UPDATE feishu_sessions SET claude_session_id = NULL WHERE claude_session_id IS NOT NULL;"
```

## 📄 Automatic Document Creation Feature

### Features

When a `.md` file in the `/home/ccp` directory is created or modified, the system will:
1. Automatically read the Markdown content.
2. Create a Feishu Cloud Document.
3. Convert Markdown format to Feishu Blocks.
4. **Automatically set public access permissions.**
5. Send the document link to the current Feishu conversation.

### Supported Markdown Formats

- ✅ Headings (H1-H3)
- ✅ Unordered and ordered lists
- ✅ Code blocks (with language highlighting)
- ✅ **Bold**, *Italic*, `inline code`
- ⏳ Tables (Planned)
- ⏳ Images (Planned)

### Usage Example

```bash
# 1. Start Feishu service
npm run feishu

# 2. Send a message in Feishu to establish a conversation
"hi"

# 3. Create or modify an md file
echo "# My Document\n\nThis is the content" > test.md

# 4. Feishu automatically receives:
# 📄 Document created: test
# 🔗 https://feishu.cn/docx/xxxxx
# ✅ Anyone can access via the link
```

### Configuration Options

```javascript
// server/feishu-ws.js
this.fileWatcher = new FeishuFileWatcher(watchPath, {
  enabled: true,              // Enable file monitoring
  sendAsDocument: true,       // true=Document, false=File attachment
  debounceDelay: 3000         // Debounce delay (ms)
});
```

### Permission Management

After creation, documents are automatically set to "Anyone with the link can view." This requires the following configurations in the Feishu Open Platform:
- ✅ `docx:document.create` - Create documents
- ✅ `drive:drive.permission` - Manage document permissions ⭐

### Related Documentation

- [Document Feature Description](docs/FEISHU_DOCUMENT_FEATURE.md)
- [Permission Issue RCA Analysis](docs/RCA_DOCUMENT_PERMISSION.md)
- [Final Verification Report](docs/FINAL_VERIFICATION_REPORT.md)
- [Execution Summary](docs/EXECUTION_SUMMARY.md)

---

## 📄 License

MIT License

## 🙏 Acknowledgments

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) - Official Anthropic CLI
- [gaccode.com](https://gaccode.com) - Claude Code proxy service
- Modified based on [@siteboon/claude-code-ui](https://github.com/siteboon/claudecodeui)

---

**Last Updated**: 2025-12-07
**Version**: v2.7 (Added file receiving feature + completed project documentation)
