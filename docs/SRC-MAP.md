> 本文件是核验底稿（内部工作产物），随正文发布以便复核。文中 `.research/fb16`、`.research/fb15` 指分析机的本地稀疏克隆，复现命令见正文 §12.1。

# AOSP android-16.0.0_r3 frameworks/base 稀疏克隆 · 源码地图

仓库根（下文所有引用路径均相对此根）：
`/Users/gundam/work/DeepSeek/.research/fb16/`

- tag：`android-16.0.0_r3`（aosp-mirror/platform_frameworks_base，depth 1 + blob:none + sparse cone）
- 取回范围：`services/core/java/com/android/server/{wm,policy,input,am}`、`core/java/android/{view,window,graphics,os,util}`、`libs/WindowManager/Shell/src`
- 未取回：SystemUI（`frameworks/base/packages/SystemUI`）、`android.window.extensions`、native（`services/input/jni`、`native/services/surfaceflinger`）。需要时可单文件补取：
  `curl -sS "https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-16.0.0_r3/<path>?format=TEXT" | tr -d '\n' | base64 -d > 文件`
- A15 对照克隆（§10 差异用）：`/Users/gundam/work/DeepSeek/.research/fb15/`（同法，tag `android-15.0.0_r36`）

## 一、服务端 wm 包（`services/core/java/com/android/server/wm/`，250 项，172,118 行）

按体量的关键类（行数 = wc -l 实测）：

| 类 | 行数 | 职责锚点 |
|---|---|---|
| WindowManagerService.java | 10621 | 服务门面、mWindowMap、Session 管理、dumpsys window |
| ActivityRecord.java | 9713 | 容器树里的 Activity 节点（ATMS/WMS 双面） |
| ActivityTaskManagerService.java | 7700 | ATMS 门面（与 WMS 互为锁） |
| DisplayContent.java | 7255 | 单显示器容器根、surface placement、insets controller |
| Task.java | 7092 | 任务容器、windowing mode、bounds |
| WindowState.java | 5992 | 单个窗口（client Window 的服务端表示） |
| Transition.java | 4436 | 服务端转场收集/派发/提交（ShellTransitions 的另一端） |
| RootWindowContainer.java | 3984 | 容器总根、resume/top 计算 |
| WindowContainer.java | 3837 | 容器基类（配置下发、surface 池、层级） |
| ActivityStarter.java | 3788 | startActivity 落位 |
| TaskFragment.java | 3602 | 任务分片（Activity Embedding） |
| DisplayPolicy.java | 3365 | 每屏策略：focus 计算、policy 属性、SystemUI 交互 |
| ActivityTaskSupervisor.java | 3163 | ATMS 执行域 |
| WindowOrganizerController.java | 2851 | IWindowOrganizerController：WCT apply、organizer 注册、SurfaceControl 事务入口 |
| BackNavigationController.java | 2306 | 预测式返回（onBackInvoked）服务端路由 |
| DisplayRotation.java | 2250 | 旋转决策/动画/冻结 |
| WindowProcessController.java | 2226 | 进程在 wm 侧的替身（IApplicationThread 封装） |
| BackgroundActivityStartController.java | 2211 | 后台启动管控（lead 复核：原误记 2073，那是 RecentTasks） |
| RecentTasks.java | 2073 | 最近任务记录/快照 |
| TransitionController.java | 1935 | 转场编排（并行/priority/abort） |
| ActivityClientController.java | 1904 | IApplicationThread 反向通道 |
| TaskDisplayArea.java | 1852 | 任务显示区 |
| ActivityMetricsLogger.java | 1851 | 启动指标/reportLaunchTimeCycle |
| AccessibilityController.java | 1779 | 无障碍窗口/手势 |
| WindowManagerShellCommand.java | 1752 | dumpsys window 子命令 |
| AppCompatConfiguration.java | 1482 | 兼容策略配置（大小屏/letterbox 相关） |
| TaskFragmentOrganizerController.java | 1408 | Embedding 的 client organizer 通道 |
| WindowOrientationListener.java | 1371 | 方向传感器 |
| TaskOrganizerController.java | 1214 | ITaskOrganizerController |
| WindowManagerInternal.java | 1178 | 内部依赖注册中心 |
| WallpaperController.java | 1156 | 壁纸窗口 |
| LockTaskController.java | 1119 | 固定栈 |
| InsetsPolicy.java | 1098 | 服务端 insets 可见性策略（statusbar/navbar） |
| DisplayAreaPolicyBuilder.java | 1052 | DisplayArea 层级构建 |
| Session.java | 1039 | 每个 client 进程的 IWindowSession 实现 |
| ConfigurationContainer.java | 1002 | 配置容器基类 |
| DragState.java | 945 | 拖放 |
| AccessibilityWindowsPopulator.java | 903 | 无障碍窗口镜像 |
| KeyguardController.java | 883 | 锁屏状态 |
| DisplayArea.java | 883 | 显示区基类 |
| InsetsSourceProvider.java | 860 | 一个 insets source 的服务端 |
| ContentRecorder.java | 857 | 截屏/录屏 |
| TaskLaunchParamsModifier.java | 849 | 落位参数 |

子目录：`animation/`（仅 CurvedTranslateAnimation.java）、`utils/`。
包内自带文档：`BLASTSync.md`（一手权威说明，§4/§5 必读）。

**A16 服务装配实测（lead 复核 agent-1 后补）**：WMS 无 `Lifecycle` 内部类、无 `Injector`；由 `SystemServer.startOtherServices` 调 `WindowManagerService.main(...)`（`WindowManagerService.java:1231` 5 参）+ `publishBinderService`。`WindowManagerPolicy` 已无 `setWindowManager`，改 `init(Context, WindowManagerFuncs)`。锁模型：`WindowManagerGlobalLock` 唯一实例在 `ActivityTaskManagerService.java:397`，WMS 在 `:626` 持引用（借用）；AMS 自有 `ActivityManagerGlobalLock`（`ActivityManagerService.java:675`）——「wm/am 共用一把锁」在 A16 已不成立。`InputMonitor` 归 `DisplayContent`（`DisplayContent.java:1258`），不在 WMS。WMShell 一手文档在 `libs/WindowManager/Shell/src/com/android/wm/shell/docs/`（`overview.md`/`dagger.md`/`threading.md`/`sysui.md`/`patterns/`，实测存在）。
包内自带文档：`BLASTSync.md`（一手权威说明，§4/§5 必读）。

### ⚠ 先验陷阱（lead 实测校正，勿凭旧版印象）

- **A16 与 A15 都没有 `LayerAssigner.java` / `Layer.java` / `LayerList.java` / `LayerTask.java`**（已实测两版目录）。相对层级由 `WindowContainer.assignLayer(Transaction,int)`（`WindowContainer.java:2627`）、`assignChildLayers(Transaction)`（`:2698`）、`assignChildLayers()`（`:2711`）递归 + `mChildren` 位序 + Comparator 决定。
- `WindowTokenClient` / `WindowContext` / `WindowContextController` **A15 已存在，不是 A16 新增**；A16 在 `core/java/android/window/` 新增的是 `WindowBase.java`、`ActivityTransitionInfo`、`AppCompatTransitionInfo`、`ConfigurationChangeSetting`、`ConfigurationDispatcher`、`DesktopExperienceFlags`、`IMultitaskingController/Delegate`、`ITaskSnapshotManager`、`SystemUiContext`、`TaskSnapshotManager`。
- A16 wm 包**没有** `WindowState.isApplication()`/`isInTouchMode()`，也**没有** `DisplayAreaPolicy` 的 `BEFORE_CHILDREN_BELOW_TASKS` 常量（实际 feature 名以 `DisplayAreaPolicy.java` 为准）。
- A16 wm 包已删除 `AppTransition`、`AppTransitionController`、`RemoteAnimationController`、`ScreenRotationAnimation`、`SurfaceFreezer`、`WindowContainerThumbnail`、`AnimatingActivityRegistry`、`LegacyTransitionTracer`、`NonAppWindowAnimationAdapter`、`WallpaperAnimationAdapter`、`WindowChangeAnimationSpec`、`SimpleSurfaceAnimatable`（A15 均有）；但 `AnimationAdapter.java`、`LocalAnimationAdapter.java`、`FadeAnimationController.java`、`DimmerAnimationHelper.java`、`NavBarFadeAnimationController.java`、`SurfaceAnimator.java`、`SurfaceAnimationRunner.java` 仍在。
- frame 计算不在 wm 包：`core/java/android/view/WindowLayout.computeFrames`（§5 实测）；wm 包无 `computeFrameLw`。

## 二、服务端策略（`services/core/java/com/android/server/policy/`）

`PhoneWindowManager.java` 6779（key 拦截/全局手势/system bar 策略）、`WindowManagerPolicy.java` 1250（接口）、`PermissionPolicyService.java` 1388、`DeviceStateProviderImpl.java` 943、`SingleKeyGestureDetector.java` 569、`WindowWakeUpPolicy.java` 289。

## 三、client 框架（`core/java/android/view/`）

`ViewRootImpl.java` 13716、`SurfaceControl.java` 5518、`WindowManagerGlobal.java` 1147、`IWindowManager.aidl` 1206、`WindowInsets.java` 2063、`InsetsState.java` 994、`InsetsSource.java` 831、`InsetsController.java`、`InsetsAnimationControl*`、`IWindowSession.aidl` 383、`IWindow.aidl` 125、`Choreographer.java` 1654、`InputEventReceiver.java` 319。

## 四、window 公共/AIDL（`core/java/android/window/`）

`WindowContainerTransaction.java`、`WindowOrganizer.java`、`TransitionInfo.java`、`TransitionFilter.java`、`TransitionRequestInfo.java`、`TaskContainerTransaction? (见文件)`、`TaskFragmentTransaction.java`、`TaskOrganizer.java`、`DisplayAreaOrganizer.java`、`OnBackInvokedDispatcher.java`、`BackNavigationInfo.java`、`BackProgressAnimator.java`、`ActivityWindowInfo.java`、`ClientWindowFrames.java`、`WindowAnimationState.java`、`teams/`（TaskFragment 团队，A16 新）、
AIDL：`IWindowOrganizerController`、`ITaskOrganizer(Controller)`、`ITaskFragmentOrganizer(Controller)`、`ITransitionPlayer`、`IRemoteTransition(FinishedCallback)`、`ISurfaceSyncGroup`、`IWindowContainerToken`、`IDisplayAreaOrganizer(Controller)`、`IBackAnimationRunner`、`IDisplayWindowInsetsController`（在 view 包）。
flags（aconfig）：`flags/window_surfaces.aconfig`、`flags/windowing_frontend.aconfig`、`flags/windowing_sdk.aconfig`、`flags/lse_desktop_experience.aconfig`、`flags/large_screen_experiences_app_compat.aconfig`、`flags/device_state_auto_rotate_setting.aconfig`、`flags/responsible_apis.aconfig`。

## 五、WMShell（`libs/WindowManager/Shell/src/com/android/wm/shell/`）

| 子包 | 文件 | 行数 |
|---|---|---|
| bubbles | 40 | 25443 |
| pip2 | 30 | 11224 |
| windowdecor（A16 desktop windowing 装饰已在 shell） | 19 | 9828 |
| splitscreen | 11 | 8505 |
| transition（Transitions.java 等） | 20 | 8133 |
| recents | 4 | 3189 |
| back | 9 | 3161 |
| startingsurface | 15 | 4117 |
| taskview | 8 | 2558 |
| desktopmode | 4 | 1017 |
| animation（A16 动画库） | 2 | 798 |
| freeform | 5 | 1029 |
| 根目录 | — | `ShellTaskOrganizer.java`、`RootDisplayAreaOrganizer.java`、`RootTaskDisplayAreaOrganizer.java`、`WindowManagerShellWrapper.java`、`ProtoLogController.java` |
| docs/ | — | `README.md`、`overview.md`、`threading.md`、`sysui.md`、`patterns/`（一手权威文档，§9 必读） |

> **口径校正（lead 复核）**：上表「文件/行数」只统计 `.java`。补上 `.kt`/`.aidl` 后 A16 WMShell 全量为 **636 文件 / 183,633 行**（`.java` 350/132,907 + `.kt` 266/49,619 + `.aidl` 20/1,107），A15 为 516 文件 / 149,769 行（+23.4%）；其中 `windowdecor`、`desktopmode` 已 Kotlin 化（各 2 万行级），单看 `.java` 会严重低估。
> **`WindowManagerShellWrapper.java` 不是 WMShell 入口**：A15/A16 均 62 行，只有 `addPinnedStackListener`/`removePinnedStackListener` 两个方法（类注释自标 TODO 待删）。真正的 shell↔WMS 接缝是 organizer/transition 注册位与 `dagger/WMComponent` 暴露的接口。`back/` 子系统 A15↔A16 文件清单无差异（仅 +55 行）。

## 六、引用规范（所有分析小节必须遵守）

1. 每条结论给 `相对路径:起始行-结束行`，路径相对 fb16 根（例：`services/core/java/com/android/server/wm/WindowManagerService.java:1234-1256`）。行号必须用 read 工具亲自核对，不得凭记忆。
2. 无法在本地源码证实的（SystemUI/native/aosp 文档），显式标注「未证实」或「二手来源」并给 URL。
3. 图用 mermaid 围栏块（```mermaid），图上方单独一行粗体标题 `**图 <节号>-<图序> ｜ 标题**`；节点标签一律用双引号包裹，标签内不要出现 `end`、`;`、未加引号的括号。
4. 每节输出写到 `/Users/gundam/work/DeepSeek/android16-wms-analysis/sections/<节号两位>-<英文短名>.md`，正文以 `## <节号>. <中文标题>` 开头，不要写文档大标题与 TOC；不要改其他文件。
5. 表格优先于长段落；每节 350–900 行之间，含 2–5 张 mermaid 图。
