# The One Life

**一套开箱即用的像素风个人生活工作台（Local-First PWA），支持桌面端、Android、iPhone 与 HarmonyOS 浏览器。**

> **Status: Archived (2026-10-08)** — 功能已整理归档；验证范围见 [VERIFICATION.md](docs/VERIFICATION.md)，移动端兼容性建议真机复核。

![桌面页面预览](docs/images/desktop.png)

## 核心特性

- **效率与成长**：今日待办、日历、习惯打卡、记账、灵感、学习、英语、体重与复盘
- **健康与日常**：睡眠、喝水、运动、饮食、用药、阅读、项目与家庭计划
- **游戏化激励**：奖励花园、金币、经验、植物成长与像素角色
- **“小一”本地助手**：文字命令、Web Speech API 语音入口（及文字降级）、五维成长画像与本地规则总结
- **离线与隐私优先**：`localStorage` 自动保存、JSON 导出/导入、PWA 清单与 Service Worker 离线缓存，无需 API Key

## 快速运行

需要 **Node.js >= 22.13.0** 与 **pnpm 11.x**：

```sh
pnpm install --frozen-lockfile --ignore-scripts
pnpm build:static
pnpm preview:static --host 127.0.0.1 --port 4173
```

打开 `http://127.0.0.1:4173`（静态构建输出在 `dist-static/`）。

服务端开发入口：`pnpm dev` / `pnpm build`。

测试与检查：

```sh
pnpm test
node --test tests/mobile-shell.test.mjs
pnpm lint
```

## 多端安装（PWA）

- **Android**：Chrome / Edge 打开 HTTPS 地址 →「安装应用」或「添加到主屏幕」
- **iPhone**：Safari 打开 HTTPS 地址 →「分享」→「添加到主屏幕」
- **HarmonyOS**：华为浏览器打开 HTTPS 地址 →「更多」→「添加至桌面」（详见 [HARMONYOS.md](HARMONYOS.md)）

## 文档入口

- [归档与恢复开发说明](docs/ARCHIVE.md)
- [归档验证结果](docs/VERIFICATION.md)
- [原始版本记录](docs/SOURCE-HISTORY.md)
- [原 README](docs/README-original.md)
- [HarmonyOS 安装说明](HARMONYOS.md)
