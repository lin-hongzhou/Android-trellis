# DI Guidelines (Hilt / Dagger)

> 依赖注入约定：Module 放哪、`@Binds` vs `@Provides`、Scope 怎么选。

---

## `@Binds` vs `@Provides`

- **接口绑定实现** → 用 `@Binds`（抽象方法，最省字节码）：
  ```kotlin
  @Module @InstallIn(SingletonComponent::class)
  abstract class RepositoryModule {
      @Binds
      abstract fun bindUserRepository(impl: UserRepositoryImpl): UserRepository
  }
  ```
- **需要构造逻辑**（第三方类、`Retrofit`、`Room.databaseBuilder`）→ 用 `@Provides`：
  ```kotlin
  @Module @InstallIn(SingletonComponent::class)
  object NetworkModule {
      @Provides @Singleton
      fun provideRetrofit(client: OkHttpClient): Retrofit = ...
  }
  ```

## Module 放哪

- 绑定 Repository 接口的 Module 放 `data` 模块。
- domain 层**不放** DI Module（保持纯净，见 [domain](../domain/index.md)）。
- feature 模块各自的 Module 放各自模块。

## Scope 约定

| Scope | 用于 |
|---|---|
| `@Singleton` | 全应用单例：Retrofit、Database、Repository（无状态时） |
| `@ViewModelScoped` | 跟随 ViewModel 生命周期的依赖 |
| `@ActivityRetainedScoped` | 跨配置变更存活、比 ViewModel 更早创建的依赖 |
| 无 scope | 每次注入新实例（默认） |

---

## 硬规则

- ❌ 到处 `@Singleton` 导致内存常驻（无状态类可不 scope）
- ❌ 在 `@Provides` 方法里泄漏 `Activity`/`Fragment` Context 到 `SingletonComponent`
- ❌ 用字段注入（`@Inject lateinit`）替代能用构造注入的地方——构造注入优先，可测试
- ❌ Java 类需要注入时忘记 `@Inject` 构造或对应 `@Provides`
