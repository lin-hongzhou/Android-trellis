# Data Layer Guidelines

> 适用范围：`data` 模块（Repository 实现、远程/本地数据源、DI 装配）。
> 架构定位：MVVM + Clean 分层中的最外层，负责把外部世界（网络、数据库、文件）转换成 domain 能消费的 model。

---

## 这层适用什么代码

- `Repository` 接口的**实现类**（接口本身定义在 `domain`）。
- 数据源：Retrofit service、Room DAO、DataStore、文件/缓存。
- DTO（网络/数据库的数据传输对象）及其到 domain model 的 mapper。
- 该模块的 DI Module（Hilt/Dagger）。

---

## Pre-Development Checklist

- [ ] 要实现的 Repository 接口是否已在 `domain` 定义？（先定义接口，再来 data 实现）
- [ ] DTO 是否只在 data 层内部可见，不会外泄给 domain / presentation？
- [ ] 网络/数据库错误是否转换成了 domain 的错误类型，而不是把 `IOException`/`HttpException` 直接抛给上层？
- [ ] 是否需要区分单一数据源（single source of truth）：remote 写入后是否更新 local？
- [ ] DI 绑定（接口 → 实现）放在了正确的 Module 和 Scope？

---

## Quality Check

- [ ] `./gradlew :data:testDebugUnitTest` 通过
- [ ] `./gradlew ktlintCheck detekt lint` 通过
- [ ] domain / presentation 代码里搜不到任何 DTO 类型的引用
- [ ] Repository 实现返回的是 domain model / `Result`，不是 DTO 或 Response

---

## 详细规则

| 文件 | 内容 |
|---|---|
| [Repository Guidelines](./repository-guidelines.md) | Repository 实现、数据源协调、DTO→model 映射、缓存策略 |
| [DataSource Guidelines](./datasource-guidelines.md) | Retrofit/Room 约定、错误转换、DTO 可见性 |
| [DI Guidelines](./di-guidelines.md) | Hilt/Dagger Module、`@Binds`/`@Provides`、Scope 约定 |

---

**语言**：文档用中文，代码/标识符用英文。
