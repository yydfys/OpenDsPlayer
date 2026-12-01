# Drpy3 规则集成设计（DRPY3-PLUGIN-DESIGN）

> ⚠️ **本文已退役（2026-09-27）**：drpy3 运行时已换核 qjs_ultra（fjs 引擎与
> libfjs.so 退役，drpy3 与 drpy2 共用 QJS 插件）——现行架构与机制见
> **DR3-QJS-ULTRA-MIGRATION.md**（权威文档）。以下正文保留为 fjs 时代（2026-09-15
> 实施版）的设计记录，其中「引擎选型/双引擎矩阵/模型差异」等论述均已过时。
> 目标：把 drpy3（新一代规则引擎，TVBox 结构超集）以**插件形态**接入 DsPlayer，
> 与现有 plugin_qjs（drpy2/TVBox js 源）形成「老源走 qjs、新源走 drpy3」的双引擎矩阵。
> 对接基准：`<drpy3>\hosts\fjs\`（APK 接入指南.md + 宿主对接指南.md，Windows 真机六环节全绿 + Node CI 59/59）。
> 本文只做设计与决策，实施细节以两份上游指南为唯一契约源，冲突时以上游为准。

## 一、结论速览（TL;DR）

1. **引擎选型：直接采用 drpy3 官方 fjs 宿主套件（`drpy3_fjs_host` 包 + fjs 引擎），不自研 QuickJS 适配**。
   drpy3 引擎是单文件 ESM（bundle），要求可靠的 module 求值 + 异步档 A（Promise 泵）+ WebAssembly——
   这三点正是现有 `libquickjs_bridge.so` 的短板（module import 真机不可靠实锤、桌面 dll 堆崩实锤，
   见 QJS-PLUGIN-DESIGN 附录）。fjs = rquickjs(quickjs-ng) + flutter_rust_bridge，档 A 真并发、
   `capabilities.wasm = native`，且 pdf 四件套/CryptoJS/jinja 全在 JS bundle 内自包含——**Dart 侧零解析/加密依赖**。
2. **插件形态：`plugin_drpy3` so 载体插件（对齐 plugin_qjs/plugin_mpv），唯一有效载荷 `libfjs.so`**。
   Dart 宿主层（drpy3_fjs_host 适配 + 接线代码）在宿主进程；引擎 so 走插件 APK 跨包加载，
   保持本体体积可控。与 qjs 的差异：so 不是裸 C ABI，frb 生成代码的库加载路径需要**一次 Phase 0 spike 实锤**
   （见 §四.2 与 §十三.风险1）——spike 不过则降级为「宿主内置」路线，功能不受影响。
3. **单例引擎，不做 per-source isolate**：fjs 引擎内建多源生命周期治理（空闲 120s / maxHot 16 /
   内存水位自动驱逐，有在途调用的实例不驱逐），全 app 一个 `Drpy3Host` 承载全部 drpy3 源。
   这是与 qjs（每源一引擎 + worker isolate 池）最大的模型差异，性能层直接复用引擎，宿主不重复造。
4. **drpy2 老源一律不走 drpy3**：fjs 档 A 无同步 HTTP 桥（syncReq），load2x 兼容层跑不了 drpy2——
   上游明确「分发端过滤」。壳子的 drpy2/cat 源继续由 plugin_qjs 承担，收录判定处做分流（§七.3）。
5. **新增宿主接线四件**：`Drpy3HostManager`（单例/生命周期/store 持久化）、`Drpy3SourceClient`
   （对齐 QjsSpiderClient 六方法，进 T4 路由）、site_service 收录分流（`drpy3-online/drpy3-local`）、
   网关 proxy 分支（drpy3 五元组回写，toBytes 2/3 需扩展流式/302）。

## 二、drpy3 是什么（30 秒）

- **六环节调用 = TVBox 结构**：`init/home/homeVod/category/search/detail/play`（+ `proxy/action`），
  返回结构与 TVBox 同构（`{class,filters}` / `{list:[vod]}` / `vod_play_url: '第1集$url1#…$$$线路2'`）。
  对 DsPlayer 来说，drpy3 源在 UI/播放链路上与 py/qjs 源**零差异**，只是执行引擎不同。
- **源三形态**（决定能不能跑，APK 接入指南 §5.3）：

| 源形态 | 判别 | fjs 能否跑 | 处理 |
|---|---|---|---|
| 无 import 的 drpy3 源（声明式 `{meta,rule}` 或 `defineSource` 式） | 源码无相对 import | ✅ 直接 `loadSource` | 引擎自动剥 bare `import … from 'drpy3'` |
| 带**相对** import 的源 | `import './lib/xx.js'` | ⚠️ 需预打包 | 发布端跑 `node cli/drpy3-build.mjs 源.js -o 源.bundle.js`（esbuild 内联），壳子只收 bundle 产物 |
| drpy2 老源 | `var rule =` 或 `lang:'dr2'` | ❌ 不支持 | **壳子收录分流到 plugin_qjs**，不进 drpy3 引擎 |

- **关键红线**（APK 接入指南 §6，实施时逐条确认）：
  1. flutter_rust_bridge 必须 **2.12.0**（fjs 3.3.0 codegen sanity check，2.13 拒载）；
  2. `LibFjs.init()` 必须先于 `JsEngine.create`（`Drpy3Host.create` 内部已处理，不许绕过）；
  3. req 必须走桥（Dart 实现），不许换 fjs 内置 fetch；
  4. store 值 JSON 可序列化，**close 前 export**；
  5. **fjs 模块不可替换**——源热更 = 重建宿主；
  6. drpy2 老源不支持，分发端过滤。

## 三、架构决策

### 3.1 引擎载体：fjs（官方宿主），不重写 QuickJS 适配

| 方案 | 结论 | 理由 |
|---|---|---|
| **fjs 套件（选定）** | ✅ | drpy3 官方 Flutter 宿主，六环节全链路已验证；档 A 真并发；wasm=native；JS 侧自包含（Dart 零三方依赖）；frb 异步边界干净（值全走 JSON 字符串，错误结构化透传） |
| libquickjs_bridge.so 跑 drpy3 bundle | ❌ | module 求值不可靠（真机实锤「依赖顶层执行完成的根 job 被静默丢弃」）；drpy3-fjs.bundle.js 是单文件 ESM，依赖 `evaluateModule` + Promise 泵；peer 守卫链/`declareNewModule` 语义都要重造，等于把 fjs 套件重写一遍 |
| 纯 Dart 解析（把 drpy3 规则翻译成壳子原语） | ❌ | drpy3 源是完整 JS 程序（js: 片段、加密、模板、wasm），不可静态翻译；否决 |

### 3.2 插件形态：so 载体（plugin_drpy3），Dart 层进宿主

```
plugin_drpy3 APK（com.dsplayer.plugin.drpy3）
  └─ jniLibs/<abi>/libfjs.so          ← 唯一有效载荷（fjs Rust 引擎，cargokit 产物）
宿主（Android 主进程）
  ├─ packages/drpy3_host/             ← fork 自 drpy3 仓库 hosts/fjs（见 §四.2），含 bundle 资产
  ├─ Drpy3HostManager（app 单例）      ← create/store/loadSource/六环节/重建
  ├─ Drpy3SourceClient → T4Client 路由（对齐 QjsSpiderClient）
  └─ 网关 /proxy/<siteKey>/ 分支 → callSource(key,'proxy',…)
```

- 抄 plugin_mpv/plugin_qjs 的全套插件纪律：无 LAUNCHER、零权限（网络在宿主进程）、
  `useLegacyPackaging=true`、PluginCenter `installMode: "import"`、版本双处同步。
- **bundle（drpy3-fjs.bundle.js）留在宿主 assets**（约 1-2MB 级）：它是「引擎脚本」与
  drpy3_host.dart 胶水版本绑定，不属于「内核 so」；放插件里还得跨包读 assets，无收益。（注：现行 open 版已换核 qjs_ultra，此段为 fjs 时代描述，见文首退役声明）

### 3.3 单例引擎模型（与 qjs 的关键差异）

| 维度 | plugin_qjs（现状） | drpy3（本设计） |
|---|---|---|
| 引擎实例 | 每源一个 QuickJS 引擎 + worker isolate | 全 app 一个 Drpy3Host（一个 Rust 执行器上的引擎） |
| 多源治理 | 宿主 isolate 池 LRU（常驻 4-6） | 引擎内建：idleTTL 120s / maxHot 16 / 内存水位 0.7→0.5 驱逐，in-flight 不驱逐 |
| 源热更 | 杀旧建新该源 isolate | **重建整个宿主**（close → create → storeImport → 重放 loadSource；bundle 重求值几百 ms，可接受，需防抖合并） |
| 失败隔离 | isolate 崩溃仅毁该源 | 引擎崩溃带崩宿主进程（frb 边界外的 Rust panic）——风险 §十三.6 |
| 超时 | 调用级 30s + 忙冷却 + isolate 重建 | 调用级 Future 超时 + Drpy3Exception 结构化错误；引擎内 action 专用 60s 长超时 |

同一源的高频调用由 `Drpy3SourceClient` 内 per-key 串行队列（对齐 py/qjs client 的并发纪律，
上游指南 §6 红线 9「同一源高频调用建议调用方自行 await 串行」）。

## 四、plugin_drpy3 插件工程

### 4.1 目录结构（逐位对齐 plugin_qjs）

```
plugin_drpy3/
├── settings.gradle.kts / build.gradle.kts / gradle.properties / gradle wrapper…
└── app/
    ├── build.gradle.kts            # minSdk 24；abiFilters 按 spike 结论（建议 arm64-v8a + armeabi-v7a）
    └── src/main/
        ├── AndroidManifest.xml     # 零权限、无 LAUNCHER、StubActivity 占位（同 mpv/qjs）
        ├── assets/plugin.json      # kind: "drpy3-engine"
        └── jniLibs/<abi>/libfjs.so
```

plugin.json：

```json
{
  "name": "DsPlayer Drpy3 引擎",
  "kind": "drpy3-engine",
  "pluginVersion": "1.0.0",
  "component": "fjs",
  "componentVersion": "fjs 3.3.0 (commit 8195d78) / frb 2.12.0",
  "installMode": "import"
}
```

### 4.2 libfjs.so 的产出流程（本方案唯一的非平凡构建步骤）

fjs 是 Flutter 插件（cargokit 从 Rust 源现场编译），不存在预编译 release。产出方式：

1. 建 tmp 样例 Flutter 工程，pubspec 依赖 `fjs: git … ref 8195d78`（frb 钉 2.12.0）；
2. `flutter build apk --release --target-platform android-arm64,android-arm` 现场编译；
3. 从构建产物（`build/app/intermediates/…/obj/<abi>/libfjs.so` 或 mergeJniLibs 目录）提取
   per-ABI `libfjs.so` → 拷入 `plugin_drp3/app/src/main/jniLibs/`；
4. **so 与 fjs commit 绑定**：升级 fjs 版本 = 重跑本流程 + 三件事（APK 接入指南 §6 红线 10）。
   把提取脚本固化进 `tools/`（对应 CLAUDE.md tools/ 分层），脚本头注明 fjs commit 与产物哈希。

构建环境铁律（APK 接入指南 §4）：Rust ≥1.95、`LIBCLANG_PATH` **系统级**、首次构建 10-20 分钟
（~400 crate × 每 ABI）。Windows pub-cache 是 junction 的机器按指南放 `pubspec_overrides.yaml`。

### 4.3 宿主侧包：packages/drpy3_host（fork 自 hosts/fjs）

不直接用 git 依赖 `drpy3_fjs_host`，**fork 为仓库内 path 依赖**，理由：

1. Phase 0 spike 必须改库加载入口（见下）——git 依赖改不了；
2. bundle 资产随包（对齐 qjs 的 `assets/qjs/drpy2/` 八文件闭包先例）；
3. 上游升级 = 同步 fork 的显式动作，避免「git ref 一动、行为全变」。

fork 内改动（尽量少）：

- **库加载可注入**：`Drpy3Host.create` 内 `LibFjs.init()` 需要能从插件 nativeLibraryDir
  打开 `libfjs.so`（frb 的 `externalLibraryLoader` 自定义 `open`）。若 fjs 的 `LibFjs.init`
  未透出该参数 → 最小 patch：fork fjs 的生成 init 增加 `ExternalLibraryLoaderConfig` 透传，
  或 fork 内直接持 `DynamicLibrary.open(absPath)` 的 loader 配置。**此改动是 Phase 0 spike 的验证对象**。
- 其余（`Drpy3Host`/`Drpy3BridgeHandlers`/`Drpy3IoHandlers`/bundle 资产）原样带入，不重写。
- pubspec 钉 `flutter_rust_bridge: 2.12.0`；**宿主全局不得出现第二个 frb 版本**
  （frb codegen 版本互斥，2.13 拒载 fjs 生成代码——收录进 §十三.风险2）。

## 五、宿主接线（四件套）

### 5.1 Drpy3HostManager（fjs 时代，现行宿主见 `lib/services/drpy3/drpy3_host.dart`）

- **so 探测加载**：对齐 qjs_engine_loader——files 目录（`<appSupport>/plugins/drpy3/`）优先，
  APK 安装（`com.dsplayer.plugin.drpy3` 可见 + `nativeLibraryDir` 含 `libfjs.so`）兜底；
  未装插件 → drpy3 源不可用（源列表灰显，提示装插件），不静默失败。
- **单例生命周期**：懒创建 `Drpy3Host.createWithAsset(handlers: DsDrpy3Handlers(…))`；
  创建后立即 `storeImport(上次 dump)`；app 退出/切后台前 `storeExport()` 落盘
  `<appSupport>/drpy3/store_dump.json`（值 JSON 可序列化是上游红线，落盘前不校验内容、失败仅告警）。
- **后台错误排空**：30s 定时器 `drainJobErrors()` → 进壳子日志体系（对齐 logger 设计）。
- **rebuild**（源热更/批量换源统一入口）：导出 store → close → create → import →
  按源注册表重放 `loadSource`。带 800ms 防抖，连续热更合并为一次重建。

### 5.2 DsDrpy3Handlers（网络与代理定制，替换默认 Drpy3IoHandlers）

| 桥 action | 定制点 | 说明 |
|---|---|---|
| `req` | 默认 `Drpy3IoHandlers.req` 语义保留，**叠加 gbk/gb2312 解码** | Dart 内置仅 utf8/latin1；直接复用 `packages/tvbox_native` 现成 `gbk_codec`（零新依赖，上游建议的 charset_converter 不必引入）。出错不抛契约（`{content:'',headers:{error}}`）逐字保持 |
| `getProxy` | 返回网关 base：`http://127.0.0.1:<网关端口>/proxy/<Uri.encodeComponent(siteKey)>/` | siteKey 必须百分号编码（qjs 实锤：中文 key 未编码 → 网关 FormatException → 播放器静默挂起）。**不许**依赖引擎兜底 127.0.0.1:9978——网关端口壳子自管 |
| `loadAsset` | 一期返回 null（capabilities.loadAsset=missing，源自行降级） | 有 wasm/资产需求时从源缓存目录读文件（§七.4） |

**不走 T4Request.dio / 壳子 dio**：req 必须是干净的原生 HttpClient 语义（py 实锤同款纪律：
全局 responseDecoder 破坏原始字节）。

### 5.3 Drpy3SourceClient（fjs 时代，现行客户端见 `lib/services/drpy3/drpy3_spider_client.dart`）

接口形状对齐 `QjsSpiderClient`（t4_client 现有分支平移），六方法映射：

| client 方法 | callSource 签名 | 返回处理 |
|---|---|---|
| `home()` | `home ['']`（+ `homeVod ['']` 并行） | `class → T4Category`，`filters → T4FilterGroup` |
| `category(tid,pg,ext)` | `category [tid, pg, false, extend对象]` | `list → T4Page`（vod_id 原样透传，前缀加工引擎自管） |
| `detail(vodId)` | `detail [vodId]` | `list[0] → T4Vod`；`vod_play_from/vod_play_url` 按 `$$$`/`#`/`名称$url` 拆（与 py/qjs 同构，可共享解析工具） |
| `search(wd,pg)` | `search [wd, false, pg]` | 同 category；源返回 `{}`（无搜索）→ 空页 |
| `playRaw(flag,id)` | `play [flag, id, []]` | 见 §六 |
| `proxy(params)` | `proxy [params]` | 见 §六.2 五元组 |

错误处理：`Drpy3Exception` 取结构化字段（stage/error/hint/rule）进壳子日志与 UI 错误态，
**勿裸抛引擎栈**（上游红线）。性能层照抄 py/qjs client：调用级超时 30s、结果短 TTL 缓存
（home 5min / category 60s）、per-key 串行、home+homeVod 并行、category 空闲预取下一页。

### 5.4 网关 proxy 分支（`local_gateway.dart` 扩展）

- 网关已持有 `/proxy/<siteKey>/` 路由骨架（qjs/py 在用）；新增 drpy3 siteKey 分支：
  取 siteKey → `Drpy3SourceClient.proxy(params)` → 五元组 `[status, contentType, content, headers?, toBytes]` 回写。

| toBytes | 语义 | 网关行为 |
|---|---|---|
| 缺省 | 文本回包 | 直接写 text body |
| 1 | content 为 base64 | 解码写字节（qjs 的 `_proxy1` 同款，实锤复用） |
| 2 | content 为 URL | **302 重定向**（网关新行为） |
| 3 | content 为 URL | **内联流式 pipe（Range 透传）**——网关需加流式转发路径（HttpClient 打开上游 → 透传 Range 头 → pipe 响应），m3u8/TS 直链代理场景 |

- 源不在引擎（被驱逐/未装载）→ 502，与 qjs 的常驻池逐出语义一致。

## 六、播放链路对接

- `play` 返回 `{parse:0, url}` → 直接喂 PlayResolver（header 注入走既有 resolvePlayHeaders 链）；
- `{parse:0, urls:[线路,url,…]}` 扁平数组 → PlayResolver 已扩展的多画质映射（qjs 实锤同款）；
- `{parse:1, jx}` → 地址待解析/待嗅探 → 进壳子自有 parse_manager + sniffer 管线（**不接** drpy3
  源声明的 sniffer/isVideo 接口，对齐 QJS-DESIGN 的既定裁剪）；
- `action` 通道：`capabilities.action` 默认开启（HostEnv action:true），源内交互条目进详情页
  既有 action 渲染位（py 源 action 已有管线，无新 UI）。

## 七、源管理与收录

### 7.1 源存储

| 型 | 位置 | 说明 |
|---|---|---|
| drpy3-online | `<appSupport>/drpy3_cache/<sha256(api)>/source.js` + `meta.json` | 镜像 js_cache 语义；下载用裸 HttpClient（勿走 T4Request.dio，py 实锤纪律） |
| drpy3-local | sdcard `/storage/emulated/0/dsplayer/spider/drpy3/<目录或文件>` | 镜像 qjs-local；显示名取文件名/rule.title，key 前缀 `local_dr3_` |

索引存 site box `drpy3CacheIndex`（镜像 pyCacheIndex/jsCacheIndex）。

### 7.2 收录入口（一期两路）

1. **TVBox/T4 配置条目**：site_service 扩展收录判定（§7.3）；
2. **本地导入**：源管理页导入文件/目录（镜像 qjs-local）。

### 7.3 引擎分流判定（收录点一次定终身）

`_parseConfigInto` 扩展（type=3 && api 含 .js 时拉源码首检）：

| 源码特征 | 判定 | sourceType |
|---|---|---|
| 含 `defineSource` / bare `import … from 'drpy3'` / 声明式 `{meta:`+`rule` | drpy3 源 | `drpy3-online` |
| 含相对 import 且无预打包标记 | drpy3 源但**设备上无法打包** | 拒装并提示「该源需发布端预打包（esbuild bundle）」 |
| `var rule =` / `lang:'dr2'` / cat 直连（`__jsEvalReturn`） | 老源 | `qjs-online`（现有链路不变） |

- `_rebuildSites` 自愈过滤同步加 `drpy3-online` 条款（api .js 校验）。
- `t4.dart` 加 `bool get isDrpy3 => sourceType == 'drpy3-online' || sourceType == 'drpy3-local'`；
  t4_client 六方法加 drpy3 分支（先于 qjs 分支判定，避免误路由）。
- 未装 drpy3 插件时：drpy3 源在源列表可见但置灰，点击提示安装插件（对齐 mpv 未装的交互）。

### 7.4 源热更与 loadSource 注册表

- HostManager 维护已装载源注册表（key → 源码/ext 快照），rebuild 后重放。
- 源码更新（在线源重新下载/本地文件变更）：因为 fjs 模块不可替换，**任何单源热更都走
  全局 rebuild**——用防抖合并（§5.1）；高频场景（批量更新配置）只触发一次重建。

## 八、UI、插件中心与 DebugAutomation

- 插件页新增「Drpy3 引擎」卡片：镜像 QJS 卡片（已装检测/版本展示/导入/卸载），复用 PluginCenter
  链路，按 `kind: drpy3-engine`（或 so 文件名 `libfjs` 兜底）识别。
- 源管理页：`drpy3_sources_page.dart`（镜像 qjs_sources_page：缓存管理 + 本地导入）。
- DebugAutomation：零新增 action——drpy3 源进 sites 后现有 `source <名>` / `play` / `dump`
  全链路直接覆盖；dump 带出 sourceType + drpy3 能力表快照（`capabilities()` 返回值）。

## 九、平台矩阵

| 平台 | 一期 | 说明 |
|---|---|---|
| Android arm64 真机 | ✅ 交付目标 | plugin_drpy3 APK |
| Android armeabi-v7a | 待 spike | cargokit 支持双 ABI；v7a 真机占有率决定是否出第二份 so（编译时间 ×2） |
| 模拟器 | ❌ 同 qjs/mpv 结论 | 真机验证 |
| Windows 桌面 | 后置 | fjs 支持 desktop 产物（cargokit windows），等 Android 验收后走 files 导入路线小改 |

## 十、测试与验收

1. **Phase 0 spike（先行，定生死）**：最小 Flutter 工程验证 frb 自定义 open 从外部路径
   dlopen `libfjs.so` → `Drpy3Host.createWithAsset` → 六环节跑通 `百忙无果1.js`。不过 → 降级宿主内置。
2. **包级对拍（零成本）**：drpy3 仓库 `npm test`（59/59，Node 侧 bundle+桥协议）；
   同一源在 Node 参考宿主与壳子宿主六环节输出 JSON 等价（上游对拍基准，fixtures 离线回放）。
3. **宿主单测**：收录分流判定（drpy3/drpy2/cat 三态）、五元组 toBytes 四档网关行为、
   store dump 落盘/恢复、rebuild 重放注册表。
4. **真机验收（DebugAutomation）**：
   - 装插件 → 插件中心识别 → 收录/导入一个声明式 drpy3 源（`百忙无果1.js`）→
     home（有 class）→ category（list 非空、vod_id 带前缀）→ detail（play_url 非空）→ play 出画面；
   - search（含源无搜索返回 `{}` 的合法路径）；
   - 故意断网调 category：不崩溃，Drpy3Exception stage/error 进日志；
   - storeExport → 杀进程 → 重启 storeImport → 源内 KV 可读；
   - proxy 五元组：toBytes=1（base64）/2（302）/3（流式 pipe）三档各验一路；
   - gbk 站点源无乱码；插件未装时源灰显提示。
5. **体积验收**：插件 APK ≈ libfjs.so 压缩后体积（spike 时实测，预估 5-15MB 级）；宿主本体增量 ≈ Dart 代码。

## 十一、分阶段实施

- **Phase 0 spike**：§十.1——frb 外部加载 + 六环节最小跑通；产出 libfjs.so 提取脚本（tools/）。
- **Phase A 插件工程**：plugin_drpy3 目录 + so 拷入 + gradle 全套 + 真机装包识别冒烟。
- **Phase B 宿主包**：packages/drpy3_host fork + pubspec（frb 2.12.0 钉死）+ bundle 资产 +
  Drpy3HostManager（store 持久化/drain/rebuild）。
- **Phase C 接线**：Drpy3SourceClient + site_service 分流 + t4_client 路由 + 源管理页。
- **Phase D 代理与播放**：网关 drpy3 分支 + 五元组四档 + parse:1 进嗅探管线 + header 注入。
- **Phase E 验收出包**：§十清单全过 → pack/dist 出 APK → SOURCE-COMPAT 补 drpy3 差异条目
  + ROADMAP 勾选 + 本文件状态更新。

## 十二、明确不做（YAGNI）

- drpy2 老源走 drpy3 引擎（fjs 无 syncReq，上游明确不支持；老源归 plugin_qjs）。
- 壳子端 esbuild 预打包（设备上无 Node；相对 import 源只收发布端 bundle 产物）。
- loadAsset 一期实现、wasm 资产分发（capabilities 缺省降级，等真实源诉求）。
- 抓包代理 / 全局 Cookie 持久化层（req 默认实现未踩到再包）。
- drpy3 源的 sniffer/isVideo 接口对接（壳子自有嗅探器覆盖）。
- 多 Drpy3Host 实例 / Windows 一期。

## 十三、风险与未决

| # | 风险/未决 | 影响 | 处置 |
|---|---|---|---|
| 1 | **frb 从外部路径加载 libfjs.so 未实锤**（drpy3_fjs_host 现版 `LibFjs.init()` 无库路径参数） | 高（插件化前提） | Phase 0 spike；fork fjs 最小 patch 透传 `externalLibraryLoader`；spike 不过 → 降级宿主内置（libfjs.so 进本体，实测体积后定夺） |
| 2 | frb 版本钉死 2.12.0 | 中 | 宿主 pubspec 全局唯一 frb 版本；新增其他 frb 系依赖前先查兼容（frb codegen 互斥，2.13 拒载 fjs 生成代码） |
| 3 | 升级 fjs = 三件事联动（ref / 重测 / CHANGELOG BREAKING）+ 重出 so | 中 | so 产物脚本化（tools/），commit 与哈希入档 |
| 4 | 相对 import 源在设备上无法打包 | 中 | 收录判定即拒装+明确提示；长期可评估内置 esbuild wasm 版（YAGNI 先不做） |
| 5 | 单引擎失败域：引擎 Rust panic 带崩宿主进程 | 中 | 接受（原版 TVBox 系壳子同水位）；drpy3 官方套件已真机全绿；监控 drainJobErrors 与 crash 上报 |
| 6 | 源热更 = 全局重建（bundle 重求值 + 全源重放） | 低 | 防抖合并；重建期间源操作返回「引擎重启中」错误态 |
| 7 | POST 遇 30x 不自动跟随（dart:io 已知差异，上游红线 8） | 低 | 默认实现同款；某源 POST+302 时在 DsDrpy3Handlers 补手动跟随 |
| 8 | Windows junction pub-cache → MSB8066 假路径 | 低 | 构建机按上游指南放 pubspec_overrides.yaml（样例工程内，不提交） |
| 9 | gbk 解码复用 tvbox_native 的 gbk_codec（跨包复用零 Flutter 依赖包） | 低 | 该包刻意零 pub 依赖，path 引入无副作用 |

## 附录 A：关键上游文档索引

| 路径 | 作用 |
|---|---|
| `drpy3/hosts/fjs/APK接入指南.md` | 集成执行指南（本文的第一契约源） |
| `drpy3/docs/宿主对接指南.md` | 宿主契约唯一规范（req 字段表 / 六环节 / proxy 五元组 / 自检清单 14 项） |
| `drpy3/hosts/fjs/lib/drpy3_host.dart`（fjs 时代） | Dart 宿主类源码 —— open 版已换核，现行宿主见 `lib/services/drpy3/drpy3_host.dart` |
| `drpy3/hosts/fjs/integration_test/smoke_test.dart` | 真机六环节验收示例 |
| `drpy3/docs/drpy3-设计文档.md` | 引擎设计（§2 对接矩阵 / §5.4 异步档位 / §7 HostEnv） |
| 本仓 `docs/plugin/QJS-PLUGIN-DESIGN.md` | qjs 插件先例（插件纪律 / 实锤坑 / 性能层蓝本） |
| 本仓 `docs/infra/LOCAL-PROXY-MCP-DESIGN.md` | 壳子网关（/proxy/<siteKey>/ 路由） |
