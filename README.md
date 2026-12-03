# Android 16 WMS 业务架构与业务流程分析（WindowManagerService 全景）

基于 AOSP **`android-16.0.0_r3`**（API 36）逐文件实测、并以 **`android-15.0.0_r36`** 做同仓对照的窗口系统分析：讲清 WMS 的**业务架构**（角色、边界、接口面）与**业务流程**（窗口添加与首帧、布局与旋转、Insets/IME、输入与焦点、转场与动画、上下游协作），全部结论带 `文件:行号`，可直接打开源码核对。

## 文件

| 文件 | 说明 |
|---|---|
| `Android16_WMS_Analysis.html` | 阅读版：自包含单文件，30 张 Mermaid 图已内联并逐图带 放大 / 缩小 / 适配宽度 / 全屏 工具条，浏览器直接打开（需联网取 CDN 渲染引擎） |
| `Android16_WMS_Analysis.md` | 事实源：版本管理 / diff / 喂模型二次消费（Mermaid 为围栏块），6,162 行（`wc -l`） |
| `docs/SRC-MAP.md` | 核验底稿：源码地图 + 「⚠ 先验陷阱」清单（A16 里已经不存在的旧类名） |
| `docs/DELTA-A15-A16.md` | A15→A16 五个目录的文件级差异原始输出（`comm` 产物，§10 的证据链） |
| `docs/AGENT-FINDINGS.md` | 各分析代理回报的勘误原文与主编复核记录 |
| `sections/`（未入库） | 分节草稿，供流水线重装配 |

## 内容地图

- **§0** 导读：核验基线、引用规范、一分钟结论（含「三件已失效的旧心智模型」与其时间归属）
- **§1–§2 架构面**：进程模型与三条流（控制面 / 数据面 / 归因面）；system_server 里的服务装配顺序、`IWindowManager` / `IWindowSession` / `IWindow` 与 organizer 家族的**逐方法业务分组表**
- **§3 对象模型**：容器树、DisplayArea 装配、`WindowToken` 与非 Activity 窗口、Z 序（A16 靠 `WindowContainer.assignLayer` 递归，**无 `LayerAssigner`**）、窗口类型与 letterbox
- **§4 主流程一**：`addView` → `addToDisplay` → `relayout` 造 SurfaceControl → BLAST 同步 → `finishDrawing` → `commitFinishDrawing` → 首帧上屏（含 drawState 状态机与超时兜底）
- **§5 主流程二**：`performSurfacePlacement` 主循环、frame 计算（已外置到 `view/WindowLayout.computeFrames`）、可见性策略、旋转（`ScreenRotationAnimation` 已删，改走 Shell Transitions + `AsyncRotationController`）、配置下发与 relaunch 判定
- **§6 主流程三**：`InsetsStateController` / `InsetsSourceProvider` ↔ client `InsetsController` 的双向协议、控制权限租约、IME 显隐全链与 `ImeTargetVisibilityPolicy`
- **§7 主流程四**：input window 下发与 channel 建立、焦点决策树、`PhoneWindowManager` 的 key 分流、预测式返回（`BackNavigationController` ↔ shell `back/`）
- **§8 主流程五**：`Transition` / `TransitionController` ↔ WMShell `Transitions`、`TransitionInfo` 元数据、leash、WCT 回写通道、启动窗口与 RemoteTransition
- **§9 协作面**：ATMS 锁与职责切分、SurfaceFlinger 事务契约与 SurfaceSyncGroup、**WMShell 21 个子系统 × 与 WMS 的接缝全表**、Shell 线程模型、SystemUI 边界
- **§10 差异面**：A15→A16 差异（转场 legacy 收口 14 类 7,030 行、桌面窗口化 flag 66→168 与 `desktopmode/` 12,271→22,654 行、`IMultitasking*` 等新对外契约、dump proto 迁入 perfetto 命名空间）＋ OEM/应用适配三档清单
- **§11 可观测性**：`dumpsys window` 子命令与服务端落点对照、A16 的 `android.windowmanager` Perfetto 数据源体系、ProtoLog、ANR/BLAST 超时归因、**16 行「症状 → 第一步看什么 → 判读字段 → 对应源码」排障表**
- **§12 附录**：可复现的 clone/diff 命令、各包规模统计、wm 包 **257 个文件全量行数表**、30 项术语表、一手/二手参考、**审校修订记录**

## 核验方法

1. **单提交稀疏克隆**两版源码（GitHub 镜像，无需认证），命令见 §12.1；行号只在 `android-16.0.0_r3` 上成立。
2. 每条结论给 `相对路径:行号`；跨版本结论只允许「两版文件并排 diff + 行数统计」，**不引用任何 commit**（浅克隆无 `git log`）。
3. 可信度三档：`实测`（本地源码）、`二手来源`（仅 3 个已核验可访问的 URL）、`推断`（由结构推出的动机/运行时表现）。SystemUI 视图层、InputFlinger/BLASTBufferQueue native 侧、IMMS 内部本地无语料，共 75 处显式标「未证实」，不臆测。
4. 文档由 11 个分工分析代理并行产出 + 主编逐条二次复核；**代理推翻先验并被复核成立的 7 处**、主编主动补记 2 处，见 §12.7 表（例如：A16 无 `WindowManagerService.Lifecycle`/`Injector`；`WindowManagerPolicy` 握手已改 `init(Context, WindowManagerFuncs)`；`WindowManagerGlobalLock` 唯一实例在 ATMS，**「wm/am 共用一把锁」已不成立**；`LayerAssigner` 在 A15/A16 都不存在）。
5. 30 张 Mermaid 图全部通过 jsdom + mermaid@11 离线语法解析校验；MD 为唯一事实源，HTML 由脚本装配，两者同源同步。
