# 自由绑定的上游来源与改动说明

- 上游仓库为 [ac-custom-shaders-patch/app-csp-defaults](https://github.com/ac-custom-shaders-patch/app-csp-defaults)，取自 [`Unbound/`](https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/7b9a279919ecc44cf0903dbb30547c53d03a2561/Unbound)。
- 固定提交为 [`7b9a279919ecc44cf0903dbb30547c53d03a2561`](https://github.com/ac-custom-shaders-patch/app-csp-defaults/commit/7b9a279919ecc44cf0903dbb30547c53d03a2561)。
- 原作者为 x4fab / AC Modders Team。原始 [MIT 许可证](LICENSE) 保留 `Copyright (c) 2023 AC Modders Team`。

## 改动清单

1. 将主脚本 `Unbound.lua` 改名为 `csp-unbound.lua`，对应独立安装目录 `apps/lua/csp-unbound/`。
2. 更新应用元数据和窗口名称。保留 `[CORE]`、窗口 ID、入口、尺寸、标志及其他配置。
3. 翻译主脚本中的用户界面文案，保留原有逻辑、参数、格式占位符、存储键、路径和显式 ImGui 标识。保留游戏命令及快捷键标记。Clutch、Brakes、Throttle、Handbrake 同时用作踏板状态键和隐藏控件 ID，显示时沿用原名。复合提示仅翻译分隔符前的标签，按键代码保持原样。
4. 增加中文使用说明与本文件。安装包只包含应用文件和上游许可。

## 未改动文件

根目录 `LICENSE` 与上游仓库根目录原文逐字节一致。以下文件与上游 `Unbound/` 中的对应文件逐字节一致。

`icon.png`

## manifest.ini 对照

| 行号 | 字段 | 上游 | 中文独立版 |
| --- | --- | --- | --- |
| 2 | `NAME` | `Unbound` | `自由绑定` |
| 3 | `AUTHOR` | `x4fab` | `x4fab / AssettoCN 汉化` |
| 4 | `VERSION` | `0.9.8` | `0.9.8-cn.1` |
| 5 | `DESCRIPTION` | `Did you forget to bind an important function, or just need to use something obscure? This tool allows to use mouse to do pretty much anything from controls menu.` | `用鼠标操作未绑定快捷键的车灯、雨刷、驾驶辅助、视角和回放功能。` |
| 7 | `URL` | `https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/main/Unbound` | `https://github.com/AssettoCN/app-csp-unbound` |
| 21 | `NAME` | `Unbound` | `自由绑定` |

## csp-unbound.lua 汉化对照

行号对应上述固定提交的主脚本。表中保留换行转义和格式占位符。

| 行号 | 原文 | 译文 |
| --- | --- | --- |
| 47 | `Keyboard: ` | `键盘 ` |
| 73 | `Keyboard: ` | `键盘 ` |
| 80 | `Gamepad: ` | `手柄 ` |
| 86 | `Unknown device` | `未知设备` |
| 93 | `: buttons #` | ` 按钮 #` |
| 95 | `: button #` | ` 按钮 #` |
| 101 | `: D-pad #` | ` 方向键 #` |
| 107 | `Not bound to anything` | `尚未绑定` |
| 172 | `Left turning lights` | `左转向灯` |
| 177 | `Hazards` | `双闪灯` |
| 182 | `Right turning lights` | `右转向灯` |
| 190 | `No lights` | `车灯关闭` |
| 190 | `Low beams` | `近光灯` |
| 190 | `High beams` | `远光灯` |
| 197 | `Lights: ACTION_HEADLIGHTS; Low/high beams: __EXT_LOW_BEAM` | `车灯: ACTION_HEADLIGHTS; 远近光切换: __EXT_LOW_BEAM` |
| 197 | `Headlights can help in subpar lighting conditions` | `光线不足时可打开前灯照明` |
| 200 | `Lights` | `车灯` |
| 201 | `Headlights can help in subpar lighting conditions` | `光线不足时可打开前灯照明` |
| 202 | `Lights on this car act are used for a different role` | `这辆车的灯光开关另有用途` |
| 207 | `Flash` | `闪灯` |
| 208 | `Flash headlights` | `闪烁前灯` |
| 214 | `Siren` | `警笛` |
| 220 | `Toggle siren (replaces horn on this car)` | `开关警笛（此车用警笛代替喇叭）` |
| 223 | `Horn` | `喇叭` |
| 225 | `Helps to alert other drivers` | `提醒其他车手` |
| 236 | `Reset telltale` | `重置峰值` |
| 239 | `Reset maximum RPM mark` | `重置最高转速标记` |
| 248 | `Wipers: off` | `雨刷关闭` |
| 248 | `Wipers: %d/%d` | `雨刷 %d/%d` |
| 252 | `Next: __EXT_WIPERS_MORE; Previous: __EXT_WIPERS_LESS; Stop: __EXT_WIPERS_OFF` | `加快: __EXT_WIPERS_MORE; 减慢: __EXT_WIPERS_LESS; 关闭: __EXT_WIPERS_OFF` |
| 252 | `Current wipers mode` | `当前雨刷模式` |
| 270 | `Extra switch %c%s` | `附加开关 %c%s` |
| 270 | `\nRole: ` | `\n用途 ` |
| 308 | `Click right mouse button while steering to set the new neutral value. Click the slider with right mouse button to reset the neutral value.` | `拖动时点击鼠标右键可设定新的中立位置。右键点击滑块可重置中立位置。` |
| 344 | `Steer: %.0f°` | `转向 %.0f°` |
| 351 | `Hold Shift for more precise steering. Click right mouse button while steering to set the new neutral value. Click the slider with right mouse button to reset the neutral value.` | `按住 Shift 可微调转向。转向时点击鼠标右键可设定新的中立位置，右键点击滑块可重置。` |
| 389 | `Previous gear` | `降挡` |
| 392 | `Next gear` | `升挡` |
| 394 | `Previous gear` | `降挡` |
| 395 | `Previous gear` | `降挡` |
| 397 | `Next gear` | `升挡` |
| 398 | `Next gear` | `升挡` |
| 400 | `Neutral gear` | `空挡` |
| 401 | `Quickly reset to the neutral gear` | `快速切回空挡` |
| 421 | `Cycle: ABS!; Next: ABSUP; Previous: ABSDN` | `循环切换: ABS!; 增加: ABSUP; 减少: ABSDN` |
| 421 | `Change current ABS mode` | `更改 ABS 模式` |
| 433 | `Cycle: TRACTION_CONTROL!; Next: TCUP; Previous: TCDN` | `循环切换: TRACTION_CONTROL!; 增加: TCUP; 减少: TCDN` |
| 433 | `Change current traction control mode` | `更改牵引力控制模式` |
| 445 | `Next: __EXT_TC2_UP; Previous: __EXT_TC2_DOWN` | `增加: __EXT_TC2_UP; 减少: __EXT_TC2_DOWN` |
| 445 | `Change secondary traction control mode` | `更改第二套牵引力控制模式` |
| 460 | `Fuel map: %%.0f/%d` | `发动机映射 %%.0f/%d` |
| 461 | `Change current fuel map (aka engine map)` | `更改燃油映射（发动机映射）` |
| 474 | `Turbo: %.0f/10` | `涡轮增压 %.0f/10` |
| 476 | `Increase: TURBOUP; Reduce: TURBODN` | `增加: TURBOUP; 减少: TURBODN` |
| 476 | `Change turbo wastegate altering its efficiency` | `调节涡轮废气旁通阀以改变增压效果` |
| 481 | `Brakes: %.0f%%` | `前轮制动力 %.0f%%` |
| 483 | `Move forward: BALANCEUP; Move back: BALANCEDN` | `前移: BALANCEUP; 后移: BALANCEDN` |
| 483 | `Change brake bias` | `调节前后制动力分配` |
| 488 | `Engine brake: %%.0f/%d` | `发动机制动 %%.0f/%d` |
| 490 | `Increase: ENGINE_BRAKE_UP; Reduce: ENGINE_BRAKE_DN` | `增加: ENGINE_BRAKE_UP; 减少: ENGINE_BRAKE_DN` |
| 490 | `Change engine braking intensity` | `调节发动机制动强度` |
| 495 | `Speed limiter` | `限速器` |
| 496 | `Click to toggle car’s speed limiter` | `点击切换车辆限速器` |
| 501 | `Pits limiter` | `维修区限速` |
| 502 | `Click to toggle pits limiter (in this session, limiter is not forced to activate)` | `点击切换维修区限速器（当前场次不强制开启）` |
| 509 | `Click to toggle DRS` | `点击切换 DRS` |
| 516 | `Hold to activate KERS` | `按住启用 KERS` |
| 526 | `MGU-H charging` | `MGU-H 充电` |
| 529 | `Change between battery and motor modes` | `在电池和电机模式之间切换` |
| 535 | `MGU-K delivery: %s` | `MGU-K 输出 %s` |
| 537 | `Next: MGUK_DELIVERY_UP; Previous: MGUK_DELIVERY_DN` | `下一项: MGUK_DELIVERY_UP; 上一项: MGUK_DELIVERY_DN` |
| 537 | `Change MGU-K delivery mode` | `更改 MGU-K 输出模式` |
| 540 | `MGU-K recovery: %.0f/10` | `MGU-K 回收 %.0f/10` |
| 542 | `Next: MGUK_RECOVERY_UP; Previous: MGUK_RECOVERY_DN` | `增加: MGUK_RECOVERY_UP; 减少: MGUK_RECOVERY_DN` |
| 542 | `Change MGU-K recovery intensity` | `调节 MGU-K 能量回收强度` |
| 563 | `Shift: %.0f mm` | `重心偏移 %.0f mm` |
| 572 | `Left: __EXT_DRIVER_SHIFT_LEFT; Right: __EXT_DRIVER_SHIFT_RIGHT` | `向左: __EXT_DRIVER_SHIFT_LEFT; 向右: __EXT_DRIVER_SHIFT_RIGHT` |
| 572 | `Shift driver weight left or right` | `向左或向右移动车手重心` |
| 599 | `Camera` | `视角` |
| 606 | `Switch to the next driving camera` | `切换到下一个驾驶视角` |
| 620 | `Hold to glance left` | `按住向左看` |
| 624 | `Hold to glance back` | `按住向后看` |
| 628 | `Hold to glance right` | `按住向右看` |
| 636 | `Free` | `自由` |
| 643 | `F7 (if enabled in AC system settings)$` | `F7（需在 AC 系统设置中启用）$` |
| 644 | `Enable free camera (use right mouse button to look around, arrows to move the camera, hold Control and Shift to alter camera speed)` | `开启自由相机，按住鼠标右键环顾四周，用方向键移动，按住 Ctrl 或 Shift 改变速度` |
| 646 | `Orbit` | `环绕` |
| 646 | `Onboard` | `车载` |
| 653 | `Fixed camera moving relative to the car, either in orbit or free mode` | `随车辆移动的固定相机，可使用环绕或自由模式` |
| 655 | `Car` | `车身` |
| 662 | `A few custom preconfigured cameras positioned relative to the car` | `在预先配置的多个车身机位之间切换` |
| 664 | `Reset VR` | `重置 VR` |
| 666 | `Reset VR orientation` | `重置 VR 朝向` |
| 675 | `Previous` | `前车` |
| 678 | `Focus on the previous car in the list` | `聚焦列表中的上一辆车` |
| 680 | `Own` | `自车` |
| 683 | `Focus on your car` | `聚焦自己的车` |
| 685 | `Next` | `后车` |
| 688 | `Focus on the next car in the list` | `聚焦列表中的下一辆车` |
| 705 | `Previous lap` | `上一圈` |
| 708 | `Rewind to the previous lap` | `回放跳到上一圈` |
| 709 | `Next lap` | `下一圈` |
| 712 | `Rewind to the next lap` | `回放跳到下一圈` |
| 719 | `Save clip` | `保存片段` |
| 722 | `Save last 30 seconds in a separate replay clip` | `将最近 30 秒另存为回放片段` |
| 726 | `FFB: %.0f%%` | `力反馈 %.0f%%` |
| 729 | `User level for %s: %.0f%%` | `%s 的自定义强度 %.0f%%` |
| 729 | `Force Feedback` | `力反馈` |
| 731 | `Increase: __EXT_FFB_INCREASE; Reduce: __EXT_FFB_DECREASE` | `增加: __EXT_FFB_INCREASE; 减少: __EXT_FFB_DECREASE` |
| 731 | `Alter FFB intensity` | `调节力反馈强度` |
| 735 | `Damage` | `车损` |
| 736 | `Damage displayer showing state of the car` | `显示车辆受损情况` |
| 743 | `Board: %.0f/6` | `排行榜 %.0f/6` |
| 747 | `Overlay Leaderboard` | `屏幕排行榜` |
| 747 | `Off` | `关闭` |
| 747 | `Showing difference from first` | `显示与第一名的差距` |
| 747 | `Showing difference from previous` | `显示与前车的差距` |
| 747 | `Alternate mode` | `备用模式` |
| 750 | `Current overlay leaderboard mode` | `当前屏幕排行榜模式` |
| 754 | `Names` | `姓名` |
| 755 | `Show or hide driver names` | `显示或隐藏车手姓名` |
| 758 | `Ideal line` | `理想线` |
| 759 | `Show ideal trajectory` | `显示理想行车路线` |
| 762 | `Auto shift` | `自动换挡` |
| 763 | `Shift gears automatically (won’t be as efficient as manual shifting)` | `自动切换挡位，效率可能低于手动换挡` |
| 778 | `Limit: ∞` | `限速 ∞` |
| 778 | `Limit: %.0f km/h` | `限速 %.0f km/h` |
| 786 | `Use AI to drive the car (deactivating stops any inputs, restart the session to get the control back)` | `将车辆交给 AI 驾驶。关闭后输入会停止，需要重启当前场次才能恢复控制` |
| 805 | `Car` | `车辆` |
| 820 | `Not available in replay` | `回放中不可用` |
| 820 | `Can’t control the car` | `无法控制车辆` |
| 827 | `Restart session` | `重启场次` |
| 830 | `Restart session restoring car controls` | `重启场次并恢复车辆控制` |
| 838 | `Camera` | `视角` |
| 844 | `Replay` | `回放` |
| 848 | `Race` | `比赛` |
| 856 | `Cars` | `车辆列表` |
