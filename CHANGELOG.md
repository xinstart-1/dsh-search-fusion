# Changelog

## 0.2.3

### 适配 DSH 0.3.0-rc.2

- 配置路由声明 `auth: 'required'`，继续要求已登录的本机会话并保留 loopback 校验。
- 新版设置服务已移除 `settings.register`：改听 Loader 的 `loader/volatile-update`，把实际变化的字段同步到搜索链并重装自定义引擎；旧宿主继续走原 `register`/`watch` 分支。
- 插件自带设置页时调用 `settings.configure({ auto: false }, ctx.fiber)`，避免宿主再生成一份重复的自动配置表单。
- `link:` / junction 安装从 profile 的 `node_modules` 回退加载 schemastery，修复 Config 为 `undefined`、原生设置表单缺失的问题。

### 变更

- **需要代理的引擎改为代理联动**：`ddg` / `ddg-lite` / `searxng` 只有在设置了 `proxy` 后才进入可用引擎列表，`proxy` 为空时不出现在状态工具、主引擎下拉与回退链提示里，也不会参与搜索链——避免每次搜索都白等一个必然超时的引擎。
- 未配置代理时，默认 `fallback` 由 `["ddg","searxng"]` 改为 `[]`；配置代理后恢复原默认。
- 保存校验同步：未填代理却把这三个引擎指定为主引擎/回退引擎会返回 400，并说明「需要代理」；`search_fusion_switch` 同样拒绝。
- 设置页代理输入框提示随内容变化，保留名冲突检查仍覆盖全部内置引擎（包括当前隐藏的）。

## 0.2.2

### 修复

- **HTTP 200 空响应不再伪装成「没有结果」**：Bing 对数据中心 IP 限流时会返回 200 加零长度响应体；`fetchText` 现在把空体判为 `empty response body (HTTP 200)`，走正常的引擎失败 → fallback 路径。
- **回退链去重**：`resolveConfig` 与 `buildChain` 都会去掉与主引擎重复、以及彼此重复的回退项，避免 `bing -> bing` 把一次故障变成整次搜索失败。
- **声明支持 DSH 0.3.x**：`engines.dsh` 与宿主 peer 范围从 `<0.3.0-0` 放宽为 `>=0.2.1-rc.1 <0.4.0-0`；`@deepseek-ai/schemastery` 的 peer 从精确 `3.18.5` 放宽为 `>=3.18.5 <4.0.0-0`。

## 0.2.1

### 新增

- API Key 输入框加**显示/隐藏按钮**：默认是划掉的眼睛（已隐藏），点一下变睁眼并显示明文，再点回到划掉状态。图标是内联 SVG，不依赖系统 emoji 字体。切换不抢输入焦点，连续粘贴/核对不中断。已存入 DSH 凭据的 Key 仍显示掩码——宿主不会把密钥回传浏览器，按钮能看到的是本次输入的值。

## 0.2.0

### 新增

- 设置页纳入插件自带的 **搜索融合** 分区（`settings.section`），不再只靠改 profile 配置。
- 自定义搜索引擎：粘贴 API 地址即自动识别名称与技术参数（请求方法、请求体模板、结果路径、字段映射、MCP 工具名），Key 存进 DSH 凭据，配置文件只留引用名。
- 引擎卡片可单独收起；MCP 服务器以 `mcpServers` JSON 片段粘贴接入。
- 页面就地校验：未知引擎 id、重复 id、内置引擎保留名、数字越界都会在对应输入框下说明，而不是等保存失败。
- 保存立即生效，并维护一份本地恢复副本（`dsh-search-fusion.state.json`），profile 配置被清空时可恢复。

### 变更

- **内置引擎收敛为无需 Key、零配置的四个**：`bing`、`ddg`、`ddg-lite`、`searxng`。需要凭据的引擎不再出现在内置列表里，避免「能选却无处填 Key」。
- **AnySearch 改为可添加引擎**：粘贴 `https://api.anysearch.com/v1/search` 自动套用预设（POST，结果取 `data.results`）。旧配置里若仍以 `anysearch` 作为主引擎/回退引擎，加载时会自动补一条预设引擎。

### 修复

- 修复每次重启后设置页出现「检测到 profile 配置里缺少：自定义搜索引擎、主引擎、回退链」横幅：Config 字段声明为 `.volatile()`，加载器传入的是引用对象，插件此前直接读取导致回落默认值，只能靠恢复副本补齐。现在读取前先解引用，启动、保存、快照三条路径一致。
- 修复插件自带的 bundle patch 每次启动覆盖用户配置：insert 行不再携带 `config`。
- 修复新增引擎时 id 跟随 URL/名称变化却不同步 `primary` / `fallback`，导致保存被拒（`主引擎 "engine" 不可用`）。
- 修复删除引擎时只在它是主引擎的情况下清理回退链，留下悬空 id。
- 修复自动推导的 id 可能撞上内置保留名（如 `anysearch`）或与已有引擎重复。
- 修复 AnySearch 预设的域名/方法/结果路径（`api.anysearch.ai` 无法解析；正确为 `api.anysearch.com` + POST + `data.results`）。
- 保存成功后不再提示「重启后生效」——改动是立即生效的。

## 0.1.2

- 多引擎搜索融合 provider、按需融合策略（`sequential` / `fusion` / `always-fuse`）、失败自动 fallback、查询缓存与成本报告。

## 0.1.1

- 首次发布。
