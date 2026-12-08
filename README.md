# ProCraft 简体中文适配（Windows x64）

这是一个非官方的 ProCraft 桌面版简体中文源码补丁，适配上游 [`v0.0.8-beta-nightly.20261205.1`](https://github.com/bearcraft-studios/procraft/tree/v0.0.8-beta-nightly.20261205.1)，源码固定到提交 [`d0deeb1`](https://github.com/bearcraft-studios/procraft/commit/d0deeb149efca4d461db7f01ace4309ca076d9c1)。本仓库不包含完整的 ProCraft 源码。

## 汉化范围

- 画廊、新建画布、设置和常用操作
- 图层、笔刷库、颜色、选区、变换和常用调整
- 复制粘贴、裁剪、部分导入导出界面及确认提示

这是部分汉化，不含语言切换开关。部分动态提示、内置名称和第三方插件文本仍可能显示英文。作品名和用户自定义名称不翻译。

## 获取 Windows 版

1. 打开 [Actions](../../actions)，选择 **Build ProCraft Chinese**，打开一次成功的运行。
2. 在运行页面底部 **Artifacts** 下载 `ProCraft-zh-CN-windows-x64`（需要登录 GitHub，构建产物保留 7 天）。如果没有可用产物，仓库维护者可点 **Run workflow** 重新构建；其他用户可派生本仓库，在自己的仓库中启用 Actions 后运行。
3. 解压，将 `ProCraft-zh-CN.exe` 放到同版本 Windows x64 原版的程序目录，与原有的 `dxcompiler.dll` 和 `dxil.dll` 放在一起。**不要覆盖原版 `ProCraft.exe`**，退出原版后再启动中文版。两个版本可能共用作品库和偏好设置，初次使用前建议备份作品。

## 从源码构建

[补丁包](./ProCraft-zh-CN-20261205.1.zip)内含统一差异补丁、中文使用说明和上游许可文件。它不是可直接放进程序目录的语言包。构建流程见 [GitHub Actions 配置](./.github/workflows/build.yml)：检出固定上游提交、校验并应用补丁，再用 Rust MSVC 工具链构建 Windows x64 程序。也可按补丁包内的说明在本地构建。

## 许可

[ProCraft](https://github.com/bearcraft-studios/procraft) 及此源码补丁按上游的 MIT 或 Apache-2.0 双许可证提供。许可与署名见补丁包中的 `LICENSE-MIT`、`LICENSE-APACHE`、`NOTICE` 和 `ATTRIBUTION.md`。本项目不是 ProCraft 官方发布。
