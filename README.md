# 自由绑定（Unbound）

用鼠标操作未绑定快捷键的车灯、雨刷、驾驶辅助、视角和回放功能。

这是 Assetto Corsa（神力科莎）Custom Shaders Patch（CSP）Lua 应用的中文独立版。

## 安装方式

可通过 OpenShelf 游戏内伴侣一键热装（[商店详情页](https://openshelf.acmods.cn/apps/csp-unbound)）。如需使用 ZIP 安装，请按以下步骤操作。

1. 从 [Releases](https://github.com/AssettoCN/app-csp-unbound/releases/tag/v0.9.8-cn.1) 下载 `app-csp-unbound-v0.9.8-cn.1.zip`。请使用发布附件中的安装包。
2. 把 ZIP 拖入 Content Manager 确认安装，或将包内的 `apps/` 解压到游戏根目录。安装后，`assettocorsa/apps/lua/csp-unbound/` 下应直接包含 `manifest.ini`、`csp-unbound.lua`、`icon.png` 和 `LICENSE`，其余文件保持原有相对路径。
3. 进入赛道，在右侧应用栏中打开「自由绑定」。独立目录 `csp-unbound` 可避免覆盖 CSP 自带的 `Unbound`。使用 OpenShelf 伴侣时请安装 CSP 0.3.x（基线 0.3.1 build 4302+）。

## 使用说明与设置项

在赛道上打开「自由绑定」。面板会按车辆配置和场次显示可用操作。将鼠标悬停在控件上可查看用途与当前绑定。

- **车辆控制**　点击车灯、喇叭等控件，或拖动转向和踏板区域。Clutch、Brakes、Throttle、Handbrake 分别对应离合、制动、油门、手刹，这四个名称兼作内部控件标识。
- **辅助与视角**　按车辆支持情况调节 ABS、TC、制动力分配或力反馈。可切换驾驶、自由、环绕和车身视角，回放时还可切换车辆或圈次。
- **使用限制**　部分控制在回放或联机中不可用。离线开启 AI 驾驶后，关闭 AI 可能需要重启当前场次才能恢复手动输入。

## 上游来源与许可

- 原作者为 x4fab / AC Modders Team，来自 [ac-custom-shaders-patch/app-csp-defaults 的 Unbound 目录](https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/7b9a279919ecc44cf0903dbb30547c53d03a2561/Unbound)。
- 固定提交为 [`7b9a279919ecc44cf0903dbb30547c53d03a2561`](https://github.com/ac-custom-shaders-patch/app-csp-defaults/commit/7b9a279919ecc44cf0903dbb30547c53d03a2561)。上游版本 `0.9.8`，中文独立版 `0.9.8-cn.1`。
- 沿用 [MIT 许可证](LICENSE)。[改动说明与汉化对照表](NOTICE.md) 列出了界面译文及原样保留的文件。
