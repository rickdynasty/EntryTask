# Android MVVM 原理与运行机制

本文结合 EntryTask 当前 Android 实现，解释 MVVM 的职责边界、状态为何可驱动界面、一次用户操作如何经过数据层再回到界面，以及生命周期、并发与失败如何影响这条链路。它描述的是当前代码，不把基础样例或未来规划写成已完整落地能力。

## 1. 从问题理解 MVVM

界面代码同时处理绘制、输入、网络和状态时，容易出现职责纠缠：旋转屏幕后请求重复、旧响应覆盖新页面、不同控件显示互相矛盾。MVVM 将这条链拆为：

```text
View（Compose / Activity） --用户动作--> ViewModel --领域接口--> Repository --> IO/数据源
       ^                         |                           |
       |---- 观察不可变 UI 状态 --|<------ 领域结果/错误 ------|
```

View 描述“当前状态应呈现什么”，并把点击、输入转成动作；ViewModel 将动作解释成业务流程并产生 UI 状态；Repository 隔离数据来源和协议细节。这样做的关键不是多几层类，而是让依赖朝向稳定契约、让界面成为状态的投影。

## 2. 为什么状态驱动界面可行

Compose 的渲染函数可看作 `UI = render(state)`。当状态变更，订阅者收到新快照，Compose 重组相关部分；View 不需要手工逐个控件同步。状态用不可变 data class 表达，更新通过 `copy` 生成新值，降低“加载标记已关但按钮仍禁用”这类分散变量不一致。

当前常用 `MutableStateFlow` 在 ViewModel 内部持有状态，外部暴露 `asStateFlow()` 得到只读视图。StateFlow 是热流，始终保存最新值且有初值；订阅者晚到也能立即取得当前快照。它按相等性抑制重复值，适合“此刻页面是什么状态”，但不适合表示每一次都必须处理的瞬时事件。

Compose 页面通过 `collectAsStateWithLifecycle()` 收集 Flow：生命周期低于 STARTED 时暂停 UI 收集，重新活跃后重新取得最新状态。它管理的是订阅，不会自动取消 ViewModel 中仍有意义的业务工作。

## 3. 当前实现分层

### lib_base 基础抽象

`android/lib_base/.../BaseContract.kt` 定义 `IUiState`、`IUiIntent`、`IUiEffect` 标记；`BaseViewModel` 提供只读 StateFlow、Effect Channel 和统一状态更新入口；`Result`、`networkBoundResource` 提供通用结果与本地流/网络同步的样例。

这些是可复用工具，不意味着所有业务 VM 都必须继承 BaseViewModel。当前认证和 Dashboard 直接使用 AndroidX ViewModel、StateFlow 与各自领域状态。`NetworkBoundResource` 也不是当前认证或 Dashboard 的数据通路；当前 Dashboard repository 通过 NativeApiClient 请求并映射领域模型，没有以 Room 缓存驱动页面。

### 业务契约与数据实现

认证 VM 依赖 `AuthRepository` 接口，`UserRepository` 实现该接口并调用 UserService、校验响应、提交 Native 内存会话。VM 不知道 Retrofit/Mock/Room 细节。Dashboard 的 `RootPageRepositorySet` 及各领域接口描述页面需要的数据，`RootPageRepositories` 负责请求和 JSON 到领域类型的转换。

依赖注入由组装点完成：`AuthGraph`、`ShellGraph` 与 Fragment/Activity 的 ViewModel factory 创建对象。ViewModel 不自行查找全局单例，也不持有 Activity、View 或 NavController。

## 4. 一次认证操作如何运行

以登录为例：

1. `AuthFormContent` 将输入和提交转为 `AuthUiIntent`，Route 将其交给页面自己的 `UserViewModel`。
2. VM 同步检查字段、忙碌/已认证状态，然后立即发布 `isLoading=true`。同步置忙很重要：两个快速点击发生在协程调度前，也只能受理一次。
3. VM 在 `viewModelScope` 启动 suspend 调用 `AuthRepository.login`。该作用域绑定 ViewModel，ViewModel 清理时任务会取消。
4. Repository 通过 `UserService` 请求并验证响应；成功时检查协程仍有效、响应含有效 token，再按会话 epoch 原子提交 Native 会话。凭证不会进入 `AuthUiState`。
5. 调用返回后 VM 再检查取消与请求版本，发布 `authenticated=true`；Route/宿主观察这一事实并执行导航或返回结果。
6. 失败映射为安全的用户提示，loading 在 finally 中清除。取消作为取消传播，不伪装成普通错误。

一次性副作用（如 Toast、导航）可以走 Effect；认证成功这种需要在重建或后台期间仍可观察的业务事实保留在 State。当前 Auth VM 将提示也放在 State 并由 `MessageShown` 清除，成功事实同样在 State 中。

## 5. Dashboard 的请求状态和旧结果隔离

每个页面 ViewModel 管理自身资源（数据、loading、错误），并由 `PageResource` 执行加载。页面进入活动状态时刷新；离开时停用并取消适用请求；切换分类会先清理旧结果再请求新分类。

取消不能单独保证安全：底层实现可能不及时响应取消。因此代码还结合页面活跃标记、会话 epoch、操作版本检查结果所有权。只有当前页面、当前会话、当前操作仍拥有结果时才允许写回。签到这种非幂等写操作在结果不确定时先查询权威状态确认，不盲目重放。

Native Shell 由 `MainViewModel` 投影 `ShellRepository` 的快照与认证启动阶段；ShellRepository 保存权威 Tab/depth/session 快照。Activity 负责平台启动和回调，Compose 底栏只显示状态并发送选择动作。Activity 重建后 ViewModelStore 保留 VM；进程重建所需的少量流程标记由 SavedStateHandle 保存。SavedStateHandle 不是数据库，也不存放凭证。

## 6. 协程、生命周期和故障语义

- `viewModelScope` 让页面/宿主工作有明确所有者；`CancellationException` 必须继续抛出，不能吞成业务失败。
- Flow 的收集生命周期与生产任务生命周期不同。UI 暂停收集时 StateFlow 保留最新快照；请求是否继续由 ViewModel/Repository 的策略决定。
- 版本号或 epoch 解决“取消后旧响应仍到达”的竞态；防重标记解决重复提交；Repository 负责数据协议和会话提交，ViewModel 负责 UI 可操作状态。
- 错误应按超时、网络、业务拒绝、解析/协议问题区分，再映射为安全提示。日志记录阶段、错误类型和关联号，不记录密码、Token 或完整响应。

## 7. 为什么这套拆分有效，以及边界

它有效是因为状态有单一写入口、View 只依赖展示契约、数据源通过 Repository 替换、异步任务有生命周期所有者，并且旧任务写回有版本约束。由此可以独立测试状态转移、Repository 映射和 UI 渲染，也能在不重写界面的情况下替换数据实现。

但 MVVM 不会自动保证线程安全、缓存正确、事务一致或一次性事件绝不丢失；这些需要具体协程、Flow、存储和协议设计。`Channel(BUFFERED)` 是基础封装的一种事件分发选择，接收方生命周期与消费时机仍需考虑。`networkBoundResource` 当前捕获 `Throwable` 的写法会包含协程取消等严重异常，不能当作成熟离线缓存范式直接推广；若投入业务使用，应传播取消、仅处理预期数据错误，并明确空缓存与错误状态。

## 8. 阅读代码建议

建议按以下顺序跟读：

1. `android/biz_user/src/main/java/com/entry/biz/user/ui/contract/AuthUiContract.kt`
2. `android/biz_user/src/main/java/com/entry/biz/user/viewmodel/UserViewModel.kt`
3. `android/biz_user/src/main/java/com/entry/biz/user/domain/AuthRepository.kt`
4. `android/biz_user/src/main/java/com/entry/biz/user/repository/UserRepository.kt`
5. `android/biz_dashboard/src/main/java/com/entry/biz/dashboard/presentation/pages/RootPageViewModels.kt` 与 `PageResources.kt`
6. `android/app/src/main/java/com/entrytask/shell/presentation/MainViewModel.kt`、`ShellRepository.kt`
7. `android/lib_base/src/main/java/com/entry/lib/base/mvvm/`

本说明聚焦当前 Android MVVM 原理，不代表 Android 全部模块或生产银行会话协议已完成验收。
