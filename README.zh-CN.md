# PRAXO-CORE Scala 示例镜像（中文）

[English README](README.md)

本仓库是 `Scala` 在 [Java Core](https://github.com/axisvela/praxo-core-java) 之上的教程、示例和参考应用镜像，不是独立 Core 实现，也没有独立软件包。

## 概览

| 项目 | 值 |
| --- | --- |
| 类型 | Sample (JVM)（仅示例；无独立 Core） |
| 宿主框架实现 | [Java Core](https://github.com/axisvela/praxo-core-java) |
| 宿主包 | `com.axisvela:praxo-core` |
| 宿主安装/使用 | `Maven: com.axisvela:praxo-core` |
| 宿主 Gradle | `implementation("com.axisvela:praxo-core:0.20.0")` |
| 宿主文档 | [中文](https://axisvela.github.io/praxo-core/zh-CN/languages/java/) / [English](https://axisvela.github.io/praxo-core/languages/java/) |
| 示例源码标签 | [`scala/v0.11.0`](https://github.com/axisvela/praxo-core/tree/scala/v0.11.0) |
| 当前示例版本 | `0.11.0` |
| 契约 | `SPEC_VERSION` `0.4.0` |
| 注册表发布 | 未发布（仅示例） |
| 许可证 | MIT |

## 快速开始

请先安装或检出 [Java Core](https://github.com/axisvela/praxo-core-java)：

- 宿主包：`com.axisvela:praxo-core`
- 宿主安装/使用：`Maven: com.axisvela:praxo-core`
- 宿主仓库：https://github.com/axisvela/praxo-core-java
- 宿主文档：[中文](https://axisvela.github.io/praxo-core/zh-CN/languages/java/) / [English](https://axisvela.github.io/praxo-core/languages/java/)
- Host Gradle (Kotlin DSL): `implementation("com.axisvela:praxo-core:0.20.0")`
- Host Gradle (Groovy DSL): `implementation 'com.axisvela:praxo-core:0.20.0'`
- Host built source release JAR before Maven Central publication: [`praxo-core-0.28.0.jar`](https://github.com/axisvela/praxo-core/releases/tag/java/v0.28.0) (`implementation(files("libs/praxo-core-0.28.0.jar"))`)

示例说明见 [`language/scala/README.md`](language/scala/README.md) 与 [`language/scala/examples/README.md`](language/scala/examples/README.md)。示例命令使用 monorepo 路径；在独立示例镜像中请按宿主 Core 的文档调整导入或 classpath。

## 示例

- [示例目录](language/scala/examples)
- [宿主 Core 示例](https://github.com/axisvela/praxo-core-java/tree/main/language/java/examples)
- [教程计划（中文）](https://axisvela.github.io/praxo-core/zh-CN/getting-started/tutorial-plan/)
- [100 个候选 Agent 场景（中文）](https://axisvela.github.io/praxo-core/zh-CN/getting-started/agent-scenarios/)
- [教程目录（中文）](https://axisvela.github.io/praxo-core/zh-CN/getting-started/tutorial-catalog/)

## 边界与限制

Scala 是 Java Core 的示例用法，不是独立 Core 实现或独立软件包。Policy、工具范围、审批和执行控制继承自宿主 Core。参考应用源码不等于端到端应用验收；PRAXO-CORE 不是托管模型、工作流引擎、身份提供商或安全控制器，不能据此推断 exactly-once、完整隔离、生产安全认证或物理安全。

## 社区与链接

- X: <https://x.com/axisvela>
- 微博: <https://weibo.com/u/1936025761>
- LinkedIn: <https://www.linkedin.com/company/axisvela/>
- Facebook: <https://www.facebook.com/profile.php?id=61596905732406>
- YouTube: <https://www.youtube.com/@axisvela>
- Discord: <https://discord.com/channels/1575163993767809064/1575164343148875977>
- GitHub Discussions: <https://github.com/axisvela/praxo-core/discussions>
- GitHub Issues: <https://github.com/axisvela/praxo-core/issues>
- 文档: <https://axisvela.github.io/praxo-core/>
- 中文文档: <https://axisvela.github.io/praxo-core/zh-CN/>
- Architect: <https://axisvela.architect.pub>

## 仓库布局

- `language/scala/README.md`：示例概览和宿主边界
- `language/scala/examples/`：可运行示例
- `language/scala/application/`：参考应用
- `LICENSE`：MIT 许可证
- 宿主 Core 源码仅通过链接引用，不在此仓库内复制

## 规范源码与镜像说明

- 规范源码：https://github.com/axisvela/praxo-core/tree/main/language/scala
- 宿主框架实现：https://github.com/axisvela/praxo-core-java
- 镜像仓库：https://github.com/axisvela/praxo-core-scala
- 发布索引：https://axisvela.github.io/praxo-core/languages/registry-status/

本仓库是规范 Scala 教程、示例和参考应用的仅示例发现镜像。monorepo 仍是真源；宿主 Core 源码保留在其独立仓库。本仓库 `main` 跟踪当前源码而非发布快照，源码标签指向规范 monorepo，同步分支不会发布镜像标签或注册表包。

MIT 许可证。
