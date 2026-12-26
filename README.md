# EVE-NG Lab Exam

基于 EVE-NG Pro API 的网络实验考试工作台（Electron 桌面版为主，另提供单机 Web 版）。

> **当前版本：v4.0.5**（构建号 `4.0.5+20261226-2203`）· [下载最新版](https://github.com/NarakuEric/EVE-NG-Lab-Exam/releases/latest) · [使用手册 PDF](EVE-NG-Lab-Exam-使用手册-v4.0.5.pdf) · [使用手册 Markdown](EVE-NG-Lab-Exam-使用手册-v4.0.5.md)
>
> **原作者：Caigou** · QQ 1603642770 · 官方论坛 [EmulatedLab官方论坛](https://www.emulatedlab.com/forum.php)
> 官方仓库 https://github.com/NarakuEric/EVE-NG-Lab-Exam · CC BY-NC-SA 4.0 · 免费公开源码 · **禁止商用**
> 本项目仅在上述仓库的 Releases 发布；第三方 fork 必须保留署名与许可声明、以相同许可共享，不得声称为官方发布版，也不得用于商业用途。详见 [LICENSE](LICENSE)、[NOTICE](NOTICE) 与 [SECURITY.md](SECURITY.md)。

## 快速开始（Web 版）

```bash
# Node 22
npm install

# 构建前端静态资源 + Fastify 服务（含类型检查）
npm run build:web

# 启动（默认 http://127.0.0.1:37888）
npm run start:web
```

浏览器打开 `http://127.0.0.1:37888` 即可使用：

- Fastify 同源托管前端（`dist-web/renderer`），并提供 `/api/*` 与 `/ws/telnet`
- 前端 API 走同源相对路径，WebSocket 自动用当前主机/协议
- 数据目录默认 `<项目>/data/store.json`（环境变量 `EVE_LAB_DATA_DIR` 覆盖）
- 环境变量 `PORT` / `HOST` 可改端口与监听地址（默认仅本机 `127.0.0.1:37888`）
- 存储层为纯 JSON 文件，无原生模块，任意 Node 版本均可直接运行

> 已打包的 Web 交付包无需上述步骤：解压 `dist/EVE-NG-Lab-Exam-Web-<构建号>.zip` 后双击 `start-web.bat` 即可，包内自带生产依赖、独立数据目录与 `assets/eve-icons/` 官方图标（服务端 `iconDirs()` 会按解压根目录查找，也可用 `EVE_LAB_ICONS_DIR` 覆盖）。

> 当前为单机单用户版本，未做多用户账号隔离（EVE 同一用户单点登录，勿共享给局域网多人使用）。
>
> **使用者请看 [使用手册 PDF](EVE-NG-Lab-Exam-使用手册-v4.0.5.pdf) 或 [Markdown 版](EVE-NG-Lab-Exam-使用手册-v4.0.5.md)**：安装启动、管理端配置、考试端流程、交卷与判卷、更新与常见问题，含当前版本界面配图；手册源见 [USER-GUIDE.md](USER-GUIDE.md)，可由 `npm run guide:pdf` 重新生成。

## 功能概览

### 管理员端

- **连接与实验室**：配置 EVE-NG Pro 连接（协议/地址/账号）、浏览文件夹选择 Lab、切换启动配置（ConfigSet，可一键应用到全部节点）、节点批量 开机/关机/Wipe。IOL 模板在厂商列单独标为 `Cisco IOL` / `Cisco IOL-L2`，采集仍走 Cisco 系命令分支；不做 IOL 数量统计。主机资源 CPU / 内存 / 磁盘 / QEMU / 版本合并为一条紧凑指标条，节点表采用固定列宽 + 横向滚动，镜像列只显示镜像名（不重复显示模板前缀）、超长截断并悬停看全文，状态与表头不再折行
- **站点管理**：按「Lab + 启动配置」隔离维护设备分组（站点），考试端拓扑与设备列表从站点读取。**一台设备只能属于一个站点**：分配下拉只列出未分配设备，改投其它站点需先在原站点取消分配；服务端读写两端都会做唯一性归一化，并清掉指向其它站点设备的采集勾选
- **拓扑图管理**：按「Lab + 启动配置」隔离。拓扑分两类：物理拓扑（`kind=physical`，由 .unl / 当前 Lab 生成）**恒为默认第一张**、考试端默认显示，不允许手工导入/更换/移除图片、改名或删除；逻辑拓扑（`kind=logical`，「+ 新增拓扑」创建）可新增多张，每张独立导入/更换/移除底图与改名，**只有逻辑拓扑允许导入图片**。分类由服务端 `db.ts` 与 HTTP 接口强制校验，前端禁用只是第一层；旧数据按 `kind` 自动归一化迁移（已有「物理拓扑（UNL）」识别为物理并置首，其余保留为逻辑，不丢用户导入的底图）
- **题库与组卷**：支持「考试类型」（理论与设备实操综合考核 / 纯理论考核 / 纯设备实操考核），按类型过滤可入卷题目并在切换时剔除不兼容项；纯理论试卷为全局通用，不绑定 Lab（.unl）与启动配置版本，组卷页自动隐藏启动配置版本选择。题库按用途分为**纯理论题库**（9 种理论题型，无章节与设备关联，CSV 批量导入与随机抽题专用）与**实操 / 综合题库**（10 种题型，按章节分组，设备操作题可关联 EVE 节点），全部题目等权、无单题分值字段，并支持在两库之间移动题目；组卷按「Lab + 配置集」独立保存。数据约定：填空题 `options` 为空格标签、`answer` 为逐空标准答案文本（忽略大小写与首尾空白）；排序题 `options` 按正确顺序填写、`answer` 自动生成下标序列，作答页按题目 ID 确定性洗牌初始顺序；穿梭题 `answer` 为应移到右栏的条目下标（顺序敏感），左右栏支持拖拽加入 / 拖回 / 拖动排序；连线匹配题复用 `matrixRows/matrixCols` 与 `"左|右"` 答案格式，**左右两列 + SVG 贝塞尔曲线真连线**（点击两点或拖拽建线、点线删除），按集合相等判定；标记题用 `markImage`（data URL，1.5 MB 内）、`markPoints`（百分比坐标）、`markTolerance`（默认 5%），作答为 `"x,y"` 数组并按容差半径一一匹配
- **理论题批量导入**：CSV 模板覆盖全部 9 种理论题型，支持追加 / 覆盖、重复跳过与逐行错误提示，支持导出当前理论题；一次可导入数千题，仅在服务端持久化一次
- **随机抽题组卷**：按设定数量（1–5000）与题型 / 章节 / 包含标记 / 排除标记从大题库随机抽题，打乱题目顺序与各题选项顺序；试卷 `optionOrders` 保存「显示位置 → 原始位置」，展示与判卷统一 `reorderOptions`，乱序后答案对应不变
- **百分制评分规则**：满分 100 分，A 档 90–100、B 档 80–89、C 档 60–79、D 档 60 以下；管理端自由设定及格档位，判卷报告、考试历史与成绩 PDF 同步显示百分制得分、档位与及格状态
- **考试历史**：管理员工作台第五个导航项，分「考试记录 / 配置比对」两标签。结束考试、交卷归档、交卷完成三处自动埋点，按 `examKey + 会话 startedAt` 合并去重，冻结答卷、判卷、节点配置归档、比对结果、计时与 Wipe 状态；索引 `data/history/index.json` 与 `record-<id>.json` 分开写。支持按考试类型与 Lab/配置集筛选、搜索、得分率统计、导出当时 PDF、设为参考配置、删除；记录冻结并展示当场的考试类型标识
- **配置比对（选择性，纯设备实操必选）**：设备操作题没有文字答案，改为把归档的考试端节点配置与参考（标准）配置做**管理员自定义的选择性比对**并按结果折算得分；**纯设备实操考核必须启用比对（参考配置 + 至少一条规则），否则考试端禁止进入**。规则支持 `必须一样 / 允许不同 / 可忽略 / 不允许出现` 四种策略、`精确 / 包含 / 前缀 / 正则` 四种匹配方式，可指定设备、题目、权重与备注；评分可选按比例折算或全对才得分。参考配置可从历史导入或手工录入，参考行可一键生成规则，「+ 一键忽略常见噪声行」批量忽略时间/时间戳、加密密码、序列号/证书三类噪声。`ignore` 在参考与考试端双方剔除命中行，`present` 只要求存在同类行，`forbid` 命中即扣分。规则与参考配置按 examKey 哈希分文件存在 `data/history/`，未配置时设备操作题保持「人工」不擅自给分

### 从 UNL 生成物理拓扑

「拓扑图管理」页面提供两种来源，生成结果固定写入唯一一张「物理拓扑（UNL）」（按 `kind=physical` 定位，不再靠名称匹配；重复生成覆盖同一张底图与热点）。这张图是默认/考试端默认显示的第一张，只能通过下方两种方式更新，不能走「导入图片」：

- **从当前 Lab 生成**：调用 EVE-NG 的 `/nodes`、`/networks`、`/topology`（即 EVE 解析 .unl 后的物理拓扑视图），无需上传文件
- **上传 .unl 生成**：本地读取 .unl/.xml 实验文件（服务端解析，不执行文件内容）

解析与渲染在服务端完成，输出 SVG 底图，包含节点坐标、桥接网络与链路类型图例（**接口名改由悬停节点信息卡片展示**）。节点与网络按 `.unl` 里 `<node icon="...">` / `<network icon="...">` 声明的**图标文件名**加载 EVE-NG 官方图标，以 data URI 内嵌并去重；找不到时才用兜底形状，页面会显示「UNL 图标命中 X/Y」。图标统一放在项目内独立目录 `assets/eve-icons/`（327 个 EVE-NG 官方 SVG/PNG，可直接增删），可用 `EVE_LAB_ICONS_DIR` 覆盖；**桌面版与 Web 交付包都自带该目录**（`scripts/pack-web.mjs` 会把整个目录放进 zip 根目录），缺少时生成的物理拓扑会退回兜底形状。链路样式与配色沿用参考实现（UNL 拓扑工作台）和 EVE-NG Pro 7.4 Web UI 的同一套逻辑：`linkOptions` 合并网络/接口属性、`connectorSpec` 支持 Straight/Bezier/Flowchart/StateMachine、`linkNumber` 解析 width/srcpos/dstpos/labelpos/midpoint 等；颜色取 EVE 主题 `link=#3e7089`（以太网）、`serial=#ffcc00`（Serial/POS）。`topologyLayout()` 按 UNL 原坐标等比放大间距生成紧凑布局；线缆回到中心直连的**直线**形态并沿用 EVE 链路的颜色 / 虚线 / 宽度选项，**共线且区间重叠的链路自动分配不同车道**，整条直线连同端点一起沿法向平移成平行直线束，垫一层半透明深色底描边保证亮黄色 Serial/POS 在浅色网格上可读。**端口类型识别**：

| 类型 | UNL 中的连接方式 | 图示 |
| --- | --- | --- |
| 以太网 | `network_id` 桥接网络（两端成链，多点网络画成云） | `#3e7089` 实线 |
| Serial | `remote_id` + `remote_if` 直连（network_id=0）、`/topology` 的 `type=serial`，或接口名 `Serial1/0` / `S1/0` | `#ffcc00` |
| POS | 同 Serial 直连方式，或接口名 `POS0/0` / `type=pos` | `#ffcc00` |

只按 `network_id` 分组会漏掉全部 Serial/POS 链路（它们在 EVE-NG 中不占用桥接网络），本项目对两条路径都做了识别，并在页面上显示各类型的链路数量统计。

**节点热点自动绑定**：生成物理拓扑时会按等比放大间距后的 UNL 节点坐标，把每个节点自动绑定成一个可点击热点（`TopologyHotspot`：nodeId / name / 相对底图宽高的百分比坐标），与 SVG 渲染共用同一套 `topologyLayout()`，保证热点严格落在节点图标中心；用百分比而非像素，底图在 `<img>` 里任意缩放后仍对准。热点按 `examKey` 随拓扑图存储，重复生成会覆盖旧绑定，移除底图时一并清除。考试端主页与「拓扑图」独立窗口会叠加**完全透明**的圆形点击区（无边框/底色/hover 效果，视觉上等同于直接点节点图标），**点击即可打开该设备的控制台标签**；管理端预览区显示「已自动绑定 N 个节点热点」并叠加只读热点圈，悬停可查节点名与 ID。早期手工热点编辑已废弃，现由 UNL 生成全自动完成。**「从当前 Lab 生成」走 EVE `/topology`**，该接口常把 `type` 统一标成 `ethernet`，真实端口类型只体现在 `source_label` / `destination_label` 里，所以端口判定改为**接口名优先、显式 type 其次**；另外 `node↔node` 且无 `network_id` 的链路按直连特征兜底判为 Serial/POS，避免统计为 0。

**简洁直连线缆 + 平行链路自动错开**（接口名改由悬停卡片承载后的重新设计）：拓扑图**不再绘制接口标签、端口圆点与短桩线**，线缆退回最初版的**中心直连**形态（尊重 EVE `linkstyle` 的 Straight / Bezier / Flowchart / StateMachine）。为解决「线缆重合」并保持整齐，渲染前先按**同一对节点**把平行链路分组，N 条线**中心对称分布**（1 根居中；2 根一上一下；3 根中间一根 + 上下各一根；以此类推，`off=(k-(N-1)/2)*gap`，`LANE_GAP=12`、上限 `LANE_MAX=26` 小于节点半宽），整条直线连同两个端点一起沿法向平移，形成一束**平行直线**；不同节点对却共线且投影区间重叠的链路再经冲突检测做对称微调，保证零重合；默认所有线缆都是直线，只有 EVE 显式配置非 `Straight` 的 `linkstyle` 时，未偏移的那条才保留原生曲线。先画线后画白色节点衬底，平移端点仍落在衬底内，视觉上只从卡片边缘进出。标题栏标注「平行链路展开 N」并提示「接口信息悬停查看」，链路中点 label 按平移后的端点定位。`topologyHotspots()` 与渲染共用 `topologyLayout()` 的 `px/py`，热点仍严格落在节点图标中心；解析、统计、链路构建与 EVE 选项逻辑未变。

### 考试端

- **考试类型与纯理论考核**：准备页始终提供「理论与设备实操综合考核」与「纯理论考核」选项；纯理论考核支持维护多份独立试卷（不绑定 Lab / .unl / 启动配置），在管理端「纯理论试卷列表」新建、复制、重命名、切换与删除，考试端准备页按试卷选择进入；每份试卷的题目、时长、答卷、倒计时会话与考试历史相互隔离；只需所选试卷含理论题，不要求连接 EVE-NG Pro 或启动设备；全屏只锁定主屏单屏，使用独立主页面壳与**答题卡布局**（题号矩阵 + 当前题作答区，不复用设备部分的物理拓扑、章节目录与双屏窗口框架），顶栏只保留试卷标题、辅助工具、倒计时与结束考试；答题区支持**标记待复查**（标记后按「仅看标记」回看重答，不参与计分），判卷报告省略配置采集与 Wipe 流程，历史记录标注并筛选考试类型
- 涉及设备操作时，进入后先选择考试 Lab 与启动配置（记住上次选择；缓存里的配置集若不属于当前 Lab 会自动回退默认），可按需 Wipe/开机全部节点；准备页节点表与管理端一致，镜像列只显示镜像名
- **考试 Lab 选择**：启动时**先读取 EVE 的 Lab 列表并校验缓存值，再拿校验通过的路径请求配置集与节点快照**，避免用失效路径打到 EVE。缓存值按路径/文件名唯一匹配到列表中的真实 path（忽略前导斜杠、反斜杠与大小写）；匹配不到或存在同名多义时清空并提示重新选择。下拉只渲染列表中的真实 Lab，不再插入重复的「缓存兜底项」；默认只显示文件名、不显示路径，仅当存在同名 Lab 时才附目录加以区分。「↻ 刷新列表」可随时强制重新拉取（`?refresh=1`），连接 EVE 或新建 Lab 后无需重启应用
- **环境就绪门禁**：只有「Lab 属于已加载的可用列表 + 配置集合法 + 节点快照成功且确实有节点 + 当前无节点操作进行中 + 全部节点均为运行中」才允许点「进入考试」；点击时再读一次 EVE 实时节点状态，列出未开机 / 启动中节点名称与状态并阻止进入。未就绪时底部直接显示具体原因，按钮与美化提示浮层同步禁用/提示。所有节点操作按钮（按所选启动配置重置并开机、全部开机/关机/Wipe、单节点开机/关机/Wipe、配置集下拉、刷新节点状态）共用同一套门禁，并按节点实际状态细化：全部已运行时「全部开机」禁用、全部已停止时「全部关机」禁用。进度、结果与确认文案两端统一，Wipe 明确说明恢复预配并关机
- **单屏主页 + 双屏工作区全屏锁定**：进入考试后桌面端建立无边框窗口覆盖所有显示器并集（让浮动窗口可跨屏幕拖动），但考试主页（物理拓扑与顶栏）只占主屏矩形，不横跨拼接缝；双屏时「考试内容」「设备控制台」「拓扑图」默认排在副屏，只有一块屏时主页铺满该屏、窗口按单屏位置打开。禁用移动、缩放、最小化与关闭，拦截 ESC / F11 / Alt+F4，隐藏任务栏入口；显示器热插拔自动重算覆盖范围。只有点「结束考试」才解除并恢复主窗口；Web 版降级为浏览器全屏
- **内置记事本与计算器**：仅考试端提供，全屏环境下无需切出桌面。记事本支持新建 / 打开 .txt / 保存为 .txt / 字号调节与本机自动暂存；计算器支持四则、括号、百分比、平方根、内存与键盘输入，均为自绘 UI
- **服务端权威倒计时**：进入考试时服务端按 `examKey` 建立 `startedAt/deadlineAt`，所有窗口（主页/答题/控制台）只读同一个截止时间每秒重算；刷新页面、重开答题窗口、关闭考试窗口、临时退出应用、甚至倒计时已归零都继续按绝对时间倒数，**只有点「结束考试」才终结会话**（`endExamSession` 标记 `endedAt`），之后再次进入才新建计时。超时后服务端拒绝修改答案（仍允许提交交卷）
- **主页显示物理拓扑**：拓扑图管理的第一张（「考试端默认显示」），恒为物理拓扑；尚未生成时按「未生成 / 未读取到拓扑图 / 逻辑图未导入」显示对应引导，生成后自动带出节点热点
- **独立窗口**：顶栏右上角直接打开「考试内容」「设备控制台」「拓扑图」，「记事本」「计算器」收进「辅助工具」下拉菜单；五个窗口各自独立、不互相绑定，可拖动、缩放、多窗并存、点击置顶，窗口内不再出现关联其它窗口的按钮。层级用真实 z-order 栈管理：点击窗口只把目标提到最上，其它窗口相对顺序不变。纯理论考核不打开「考试内容」浮动窗口，答题区直接内联在主页面
- **设备控制台多标签**：点击左侧设备（或从考试内容/拓扑点击节点）新建标签，每个标签一条独立会话，切换保留连接，标签可单独关闭。终端区只有一个 xterm（未打开标签时为中性空态），`ResizeObserver` 在窗口拖动/缩放时自动 fit；节点停止时 `url` 端口为 0，按 EVE 规则 `32768 + 节点 ID` 推算 console 端口。拖动/拉伸独立窗口时不会向终端注入鼠标乱码，采用多层防护：
- **治本 1（键盘门禁，与厂商/编码无关）**：`ConsolePage` 维护 `keyQuotaRef`，`attachCustomKeyEventHandler` 在真实 `keydown`（以及输入法 `compositionend`）时发放一次配额（上限 2、时效 500ms）；`term.onData` 只在有配额时才把数据发往设备。鼠标报告、窗口拉伸产生的内部序列都不伴随 keydown，因此无论 X10/SGR/URXVT 哪种编码、走哪个通道都会被丢弃。相比「鼠标移动后 N 毫秒静默」，这不会误伤边打字边动鼠标的正常输入。
- **治本 2（onBinary 通道整体丢弃）**：查证 xterm 5.5 源码，`CoreMouseService.triggerMouseEvent` 在 `DEFAULT === _activeEncoding` 时走 `coreService.triggerBinaryEvent`，且全库 `triggerBinaryEvent` 唯一调用点就是鼠标报告——即 `onBinary` **只承载** DEFAULT/X10 编码（纯 3 字节、无 ESC 前缀）的鼠标报告，正常键盘输入全部走 `onData`。所以 `term.onBinary` 直接整体丢弃（诊断记录标记 `sent=false`）；`sanitizeOutbound()` 负责 `onData` 通道带 ESC 头的 SGR/URXVT/X10 序列。此前用要求 `ESC[M` 头的正则去「过滤后发送」，永远匹配不到无前缀的 3 字节报告，是反复修不好拉伸乱码的重要原因。
- **治本 3（后端绝不写多余字节）**：`telnet-proxy.ts` 收到 resize 帧**只接收、不写 socket**。此前会回写 Telnet NAWS 子协商 `IAC SB NAWS … IAC SE`，但 EVE 的 console 端口是裸串口 TCP 转发、不解析 Telnet 协商，这 9 字节会被设备当成键盘输入回显成乱码——这是「所有厂商拉伸都冒字符」的根因。另加 `sanitizeDeviceInput()` 字节白名单，只放行可打印字符、常用控制键与已知按键 ESC 序列，其余 ESC 序列 / IAC / C1 控制字节整条丢弃；`ws.on('message')` 只接受合法 JSON、解析失败直接丢弃、未知类型一律不写设备。
- 辅助兜底：① `disable-mouse-reporting.ts` 在 xterm 内部锁定 `CoreMouseService`（协议 `events` 置 0、`activeProtocol` 恒 NONE、覆盖 `triggerMouseEvent`）；② 接收端 `stripMouseTrackingEnable` 字符级状态机拦截设备下发的 `CSI ? 1000/1002/1003/1006/1015 h`（能处理序列被拆在任意字节位置），`stripMouseReports` 流式过滤回显报告；③ 前端 resize 250ms 防抖 + 尺寸去重，拖拽期间不发、结束时由 `flushResize()` 一次性同步；④ 标题栏 / 缩放手柄通过全局 `eve-window-drag` 事件静默，拖拽期间在 **document 捕获阶段**拦截鼠标事件（xterm 的 mousedrag 挂在 document 上，容器拦截无效）；⑤ 诊断数据仍可在 DevTools 控制台用 `__consoleDiag()` / `__rxDiag()` 导出（含通道、是否发送、是否有真实键盘事件），界面不再显示 TX 诊断条。RDP 会话在拖拽期间不转发鼠标/键盘到远端桌面
- **终端右键菜单**：Telnet 终端区右键弹出「复制选中 / 粘贴 / 全选」，左键拖选文本后即可复制（无选中时复制项禁用）。粘贴走受控发送通道：换行统一 CRLF/LF → CR，再经 `sanitizePasteText()` 过滤鼠标报告类编码，后端字节白名单兜底；不经过键盘门禁（粘贴不是 keydown），但仍记录诊断。剪贴板 API 不可用时复制退回 `execCommand`，粘贴可改用 Ctrl+V。VNC / RDP 标签不接管右键，点击别处 / Esc / 失焦自动关闭菜单。
- **VNC 控制台（noVNC）**：`@novnc/novnc` 的 `RFB` 客户端连到同源 `/ws/vnc` 代理，后端把 WebSocket 二进制帧原样透传到 EVE 的 VNC(RFB) TCP 端口（等价于 websockify）。每个 VNC 标签一条独立 RFB 会话，支持 `scaleViewport`/`resizeSession`、VNC 密码提示、连接状态提示。端口优先取 EVE `/nodes` 返回的 `url`，动态端口环境下以该值为准；无端口时按 `5900 + 节点 ID` 兜底
- **RDP（EVE 7.4 HTML5 通道）**：`rdp` / `rdp-tls` 节点先向 EVE 的 `/api/labs{lab}/nodes/{id}/console/ticket` 取 ticket（请求体必须带 `mode:"guac"`，否则 EVE 返回 `RDP consoles stay on the HTML5 client`），再经本地 `/ws/console` 代理连 `EVE /console-ws?ticket=...`，用 Guacamole 客户端在标签内嵌真实桌面画面（鼠标/键盘输入）。**关键：EVE 的 Guacamole 握手较特殊**——服务端先发 `args` 指令，客户端须依次回 `size/audio/video/image/timezone/name` 再 `connect`，否则报 `Console handshake failed (512)`；标准 `Guacamole.WebSocketTunnel` 不处理这套握手，故项目内 `eve-guacamole-tunnel.ts` 按 EVE 前端逻辑手写。代理 `/ws/console` 做 WebSocket 双向透传（文本帧 + `guacamole` 子协议 + 就绪前缓冲），后端忽略 EVE 自签证书。每个标签独立会话，节点必须处于运行状态 EVE 才发票据；取票据与建连各有超时和「重试连接」按钮
- **结束考试**：只提交答卷并锁定考试（**不自动执行交卷**）；进入考试后禁止切换角色。交卷需手动点「打开交卷窗口」→「执行交卷流程」，流程为：采集节点运行配置 → 本机归档 → Wipe 擦除（节点自动关机）→ 下载配置 ZIP。**数据保护**：任一节点采集失败、或本机归档失败，都会中止流程、绝不执行 Wipe（避免丢失现场配置）；Wipe 单独失败可用「仅重试清理」补做；采集与归档全部成功后才允许清理
- **配置下载为 ZIP**：每个节点一个独立 txt（`编号-节点名.txt`），另附答题概况汇总 txt，打包成 `eve-lab-configs-时间戳.zip` 下载
- **动态物理拓扑 + 节点信息卡片**：物理拓扑不再只是「生成一次的图片」。`GET /api/topology/live?lab=&cs=` 由后端按 EVE-NG 官方 API 聚合节点 / 网络 / 链路 / 接口 / 系统状态（`topology-live.ts`，TTL 8s 缓存 + in-flight 去重 + 单会话复用）；`GET /api/topology/live/node/:id` 在鼠标停到节点热点上时按需返回单节点详情、模板描述与接口列表（`network_id`），渲染成浮层卡片。前端仅在拓扑窗口打开时以 9 秒间隔低频轮询，后端比对结构签名（节点坐标 / 接口 / 链路 / 网络）**有变化才重绘底图**并重绑热点，返回新 `imageVersion` 让 `<img>` 刷新；只有由 EVE API 生成的物理拓扑会自动重绘，上传 .unl 生成的不会被覆盖。悬停卡片按热点位置自适应上下放置并限高，内容用两列紧凑网格 + 接口两列色点列表，去掉 UUID / NVRAM / 冗长控制台 URL 等低价值字段，接口名规范化；接口列表**只显示已连接端口**；`config` 编号经 `/configsets` 换成**具体配置集名称**（未配置 / 默认（Default）/ 如「HCIE R&S_Lab1」），卡片改为完全不透明。
- **拓扑图窗口缩放**：`ZoomableImage` **默认自动适应窗口**（图片加载 / 窗口尺寸变化 / 切换拓扑图时自动 fit 居中，用户手动缩放后不再覆盖），去掉 `适应窗口` 与 `重置视图` 按钮，缩放改为**自绘滑块**（对数刻度 0.2–5 倍，不用原生 range 控件）+ 滚轮以指针为锚点缩放 + 拖拽平移。修复放大发糊：旧版把已栅格化的 `<img>` 用 CSS `transform: scale()` 放大，SVG 也被当位图放大；现在把 `<img>` 布局宽度直接设为 `baseW * scale`，浏览器按目标尺寸重新矢量渲染，内容坐标不变，热点百分比定位与锚点缩放公式也不变
- **自动判卷与评分**：按题目分类（纯理论题 / 带配置的题，详见使用手册 4.4.4）分别适用规则 T / D；试卷目标满分恒为 100 分，全部题目等权，按「可自动判分题」题数等比折算（`系数 = 100 ÷ 可自动判分题数`），抽题数量不再影响满分（1000 道题抽 120 道全对仍为 100 分 A 档）；人工题单列且不进分母，空卷显示「尚未判分」而非 D 档；综合考核支持设定理论 / 设备实操计分权重（默认 50 / 50，合计 100 分）并分列统计；比对规则按「显式 `questionId` → 节点匹配且每条规则只归属一道题」分配，避免重复计分；及格档位至少保留一个。判卷报告、考试历史与 PDF 同步带上折算系数、分类得分与逐题得分
- **PDF 导出**：判卷结果 + 同一次考试归档的节点配置合成一份 PDF（含中文字体渲染），按 `examKey` 隔离，不会混入其它考试的配置；考试历史里也可导出冻结快照版的当时 PDF
- **交卷完成留痕**：报告加载完成后调用 `historyCapture` 补记 Wipe 状态，确保每次会话在「考试历史」里都有完整快照

### 文案与提示逻辑

全项目用 `data-hint` + `TooltipHost` 自定义浮层（替代 Chromium 在 Windows 上的系统风格原生 `title`）。提示**只在需要时出现**，不是「每个按钮都挂一条」：

- **禁用原因**：控件被禁用时说明「为什么不能点」，且优先说控件自身的原因，再回退全局门禁原因。例如「全部开机」禁用时区分「全部节点已在运行中，无需再次开机」与「节点快照读取失败：…」；「进入考试」用 `enterBlockReason`，节点操作用 `operateBlockReason`（同一组条件、措辞面向各自动作）。
- **隐藏信息**：文字被 `truncate` 截断、图标按钮（`×`）、透明节点热点、构建号徽标等，提示补充看不到的完整内容；未截断或文字已自解释时不提示。
- **按场景分派状态文案**：加载中 / 读取失败 / 空 / 就绪各说各的。准备页空节点表按「快照读取中 → 快照失败 → Lab 列表失败 → 无可用 Lab → 未选择 → 已选但无节点」给出不同引导；答题页区分「试卷读取失败」与「考试尚未组卷」；交卷报告区分判卷「正在加载 / 读取失败 / 无题目」与流程「已完成 / 执行中 / 已中断 / 待执行」；拓扑页按物理/逻辑给出不同空态引导（物理拓扑只能由 UNL 生成，逻辑拓扑才可导入图片）。
- **术语一致**：主页固定显示第一张物理拓扑，独立窗口名为「拓扑图」（可切换物理 / 逻辑图）；连接状态、节点 `status=1/3` 启动中、厂商摘要、成功/失败提示配色均按实际状态渲染。

## 数据隔离模型

除题库全局共享外，其余考试数据均按 `examKey = Lab 路径 || 配置集名称` 隔离，互不影响；纯理论考核使用全局理论上下文，不绑定 Lab 与启动配置：

| 数据 | 隔离方式 |
| --- | --- |
| 站点（设备分组） | Lab + 配置集 |
| 拓扑图管理（多张底图） | Lab + 配置集 |
| 试卷（组卷结果） | Lab + 配置集 |
| 答题记录 | Lab + 配置集 |
| 比对规则 / 参考配置 / 比对报告 | Lab + 配置集 |
| 考试历史 | 记录内保存 examKey，可按 Lab / 配置集筛选 |
| 题库 | 全局共享 |

管理端不传参数时按管理端当前保存的 Lab/配置集读写；考试端通过 `?lab=&cs=` 显式指定其选定的考试上下文。空 / Default 配置集统一视为「默认」。

**答案隔离**：题库标准答案、标记题标准坐标、考试历史明细与配置比对规则仅管理员端可访问；考试端读不到参考答案，判卷报告与 PDF 在考试端只显示得分与判定，判卷全部在服务端完成。

## EVE-NG 配置

进入「管理员工作台 → 连接与实验室 → 编辑连接」：

- 协议：https（EVE-NG Pro 默认）/ http
- 主机地址 / IP、API 端口（默认 443）
- 用户名 / 密码（前端不回传密码明文，只显示「是否已设置」）：编辑连接时留空＝不修改，点「清空」按钮＝显式清除，输入新值＝更新；后端用 `__KEEP__` 哨兵区分这三种情况

**手动连接**：应用启动时不自动登录 EVE-NG Pro，填写连接配置并保存后，点「连接与实验室」或考试准备页顶部的「连接 EVE-NG Pro」建立会话；断连门控仍保留，连接失败或断开时清空来自 EVE 的旧数据并禁用相关操作。

**Lab 路径不是连接参数**：连接成功后从左侧文件夹列表点选 Lab 即设为当前考试 Lab；启动配置在页面上切换。EVE-NG Pro 使用自签证书，客户端已配置忽略校验。注意：EVE 同一用户只能在一个位置登录，重复登录会使前一个会话失效。

## 配置采集说明

EVE-NG API 不提供读取 running-config 的接口；采集通过节点 console（EVE 返回的 `telnet://` 节点 URL）用 Node `net` 直连，发送厂商对应查询命令（自动处理无需密码的 enable、过滤 Telnet 协商字节与 ANSI 转义序列）。节点若处于用户模式且 enable 需要密码，请先取消设备 enable 密码或改用特权模式启动配置。

可靠性约束：

- 连接目标解析前后端共用 `shared/console.ts`：优先用 EVE `url` 的真实端口（含 rdp url 的 `target` 主机），缺失时按 `32768 + 节点 ID` 兜底；不再出现采集端固定 `32769` 导致采错设备。
- 所有 Lab 节点都以 console 接入，但仍**按 EVE 节点标注的厂商**选择命令；厂商标注缺失时才用 console 提示符（`<Huawei>` / `<H3C>`）兜底。
- 各厂商的会话级命令（`screen-length 0 temporary`、`screen-length disable`、`terminal length 0`、`set cli screen-length 0`）只对当前会话有效；采集前会进入对应的 console/line 视图永久关闭分页并保存，再补发会话级命令兜底：
  - 华为/VRP：先探测 `system-view immediately`（立即生效模式，无需 commit）；不支持时退回 `system-view`，并按提示符中的 `~` / `*` 判断是否为 VRP8 两阶段模式，是则发 `commit`。随后 `user-interface console 0` → `screen-length 0` → `return` → `save` → `screen-length 0 temporary`
  - H3C/Comware：`system-view` → `line console 0` / `user-interface console 0` → `screen-length 0` → `return` → `save force` → `screen-length disable`
  - Cisco/IOS：`enable` → `configure terminal` → `line console 0` → `length 0` → `end` → `write memory` → `terminal length 0`
  - 锐捷/RGOS：`enable` → `configure terminal` → `line console 0` → `length 0` → `end` → `write` → `terminal length 0`
  - Juniper/Junos：`set cli screen-length 0`（官方无持久化 console 分页配置，只能每会话设置）
  - Linux/VyOS：无分页，直接读取 `cat /etc/config/config`
  - VPCS 等非厂商模拟 PC：**不采集、不报错**，前端与服务端双重跳过
- **按站点选择性导出配置**：在管理端「站点管理」里，每个已绑定设备前有采集勾选框（`Site.exportNodeIds`），并支持站点级「全选采集 / 清空采集」。只要任一站点配置过采集选择，结束考试时就只导出被勾选设备的运行配置；未做任何勾选时默认采集全部非 VPCS 设备。选择随站点按 `examKey`（Lab + 配置集）隔离保存。未修改配置的设备可取消勾选，跳过采集。
- 命令执行中自动应答 `---- More ----` 分页、`[Y/N]`、`(y/n)[n]` 确认与文件名输入，避免卡在交互式提示。
- 超时、连接关闭、命令未返回提示符、结果不像完整配置（半段/命令错误）均判为**失败**，不再把部分文本当作成功。
- 采集并发上限 4，避免一次性对大量节点建立连接；采集前先向 EVE 读取实时节点状态，未开机节点直接判「节点未开机」失败，不再误报采集成功。
- 只有全部节点采集成功且本机归档成功后才执行 Wipe；归档文件按 `examKey` + **当前考试会话**（`sessionStartedAt`）双重隔离，上一场考试的旧归档不会显示成「已采集并保存」，也不会进入比对、判卷 PDF、历史与下载 ZIP；失败或空配置一律拒绝归档。
- 答案按题目 ID 增量合并（避免多窗口覆盖），提交后冻结；作答同步写 localStorage 镜像，交卷时先提交最终答案再关闭答题窗口，防止最后答案丢失。
- `data/store.json` 解析失败时自动改名备份（`*.corrupt-<时间戳>`），不静默用空库覆盖原数据。

## 本地 API（Fastify 代理）

渲染进程不直连 EVE（规避 CORS 与自签证书问题），全部走本地服务：

- 配置：`GET/POST /api/config`、`POST /api/config/test`
- EVE：`POST /api/eve/login`、`GET /api/eve/status`、`POST /api/eve/console/ticket`、`GET /api/eve/folders`、`GET /api/eve/labs`、`GET /api/eve/configsets`、`POST /api/eve/apply-configset`、`GET /api/eve/snapshot`
- 节点操作：`GET /api/eve/nodes/{start|stop|wipe}?path=&id=`
- 站点：`GET/POST /api/sites?lab=&cs=`
- 题库：`GET/POST /api/questions`、`PUT/DELETE /api/questions/:id`、`GET /api/questions/template`、`GET /api/questions/export`、`POST /api/questions/import`
- 评分规则：`GET/POST /api/grade-rule`（满分 100，及格档位 A/B/C/D 可配置）
- 试卷 / 答题：`GET/POST /api/papers`、`PUT/DELETE /api/papers/:id`（纯理论多试卷）、`GET/POST /api/paper?lab=&cs=&paperId=`、`POST /api/paper/random`（随机抽题与题目 / 选项乱序）、`GET/POST /api/answers?lab=&cs=&paperId=`
- 拓扑图管理：`GET/POST /api/topology/maps?lab=&cs=`、`PUT/DELETE /api/topology/maps/:id`、`POST/DELETE/GET /api/topology/maps/:id/image`
- 物理拓扑：`POST /api/topology/unl?lab=&cs=`（body 传 `xml` 为上传 .unl，否则从当前 Lab 的 EVE API 读取）
- 动态物理拓扑：`GET /api/topology/live?lab=&cs=`（聚合 + 签名变化自动重绘）、`GET /api/topology/live/node/:id?lab=&cs=`（悬停卡片详情）
- 采集 / 导出：`POST /api/export/configs`、`POST /api/export/save`、`GET /api/export/latest`、`POST /api/export/pdf`
- 判卷：`GET /api/grade?lab=&cs=`（返回卷面 `score / maxScore`、百分制得分、A/B/C/D 档位与及格状态，含设备操作题按比对折算的得分）
- 考试历史：`GET /api/history`、`POST /api/history/capture`、`GET/DELETE /api/history/:id`、`GET /api/history/:id/pdf`、`POST /api/history/:id/reference`
- 配置比对：`GET /api/compare/ready`、`GET /api/compare`、`GET /api/compare/report`、`POST /api/compare/rules`、`POST /api/compare/reference`
- 控制台 WebSocket：`/ws/telnet`（Telnet<->WebSocket，过滤 IAC）、`/ws/vnc`（VNC/RFB 二进制透传）、`/ws/console`（EVE 7.4 统一控制台，RDP 用，Guacamole 文本帧双向透传 + 就绪前缓冲）
- EVE 401/会话超时自动重新登录；EVE-NG Pro 7.4 的批量节点接口失效，节点批量操作按官方 Web UI 方式逐台并发调用

## 技术栈

- 前端：React 18 + TypeScript + Vite + Tailwind CSS + zustand + xterm.js + noVNC(`@novnc/novnc`) + Guacamole(`guacamole-common-js`，RDP 桌面)；所有确认框与输入框统一为 Promise 化弹窗（`lib/dialog.ts` + `components/ui.tsx` 的 `DialogHost`，挂在主入口，主页面与独立窗口共用），不再使用浏览器原生 `window.confirm` / `window.prompt`；所有悬停说明统一为 `data-hint` + `components/TooltipHost.tsx` 的深色浮层（带箭头、淡入、自动避开视口边缘，禁用按钮也能命中），不再使用 Chromium/Windows 系统风格渲染的原生 `title`
- 本地后端：Fastify + ws（仅监听本机）
- EVE API：axios + tough-cookie（手动 Cookie 管理，HTTPS 忽略自签证书）
- 存储：纯 JSON 文件 `data/store.json`（连接配置、站点、拓扑图管理、题库、试卷、答题；拓扑底图存独立二进制文件）+ `data/history/`（考试历史索引与记录、按 examKey 哈希隔离的比对规则与参考配置）
- PDF：pdfkit（内置 simhei 中文字体回退）
- 桌面壳（可选）：Electron + electron-vite + electron-builder

## Electron 桌面版（可选）

```bash
# 国内建议设置 electron 镜像
set ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/
npm run dev          # 开发
npm run build        # 构建
npm run dist:win     # 打包 Windows 安装包
```

## 交付形态：为什么不用浏览器扩展

Web 版本质是**本机 Node 服务 + 浏览器前端**：Fastify 监听 `127.0.0.1:37888`，Telnet 代理用原始 TCP 连接 EVE 的 `32768+nodeId`，配置采集/判卷/倒计时/PDF/ZIP 与 `data/store.json` 文件存储都在该进程内。因此它**不能改造成 Chrome 扩展（Manifest V3）**：

- MV3 的后台是按需唤醒的 service worker，不能监听端口、不能作为 HTTP/WebSocket 服务端，也没有 `fs`；`chrome.sockets.tcp`（含 `tcpServer`）属于 2020 年已弃用的 **Chrome Apps** 平台，不是扩展 API，浏览器 WebSocket 也无法承载裸 Telnet 协议。
- 能跨过这些限制的只有 **Native Messaging**（扩展 ↔ 本机原生程序），但那仍需随机器安装并常驻一个本地进程——等于把现在的 `start-web.bat` 换成更复杂的注册/通信外壳，还多出商店审核与签名成本。
- 若只想要「点图标打开」的体验，扩展只能当快捷入口（打开 `http://127.0.0.1:37888`），后端一点没少；用浏览器书签或「创建快捷方式／安装为应用」即可得到同样的独立窗口，无需扩展。

所以保留两种形态：需要本地服务与独立窗口、自动更新时用 Electron 桌面版；需要浏览器访问时用 Web 包 + 启动器。

## 构建与版本

`package.json` 版本号**每次 `npm run release` 按远端最新 Release 自动递增 patch 位**（如 3.4.0 → 3.4.1 → …；大版本里程碑可用 `EVE_LAB_VERSION` 指定），确保 NSIS 覆盖安装时识别为升级而不是"已安装相同版本"。构建号格式 `4.0.0+YYYYMMDD-HHMM`（UTC+8，精确到分钟），用于进一步区分同版本内的多次打包。排查问题前先确认顶栏构建号，避免装到旧包。

- 构建号由根目录 `build-meta.cjs` 生成，两个 Vite 配置通过 `define` 在编译期注入前端 `__BUILD_META__`（Web 版与桌面壳共用）。顶栏右下角显示 `v4.0.5 · 20261226-2203` 与状态点，启动后静默检查一次更新；有新版时徽标变蓝并显示「有更新」，**桌面版与 Web 版点击都会打开更新中心**；悬停看完整构建时间；任意窗口控制台执行 `__BUILD_META__` 也能查。
- 打包脚本 `dist` / `dist:win` 串联 `build:info` 写出 `dist/build-info.json`；Web 版 `build:web` 写到 `dist-web/build-info.json`。
- 需要复现或人为指定构建号时设环境变量 `EVE_LAB_BUILD_ID`（注意：手动递增版本仍需走 release，因为它负责 bump version）。
- 每次交付前在 `CHANGELOG.md` 追加「构建号 + 变更摘要」条目，历史修复链路以 CHANGELOG 为准。
- `npm run release` 结束时会**只保留最新版本的交付包**：自动清除 `dist/` 中旧版本的便携 exe、Setup exe、blockmap 和 Web zip；`build-info.json`、`builder-debug.yml`、`win-unpacked/` 等非交付文件不受影响。

### 界面语言：中文 / English

顶栏右侧有「中文 / EN」切换器，默认中文。选择保存在 localStorage（桌面版为 Electron userData、Web 版为浏览器），并通过 `storage` 事件同步到所有独立窗口；独立窗口标题由主进程 `ui:set-lang` IPC 同步切换。

实现上**中文源码是唯一真值**：`lib/i18n-dict.ts` 存英文文案字典与含插值的通配模板，`components/I18nHost.tsx` 在 DOM 层用 MutationObserver + 微任务调度翻译文本节点与 `placeholder` / `title` / `data-hint` / `aria-label` / `alt`，切回中文按缓存精确还原。这样不改动任何业务字符串，「什么情况出现什么文本」的条件文案与禁用原因提示逻辑保持原样；xterm 终端被跳过以免破坏逐字格对齐。新增文案只需在字典里补一条，未收录的中文会原样显示。考试数据（题库、题干、Lab 名称、服务端错误信息）属于用户数据，不参与界面翻译。

### 更新中心：两种升级途径

顶栏右下角构建号徽标是**更新中心**入口。应用启动后静默检查一次，面板内可重新检查、查看各渠道状态与发布说明。

| 途径 | 适用 | 做法 |
|---|---|---|
| 在线更新（官方源） | 桌面版 / Web 版 | 检查官方 Release 的 `latest.json` 与仓库分支清单，验签 + 校验 SHA512 后桌面版静默安装；Web 版给下载入口 |
| 选择本地安装包 | 桌面版受限网络 | 浏览器从官方 Release 页面下载 Setup 后在更新中心选用，按已验签清单的 SHA512 校验再静默安装 |
| 双击新版 Setup | 手动升级 | NSIS 欢迎页先读注册表 `DisplayVersion`，明确显示「已安装 v4.0.4 → 升级到 v4.0.5」，同版本/降级也各有提示 |

本平台是**模拟考试平台**，不存在离线考场/内网升级场景，因此**不保留本地离线更新渠道**；`updates/` 目录只放发布用的在线清单 `latest.json`。

**网络栈与代理（能发现新版但安装包下载失败）**：桌面端「检查更新」与「下载安装包」统一注入 Electron `net.fetch`（Chromium 网络栈，遵循系统代理 / WPAD / PAC）。`updater.ts` 通过 `officialInstallerUrls()` 从官方 API 现取资产地址，并解析 302 得到 `release-assets.githubusercontent.com` 直链，按「清单直链 → `api.github.com` 资产端点 → CDN 直链 → API 返回的直链」逐通道重试；`update-download.ts` 下载后立即按官方清单校验 SHA512，全部失败才提示改用「选择本地安装包」。浏览器能打开官方 Release 页面但应用内下载不了时，用浏览器下载 Setup 后在更新中心选用，主进程会用已验签清单的 SHA512 校验再安装——不接受未验签清单或 SHA512 不符的安装包。EVE-NG Pro 的局域网 / WireGuard 访问与 GitHub 的直连 / VPN 访问是两条独立链路，四种组合均可使用。

**官方在线更新源已配置为 `NarakuEric/EVE-NG-Lab-Exam`**：编辑根目录 `update-source.json` 可换仓库 / API 基址（`githubApi` 可换国内可用的反代，`officialUrl` 可自定义）。该配置在**编译期固化进两端产物**，运行时可用 `EVE_LAB_GITHUB_REPO` / `EVE_LAB_GITHUB_API` 覆盖；不写入用户数据目录，避免被改成第三方源。在线渠道有两个入口：Release 的 `latest.json` asset，以及官方仓库 `main` 分支上的 `updates/latest.json`（Release 尚未上传时也能检测更新），两者取版本更高者。

```bash
npm run release          # 生成 updates/latest.json（在线清单）并自动签名
npm run publish:token    # 用 fine-grained PAT 推仓库文件 + 建 Release + 上传 4 个资产
```

`latest.json` 只含版本号、构建号、变更说明与 **Setup / Web zip 的 SHA512 与大小**；实际下载地址由 GitHub API 返回的 assets 动态取得。**清单由原作者 Ed25519 私钥签名**（`scripts/sign-manifest.mjs`，私钥在 `~/eve-lab-exam-signing/`、绝不进仓库，公钥 `signing/public-key.json` 编译期固化进两端）；桌面版只有验签通过且 SHA512 匹配的官方安装包才允许自动安装，未验签清单只给「前往下载」，避免装到冒名分发的版本。更新中心会显示「已验证 / 未验证」状态。外链打开限定在 github.com / githubusercontent.com 与作者主页 emulatedlab.com。

**首次发布 Release（让在线更新生效）**：仓库建好并不等于能自动检测更新，需要发布一个带资产的 Release。二选一：

```bash
# 方式 A：用 fine-grained PAT（Contents: Read and write）一次完成，token 存于项目外
npm run publish:token
```

- 方式 B：网页打开仓库 → Releases → Create a new release，tag 填 `v<当前版本>`，把 `dist/EVE-NG Lab Exam Setup <版本>.exe`、`dist/EVE-NG Lab Exam <版本>.exe`（便携）、`dist/EVE-NG-Lab-Exam-Web-<构建号>.zip`、`updates/latest.json` 四个文件作为资产上传后发布。

`latest.json` 必须作为名为 `latest.json` 的 Release asset 上传（应用通过 assets 动态取下载地址与 SHA512）。可选：把 `updates/latest.json` 也提交到仓库 `updates/` 目录，这样即使 Release 尚无资产也能检测版本（下载地址仍指向对应 tag 的 Release）。发布后应用启动会静默检查，顶栏徽标显示「有更新」。

**Web 版为什么不能自动安装**：Web 版本质是本机 Node 服务 + 浏览器页面，没有安装器且程序文件正被占用，不能自己替换自己。更新中心会显示新版本、发布说明和 Web zip 下载入口；解压覆盖后保留 `data/` 与 `update-source.json`，再用 `start-web.bat` 启动，考试数据不会丢失。

**为什么用 GitHub Releases 而不是别的**：

| 方案 | 结论 |
|---|---|
| GitHub Releases + 自有 `latest.json`（当前方案） | 零成本、公开可审计、SHA512 防篡改、支持国内 API 反代，最贴合开源单机模拟考试平台 |
| `electron-updater` + GitHub provider | 官方现成方案，但要引入依赖与 `publish` 配置、依赖 blockmap/launcher 约定；本项目已自写校验与静默安装，无需再加一层 |
| 自建更新服务器 | 需要公网服务器、证书与运维，开源免费项目收益不抵成本 |
| 浏览器扩展 | 上一节已论证：MV3 无法承载 Fastify / WebSocket / 裸 TCP，Native Messaging 仍需本机进程 |

**数据不丢失**：安装只替换程序文件，桌面版数据在 `%APPDATA%\eve-ng-lab-exam`，Web 版在解压目录 `data/`，两者互不干扰。

### 统一发布（两端分离、同步更新）

```bash
npm run release
# 或固定构建号复现：EVE_LAB_BUILD_ID=4.0.0+20261225-0541 npm run release
# 或指定精确版本（大版本里程碑）：EVE_LAB_VERSION=3.5.0 npm run release
```

一次执行依次完成：类型检查 → Web 前端/服务端构建 → 桌面端 `electron-vite build` → `electron-builder --win` → Web 交付包打包。**构建号只在流程开头生成一次**并通过环境变量传给所有子步骤，因此两端 `build-info.json`、顶栏徽标、交付包文件名完全一致，功能始终同步更新。

| 交付物 | 路径 | 运行方式 | 数据目录 |
|---|---|---|---|
| 桌面版 | `dist/EVE-NG Lab Exam <版本>.exe`（便携）、`dist/EVE-NG Lab Exam Setup <版本>.exe`（安装） | 双击 | `%APPDATA%\eve-ng-lab-exam\store.json`（Electron `userData`） |
| 在线更新清单 | `updates/latest.json`（已签名，发布时上传为 Release 同名 asset） | `npm run publish:token` 上传，应用在线检查 / 自动升级 | 同上（不触碰用户数据） |
| Web 版 | `dist/EVE-NG-Lab-Exam-Web-<构建号>.zip` | 解压后双击 `start-web.bat` | 解压目录内 `data/store.json` |

> **覆盖安装说明**：NSIS 安装包走覆盖升级（版本号递增触发），直接双击新版 Setup 即可；欢迎页由 `build/installer.nsh` 自定义，先读注册表 `DisplayVersion` 显示已装版本，再区分全新安装 / 升级 / 同版本重装 / 降级四种文案。便携版每次是独立文件，替换旧 exe 即可。两种安装方式都不会删除 `%APPDATA%\eve-ng-lab-exam` 下的数据。

**两端数据完全分离**：`start-web.bat` 把 `EVE_LAB_DATA_DIR` 指向解压目录下的 `data/`，不读桌面版 `userData`；换版本、换形态不会串数据。Web zip 自带精简生产依赖（`node_modules/`，不含 devDependencies），解压后约 12 MB 压缩包即可独立运行，无需项目源码、`npm install` 或全局依赖。`npm run pack:web` 可单独重打 Web 包。

## 界面规范（强制）

**后续添加任何新功能，一律沿用项目已有 UI 风格，禁止使用 Windows 原生或 HTML 原生控件。**
`npm run typecheck`（`npm run release`、Web 端构建都先跑它）会执行 `scripts/check-ui-style.mjs`，
只要出现原生下拉、原生弹窗或原生 title 提示，构建直接失败。

| 需求 | 必须使用的项目内实现 |
|---|---|
| 单选 / 下拉选择 | `components/ui.tsx` 的 `Dropdown`（含顶栏语言切换器） |
| 自由输入 + 候选建议 | `components/ui.tsx` 的 `SuggestInput` |
| 确认 / 输入弹窗 | `lib/dialog.ts` 的 `confirmAsync` / `promptAsync`（`DialogHost`） |
| 悬停提示 | `data-hint` 属性（`TooltipHost`），不用原生 `title` |
| 卡片 / 徽标 / 加载 / 独立窗口 | `Card` / `Badge` / `Spinner` / `FloatingWindow` |
| 图标 | 内联 SVG、`assets/eve-icons/`、`build/icon.ico`（`npm run icon` 生成） |
| 界面文案 | 中文为唯一真值，英文只加在 `lib/i18n-dict.ts`（`I18nHost` 负责 DOM 层翻译） |

视觉基调固定为 Tailwind 的 slate 灰底 / 白卡片、`rounded-xl`~`rounded-2xl` 圆角、`border-slate-200` 细边框、
蓝色（blue-600）主操作与选中态、emerald / rose 分别表示正常与危险；字号沿用现有 `text-xs`~`text-sm` 档位。
Electron 侧不使用 `dialog.showMessageBox` / `showOpenDialog` 等系统对话框。

> 唯一例外：上传图片 / .unl 文件时保留隐藏的 `input[type=file]`（系统文件选择器无法用 DOM 完全替代），
> 但触发按钮必须是项目风格的自定义按钮，输入框本身不可见。

## 目录结构

```
src/main/           Electron 主进程入口
  updater.ts        桌面端自更新：官方在线源、Chromium 栈多通道下载、直接 spawn 静默安装
  update-download.ts 安装包下载：官方通道回退 + 重试 + SHA512 强校验（不依赖 Electron，可回归测试）
  update-source.ts  更新源公共逻辑：版本比较、Release / 仓库分支清单、Ed25519 验签
  server/           Fastify 服务、EVE 客户端、JSON 存储、Telnet 代理、
                    UNL 物理拓扑解析/渲染、console 配置采集、自动判卷、PDF 导出
src/preload/        Electron 预加载脚本（含 ui:set-lang 窗口标题同步）
src/renderer/src/   React 前端（pages/admin 管理端、pages/exam 考试端）
  lib/i18n.ts       语言状态与翻译入口（localStorage + storage 事件 + useLang）
  lib/i18n-dict.ts  中→英文案字典与动态模板（1300+ 条）
  components/I18nHost.tsx  DOM 层翻译宿主；LanguageSwitch.tsx 顶栏语言下拉
  components/ui.tsx    统一 UI 组件：Card / Badge / Dropdown / SuggestInput / FloatingWindow / DialogHost
src/shared/         主进程 / 渲染进程共享类型
src/web/            Web 版入口（node dist-web/server.cjs）
scripts/release.mjs 统一发布：bump 版本号 → 一次构建两端 → 产出 updates/latest.json
scripts/publish-with-token.mjs 用 PAT 推仓库文件并上传交付包到 GitHub Release（在线更新源）
scripts/publish-github.mjs 备用：gh CLI 上传交付包到 GitHub Release
scripts/sign-manifest.mjs 用原作者 Ed25519 私钥给在线清单签名
signing/public-key.json 官方验签公钥（编译期固化；私钥在项目外的用户目录）
author.json          原作者身份单一来源（编译期注入 __AUTHOR_INFO__）
LICENSE / NOTICE / SECURITY.md  CC BY-NC-SA 4.0 非商用许可、署名声明、官方发布防伪说明
scripts/pack-web.mjs 打独立可分发的 Web zip（含精简生产依赖）
scripts/check-ui-style.mjs  UI 规范守卫：禁止原生控件，接入 typecheck
scripts/gen-icon.mjs 生成 build/icon.ico（与顶栏品牌图标一致）
build/installer.nsh NSIS 自定义欢迎页：检测已装版本、显示升级文案
updates/            在线更新清单源文件：latest.json（发布时上传为 Release asset）
update-source.json  官方 GitHub 更新源配置（编译期固化）
start-web.bat       Web 版双击启动器（独立数据目录）
build-meta.cjs      构建号生成 / build-info.json 写出 / 更新源读取
CHANGELOG.md         按构建号记录的更新日志
```
