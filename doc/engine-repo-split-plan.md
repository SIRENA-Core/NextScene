# NextScene 引擎平台拆仓方案

> 状态：计划草案 v2（已按「事实准确性 / 技术逻辑与可实现性 / 规范与回归影响 / CI 安全与供应链」四维核对校准，待拍板）
> 日期：2026-12-15
> 调研方式：4 个只读子代理分别覆盖「C++ 引擎核心」「bridge 与平台胶水」「Flutter 应用壳」「构建/打包/仓库治理」，主会话复核关键事实；随后 4 个只读子代理按四维核对本文档，主会话抽查后汇总修订（v2）。
> 注意：`.gitignore:16` 使用 `*.md` 忽略全部 Markdown，本文档目前未被 Git 跟踪；后续契约文档入库需先调整该规则或显式 `-f` 添加。

## 1. 背景与目标

目标：评估能否把「引擎平台」从 NextScene 单仓中抽出为独立仓库，与上层 Flutter 应用壳分开演进、分别发布。

约束（来自 `AGENTS.md` 与 `doc/artemis-embedding-work.md`）：

- 保留 artemis-compat 的双消费者：独立 Android `libartemis.so`（官方 JNI/NativeActivity 契约）与 NextScene 嵌入式运行时；导出名存在不等于 jar 行为兼容，需关注 Tyranor-Next Kotlin Activity/插件契约。
- Flutter、NextScene UI 与游戏库策略不得成为引擎上游依赖。
- 保持引擎语义与可复用平台后端在引擎侧；**Flutter 纹理、窗口所有权、权限与 UI 留在宿主层**（`AGENTS.md:8-9`，上游 `AGENT.md:322-323` 同旨）。
- 引擎改动固定可复现 commit；先发布引擎 commit 再提交子模块指针；本地联调用显式 source override；不得静默跟随上游 main。
- 必须保留 Android SAF 描述符式 `.pfs` 播放路径、HarmonyOS 逻辑路径约定与现有验证要求。

## 2. 现状概览

### 2.1 仓库量级（不含 `.git`）

| 层 | 目录 | 规模 | 说明 |
|---|---|---|---|
| C++ 引擎核心 | `cpp/core`、`cpp/plugins`、`cpp/external`、`cpp/artemis` | 约 1006 文件 / 24MB；`core` 524 源文件、`plugins` 119 源文件 | `cpp/artemis/upstream` 为子模块（310 文件 / 12MB，112 源文件） |
| 桥接层 | `bridge/engine_api`、`bridge/file_archive`、`bridge/flutter_engine_bridge` | 193 文件 / 1.3MB | `engine_api` 14 文件：`src/` 共 5134 行（`engine_api.cpp` 3851、`artemis_runtime.cpp` 906、`artemis_save_dir.cpp` 202 等），`include/` 共 416 行（`engine_api.h` 343 + `engine_options.h` 73），23 个 C ABI 导出；`file_archive` 4 个 C 函数；`flutter_engine_bridge` 原生约 2263 行（Android 707 / iOS 402 / macOS 402 / OHOS 605 / Linux 76 / Windows 71）+ Dart 1970 行（不含 `example/` 与测试） |
| Flutter 应用壳 | `apps/flutter_app` | 359 文件 / 6.8MB；`lib/` 125 个 Dart 文件（不含 l10n 约 3.16 万行） | UI/库管理/设置等业务；平台分支（`Platform.isAndroid` / OHOS 等）约 58 处匹配 |
| 构建与依赖 | 根 `CMakeLists.txt`、`CMakePresets.json`、`cmake/`、`vcpkg.json`、`vcpkg/`、`build.sh`、`build/*.sh` | `vcpkg`: 40 条依赖（含按平台拆分的 2 条 angle 与 host 包 `vcpkg-cmake`，去重后 39 个名字）、11 ports、7 triplets | 全部 C++ 依赖属引擎/桥；壳无 vcpkg 依赖 |
| 品牌/商店/文档 | `assets/`、`generate_icons.py`、`doc/store`、`doc/screenshots`、`docs/`（官网） | — | 壳专属 |

### 2.2 现有构建目标与分层

- `krkr2core`（INTERFACE）聚合 STATIC 库：`tjs2`、`core_{base,environ,extension,plugin,movie,sound,visual,utils}_module`、`tvpgl_simd`。
- `krkr2plugin`（STATIC）聚合 `psdfile`、`psbfile`、`motionplayer`、`kagparserex`、`fstat`、`layerExDraw`（仅 `NOT OHOS AND NOT ANDROID` 时启用）、可选 Cubism（非 OHOS 且存在 `cubism/Framework`）。
- `artemis_core`/`lua51`（STATIC）、`artemis_platform`（INTERFACE）；上游的 `libartemis.so`、`artc`、`artemis-mac` 在嵌入式构建中关闭。
- `engine_api`：共享库（iOS 为静态库），公开头文件声明 23 个 C ABI 函数与 `ENGINE_API_VERSION 0x01000000`（`engine_api.h:29`）；部分结构体带 `struct_size`，全部带 `reserved`（`engine_option_t` 仅带 reserved）。`engine_create` 校验 major 版本（`engine_api.cpp:1131`）。**注意**：`engine_api` 未设置 hidden visibility/version script，且静态链入 7zip，动态符号面不止 23 个 C 函数（对比 `file_archive` 有 `exports.map`/`exports.apple.txt` + hidden preset，`bridge/file_archive/CMakeLists.txt:26-39`）。
- `file_archive`：纯 C ABI（`krkr_archive_{start,poll,cancel,destroy}`），7-Zip 静态链入，仅 POSIX 且默认只在 OHOS 开启（iOS/macOS 预设未开启）。
- 独立宿主：根 CMake 在 Linux/Windows 产出 `krkr2` 可执行、Android（`BUILD_ENGINE_API=OFF`）产出 `libkrkr2.so`——这些是**非 Flutter 独立宿主**，与 README 平台支持表中 Linux/Windows 的 Flutter 集成「计划中」不冲突。macOS 不建 `krkr2` target，`platforms/apple/macos/Info.plist` 的引用属遗留死代码。
- 应用壳调用路径：`apps/flutter_app` → `bridge/flutter_engine_bridge`（本地 path 依赖）→ Dart FFI 加载 `libengine_api` / `libfile_archive`，辅以同名 MethodChannel `flutter_engine_bridge`与双向 Android JNI 符号（见 C1/C2）。

## 3. 可行性结论

**可行，中等偏高工作量。** 代码层已通过版本化 C ABI + Dart FFI 解耦，主会话复核确认：`CMakeLists.txt`、`CMakePresets.json`、`cmake/`、`bridge/`、`cpp/` 均无对 `apps/` 的反向引用（唯一例外是子模块文档 2 处与下述 JNI 字面符号），依赖为单向（壳/构建脚本引用引擎目录）。

真正的耦合集中在四处，不是 C++ 本体：

1. 构建编排：壳的 Android Gradle 直接指向仓库根 CMake、iOS/OHOS 打包脚本把引擎产物写进插件源码目录或 app 工程树、`build*.sh` 同时编排引擎与 Flutter 两步。
2. `flutter_engine_bridge` 插件同时承载「引擎运行态（FFI + 纹理）」和「壳平台服务（SAF/选文件/主题/帧率）」两套契约，且共用同一个 channel 名；另有未版本化的双向 JNI 硬契约（`KR2Activity` 静态调用、`FlutterEngineBridgePlugin` 原生方法导出、`AndroidDocumentTree` 类名）。
3. `cpp/core` 内少量宿主硬编码（Android SAF JNI 类名、`FlutterWindowLayer` 命名、`/proc/self/cmdline` 拼包名等隐式约定）。
4. 引擎构建不自包含（`cpp/plugins/CMakeLists.txt` 依赖根 CMake 定义的 `KRKR2CORE_PATH`/`KRKR2PLUGIN_PATH`），且导出符号面、测试入口未收敛。

## 4. 归属边界

| 归属 | 内容 |
|---|---|
| **引擎仓库（应迁出）** | `cpp/core`、`cpp/plugins`、`cpp/external`、`cpp/artemis`（wrapper + 嵌套 `upstream` 子模块）；`bridge/engine_api`（含测试与 `include/` 全部头文件，含 `engine_options.h`）、`bridge/file_archive`；`platforms/android/cpp`、`platforms/linux`、`platforms/windows` 独立宿主参考实现；`vcpkg.json`、`vcpkg-configuration.json`、`vcpkg/ports`（11）、`vcpkg/triplets`（7）；根 `CMakeLists.txt` 引擎部分、`CMakePresets.json`、`cmake/vcpkg_android.cmake`；`tools/xp3` 与 `tools/CMakeLists.txt`；artemis 接入文档；若要发布 FFI 绑定，则含纯 Dart FFI 绑定包（不含 Flutter 依赖） |
| **应用壳仓库（保留）** | `apps/flutter_app`（Dart 业务、各平台 runner）；**Flutter 纹理与窗口所有权插件（TextureRegistry / FlutterTexture / OHNativeWindow 注册及 `FlutterWindowLayer` 对接）**按 `AGENTS.md:8-9` 留在宿主层；`assets/`、`generate_icons.py`、`doc/store`、`doc/branding.md`、`doc/screenshots`、`docs/` 官网；Flutter 构建入口与壳侧打包脚本 |
| **灰区（需拆分决策）** | `bridge/flutter_engine_bridge`：FFI Dart 绑定（纯 Dart 部分）可随引擎发布；Flutter 纹理插件属宿主层必须留在壳侧；壳平台服务（SAF 授权 `AndroidDirectoryAccess`/`AndroidDocumentTree`、`pickFile`/`resolveContentUri`、主题、帧率、`ensureManagerRoot`/`ensurePublicGamesDir`、OHOS `hasManageExternalStorage`/`requestManageExternalStorage`）应拆到壳侧独立 channel。注意 `AndroidDocumentTree` 同时是被 `AndroidDocumentStorage.cpp:9` 按类名 JNI 调用的类，属**引擎 JNI 契约**而非普通 channel 服务（见 C1、D4） |
| **边界内但需接受现实** | `cpp/core/environ/{android,apple,ohos}` 平台移植代码、`AndroidDocumentStorage` 的 SAF 描述符后端随引擎仓库走，但需改为「宿主注入」而不是硬编码壳类名；引擎只通过 C ABI 暴露 native surface/iosurface 目标接口，不接管 Flutter 纹理对象 |
| **遗留清理（不迁移）** | `platforms/apple/macos/Info.plist`（`CMakeLists.txt:141-153` 在 MACOS 不建立的 `krkr2` target 分支引用，属死代码）；`cmake/scripts/sync_folder.py`（全仓无引用） |

## 5. 耦合点清单与处理方式

| # | 位置 | 问题 | 处理方式 |
|---|---|---|---|
| C1 | `cpp/core/environ/android/AndroidDocumentStorage.cpp:9` | 硬编码宿主 Kotlin 类 `org/github/krkr2/flutter_engine_bridge/AndroidDocumentTree`，经 JNI 调用 SAF 静态方法 | JNI 契约由引擎仓库定义、宿主实现并在启动时注册（或保留有限注册入口）；保持 persisted SAF grant、ContentResolver 描述符所有权与 `.pfs` 描述符式 pack provider 语义不变 |
| C2 | `cpp/core/environ/android/AndroidUtils.cpp:37`、`KrkrJniHelper.cpp`、`platforms/android/cpp/krkr2_android.cpp` | 约 15 处静态调用 `org/tvp/kirikiri2/KR2Activity`（壳目录实现，含 Flutter 模式回退 :214-225）；`krkr_GetApplicationContext()` 定义在 `krkr2_android.cpp:69`；`krkr2_android.cpp:113,141,161` 导出绑定 `FlutterEngineBridgePlugin` 类名的 `Java_..._native{SetSurface,DetachSurface,SetApplicationContext}`（编入 `engine_api`） | 把 `platforms/android/cpp` 归入引擎仓库；KR2Activity 调用改为注入/可选回调（由 `engine_api` 初始化传入或宿主注册）；`krkr2_android.cpp` 的 Flutter 命名 JNI 导出改为引擎自有版本化 JNI 入口或由壳侧转发；与 D2、D4 一并拍板 |
| C3 | `cpp/core/environ/stubs/ui_stubs.cpp:42,56,99-772` | 内建 `FlutterWindowLayer`（`iWindowLayer` 实现）；导出 `TVPSetPostDrawHook`（:42）、`TVPGetBlitPerf`（:56），供 bridge 与 `plugins/krkrlive2d.cpp` 使用 | 保留为通用嵌入层但去品牌化命名（如 `HostWindowLayer`）；在引擎仓库文档化嵌入约定（该层不创建 Flutter 纹理，纹理注册仍在宿主） |
| C4 | `cpp/core/environ/ohos/Platform.cpp`、`ui_stubs.cpp:864-874`、`base/impl/SysInitImpl.cpp:567-568` | `KRKR_FILES_DIR` 实际已由 `engine_api.cpp:1148` 按 `create_desc.writable_path_utf8` 设置，属公开 API 一部分；真正隐式的是 `/proc/self/cmdline` 拼包名等路径约定 | 把隐式约定写入引擎嵌入契约文档，作为正式配置项而非隐式推断 |
| C5 | `bridge/flutter_engine_bridge` | 引擎运行态与壳服务共用 channel `flutter_engine_bridge`（`flutter_engine_bridge_method_channel.dart:10` 等）；App 页面绕过插件 Dart 门面直接调 channel（`pages/home_page.dart:510-512`、`pages/game_page.dart:102-104,965-966`、`app_theme_platform.dart:9-16`、`manager_storage.dart:25,127`、`android_document_file_system.dart:15`）；测试也固定了 channel 名（`test/services/manager_storage_test.dart:28,37,72,94,195,220`、`bridge/flutter_engine_bridge/test/flutter_engine_bridge_method_channel_test.dart:10`、`FlutterEngineBridgePluginTest.kt:22`） | 壳服务拆到壳侧独立插件/channel（含 `hasManageExternalStorage`/`requestManageExternalStorage`/`ensurePublicGamesDir`/`resolveContentUri`、Android `pickFile`/`resolveContentUri`），迁壳时不得引入 all-files 权限；Flutter 纹理插件留壳侧；同步迁移测试并在 CI 运行 `dart test` |
| C6 | `apps/flutter_app/android/app/build.gradle.kts:51-84` | Gradle `externalNativeBuild.cmake.path` 直接指向仓库根 `CMakeLists.txt`，targets `engine_api,file_archive`，依赖 vcpkg | 引擎仓库提供独立 CMake 工程与 install/package 导出；Gradle 改为消费预编译 `.so`/AAR 或最小接入脚手架 |
| C7 | `apps/flutter_app/pubspec.yaml:47-48` | 本地 path 依赖 `../../bridge/flutter_engine_bridge` | 拆仓后：壳保留的 Flutter 插件改为壳仓内插件包（或 git 依赖）；纯 Dart FFI 绑定包改为引擎仓 git/tag 依赖或随壳生成；需同步处理 `flutter_engine_bridge/example/` 与 `android/src/test/` |
| C8 | `bridge/flutter_engine_bridge/ios/flutter_engine_bridge.podspec:20-43`、`build/build_ios.sh:145-243` | 脚本用 `libtool` 合并静态库写入插件源码树 `ios/Libs/`，podspec `vendored_libraries` + `-force_load` 要求产物位于 pod 源码树内；`ios/.gitignore` 未忽略 `Libs/`；`build_ios.sh:211-226` 按文件名排除 vcpkg 静态库属隐式规则 | 改用 xcframework 或由引擎仓发布产物到 ignored 目录/构建目录并让 podspec 引用；明确 vcpkg 静态库排除规则的归属与维护方（D5/待确认） |
| C9 | `build/build_ohos.sh`、`build/build_macos.sh`、`build/build_ios.sh` | OHOS 把 `.so` 拷入 `apps/flutter_app/ohos/entry/libs/arm64-v8a`（:105-152），且仍从 NDK 拷 `libc++_shared.so`/`libomp.so`（:138-140）、:112 硬编码 `/private/tmp`、:157-161 改写 `pubspec_overrides.yaml`；默认 vcpkg 候选含相邻 `../KrKr2-Next`（:88-97，第 90 行）；macOS 拷 dylib 并在壳脚本改 install_name（`build_macos.sh:145-211`，install_name 约 :204） | 拆分「引擎构建」「壳打包」两个入口，定义平台产物清单与输出目录契约；dylib install_name 由引擎 CMake 负责；清理壳脚本中的硬编码临时路径与副作用 |
| C10 | `cpp/plugins/CMakeLists.txt:50-70,145` | 依赖根 `CMakeLists.txt:78-79` 的 `KRKR2CORE_PATH`/`KRKR2PLUGIN_PATH` | 引擎仓根 CMake 自包含重新定义，子目录不依赖外层变量 |
| C11 | `.gitmodules`、`cpp/artemis/upstream`、`cpp/artemis/INTEGRATION.md:5`、`doc/artemis-embedding-work.md:3,56` | 拆分后形成 app→engine→artemis 两级子模块；`INTEGRATION.md:5` 写 `52c8091`、`artemis-embedding-work.md` 写 `52c8091`/`a4f8a25`，均与当前固定 `1fba84b` 漂移；现有 override 只有 `NEXTSCENE_ARTEMIS_SOURCE_DIR`（CMake cache 变量，`cpp/artemis/CMakeLists.txt:4`），且仅检查 `engine_context.h` 存在，不校验 commit/工作区干净度 | 沿用 pin 规范（先发布引擎 commit 再推进指针）；引擎 override 变量 `NEXTSCENE_ENGINE_SOURCE_DIR` 属**待新建**（建议同样用 CMake cache path，仿照 `NEXTSCENE_ARTEMIS_SOURCE_DIR`）；发布 CI 校验 override 为空、指针 commit 在远端存在、工作区干净；同步修正过期 pin 文档 |
| C12 | 根 `CMakeLists.txt:67-72` | Artemis 默认开启策略只对 Android/OHOS 生效，写在根配置 | 随引擎仓库走，作为引擎构建选项默认值 |
| C13 | `bridge/engine_api/CMakeLists.txt` | 未设置符号可见性/版本脚本，静态链入 7zip（`cpp/core/environ/CMakeLists.txt:63-68`），`libengine_api.so` 导出大量 C++/7-Zip 符号；`engine_api.h:276/292` 注释写「macOS only / Android only」但实现分别为 `__APPLE__`（含 iOS，`engine_api.cpp:2809`）与 Android/OHOS | 为 `engine_api` 增加 hidden visibility + version script/exports 清单（仿 `file_archive`），在 Phase 1/3 加导出/ABI diff 检查；同步修正 `engine_api.h` 平台注释（契约以实现为准，待确认后修订注释） |

## 6. 方案对比

| 方案 | 做法 | 优点 | 代价 |
|---|---|---|---|
| A. Monorepo 内固化边界 | 保持单仓，增加引擎独立 CMake 入口/install 导出；禁止壳反向依赖引擎内部头与目录；插件按职责拆 channel；导出面收敛 | 成本最低，立即阻止耦合恶化，为后续拆仓铺路 | 不是真正的仓库分离，发布与权限仍绑在一起 |
| B. 物理拆仓 + 源码联调 | 照搬 artemis-compat 模式：引擎独立 CMake 工程与独立仓；壳用 git submodule（或新建 `NEXTSCENE_ENGINE_SOURCE_DIR` override 本地联调），B 阶段可用 `find_package(engine)` 替代 `add_subdirectory` | 两仓独立演进、commit 可 pin、权限清晰 | 两仓仍需共享/同步部分构建脚本与 vcpkg；移动端打包脚本需适配产物清单；两级子模块维护成本 |
| C. 预编译 SDK 发布 | 引擎仓按版本发布跨平台二进制（Android AAR、Apple xcframework、OHOS `.so` + 运行时依赖）+ 头文件；壳彻底不碰 vcpkg/NDK 引擎构建 | 最符合现有 C ABI 设计，壳仓最轻，可独立发版 | 需搭建跨平台引擎 CI 发布流水线（当前 `.github` 仅 `pages.yml` 部署官网，无构建/发布工作流）与版本兼容矩阵；可**分平台渐进采用** |

**推荐：分阶段 A → B → C。** 无架构性阻断；待 D1/D2 拍板后即可启动。

## 7. 分阶段实施计划

### Phase 1：Monorepo 内固化边界（方案 A）

目标：把「引擎仓库」的物理边界先在单仓内做实，每一步做行为等价验证（不追求整阶段「零语义变更」）。

- [ ] 新建 engine-only CMake 入口（或让根 CMake 支持独立引擎模式），提供 `install`/导出规则与 CMake package config：整个 `bridge/engine_api/include/`（含 `engine_options.h`）、`archive_api.h`、`libengine_api`、`libfile_archive`。
- [ ] 消除 C10：`cpp/plugins` 等子目录 CMake 自包含，不再依赖根变量。
- [ ] C13：为 `engine_api` 增加符号隐藏/导出清单，与 `file_archive` 一致；建立导出/ABI diff 检查。
- [ ] 显式化 JNI 契约（C1/C2）：`AndroidDocumentTree`、`KR2Activity` 静态调用、`krkr2_android.cpp` 的三个 JNI 导出改为引擎定义的注册/版本化入口；若无法一次完成，至少登记为契约并纳入版本策略。
- [ ] 拆分 `flutter_engine_bridge`（C5）：Flutter 纹理插件与窗口所有权留壳侧（遵守 `AGENTS.md:8-9`）；壳服务（SAF/选文件/主题/帧率/外部存储）迁到独立 channel，App 直接调用点与固定 channel 名的测试同步迁移（`manager_storage_test.dart`、`flutter_engine_bridge_method_channel_test.dart`、`FlutterEngineBridgePluginTest.kt`），CI 增加 `dart test`。
- [ ] 处理 C3/C4：`FlutterWindowLayer` 去品牌化命名或文档化为嵌入契约；整理 `/proc/self/cmdline` 等隐式路径约定。
- [ ] 修复/迁移测试入口：根 `ENABLE_TESTS` 目前检查不存在的 `tests/CMakeLists.txt`（死代码）；`bridge/engine_api/tests/CMakeLists.txt:5-8` 需外部 `ENGINE_API_LIBRARY`；`cpp/artemis/tests` 为独立工程；定义统一回归命令。
- [ ] 新增边界检查（脚本或评审规范）：禁止 `cpp/`、`bridge/engine_api` 引用 `apps/`、Flutter 或壳专属符号；处理 `.gitignore` `*.md` 规则对契约文档的影响。
- [ ] 对照第 10 节验证。

退出标准（可验证）：

- 引擎相关目录可整体复制到另一目录独立 configure/build（含测试），无需 `apps/`。
- 壳只通过公开 C ABI（`engine_api.h`/`archive_api.h`）、引擎发布的 FFI 绑定、以及宿主自有的 Flutter 纹理插件访问引擎；双向 JNI 入口已列入显式契约。
- 每一步改动在同一平台对比改动前后：构建产物齐全、现有单元/集成测试与真机冒烟行为等价。

### Phase 2：物理拆仓（方案 B）

目标：引擎代码与构建资产迁入独立仓库，本仓只保留应用壳。

- [ ] 创建引擎仓库并迁入第 4 节「引擎仓库」清单（含 `tools/CMakeLists.txt`、`engine_options.h`）；`cpp/artemis/upstream` 保持子模块并在引擎仓重新 pin；建议镜像个人账号下的 artemis 上游。
- [ ] 清理/归类遗留项：`platforms/apple/macos/Info.plist` 死代码、`cmake/scripts/sync_folder.py`。
- [ ] vcpkg manifest / overlay ports / triplets / baseline 整体归属引擎仓；**固定 vcpkg 工具 commit**（当前 `build_android.sh:73`、`build_ios.sh:67`、`build_macos.sh:67` 直接 clone `microsoft/vcpkg` HEAD，baseline 只固定 ports）；补全 11 个 ports 的来源/许可审计记录。
- [ ] 拆分 `build*.sh`：引擎仓提供各平台构建/打包入口与产物清单约定；壳仓脚本只做壳构建与产物装配（C6/C8/C9）；macOS dylib install_name 移至引擎 CMake。
- [ ] 本仓通过 submodule 消费引擎；本地联调使用**待新建**的 `NEXTSCENE_ENGINE_SOURCE_DIR`（CMake cache path，仿 `NEXTSCENE_ARTEMIS_SOURCE_DIR`），发布 CI 禁止 override 并校验指针 commit 在远端存在、工作区干净。
- [ ] 更新双仓文档：拆分根 `AGENTS.md`（引擎验证规则 vs 壳侧 Android 存储规则）、更新 `README.md:127`/`README_EN.md`、上游 `AGENT.md:321`、`docs/embedding.md`；同步修正 `cpp/artemis/INTEGRATION.md:5` 与 `doc/artemis-embedding-work.md:3,56` 的过期 pin。
- [ ] 双仓 rollback 记录：每次引擎指针升级注明匹配的宿主接口变更。
- [ ] 未具备的平台/工具链（如本机缺完整 Xcode，`README.md:78`、`doc/artemis-embedding-work.md:26`）在记录中显式标注限制。

退出标准：Android、iOS、OHOS 分别各自完成构建（可构建的平台逐一验证，不以「至少一条主链路」替代），并按第 10 节完成相应的真机/模拟器验证或显式汇报不可用环境；两仓提交可独立回滚。

### Phase 3：预编译 SDK 发布（方案 C，长期，可分平台渐进采用）

目标：壳仓完全摆脱 vcpkg/NDK 引擎构建，按二进制契约消费引擎。

- [ ] 引擎仓建立跨平台 CI：产出并发布 `libengine_api`、`libfile_archive` + 头文件（Android AAR/JNI 库、Apple xcframework/静态库、OHOS `.so`），按发布 semver 打 tag；产物附带运行时依赖（Android `c++_shared`，OHOS 从 NDK 拷的 `libc++_shared.so`/`libomp.so`，`build_ohos.sh:138-140`）或明确声明由壳侧提供。
- [ ] 分发门禁：产物 SHA256/校验和、签名（Android AAR 签名、Apple codesign/notarization）、来源证明；SDK 内附 NOTICE 与第三方归属（含上游 `THIRD_PARTY_NOTICES.md` 如适用）；满足 GPL-3.0 二进制分发对应源码随 tag 可获取义务；Actions 按 commit SHA 固定并最小化权限，发布 token/密钥单独管理。
- [ ] 明确 Flutter 插件本体与纯 Dart FFI 绑定的发布渠道（pub git/tag 或随壳仓）；Dart 绑定随头文件同步生成/校验。
- [ ] 壳仓锁定引擎版本并建立版本兼容矩阵与滚动升级流程；保留源码 override 通道供联合调试，不默认依赖未发布提交。
- [ ] 发布坐标防 typosquatting/依赖混淆（D6 公开/私有影响鉴权方式）。

退出标准：壳仓 CI 不再安装 vcpkg 或调用引擎 CMake；升级引擎只需更新版本号与产物。

## 8. 接口契约与版本策略

- **公开主边界**：`bridge/engine_api/include/engine_api.h`（23 个 C 函数；部分结构体带 `struct_size`，全部带 `reserved` 扩展字段；`engine_option_t` 仅带 `reserved`）与 `engine_options.h`，以及 `bridge/file_archive` 的 4 个 C 函数（`archive_api.h`）。
- **导出面控制**：`engine_api` 需补齐符号隐藏/版本脚本，保证动态符号面与声明一致（当前仅 `file_archive` 有导出限制）。
- **JNI 次契约**：`AndroidDocumentTree`、`KR2Activity`、`krkr2_android.cpp` 的原生方法导出是跨仓、未版本化的第二契约，必须显式纳入版本策略或改为引擎注册入口（见 C1/C2/D4）。
- **平台专属导出**（应以实现为准并同步头文件注释）：`engine_set_render_target_iosurface` 为 **Apple（macOS + iOS）**（`engine_api.cpp:2809` 的 `#if defined(__APPLE__)`）；`engine_set_render_target_surface` 为 Android/OHOS；`engine_get_host_native_window`/`engine_get_host_native_view` 为 macOS。
- **版本**：区分 ABI 宏 `ENGINE_API_VERSION`（major 校验）与引擎仓发布 semver；壳只在启动时做 major 校验，按发布版本锁定依赖。
- **Dart 绑定**：FFI 声明（`engine_bindings.dart` / `archive_ffi.dart`）视为头文件的派生物，随引擎头文件变更同步校验。
- **pin 与 override**：沿用 `AGENTS.md`：发布 commit → 提交子模块指针；本地联调用显式 source override，不跟随 moving branch。现有 `NEXTSCENE_ARTEMIS_SOURCE_DIR` 为 CMake cache 变量且只做存在性检查；`NEXTSCENE_ENGINE_SOURCE_DIR` 待新建；发布 CI 必须校验 override 未启用且工作区干净。

## 9. 风险与缓解

| 风险 | 影响 | 缓解 |
|---|---|---|
| 移动端打包脚本与产物路径假设分散（Gradle/podspec/hvigor/脚本，含硬编码 `/private/tmp`、重写 pubspec_overrides） | 拆仓后壳构建断裂 | Phase 1 先定义产物清单契约，Phase 2 逐平台验证；保留 override 通道 |
| 两级子模块（app→engine→artemis）指针漂移/文档过期；artemis 上游为个人账号、无 tag/无 CI | 不可复现构建 | 沿用并扩展现有 pin 规范；CI 校验 submodule status、指针 commit 远端存在与文档一致性；镜像上游 |
| `cpp/core` 宿主契约注入改造引发行为变化（SAF 描述符、`KR2Activity` 往返、Android 生命周期） | Android `.pfs` 播放/存储回归 | 保持描述符式 pack provider 语义；按第 10 节在真机/模拟器验证 SAF 授权、Unicode 路径、描述符释放；双端 JNI 契约版本化 |
| source override 误用（cache 残留或环境变量指向未发布本地提交，脚本不校验 commit/干净度） | 发布构建静默使用本地提交 | 风险登记；发布 CI 断言 override 未设置、指针 commit 已发布、工作区干净 |
| vcpkg 二进制缓存与交叉编译成本留在壳侧；vcpkg 工具未固定（clone HEAD） | 壳仓构建变重、工具版本漂移 | 长期走方案 C；Phase 2 固定 vcpkg 工具 commit；vcpkg 整体归引擎仓 |
| overlay ports 许可/补丁审计不足（`NOTICE.artemis-build-support` 仅覆盖 vcpkg-tool-meson；含 `unrar` 非自由许可、ffmpeg GPL/LGPL 开关） | 二进制 SDK 再分发合规风险 | D6 前完成许可面审计，补 NOTICE/归属与补丁上游化计划 |
| 引擎/插件 channel 拆分改变现有调用与测试 | 壳运行态/主题/帧率/选文件回归 | Phase 1 先拆 channel 并迁移测试（含固定 channel 名的测试），真机验证 |
| 无构建/发布 CI；现有 Actions 未按 SHA 固定（`pages.yml` 用 `@v4`） | 拆仓后发布靠手工，易出错 | Phase 3 建 CI；Phase 2 至少加指针与头文件导出检查；Actions 按 SHA 固定、最小权限 |
| 签名与密钥风险：Android release 当前走 debug 签名（`build.gradle.kts:91-93`），OHOS `signingConfigs` 为空（`build-profile.json5`）且签名仅留本地 | 发布产物不可信/签名切换破坏更新 | 发布签名与 token/密钥管理单独规划，不随仓迁移；保留本地签名配置 |
| 制品/日志泄露、发布坐标 typosquatting/依赖混淆（D6 公开/私有影响鉴权与 token） | 供应链安全事件 | 遵循 `AGENTS.md:18` 不提交私有日志/凭证；Phase 3 发布门禁与命名空间保护 |
| `.gitignore` 用 `*.md` 忽略文档 | 契约/计划文档不入库，校验失效 | Phase 1 调整规则或显式 `-f` 添加 |
| 许可证与第三方依赖（GPL-3.0、upstream artemis 子模块、vcpkg ports 补丁） | 分仓后合规边界不清 | D6 明确两仓 LICENSE、NOTICE、GPL-3.0 源码可得性与补丁归属 |
| 拆分后维护成本（两仓脚本同步、iOS 静态库合并规则） | 长期重复劳动 | 按平台渐进采用预编译 SDK；明确隐式规则归属 |

## 10. 验证要求（每个阶段均适用，摘自 `AGENTS.md` 与上游规范）

- 嵌入式消费端构建需在关闭上游 JNI/CLI/macOS 宿主的情况下完成，并验证**链接**而非仅静态库生成。
- 引擎/构建改动同时构建上游 Android `libartemis.so` 并检查必需 JNI/NativeActivity 导出；**导出名存在不等于行为兼容**，需核对 Tyranor-Next Kotlin Activity/插件契约并在原壳真机测试单独汇报。
- 渲染相关改动运行合成引擎回归 + GLES 合成器套件；Android/iOS/OHOS 需各自构建与真机验证，占位实现或 macOS 成功不能替代；HarmonyOS 需在 **SDK 20 arm64** 集成验证。
- 生命周期改动覆盖启动、退出/重入、跨引擎切换、后台恢复、surface 重建；GPU 所有权与音频回调销毁须先于宿主资源。
- Android 存储：使用指向 `Download/com.nextscene.app/` 的 persisted SAF grant，游戏在 `games/` 子目录，与 HarmonyOS 一致，不得恢复 all-files 权限；逻辑路径不得直接走 `dart:io`/POSIX，须经 document backend；原生读取器拥有并关闭 ContentResolver 描述符，存档留 app data；验证取消、精确根目录选择、授权持久/撤销、Unicode 路径、归档同级发现、文件操作与描述符释放；解压可暂存 cache，正常播放不得镜像游戏进沙盒；保留 `.pfs` 描述符式 pack provider，不静默回退拷贝 pack 或原始 `opendir`/`fopen`。
- 测试入口：统一运行引擎侧测试（`engine_api` 测试需设置 `ENGINE_API_LIBRARY` 指向产物；artemis 独立测试工程）与应用壳 `dart test`。
- 明确报告不可用 SDK/设备与基线失败，不得弱化断言或静默切换 headless/audio-null 后端。

## 11. 待拍板决策项

| 编号 | 决策 | 备选 | 建议 |
|---|---|---|---|
| D1 | 推进节奏 | 直接 B / A→B / A→B→C 分阶段 | A→B→C 分阶段，先 A |
| D2 | `flutter_engine_bridge` / FFI 归属（受 `AGENTS.md:8-9` 约束） | ①引擎仓发布纯 Dart FFI 绑定包；Flutter 纹理插件与壳服务留壳仓并拆 channel ②引擎仓不含任何 Flutter 代码，壳仓保留插件并拆为「纹理」与「壳服务」两个 channel ③独立插件仓（仍须保证纹理/窗口/权限在宿主层） | ①+②：FFI 绑定随引擎头文件维护，Flutter 纹理插件与壳服务 channel 留在壳仓 |
| D3 | 引擎消费方式 | submodule / 预编译 SDK / 二者并行 | Phase 2 用 submodule，Phase 3 转预编译 SDK 为主、源码 override 为辅 |
| D4 | `AndroidDocumentStorage` 与 Android JNI 契约改造 | 宿主注入 JNI 契约（含 `AndroidDocumentTree`、`KR2Activity` 回调）/ SAF 整体回迁壳侧 | 注入契约，保持引擎内描述符式 pack provider 语义；SAF 整体回迁会破坏现有存储规范，不推荐 |
| D5 | `file_archive` 是否与引擎同仓；是否纳入 Apple xcframework | 同仓 / 独立；纳入 Apple 产物 / 仅 Android+OHOS | 同仓（共用 vcpkg/7-Zip 与 POSIX 构建）；是否补 Apple 支持随产物矩阵另定（当前 iOS 的 `archive_ffi.dart` 实际返回 unsupported） |
| D6 | 引擎仓可见性与许可 | 公开 / 私有；个人 / 组织；GPL-3.0 义务、NOTICE、`unrar`/ffmpeg 许可面、ports 补丁上游化 | 需明确后随 Phase 2 落地，并影响 Actions 鉴权/发布 token 方式 |
| D7 | 是否建设跨平台预编译 CI | 现在建 / Phase 3 再建 | Phase 3 建，Phase 2 先做指针、导出与 ABI diff 检查 |
| D8 | 引擎仓命名与模块名 | 沿用 `krkr2` / 新名 | 待定，影响 CMake target 与产物命名 |

### 待确认事项

- `engine_api.h:276/292` 平台注释（macOS only / Android only）与实现（Apple / Android+OHOS）不一致，契约以实现为准，注释修订时机待确认。
- `AndroidDirectoryAccess`/`AndroidDocumentTree` 同时是 JNI 被调类与 channel 服务，归属需与 D2/D4 一并拍板。
- `apps/flutter_app/android/.../org/libsdl/app/SDL*.java` 归属（仅 `cpp/core/sound/win32/WaveMixer.cpp:23` 引用 SDL2 头，cpp/bridge 未直接引用这些 Java 文件）；`KR2Activity` 保留在壳还是部分进入引擎契约。
- `unrar`/ffmpeg 在二进制 SDK 中的实际许可面与再分发条件；上游 `THIRD_PARTY_NOTICES.md` 是否随 SDK 分发。
- 引擎仓归属主体（个人/组织）与公开/私有（影响子模块鉴权与 GPL 义务）；`build_ios.sh:211-226` 按文件名排除 vcpkg 静态库的隐式规则归属与维护方。
- `platforms/apple/macos/Info.plist` 与 `cmake/scripts/sync_folder.py` 的清理时机。

## 12. 关键证据索引

| 事实 | 位置 |
|---|---|
| C ABI 版本宏 / 23 个导出函数 / `engine_option_t` 字段 | `bridge/engine_api/include/engine_api.h:29`、`:145-337`、`:55-60` |
| 头文件平台注释与实现不一致 | `bridge/engine_api/include/engine_api.h:276,292`；`bridge/engine_api/src/engine_api.cpp:2809` |
| `engine_create` major 校验 / `KRKR_FILES_DIR` 设置 | `bridge/engine_api/src/engine_api.cpp:1131`、`:1148` |
| engine_api 无导出符号限制（对比 file_archive） | `bridge/engine_api/CMakeLists.txt`；`bridge/file_archive/CMakeLists.txt:26-39` |
| SAF JNI 类名硬编码 / KR2Activity 静态调用 | `cpp/core/environ/android/AndroidDocumentStorage.cpp:9`；`cpp/core/environ/android/AndroidUtils.cpp:37`（另约 15 处） |
| `krkr_GetApplicationContext` / Flutter 命名 JNI 导出 | `platforms/android/cpp/krkr2_android.cpp:69`、`:113,141,161` |
| `FlutterWindowLayer` 与 `TVPSetPostDrawHook`/`TVPGetBlitPerf` | `cpp/core/environ/stubs/ui_stubs.cpp:42,56,99-772` |
| 隐式包名/路径约定 | `cpp/core/environ/stubs/ui_stubs.cpp:864-874`、`cpp/core/base/impl/SysInitImpl.cpp:567-568` |
| 根 CMake 平台分支与选项 / 死代码 Info.plist 分支 / tools | `CMakeLists.txt:62-138`、`:67-72`、`:78-79`、`:141-153`、`:157-166` |
| 插件根变量依赖 | `cpp/plugins/CMakeLists.txt:50-70,145` |
| Gradle 直指根 CMake / debug 签名 | `apps/flutter_app/android/app/build.gradle.kts:51-84`、`:91-93` |
| 插件本地 path 依赖 | `apps/flutter_app/pubspec.yaml:47-48` |
| 插件 channel 名与固定 channel 名的测试 | `bridge/flutter_engine_bridge/lib/flutter_engine_bridge_method_channel.dart:10`、`FlutterEngineBridgePlugin.kt:66`、`apps/flutter_app/test/services/manager_storage_test.dart:28` 等、`bridge/flutter_engine_bridge/test/flutter_engine_bridge_method_channel_test.dart:10` |
| iOS vendored 合并库 / 静态库排除规则 | `bridge/flutter_engine_bridge/ios/flutter_engine_bridge.podspec:20-43`、`build/build_ios.sh:145-243`、`:211-226` |
| OHOS/ macOS 产物拷贝与硬编码路径 | `build/build_ohos.sh:88-97,105-152`（`:90`、`:112`、`:138-140`、`:157-161`）、`build/build_macos.sh:145-211` |
| vcpkg 工具未固定 clone HEAD | `build/build_android.sh:73`、`build/build_ios.sh:67`、`build/build_macos.sh:67` |
| 测试入口现状 | 根 `tests/CMakeLists.txt` 不存在（`CMakeLists.txt:157-162`）；`bridge/engine_api/tests/CMakeLists.txt:5-8`；`cpp/artemis/tests/CMakeLists.txt` |
| Artemis 子模块与 pin / override 变量 | `.gitmodules`、`git ls-tree HEAD cpp/artemis/upstream`（固定 `1fba84b`）、`cpp/artemis/CMakeLists.txt:2-30` |
| 过期 pin 文档 | `cpp/artemis/INTEGRATION.md:5`、`doc/artemis-embedding-work.md:3,56` |
| 双消费者与 pin 规范 / 宿主层边界 | `AGENTS.md:3-18`、`doc/artemis-embedding-work.md:7-11,54-70`、`cpp/artemis/upstream/AGENTS.md`、`cpp/artemis/upstream/AGENT.md:321-323` |
| Android 存储规范与验证要求 | `AGENTS.md:20-53` |
| `.gitignore` 忽略 `*.md` | `.gitignore:16` |
| CI 现状 / Actions 未按 SHA 固定 | `.github/workflows/pages.yml`（仅此一个 workflow） |
| 依赖与端口规模 | `vcpkg.json`（40 条依赖）、`vcpkg/ports/`（11）、`vcpkg/triplets/`（7）、`vcpkg-configuration.json` |
| 壳与引擎无反向引用 | 主会话 grep：`CMakeLists.txt`、`CMakePresets.json`、`cmake/`、`bridge/`、`cpp/` 无 `apps/` 引用（JNI 字面符号除外） |
