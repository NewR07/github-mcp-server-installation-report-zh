# GitHub MCP 服务器安装报告

## 项目概述

本项目记录了 GitHub MCP (Model Context Protocol) 服务器的完整安装与配置过程。GitHub MCP 服务器是一个连接 AI 工具与 GitHub 平台的桥梁，使 AI 代理和助手能够通过自然语言交互来管理仓库、issues、pull requests、CI/CD 工作流等 GitHub 功能。

**安装日期**：2026年3月15日  
**服务器类型**：远程 HTTP 服务器（Remote GitHub MCP Server）  
**配置文件名**：`cline_mcp_settings.json`

---

## 一、安装前准备

### 1.1 系统环境检测

在安装开始阶段，首先检测了系统的开发环境：

```bash
# 检测 Docker
docker --version
# 结果：Docker 未安装

# 检测 Go 语言环境
go version
# 结果：Go 未安装
```

**结论**：系统中既没有安装 Docker，也没有安装 Go 语言环境，因此无法使用本地（local）部署方式。

### 1.2 获取 GitHub Personal Access Token

由于需要远程服务器方案，需要提供 GitHub Personal Access Token (PAT) 进行认证。用户提供了 Token（已移除，出于安全考虑）。

**建议的权限范围**（根据 README 文档）：
- `repo` - 仓库操作
- `read:packages` - Docker 镜像访问
- `read:org` - 组织团队访问

---

## 二、配置决策

### 2.1 部署方案选择

根据 GitHub MCP Server 的 README 文档，有多种部署方式：

| 方案 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| **远程 HTTP** | 无需本地依赖，开箱即用 | 依赖 GitHub Copilot 服务 | 无本地依赖时首选 |
| **本地 Docker** | 完全控制，可自定义配置 | 需要安装 Docker | 有 Docker 环境 |
| **本地二进制** | 性能更好，无容器开销 | 需要编译 Go 代码 | 有 Go 环境 |
| **本地 stdio (npx)** | 快速测试，无需安装 | 需要 Node.js/npx | 临时测试环境 |

**主要决策**：由于系统无 Docker 和 Go，选择**远程 HTTP 服务器**方案。

**备选方案**：后续尝试了本地 stdio 方式（使用 npx），配置如下：

```json
{
  "mcpServers": {
    "github.com/github/github-mcp-server": {
      "command": "cmd",
      "args": [
        "/c",
        "npx",
        "-y",
        "@modelcontextprotocol/server-github"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "github_pat_xxx"
      }
    }
  }
}
```

**本地 stdio 配置要点**：
- 使用 `npx` 直接运行 MCP 服务器包
- `-y` 参数自动确认安装（不是 `--y`）
- 不需要 `--rm` 参数（这是 Docker 专用）
- 通过 `cmd /c` 在 Windows 上执行

### 2.2 配置文件路径

Cline MCP 配置文件位置：
```
C:\Users\A\AppData\Roaming\Code\User\globalStorage\saoudrizwan.claude-dev\settings\cline_mcp_settings.json
```

初始状态：空配置（`{"mcpServers": {}}`）

---

## 三、安装步骤

### 步骤 1：加载 MCP 文档

通过 `load_mcp_documentation` 工具加载了 MCP 服务器创建和配置的完整文档，了解了：
- MCP 服务器的基本概念
- 配置文件的格式要求
- 环境变量和认证方式
- 工具和资源的定义方式

### 步骤 2：读取现有配置

使用 `read_file` 读取了现有的 `cline_mcp_settings.json`，确认初始状态为空。

### 步骤 3：获取认证信息

通过 `ask_followup_question` 从用户处获取了 GitHub PAT。

### 步骤 4：配置远程服务器

使用 `write_to_file` 更新配置文件，添加远程服务器配置：

```json
{
  "mcpServers": {
    "github.com/github/github-mcp-server": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer <YOUR_GITHUB_PAT>"
      }
    }
  }
}
```

**配置说明**：
- `type`: "http" - 指定为远程 HTTP 服务器
- `url`: GitHub Copilot 的 MCP 端点
- `headers`: 通过 Bearer Token 进行认证

### 步骤 5：验证安装

配置完成后，系统自动启动 MCP 服务器连接。通过多个工具调用验证服务器功能。

---

## 四、功能测试

成功测试了以下 GitHub API 功能：

### 4.1 搜索仓库 (search_repositories)

**测试命令**：
```json
{
  "query": "github",
  "perPage": 5
}
```

**结果**：成功返回 18,714,534 个匹配的仓库，包括：
- phodal/github
- github-tools/github
- atom/github
- piotrmurach/github
- webyazilimmeraklisi/github

✅ **测试通过**

### 4.2 获取文件内容 (get_file_contents)

**测试命令**：
```json
{
  "owner": "github",
  "repo": "github-mcp-server",
  "path": "README.md"
}
```

**结果**：成功获取 README.md 文件（84,445 字节，Base64 编码），包含完整的项目文档。

✅ **测试通过**

### 4.3 列出 Issues (list_issues)

**测试命令**：
```json
{
  "owner": "github",
  "repo": "github-mcp-server",
  "state": "open",
  "perPage": 5
}
```

**结果**：返回了 20 个最近的 issues 和 PR，包括：
- #2216: MCP Health Report
- #2214: Return machine-readable auth failure codes
- #2213: http: classify missing token, invalid token, and insufficient scope distinctly
- #2209: Fix task: Apply Autopilot solution
- #2208: feat(http): enforce static CLI flags as upper bound for per-request filtering

✅ **测试通过**

### 4.4 搜索用户 (search_users)

**测试命令**：
```json
{
  "q": "github",
  "perPage": 5
}
```

**结果**：成功返回 266,728 个匹配用户，包括 GitHub 官方账号、GitHub Actions、Docker 等组织。

✅ **测试通过**

---

## 五、可用功能概览

GitHub MCP 服务器提供了完整的 GitHub API 功能，主要包括：

### 5.1 仓库管理
- 创建、读取、更新、删除仓库
- 分支管理（创建、列出）
- 文件操作（获取、创建、更新、删除）
- 提交和版本管理
- 标签和发布版本
- 代码搜索

### 5.2 Issues 管理
- CRUD 操作
- 评论管理
- 标签和分配
- 子问题管理
- 搜索和过滤

### 5.3 Pull Requests
- 创建、合并、更新 PR
- 审查评论
- 差异和文件变更
- CI 状态检查

### 5.4 GitHub Actions
- 工作流管理
- 运行历史和日志
- 产物下载

### 5.5 安全功能
- 代码扫描警报
- 密钥扫描
- Dependabot 警报
- 安全公告

### 5.6 其他功能
- Projects 项目管理
- Gists
- 通知管理
- 用户和组织信息
- Copilot 集成

---

## 六、技术细节

### 6.1 通信协议

- **协议**：JSON-RPC 2.0 over stdio/HTTP
- **传输方式**：Streamable HTTP
- **认证方式**：Bearer Token (GitHub PAT)

### 6.2 配置结构

```json
{
  "mcpServers": {
    "server-name": {
      "type": "http",
      "url": "endpoint-url",
      "headers": {
        "Authorization": "Bearer token"
      }
    }
  }
}
```

### 6.3 环境变量支持

远程服务器支持以下环境变量配置：
- `GITHUB_PERSONAL_ACCESS_TOKEN` - 认证令牌
- `GITHUB_TOOLSETS` - 工具集过滤
- `GITHUB_TOOLS` - 特定工具启用
- `GITHUB_READ_ONLY` - 只读模式
- `GITHUB_INSIDERS` - Insiders 模式

---

## 七、安装总结

### 7.1 成功要素

1. **正确的部署方案选择**：根据系统环境选择了远程服务器方案
2. **有效的认证令牌**：用户提供了具有适当权限的 PAT
3. **准确的配置**：按照文档正确配置了 HTTP 服务器参数
4. **全面的测试**：通过多个工具验证了核心功能

### 7.2 关键决策点

1. **不使用 Docker**：因为系统未安装 Docker
2. **不使用本地二进制**：因为系统未安装 Go 编译器
3. **使用远程服务器**：利用 GitHub 托管的 MCP 服务
4. **Bearer Token 认证**：直接在配置中嵌入 PAT

### 7.3 测试验证

通过 4 个不同类别的工具测试，确认：
- ✅ 服务器连接正常
- ✅ 认证有效
- ✅ 数据获取完整
- ✅ API 响应格式正确

---

## 八、后续建议

### 8.1 安全性考虑

- 考虑使用环境变量代替硬编码 Token
- 定期轮换 PAT
- 根据最小权限原则调整 Token 权限
- 在配置文件中保护敏感信息

### 8.2 性能优化

- 根据实际需求配置工具集（`GITHUB_TOOLSETS`）以减少上下文大小
- 考虑启用只读模式（`GITHUB_READ_ONLY=1`）如果不需要写操作
- 使用分页参数控制返回数据量

### 8.3 功能扩展

- 探索 GitHub Enterprise 支持（如果需要）
- 配置特定工具集以优化 AI 工具选择
- 设置 Insiders 模式获取新功能（可选）

---

## 九、参考资源

- [GitHub MCP Server 官方仓库](https://github.com/github/github-mcp-server)
- [MCP 文档](https://modelcontextprotocol.io/)
- [GitHub PAT 创建指南](https://github.com/settings/personal-access-tokens/new)
- [远程服务器配置文档](https://github.com/github/github-mcp-server/blob/main/docs/remote-server.md)

---

## 附录：完整配置文件

```json
{
  "mcpServers": {
    "github.com/github/github-mcp-server": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer <YOUR_GITHUB_PAT>"
      }
    }
  }
}
```

---

**报告生成时间**：2026年3月15日  
**报告版本**：v1.0  
**状态**：安装完成，功能正常