> 本文件是核验底稿（内部工作产物），随正文发布以便复核。文中 `.research/fb16`、`.research/fb15` 指分析机的本地稀疏克隆，复现命令见正文 §12.1。

# 各分析子代理回报的「A16 vs A15」实测要点（供 §10 汇总，lead 记录）

## 来自 agent-4（§5 布局/可见性/旋转/配置）

先验校正表（§5.0 内，12 条）中的关键事实：

1. wm 包内已无 `computeFrameLw`，也无 `WindowLayout` 类；frame 数学在
   `core/java/android/view/WindowLayout.computeFrames`，由
   `services/core/java/com/android/server/wm/DisplayPolicy.java:1438-1461`（`layoutWindowLw`）
   → `services/core/java/com/android/server/wm/WindowState.java:1253-1319`（`setFrames`）回写。
2. `core/java/android/view/WindowFrames.java` 仅剩 7 个 Rect（content/visible/stable/overscan 已不在其中）；
   stable 计算只在 `TaskFragment.calculateInsetFrames` 残存。
3. wm 包内无 `showLw`/`setVisibility`/`mTargetVisibility`/`computeVisibility`；
   `POLICY_VISIBILITY_ALL` 只剩 2 位（旧的多位策略可见性掩码已被裁剪）。
4. **`ScreenRotationAnimation.java` 在 A16 已删除**（A15 该文件 825 行）；
   旋转动画改由 Shell Transitions（`requestChangeTransition` / `DisplayChange`）+ `AsyncRotationController` 驱动；
   `freezeRotation` 退化为「写 user rotation」。
5. `WindowOrientationListener` 的判定实现为 `AccelSensorJudge` / `OrientationSensorJudge`。
6. 新增类（A15 无）：`DeviceStateAutoRotateSettingController`、
   `core/java/android/window/ConfigurationDispatcher.java`、`core/java/android/window/ConfigurationChangeSetting.java`。
7. 勘误：`core/java/android/window/flags/responsible_apis.aconfig` 实为 BAL（背景启动）相关 flag，与配置下发无关。
8. wm 包内无 `FreeformTask` 类。

产出：`sections/05-layout-visibility-rotation.md`，648 行，3 张图（5-1 布局主循环、5-2 旋转时序、5-3 配置下发含 relaunch 分支）。

## 来自 agent-2（§3 窗口对象模型与层级）

lead 已独立复核通过的三条纠正：

1. **A16/A15 都没有 `LayerAssigner`/`Layer`/`LayerList`/`LayerTask`**（实测两版 wm 目录）。层级 = `WindowContainer.assignLayer:2627` + `assignChildLayers:2698/2711` 递归 + `mChildren` 位序 + Comparator。其他节（§4/§8/§9）若写 `LayerAssigner` 必须同步改掉。
2. `WindowTokenClient`/`WindowContext` **A15 已存在**，非 A16 新增；A16 新增的是 `core/java/android/window/WindowBase.java`。
3. 无 `WindowState.isApplication()`/`isInTouchMode()`，无 `BEFORE_CHILDREN_BELOW_TASKS`。

标注未证实：SurfaceFlinger 侧 Z 比较（native 未取回）、`WindowConfiguration` 字段（未取回）、图 3-1 的 DisplayArea 嵌套形状与容器数量级为推断（整合时需加「示意」标注）。
§3.11 附 A15↔A16 差异清单供 §10。

产出：`sections/03-window-object-model.md`，542 行，3 张图。

## 来自 agent-1（§1 全景 + §2 装配与 AIDL 面）

lead 已逐条复核通过（grep 实测）：

1. **WMS 无 `Lifecycle` 内部类、无 `Injector`**（`grep -n "class Lifecycle\|class Injector" WindowManagerService.java` 空命中）；A16 由 `SystemServer.startOtherServices` 调 `WindowManagerService.main(...)`（`WindowManagerService.java:1231`，public 5 参 + `:1253` package 版）后 `publishBinderService`。
2. **`WindowManagerPolicy` 已无 `setWindowManager`**，握手改为 `init(Context, WindowManagerFuncs)`（`WindowManagerPolicy.java:418` / `WindowManagerService.java:1270-1278`）。
3. **锁模型已变**：`WindowManagerGlobalLock` 唯一实例在 `ActivityTaskManagerService.java:397`；WMS 在 `:626` 持引用；AMS 自有 `ActivityManagerGlobalLock`（`ActivityManagerService.java:675`）。→ 「wm 与 am 共用一把锁」的旧叙述必须全库替换。
4. `InputMonitor` 归 `DisplayContent`（`DisplayContent.java:1258` 构造），WMS 不再持有。
5. SRC-MAP 原有 4 处行数为我的誊写错误，已修正（DisplayPolicy 3365、BackNavigationController 2306、RecentTasks 2073、ContentRecorder 857）。
6. 纠正 agent-1 一处：**WMShell 一手文档存在**，路径 `libs/WindowManager/Shell/src/com/android/wm/shell/docs/`（`overview.md`/`dagger.md`/`threading.md`/`sysui.md`/`changes.md`/`patterns/`）——它查的是 `libs/WindowManager/Shell/docs`（无 `src`）。
7. 遗留待办：§2 表 2-5（`IWindowManager` 分组落点）约 30 格标「未核对」，整合阶段抽查补齐或删除行号列。

产出：`sections/01-architecture-overview.md` 374 行 3 图；`sections/02-service-wiring-aidl.md` 391 行 2 图；补取 `SystemServer.java`（3740 行）到 `.research/src16-wms/`。
