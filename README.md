# 影清 · Yingqing (`@yunyingk`)

在 macOS、CLI 工具、自动化与家庭网络之间折腾东西的人。

> 活跃开源项目统一放在组织 **[yingqing-dev](https://github.com/yingqing-dev)** 下，这里作为总览入口。

---

## 开源项目

### 网关与连接器

| 项目 | 说明 |
| --- | --- |
| **[sub-egress](https://github.com/yingqing-dev/sub-egress)** | 订阅聚合与出站网关：按账号与分流规则生成 Clash / Sing-box / Stash 配置 |
| **[steam-market-connector](https://github.com/yingqing-dev/steam-market-connector)** | Steam 社区市场与商店 AI 连接器：本地 CLI + 多用户 MCP Server（Bun/TS） |
| **[newapi-cli](https://github.com/yingqing-dev/newapi-cli)** | 面向终端与 AI Agent 的 New API 管理 CLI：模型路由、用量对账与表达式定价 |

### macOS 与效率工具

| 项目 | 说明 |
| --- | --- |
| **[TapHelm · 轻舵](https://github.com/yingqing-dev/TapHelm)** | 用蓝牙遥控器在后台控制 macOS 应用 |
| **[chrome-bookmark-launchpad](https://github.com/yingqing-dev/chrome-bookmark-launchpad)** | 本地优先的 Chrome 书签启动台：IndexedDB 存储、批量整理与 AI Agent 桥接 API |
| **[wetype-tweak-mac-arm64](https://github.com/yingqing-dev/wetype-tweak-mac-arm64)** | 微信输入法 macOS 微调工具：语音词典批量管理与假死一键重启 |
| **[my-home-tool](https://github.com/yingqing-dev/my-home-tool)** | 小度智能家居控制的 Bun + TypeScript SDK 与 JSON CLI，支持场景与 TTS |
| **[yingqing-tools](https://github.com/yingqing-dev/yingqing-tools)** | 个人 CLI 与桌面效率工具聚合索引库（Git Submodule + 子目录直管） |

### 插件

| 项目 | 说明 |
| --- | --- |
| **[yingqing-plugins](https://github.com/yingqing-dev/yingqing-plugins)** | 面向 ZCode 的联网搜索与视觉理解插件市场（DeepSeek / OpenAI 兼容） |

### 其他小玩意（已归档）

- **[clash-rules](https://github.com/yingqing-dev/clash-rules)** — Clash Verge 规则提取与脱敏同步工具
- **[esp32-2.4Inch](https://github.com/yingqing-dev/esp32-2.4Inch)** — 嘟嘟天气时钟 DuduClock 开发工程：ESP32-C3 + ST7789 固件与踩坑记录

## Homebrew

```bash
brew tap yunyingk/tap

brew install sub-egress     # 出站网关 / 订阅聚合 CLI
brew install newapi         # New API 管理 CLI
brew install steam-market   # Steam 市场与商店 AI 连接器
brew install wetype-tweak   # 微信输入法 macOS 微调
brew install seal-use       # Seal 租户与审批自动化 CLI
```

更多 Formula 见 **[yunyingk/homebrew-tap](https://github.com/yunyingk/homebrew-tap)**。

---

*保持克制，工具好用就行。*
