# Getting Started

## English

**Install:** `Settings → Plugins → Marketplace`, search **MyBatisCodeAssistant**, click Install and restart.

**IDE compatibility (1.0.6):** IntelliJ IDEA 2025.1 (build `251`) and later, with no upper build limit. See the [User Guide](user-guide_en.md) for verified patch versions and scope; future IDE versions are not yet verified.

**Free vs Paid:** Navigation, completion, inspections and formatting are **free**. Code generation and the MyBatis Log analyzer require a subscription (free trial available).

**Quick start (2 minutes):**

1. Open the **Database** tool window and connect your data source.
2. Right-click a table → **Mybatis generator**.
3. Confirm the packages, tick the options you need, click **OK** — Entity / Mapper / Service / Controller / SQL XML are generated in one click.
4. In a Mapper interface, type a method name like `selectAllByNameAndAge`, press **Alt+Enter** → generate the SQL XML statement automatically.
5. Re-generating never overwrites your hand-written code — see the "How files are merged" note in the generation dialog.

**MCP (optional):** On IDE versions with the built-in MCP Server, enable it in `Settings → Tools → MCP Server`, expose the MyBatisCodeAssistant tools, and configure your client. Tools provide dynamic SQL preview, table/schema discovery, and confirmed single-table or batch generation. Generation requires a subscription; preview with `confirm=false` before using `confirm=true` to write files. See the [MCP guide](user-guide_en.md#23-mcp-agent-integration). IntelliJ IDEA 2025.1 does not provide the built-in MCP Server.

📖 Full guide: https://docs.bytecat.cn/#/user-guide_en
🐛 Issues & feedback: https://github.com/liudayong1024/MyBatisCodeAssistant/issues

---

## 简体中文

**安装：** `Settings → Plugins → Marketplace`，搜索 **MyBatisCodeAssistant**，安装后重启 IDE。

**IDE 兼容范围（1.0.6）：** IntelliJ IDEA 2025.1（build `251`）及后续版本，取消版本上限。已验证的补丁版本及范围见[使用说明](user-guide_zh.md)；未来 IDE 版本尚未验证。

**免费与订阅：** 跳转、补全、检查、格式化等功能**免费**；代码生成与 MyBatis Log 解析需要订阅（支持免费试用）。

**两分钟上手：**

1. 打开右侧 **Database** 工具窗口，连接你的数据源。
2. 右键任意一张表 → **Mybatis generator**。
3. 确认包路径、勾选需要的选项，点击 **OK** —— Entity、Mapper、Service、Controller、SQL XML 一键生成。
4. 在 Mapper 接口中输入 `selectAllByNameAndAge` 这类方法名，按 **Alt+Enter** → 自动生成对应 SQL XML 语句。
5. 重复生成不会覆盖你的手写代码 —— 详见生成弹窗里的"文件是怎么合并的"说明。

**MCP（可选）：** 在提供内置 MCP Server 的 IDE 中，打开 `Settings → Tools → MCP Server` 启用服务、开放 MyBatisCodeAssistant 工具并配置客户端，即可预览动态 SQL、查询表结构及确认后单表/批量生成代码。代码生成需要订阅；先以 `confirm=false` 预检，再以 `confirm=true` 写入文件。详见 [MCP 使用说明](user-guide_zh.md#23-mcp-智能体集成)。IntelliJ IDEA 2025.1 不提供内置 MCP Server。

📖 完整使用说明：https://docs.bytecat.cn/#/user-guide_zh
🐛 问题反馈：https://github.com/liudayong1024/MyBatisCodeAssistant/issues
