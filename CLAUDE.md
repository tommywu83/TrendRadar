# CLAUDE.md - AI Assistant Guide for TrendRadar

> **Last Updated**: 2025-11-16
> **Project Version**: 3.0.5
> **For**: Claude Code and other AI assistants

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Repository Structure](#-repository-structure)
- [Key Technologies](#-key-technologies)
- [Configuration System](#-configuration-system)
- [Development Workflows](#-development-workflows)
- [Code Conventions](#-code-conventions)
- [Testing & Deployment](#-testing--deployment)
- [Common Tasks](#-common-tasks)
- [Important Files](#-important-files)
- [MCP Server](#-mcp-server)
- [Troubleshooting](#-troubleshooting)

---

## 🎯 Project Overview

**TrendRadar** is a lightweight, easy-to-deploy news aggregation tool that monitors hot topics across multiple Chinese platforms and sends customized notifications.

### Core Features

1. **Multi-Platform News Aggregation**: Supports 10+ platforms (Weibo, Zhihu, Douyin, Baidu, Bilibili, etc.)
2. **Smart Filtering**: Uses keyword frequency tracking from `config/frequency_words.txt`
3. **Multiple Notification Channels**: Feishu, DingTalk, WeChat Work, Telegram, Email, ntfy
4. **Three Report Modes**:
   - `daily`: Daily summary (all matching news + new additions)
   - `current`: Current rankings (latest ranking + new additions)
   - `incremental`: Only new matching news (push only when new items appear)
5. **MCP Server**: AI analysis support via Model Context Protocol
6. **Flexible Deployment**: GitHub Actions, Docker, or local Python

### Key Goals

- ✅ Lightweight and minimal dependencies
- ✅ 30-second deployment capability
- ✅ Zero-cost operation (using GitHub Actions)
- ✅ Privacy-first (self-hosted data)

---

## 📁 Repository Structure

```
TrendRadar/
├── main.py                      # Main crawler script (entry point)
├── index.html                   # GitHub Pages landing page
├── requirements.txt             # Python dependencies
├── pyproject.toml              # Project metadata & MCP package config
├── version                      # Current version number (3.0.5)
│
├── config/
│   ├── config.yaml             # Main configuration file ⭐
│   └── frequency_words.txt     # Keywords to track ⭐
│
├── mcp_server/                 # MCP Server for AI integration
│   ├── server.py               # FastMCP 2.0 implementation
│   ├── tools/                  # MCP tools
│   │   ├── data_query.py       # News data query tools
│   │   ├── analytics.py        # Analytics and trending analysis
│   │   ├── search_tools.py     # Search and filter tools
│   │   ├── config_mgmt.py      # Configuration management
│   │   └── system.py           # System management tools
│   ├── services/               # Business logic
│   │   ├── data_service.py     # Data fetching and storage
│   │   ├── parser_service.py   # Data parsing
│   │   └── cache_service.py    # Caching layer
│   └── utils/                  # Utilities
│       ├── errors.py           # Custom exceptions
│       ├── validators.py       # Input validation
│       └── date_parser.py      # Date/time utilities
│
├── docker/                     # Docker deployment
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── docker-compose-build.yml
│   ├── .env                    # Docker environment template
│   ├── entrypoint.sh           # Container startup script
│   └── manage.py               # Docker management CLI
│
├── .github/
│   └── workflows/
│       ├── crawler.yml         # Main crawler workflow (runs hourly)
│       └── docker.yml          # Docker build/publish workflow
│
├── setup-windows.bat           # Windows MCP setup script
├── setup-windows-en.bat        # Windows MCP setup (English)
├── setup-mac.sh                # macOS MCP setup script
├── start-http.bat              # Start MCP HTTP server (Windows)
├── start-http.sh               # Start MCP HTTP server (Mac/Linux)
│
├── _image/                     # Project images/banners
│
└── output/                     # Generated data (created at runtime)
    ├── data/                   # Raw news data (JSON)
    ├── reports/                # Generated HTML reports
    └── push_record.json        # Push history tracking
```

---

## 🛠 Key Technologies

### Primary Stack

- **Python**: 3.10+ (main language)
- **YAML**: Configuration management
- **JSON**: Data storage and API responses
- **HTML**: Static report generation

### Core Dependencies

```python
requests>=2.32.5,<3.0.0    # HTTP requests for news fetching
pytz>=2025.2,<2026.0       # Timezone handling (Beijing time)
PyYAML>=6.0.3,<7.0.0       # YAML config parsing
fastmcp>=2.12.0,<2.14.0    # MCP server framework
websockets>=13.0,<14.0     # WebSocket support for MCP
```

### External APIs

- **NewsNow API**: Data source from [newsnow](https://github.com/ourongxing/newsnow) project
  - API endpoint: `https://api.newsnow.workers.dev/`
  - Platforms available: See `config.yaml` → `platforms` section

---

## ⚙️ Configuration System

### Main Configuration: `config/config.yaml`

This is the **heart of the application**. Key sections:

#### 1. Application Settings
```yaml
app:
  version_check_url: "https://raw.githubusercontent.com/sansan0/TrendRadar/refs/heads/master/version"
  show_version_update: true
```

#### 2. Crawler Settings
```yaml
crawler:
  request_interval: 1000        # Request delay in milliseconds
  enable_crawler: true          # Master switch for crawling
  use_proxy: false              # Enable proxy (for restricted networks)
  default_proxy: "http://127.0.0.1:10086"
```

#### 3. Report Mode ⭐
```yaml
report:
  mode: "daily"                 # Options: "daily"|"incremental"|"current"
  rank_threshold: 5             # Highlight threshold for rankings
```

**Mode Comparison**:
- `daily`: Best for daily summaries, shows all day's matches
- `incremental`: Best for real-time monitoring, only pushes new items
- `current`: Best for current rankings snapshot

#### 4. Notification Settings
```yaml
notification:
  enable_notification: true
  push_window:                  # Optional time-window control
    enabled: false
    time_range:
      start: "20:00"            # Beijing time
      end: "22:00"
    once_per_day: true
  webhooks:
    feishu_url: ""             # Fill in GitHub Secrets, NOT here!
    telegram_bot_token: ""
    # ... other notification channels
```

⚠️ **Security Warning**: Never commit webhook URLs to `config.yaml`. Use GitHub Secrets instead!

#### 5. Platform Weights
```yaml
weight:
  rank_weight: 0.6             # Ranking importance (must sum to 1.0)
  frequency_weight: 0.3        # Frequency importance
  hotness_weight: 0.1          # Hotness importance
```

#### 6. Platforms Configuration
```yaml
platforms:
  - id: "zhihu"                # Must match API platform ID
    name: "知乎"                # Display name (changeable)
  - id: "weibo"
    name: "微博"
  # ... 10+ more platforms
```

### Keyword Tracking: `config/frequency_words.txt`

- One keyword per line
- Used for matching news content
- Powers the `get_trending_topics` MCP tool
- Example: "人工智能\n特斯拉\niPhone\n..."

---

## 🔄 Development Workflows

### 1. GitHub Actions Workflow

**File**: `.github/workflows/crawler.yml`

**Trigger**:
- Schedule: Every hour at minute 0 (`cron: "0 * * * *"`)
- Manual: `workflow_dispatch`

**Process**:
1. Checkout repository
2. Setup Python 3.10
3. Install dependencies (`pip install -r requirements.txt`)
4. Verify required files exist
5. Run crawler (`python main.py`)
6. Commit and push changes (updates `output/` directory)

**Environment Variables** (from GitHub Secrets):
```bash
FEISHU_WEBHOOK_URL
TELEGRAM_BOT_TOKEN
TELEGRAM_CHAT_ID
DINGTALK_WEBHOOK_URL
WEWORK_WEBHOOK_URL
EMAIL_FROM
EMAIL_PASSWORD
EMAIL_TO
EMAIL_SMTP_SERVER
EMAIL_SMTP_PORT
NTFY_TOPIC
NTFY_SERVER_URL
NTFY_TOKEN
```

**Important Notes**:
- ⚠️ Don't set cron interval below 30 minutes (GitHub resource abuse risk)
- ✅ Actions auto-commits data to `output/` directory
- ✅ Use `workflow_dispatch` for manual testing

### 2. Docker Workflow

**Files**:
- `docker/Dockerfile`: Multi-stage build
- `docker/docker-compose.yml`: Standard deployment
- `docker/docker-compose-build.yml`: Build from source
- `docker/manage.py`: CLI tool for Docker operations

**Deployment Commands**:
```bash
# Using pre-built image
cd docker
docker-compose up -d

# Building from source
docker-compose -f docker-compose-build.yml up -d

# Using management CLI
python docker/manage.py deploy
python docker/manage.py stop
python docker/manage.py restart
```

**Environment Configuration**:
Copy `docker/.env` and fill in your credentials:
```bash
FEISHU_WEBHOOK_URL=your_url_here
TELEGRAM_BOT_TOKEN=your_token_here
# ... etc
```

### 3. Local Development Workflow

```bash
# 1. Clone repository
git clone https://github.com/sansan0/TrendRadar.git
cd TrendRadar

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure
cp config/config.yaml config/config.yaml.local
# Edit config/config.yaml with your settings
# Edit config/frequency_words.txt with your keywords

# 4. Run crawler
python main.py

# 5. Check output
ls output/data/        # Raw JSON data
ls output/reports/     # HTML reports
```

---

## 📝 Code Conventions

### Python Style

1. **Encoding**: Always use UTF-8 with BOM comment
   ```python
   # coding=utf-8
   ```

2. **Imports**: Group by standard library, third-party, local
   ```python
   import os
   import json
   from datetime import datetime

   import requests
   import yaml

   from mcp_server.services import DataService
   ```

3. **Naming Conventions**:
   - Functions: `snake_case` (e.g., `load_config()`)
   - Classes: `PascalCase` (e.g., `DataQueryTools`)
   - Constants: `UPPER_SNAKE_CASE` (e.g., `VERSION`)
   - Private methods: `_leading_underscore` (e.g., `_get_tools()`)

4. **Type Hints**: Use for function signatures
   ```python
   def get_latest_news(
       platforms: Optional[List[str]] = None,
       limit: int = 50
   ) -> Dict[str, Any]:
   ```

5. **Docstrings**: Use triple quotes with clear descriptions
   ```python
   def load_config():
       """加载配置文件"""
       # Implementation
   ```

### YAML Style

- Use 2-space indentation
- Comments in Chinese for user-facing configs
- Group related settings with comments
- Include examples in comments

### File Organization

- **Separation of Concerns**:
  - `main.py`: Orchestration only
  - `mcp_server/`: All MCP-related code
  - `config/`: All configuration

- **No Hardcoded Values**: Use `config.yaml` or environment variables

- **Error Handling**: Use try-except with informative messages
  ```python
  try:
      config = load_config()
  except FileNotFoundError as e:
      print(f"❌ 错误: {e}")
      exit(1)
  ```

---

## 🧪 Testing & Deployment

### Pre-Deployment Checklist

Before deploying changes:

1. ✅ **Verify Config Files**:
   ```bash
   test -f config/config.yaml && echo "✅ config.yaml exists" || echo "❌ Missing"
   test -f config/frequency_words.txt && echo "✅ frequency_words.txt exists" || echo "❌ Missing"
   ```

2. ✅ **Test Local Run**:
   ```bash
   python main.py
   # Should complete without errors
   # Check output/data/ for new files
   ```

3. ✅ **Check Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. ✅ **Validate YAML**:
   ```python
   python -c "import yaml; yaml.safe_load(open('config/config.yaml'))"
   ```

### Deployment Methods

#### Method 1: GitHub Actions (Recommended for Zero-Cost)

1. Fork the repository
2. Configure GitHub Secrets:
   - Go to Settings → Secrets and variables → Actions
   - Add all webhook/credential secrets
3. Enable Actions in your fork
4. Modify `.github/workflows/crawler.yml` schedule if needed
5. Trigger manually or wait for scheduled run

#### Method 2: Docker (Recommended for Servers)

```bash
# Quick start
cd docker
cp .env.example .env
# Edit .env with your credentials
docker-compose up -d

# View logs
docker-compose logs -f

# Stop
docker-compose down
```

#### Method 3: Local Cron (Linux/Mac)

```bash
# Add to crontab
0 * * * * cd /path/to/TrendRadar && python main.py
```

### MCP Server Deployment

For AI integration (Claude Desktop, Cherry Studio, etc.):

**Windows**:
```bash
setup-windows.bat
# Follow on-screen instructions
```

**Mac**:
```bash
chmod +x setup-mac.sh
./setup-mac.sh
```

**HTTP Mode** (for remote access):
```bash
# Windows
start-http.bat

# Mac/Linux
./start-http.sh
```

---

## 🎨 Common Tasks

### Task 1: Add New Platform

1. Check if platform exists in [NewsNow API](https://github.com/ourongxing/newsnow)
2. Add to `config/config.yaml`:
   ```yaml
   platforms:
     - id: "new_platform_id"    # Must match API
       name: "显示名称"
   ```
3. No code changes needed!

### Task 2: Change Report Mode

Edit `config/config.yaml`:
```yaml
report:
  mode: "incremental"  # Change to: daily|incremental|current
```

Or set environment variable:
```bash
export REPORT_MODE=incremental
python main.py
```

### Task 3: Add Keywords

Edit `config/frequency_words.txt`:
```
人工智能
ChatGPT
特斯拉
iPhone
```
One keyword per line, supports Chinese and English.

### Task 4: Modify Notification Settings

**Don't** edit `config.yaml` directly for webhooks!

**Do** use GitHub Secrets or environment variables:
```bash
export FEISHU_WEBHOOK_URL="https://your-webhook-url"
python main.py
```

### Task 5: Debug Notification Issues

1. **Check enable flags**:
   ```yaml
   notification:
     enable_notification: true  # Must be true
   ```

2. **Verify webhook format**:
   - Feishu: `https://open.feishu.cn/open-apis/bot/v2/hook/...`
   - DingTalk: `https://oapi.dingtalk.com/robot/send?access_token=...`
   - WeChat Work: `https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=...`

3. **Check environment variables**:
   ```python
   import os
   print(os.environ.get('FEISHU_WEBHOOK_URL'))
   ```

4. **Test in main.py**: Look for notification function calls around line 800-1000

### Task 6: Customize Weights

Edit `config/config.yaml`:
```yaml
weight:
  rank_weight: 0.7      # Increase to prioritize top-ranked news
  frequency_weight: 0.2  # Increase to prioritize multi-platform news
  hotness_weight: 0.1    # Increase to prioritize high-heat news
# Must sum to 1.0
```

### Task 7: Set Push Time Window

Edit `config/config.yaml`:
```yaml
notification:
  push_window:
    enabled: true
    time_range:
      start: "09:00"    # Beijing time
      end: "18:00"
    once_per_day: true  # Only push once in window
```

⚠️ Note: GitHub Actions timing is unreliable. Use Docker for precise scheduling.

---

## 📄 Important Files

### Files to NEVER Modify

- `output/` - Auto-generated, will be overwritten
- `push_record.json` - Auto-managed push history
- `.git/` - Version control

### Files AI Assistants Can Modify

- `config/config.yaml` - Configuration changes
- `config/frequency_words.txt` - Keyword updates
- `main.py` - Core logic improvements
- `mcp_server/**/*.py` - MCP functionality
- `.github/workflows/*.yml` - Workflow adjustments
- `docker/*` - Docker configuration

### Files Requiring User Approval Before Modifying

- `requirements.txt` - Dependency changes
- `pyproject.toml` - Package metadata
- `version` - Version bumps
- Setup scripts (`setup-*.bat`, `setup-*.sh`)

---

## 🤖 MCP Server

### Architecture

The MCP server (`mcp_server/`) provides AI assistants with tools to query and analyze news data.

**Framework**: FastMCP 2.0
**Transport**: stdio (default) or HTTP
**Protocol**: Model Context Protocol

### Available Tools

Located in `mcp_server/tools/`:

#### 1. Data Query Tools (`data_query.py`)
- `get_latest_news`: Fetch latest crawled news
  - Parameters: `platforms`, `limit`, `include_url`
  - Returns: JSON list of news items

- `get_trending_topics`: Get keyword frequency stats
  - Parameters: `top_n`, `mode` (daily/current)
  - Returns: JSON list of trending keywords

#### 2. Analytics Tools (`analytics.py`)
- Advanced trend analysis
- Keyword co-occurrence
- Time-series analysis
- Platform comparison

#### 3. Search Tools (`search_tools.py`)
- Search by keyword, platform, date range
- Filter by rank threshold
- Sort by various metrics

#### 4. Config Management Tools (`config_mgmt.py`)
- Read/update configuration
- Manage keyword lists
- Platform management

#### 5. System Tools (`system.py`)
- Health checks
- Version info
- Cache management

### MCP Server Usage

**Start Server (stdio)**:
```bash
python -m mcp_server.server
```

**Start Server (HTTP)**:
```bash
# Windows
start-http.bat

# Mac/Linux
./start-http.sh
# Server runs on http://localhost:3333/mcp
```

**Integration with AI Clients**:

See `README-Cherry-Studio.md` for detailed setup with Cherry Studio.

For Claude Desktop, add to `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "trendradar": {
      "command": "python",
      "args": ["-m", "mcp_server.server"],
      "cwd": "/path/to/TrendRadar"
    }
  }
}
```

### Important MCP Guidelines

1. **Data Location**: MCP tools read from `output/data/` directory
   - Ensure crawler has run at least once
   - Data files are JSON format: `news_YYYYMMDD_HHMMSS.json`

2. **Tool Output**: Always returns JSON strings
   - AI should parse JSON for structured data
   - Use `json.loads()` if programmatic access needed

3. **Token Efficiency**:
   - Default `include_url=False` to save tokens
   - Use `limit` parameter to control data size
   - Tools are optimized for AI consumption

4. **Error Handling**: All tools return descriptive error messages
   - Check for `"error"` key in responses
   - Common errors: missing data, invalid parameters

---

## 🔧 Troubleshooting

### Common Issues

#### 1. "配置文件不存在" (Config file not found)

**Cause**: Missing `config/config.yaml` or `config/frequency_words.txt`

**Fix**:
```bash
# Check files exist
ls config/
# Should show: config.yaml  frequency_words.txt

# If missing, copy from template or create new
```

#### 2. GitHub Actions Not Running

**Possible Causes**:
- Actions not enabled in fork
- Invalid cron syntax
- Repository is private and out of free Actions minutes

**Fix**:
1. Go to repository Settings → Actions → General
2. Enable "Allow all actions and reusable workflows"
3. Check Actions tab for error messages

#### 3. No Notifications Received

**Debug Steps**:
1. Check `enable_notification: true` in config
2. Verify environment variables are set (GitHub Secrets)
3. Test webhook URL directly (send test message)
4. Check `push_window` settings (might be outside time range)
5. Review logs for error messages

#### 4. MCP Server Not Connecting

**Debug Steps**:
1. Verify Python 3.10+ installed: `python --version`
2. Check dependencies: `pip install -r requirements.txt`
3. Test server manually: `python -m mcp_server.server`
4. Check client config (paths, command, args)
5. Review client logs for connection errors

#### 5. Missing News Data

**Cause**: `output/data/` directory empty

**Fix**:
```bash
# Run crawler manually
python main.py

# Check output
ls output/data/
# Should show: news_YYYYMMDD_HHMMSS.json
```

#### 6. Docker Container Exits Immediately

**Debug**:
```bash
# Check logs
docker-compose logs

# Common issues:
# - Missing .env file
# - Invalid webhook URLs in .env
# - Missing config files (mounted as volumes)
```

#### 7. Time Zone Issues

**Info**: Project uses Beijing Time (Asia/Shanghai, UTC+8)

**Fix**: All timestamps in code use `pytz.timezone('Asia/Shanghai')`
- Check your system time if timestamps look wrong
- GitHub Actions runs in UTC, code converts to Beijing time

### Getting Help

1. **Check Documentation**:
   - `readme.md`: Main documentation (Chinese)
   - `README-MCP-FAQ.md`: MCP common questions
   - `README-Cherry-Studio.md`: Cherry Studio integration

2. **GitHub Issues**: Report bugs at https://github.com/sansan0/TrendRadar/issues

3. **Review Recent Commits**: See git log for recent fixes and changes

---

## 🚀 Quick Reference

### Key Commands

```bash
# Local run
python main.py

# MCP server (stdio)
python -m mcp_server.server

# MCP server (HTTP)
./start-http.sh  # or .bat on Windows

# Docker
cd docker
docker-compose up -d
docker-compose logs -f
docker-compose down

# Test config
python -c "import yaml; print(yaml.safe_load(open('config/config.yaml')))"
```

### Key Files Quick Access

- **Main entry**: `main.py:1`
- **Config**: `config/config.yaml:1`
- **Keywords**: `config/frequency_words.txt:1`
- **MCP server**: `mcp_server/server.py:1`
- **GitHub workflow**: `.github/workflows/crawler.yml:1`
- **Version**: `version:1`

### Important URLs

- **Project**: https://github.com/sansan0/TrendRadar
- **Data API**: https://api.newsnow.workers.dev/
- **NewsNow Project**: https://github.com/ourongxing/newsnow
- **Version Check**: https://raw.githubusercontent.com/sansan0/TrendRadar/refs/heads/master/version

---

## 📌 Notes for AI Assistants

### When Helping Users

1. **Always check version first**: Read `version` file to ensure compatibility
2. **Verify config structure**: YAML structure may change between versions
3. **Security first**: Never expose webhook URLs in commits
4. **Test locally before GitHub**: Recommend local testing before pushing
5. **Respect user customization**: Don't overwrite user's `frequency_words.txt` without asking
6. **Language**: User docs are in Chinese, code comments mixed
7. **Time zone**: Always use Beijing time for user-facing times
8. **GitHub Actions limits**: Warn about rate limiting if cron too frequent

### When Modifying Code

1. **Preserve encoding**: Keep `# coding=utf-8` at top
2. **Don't break configs**: Maintain backward compatibility with config.yaml
3. **Update version**: If making significant changes, ask about version bump
4. **Test with actual data**: Ensure changes work with real news data structure
5. **MCP compatibility**: Changes to `output/` format may break MCP tools
6. **Document changes**: Update this CLAUDE.md if architecture changes

### When Debugging

1. **Check logs first**: Most errors have descriptive Chinese error messages
2. **Verify environment**: GitHub Actions vs Docker vs local have different env
3. **Data format**: News items have specific JSON structure (see `output/data/`)
4. **API changes**: External API (newsnow) may change, check their repo
5. **Timezone arithmetic**: Be careful with datetime operations (UTC vs Beijing)

---

## 🔄 Changelog

### CLAUDE.md v1.0 (2025-11-16)
- Initial comprehensive guide created
- Covers all major components and workflows
- Includes MCP server documentation
- Added troubleshooting section
- Established code conventions

---

**Generated by**: Claude Code
**Repository**: https://github.com/sansan0/TrendRadar
**License**: GPL-3.0
