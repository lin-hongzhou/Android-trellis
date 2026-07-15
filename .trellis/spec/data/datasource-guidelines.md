# DataSource Guidelines

> 数据源是 data 层最贴近外部系统的部分：网络（Retrofit）、数据库（Room）、本地存储（DataStore）。

---

## Retrofit（网络）

- Service 接口方法用 `suspend`，返回 DTO 或 `Response<DTO>`，不返回 domain model。
- DTO 用独立的 `@Serializable` / Gson 注解类，**只在 data 层可见**（放 `data` 模块的 `internal` 包或标 `internal`）。
- 统一的 `OkHttpClient`/`Retrofit` 实例通过 DI 提供（见 [di-guidelines](./di-guidelines.md)），不要每个 DataSource 各建一个。
- 网络异常在 DataSource 或 Repository 边界转换成 domain 错误，见 [Repository](./repository-guidelines.md)。

## Room（数据库）

- Entity 与 domain model 分离，Entity 只在 data 层。
- DAO 方法用 `suspend`（单次）或返回 `Flow<T>`（观察）。
- 迁移（migration）必须显式写，禁止 `fallbackToDestructiveMigration` 进生产（除非明确接受清库）。

## DataStore / 本地存储

- 用 `DataStore` 取代 `SharedPreferences`（新代码）；遗留 `SharedPreferences` 逐步迁移。
- key 集中管理，别散落字符串字面量。

---

## 硬规则

- ❌ DTO / Entity 泄漏到 domain / presentation
- ❌ 在 DataSource 里做业务判断（那是 domain 的事）
- ❌ 主线程访问数据库/网络（Room/Retrofit 的 `suspend` 已切线程，别再手动 `runBlocking`）

---

## 混合语言提醒

若某个 DataSource 是 Java 实现、要被 Kotlin 协程调用，参考 [kotlin-java-interop](../android/kotlin-java-interop.md) 的 Java↔suspend 桥接约定。
