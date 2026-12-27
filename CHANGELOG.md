## 1.0.4
* 优化 Android 构建迁移到 built-in Kotlin 兼容的 Gradle 配置，移除独立 KGP 声明与 `kotlinOptions`，改用顶层 `kotlin { compilerOptions }`（要求 Flutter 3.44+），兼容 AGP 9 的 built-in Kotlin 与 Flutter 旧版 legacy 模式

* Optimized Migrated the Android build to the built-in Kotlin compatible Gradle config. The standalone KGP declaration and `kotlinOptions` are removed in favor of a top-level `kotlin { compilerOptions }` block (requires Flutter 3.44+), staying compatible with both AGP 9 built-in Kotlin and Flutter's legacy mode.

## 1.0.3
* 优化 当复制文件失败时返回错误信息

* Optimized When copying files fails, an error message is returned

## 1.0.2
* 优化 文件路径获取
* 优化 文件读取

* Optimized file path retrieval
* Optimized file reading

---
## 1.0.1
* 修复 从 URI 获取的文件路径为 URI path 的问题

* Fix get file path from uri

---
## 1.0.1
* 支持 从 URI 中获取文件信息，如路径、大小、文件名
* 支持 通过 URI 将文件复制到指定路径
* 支持 通过 URI 读取文件内容（字节）

* Support file info retrieval from URI - including path, size and filename
* Support direct file copy from URI to new folder
* Support file byte streaming from URI