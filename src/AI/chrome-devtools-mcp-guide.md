# Chrome DevTools MCP 项目介绍与前端开发实践

> 项目地址：<https://github.com/ChromeDevTools/chrome-devtools-mcp>\
> 官方定位：将 Chrome DevTools 的浏览器调试、自动化和性能分析能力通过
> MCP 暴露给 AI Agent。

## 1. 项目是什么

Chrome DevTools MCP 是 Google Chrome DevTools 团队提供的 MCP
Server。它让 Codex、Claude Code、Gemini CLI 等 AI Agent 能够连接 Chrome
浏览器，直接执行页面操作、查看运行状态、分析网络请求、读取控制台错误，并使用
Chrome DevTools 的性能分析能力。

它主要解决的问题是：Agent
不再只能阅读代码和猜测页面行为，而是可以在真实浏览器中打开项目、操作页面、观察结果，再根据实际运行情况定位和修复问题。

项目底层使用 Puppeteer 控制浏览器，并通过 MCP 协议向 Agent
提供工具。它会在适当的时候等待浏览器操作完成，降低操作与页面状态不同步的情况。

-   GitHub：<https://github.com/ChromeDevTools/chrome-devtools-mcp>
-   Tool
    Reference：<https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/tool-reference.md>
-   Configuration：<https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/configuration.md>

## 2. 核心能力

### 2.1 浏览器自动化

Agent 可以在浏览器中执行常见操作：

-   打开、关闭和切换页面。
-   点击按钮、输入文本、填写表单。
-   悬停、拖拽、按键和文件上传。
-   处理浏览器对话框。
-   等待页面、元素或特定状态。
-   调整视口尺寸、模拟设备和浏览器环境。

### 2.2 页面调试

Agent 可以读取页面运行时信息：

-   获取 DOM 快照和页面结构。
-   查看 Console 日志和异常。
-   获取网络请求列表及请求详情。
-   查看元素 CSS 样式。
-   在页面上下文执行 JavaScript。
-   截取页面截图。
-   查看 DevTools 中的相关调试信息。

其中，Console 错误及其调用栈有助于定位实际运行问题；在构建产物启用
source map 的情况下，也更容易追溯到源代码位置。

### 2.3 网络分析

可以检查页面发出的网络请求，例如：

-   请求 URL、方法和状态码。
-   请求失败、接口异常和资源加载失败。
-   请求详情及相关响应信息。
-   通过网络 Mock 模拟特定请求场景。

这对排查接口 401、403、404、500、请求重复、资源加载失败等问题很有帮助。

### 2.4 性能分析

项目提供基于 Chrome Performance Trace 的分析能力：

-   开始和结束性能录制。
-   获取性能分析结果。
-   分析 LCP 等性能指标及其相关 Insight。
-   定位主线程耗时任务和潜在性能瓶颈。

性能分析需要结合实际页面、设备和网络环境判断，不能只凭一次 Trace
就断定问题根因。

### 2.5 内存分析

项目提供 Heap Snapshot 相关工具，可用于：

-   创建堆快照。
-   比较不同时间点的快照。
-   查看对象、引用关系和保留路径。
-   分析可能持续增长的对象。
-   辅助排查 DOM、事件监听器或组件销毁不完整造成的内存问题。

对于 Vue
页面中的弹窗、动画、长列表和频繁挂载/卸载的组件，这类能力尤其有价值。

### 2.6 其他扩展能力

除常见的浏览器操作、调试、网络和性能分析外，项目还包含一些扩展类别，例如：

-   Chrome Extensions：扩展安装、列表、重载和操作。
-   WebMCP：发现并调用网页暴露的 WebMCP 工具。
-   PWA：安装、启动、卸载及应用状态查询。
-   WebAuthn：配置 WebAuthn 测试环境。
-   第三方开发者工具集成。

部分扩展类别默认关闭，需要在启动参数中显式启用；部分能力还有 Chrome
版本或连接模式要求。使用前应查看当前版本的官方 Configuration 文档。

## 3. 工具分类

官方 Tool Reference
按类别组织工具。具体工具数量和名称可能随版本变化，以下列出主要工具。

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  类别                    代表工具                                                                                                                  用途
  ----------------------- ------------------------------------------------------------------------------------------------------------------------- -----------------------
  Input                   `click`、`fill`、`fill_form`、`hover`、`press_key`、`type_text`、`upload_file`                                            页面交互和表单操作

  Navigation              `navigate_page`、`new_page`、`list_pages`、`select_page`、`close_page`、`wait_for`                                        页面导航和页面管理

  Emulation               `emulate`、`resize_page`                                                                                                  设备、视口和环境模拟

  Performance             `performance_start_trace`、`performance_stop_trace`、`performance_analyze_insight`                                        性能录制和分析

  Network                 `list_network_requests`、`get_network_request`                                                                            查看网络请求

  Debugging               `take_snapshot`、`take_screenshot`、`list_console_messages`、`get_console_message`、`evaluate_script`、`get_css_styles`   页面调试和运行时检查

  Network Mocks           `mock_network`、`remove_network_mock`                                                                                     模拟网络请求

  Memory                  `take_heapsnapshot`、`compare_heapsnapshots`、`get_heapsnapshot_retaining_paths` 等                                       堆快照和内存问题分析

  Extensions              `install_extension`、`list_extensions`、`reload_extension`                                                                Chrome 扩展管理

  WebMCP                  `list_webmcp_tools`、`execute_webmcp_tool`                                                                                发现和调用网页工具

  PWA                     `install_pwa`、`launch_pwa`、`uninstall_pwa`                                                                              PWA 生命周期操作

  WebAuthn                `configure_webauthn`                                                                                                      WebAuthn 测试配置
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------

完整工具清单及参数以官方文档为准：\
<https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/tool-reference.md>

## 4. 环境要求

通常需要：

-   Node.js LTS。
-   npm。
-   Google Chrome 当前稳定版或更新版本，或 Chrome for Testing。
-   支持 MCP 的 Agent 客户端。

官方主要支持 Google Chrome 和 Chrome for Testing。其他 Chromium
浏览器可能可以运行，但不属于官方保证范围。

## 5. 安装与配置

### 5.1 通用 MCP 配置

最基本的配置如下：

``` json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest"
      ]
    }
  }
}
```

如果希望关闭使用统计，可以添加 `--no-usage-statistics`：

``` json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--no-usage-statistics"
      ]
    }
  }
}
```

不同 Agent 对 MCP 配置文件的格式和字段命名可能不同，应以对应客户端的 MCP
配置规范为准。

### 5.2 Codex 配置示例

在 Codex 的 MCP 配置中添加：

``` toml
[mcp_servers.chrome-devtools]
command = "npx"
args = [
  "-y",
  "chrome-devtools-mcp@latest",
  "--no-usage-statistics"
]
```

也可以通过项目或用户级配置管理，具体位置以当前 Codex
版本的配置说明为准。

### 5.3 OpenCode 配置示例

OpenCode 配置示例：

``` json
{
  "mcp": {
    "chrome-devtools": {
      "type": "local",
      "command": [
        "npx",
        "-y",
        "chrome-devtools-mcp@latest",
        "--no-usage-statistics"
      ],
      "enabled": true
    }
  }
}
```

OpenCode 的配置结构可能随版本调整，实际使用时请核对当前 OpenCode 文档。

### 5.4 Claude Code 安装方式

官方提供 Claude Code 插件市场安装方式：

``` text
/plugin marketplace add ChromeDevTools/chrome-devtools-mcp
/plugin install chrome-devtools-mcp@chrome-devtools-plugins
```

也可以按官方仓库说明安装对应 Skills。插件安装方式可能随 Claude Code
版本变化。

### 5.5 官方 Codex 插件安装方式

官方仓库提供的 Codex 插件安装命令：

``` bash
codex plugin marketplace add ChromeDevTools/chrome-devtools-mcp
codex plugin add chrome-devtools-mcp@chrome-devtools-plugins
```

安装前请确认本机 Codex 版本支持对应插件命令。

## 6. Chrome 启动与连接方式

### 6.1 默认启动方式

配置 MCP 后，Agent 在首次调用需要浏览器的工具时，通常会自动启动 Chrome。

需要注意：

-   MCP Server 启动不等于 Chrome 一定已经启动。
-   默认情况下，MCP 通常会使用独立的浏览器用户数据目录。
-   独立 Profile 不会自动继承日常 Chrome 的登录状态、Cookie 和扩展。
-   关闭浏览器或 MCP Server 后，具体行为取决于启动方式和配置。

### 6.2 连接已经运行的 Chrome

如果确实需要连接已有 Chrome，可以研究以下配置项：

-   `--autoConnect`：连接本地运行且已开启远程调试的浏览器；有 Chrome
    版本及远程调试设置要求。
-   `--browserUrl`：通过调试地址连接，例如 `http://127.0.0.1:9222`。
-   `--wsEndpoint`：通过 WebSocket 调试端点连接。
-   `--wsHeaders`：连接 WebSocket 时附加请求头。

连接日常使用的浏览器前，应先评估安全风险。Agent
可能读取或操作该浏览器中的页面、Cookie 可访问内容和已登录业务系统。

## 7. 常用配置参数

以下为常见配置项，具体默认值、兼容条件和参数格式请以当前版本官方文档为准。

  参数                      作用
  ------------------------- -----------------------------------------
  `--headless`              使用无头浏览器
  `--isolated`              使用临时隔离的用户数据目录
  `--userDataDir`           指定 Chrome 用户数据目录
  `--channel`               选择 Chrome Stable、Beta、Dev 或 Canary
  `--browserUrl`            连接指定 Chrome 调试地址
  `--wsEndpoint`            连接指定 WebSocket 调试端点
  `--proxyServer`           设置浏览器代理
  `--chromeArg`             向 Chrome 传递启动参数
  `--viewport`              设置视口尺寸
  `--acceptInsecureCerts`   接受不受信任的证书
  `--blockedUrlPattern`     阻止匹配的 URL
  `--allowedUrlPattern`     允许匹配的 URL
  `--no-usage-statistics`   关闭使用统计
  `--no-performance-crux`   关闭性能分析中的 CrUX 数据查询
  `--slim`                  使用精简工具集

部分工具类别可以单独启用或关闭，例如：

-   `--categoryInput`
-   `--categoryNavigation`
-   `--categoryEmulation`
-   `--categoryPerformance`
-   `--categoryNetwork`
-   `--categoryNetworkMocks`
-   `--categoryDebugging`
-   `--categoryExtensions`
-   `--categoryMemory`
-   `--categoryExperimentalWebmcp`
-   `--categoryPwa`
-   `--categoryWebauthn`

一些实验性类别默认关闭，并且可能要求特定 Chrome
版本、启动参数或连接方式。不要仅凭参数名称推断所有类别都能在任意环境中使用。

## 8. Skills：让 Agent 更好地使用工具

除了 MCP 工具，项目还提供面向特定任务的 Skills，帮助 Agent
按照相对稳定的步骤完成调试工作。

官方仓库包含的 Skills 方向包括：

  Skill                     主要用途
  ------------------------- ----------------------------------
  `chrome-devtools`         使用 MCP 工具调试和自动化网页
  `chrome-devtools-cli`     使用 CLI 和 Shell 脚本操作浏览器
  `a11y-debugging`          辅助排查无障碍问题
  `cookie-debugging`        排查 Cookie 相关问题
  `debug-optimize-lcp`      排查和优化 LCP
  `inspect-in-devtools`     使用 DevTools 检查页面
  `memory-leak-debugging`   排查内存泄漏
  `troubleshooting`         常见问题诊断

MCP 与 Skill 的分工：

-   **MCP** 提供 Agent 可以调用的实际工具能力。
-   **Skill** 提供任务方法、操作步骤、判断依据和工作流程。
-   二者配合，可以让 Agent
    不只是"能操作浏览器"，还更清楚"遇到某类问题应该怎么检查"。

## 9. 前端开发中的典型应用

### 9.1 Vue / Nuxt 页面运行验证

开发完成后，让 Agent 打开本地开发地址，例如
`http://localhost:5173`，然后：

1.  检查页面是否正常加载。
2.  获取页面 DOM 快照。
3.  查看 Console 是否存在异常。
4.  检查关键接口是否成功。
5.  操作表单、弹窗、分页和路由。
6.  截图核对实际页面表现。

这可以弥补 Agent 只看源码、不运行项目的不足。

### 9.2 UI 还原与视觉检查

可以将设计稿工具与 Chrome DevTools MCP 组合使用：

1.  通过设计稿或设计工具 MCP 获取页面布局、尺寸、颜色和组件信息。
2.  Agent 根据设计信息编写 Vue / Nuxt 页面。
3.  Chrome DevTools MCP 打开本地页面并截图。
4.  对照设计稿检查间距、字体、颜色、布局和组件状态。
5.  根据差异继续修改并重新验证。

注意：Chrome DevTools MCP
能提供截图和页面检查能力，但它本身并不等同于专业的像素级视觉差异比对工具。若要求严格像素对比，应结合专门的截图
diff 工具或视觉回归测试方案。

### 9.3 接口与网络问题排查

例如页面出现数据加载失败，可以让 Agent：

-   列出页面网络请求。
-   找出失败或耗时异常的请求。
-   查看请求详情。
-   对照 Console 错误和页面状态。
-   判断问题更可能来自接口、跨域、鉴权、资源路径还是前端逻辑。

### 9.4 移动端适配检查

可以模拟移动设备的视口和相关环境，检查：

-   页面是否横向溢出。
-   底部弹窗是否被键盘遮挡。
-   固定定位元素是否错位。
-   安全区域是否处理正确。
-   不同视口下的布局是否异常。
-   暗色模式或设备尺寸变化是否影响展示。

设备模拟并不完全等同于真实手机。涉及软键盘、系统
WebView、手势和厂商差异的问题，仍应在真实设备上验证。

### 9.5 性能问题排查

可以让 Agent 对关键页面录制 Performance Trace，分析：

-   LCP 是否偏高。
-   主线程是否存在长任务。
-   脚本执行是否阻塞渲染。
-   页面加载期间是否发生大量布局或绘制。
-   图片、字体和接口是否影响关键渲染路径。

建议先明确要分析的页面和操作路径，再录制
Trace，避免录入无关操作造成分析噪声。

### 9.6 Vue 组件内存问题排查

对于频繁打开和关闭的弹窗、动画组件或复杂页面，可以：

1.  在初始状态创建 Heap Snapshot。
2.  多次执行打开、关闭或路由切换操作。
3.  再次创建 Heap Snapshot。
4.  比较快照。
5.  查看可疑对象的引用链和 Retaining Paths。
6.  检查组件卸载、事件监听器、定时器和第三方实例是否正确清理。

快照差异只能提供线索，需要结合对象引用和实际生命周期验证是否存在泄漏。

## 10. Chrome DevTools MCP 与 Playwright 的区别

二者并不是互相替代的关系。

| 对比维度 | Chrome DevTools MCP | Playwright |
|---|---|---|
| 核心定位 | 面向 Agent 的浏览器调试与检查 | 自动化测试和浏览器控制框架 |
| 主要使用者 | AI Agent | 测试代码、开发者和 CI |
| 页面操作 | 支持 | 支持 |
| Console / Network 检查 | 提供 DevTools 相关工具 | 可通过 API 和事件检查 |
| 性能 Trace | 集成 Chrome 性能分析能力 | 可配合浏览器工具实现，但不是其核心定位 |
| 测试断言 | 不以完整测试断言体系为核心 | 提供成熟的断言与测试 Runner |
| CI 回归测试 | 可辅助调试 | 非常适合 |
| 交互方式 | Agent 通过 MCP 调用工具 | 测试脚本通过 API 控制浏览器 |

推荐分工：

-   **Chrome DevTools MCP**：让 Agent
    在真实浏览器中检查页面、定位运行时问题、分析性能。
-   **Playwright**：构建稳定、可重复执行的 E2E 自动化测试和 CI
    回归测试。

不要因为接入 Chrome DevTools MCP 就移除已有的 Playwright 测试体系。

## 11. 安全与隐私注意事项

### 11.1 浏览器数据暴露

MCP 可以读取和操作所连接浏览器中的页面内容。若连接日常使用的
Chrome，可能涉及：

-   已登录的内部系统。
-   用户个人信息。
-   页面中可访问的业务数据。
-   Cookie 或其他会话相关信息。
-   内部管理后台。

建议优先使用独立 Profile 或隔离环境，不要让 Agent
在不必要的情况下访问个人浏览器会话。

### 11.2 使用统计与更新检查

项目提供关闭使用统计的参数：

``` bash
npx -y chrome-devtools-mcp@latest --no-usage-statistics
```

也可以通过环境变量关闭相关统计。项目还可能定期检查 npm
更新，可通过官方文档说明的环境变量关闭更新检查。

### 11.3 性能数据查询

性能分析功能可能使用 Google CrUX API
获取真实用户体验数据。若不希望进行相关查询，可以使用：

``` bash
--no-performance-crux
```

### 11.4 配置文件安全

如果配置文件允许指定可执行文件路径、URL
访问规则或其他高权限选项，应避免让不可信的 Agent
或进程随意修改配置文件。

对于 `--allowedUrlPattern`、`--blockedUrlPattern`
等访问控制参数，应检查规则是否符合预期，不能把它们当作完整的安全隔离边界。

## 12. 推荐的前端 Agent 工作流

建议将设计、编码、浏览器验证和自动化测试组合起来：

``` text
设计稿 / 需求
    |
    v
设计工具 MCP 获取布局和样式信息
    |
    v
Agent 编写 Vue / Nuxt 页面
    |
    v
启动本地开发服务
    |
    v
Chrome DevTools MCP 打开页面
    |
    +--> 检查 DOM / Console
    |
    +--> 检查 Network
    |
    +--> 页面交互验证
    |
    +--> 截图 / 性能分析
    |
    v
Agent 根据实际问题修改代码
    |
    v
Chrome DevTools MCP 再次验证
    |
    v
Playwright 执行 E2E 回归测试
```

### 推荐组合

| 工具 | 职责 |
|---|---|
| 设计稿 MCP（例如 Lanhu MCP） | 获取设计稿信息和页面规范 |
| Codex / Claude Code / OpenCode | 理解需求、编写和修改代码 |
| Chrome DevTools MCP | 浏览器操作、运行时调试、网络与性能分析 |
| Playwright | 自动化测试和回归验证 |

这套组合的核心价值是让开发流程从"Agent 写完代码就结束"，变成"Agent
编写代码后，在浏览器中验证实际结果，再根据证据修复问题"。

## 13. 可以直接交给 Agent 的任务提示词

### 页面开发完成后进行浏览器验证

``` text
请使用 Chrome DevTools MCP 对当前项目进行浏览器验证。

要求：
1. 打开当前项目的本地开发地址。
2. 检查页面是否正常加载，是否存在运行时异常。
3. 检查 Console 中的错误和警告。
4. 检查关键 Network 请求，重点关注失败请求和异常状态码。
5. 按照页面主要交互流程操作按钮、表单、弹窗和路由。
6. 检查页面是否存在横向溢出、布局错位或内容遮挡。
7. 对关键页面截图，并根据实际页面表现指出问题。

请先输出发现的问题及证据，再提出修复方案。
未经确认不要擅自扩大修改范围。
```

### 排查页面接口问题

``` text
请使用 Chrome DevTools MCP 排查当前页面的数据加载问题。

要求：
1. 打开出现问题的页面并复现问题。
2. 检查 Network 请求列表。
3. 找出失败、重复或耗时异常的请求。
4. 查看相关请求详情，并结合 Console 错误分析。
5. 区分前端逻辑、接口响应、鉴权、跨域和资源加载问题。
6. 输出问题原因、证据和建议修复位置。

先分析，不要直接修改代码。
```

### 检查移动端 UI

``` text
请使用 Chrome DevTools MCP 检查当前页面的移动端适配。

要求：
1. 设置合理的移动端视口尺寸。
2. 检查页面整体布局、文字换行和横向溢出。
3. 检查顶部固定区域、底部固定区域和弹窗。
4. 检查内容是否被遮挡，以及滚动区域是否正常。
5. 检查暗色模式（如果项目支持）。
6. 截图并列出具体问题，说明对应页面区域和可能原因。

请以实际浏览器表现为依据，不要仅根据源码推测。
```

## 14. 总结

Chrome DevTools MCP 的价值不只是让 Agent 自动点击网页，而是把 Chrome
DevTools 的调试、网络、性能和内存分析能力接入 Agent 工作流。

对于 Vue / Nuxt 前端开发，推荐将它用于：

1.  页面开发后的真实浏览器验证。
2.  设计稿还原后的视觉检查。
3.  Console 和 Network 问题定位。
4.  移动端视口与交互适配检查。
5.  性能 Trace 和内存问题排查。

最推荐的组合是：

**设计稿 MCP + 编码 Agent + Chrome DevTools MCP + Playwright。**

其中 Chrome DevTools MCP 负责帮助 Agent
看见并分析真实运行结果，Playwright
负责沉淀可重复执行的自动化回归测试。二者配合，可以显著提升前端开发和问题排查的闭环能力。

------------------------------------------------------------------------

## 官方资料

-   GitHub 仓库：<https://github.com/ChromeDevTools/chrome-devtools-mcp>
-   README：<https://github.com/ChromeDevTools/chrome-devtools-mcp#readme>
-   Tool
    Reference：<https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/tool-reference.md>
-   Configuration：<https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/configuration.md>

## 最后

时代彻底变了，不要再手敲代码！
现在的原则就一条：把代码全交给 Agent！
除了改个环境变量这种简单替换，剩下的脏活累活全让 AI 去干。
别再坚持所谓的“古法编程”了，手敲不仅慢，还容易出低级 Bug。
在 AI 时代，真正拉开差距的，是你会不会写提示词，有没有搭建出一套属于自己的 Agent 工作流！

多看书，接触新的思想。解放思想，不要固步自封。