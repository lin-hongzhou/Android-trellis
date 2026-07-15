# Repository Guidelines

> Repository 是 data 层的门面：对上实现 domain 接口，对下协调多个数据源。

---

## 核心规则

1. **实现 domain 定义的接口**。接口在 `domain`，实现类（`XxxRepositoryImpl`）在 `data`。上层只依赖接口。
2. **DTO → domain model 的映射在 Repository（或其调用的 mapper）完成**。Repository 返回的一律是 domain model，绝不外泄 DTO / Retrofit `Response` / Room entity。
3. **错误转换在此收口**。把 `HttpException` / `IOException` / SQL 异常翻译成 domain 错误类型（sealed class 或领域 `Result`），上层不感知具体技术异常。
4. **单一数据源（SSOT）**。需要缓存时，约定"网络成功后写 local，UI 观察 local"，避免两份状态打架。

---

## 推荐形态

```kotlin
class UserRepositoryImpl @Inject constructor(
    private val remote: UserRemoteDataSource,
    private val local: UserLocalDataSource,
    private val mapper: UserMapper,
) : UserRepository {                       // 接口来自 domain

    override suspend fun getUser(id: String): Result<User> = runCatching {
        val dto = remote.fetchUser(id)     // DTO 只在这层出现
        local.save(mapper.toEntity(dto))   // SSOT：写本地
        mapper.toDomain(dto)               // 返回 domain model
    }.recoverErrorToDomain()               // 技术异常 → domain 错误
}
```

---

## 禁止

- ❌ Repository 返回 DTO / `Response<T>` / Room entity
- ❌ 把 `HttpException` 原样抛给 ViewModel
- ❌ 在 Repository 里持有 Android `Context`/`View`（如需 Context，注入 `@ApplicationContext`）
- ❌ 在 Repository 里写 UI 逻辑或线程切换硬编码（Dispatcher 通过注入传入，见 [concurrency](../android/concurrency.md)）

---

## 常见坑

- 缓存与网络不一致：明确谁是 SSOT，读永远走同一个源。
- 映射散落各处：统一放 mapper，别在多个方法里重复写 `dto.toDomain()` 的字段拷贝。
