> 本文件是核验底稿（内部工作产物），随正文发布以便复核。文中 `.research/fb16`、`.research/fb15` 指分析机的本地稀疏克隆，复现命令见正文 §12.1。

# frameworks/base A15(android-15.0.0_r36) → A16(android-16.0.0_r3) 文件级差异（本地稀疏克隆实测）

## services/core/java/com/android/server/wm

### 仅 A15 有（A16 已删除）
- ActivitySecurityModelFeatureFlags.java
- AnimatingActivityRegistry.java
- AppTransition.java
- AppTransitionController.java
- ImmersiveModeConfirmation.java
- LegacyTransitionTracer.java
- NonAppWindowAnimationAdapter.java
- RemoteAnimationController.java
- ScreenRotationAnimation.java
- SimpleSurfaceAnimatable.java
- SurfaceFreezer.java
- WallpaperAnimationAdapter.java
- WindowChangeAnimationSpec.java
- WindowContainerThumbnail.java

### 仅 A16 有（新增）
- AppCompatDisplayCompatModePolicy.java
- AppCompatSafeRegionPolicy.java
- AppCompatSandboxingPolicy.java
- DeviceStateAutoRotateSettingController.java
- DeviceStateAutoRotateSettingIssueLogger.java
- MultitaskingController.java
- PresentationController.java
- SharedMemoryBackedCurrentAnimatorScale.java
- utils/WindowStyleCache.java

文件数：A15=262 A16=257

## services/core/java/com/android/server/policy

### 仅 A15 有（A16 已删除）
- KeyCombinationManager.java

### 仅 A16 有（新增）
- SingleKeyGestureEvent.java

文件数：A15=32 A16=32

## core/java/android/window

### 仅 A15 有（A16 已删除）

### 仅 A16 有（新增）
- ActivityTransitionInfo.aidl
- ActivityTransitionInfo.java
- AppCompatTransitionInfo.aidl
- AppCompatTransitionInfo.java
- ConfigurationChangeSetting.aidl
- ConfigurationChangeSetting.java
- ConfigurationDispatcher.java
- DesktopExperienceFlags.java
- IMultitaskingController.aidl
- IMultitaskingControllerCallback.aidl
- IMultitaskingDelegate.aidl
- ITaskSnapshotManager.aidl
- SystemUiContext.java
- TaskSnapshotManager.java
- WindowBase.java

文件数：A15=134 A16=149

## libs/WindowManager/Shell/src/com/android/wm/shell

### 仅 A15 有（A16 已删除）
- bubbles/BubbleTaskViewHelper.java
- bubbles/BubbleViewInfoTaskLegacy.java
- transition/LegacyTransitions.java
- transition/tracing/LegacyTransitionTracer.java

### 仅 A16 有（新增）
- animation/SizeChangeAnimation.java
- appzoomout/AppZoomOut.java
- appzoomout/AppZoomOutController.java
- appzoomout/AppZoomOutDisplayAreaOrganizer.java
- bubbles/BubbleExpandedViewTransitionAnimator.java
- bubbles/BubbleMultitaskingDelegate.java
- bubbles/BubbleTaskViewListener.java
- bubbles/BubbleTransitions.java
- common/BoxShadowHelper.java
- common/split/CenterParallaxSpec.java
- common/split/DismissingParallaxSpec.java
- common/split/FlexParallaxSpec.java
- common/split/NoParallaxSpec.java
- common/split/ParallaxSpec.java
- common/split/ResizingEffectPolicy.java
- common/split/SplitSpec.java
- desktopmode/DisplayDeskState.aidl
- desktopmode/IMoveToDesktopCallback.aidl
- pip2/phone/PipDisplayTransferHandler.java
- pip2/phone/PipDragToResizeHandler.java
- pip2/phone/PipInteractionHandler.java
- pip2/phone/PipPinchToResizeHandler.java
- pip2/phone/transition/ContentPipHandler.java
- pip2/phone/transition/PipDisplayChangeObserver.java
- pip2/phone/transition/PipExpandHandler.java
- pip2/phone/transition/PipTransitionUtils.java
- taskview/TaskViewController.java
- taskview/TaskViewRepository.java
- transition/TransitionDispatchState.java
- windowdecor/CarWindowDecoration.java
- windowdecor/CarWindowDecorViewModel.java

文件数：A15=343 A16=370

## core/java/android/view

### 仅 A15 有（A16 已删除）
- ImeInsetsSourceConsumer.java
- LetterboxScrollProcessor.java

### 仅 A16 有（新增）
- accessibility/IWindowSurfaceInfoCallback.aidl
- input/InputEventCompatHandler.java
- input/LetterboxScrollProcessor.java
- input/MouseToTouchProcessor.java
- input/StylusButtonCompatibility.java
- selectiontoolbar/ISelectionToolbarCallback.aidl
- selectiontoolbar/ISelectionToolbarManager.aidl
- selectiontoolbar/SelectionToolbarManager.java
- selectiontoolbar/ShowInfo.aidl
- selectiontoolbar/ToolbarMenuItem.aidl
- selectiontoolbar/WidgetInfo.aidl
- WindowManagerWrapper.java
- XrWindowProperties.java

文件数：A15=511 A16=522

