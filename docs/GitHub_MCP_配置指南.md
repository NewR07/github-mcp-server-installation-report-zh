# GitHub MCP 服务器配置指南

## 概述

本指南详细记录了如何在 Cline 中安装和配置 GitHub MCP 服务器，使 AI 助手能够直接与 GitHub 平台交互，包括仓库管理、issues/PR 操作、代码搜索等功能。

---

## 前置要求

1. **GitHub Personal Access Token (PAT)**
   - 访问 https://github.com/settings/personal-access-tokens/new
   - 需要的权限：至少 `repo` 权限
   - 建议的权限范围：
     - `repo` - 仓库操作（读取和写入）
     - `read:org` - 读取组织信息
     - `notifications` - 通知管理（可选）

2. **Node.js 环境**
   - 确保系统已安装 Node.js
   - 需要使用 `npx` 命令运行 MCP 服务器

3. **Cline 编辑器**
   - 已安装 Cline (VS Code 扩展)

---

## 配置步骤

### 步骤 1: 定位 Cline MCP 配置文件

Cline 的 MCP 配置文件通常位于：

```
C:\Users\A\AppData\Roaming\Code\User\globalStorage\hybridtalentcomputing.cline-chinese\settings\cline_chinese_mcp_settings.json
```

**注意**：如果使用其他语言版本或安装方式，路径可能有所不同。

### 步骤 2: 创建 MCP 服务器目录（可选）

虽然不是必须的，但建议在文档目录中创建 MCP 服务器相关文件夹：

```bash
mkdir "C:\Users\A\Documents\Cline\MCP\github-mcp-server"
```

### 步骤 3: 获取 GitHub Personal Access Token

1. 访问 https://github.com/settings/personal-access-tokens/new
2. 设置 Token 描述（例如："Cline GitHub MCP"）
3. 选择过期时间（建议：No expiration 或 90 天）
4. 勾选以下权限：
   - ✅ `repo` (_full control of private repositories_)
   - ✅ `read:org` (Read organization info)
   - ✅ `notifications` (Notifications - 可选)
   - ✅ `workflow` (Workflows - 如需 GitHub Actions 操作)
5. 点击 **Generate token**
6. 复制生成的 token（格式类似：`github_pat_xxx...`）

**安全提醒**：
- 不要将 PAT 提交到版本控制系统
- 建议使用环境变量存储（某些 MCP 主机支持）
- 定期轮换 token

### 步骤 4: 编辑 MCP 配置文件

打开 `cline_chinese_mcp_settings.json`，添加 GitHub MCP 服务器配置：

#### 使用 npx 方式（推荐，无需 Docker）

```json
{
  "mcpServers": {
    "github.com/github/github-mcp-server": {
      "command": "cmd",
      "args": [
        "/c",
        "npx",
        "@modelcontextprotocol/server-github"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "YOUR_GITHUB_PAT_HERE"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

**参数说明**：
- `command`: 使用 `cmd` 执行 Windows 命令
- `args`: 调用 npx 运行 GitHub MCP 服务器包
- `env.GITHUB_PERSONAL_ACCESS_TOKEN`: 你的 GitHub PAT
- `disabled`: `false` 表示启用该服务器
- `autoApprove`: 空数组表示不自动批准任何工具（安全起见）

#### 使用 Docker 方式（备选）

如果 npx 方式出现问题，可以使用 Docker：

```json
{
  "mcpServers": {
    "github.com/github/github-mcp-server": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "GITHUB_PERSONAL_ACCESS_TOKEN",
        "ghcr.io/github/github-mcp-server"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "YOUR_GITHUB_PAT_HERE"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

**Docker 前置要求**：
- 安装 Docker Desktop
- 确保 Docker 服务正在运行
- 首次运行时会自动下载镜像（约 50MB+）

### 步骤 5: 保存并重启 Cline

1. 保存 `cline_chinese_mcp_settings.json` 文件
2. 重启 Cline 扩展（或重启 VS Code）
3. Cline 会自动连接并启动 MCP 服务器

---

## 验证安装

安装完成后，可以在 Cline 的 "Connected MCP Servers" 区域看到 `github.com/github/github-mcp-server` 并列出所有可用工具。

### 测试常用工具

#### 1. 搜索仓库

```bash
search_repositories(query="github", perPage=3)
```

**预期结果**：返回包含仓库信息的 JSON，包括名称、描述、星标数等。

#### 2. 获取文件内容

```bash
get_file_contents(owner="github", repo="github-mcp-server", path="README.md", ref="main")
```

**预期结果**：返回 GitHub MCP 服务器的 README 文档内容。

#### 3. 列出 Issues

```bash
list_issues(owner="github", repo="github-mcp-server", perPage=3)
```

**预期结果**：返回最近 3 个 issues 的详细信息。

---

## 可用工具概览

GitHub MCP 服务器提供 80+ 个工具，主要分类：

### 仓库操作 (Repositories)
- `create_repository`, `fork_repository`, `delete_file`
- `get_file_contents`, `create_or_update_file`, `push_files`
- `list_branches`, `get_commit`, `list_commits`
- `search_code`, `search_repositories`

### Issues 管理
- `issue_read`, `issue_write` (创建/更新)
- `add_issue_comment`, `list_issues`, `search_issues`
- `get_label`, `label_write`

### Pull Requests
- `create_pull_request`, `merge_pull_request`, `update_pull_request`
- `pull_request_read` (获取详情、diff、文件列表、评论等)
- `pull_request_review_write` (审核操作)

### GitHub Actions
- `actions_list`, `actions_get`, `actions_run_trigger`
- `get_job_logs`

### 安全相关
- `list_code_scanning_alerts`
- `list_secret_scanning_alerts`
- `list_repository_security_advisories`

### 其他
- `get_me` (用户信息)
- `search_users`, `search_orgs`
- `star_repository`, `list_starred_repositories`
- `create_gist`, `list_gists`

---

## 高级配置

### 限制工具集（Toolset Filtering）

为避免过多的工具导致 LLM 混淆，可以使用 `--toolsets` 参数限制可用工具：

```json
{
  "env": {
    "GITHUB_PERSONAL_ACCESS_TOKEN": "YOUR_TOKEN",
    "GITHUB_TOOLSETS": "repos,issues,pull_requests"
  }
}
```

可用 toolsets：
- `repos` - 仓库操作
- `issues` - Issues 管理
- `pull_requests` - PR 操作
- `actions` - GitHub Actions
- `users` - 用户搜索
- `context` - 当前用户上下文（推荐）
- 更多详见 README

### 只读模式

设置为只读，防止意外写入：

```json
{
  "env": {
    "GITHUB_PERSONAL_ACCESS_TOKEN": "YOUR_TOKEN",
    "GITHUB_READ_ONLY": "1"
  }
}
```

### 自定义服务器名称

如果运行多个 GitHub MCP 实例（如 GitHub Enterprise），可以自定义显示名称：

```json
{
  "env": {
    "GITHUB_PERSONAL_ACCESS_TOKEN": "YOUR_TOKEN",
    "GITHUB_MCP_SERVER_NAME": "github-enterprise",
    "GITHUB_MCP_SERVER_TITLE": "GitHub Enterprise MCP"
  }
}
```

---

## 故障排除

### 问题 1: "Unknown tool: xxx"
**原因**：工具名称拼写错误或工具未在当前 toolsets 中启用。

**解决方案**：
- 检查工具名称拼写（使用小写和下划线，如 `get_file_contents`）
- 如果使用了 `--toolsets` 限制，确保所需工具在允许