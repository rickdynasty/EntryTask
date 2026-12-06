# React Native 开发白皮书

给会 Kotlin、Compose 或 Android View，从未写过 React 的开发者。你将从一个能点击的 TSX 屏幕开始，把它做成银行演示 App 的「财富产品浏览页」，接上项目已有的 Native Mock，还可以点开产品详情。最后用同一个页面练习在 JS 和 Kotlin 两边下断点，判断问题出在哪一层。

练习在 EntryTask 内进行。项目基线为 RN 0.86.0、React 19.2.3、Hermes 和 Community CLI。代码块给出练习文件和修改位置，建议放在本地练习分支，便于分步验证和恢复。涉及实际依赖时以当前分支的配置与锁文件为准。 [项目依赖](../package.json) · [RN 工程规则](../src/AGENTS.md)

## 学习目录

| 章节 | 跟做结果 |
| --- | --- |
| [1. 跑起来](#1-跑起来) | 在 Android 模拟器或真机上打开 RN 财富页，连接调试工具。 |
| [2. 写出第一个屏幕](#2-写出第一个屏幕) | 新建 TSX 文件，接到财富 Tab，用一次点击理解状态与渲染。 |
| [3. 完成财富产品浏览页](#3-完成财富产品浏览页) | 看见真实 Mock 数据，切分类、刷新，点击卡片进入详情。 |
| [4. 选组件和第三方库](#4-选组件和第三方库) | 按页面结构、交互复杂度和现有依赖作选型。 |
| [5. 处理数据、网络与存储](#5-处理数据网络与存储) | 知道查询在哪里发、在哪里缓存，什么数据可以落盘。 |
| [6. 划分项目模块](#6-划分项目模块) | 能把页面、业务规则、数据和平台能力放进合适的目录。 |
| [7. 和 Android 通信与联调](#7-和-android-通信与联调) | 从一次点击追进 Kotlin，再从 Native 底栏事件追到 RN 状态。 |
| [8. 自测与交付](#8-自测与交付) | 验证正常和异常状态，选择检查命令，写出可复现的问题记录。 |

## 1. 跑起来

### 三个窗口分别用来做什么

| 工具 | 怎么打开 | 用途 |
| --- | --- | --- |
| VS Code 或熟悉的 TS 编辑器 | 打开仓库根目录 `EntryTask/` | 写 `src/` 的 TSX 和 TS，查看红线、跳到定义、运行 npm 脚本。 |
| Android Studio | 打开 `EntryTask/android/` | 用 SDK Manager、Device Manager，调 Kotlin 和看 Logcat。附加到 CLI 启动的进程即可在同一个包里调两端。 |
| React Native DevTools | 调试版 RN 已启动后，在 Metro 终端按 `j` | 用 Sources 下 JS 断点，Components 查看真实 Props 与 State，Console 看 JS 日志。 |

Node.js 在电脑上运行开发工具，npm 安装 `package.json` 声明的依赖。`npm ci` 按 `package-lock.json` 安装版本，可以类比使用锁定依赖的 Gradle 构建。Metro 负责找到 JS、TSX、图片和 JSON，并为开发包提供 Bundle。Hermes 在手机上执行 JS。Gradle 负责编译 Kotlin、运行 Codegen、打包和安装 APK。改 TSX 通常保存即可见效，改 Kotlin、原生依赖或 APK 里的 Mock 时需重新构建安装。 [RN 环境搭建](https://reactnative.dev/docs/0.86/set-up-your-environment) · [RN DevTools](https://reactnative.dev/docs/0.86/react-native-devtools) · [Fast Refresh](https://reactnative.dev/docs/0.86/fast-refresh)

### 第一次运行

1. 安装 Node.js 和 npm。仓库要求 Node `>=22.11.0`。在 Android Studio 的 SDK Manager 装 SDK Platform 36、Build Tools 36.0.0、NDK 27.1.12297006。Gradle 要使用与工程兼容的 JDK，在 `android/` 执行 `./gradlew --version` 查看实际 JVM。源码的 Java/Kotlin 编译目标是 17，Gradle 运行 JVM 需按构建工具链核对。 [Android 工程环境](../android/README.md) · [Android Gradle JDK](https://developer.android.com/build/jdks)
2. 从 Device Manager 启动一个模拟器，或连接开启 USB 调试的真机。配置终端的 Android SDK 环境及 platform-tools，确认 `adb devices -l` 中目标状态为 `device`。 [RN 真机运行](https://reactnative.dev/docs/0.86/running-on-device)
3. 在仓库根安装依赖并运行。已有完整依赖时可省去 `npm ci`。

```sh
node --version
npm --version
adb devices -l
npm ci
npx react-native run-android
```

如果想固定三个终端，从仓库根分别运行：

```sh
# 终端 A，启动并保留 Metro
npm start

# 终端 B，构建、安装和启动 App
npx react-native run-android --no-packager

# 终端 C，查看手机上该应用的日志
npm run logs:android
```

多设备时给 CLI 加 `--device <serial>`，给日志脚本加 `-- <serial>`，把 `<serial>` 换成实际设备编号。启动后确认构建输出 `EntryTask page renderer: rn`。在原生登录页登录已有演示账号，或通过注册入口创建演示账号。点击底栏「财富」后，在 Metro 按 `j`，能在 DevTools 组件树找到 `WealthRoute` 或 `WealthScreen`，这一章就完成了。

Android Studio 直接 Run 默认构建 Compose 业务页，显式 `-PentrytaskUiMode=rn` 可指定 RN。两种模式使用同一应用 ID，实际显示哪个页面取决于最后安装的 APK。Android Studio 可以只附加调试器，让 CLI 管安装。 [工程运行说明](development/rn-foundation.md) · [双页面模式](development/native-dashboard.md)

## 2. 写出第一个屏幕

### 创建文件并写一个能点击的组件

新建 `src/features/wealth/presentation/ProductBrowserScreen.tsx`，复制整个代码块。

```tsx
import React, { useState } from 'react';
import { Pressable, StyleSheet, Text, View } from 'react-native';

export function ProductBrowserScreen() {
  const [showRisk, setShowRisk] = useState(false);

  return (
    <View style={styles.page}>
      <Text style={styles.title}>财富产品浏览</Text>
      <Text>优选基金 · 演示产品</Text>
      <Pressable
        accessibilityRole="button"
        accessibilityState={{ expanded: showRisk }}
        onPress={() => setShowRisk(current => !current)}
        style={styles.button}
      >
        <Text>{showRisk ? '收起风险提示' : '查看风险提示'}</Text>
      </Pressable>
      {showRisk && <Text>历史业绩仅供参考，产品有风险。</Text>}
    </View>
  );
}

const styles = StyleSheet.create({
  page: { flex: 1, padding: 16, gap: 12 },
  title: { fontSize: 24, fontWeight: '600' },
  button: { minHeight: 48, justifyContent: 'center', alignSelf: 'flex-start' },
});
```

打开同目录的 `WealthRoute.tsx`，在导入区增加 `import { ProductBrowserScreen } from './ProductBrowserScreen';`。找到最后一个 `useResource`，把下面的练习分支放在它后面、原有的 `return (<WealthScreen ... />)` 前面。Hooks 始终按同一顺序执行，现有 Route 仍会启动自己的资源。这个分支借用财富 Tab 作为练习入口。 [WealthRoute 源码](../src/features/wealth/presentation/WealthRoute.tsx)

```tsx
if (__DEV__) {
  return <ProductBrowserScreen />;
}
```

保存后切到「财富」，看到「财富产品浏览」就说明文件已进入实际 RN 组件树。点「查看风险提示」应出现文案，再点一次应收起。如果仍看到原来的页面，先确认 APK 模式、Metro 连接和当前 Tab。若编译报错，先看 Metro 或 DevTools 指到的第一个文件和行号。

### 用 Android 的知识读懂这段代码

| 代码 | 可以怎样理解 |
| --- | --- |
| `import` / `export` | 对应 Kotlin 文件之间的依赖。花括号表示按名称导入，`import type` 只导入编译期类型。 |
| `function ProductBrowserScreen()` | 类似一个接收参数并描述 UI 的 Composable。文件包含 JSX，所以扩展名用 `.tsx`，普通逻辑和类型通常用 `.ts`。 |
| `<View>`、`<Text>`、`<Pressable>` | RN 的容器、文字和点击组件。大写开头的自定义组件也能嵌入 JSX。界面文字放在 `Text` 内，花括号内写 JS 表达式。 |
| `const [showRisk, setShowRisk]` | 数组解构。前者是本次渲染读取的状态，后者安排重新渲染。根据上次状态更新时使用 `current => ...`。 |
| `onPress={() => ...}` | 把函数交给按钮，点击时再执行。Props 是父组件传进来的值和回调，例如 `onPress` 和 `style`。 |
| `showRisk ? a : b` 与 `showRisk && ...` | 根据状态切换文字，有条件地渲染组件。 |
| `StyleSheet.create` | 按用途给样式命名。RN 的 `View` 默认沿纵轴布局，横排用 `flexDirection: 'row'`，`flex: 1` 填充可用空间。 |

再记住三个贯穿后续练习的习惯。组件渲染时读取状态并计算 UI，用户动作放进回调。Hook 在组件顶层调用，订阅、定时器等外部资源在 Effect 中成对启停。列表用业务 ID 作为 key，增删或重排后 React 才能识别同一行。 [React 状态快照](https://react.dev/learn/state-as-a-snapshot) · [何时需要 Effect](https://react.dev/learn/you-might-not-need-an-effect) · [RN Flexbox](https://reactnative.dev/docs/0.86/flexbox)

### 继续读代码前，先认识这些写法

| 写法 | 在页面里用来做什么 |
| --- | --- |
| `type Props = { title: string; onSelect: (id: string) => void }` | 定义父组件必须提供的参数。给字段加 `?` 表示它可以缺省。 |
| `function Title({ title }: Props)` | 从参数对象取出 `title`，相当于先接收 `props` 再访问 `props.title`。 |
| `item?.name ?? '未知产品'` | `?.` 类似 Kotlin 安全调用，`??` 类似 Elvis，在前面的值为空时给默认值。 |
| `items.filter(item => item.category === category)` | 从数组筛出符合条件的元素。`map` 把每个元素转换为新值或 JSX。给组件状态更新数组时使用新数组引用。 |
| `async`、`await`、`Promise<T>` | 可异步等待查询或 Native 回包。Promise 表示未来有结果或失败，取消通过单独的 `AbortSignal` 传递，页面离开时仍要清理。 |

## 3. 完成财富产品浏览页

这次实现一个最小但完整的银行只读页。顶部显示标题和产品分类，中间是产品卡片，覆盖加载、空、失败和重试。登录后进入既有财富 Tab，从 `product.list` 读取当前分类的预览数据，点卡片可打开既有详情。当前财富查询每类最多取三条，后面的分页说明用于扩展练习。金额、指标含义和风险文案沿用项目模型。 [原型需求](requirements/01-prototype-requirements.md) · [财富查询组装](../src/features/wealth/di/createWealthViewModel.ts)

### 第一步：把页面拆成稳定区域

```text
ProductBrowserScreen
  FlatList 的 Header       标题 + ChoiceRail 筛选 + 区块状态
  FlatList 的行            ProductCard，使用 product.id 作为 key
  页面动作                 切分类 / 下拉刷新 / 点产品 / 失败重试
```

用下面内容**完整替换**练习文件。页面通过 Props 接收内容状态、产品状态和回调，因此可以用真实数据，也可以用测试需要的空、失败等状态。

```tsx
import React from 'react';
import { FlatList, StyleSheet, Text, View } from 'react-native';
import type { Page } from '@features/services/public';
import type { ResourceState } from '@shared/domain/Resource';
import { ChoiceRail, StatePanel, ui } from '@shared/ui/Primitives';
import { theme } from '@shared/ui/theme';
import type { Product, WealthContent } from '../domain/Wealth';
import { ProductCard } from './ProductCard';

type Props = {
  content: ResourceState<WealthContent>;
  products: ResourceState<Page<Product>>;
  category: string;
  onCategory: (id: string) => void;
  onRetryContent: () => void;
  onRefreshProducts: () => void;
  onOpenProduct: (product: Product) => void;
};

export function ProductBrowserScreen({
  content,
  products,
  category,
  onCategory,
  onRetryContent,
  onRefreshProducts,
  onOpenProduct,
}: Props) {
  const items = products.data?.items ?? [];
  const header = (
    <View style={styles.header}>
      <Text accessibilityRole="header" style={ui.heading}>
        财富产品浏览
      </Text>
      <ChoiceRail
        items={content.data?.categories ?? []}
        selected={category}
        onChange={onCategory}
      />
      <StatePanel
        loading={content.loading && !content.data}
        error={content.error}
        onRetry={onRetryContent}
      />
      <StatePanel
        loading={products.loading && !products.data}
        error={products.error}
        empty={products.data !== null && items.length === 0}
        onRetry={onRefreshProducts}
      />
    </View>
  );

  return (
    <FlatList
      style={styles.page}
      contentContainerStyle={styles.content}
      data={items}
      keyExtractor={item => item.id}
      renderItem={({ item }) => (
        <View style={styles.row}>
          <ProductCard product={item} onPress={() => onOpenProduct(item)} />
        </View>
      )}
      ListHeaderComponent={header}
      refreshing={products.loading && products.data !== null}
      onRefresh={onRefreshProducts}
    />
  );
}

const styles = StyleSheet.create({
  page: { flex: 1, backgroundColor: theme.colors.background },
  content: { padding: theme.space.lg },
  header: { gap: theme.space.sm, marginBottom: theme.space.md },
  row: { marginBottom: theme.space.md },
});
```

`ResourceState<Page<Product>>` 可以按 Kotlin 泛型读。里面的 `Page<Product>` 包含一页产品和分页信息，外层还包含 `loading`、`error`，首载时 `data` 可以是 `null`。`products.data?.items ?? []` 表示有结果就取列表，缺值时用空数组渲染；空态仍要判断数据已经返回。刷新期间保留已有行，并用 `refreshing` 控制下拉指示器。 [ResourceState 源码](../src/shared/domain/Resource.ts) · [FlatList](https://reactnative.dev/docs/0.86/flatlist)

### 第二步：在 Route 里把数据与动作接起来

保留第 2 章新增的导入。将 `WealthRoute.tsx` 中临时的 `if (__DEV__)` 整段替换成下面的代码。上方 `selection`、`content`、`products` 和 `assets` 的订阅照常调用。

```tsx
if (__DEV__) {
  return (
    <ProductBrowserScreen
      content={content}
      products={products}
      category={selection.category}
      onCategory={id => model.selectCategory(id)}
      onRetryContent={model.content.refresh}
      onRefreshProducts={model.products.refresh}
      onOpenProduct={product =>
        actions.open({
          kind: 'product',
          id: product.id,
          title: product.name,
          requiresAuth: true,
        })
      }
    />
  );
}
```

保存两个文件，在财富 Tab 等待数据加载，点「信芯家族」或「随心存」，卡片应该切到对应分类。下拉应刷新当前分类。点卡片时，现有根页的 `actions.open` 会打开演示弹层。下一步把这一类动作接到已有详情页。 [WealthViewModel](../src/features/wealth/presentation/WealthViewModel.ts) · [AppNavigator](../src/app/navigation/AppNavigator.tsx)

### 第三步：让产品卡进入既有详情

在 `src/app/navigation/AppNavigator.tsx` 的 `@react-navigation/native` 导入中增加 `useNavigation`，在 `@react-navigation/native-stack` 的导入中增加 `type NativeStackNavigationProp`。在 `RootPages` 内、已有 `const application = useApplication();` 后加入：

```tsx
const navigation = useNavigation<NativeStackNavigationProp<StackParams, 'Root'>>();
```

然后在同一函数找到 `const open = useCallback(...)`，保留记录 `target.opened` 的代码，在 `setDemoTitle(target.title)` 前插入：

```tsx
if (__DEV__ && target.kind === 'product' && target.id) {
  navigation.push('Detail', { target });
  return;
}
```

将这个 `useCallback` 的依赖改为 `[application, navigation]`。点卡片后应看到详情，按 Android 返回应回到财富页。导航只传已有的 `Target`，详情从 ID 重新查询 `product.detail`。这一调试分支也会让首页的产品卡走同一个详情入口，其他业务目标继续使用原处理。 [路由与门禁](../src/app/navigation/AppNavigator.tsx) · [详情端点映射](../src/app/navigation/createDocumentModel.ts)

以后新增独立子页时，先判断现有 `Detail` 能否用受控目标表达。如果需要独立路由，在现有导航容器里加 `StackParams` 的参数类型、对应的 `Stack.Screen` 和入口动作，并把认证、返回、导航深度和会话失效纳入验收。根 Tab 由 Android Shell 管理。完成练习后按本地 diff 恢复临时接线，再把正式功能按需求放到对应页面和导航入口。 [React Navigation native-stack](https://reactnavigation.org/docs/native-stack-navigator/) · [页面访问策略](../src/app/navigation/routeAccess.ts)

### 页面常见结构

| 区域 | 怎么选 |
| --- | --- |
| 标题与工具栏 | 标题、返回、搜索等放在标题区。复用宿主已有导航栏和 Insets，核对字体放大与系统返回。 |
| 筛选或分段 | 父级持有 `selected`，筛选组件通过 `onChange(id)` 上报。分类变化重置查询页码，跨 Tab 保存按实际需求交给页面作用域。 |
| 内容区 | 少量固定区块可以滚动容器组合，长列表用一个主 `FlatList`。分组交易明细可用 `SectionList`。底部常驻按钮放在主滚动区外，检查键盘与底部安全区。 |
| 数据反馈 | 首载显示加载，返回空数据显示空态，失败给重试，刷新失败保留已有数据。提交类页面还要显示正在提交和结果确认状态。 |

## 4. 选组件和第三方库

先区分三个来源。RN 提供能直接画在设备上的核心组件；第三方库处理导航、跨端安全区、查询等专门问题；EntryTask 在这些能力上封装出了银行页面需要的组件和接口。写页面时优先从项目已有组件找同一语义的用法。 [RN 核心组件](https://reactnative.dev/docs/0.86/intro-react-native-components) · [EntryTask 依赖](../package.json)

| 需求 | 比较与选择 | 在 EntryTask 怎么用 |
| --- | --- | --- |
| 布局、文字、输入、点击 | RN 自带 `View`、`Text`、`TextInput`、`Pressable`、`KeyboardAvoidingView`。简单表单用 React 受控状态；字段多、动态校验或表单订阅复杂时再评估 React Hook Form。 | 银行登录由 Native 负责。RN 业务表单可从核心组件和 `PrimaryButton` 起步，检查错误提示、键盘和提交防重。 |
| 滚动与列表 | `ScrollView` 适合少量内容，`FlatList` / `SectionList` 适合虚拟化列表。FlashList 可评估长列表回收的收益，同时比较空白、内存、动态行布局和平台兼容。 | 根页 `PageFrame` 使用 `FlatList` 按区域组织，练习页直接使用 `FlatList` 按产品行渲染。先用真实数据量测，再决定是否加库。 |
| 页面导航 | React Navigation 的 native-stack 使用平台栈能力，适合详情和系统返回；JS stack 的过渡自定义空间更大。Expo Router 适合采用文件路由约定的 Expo 项目。 | 复用已装的 React Navigation native-stack 和 `react-native-screens`，与既有 Android 宿主同步栈深。 |
| 图片、图标和安全区 | RN `Image` 适合光栅图片；已装的 `react-native-svg` 适合矢量图。安全区用已装的 `react-native-safe-area-context`。 | 素材走 `shared/assets` 的映射，图标优先用现有 `Icon`，内边距按实际 RN 容器与 Native 避让核对。 |
| HTTP | RN 内置 Fetch 依赖少，适合简单直连；Axios 提供实例、拦截器等集中配置，适合项目已有 HTTP 封装。 | 业务统一交给网络路由。Axios 只在已配置的 RN HTTP transport 内使用，银行演示调用走 Native。 |
| 查询和缓存 | 已使用 Redux Toolkit 的项目可用 RTK Query 让缓存和客户端状态共享 Store。TanStack Query 提供独立的服务端状态管理，适合无需 Redux 的方案，RN 前后台、联网变化按其指引接入。 | 延用 RTK Query 和 `ResourceClient`，组件经 Route/VM 订阅。 |
| 持久化 | AsyncStorage 适合持久化非敏感键值；SecureStore 一类封装依托系统安全存储；Room 适合 Android 的结构化存储和迁移。 | 复用 Native 的类型化存储能力。账号校验记录在 Native Room，银行会话和凭证由 Native 管理。 |

资料：[RN 列表](https://reactnative.dev/docs/0.86/flatlist) · [FlashList](https://shopify.github.io/flash-list/) · [React Navigation](https://reactnavigation.org/docs/native-stack-navigator/) · [Expo Router](https://docs.expo.dev/router/introduction/) · [React Hook Form](https://react-hook-form.com/get-started) · [Safe Area Context](https://github.com/AppAndFlow/react-native-safe-area-context) · [Fetch 与 RN 网络](https://reactnative.dev/docs/0.86/network) · [Axios](https://axios-http.com/docs/intro) · [RTK Query](https://redux.js.org/toolkit/rtk-query/usage/cache-behavior) · [TanStack Query 的 RN 指南](https://tanstack.com/query/latest/docs/framework/react/react-native) · [AsyncStorage](https://github.com/react-native-async-storage/async-storage) · [SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/) · [Android Room](https://developer.android.com/training/data-storage/room)

新库进工程前，先在小范围验证能否解决现有组件的具体问题。检查 RN/React/新架构兼容、Android 和 iOS 构建方式、许可证、包体与维护成本。引入带原生代码的库还要核对 autolinking、Codegen 和两端重建安装，并记录锁文件变化。

### 如何拆可复用组件

1. **先拆业务区域。** 例如把产品卡留在财富域，把「当前页的分类、分页、点击去向」留在调用方。首页确需显示完整产品卡时，从 `@features/wealth/public` 使用公开组件。
2. **再复用基础交互。** `ChoiceRail` 接收选项、当前值、点击回调，首页和财富可以共享同一控件。若多处都需要胶囊、下划线、分段三种互斥外观，用 `variant: 'pill' | 'underline' | 'segmented'` 表达候选方案，可避免两个布尔值同时为真时的样式组合。选择状态仍在父级。
3. **支持独立变化。** `Surface` 用 `children` 接收区域内容；颜色、边距、圆角从 `theme` 取值；长标题、选中语义、点击范围和 TalkBack 用真实区域验证。若两个控件的交互语义分叉，比如一个用于筛选，另一个用于页面导航，可以各自定义 API。 [共享组件](../src/shared/ui/Primitives.tsx) · [主题](../src/shared/ui/theme.ts) · [财富域公开接口](../src/features/wealth/public/index.ts) · [React 状态提升](https://react.dev/learn/sharing-state-between-components)

## 5. 处理数据、网络与存储

### 分类点击之后发生了什么

```text
ChoiceRail.onChange(id)
  → WealthRoute 转交给 WealthViewModel.selectCategory(id)
  → PageUiStatePort 保存分类，ResourceViewModel.replace 绑定当前分类资源
  → ResourceClient 打开 RTK Query，TransportRouter 按 apiId 选通路
  → NativeTransport 调用 NativeNetwork，Android 走本地 Mock
  → 验证桥接信封、HTTP 状态、业务码与响应 schema
  → VM 更新快照，useResource 使屏幕刷新
```

在 `createWealthViewModel.ts` 打开下面这段。这里就是业务请求的配置入口。其中 `client.source` 创建一个可订阅的数据源，Route 调用 `useResource(model.products, active)` 后才按可见性激活查询。

```ts
const productSource = (category: string) =>
  client.source<Page<Product>>(
    {
      apiId: 'product.list',
      params: { category, page: 1, pageSize: 3, scene: 'wealth' },
    },
    validators.product_list,
    epoch,
  );
```

跟读的顺序是 `createWealthViewModel` → `ResourceClient` → `EndpointRegistry` → `TransportRouter`。接口注册表按端点选择 Native Mock、Native 或 RN HTTP；同一个请求沿所选路径完成或报告失败。独立公开服务可以通过显式配置走 RN HTTP，银行原型业务通过 Android OkHttp 的本地拦截器读取 APK 资源。改 API 时按顺序核对策略、schema、Mock manifest、分 API JSON 和消费者。schema 变化运行 `npm run contracts:generate`，接着运行 `npm run contracts:check` 并重装 APK 验证。 [财富请求工厂](../src/features/wealth/di/createWealthViewModel.ts) · [端点策略](../contracts/api/endpoints.json) · [产品响应 schema](../contracts/api/product.list.schema.json) · [Mock 清单](../mock/manifest.json) · [网络路由](../src/infrastructure/network/TransportRouter.ts)

### JSON 到界面数据

- 传输层先把输入当作 `unknown`，校验结构和业务码，再映射到项目模型。TS 类型可以帮助开发时编译，运行时的响应由 schema 验证。
- `Page<Product>` 包含 `items`、`page`、`pageSize`、`total`、`hasMore`。做正式分页时，VM 用当前条件、页码和在途状态防重，按 ID 合并；分类变化时回到第 1 页。如果同一次查询刷新失败，Screen 可以继续显示上一份数据，并提供重试。
- 金额用字符串最小单位和 `minorUnit` 表示，例如 `{ currency: 'CNY', amountMinor: '123456', minorUnit: 2 }` 显示为 ¥1,234.56。`formatMinor` 用于显示，业务计算保持精确。收益率遵循接口的比率口径，卡片保留指标名和风险文案。空值按契约单独展示。 [接口约定](requirements/02-api-mock-requirements.md) · [金额格式化](../src/shared/formatting/numbers.ts) · [产品卡](../src/features/wealth/presentation/ProductCard.tsx)

### 每种状态放到哪个位置

| 数据 | 应放在哪里 | 何时更新或释放 |
| --- | --- | --- |
| 风险提示是否展开、临时输入 | React `useState`，或最近的共同父组件 | 页面组件重建时重新初始化，按需要提升状态。 |
| 财富分类和页面滚动位置 | `PageUiStatePort` 背后的 Redux slice | 当前会话和 Tab 范围内可恢复，换会话清理。 |
| 产品列表、资产摘要 | `ResourceClient` 背后的 RTK Query 内存缓存 | 查询身份由 apiId、规范化参数和 epoch 决定。订阅释放后允许短期重用，实现目前设为 60 秒，并在重新打开资源时尝试刷新。换会话清缓存。 |
| 需要跨进程保留的普通偏好 | 现有 Native Storage Port 或新增受控键 | 先定义键、值类型、默认值、用户范围和升级迁移。当前资产显隐开关由 Shell VM 会话态管理；Native Storage 有历史偏好能力，是否落盘由业务策略决定。 |
| 账号、凭证、会话和演示写入结果 | Native 的认证、存储或模拟账本 | 当前账号校验记录由 Native Room 保存，会话在 Native 进程内，签到结果由 Native 模拟账本确认。RN 读取受控结果。 |

缓存用于复用查询结果，页面生命周期、网络请求生命周期和持久化生命周期各自验证。例如果断切到另一个分类，旧订阅已释放、页面已绑定新分类、底层传输是否真正取消，是三个观察点。当前实现中，两个消费者共享请求且发起者先离开时，或调用 `refresh` 开始新请求后离页，最后释放订阅都可能未中止实际请求。业务界面仍应按查询身份和会话代次隔离旧响应。 [资源实现](../src/infrastructure/state/ResourceClient.ts) · [Store 配置](../src/infrastructure/state/createAppStore.ts) · [Shell VM](../src/app/navigation/ShellViewModel.ts) · [Room 认证存储](development/Room认证存储设计.md)

写操作可以读会员签到。按钮动作经 VM 进入 `CheckinRepository`，一次意图用同一幂等键，提交期间防重，回包不确定时先查询签到状态。业务确认后更新受影响查询。请求取消只影响在途等待，已由 Native 写入的结果由状态查询确认。 [签到 VM](../src/features/member/presentation/MemberViewModel.ts) · [签到 Repository](../src/features/services/data/createCheckinRepository.ts)

## 6. 划分项目模块

从需求先拆出业务范围，再决定每个范围内部需要几层。财富拥有产品、资产等展示语义，会员拥有签到和权益语义，首页可以通过公开接口复用财富卡片。项目按业务域组织，技术能力单独由基础设施和平台适配持有。

| 目录 | 你通常在这里做什么 |
| --- | --- |
| `src/index.js`、`src/app/` | 注册 `EntryTask`，创建应用图，组装导航、会话、各域依赖。 |
| `features/wealth/presentation/` | Screen 负责渲染；Route 调用 Hook 订阅 VM 并传 Props；VM 处理切分类、刷新、分页和有效生命周期。 |
| `features/<domain>/domain/` | 定义该业务的数据和规则，以及 VM 依赖的 Repository 或状态契约。保持可独立测试。 |
| `features/<domain>/data/` | 有 DTO 映射、多个来源或写入流程时，在这里实现该域 Repository。简单的单端点查询可以由现有 DI 工厂绑定 `ResourceSource`。 |
| `features/<domain>/di/`、`public/` | 绑定依赖和导出其他业务域确实用到的契约、工厂或组件。 |
| `infrastructure/`、`platform/` | 共享网络、缓存、日志和平台 Port/Codegen 适配。 |
| `shared/` | 共享基础 UI、主题、格式、通用状态和素材。 |
| `specs/`、`contracts/`、`mock/`、`android/` | 分别维护跨端传输签名、API 与协议、Native Mock 数据、Android 宿主与实现。 |

按下面三个问题决定改动范围：

1. **只是增加一个显示区域吗？** 先改域内 Screen 或新增组件，让 Route 从已有的快照传给它数据。UI 用 Props 模拟加载、空、错误和成功。
2. **有新的查询、写入或业务规则吗？** 明确 VM 的状态和动作，复用或加一个领域数据契约，在 DI 绑定实现。外部 DTO 的校验和投影放数据边界。跨域由公开接口连接，按规则复杂度决定是否引入 UseCase。
3. **涉及会话、设备、系统返回或持久化吗？** 先确定 Native 与 RN 各自拥有的事实，再定义命令、快照或事件。Native 已拥有的能力经 Port 注入，某个平台暂时不可用时给出可验证的页面状态。

练习页只新增纯 Screen，并复用既有 Route、VM、查询和详情，因而可以逐层学习。生产改动还需区分 **进程 Host、业务 Surface、会话 epoch、页面可见状态**。Android 保持一个 `ReactHost`，App 挂载时持有一个应用图，换会话隔离旧资源，页面隐藏时释放自身订阅。 [RN 目录规则](../src/AGENTS.md) · [RN 技术方案](design/前端RN技术方案.md) · [组合根](../src/app/CompositionRoot.ts) · [Android 宿主](../android/app/src/main/java/com/entrytask/shell/host/RootContentHostFragment.kt)

## 7. 和 Android 通信与联调

### 先识别通信方向

| 场景 | 穿过边界的数据 | EntryTask 中的位置 |
| --- | --- | --- |
| RN 请求 Android 做一次操作 | JS 调 TurboModule 方法，Kotlin 校验请求并通过 Promise 返回结构化结果。取消另传 `requestId`。 | `NativeNetwork.execute/cancel`、`NativeHost.command`。 |
| Android 通知 RN 状态变化 | Android 发事件，RN adapter 解码合法快照后更新 VM。 | `NativeHost.onHostEvent`，用 `tabId`、`revision`、`sessionEpoch` 判断变化。 |
| RN 启动或恢复时读取状态 | 读取 bootstrap / Session 快照，可补齐订阅前已发生的变化。 | `App`、`CompositionRoot`、`NativeGateway`。认证命令的 ACK 表示受理，登录结果由 Native 会话快照确认。 |

在新架构里，Hermes 执行 JS，Fabric 渲染 RN 组件，TurboModules 提供非 UI 的 Native 能力，Codegen 从 `specs/` 生成两端绑定。比如 `specs/NativeNetwork.ts` 声明传输签名，Android 的 `NetworkModule` 实现生成基类并由 `EntryTaskPackage` 注册，RN 在 `platform/native` 获取模块，网络层传入校验后的参数和取消信号。新增能力从现有 Port、Spec 到 Android/iOS 实现、注册和调用点逐一验收。 [RN Turbo Native Modules](https://reactnative.dev/docs/0.86/turbo-native-modules-introduction) · [NativeNetwork Spec](../specs/NativeNetwork.ts) · [Native 模块注册](../android/app/src/main/java/com/entrytask/bridge/EntryTaskPackage.kt) · [启动与登录源码详解](development/启动与登录全链路源码详解.md)

### 跟练 A：从 RN 分类点击到 Kotlin，再回到卡片

1. **准备同一台设备、同一个进程。** 用第 1 章的 CLI 命令启动 RN Debug 包，登录并打开练习页。Android Studio 打开 `android/`，选 **Attach Debugger to Android Process**，选择同设备上的 `com.entrytask`。在 Metro 按 `j` 打开 RN DevTools。如果两个断点同时暂停，先恢复当前暂停的那一端，再等待下一处断点。 [Android Studio 调试](https://developer.android.com/studio/debug) · [RN DevTools](https://reactnative.dev/docs/0.86/react-native-devtools)
2. **确认页面动作已经发出。** DevTools Sources 给 `WealthViewModel.selectCategory` 加断点，点击另一个分类，如「随心存」。看入参应为 `deposit`；若断点未命中，回 Components 看 `ChoiceRail` 的 `selected` 与 `onChange`。
3. **确认实际发出的请求。** 在 `TransportRouter.execute` 给调用 `this.transports[endpoint.transport].execute` 的位置下断点。继续执行，检查 `request.apiId` 是 `product.list`，`params` 中有 `scene: 'wealth'`、`category: 'deposit'` 和页码，记录 `context.requestId`。
4. **在 Kotlin 找同一请求。** Android Studio 给 `NetworkModule.execute` 读取 `apiId` 的位置下断点。放行 JS 后核对 Kotlin 局部变量 `id` 与上一步相同，`apiId` 也是 `product.list`。还可以在 `PrototypeMockInterceptor.intercept` 看匹配的端点。观察这些安全字段即可，避免输出账号、凭证、完整请求体和资产数据。 [Kotlin NetworkModule](../android/app/src/main/java/com/entrytask/bridge/NetworkModule.kt) · [Mock 拦截器](../android/demo_engine/src/main/java/com/entry/demo/PrototypeMockInterceptor.kt)
5. **验证回到界面。** 恢复两个调试器，在 `npm run logs:android` 或 Logcat 用同一个 `requestId` 对齐 RN 的 `request.started` / `request.completed` 和 Native 的 `EntryTask.Mock` 完成日志。看 Components 的 `products` 与卡片是否一起更新。断点会拉长耗时，观测超时和竞态时先去掉暂停断点，再按同一动作复现。

验证取消时可以快速切到另一个分类，并在 `NetworkModule.cancel` 观察旧 `requestId`。先用单消费者的初始请求做练习。共享查询和刷新场景按第 5 章单独判断。Native OkHttp 路径用 Kotlin 断点和 Native 日志确认，RN DevTools 的 Network 面板用于它能观测到的 JS 网络调用。 [NativeTransport](../src/infrastructure/network/transports/NativeTransport.ts) · [日志排障](development/troubleshooting.md)

### 跟练 B：从 Android 底栏回到 RN

1. 在 Kotlin 给 `DefaultShellRepository.selectTab`、`HostModule` 发 `emitOnHostEvent` 的位置下断点。在 JS 给 `ShellViewModel.accept` 下断点。
2. 从财富页点击「首页」。Native 写入新的 Tab 后发快照，`NativeGateway.observeShell` 把合法数据交给 VM。此时 `tabId` 应为 1，`revision` 推进，会话 epoch 保持原值。放行后在 RN 组件树看到首页。切回财富时，检查原分类是否恢复。
3. 若底栏已变但内容未变，按 **Repository 更新 → Host 发事件 → Gateway 解码 → VM 接受 revision/epoch → 页面渲染** 找第一个没有发生的步骤。登录或退出可沿同一事件路径观察会话代次和访问门禁。 [Shell Repository](../android/app/src/main/java/com/entrytask/shell/data/DefaultShellRepository.kt) · [HostModule](../android/app/src/main/java/com/entrytask/bridge/HostModule.kt) · [NativeGateway](../src/platform/native/NativeGateway.ts) · [Shell VM](../src/app/navigation/ShellViewModel.ts)

### 看到现象时从哪一层开始查

| 现象 | 最短验证路径 |
| --- | --- |
| TSX 保存后没变化，DevTools 找不到 App | 检查安装包的 RN 模式、设备、Metro 端口和连接。USB 调试使用默认端口时，可核对 `adb -s <serial> reverse --list`，需要时执行 `adb -s <serial> reverse tcp:8081 tcp:8081`。 |
| Android Studio 附加不到应用 | 用 `adb -s <serial> shell pidof com.entrytask` 确认正在运行，核对已装的是 Debug 包、设备一致、Kotlin 源码与 APK 对应。 |
| JS 点了按钮，Kotlin 未命中 | 查 VM 是否跳过同一分类、是否真的发起查询、transport 走哪条路，以及本地断点是否对应已装 APK。 |
| Kotlin 命中但显示加载失败 | 用 `requestId` 查鉴权、端点和 Mock 响应，再确认桥接信封、HTTP、业务码和 schema；改过 fixture 需要重装打入资源的包。 |
| 登录后显示原生能力不可用 | 用页面的 `flowId` 对齐 `EntryTask.Bridge` 日志，按错误码查模块注册、协议版本、APK assets。 |
| 点击或滚动卡顿 | DevTools 的 Performance/Profiler 看 JS 执行与 React 提交，Android Studio System Trace 看主线程和帧。用固定数据量和相同构建做前后对照。 |

## 8. 自测与交付

### 先用可控的页面状态验收

先在练习分支只改 `WealthRoute` 传给 Screen 的 Props，验证展示分支。临时替换 `products={products}` 可观察首载或失败：

```tsx
products={{ data: null, loading: true, error: null }}
```

```tsx
products={{ data: null, loading: false, error: '练习：产品加载失败' }}
```

空态可传 `data: {items: [], page: 1, pageSize: 3, total: 0, hasMore: false}`、`loading: false`、`error: null`。这一步验的是页面分支，固定失败 Props 会持续显示失败。验证真实重试前恢复 `products={products}`，用可控的 Fake 依赖测试请求失败后返回成功，已有 Jest 用例可作为样板。 [资源测试](../__tests__/infrastructure/state.test.ts) · [网络测试](../__tests__/infrastructure/network.test.ts)

### 再验证实际运行链路

- **功能。** 登录 → 财富页 → 点「随心存」或「信芯家族」 → 列表切换 → 下拉刷新 → 点产品 → 返回。对比切换前后状态，快速点两类后以最后一次选中的分类为准。
- **跨端。** 用一个 `requestId` 把 JS 日志和 Kotlin Mock 日志串起来；再从 Native 底栏切换验证一条 Host 事件。退出并重新登录，检查旧会话的页面和状态是否清除。
- **可用性。** 放大系统字体、开 TalkBack、使用长标题，检查选中提示、点击区域、返回焦点和滚动区域。共享页面需要在 iOS 对应 RN 模式验证系统差异。 [iOS 页面模式](development/ios-dashboard-modes.md)

从仓库根执行 RN 静态检查及相关行为测试：

```sh
npm run typecheck
npm run lint
npm run architecture:check
npm test -- --runInBand __tests__/infrastructure/state.test.ts __tests__/infrastructure/network.test.ts __tests__/infrastructure/dashboard.test.ts
```

| 变更 | 还要验证什么 |
| --- | --- |
| 改入口、Metro、Bridge 或原生依赖 | 编译 Android、CLI 重装并验证登录后 RN 主链路。入口/Metro 变更加 `npm run bundle:android`；Bridge 变更在 `android/` 运行 `./gradlew :app:generateCodegenArtifactsFromSchema :app:assembleDebug -PentrytaskUiMode=rn`。 |
| 改 schema、端点或资源 | 核对契约、生成校验器及 Mock，执行 `npm run contracts:check`。变更打包任务时用干净构建确认最终 APK 有 `assets/contracts/` 和 `assets/mock/`。 |
| 验证离线 RN 产物 | 在 `android/` 执行 `./gradlew :app:assembleRelease -PentrytaskUiMode=rn`，安装签名兼容的演示包，在 Metro 停止后验证 RN 页面。 |

提问题时记录 **设备和构建模式、操作步骤、期望与实际、最早失败点、对应的 requestId 或 flowId**。例如「RN Debug 模拟器上切到随心存，JS 参数为 deposit，Kotlin 收到同一 requestId，Mock 回包后 RN 报 schema 错误」，下一位开发者就能直接从响应校验断点开始。 [Android 验证说明](../android/README.md) · [项目排障](development/troubleshooting.md)

后续做性能优化时，先复用这套可复现的链路。Discord 的列表实践适合学习如何按工作负载定位瓶颈，Shopify 的 FlashList 与迁移复盘适合学习如何比较流畅度、内存与维护投入，Callstack 的分段测量适合区分启动、Bundle 和首屏数据。EntryTask 的 Native Mock 延迟单列，避免把随机延迟当成渲染或预热收益。 [Discord](https://discord.com/blog/supercharging-discord-mobile-our-journey-to-a-faster-app) · [Shopify FlashList v2](https://shopify.engineering/flashlist-v2) · [Shopify 迁移复盘](https://shopify.engineering/shop-app-migration) · [Callstack](https://oss.callstack.com/react-native-brownfield/docs/guides/performance-metrics) · [EntryTask 预热测量](development/rn-warmup-performance.md)
