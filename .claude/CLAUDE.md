# 屿音电商 Android 端设计开发规范

> 本文件从主仓 `Yuyin-E-commerce-platform-fe` 的跨端规范中继承，与 `wushiboW/yuyin-web` / `wushiboW/yuyin-miniprogram` / `wushiboW/yuyin-ios` 共享「一-七章」核心设计原则；八-十二章为 Android 原生专属。所有 C 端业务对齐主仓 `Yuyin-E-commerce-platform-fe` 协调门户。

---

基于梵几、之禾、木墨、ZENS、Prada、Machine-A 等高端品牌官网的深度分析，结合屿音电商最新的「C 端统一前台 + B 端独立中台」架构，定制的 Android 端专属设计规范，用于指导 Android 应用的页面设计与开发。

## 一、核心设计原则

### 1.1 品牌优先，调性一致
所有分析的中高端品牌都将品牌调性放在首位，应用设计完全服务于品牌表达，而非单纯的交易工具：
- **色彩系统**：严格遵循品牌 VI 体系，主色调控制在 3-5 种以内，避免繁杂色彩干扰品牌认知。Android 通过 `colors.xml` 集中托管，自动适配 Light/Dark Mode（`values-night/`）。
- **字体系统**：优先使用品牌定制字体（自托管 Noto Serif SC / Noto Sans SC），奢侈品品牌常用 Didot、Bodoni 等衬线字体传递高级感，家居品牌常用简洁无衬线字体传递自然亲和感。
- **视觉延伸**：将品牌符号延伸到界面设计中，如梵几从竹椅椅背提取平行四边形作为辅助图形，通过重复排列形成视觉韵律，强化品牌记忆点。

### 1.2 极简克制，留白为王
高端品牌普遍采用极简设计哲学，通过大量留白突出核心内容，避免信息过载：
- **去营销化**：首页不强制展示所有商品和促销信息，分模块呈现品牌故事、产品系列、生活方式内容，没有喧嚣的折扣弹窗。
- **呼吸感布局**：采用 8dp 网格系统，模块之间保留充足间距（Material 最小安全区 16dp，模块间距 ≥ 24dp），让界面有自然的呼吸感。
- **少即是多**：去除不必要的装饰元素，只保留核心功能和内容，遵守 Material Design 3「Expressive」「Personal」「Inclusive」原则。

### 1.3 视觉层级，信息有序
通过清晰的视觉层级引导用户浏览路径，让用户自然获取信息：
- **优先级区分**：通过 Compose 的 MaterialTheme Typography（`displayLarge` / `headlineMedium` / `bodyLarge` / `labelSmall`）明确信息优先级。首页遵循统一的信息排序：顶部品牌标识 + 高频操作（搜索、购物车），中部品牌 Banner > 分类导航 > 精选商品 > 品牌内容。
- **模块化拆分**：将内容拆分为独立的 Composable / Module，每个模块聚焦一个主题，清晰区分不同业务板块。

### 1.4 移动优先，原生体验
Android 端专注移动场景（手机主力，平板适配次之），不需考虑桌面端：
- **小屏优先**：先设计 360dp 宽度布局，再向大屏（600dp / 840dp）扩展。
- **自适应调整**：使用 Compose `WindowSizeClass` 适配折叠屏、平板等多形态设备。
- **系统特性优先**：使用 Android 14+ / Material 3 / Compose 原生 API（`PullToRefreshBox`、`SearchBar`、`Scaffold`、Material You 动态取色）。

### 1.5 全流程无缝体验
基于 C 端统一后台架构，用户从浏览商品、加购、下单、支付到查看订单、管理账户的全流程，都在同一个应用内无缝完成，无跨应用跳转、加载延迟。

---

## 二、页面布局规范

### 2.1 导航栏设计
- **Scaffold + TopAppBar / NavigationBar**：遵循 Material Design 3，TopAppBar 标题使用大标题模式在首页与品类页，详情页使用 Medium TopAppBar。
- **精简导航层级**：避免过深 push 栈，最多 3 次跳转即可到达目标页面，必要时使用 NavigationBar 顶级导航分流。
- **底部 NavigationBar**：保留首页、分类、购物车、我的 4 个核心项，图标 + 文字组合，激活态使用品牌金砂色 `#C9A962`。
- **系统返回手势**：保留 Android 系统返回手势与底部导航 Back 三按钮（API 30+），不要屏蔽。

### 2.2 首页布局
- **首屏沉浸式 Banner**：使用 `HorizontalPager` + `BoxWithConstraints` 全屏展示品牌视频 / 图片，传递品牌调性。
- **模块式流式布局**：`LazyColumn` 按品牌 Banner > 核心系列 > 精选商品 > 品牌故事顺序渲染，配合 `PullToRefreshBox` 下拉刷新。
- **差异化内容侧重**：家居品牌侧重生活方式内容（视频栏目 / 场景图），时尚品牌侧重新品系列（Lookbook），统一遵循屿音品牌调性。

### 2.3 商品列表页
- **响应式网格布局**：使用 Compose `LazyVerticalStaggeredGrid`，手机 2 列、平板 4-6 列，`GridCells.Adaptive(minSize = 160.dp)` 保证视觉整齐。
- **极简商品卡片**：只展示高清主图、商品名称、价格，避免多余信息。`Card` + `combinedClickable` 显示快速操作（加入购物车、查看详情）。
- **精简筛选功能**：顶部筛选按钮唤起 `ModalBottomSheet`，按品类、价格、颜色核心维度筛选，避免过多条件。

### 2.4 商品详情页
- **大图优先展示**：顶部全屏 `HorizontalPager` 轮播，支持双指放大（`Modifier.transformable`）、双击放大，最少 3-5 张主图 + 细节图。
- **信息分层展示**：`Column(verticalArrangement = Arrangement.spacedBy(12.dp))` 从上到下遵循：商品名称（headlineMedium）> 价格（tertiary 金砂色）> 规格选择（Chips）> 数量选择 > 加入购物车按钮 > 商品详情 > 品牌故事。
- **底部固定 CTA**：加入购物车按钮使用 `Scaffold` 的 `bottomBar` 固定底部，避免顶部操作盲区。
- **克制的营销干扰**：避免促销弹窗、关联推荐堆砌，参考 Prada 详情页只展示核心信息。

---

## 三、交互设计规范

### 3.1 微交互与动效
- **Compose 动画优先**：使用 `animate*AsState` / `AnimatedContent` / `Crossfade` 而非 View 手动动画，性能与手感更优。
- **滚动渐显效果**：`LazyColumn` + `Modifier.graphicsLayer` + `alpha` 实现内容随滚动渐显，提升层次感。
- **触觉反馈**：关键操作（加入购物车、支付成功）使用 `LocalHapticFeedback.current.performHapticFeedback(HapticFeedbackType.LongPress)`，增强操作质感。
- **避免冗余动效**：避免过度 Shared Element Transition / Lottie 滥用，遵循 Material 3 动效原则克制使用。

### 3.2 加载状态设计
- **骨架屏占位**：使用 Compose Shimmer 库或自定义 `Modifier.drawWithCache` 实现 `SkeletonView`，内容加载时显示占位骨架。
- **懒加载机制**：Compose `LazyColumn` / `LazyVerticalGrid` 自动按需组合，配合 Coil 图片异步加载。
- **下拉刷新**：`PullToRefreshBox`，品牌定制 Lottie / 自绘 `CircularProgressIndicator`。
- **操作反馈**：按钮点击后立即显示加载态（`CircularProgressIndicator` + `Button` 文字变更），避免用户重复点击。

### 3.3 表单交互设计
- **精简表单字段**：注册、结算表单只收集必要信息，支持游客购买。
- **实时输入验证**：`OutlinedTextField` + `onValueChange` 实时校验格式，错误提示使用 `supportingText` + `isError = true`。
- **自动填充支持**：使用 `AutofillType` API（API 26+）让系统自动填充（手机号 / 邮箱 / 收货地址 / 支付信息）。
- **键盘适配**：`Modifier.imePadding()` + `Modifier.navigationBarsPadding()` 自动规避键盘遮挡。

---

## 四、开发规范

### 4.1 组件化开发
- **Composable 原子化拆分**：每个 Composable 只负责一个职责（Button / InputField / ProductCard / NavBar），优先使用 `@Composable` 函数。
- **Modifier 复用**：通用样式封装为 Modifier Extension（`Modifier.brandPrimaryButtonStyle()`、`Modifier.yuyinCardStyle()`），保证一致性。
- **统一 Design System**：建立 `yuyin-design-system` Gradle Module，包含 Color / Typography / Spacing / Component 一站式引用。

### 4.2 代码规范
- **Kotlin 风格**：启用 ktlint，规则集参照 Android Kotlin Style Guide + Jetpack Compose 最佳实践。
- **命名规范**：`@Composable fun YuyinHomeScreen()`、`@HiltViewModel class HomeViewModel`、sealed interface `HomeUiState`，避免缩写（除通用 Id / URL）。
- **注释与文档**：关键业务逻辑、Composable API 添加 KDoc 文档注释，复杂 Composable 用 `// region` 分段。
- **Compose Preview**：每个 Composable 至少 1 个 `@Preview`，覆盖 Light / Dark Mode、动态字体、空数据、错误态。

### 4.3 性能优化规范
性能是电商应用的生命线，直接影响用户留存：

**图片优化**
- 使用 WebP / AVIF 高效图片格式，体积比 PNG 减少 50% 以上
- `@drawable-*dpi` 响应式图片，针对不同设备加载不同分辨率
- 图片懒加载：Coil 的 `AsyncImage`，自动按需加载与内存缓存

**代码优化**
- R8 / ProGuard 代码压缩 + 资源缩减
- 模块化：业务模块拆分为 Gradle Module（`:feature:home`、`:feature:cart`），按需加载
- Baseline Profile：使用 Macrobenchmark + Baseline Profile 优化冷启动

**资源加载优化**
- CDN 分发静态资源（阿里云 OSS / 腾讯云 COS），降低网络延迟
- OkHttp `Cache` 配置合理缓存策略，图片内存 + 磁盘双缓存（Coil）
- 预加载关键资源：首页 banner、底部导航图标预热缓存

**首屏优化**
- 首屏可交互时间控制在 1.5 秒以内（Pixel 6 基准）
- 启动屏使用 Splash Screen API（Android 12+），启动后立即显示缓存数据，再异步刷新
- Room 预热数据库连接，避免冷启动阻塞

### 4.4 设备与系统适配规范
- **minSdk / targetSdk**：minSdk 26（Android 8.0+，覆盖 95%+ 活跃用户），targetSdk 35（Android 15）
- **设备断点**：`WindowWidthSizeClass.Compact` (360-599dp) / `Medium` (600-839dp) / `Expanded` (840dp+)
- **Dynamic Type**：所有文本使用 `MaterialTheme.typography`，支持用户在系统设置中放大字体
- **Dark Mode**：所有颜色定义在 `values-night/colors.xml`，自动响应 Light/Dark
- **国际化**：使用 `res/values-<locale>/strings.xml`，支持简体中文、繁体中文、英文三种语言
- **RTL 支持**：镜像布局适配阿拉伯语 / 希伯来语（暂未启用，预留）

---

## 五、电商特有功能规范

### 5.1 商品展示规范
- **高清原创素材**：使用 WebP / AVIF 高清原创图片和视频，避免压缩过度的素材，高端品牌尤其注重质感与调性。
- **场景化展示**：不仅展示商品本身，还要展示使用场景，让用户感知产品带来的生活方式。
- **工艺细节传递**：展示材质、工艺细节（3D 旋转模型 + 视频），突出品质，传递品牌匠心。

### 5.2 购物车与结算规范
- **迷你购物车**：底部 NavigationBar 购物车 icon 显示角标数字（`Badge`）。
- **简化结算流程**：控制在 3 步以内（地址 → 支付方式 → 确认订单），支持游客购买，无需强制注册。
- **Google Pay 优先**：所有支付场景优先 `WalletPaymentsClient`，降低支付门槛。
- **透明价格体系**：价格展示清晰透明，包含运费、税费等所有费用，无隐藏费用。

### 5.3 搜索与筛选规范
- **智能搜索**：使用 `SearchBar` 接入原生搜索栏，支持模糊搜索、拼音首字母搜索。
- **精简筛选维度**：仅品类、价格、颜色三个核心维度，避免过多条件。
- **友好的空结果反馈**：搜索无结果时给出友好提示，推荐热门商品或输入修正建议。

### 5.4 品牌内容营销规范
- **内容化电商**：融入品牌故事、栏目、视频等内容，使用 Compose VideoPlayer 嵌入品牌视频，传递品牌理念。
- **社交分享**：集成系统分享面板（`Intent.ACTION_SEND`），支持小红书、微信、Instagram，引导关注品牌账号。
- **线上线下融合**：展示线下门店信息，使用 Google Maps（`maps-compose`）标记 + 导航。

---

## 六、可访问性与兼容性

### 6.1 可访问性规范
- **TalkBack**：所有交互元素添加 `contentDescription`，装饰性图片设 `contentDescription = null`。
- **Dynamic Type**：支持用户在系统设置中放大字体，使用 `MaterialTheme.typography` 相对字号。
- **Reduce Motion**：遵守系统「移除动画」设置，使用 `Settings.Global.ANIMATOR_DURATION_SCALE` 检测关闭非必要动画。
- **颜色对比度**：文字与背景对比度符合 WCAG 2.1 AA 标准（4.5:1），大字体 3:1。
- **Smart Invert / Dark Mode**：所有颜色定义在 `values-night/` 中，自动响应。

### 6.2 兼容性规范
- **Android 版本**：minSdk 26 兼容，targetSdk 35 启用新 API（Splash Screen、PredicateBar、Material You）
- **设备兼容**：Pixel 4a 等小屏设备不溢出；平板（sw600dp）分栏自适应；折叠屏（Galaxy Fold）适配分屏
- **弱网兼容**：OkHttp `retryOnConnectionFailure = true`，关键页面增加离线缓存（Room + DataStore）
- **厂商兼容**：测试华为 EMUI / 小米 MIUI / OPPO ColorOS / 三星 One UI 主流厂商定制系统

---

## 七、品牌定位的设计差异参考

根据你的品牌定位，可以调整设计的侧重点，参考这些品牌的差异：
- **高端家居品牌**（梵几、木墨、ZENS）：侧重东方美学、自然质感，突出生活方式和品牌故事，设计更温润、克制，注重内容的叙事性。
- **高端时尚品牌**（之禾、Prada）：侧重极简轻奢、视觉冲击，突出品牌调性和产品质感，设计更简洁、高级，注重视觉的沉浸感。
- **潮流买手店**（Machine-A）：侧重潮流活力、商品效率，突出品牌集合和促销信息，设计更灵活、直接，注重交易的转化率。

---

## 八、Android 端架构规范

### 8.1 Clean Architecture 分层

```
Presentation Layer       # Compose Screens + ViewModels (StateFlow)
         ↓
Domain Layer             # Use Cases + Entities + Repository Interfaces (纯 Kotlin)
         ↓
Data Layer               # Repository Impls + Network (Retrofit) + Local (Room)
         ↓
Foundation Layer         # yuyin-design-system + yuyin-network + yuyin-storage
```

**关键约束**：
- 上层依赖下层（Dependency Inversion），Domain 不依赖 Android / Compose
- Use Case 单方法（`operator fun invoke()`），一次只做一件事
- Repository Interface 定义在 Domain，实现在 Data，便于 Mock 单测

### 8.2 MVVM + StateFlow

```kotlin
sealed interface HomeUiState {
    data object Loading : HomeUiState
    data class Success(val products: List<Product>) : HomeUiState
    data class Error(val error: AppError) : HomeUiState
}

@HiltViewModel
class HomeViewModel @Inject constructor(
    private val fetchProductsUseCase: FetchProductsUseCase
) : ViewModel() {
    private val _uiState = MutableStateFlow<HomeUiState>(HomeUiState.Loading)
    val uiState: StateFlow<HomeUiState> = _uiState.asStateFlow()

    init { load() }

    fun load() {
        viewModelScope.launch {
            _uiState.value = HomeUiState.Loading
            fetchProductsUseCase()
                .onSuccess { _uiState.value = HomeUiState.Success(it) }
                .onFailure { _uiState.value = HomeUiState.Error(it as? AppError ?: AppError.Unknown) }
        }
    }
}
```

**Compose 端消费**：

```kotlin
@Composable
fun HomeScreen(viewModel: HomeViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    Scaffold(
        topBar = { YuyinTopAppBar(title = "屿音") },
        bottomBar = { YuyinNavigationBar() }
    ) { padding ->
        when (val state = uiState) {
            is HomeUiState.Loading -> YuyinLoadingIndicator()
            is HomeUiState.Success -> ProductGrid(products = state.products, modifier = Modifier.padding(padding))
            is HomeUiState.Error -> YuyinErrorView(error = state.error)
        }
    }
}
```

### 8.3 依赖注入（Hilt）

使用 Hilt 配合 KSP，避免全局单例 Service Locator：

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object DataModule {
    @Provides @Singleton
    fun provideYuyinNetworkClient(): YuyinNetworkClient =
        YuyinNetworkClient(baseUrl = "https://api.yuyin.com")

    @Provides @Singleton
    fun provideProductRepository(client: YuyinNetworkClient): ProductRepository =
        ProductRepositoryImpl(client = client)
}

@Module
@InstallIn(ViewModelComponent::class)
object UseCaseModule {
    @Provides
    fun provideFetchProductsUseCase(repo: ProductRepository): FetchProductsUseCase =
        FetchProductsUseCase(repo)
}
```

### 8.4 路由（Navigation Compose）

使用 Navigation Compose 2.7+ 的 Type-safe Routes（基于 Kotlin Serialization）：

```kotlin
@Serializable
data object HomeRoute

@Serializable
data class ProductDetailRoute(val id: String)

@Serializable
data class CategoryListRoute(val slug: String)

@Composable
fun YuyinNavHost(navController: NavHostController) {
    NavHost(navController = navController, startDestination = HomeRoute) {
        composable<HomeRoute> {
            HomeScreen(
                onProductClick = { id -> navController.navigate(ProductDetailRoute(id)) },
                onCategoryClick = { slug -> navController.navigate(CategoryListRoute(slug)) }
            )
        }
        composable<ProductDetailRoute> {
            ProductDetailScreen(onBack = { navController.popBackStack() })
        }
        composable<CategoryListRoute> {
            CategoryListScreen(onBack = { navController.popBackStack() })
        }
    }
}
```

---

## 九、Android 端技术栈

| 分类 | 技术 |
|------|------|
| 语言 | Kotlin 1.9+（K2 编译器） |
| UI 框架 | Jetpack Compose（BOM 2024.09+） + Material 3 |
| 架构 | Clean Architecture + MVVM + UDF (Unidirectional Data Flow) |
| 状态 | StateFlow + Compose `collectAsStateWithLifecycle` |
| 网络 | Retrofit 2 + OkHttp + kotlinx.serialization |
| 图片 | Coil 2+ |
| 缓存 | Room + DataStore Preferences |
| 依赖管理 | Gradle Version Catalog（`libs.versions.toml`） |
| 依赖注入 | Hilt |
| 异步 | Kotlin Coroutines + Flow |
| 测试 | JUnit5 + MockK + Turbine + Compose UI Test |
| 持续集成 | GitHub Actions + Gradle |

**关键依赖**：
- Jetpack Compose BOM + Material 3
- Hilt（依赖注入）
- Retrofit + OkHttp（网络层）
- Coil（图片加载）
- Room（本地缓存）
- Navigation Compose（路由）
- Lottie Compose（品牌动画）

---

## 十、项目结构

```
yuyin-android/
├── app/                         # Application Module
│   ├── src/main/
│   │   ├── java/com/yuyin/
│   │   │   ├── YuyinApplication.kt          # @HiltAndroidApp
│   │   │   ├── MainActivity.kt              # @AndroidEntryPoint
│   │   │   └── di/                          # Hilt Module
│   │   ├── res/                             # 资源文件
│   │   │   ├── values/colors.xml
│   │   │   ├── values-night/colors.xml
│   │   │   ├── drawable/                    # 图片资源
│   │   │   ├── font/                        # 自托管字体
│   │   │   └── values-zh/strings.xml
│   │   └── AndroidManifest.xml
│   └── build.gradle.kts
├── core/
│   ├── yuyin-design-system/    # 设计系统 Module
│   │   ├── theme/
│   │   │   ├── Color.kt
│   │   │   ├── Type.kt
│   │   │   ├── Shape.kt
│   │   │   └── Spacing.kt
│   │   └── components/
│   ├── yuyin-network/          # 网络层 Module
│   │   ├── YuyinNetworkClient.kt
│   │   ├── interceptor/
│   │   └── api/
│   ├── yuyin-storage/          # 持久化层 Module
│   │   ├── database/
│   │   ├── datastore/
│   │   └── preference/
│   └── yuyin-common/           # 公共工具 Module
├── feature/                    # 业务模块
│   ├── home/
│   │   ├── presentation/
│   │   │   ├── screen/HomeScreen.kt
│   │   │   └── viewmodel/HomeViewModel.kt
│   │   ├── domain/
│   │   │   ├── model/Product.kt
│   │   │   ├── repository/ProductRepository.kt
│   │   │   └── usecase/FetchProductsUseCase.kt
│   │   └── data/
│   │       ├── repository/ProductRepositoryImpl.kt
│   │       └── source/ProductRemoteDataSource.kt
│   ├── product/
│   ├── cart/
│   ├── order/
│   ├── payment/
│   ├── user/
│   └── marketing/
├── gradle/
│   └── libs.versions.toml      # Gradle Version Catalog
├── benchmark/                  # Macrobenchmark
├── tests/
│   ├── unit/                   # 单元测试
│   └── androidTest/            # 仪器化测试
├── CLAUDE.md                   # 本文件
├── README.md
├── build.gradle.kts
└── settings.gradle.kts
```

---

## 十一、Git 与发布规范

- **主分支**：`main`（受保护）
- **特性分支**：`feature/<模块>-<描述>`，例：`feature/cart-google-pay`
- **修复分支**：`fix/<描述>`，例：`fix/login-keyboard-obstruction`
- **提交信息**：遵循 Conventional Commits（`feat:`、`fix:`、`docs:`、`refactor:`、`chore:`）
- **发版**：使用 GitHub Releases，tag 格式 `vX.Y.Z`（语义化版本），构建 APK / AAB
- **CI/CD**：GitHub Actions + Gradle Play Publisher，自动化 Firebase App Distribution + Play Console 上传
- **Code Review**：所有 PR 必须通过至少 1 位 reviewer + CI 全绿后才可合并
- **ktlint / detekt**：CI 中强制检查，违规不可合并

---

## 十二、跨端协调

| 端 | 仓库 | 适用本规范章节 |
|---|---|---|
| 🖥 Web 端 | `wushiboW/yuyin-web` | 一-七章 + 跨端 API 契约 |
| 💬 微信小程序 | `wushiboW/yuyin-miniprogram` | 一-七章 + 9.2 |
| 📱 iOS 端 | `wushiboW/yuyin-ios` | 一-七章 + 8-12（iOS 专属） |
| 📱 **Android 端** | `wushiboW/yuyin-android` | **一-十二章（本文件）** |
| 🏛 主仓 | `wushiboW/Yuyin-E-commerce-platform-fe` | 跨端协调、设计令牌共享 |

**主仓保留的跨端资产**：
- 完整设计开发规范（总纲）
- 共享设计令牌（颜色 / 字体 / 间距 / 圆角）
- 后端 API 契约（OpenAPI/Proto）
- 跨端协调说明（README）

**API 契约一致性**：iOS / Android / 小程序 / Web 调用同一套后端 API，请求与响应字段必须与 OpenAPI 一致，字段命名使用 camelCase（Kotlin 原生）/ snake_case（后端）转换在 Repository 层处理。

**设计令牌一致性**：颜色 (`#1A1918` 墨黑 / `#FAFAF9` 月白 / `#C9A962` 金砂 / `#4A7C59` 竹青 / `#8B7355` 楮色)、字体（Noto Serif SC / Noto Sans SC）、间距（8dp 网格）必须与 Web 端完全一致。

---

> 屿音电商 — 高奢极简 · 东方哲学
> *传承东方美学,融合现代设计,为忙碌造从容,雅致的生活空间。*
