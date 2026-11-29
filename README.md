# dsh-theme-picker

DeepSeek Harness 的**主题管理器**：一个右侧栏页签 + 一个设置页，用同一块面板管理「原生主题」和「已装的主题插件」，同一时间只有一个主题生效。

A **theme manager** for DeepSeek Harness: one panel in the right sidebar plus a Settings page. It manages native themes and installed theme plugins, with only one theme active at a time.

## 功能 / Features

- **右侧栏入口**：在 DSH 右侧栏页签列表里注册「主题」页签（经 `dsh-better-sidebar` 的公开服务 `ctx.betterSidebar.registerTab`）。没装该插件时自动跳过，退到设置页。
- **原生主题**：读取客户端 `theme` 服务的快照，列出跟随系统 / 浅色 / 深色 / 其它已注册主题（`ctx.theme.register` 注册的一等主题），点击即时切换、即时生效。
- **已装主题插件**：通过 dsh-market 同源路由 `GET /dsh-market/installed`、`GET /dsh-market/registry` 列出所有已装主题插件（含被禁用的），显示注册表友好名与双语描述。
- **单主题独享（本地强制）**：启用任何主题插件时，先走 `POST /dsh-market/toggle`，随后由本插件**再逐个收掉其余正在生效的主题**并复查一遍——因为 market 只对注册表分类里的主题做排他（编译进名单或带包根 `skin.json` 的），本地目录装的、私有仓库装的、名单外的皮肤走的是普通开关，不排他。收不掉的会在面板上报错并点名。面板打开时若发现多个主题同时在画面上生效，顶部会出现黄色告警条与「只保留「X」」一键收敛按钮。
- **写通道避让（v2.3.2+）**：market 的写操作（toggle / uninstall）同一时间只放一个，撞上正在跑的安装/更新、或排队中的 drain 操作时会回 409-busy。管理器照 market 客户端自己的约定轮询 `GET /dsh-market/status`（`busy` 与 `drainActive` 都算占用），等写通道空闲后自动重试，最长约 45 秒（期间行按钮停在「处理中…」）；等不到就用一条可读的双语提示收场、指向插件市场页查看或取消占用操作——不再把 `another plugin operation is running` 这样的英文锁错误原文甩到面板上。
- **一行只有名字和缩略图**：主题行的正脸是「缩略图 + 名称」，简介不再展开（包名放进名称的 tooltip）。缩略图取注册表条目 `screenshots[0]`（`raw.githubusercontent` 直链，`<img>` 不受跨域限制）；没有截图或加载失败时退回首字方块。名称顺序：本地官方中文名表 `OFFICIAL_ZH` → 包名结构化翻译（`dsh-deep-whale#maid-atelier` → 「深海鲸娘 · 女仆工坊」）→ 去前缀原样。
- **统一的一行一套操作**：不管底层用哪种机制，每行只有两个按钮——「显示 / 隐藏」与「卸载」，徽标只有「使用中 / 未显示 / 待重启」。机制差异不暴露在按钮上，只在徽标的 tooltip 里说明。
- **软开关（保持启用、只关外观）**：有自己开关的主题不会被停用，而是只关掉外观——插件保持启用、宿主半照常跑、不需要刷新页面。内置适配器：`dsh-cyrene-theme`（`GET/POST /cyrene/state` 带 `rev` 乐观锁，字段 `theme`，落到 `body[data-cyrene-skin]`）。没有适配器的皮肤走 loader 开关，隐藏后需要刷新页面才彻底生效（提示里会写）。
- **欢迎页形象位运行时占位（v2.3.1+）**：主题隐藏时，管理器自己以 `priority -2` 占住单占位槽 `conversation.hero.brand.mark`，用宿主静态模块表里的 `FISH_LOGO_PATH` 画出那条鲸鱼；显示时撤回、交还主题。不修改第三方包，点一下即切。
- **关闭态覆盖（v2.3.0+）**：主题自己的开关未必管得住它的全部外观（昔涟主题的欢迎页就是「设计上不跟开关走」）。管理器在隐藏时**自己兜底**：随插件注入一份常驻样式表，按 `body[data-cyrene-skin]` 激活，把主题漏在开关外的部分收回默认（藏掉欢迎页与侧边栏「✦ 昔涟」入口，恢复宿主文案/徽标/交互）。主题升级不会让它失效，也不再需要给第三方包打补丁。
- **底座与皮肤分层**：有主题插件在画面上生效时，原生主题区标记为「底层配色」而不是「使用中」——同一时间只有一个主题插件在画面上生效，原生配色只是它脚下的那层。
- **可见时才轮询**：页签不在前台时停止 8s 轮询；`theme/change` 事件驱动原生主题区实时刷新。

## 关闭态覆盖（v2.3.0+）

主题管理器的承诺是「隐藏后回到 DSH 默认外观」。

欢迎页那一格是**单占位槽**：谁的最低优先级注册，就渲染谁。cyrene 用 `-1` 压住宿主 `0` 的鲸鱼，所以只关外观不够——管理器在隐藏时以 `-2` 再压一层、自己渲染宿主的鲸鱼；显示时撤回，`-1` 的 cyrene 自然回来。鲸鱼路径取自宿主的静态模块表 `@deepseek-ai/dsh-client-ui-primitives`（`require` 拿不到时不占位、退回原行为）。有些主题的外观并不全挂在它自己的开关下——`dsh-cyrene-theme` 的欢迎页（立绘 + 艺术字 + 它顺带藏掉的宿主「探索未至之境」）就是设计上「不跟主题开关走」的那一组。

管理器因此自带一份**关闭态样式表**（`SKIN_CSS_TAG = "dsh-theme-picker/skin-closed.css"`），随插件装配注入、按 body 属性激活：

- 只在 `body[data-dsh-cyrene]:not([data-cyrene-skin="on"])` 下生效；皮肤开着时完全不参与，观感零影响。
- 藏掉 `.cyre-hero`，并用 `display / pointer-events / user-select: revert` 把主题盖掉的宿主文案、徽标与交互恢复回来。`revert` 表示「丢掉作者层声明」，所以不用猜宿主原本的值，宿主改版也不易失效。
- 不能只写 `.cyre-hero{display:none}`：主题的规则是 `[class*="_headline"]:has(.cyre-hero){…}`，`:has()` 只看 DOM 存在性、不看 display。
- 藏掉侧边栏底部的 `.cyre-navbtn`（主题的人格设定入口 `sidebar.footer.action` / `CyreneAction`，画着「✦ 昔涟」的粉色胶囊）：它的样式只挂在 `body[data-dsh-cyrene]` 上、不看皮肤开关，关掉外观后仍是一颗能点的胶囊。入口收掉后人格编辑器仍可从「设置 → 昔涟 · 主题」进。
- 适配器表在 `SOFT_ADAPTERS` 里，按包名登记 `closedCss`；其它皮肤将来有同类问题时按同一机制加一条即可。

这条路线**不修改第三方包**，所以主题升级不会让「隐藏」失效；代价是耦合主题的 DOM 类名（`.cyre-hero` / `.cyre-navbtn` / `_headline` / `_headlineText` / `_titleGroup` / `_previewBadge`）。上游大改结构时，失效表现是「隐藏不彻底」（不会白屏或崩溃），跑下面的测试会先报。

## 测试 / Tests

```bash
node test/smoke.mjs            # 装配冒烟：样式表注入、去重、卸载清理、CSS 内容
node test/busy-retry.mjs       # 写通道避让：409-busy 轮询重试、超时收场、非 busy 透传
node test/verify-skin-gate.mjs # 真 Chrome + 仿真欢迎页：on / off / 无属性 / 来回切（无 Chrome 时 SKIP）
```

`verify-skin-gate.mjs` 默认用已安装的 `dsh-cyrene-theme`；也可以指定原版备份验证：

```bash
node test/verify-skin-gate.mjs --cyrene=D:/path/to/dsh-cyrene-theme/lib/client.js
```

## 安装 / Installation

这是一个**官方形态的 cordis bundle**：`package.json` 声明 `dsh.bundle.patch` 与 `dsh.client`，`cordis.patch.yml` 插入一行 loader 入口。

```bash
dsh plugin --profile <desktop|web> add <本目录绝对路径>
# 或 git 依赖
dsh plugin --profile <desktop|web> add git+https://github.com/yhPrime/dsh-theme-picker.git
```

装完**硬刷新浏览器**（Ctrl+Shift+R）。要求宿主 DSH **0.2.1-rc.1+**。

## 可选依赖 / Optional

- [dshmarket](https://github.com/anywhere-labs/dshmarket)（1.70+）：没有它时面板只显示原生主题，插件区提示「未检测到 dsh-market」。
- [dsh-better-sidebar](https://github.com/omdsh-dev/DSH-better-sidebar)（0.28+）：没有它时不出右侧栏页签，只在设置页出现「主题」。

## 目录 / Layout

```
dsh-theme-picker/
├── package.json        # bundle 声明（dsh.bundle / dsh.client / exports / files）
├── cordis.patch.yml    # 插入 loader 行 id: theme-picker
├── index.js            # 宿主半：空 apply（主题逻辑全在浏览器侧）
├── client.js           # 客户端半：模块加载器工厂 + 右侧栏页签 + 设置页
├── locale/{zh,en}.json # 插件管理器与设置页读的 meta.title / meta.description
├── test/               # 自动测试：装配冒烟 + 真 Chrome 关闭态验算
└── icon.svg            # 插件图标（原始绘制）
```

## 从 1.x 升级 / Upgrading from 1.x

1.x 是 `@dsh-std` 的「标准组件」（`dsh-plugin.json` + `facets.host` + `context.protocols` 协议层），依赖 `@dsh-std/adapter-dsh`，而该适配包的 peer 范围止于 DSH `<0.2.1`，在 0.2.1 线上不成立。2.0 起改回 DSH 官方 bundle 形态，`dsh-plugin.json` 与 `lib/` 已删除。

## License

MIT
