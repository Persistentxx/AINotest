# 第 2 课：用 DeepSeek API 配置 Codex，并制作网站

> 目标：完成一次最小可用的 AI 编程工作流：配置模型 → 描述需求 → 生成网站 → 本地测试。

## 1. 先理解三个组成部分

| 组成部分 | 作用 |
| --- | --- |
| DeepSeek API | 提供模型推理能力，接收提示词并返回结果 |
| Codex | 读取项目文件、修改代码、运行命令并检查结果 |
| 网站项目 | 由 HTML、CSS 和 JavaScript 等文件组成的实际成果 |

API 密钥相当于账户密码。不要把它写入网页源码、Markdown 笔记或 Git 仓库。

## 2. 准备 DeepSeek API

1. 登录 DeepSeek 开放平台。
2. 在 API 密钥页面创建一个新密钥。
3. 为密钥设置容易识别的名称，例如 `codex-course`。
4. 立即把密钥保存到安全位置。密钥通常只展示一次。
5. 检查账户余额、模型列表和调用限制。

根据 DeepSeek 官方文档，API 提供与 OpenAI 格式兼容的调用方式，OpenAI 格式的基础地址为 `https://api.deepseek.com`。可用模型应以账户控制台和[官方模型文档](https://api-docs.deepseek.com/quick_start/pricing/)当时显示的列表为准。

## 3. 安全设置环境变量

### Windows PowerShell

只在当前窗口中使用：

```powershell
$env:DEEPSEEK_API_KEY="你的密钥"
```

为新开的终端持久保存：

```powershell
setx DEEPSEEK_API_KEY "你的密钥"
```

执行 `setx` 后需要重新打开终端。不要在分享终端截图时暴露环境变量。

### macOS / Linux

```bash
export DEEPSEEK_API_KEY="你的密钥"
```

也可以把配置写进用户目录下的 shell 配置文件，但必须确保该文件不会被提交到公开仓库。

## 4. 在 Codex 中配置 DeepSeek

编辑 Codex 的用户配置文件 `~/.codex/config.toml`，加入类似的模型提供方配置：

```toml
model = "deepseek-flash"
model_provider = "deepseek"
preferred_auth_method = "apikey"

[model_providers.deepseek]
name = "DeepSeek"
base_url = "https://api.deepseek.com"
env_key = "DEEPSEEK_API_KEY"
wire_api = "chat"
```

说明：

- `model`：要使用的 DeepSeek 模型。本文示例使用 `deepseek-flash`，其他模型名以官方文档为准。
- `base_url`：DeepSeek 的 OpenAI 兼容 API 地址。
- `env_key`：Codex 从哪个环境变量读取密钥。
- `wire_api = "chat"`：表示使用聊天补全接口。
- 不同版本的 Codex 或 DeepSeek 接口可能要求不同的 `wire_api`；若配置后无法连接，应优先检查双方的官方配置说明。

不要把密钥直接写入 `config.toml`。如果使用 Codex 桌面应用的图形化模型配置，也应把密钥保存在应用管理的安全存储中，而不是项目文件里。

## 5. 验证配置

重新打开终端并检查变量是否已设置。下面的命令只显示变量是否存在，不显示密钥本身：

```powershell
if ($env:DEEPSEEK_API_KEY) { "已设置" } else { "未设置" }
```

进入一个新的空项目目录后启动 Codex：

```powershell
mkdir ai-course-site
cd ai-course-site
codex
```

在 Codex 中可以这样检查：

```text
请检查当前 Codex 使用的模型和提供方，但不要显示任何密钥。
```

如果连接失败，依次检查：

1. 密钥是否有效，是否被删除或停用。
2. 环境变量是否在启动 Codex 的同一个终端中设置。
3. 基础地址是否包含或缺少 `/v1`。DeepSeek 官方 OpenAI 兼容示例使用 `https://api.deepseek.com`。
4. 模型名是否与账户可用的模型一致。
5. `wire_api` 是否与接口格式匹配。
6. 账户是否有余额或调用额度。

## 6. 用 Codex 制作一个网站

### 第一步：写清项目需求

提示词越具体，结果越稳定。一个可用的模板是：

```text
请在当前目录创建一个响应式单页网站，主题是“人工智能课程学习笔记”。

要求：
1. 使用原生 HTML、CSS 和 JavaScript，不引入框架。
2. 首页展示课程介绍、最近三课和知识方向。
3. 有清晰的导航、移动端布局和深色模式切换。
4. 使用语义化 HTML，保证键盘可操作。
5. 文件名使用 index.html、styles.css、app.js。
6. 完成后检查链接、控制台错误和手机尺寸下的布局。
7. 不生成虚假的课程日期、教师姓名或外部统计数据。
```

### 第二步：先让 Codex 规划

```text
先阅读当前目录。请给出简短的实现计划、页面结构和文件清单。
暂时不要写代码，等我确认。
```

计划应说明页面分几块、需要的文件、交互功能和验证方法。

### 第三步：让 Codex 实现

```text
按上面的计划完成实现。优先保证内容清晰、移动端可用和代码易读。
完成后再实际运行本地预览并检查错误。
```

Codex 的典型工作过程：

1. 读取项目目录和已有文件。
2. 新建 `index.html`、`styles.css`、`app.js`。
3. 修改代码并检查文件差异。
4. 启动本地服务器或运行自动检查。
5. 根据错误继续修复。

### 第四步：本地预览

如果电脑已安装 Python：

```powershell
python -m http.server 8000
```

在浏览器打开 `http://localhost:8000`。

预览时至少检查：

- 手机宽度下导航和正文是否正常。
- 按钮、链接和深色模式是否可用。
- 浏览器控制台是否有 JavaScript 错误。
- 页面是否依赖不存在的图片或字体。
- 键盘能否访问主要交互元素。

## 7. 推荐的项目文件

```text
ai-course-site/
├── index.html
├── styles.css
├── app.js
├── README.md
└── .gitignore
```

`.gitignore` 至少要排除本地密钥文件：

```gitignore
.env
.env.*
!.env.example
```

如果需要展示环境变量格式，只提交不含真实值的 `.env.example`：

```dotenv
DEEPSEEK_API_KEY=your_api_key_here
```

## 8. 为什么前端项目不能暴露 API 密钥

网页源代码会发送到访问者浏览器。任何写在 `app.js`、HTML 或公开配置中的密钥都可能被查看和盗用。

如果网页需要调用 DeepSeek：

1. 浏览器请求自己的后端。
2. 后端从安全环境读取 API 密钥。
3. 后端再调用 DeepSeek。
4. 后端校验登录、频率、输入长度和权限。

课程中的第一个静态网站可以不接入真实 API；先完成界面和交互，再学习安全的服务端调用。

## 9. 高效使用 Codex 的提示模式

### 探索

```text
先检查现有代码，解释页面的结构和主要风险，不要修改文件。
```

### 修改

```text
把首页改造成课程卡片布局，保留现有配色和可访问性。完成后运行检查。
```

### 排错

```text
移动端导航打不开。请复现问题、定位原因、做最小修改，并说明如何验证。
```

### 审查

```text
请以代码审查者身份检查当前改动，优先指出会导致错误、泄密或手机端布局失败的问题。
```

## 10. 课后练习

1. 安全创建 DeepSeek API 密钥并设置环境变量。
2. 配置 Codex，确认不使用密钥也能安全分享配置文件。
3. 制作一个“人工智能课程笔记”响应式首页。
4. 添加至少一个交互，例如课程筛选、深浅色切换或关键词搜索。
5. 用手机尺寸和桌面尺寸各检查一次。
6. 写一份 `README.md`，说明启动方法和关键文件。

## 11. 参考资料

- [DeepSeek：首次调用 API](https://api-docs.deepseek.com/zh-cn/)
- [DeepSeek：模型与价格](https://api-docs.deepseek.com/quick_start/pricing/)
- [OpenAI Developers：Codex 配置参考](https://developers.openai.com/codex/config-file/config-reference.md)

