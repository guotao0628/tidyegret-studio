# TidyEgret 0.1.5

[中文官网](https://guotao0628.github.io/tidyegret-studio/) · [English site](https://guotao0628.github.io/tidyegret-studio/en/) · [下载中心 / Downloads](https://guotao0628.github.io/tidyegret-studio/download/) · [发布说明 / Release notes](https://github.com/guotao0628/tidyegret-studio/releases/tag/v0.1.5)

TidyEgret 是面向 **Windows 和 Linux** 的桌面磁盘清理工具。先查看占用和风险，再决定保留、隔离或清理。0.1.6 开发版在 Windows 上增加已知缓存目录、空间快照、空目录和重复内容校验，并加入本地订单草稿、企业策略和 AI 默认关闭边界；0.1.7 增加本机快照历史、可复用只读分析方案和重复文件保留建议；0.1.8/0.1.9 增加订单授权状态和商户二维码适配边界；0.1.10/0.1.11 增加续费、设备激活/换机和受保护的订单销售统计；0.1.12 增加 Windows 路径设备名拒绝与本地数据库完整性检查；后续版本先完成安全收敛和正式发布验收。未配置商户时不显示二维码。Linux 已完成 XDG 与只读扫描基础库，桌面开发暂缓。

TidyEgret is a disk cleanup tool for **Windows and Linux**. Review disk usage and risks before choosing what to keep, quarantine or remove. The 0.1.6 development work adds read-only known-cache analysis, snapshots, empty-directory reporting, duplicate-content verification, local order drafts, enterprise policy primitives and an AI-off-by-default boundary on Windows. 0.1.7 adds local snapshot history, reusable read-only analysis recipes and duplicate-file keep suggestions. 0.1.8/0.1.9 add order/license status and a merchant-issued QR adapter boundary; 0.1.10/0.1.11 add renewal, device activation/replacement and protected order/sales reporting; 0.1.12 adds Windows path/device-name rejection and local database integrity checks. Security hardening and formal Windows release acceptance come next. No QR is shown without merchant configuration. Linux has XDG and read-only scan foundations; desktop work is paused.

| 平台 / Platform | 当前状态 / Availability |
| --- | --- |
| Windows 11 x64 | 0.1.5 内测版 · Internal test build |
| Linux | 已有 XDG 与只读扫描基础库，Linux 桌面版和安装包暂缓。Foundation available; desktop work is paused. |

## Windows 11 x64

两个包任选一个。便携版可直接双击，安装版为当前用户添加开始菜单入口。**两个文件都未签名。** 请先核对 SHA-256 并备份重要数据。隔离会移动真实文件，永久清理不经过回收站，无法撤销。

Choose one package. Run the portable EXE directly or use the per-user MSI installer for a Start menu shortcut. **Both files are unsigned.** Verify the SHA-256 hash and back up important data first. Quarantine moves real files. Permanent deletion bypasses the Recycle Bin and cannot be undone.

- [便携版 / Portable EXE](https://github.com/guotao0628/tidyegret-studio/releases/download/v0.1.5/TidyEgret-0.1.5-windows-x64-portable.exe) · 18037248 bytes  
  SHA-256 `A416641C3D59883E8336D8497DC1E98E2807294E4E5C43692741ADC59D6781EF`
- [安装版 / MSI installer](https://github.com/guotao0628/tidyegret-studio/releases/download/v0.1.5/TidyEgret-0.1.5-windows-x64-setup.msi) · 6283264 bytes  
  SHA-256 `F0FBC3A9B94311BEE2215BFBDC09806886054A720DF79CFA9AD96AF2D1EA599B`

[使用指南](https://guotao0628.github.io/tidyegret-studio/docs/start/) · [Getting started](https://guotao0628.github.io/tidyegret-studio/en/docs/start/) · [隔离与恢复](https://guotao0628.github.io/tidyegret-studio/docs/vault/) · [Quarantine and restore](https://guotao0628.github.io/tidyegret-studio/en/docs/vault/)

## Linux

Linux 版尚未发布，桌面开发暂缓。上方 EXE 和 MSI 仅适用于 Windows。欢迎在[适配建议](https://guotao0628.github.io/tidyegret-studio/support/#linux)中说明发行版、版本号、处理器架构、桌面环境和使用场景。

Linux desktop work is paused. The EXE and MSI are for Windows only. [Request Linux support](https://guotao0628.github.io/tidyegret-studio/en/support/#linux) with your distribution, version, CPU architecture, desktop environment and use case.

[平台支持](https://guotao0628.github.io/tidyegret-studio/docs/platforms/) · [Platform support](https://guotao0628.github.io/tidyegret-studio/en/docs/platforms/) · [开发路线图](https://guotao0628.github.io/tidyegret-studio/roadmap/) · [Roadmap](https://guotao0628.github.io/tidyegret-studio/en/roadmap/)

## 授权与联系 / Licensing and contact

个人标准版永久免费。个人专业版每年 99 元，真实订阅需商户适配器配置后开放。个人定制和企业版按需报价。各版软件均闭源，软件知识产权归郭涛所有。此仓库发布官网静态文件和用户说明。

Personal Standard is free forever. Personal Pro costs CNY 99 per year. Real subscriptions require a configured merchant adapter. Individual custom work and enterprise deployments are quoted separately. All editions are closed source. Guo Tao (郭涛) owns the software IP. This repository hosts the website and user documentation.

[guotao3s@163.com](mailto:guotao3s@163.com) · [授权与服务](https://guotao0628.github.io/tidyegret-studio/licensing/) · [Licensing](https://guotao0628.github.io/tidyegret-studio/en/licensing/)
