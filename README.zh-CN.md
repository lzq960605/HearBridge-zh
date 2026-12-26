# HearBridge PS5（简体中文）

本仓库是 [X-F1REBALL-X/HearBridge-PS5](https://github.com/X-F1REBALL-X/HearBridge-PS5) **v1.5.3** 的简体中文分支。

HearBridge 是一个运行在已越狱 PS5 上的 ELF payload，可把 PS5 的游戏与系统声音输出到普通蓝牙耳机：使用主机自带蓝牙芯片，或使用 Realtek RTL8761BU / CSR8510 USB 蓝牙适配器；也支持 ESP32-S3/S2 USB 声卡接 Tempest 3D Audio。

## 支持的固件

- v1.5.3 基于最新 ps5-payload-sdk 重建，新增 **PS5 14.42** 支持。
- 同时覆盖 14.00 / 14.10 / 14.20 / 14.22 / 14.40 及更低受支持固件。

## 中文界面

- 控制页面 `http://<主机IP>:6767` 已内置 **简体中文**：右上角/侧栏语言菜单选 **简体中文**（也可保持 English）。
- 本分支补齐了上游 v1.5.3 中仍是英文的几条中文翻译（USB 耳机、音频来源、语言提示等），并改顺了延迟/均衡器/备份等说明文案。
- 语言选择只保存在浏览器本地；英文源文本和英文界面保持原样。
- 指南页面（docs/index.html）同样内置简体中文，可在页面语言菜单切换。

## 使用（简版）

1. 下载 Release 里的 `HearBridge-1.5.3.elf`（或本分支 Actions 构建的 ELF）。
2. 用 ELF loader（9021）/ PS5Upload / Payload Manager 发送到 PS5。
3. 打开 `http://<PS5-IP>:6767`，在语言菜单选 **简体中文**。
4. 在 **设置 → 蓝牙适配器** 选择 Auto / 主机芯片 / USB 适配器；到 **耳机** 页面搜索并配对蓝牙耳机。
5. 如需 Tempest 3D Audio：给 ESP32-S3/S2 刷入 `HearBridge_USB_Sink_ESP32S3/S2.bin`，插到 PS5，在 PS5 设置 → 声音 → 音频输出 选 **USB 耳机 (PS5 Audio Sink)**。

完整说明见上游 [README.md](README.md) 与中文指南；本仓库保留上游 LICENSE/NOTICE 与原作者署名。

## 上游同步

本 fork 基于上游 `main` v1.5.3（X-F1REBALL-X/HearBridge-PS5）。翻译改动集中在 `src/web/i18n.json`（以及 `docs/index.html` 的语言名），不改动音频/蓝牙逻辑。