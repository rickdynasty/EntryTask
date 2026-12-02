# React Native 开发白皮书

面向熟悉 Kotlin、Android Studio 和 MVVM 的 Android 开发者。从运行 EntryTask 开始，用首页「财富精选」练习组件、状态和查询，再用会员签到学习写操作、Native 协作和交付验证。

本文以 EntryTask 源码基线 `b98dbc9` 为例。仓库依赖为 React 19.2.3、React Native 0.86.0，采用 Hermes、新架构和 React Native Community CLI。版本与构建输入以当前分支的配置和锁文件为准。 [package.json](../package.json) · [package-lock.json](../package-lock.json) · [Android Gradle 配置](../android/gradle.properties)

## 学习目录

| 章节 | 学习目标 |
| --- | --- |
| [1. 启动开发环境](#1-启动开发环境) | 识别 Android 页面模式，登录后命中第一个 TSX 断点。 |
| [2. React 与 TypeScript 基础](#2-react-与-typescript-基础) | 用熟悉的 Compose 概念理解 Props、State、Hook 和布局。 |
| [3. 业务实战：财富精选](#3-业务实战财富精选) | 跟读分类切换，理解 Route、Screen 与 VM 如何协作。 |
| [4. RN 与 Android 双端联调](#4-rn-与-android-双端联调) | 复现 RN 到 Kotlin 的请求，再跟踪 Native 底栏事件回到 RN。 |
| [5. 架构进阶](#5-架构进阶) | 按依赖、生命周期和状态归属设计功能，处理查询和写入竞态。 |
| [6. 组件设计进阶](#6-组件设计进阶) | 设计共享组件的 Props、变体、扩展点和长列表。 |
| [7. 性能与交付验证](#7-性能与交付验证) | 定位瓶颈并选择验证方式，完成四项练习。 |

## 1. 启动开发环境

### 先看懂 EntryTask 运行了哪一层

手机上看到的是同一个 `com.entrytask` 应用。Android 原生 Shell 管理底栏、登录/注册与会话。CLI 模式下，Native 将一个 RN Surface 挂在内容容器内，由 RN 渲染首页、财富、会员、我的及业务子页。Android Studio 默认渲染 Compose 四根页，因此修改 TSX 后可能看不到变化。 [双页面运行模式](development/native-dashboard.md) · [官方现有应用集成](https://reactnative.dev/docs/0.86/integration-with-existing-apps)

| 工具 | 建议打开的位置 | 用途 |
| --- | --- | --- |
| VS Code 或团队现用的 TS 编辑器 | 仓库根目录 | 编辑 TS/TSX、从路径别名跳到定义、找引用、运行 npm 脚本。使用工作区 TypeScript，ESLint 配置沿用工程。 |
| Android Studio | `android/`，选择 `app` 配置 | Gradle Sync、SDK Manager、模拟器、Kotlin 断点、Logcat、系统性能跟踪。调试 CLI 装好的 RN 包时，附加到已有调试进程。 |
| React Native DevTools | Metro 终端按 `j`，或在开发菜单中打开 | 在 Sources 调 JS 断点，在 Components 看 Props / State，在 Profiler 或 Performance 看渲染与执行时序。 |
| Xcode | 按 iOS 工程说明打开 workspace | 验证共享 UI 在 iOS 的布局、返回和系统交互，调 Swift 或原生能力。 |

环境版本先从工程读取。Node 最低 `22.11.0`，Android 使用 SDK Platform 36、Build Tools `36.0.0`、NDK `27.1.12297006`。在 Android Studio 的 Gradle 设置选择与项目 Gradle/AGP 兼容的 JDK，再用 `./gradlew --version` 核对终端的实际 JVM。源码的 Java/Kotlin 编译目标为 17，Gradle 运行 JVM 由工具链配置决定。 [Android README](../android/README.md) · [RN 0.86 环境配置](https://reactnative.dev/docs/0.86/set-up-your-environment) · [Android Gradle JDK 指南](https://developer.android.com/build/jdks)

从仓库根目录执行。已有完整依赖时可以省去 `npm ci`。

```sh
node --version
npm --version
adb devices -l
npm ci
npx react-native run-android
```

CLI 构建、安装并启动应用。可在独立终端预先运行 `npm start` 管理 Metro，另开终端执行 `npm run logs:android`。多设备时，从 `adb devices -l` 读取 serial，CLI 用 `--device <serial>`，日志脚本用 `npm run logs:android -- <serial>`。启动后完成 Native 登录，在 Metro 按 `j`，打开首页切换分类，在 `HomePageViewModel.selectCategory` 处暂停并查看输入。 [RN 运行说明](development/rn-foundation.md) · [RN DevTools](https://reactnative.dev/docs/0.86/react-native-devtools)

| 改动 | 反馈方式 |
| --- | --- |
| 页面、样式、纯 TS 逻辑 | 在 RN Debug 包里用 Fast Refresh。验证初始状态、挂载或清理行为时执行完整 Reload，需要验证进程恢复时重启应用。 |
| Kotlin、Gradle、Codegen、Native assets | 重建并覆盖安装。改动 `mock/` 的响应要打进 APK 才能看到生效。 |
| Android Studio 运行后首页仍是 Compose | 先看构建输出 `EntryTask page renderer`。CLI 默认 RN，Android Studio 和普通 Gradle 默认 Native。显式 `-PentrytaskUiMode=rn` 优先，重新安装对应 APK 生效。 |
| 验证 RN 离线 Bundle | 在 `android/` 执行 `./gradlew :app:assembleRelease -PentrytaskUiMode=rn`，安装对应演示包后离开 Metro 验证。用隔离设备或与已装应用签名兼容的包。 |

Metro 负责解析和提供开发 Bundle，Hermes 在设备内运行 JS，Gradle 负责 Android 构建与打包。当前 Demo Release 使用工程的演示发布配置。若 Debug 无法连接 Metro，先确认目标设备、端口和服务状态，再按设备场景检查 ADB 端口转发或局域网配置。 [Fast Refresh](https://reactnative.dev/docs/0.86/fast-refresh) · [工程排障](development/troubleshooting.md) · [Android 打包](../android/README.md)

需要继续做双端验证时，仓库根的 `npx react-native run-ios` 默认构建 RN 模式。Xcode 打开 `EntryTask.xcworkspace` 直接 Run 默认进入 SwiftUI Native 模式。切换模式需重建，单端验证的结论按设备和平台记录。 [iOS 双模式](development/ios-dashboard-modes.md)

## 2. React 与 TypeScript 基础

### 把已有经验映射到 RN

| Android / Compose 经验 | React Native 心智模型 |
| --- | --- |
| `@Composable` 接收状态并上报动作 | 函数组件接收 Props，返回 TSX 描述 UI。React 可能多次调用渲染函数，渲染期间保持纯计算。 |
| `Row`、`Column`、`Text`、`clickable` | `View` 默认纵向布局，`flexDirection: 'row'` 横向，文本放在 `Text` 中，交互使用 `Pressable` 等组件。 |
| `remember`、事件处理器、状态提升 | `useState` 管组件局部状态，父组件控制的值通过 Props 下发，子组件通过回调上报。元素位置和 key 会影响状态是否保留。 |
| `LaunchedEffect`、`DisposableEffect` | `useEffect` 在提交后同步外部系统，依赖变更或卸载时清理。资源启停还要结合页面可见性与会话。 |
| `StateFlow`、`collectAsStateWithLifecycle` | 工程使用 `useSyncExternalStore` 订阅外部 VM 快照，Route 另外管理激活与停用。 |
| `LazyColumn`、`RecyclerView` | 长列表通常用 `FlatList` 或 `SectionList`，使用稳定业务 ID，并把需要保留的行状态放在行组件生命周期之外。 |
| Kotlin 协程与结构化取消 | `async/await` 表达 Promise 顺序，`AbortSignal` 需各层协作取消。同步计算仍占用执行线程。 |

来源：[React 状态快照](https://react.dev/learn/state-as-a-snapshot) · [React 外部 Store](https://react.dev/reference/react/useSyncExternalStore) · [RN Flexbox](https://reactnative.dev/docs/0.86/flexbox) · [FlatList](https://reactnative.dev/docs/0.86/flatlist)

### TypeScript 先学到能写界面契约

`.ts` 通常放类型与非视图逻辑，`.tsx` 用于包含 JSX 的文件。先掌握命名导入与 `import type`、对象解构、函数签名、`map`、可选链 `?.`、空值合并 `??`。例如 `unreadCount ?? 0` 在缺值时给默认值，业务中应先确认缺值与真实 0 的含义。对传输边界的 JSON 先当 `unknown`，通过 schema 或明确的类型守卫再使用。TypeScript 类型在运行时会擦除。

用字符串字面量联合类型约束状态，类似 Kotlin 密封类型。例如写操作的教学模型可以写成下面这样。字段访问会随 `phase` 收窄。EntryTask 实际签到状态的实现见后续章节。 [TypeScript 类型收窄](https://www.typescriptlang.org/docs/handbook/2/narrowing)

```ts
type Submission =
  | { phase: 'idle' }
  | { phase: 'submitting' }
  | { phase: 'confirmed'; awardedEnergy: number }
  | { phase: 'uncertain'; message: string };

export function submissionMessage(state: Submission): string {
  switch (state.phase) {
    case 'idle':
      return '';
    case 'submitting':
      return '正在签到';
    case 'confirmed':
      return `已获得 ${state.awardedEnergy} 能量值`;
    case 'uncertain':
      return state.message;
  }
}
```

### 用一个分类按钮理解 TSX 和数据流

下面是从首页分类交互提炼的教学组件。建议在本地练习分支把它临时放入 TSX 文件，通过父级传值观察重新渲染。实际工程的多选项控件由 `ChoiceRail` 提供。

```tsx
import React from 'react';
import { Pressable, StyleSheet, Text } from 'react-native';

type Props = {
  id: string;
  label: string;
  selected: boolean;
  onSelect: (id: string) => void;
};

export function CategoryChip({ id, label, selected, onSelect }: Props) {
  return (
    <Pressable
      accessibilityRole="button"
      accessibilityState={{ selected }}
      accessibilityLabel={label}
      onPress={() => onSelect(id)}
      style={[styles.chip, selected && styles.selected]}>
      <Text>{label}</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  chip: { minHeight: 48, justifyContent: 'center', paddingHorizontal: 12 },
  selected: { backgroundColor: '#F5E7D1' },
});
```

组件由 `selected` 决定外观，点击时上报 `id`。父级用 `useState` 做练习时，传入 `selected={category === item.id}` 和 `onSelect={setCategory}`。真实首页把分类放在会话内 UI State，所以切出去再切回来仍能恢复。对列表中的控件用 `key={item.id}`，避免重排时把状态关联到另一项。 [ChoiceRail 源码](../src/shared/ui/Primitives.tsx) · [首页 Route](../src/features/home/presentation/HomeRoute.tsx) · [React 保留与重置状态](https://react.dev/learn/preserving-and-resetting-state)

### 理解布局、状态和副作用

- **布局**。先确定主轴和交叉轴，`justifyContent` 沿主轴，`alignItems` 沿交叉轴。可伸缩区域用 `flex: 1`，文本用 `numberOfLines` 和合适的伸缩布局应对长标题。RN 数字布局单位与密度无关，字体还要验证系统放大。顶部与底部安全区按实际宿主 Insets 决定，从项目的 `SafeAreaView` 接入处跟读，避免重复留白。触控与读屏检查包含长文案、TalkBack、焦点顺序、选中态和键盘弹出后的操作按钮。 [RN 布局](https://reactnative.dev/docs/0.86/flexbox) · [RN 无障碍](https://reactnative.dev/docs/0.86/accessibility) · [AppNavigator](../src/app/navigation/AppNavigator.tsx)
- **状态快照**。在一次点击回调里调用 setter，当前回调仍读取这次渲染捕获的值。基于旧值累加时使用 `setCount(count => count + 1)`。对象和数组用新引用表达修改，例如 `setFilters(current => ({ ...current, category: id }))`。由 Props 或现有状态直接算出的标题、是否选中、短切片可以在渲染中计算。 [React 状态快照](https://react.dev/learn/state-as-a-snapshot)
- **副作用**。点击触发的提交放在动作回调，订阅、定时器与外部资源启停放在 Effect，返回清理函数。Hook 在组件或自定义 Hook 顶层按固定顺序调用。清理应能重复执行，并能承受开发环境额外的启动/清理周期。JS 的 Promise 也可能在页面离开后完成，所以释放句柄与阻止旧结果回写是两件事。 [何时需要 Effect](https://react.dev/learn/you-might-not-need-an-effect) · [项目 useResource](../src/shared/presentation/useResource.ts)

## 3. 业务实战：财富精选

四个根页可以按难度练习。先用首页学区块组合和分类读请求，再用财富页理解资产摘要与隐私显示，用会员页理解签到写入，最后从「我的」跟读退出如何回到 Native 认证。四页共享业务素材与基础组件，各自维护业务状态与展示规则。 [首页](../src/features/home/presentation/HomeScreen.tsx) · [财富](../src/features/wealth/presentation/WealthScreen.tsx) · [会员](../src/features/member/presentation/MemberScreen.tsx) · [我的](../src/features/profile/presentation/ProfileScreen.tsx)

首页需求 H-01F 定义分类、推荐产品、更多入口及快速切换时的竞态约束。当前首页使用独立的首页内容资源和推荐产品资源，请求 `product.list` 时传 `scene: 'home'`、分类和 `pageSize: 3`。当前根页 `open` 动作走演示弹层，因此产品卡传入了 `kind: 'product'` 也只表示受控业务目标，完整的产品详情跳转仍需按需求接线和验收。 [原型需求](requirements/01-prototype-requirements.md) · [首页 Screen](../src/features/home/presentation/HomeScreen.tsx) · [首页 DI](../src/features/home/di/createHomePageViewModel.ts) · [导航组装](../src/app/navigation/AppNavigator.tsx)

### 一次点击如何变成一组新卡片

```text
ChoiceRail.onChange(id)
  → HomeRoute.onCategory(id)
  → HomePageViewModel.selectCategory(id)
  → PageUiStatePort 保存分类，ResourceViewModel.replace 替换查询
  → ResourceClient 发起当前分类的 RTK Query
  → Native Mock 返回数据，经契约校验
  → VM 更新快照，HomeRoute 订阅变化
  → HomeScreen 渲染加载、空态、错误或 ProductCard
```

`HomeRoute` 接收 VM，职责类似 Compose Route。下面两段与仓库当前实现一致，省略了其他 Props 和成员。

```tsx
const selection = useSyncExternalStore(model.ui.subscribe, model.ui.getSnapshot);
const content = useResource(model.content, active);
const products = useResource(model.products, active);
```

```ts
selectCategory(category: string): void {
  if (this.ui.getSnapshot().category === category) return;
  this.ui.update({ category });
  this.products.replace(this.productSource(category));
}
```

`replace` 先释放旧资源，再切到新的数据源。当前资源已激活时打开新查询，停用时仅替换绑定。这里要区分**切分类**与**刷新同分类**。前者切换查询身份并清空旧分类视图，后者允许展示已有数据，并在刷新失败时呈现可重试状态。`getSnapshot` 在数据未变时应返回同一份快照，否则 React 可能重复渲染。 [首页 VM](../src/features/home/presentation/HomePageViewModel.ts) · [ResourceViewModel](../src/shared/presentation/ResourceViewModel.ts) · [ResourceClient](../src/infrastructure/state/ResourceClient.ts) · [useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore)

### 画 UI 前先写出状态表

| 状态 | 推荐区如何处理 |
| --- | --- |
| 首次加载 | 区块显示加载状态，其他已完成区块保持可操作。 |
| 返回空数组 | 显示当前分类暂无产品，保持筛选入口。 |
| 首次请求失败或响应结构无效 | 区块显示错误和重试入口，重试仍使用同一分类和通路。 |
| 刷新中 / 刷新失败，已有数据 | 保留卡片，按入口提供反馈，避免清空整个页面。首页现有区块提供重试，新增下拉刷新时还应联动可见资源及刷新状态。 |
| 快速切分类 / 离页 / 换会话 | 清理旧资源句柄，当前 UI 只绑定对应分类、作用域和会话的数据。取消走清理流程。 |

## 4. RN 与 Android 双端联调

### 从 JavaScript 请求追到 Kotlin

```text
业务 VM 持有 ResourceSource
  → ResourceClient → NetworkPort / TransportRouter
  → EndpointRegistry 查 apiId 的传输策略
  → NativeTransport → NativeNetwork → Android NetworkModule → Native Mock
    或显式配置的 RnHttpTransport → 独立公开 HTTP 服务
  → HTTP 状态 → 业务信封 → 业务码 → 响应 schema → 页面状态
```

EntryTask 原型 HTTP 接口使用本地 Native Mock，普通请求有可取消的模拟延迟，资源来自 APK 的 `assets/contracts/` 与 `assets/mock/`。`product.list` 由 API 策略、schema、Mock manifest 和分 API JSON 配合提供；构建期资源从同一份源文件生成。请求失败沿原通路报告，RN HTTP 只用于明确配置的公开服务。 [API 策略](../contracts/api/endpoints.json) · [列表 Schema](../contracts/api/product.list.schema.json) · [Mock 清单](../mock/manifest.json) · [产品响应](../mock/wealth/products/response.success.json) · [网络路由](../src/infrastructure/network/TransportRouter.ts)

以 `NativeNetwork` 为例，`specs/NativeNetwork.ts` 的传输签名包含 `execute(requestJson: string): Promise<string>` 和 `cancel(requestId: string): void`。Codegen 根据 `package.json` 生成接口，Android `NetworkModule` 继承生成基类，由 `EntryTaskPackage` 注册。RN 平台适配和 Transport 将 Promise/JSON/取消转成业务可使用的约定。查报错时分别检查模块注册、桥接信封、协议版本、超时、取消、HTTP、业务码及 schema。新增原生能力时沿 Spec → 生成接口 → 两端实现与注册 → Port/adapter → 业务注入检查兼容性。 [NativeNetwork Spec](../specs/NativeNetwork.ts) · [NetworkModule](../android/app/src/main/java/com/entrytask/bridge/NetworkModule.kt) · [EntryTaskPackage](../android/app/src/main/java/com/entrytask/bridge/EntryTaskPackage.kt) · [Turbo Native Modules](https://reactnative.dev/docs/0.86/turbo-native-modules-introduction)

### 联调一：从分类点击跟到 Native Mock，再回到 UI

1. 在仓库根用 `npx react-native run-android` 启动 Debug 包，确认输出为 `EntryTask page renderer: rn`，登录并等待首页首次加载。保留 Metro 终端，另开终端执行 `npm run logs:android`。有多个设备时从 `adb devices -l` 查 serial，CLI、日志和 Android Studio 选择同一设备。
2. 在 Metro 按 `j`，在 DevTools 的 Sources 给 `HomePageViewModel.selectCategory` 和 `TransportRouter.execute` 中传给 Transport 的调用加断点。在 Android Studio 打开 `android/`，选 **Run → Attach Debugger to Android Process**，附加到正在运行的 `com.entrytask` Debug 进程。给 Kotlin `NetworkModule.execute` 中读取 `apiId` 的位置加断点。附加到已有进程即可保留 CLI 安装的 RN 包。 [RN DevTools](https://reactnative.dev/docs/0.86/react-native-devtools) · [Android Studio 调试](https://developer.android.com/studio/debug)
3. 点一个与当前选中不同的分类。先在 VM 确认新的 `category`，继续执行到 Transport 断点，记录 `requestId`，核对 `apiId = product.list`、`scene = home` 和分类参数。继续执行后在 Kotlin 侧核对 `id` 与 `apiId`。断点停留会改变时序，确认变量后恢复执行，再观察正常结果。
4. 放行断点，按同一 `requestId` 检索日志。正常列表请求能在 RN 看到 `request.started` 和 `request.completed`，在 Native 的 `EntryTask.Mock` 看到同编号的完成日志。回到 DevTools 的 Components 查看首页筛选和推荐区状态。若 Kotlin 已回包但 JS 报错，接着看 `NativeTransport` 的桥接信封解码，以及 `TransportRouter` 的 HTTP、业务码和 schema 校验。 [NativeTransport](../src/infrastructure/network/transports/NativeTransport.ts) · [NetworkModule](../android/app/src/main/java/com/entrytask/bridge/NetworkModule.kt) · [Mock 拦截器](../android/demo_engine/src/main/java/com/entry/demo/PrototypeMockInterceptor.kt)
5. 关闭会暂停执行的断点，快速切换两次分类，检查最终选中和卡片都属于最后一个分类。若要验证**单消费者首请求**的取消，再对 `NetworkModule.cancel` 加断点，在请求完成前切分类或切 Tab，比较它收到的 `requestId`。若延迟不足以稳定复现，使用自动化测试控制完成顺序。共享查询与刷新后的在途请求有额外的取消边界，见[查询身份与取消](#查询身份与取消)。

业务请求优先用 `requestId` 关联 RN 和 Native Mock。启动握手则用初始化页上的诊断编号 `flowId` 对照 `EntryTask.Bridge` 日志。签到幂等键在重试同一业务意图时使用，保持在业务协议内。 [启动与登录源码](development/启动与登录全链路源码详解.md) · [日志排障](development/troubleshooting.md)

### 联调二：跟踪 Native 底栏如何通知 RN

```text
Compose RootTabBar → MainViewModel.selectTab → DefaultShellRepository
  → HostModule 订阅 snapshots 并 emitOnHostEvent
  → NativeGateway.observeShell → ShellViewModel.accept
  → AppNavigator 根据 tabId 渲染当前根页
```

1. 保持同一个 RN Debug 进程，在 Kotlin 的 `DefaultShellRepository.selectTab` 和 `HostModule` 发送事件处加断点，在 JS 的 `ShellViewModel.accept` 加断点。
2. 在首页点击底栏「财富」。先核对 Native 选择的 `tabId = 2`，放行后核对 JS 收到的 `tabId`、`revision` 和 `sessionEpoch`。正常切 Tab 会推进 `revision`，会话代次保持原值。同一会话内切回首页，观察筛选是否恢复。
3. 若底栏选中已变而页面没变，从 Host 是否已订阅、事件是否成功发出、`NativeGateway` 是否接受 JSON、`ShellViewModel` 是否拒绝旧 revision 或旧 epoch 依次定位。认证走相同的快照同步机制。RN 发起认证时，Host 命令 ACK 表示命令受理，页面放行依赖随后确认的 Native 会话。冷启动由 Native 提前发起认证，RN 挂载后用 bootstrap 快照完成初始同步。 [Shell Repository](../android/app/src/main/java/com/entrytask/shell/data/DefaultShellRepository.kt) · [HostModule](../android/app/src/main/java/com/entrytask/bridge/HostModule.kt) · [NativeGateway](../src/platform/native/NativeGateway.ts) · [ShellViewModel](../src/app/navigation/ShellViewModel.ts) · [启动与登录全链路](development/启动与登录全链路源码详解.md)

### 先定位层次，再修问题

| 现象 | 最短检查路径 |
| --- | --- |
| TSX 改了没反应 | 核对 RN 包和 `page renderer` → Metro 是否连到目标 App → DevTools 是否识别当前 Surface → 组件是否进入当前条件分支。 |
| Android Studio 列不出进程或 Kotlin 断点没命中 | 核对设备和 Debug 包 → 用 `adb -s <serial> shell pidof com.entrytask` 确认进程 → 重新附加 → 对照本地 Kotlin 与 APK 构建版本。 |
| 登录后业务页不可用 | 在 Logcat 用 `package:com.entrytask` 过滤 → 找 `EntryTask.Bridge` / `EntryTask.RN` / `ReactNativeJS` 的错误码、`flowId` → 查 Native 模块注册和 APK 资源。 |
| 分类点了，但列表内容还旧 | DevTools 查选中 Props → 断点查 VM 的 `category` → 查查询参数与 epoch → 用 `requestId` 对上取消与 Mock 响应。 |
| Native 请求没有出现在 RN DevTools Network | 看 `TransportRouter` 日志及 Native 网络/Bridge 日志，核对实际执行的是 Native OkHttp 通路还是 RN HTTP。 |
| 滑动卡，点击也迟钝 | 用 RN DevTools Performance、Profiler 看 JS 与 React 提交；用 Android Studio System Trace 看主线程、帧和调度。保留可复现场景和采样条件。 |

初始化阶段 RN Logger 保留独立诊断输出，并通过 Native sink 汇总。排障只记录安全字段，避开密码、Token、Cookie、完整卡号、请求体和个人资产响应。 [工程日志排障](development/troubleshooting.md) · [RN DevTools](https://reactnative.dev/docs/0.86/react-native-devtools) · [Android 系统跟踪](https://developer.android.com/studio/profile/cpu-profiler)

## 5. 架构进阶

### 目录即职责

```text
src/
  index.js                      注册 EntryTask 根组件
  app/                          App、CompositionRoot、导航和会话组装
  features/                     home / wealth / member / profile 等业务域
    <domain>/
      presentation/             Route、Screen、ViewModel、域内组件
      domain/                   业务模型与契约
      data/                     在需要时承接映射和 Repository 实现
      di/ 和 public/            组装工厂与最小对外接口
  infrastructure/               网络策略、RTK Query、客户端状态、Logger
  platform/                     ports 能力契约，native 实现 Codegen 适配
  shared/                       通用 UI、呈现资源、格式与素材
specs/                          TurboModule 传输签名
contracts/ 和 mock/              API 策略、schema、Native Mock 路由和响应
android/ 和 ios/                 宿主、认证、平台实现与打包
```

这是一张职责图，各业务域按需要建目录。新增复杂数据映射或写操作时用 Repository；目前首页读资源由 DI 直接绑定 `ResourceSource`，VM 只消费领域资源契约。依赖方向是 Screen → VM → 契约，Data 实现契约，组装根构造实际依赖。跨域从 `public` 导入；通用控件把业务数据与动作留给调用方。修改路径别名时同步核对 TypeScript、Babel/Metro 和 Jest 的实际解析。 [RN 工程目录](../src/README.md) · [RN 工程规则](../src/AGENTS.md) · [组合根](../src/app/CompositionRoot.ts)

### 一个新需求该在哪一层实现

以需求 W-02「按分类浏览产品」为例，先写出从既有分类进入、翻页、失败重试、换分类和返回恢复的验收条件，再分配职责。

| 决策 | 在 EntryTask 的落点 |
| --- | --- |
| 列表怎样表现 | Screen 接收卡片、区块状态和动作，复用财富域公开的 `ProductCard`。只改视觉时可以止于这一层。 |
| 哪些动作会改变加载范围 | VM 处理切分类、翻页防重和取消，Route 负责订阅与激活。用 Fake 数据源测试快速切分类、请求乱序和失败重试。 |
| 数据从哪里来 | 若 `product.list` 的契约和分页模型直接满足需求，沿用现有资源工厂和 schema。涉及多个来源合并、复杂映射或写后确认时，再把规则封装进该域的 Repository 或必要的 UseCase。 |
| 哪些变化要跨端同步 | API 字段先改契约，按需同步 schema、Mock 和消费者。新增设备能力时从 Port 和 Spec 开始，验证 Android 与 iOS 实现及不可用时的表现。 |

这样的分层让 UI 可用固定状态单独评审，VM 可用 Fake 依赖复现时序，跨端契约可独立校验。页面是否需要独立的 UseCase，取决于规则能否被命名、复用和单独测试。 [产品列表需求](requirements/01-prototype-requirements.md) · [接口与 Mock 需求](requirements/02-api-mock-requirements.md) · [RN 技术方案](design/前端RN技术方案.md)

### Runtime、Surface、Route 与会话是四个范围

| 范围 | 所有者与释放时机 |
| --- | --- |
| 进程 / RN runtime | Android `MainApplication.reactHost` 持有唯一 Host。当前可选预热启动同一个 Host。 |
| 业务 Surface / 应用图 | `RootContentHostFragment` 恢复或创建业务 Surface。`App` 用 `useState(createApplication)` 持有应用图，提交后在 Effect 中启动握手，卸载时清理。 |
| 会话 | Native 持有认证状态与 `sessionEpoch`。RN Shell 消费宿主和会话快照，切换 epoch 时清理查询及客户端页面状态，旧会话绑定从 UI 移除。 |
| Route / 可见区 | Route 订阅 VM，按可见性激活资源，隐藏或离开时释放。轮播等区域定时器还应考虑前后台和区域可见性。 |

Native 底栏点击后更新 Shell，RN 根据 Tab 快照决定当前根页。RN 子页由 native-stack 管理，并同步深度供 Android 返回协调。认证完成以 Native 会话确认作为门禁放行依据。HelpCenter 是统一页面访问策略登记的公开入口；接口公开属性、动态目标中的 `requiresAuth` 提示与路由访问权限分别核对。 [Application](../android/app/src/main/java/com/entrytask/MainApplication.kt) · [Android 内容宿主](../android/app/src/main/java/com/entrytask/shell/host/RootContentHostFragment.kt) · [App](../src/app/App.tsx) · [useRootChannels](../src/app/navigation/useRootChannels.ts) · [访问策略](../src/app/navigation/routeAccess.ts)

新架构中，Hermes 执行 JS，Fabric 负责渲染，TurboModules 承载非 UI 原生模块，JSI 提供 JS 与 C++ 的互操作，Codegen 生成跨语言绑定。接入普通 Android 能力时用 TurboModule，确需承载原生视图时才考虑 Fabric 组件。当前认证和底栏本来就属于宿主，通过命令和状态快照与 RN 协作。 [React Native 新架构](https://reactnative.dev/architecture/landing-page) · [Meta 工程实践](https://reactnative.dev/blog/2024/10/23/the-new-architecture-is-here)

项目的 `useResource` 展示了如何把「订阅 React 快照」与「启动外部 IO」分开。Route 每次渲染读取快照。提交后根据 `enabled` 决定是否激活资源，依赖变化或卸载时调用 `deactivate`，由 VM 取消订阅并释放资源句柄。 [useResource](../src/shared/presentation/useResource.ts) · [ResourceViewModel](../src/shared/presentation/ResourceViewModel.ts)

```ts
import { useEffect, useSyncExternalStore } from 'react';
import type { ResourceViewModel } from './ResourceViewModel';

export function useResource<T>(model: ResourceViewModel<T>, enabled = true) {
  const state = useSyncExternalStore(model.subscribe, model.getSnapshot);
  useEffect(() => {
    if (enabled) {
      model.activate();
    }
    return model.deactivate;
  }, [model, enabled]);
  return state;
}
```

### 状态放到拥有它的地方

| 状态 | 典型例子 | 放置方式 |
| --- | --- | --- |
| 单个组件的交互状态 | 简短输入、临时展开 | `useState`；必要时提升给最近的共同父级。 |
| 会话内客户端 UI 状态 | 分类、滚动位置 | 通过 `PageUiStatePort` 读写 Redux slice，以会话与 Tab 隔离。 |
| 服务端查询数据 | 产品列表、资产摘要 | `ResourceClient` 管理 RTK Query 的查询数据；VM 投影加载、内容与错误快照。 |
| 命令提交状态 | 签到中、已确认、结果待确认 | 由业务 VM 管理，实际结果基于 Native 写入及后续查询。 |
| Native 权威状态 | 会话、凭证、根 Tab | 通过受控 Port 读取快照或发送指令；持久化、授权和凭证留在 Native。 |

### 查询身份与取消

查询身份包含 `apiId`、排序后的参数和会话作用域。相同查询可以被多个消费者共享。切分类时 VM 释放旧资源、绑定新查询；换会话时按 epoch 隔离，并清除旧会话的查询和页面状态。分别验证三个结果：旧 UI 订阅已解除、旧响应无法回写当前页面、实际传输是否收到取消信号。 [沿用的 RTK Query 缓存机制](https://redux.js.org/toolkit/rtk-query/usage/cache-behavior) · [Client 实现](../src/infrastructure/state/ResourceClient.ts) · [Store 实现](../src/infrastructure/state/createAppStore.ts)

当前 `ResourceClient` 会在最后一个消费者释放时尝试取消其持有的句柄。本地用 Fake NetworkPort 核对了以下情况。

| 释放场景 | 当前实际行为 |
| --- | --- |
| 一个消费者打开初始请求，未完成时释放 | 初始请求收到 abort。 |
| 两个消费者共享初始请求，先释放发起者，再释放后加入者 | 订阅已释放，原始在途请求未收到 abort。 |
| 一个消费者在初始请求完成后刷新，刷新未完成时释放 | 订阅已释放，刷新请求未收到 abort。 |

设计资源层时，取消句柄需要对应真正运行的请求。定位共享或刷新问题时，用可控 Promise 分别断言订阅状态、`signal.aborted` 和晚到结果，避免单用 UI 没更新推断 Native 请求已经中止。 [Client 句柄实现](../src/infrastructure/state/ResourceClient.ts) · [资源行为测试](../__tests__/infrastructure/state.test.ts)

### 用会员签到理解业务写操作

`MemberViewModel.submit` 在活动且未提交时才接受点击，读取 Native 返回的业务日和签到状态，保存本次意图的幂等键，通过 `CheckinRepository` 传递取消信号。成功以 Native 回包确认，之后更新相关查询。有不确定结果时先查状态，确认尚未签到后才允许用户再次发起写入。离页时取消在途工作，旧结果不能覆盖当前操作状态。这个案例比简单的 `try/finally` 更贴近 Android 开发中遇到的重入、超时和页面销毁。 [会员 VM](../src/features/member/presentation/MemberViewModel.ts) · [签到 Repository](../src/features/services/data/createCheckinRepository.ts) · [行为测试](../__tests__/infrastructure/dashboard.test.ts)

| 场景 | 要验证的行为 |
| --- | --- |
| 连续点击 | VM 阻止重复提交，使用已确认业务日保护查询刷新期间的重复操作。 |
| Native 已写入但回包超时 | 展示待确认，通过状态查询确认后再决定能否再次提交。 |
| 当前页关闭或换会话 | 签到 VM 调用 `AbortController.abort()`，并忽略旧结果。已发生的 Native 写入由后续状态查询确认。查询的取消行为见[查询身份与取消](#查询身份与取消)。 |
| 记录与联调 | 用 `requestId` 对照单次网络传输。幂等键随同一业务意图保持，日志只记录安全字段、阶段和错误码。 |

## 6. 组件设计进阶

### 复用从使用方开始

| 变化来源 | 首选落点 | EntryTask 示例 |
| --- | --- | --- |
| 同域卡片、区域、展示逻辑 | 本域 `presentation/components` 或域内组件 | 首页营销区块 `HomeEditorialSection` |
| 多域需要相同的无业务 UI | `shared/ui`，向调用方收 Props 与回调 | `ChoiceRail`、`StatePanel`、`ServiceGrid`、`Surface` |
| 跨域仍有明确的业务所有者 | 由所有者通过 `public` 暴露 | 首页从 `@features/wealth/public` 使用 `ProductCard`；财富页当前仍有精简产品行。 |
| 多页需要同一份数据或格式 | 复用资源契约、查询缓存、纯格式化函数 | `ResourceClient`、`formatMinor`、`formatRatio` |
| 两端共有 UI，只有少量系统差异 | 先使用同一组件，按差异大小用 `Platform.select` 或 `.android.tsx` / `.ios.tsx`。系统能力经 Port 注入。 | 本地素材映射、宿主 Insets、原生认证入口 |

把视觉差异收敛成少量稳定变体，复杂内容通过子组件组合。例如 `ProductCard` 负责产品名、指标、期限和风险信息，调用方决定点击动作。收益率按十进制比率格式化，保留指标名和周期语义。金额按 `amountMinor` 字符串、`minorUnit` 和币种处理，空值单独显示，避免使用浮点金额运算。 [财富公开接口](../src/features/wealth/public/index.ts) · [产品卡](../src/features/wealth/presentation/ProductCard.tsx) · [格式化函数](../src/shared/formatting/numbers.ts) · [接口与 Mock 需求](requirements/02-api-mock-requirements.md) · [RN 平台差异代码](https://reactnative.dev/docs/0.86/platform-specific-code)

### 用 ChoiceRail 设计组件的 Props

`ChoiceRail` 的 `items`、`selected`、`onChange` 已经形成稳定的受控接口。它还用 `segmented`、`textOnly` 两个布尔值选择外观，同时传入时部分样式会重叠。若多个调用方明确只需要三种互斥外观，可以用一个 `variant` 表达。下面的教学适配示例复用现有渲染，并把允许的组合约束在类型里。 [ChoiceRail 源码](../src/shared/ui/Primitives.tsx) · [React 受控组件与状态提升](https://react.dev/learn/sharing-state-between-components)

```tsx
import React from 'react';
import { ChoiceRail } from '@shared/ui/Primitives';

type ChoiceRailProps = {
  items: readonly { id: string; title: string }[];
  selected: string;
  onChange: (id: string) => void;
  variant?: 'pill' | 'underline' | 'segmented';
};

export function ChoiceRailExample({
  variant = 'pill',
  ...selection
}: ChoiceRailProps) {
  return (
    <ChoiceRail
      {...selection}
      segmented={variant === 'segmented'}
      textOnly={variant === 'underline'}
    />
  );
}
```

| 变化 | 设计取舍 | 验收 |
| --- | --- | --- |
| 外观变化，单选与回调语义一致 | 用互斥的 `variant`，共享间距、颜色和圆角取项目 `theme`。现有调用方逐项确认默认外观和样式优先级。 | 三种外观分别验证长文案、字体放大和选中态。 |
| 容器一致，内部内容不同 | 用 `Surface` 的 `children` 组合业务内容，或像 `FlatList` 的 `ListHeaderComponent` 一样提供明确的扩展点。 | 用不同调用方的真实区域验证布局，保留调用方的状态与动作。 |
| 交互语义开始分叉 | 单分类筛选可沿用受控接口；多选、页面导航或独立焦点规则应重新审视接口，必要时用独立组件。 | 按实际语义验证 TalkBack 角色、焦点与选中态，检查点击上报 ID 和父级更新后的呈现。 |

公共控件的评审重点是 Props 能否表达合法状态、调用方是否保留业务状态所有权，以及抽象是否能覆盖真实用法。先在域内组合，再根据第二个真实调用方需要提取共享能力。 [共享控件与样式](../src/shared/ui/Primitives.tsx) · [主题变量](../src/shared/ui/theme.ts) · [RN 无障碍](https://reactnative.dev/docs/0.86/accessibility)

### 把共享产品卡放进可分页列表

首页 `PageFrame` 的主 `FlatList` 按页面区域虚拟化，财富精选内部仅渲染本次查询的少量产品。将来做可分页产品列表时，用一个纵向虚拟化列表承载产品行，把筛选与介绍放进 Header；详情返回时按业务需要恢复位置。分页用 `hasMore` 和请求中状态防重，按稳定 ID 合并并在筛选变化时重置页码。行内勾选等需要跨窗口保留的状态交给列表所有者。 [PageFrame](../src/shared/ui/DashboardComponents.tsx) · [FlatList](https://reactnative.dev/docs/0.86/flatlist)

下面是独立产品列表的教学片段，展示怎样把卡片复用到一个新的长列表。Route 提供项目对应的状态和动作，列表只提出加载下一页的意图。

```tsx
import React from 'react';
import { FlatList } from 'react-native';
import { ProductCard, type Product } from '@features/wealth/public';

type Props = {
  items: readonly Product[];
  header: React.ReactElement;
  onOpenProduct: (id: string) => void;
  onLoadMore: () => void;
};

export function ProductList({ items, header, onOpenProduct, onLoadMore }: Props) {
  return (
    <FlatList
      data={items}
      ListHeaderComponent={header}
      keyExtractor={item => item.id}
      renderItem={({ item }) => (
        <ProductCard product={item} onPress={() => onOpenProduct(item.id)} />
      )}
      onEndReached={onLoadMore}
      onEndReachedThreshold={0.5}
    />
  );
}
```

`onEndReached` 可能在布局变化和滚动过程中多次触发。分页 VM 应在开始异步请求前登记当前条件与页码的在途状态，完成时验证条件仍匹配。它还负责聚合分页视图和向 Screen 提供加载、空态、失败与重试所需的信息。 [分页需求](requirements/02-api-mock-requirements.md) · [FlatList](https://reactnative.dev/docs/0.86/flatlist)

## 7. 性能与交付验证

### 从行业案例提炼可验证的优化手法

| 一手工程实践 | 在 EntryTask 如何应用 |
| --- | --- |
| **Meta / React Native 团队**以现有应用渐进采用新架构为目标，使宿主与模块能够逐步迁移。 | 用明确的 Port 和 Codegen 隔离平台改动；变更一条能力后，从宿主恢复、RN 挂载、取消、回包到 UI 做一次完整回归。 |
| **Discord 移动团队**针对高负载用户的列表场景定位瓶颈，为特定场景采用原生虚拟化列表。 | 先用更长的产品或消息数据复现空白、掉帧或点击延迟，记录列表长度、行复杂度和图片大小，再比较调参或替换实现的收益。 |
| **Shopify 工程团队**记录了新架构下 FlashList v2 的回收设计，也公开了 Shop 应用回到 Native 时的多指标比较。 | 有长列表瓶颈时先测现有 `FlatList`。若评估替代方案，同场景比较空白区、内存、响应和维护投入，把稳定 key、分页状态和无障碍一起回归。 |
| **Callstack Brownfield 团队**拆分 Bundle 加载和求值等性能阶段。 | 分别测认证首帧、引擎/Bundle、业务首屏与数据到达。EntryTask 的 Mock 延迟单列，预热也要检查对认证交互和内存的成本。 |

案例来源：[Meta 新架构发布说明](https://reactnative.dev/blog/2024/10/23/the-new-architecture-is-here) · [Discord 移动性能实践](https://discord.com/blog/supercharging-discord-mobile-our-journey-to-a-faster-app) · [Shopify FlashList v2](https://shopify.engineering/flashlist-v2) · [Shopify Shop 迁移复盘](https://shopify.engineering/shop-app-migration) · [Callstack Brownfield 性能指标](https://oss.callstack.com/react-native-brownfield/docs/guides/performance-metrics)

1. **复现并记录样本。** 选同设备、系统、ABI、构建变体、数据规模和操作路径，区分冷启动与热启动。开发工具用来定位，接近交付的构建用来复测体感与指标。
2. **先减少实际工作量。** 缩小订阅范围，减少重复格式化和宽范围渲染，为图片提供与显示尺寸匹配的资源，离开页面时停止定时器。确认是计算或重复渲染问题后再使用 `useMemo`、`useCallback` 或 `memo`。
3. **按问题调整列表。** 增大窗口或批量渲染数可能减少空白，同时增加内存和 JS 工作。行高可精确预测时再用 `getItemLayout`，把分隔线也计入偏移。
4. **记录收益和代价。** 比较修改前后的启动分段、慢帧、内存、交互响应与正确性。预热先确认同一 Host、认证帧时序及回收行为，再讨论是否开启。 [RN 性能总览](https://reactnative.dev/docs/0.86/performance) · [FlatList 调优](https://reactnative.dev/docs/0.86/optimizing-flatlist-configuration) · [EntryTask 预热测量设计](development/rn-warmup-performance.md)

### 验证矩阵

| 改动 | 在哪里验，验什么 |
| --- | --- |
| UI、VM、RN 基础设施 | 根目录执行 `npm run typecheck`、`npm run lint`、`npm run architecture:check`。用相关 Jest 验证状态和行为；共享状态、bootstrap 等影响面较广的改动跑全量。 |
| 查询取消、换会话、写后确认 | 用 Fake Port/Repository 和可控 Promise 复现完成顺序，断言旧响应无法覆盖当前状态、失败时能恢复、写命令调用次数符合预期。 |
| API、schema、fixture | 核对端点、schema、manifest、响应与消费者。schema 变化运行 `npm run contracts:generate`，再做 `npm run contracts:check`，并重打包安装验证 Native Mock。 |
| Bridge、Codegen、宿主、入口 | RN 检查加 Android Codegen、Debug 构建、CLI 安装和 Native 登录后 RN 主链路；入口/Metro 变更加 `npm run bundle:android`。 |
| 资源打包 | 从干净的生成目录构建，检查最终 APK 中 `assets/contracts/`、`assets/mock/` 与对应内容，必要时检查 Release RN 模式可离开 Metro 运行。 |
| 跨平台 UI | 跑 Android 与 iOS 对应 RN 模式，检查安全区、键盘、字体缩放、读屏、滚动和返回；按实际设备、变体及覆盖场景写结论。 |

涉及 Android Bridge 时，先在 `android/` 生成接口并编译。随后回到仓库根，用 CLI 安装 RN Debug 包并按[双端联调](#4-rn-与-android-双端联调)验证。直接 Gradle 编译时显式指定 RN 模式，便于核对产物。 [Android 工程说明](../android/README.md)

```sh
./gradlew :app:generateCodegenArtifactsFromSchema :app:assembleDebug -PentrytaskUiMode=rn
```

从仓库根目录执行以下聚焦用例，或用 `npm test -- --runInBand` 跑全量。Watchman 不可用时可追加 `--watchman=false` 并记录环境限制。

```sh
npm test -- --runInBand __tests__/infrastructure/dashboard.test.ts __tests__/infrastructure/state.test.ts __tests__/infrastructure/network.test.ts
```

设备验证顺序可以从 Native 登录 → 首页选分类 → 快速切两次分类 → 切 Tab 再返回 → 会员签到双击 → 退出后重新登录。关注上一账号数据、返回路径、操作次数和日志关联。失败和乱序可在 Jest 中用 Fake 依赖稳定复现，需要在设备验证异常态时，用可控测试构建注入对应失败。Jest 验证 JS 行为，APK 检查验证资源，设备链路验证实际宿主和桥接。iOS 的 workspace、scheme 与模式入口按仓库说明选择。 [会话门禁测试](../__tests__/infrastructure/pageAccess.test.tsx) · [Android 验证说明](../android/README.md) · [iOS 运行模式](development/ios-dashboard-modes.md)

### 动手路线

| 练习 | 改哪里 | 验收标准 |
| --- | --- | --- |
| 1. 读懂一个卡片 | 从 `ProductCard.tsx` 找 Props、样式数组、指标格式化、点击回调。调整长标题或风险文案布局。 | 长短标题、负值、字体放大和 TalkBack 表现符合预期，首页仍使用同一个公开产品卡。 |
| 2. 跟通查询和底栏事件 | 完成[双端联调](#4-rn-与-android-双端联调)的两个实验。 | 能用同一个 `requestId` 对齐 JS 与 Native 请求，并用 `tabId`、`revision` 说明 Native 底栏如何驱动 RN 页面。 |
| 3. 设计一个可分页的产品列表 | 根据 W-02 与 `product.list` 写出筛选、首载、分页、空态、失败、刷新和返回恢复的验收条件。先做本地练习分支的 UI + Fake 数据，再经现有资源层接 Mock。 | 快速切分类时分页回到首页码，加载更多防重，切换会话后无旧数据显示，并能指出与当前根页演示入口的接线差异。 |
| 4. 验证一次写入和一次取消 | 读会员签到 VM 和现有测试，复现双击、回包前离页、结果待确认。 | 说清查询确认和重新写入的时机，用测试或安全日志证明操作顺序。 |

扩展到新业务时，从原型的区域、交互和异常状态写出验收条件，确认数据与设备能力的所有者，再决定落到现有 Screen、共享控件、VM、Repository 或 Native Port 的哪一层。 [原型需求](requirements/01-prototype-requirements.md) · [首页与四 Tab 方案](design/首页与四Tab技术方案.md) · [RN 技术方案](design/前端RN技术方案.md)
