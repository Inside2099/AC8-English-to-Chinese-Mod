# AC8-English-to-Chinese-Mod

《ACE COMBAT 8》英译简体中文 Mod：以**英文原文为首要依据**重译的简体中文文本替换包，力求中文对白与英语配音一致。

- 作者：Inside2099
- 项目地址：https://github.com/Inside2099/AC8-English-to-Chinese-Mod

## 项目简介

- 英文原文是唯一首要翻译依据；日文、官方中文与上下文只用于辅助核对，重点检查增译漏译、人物与对象、否定、数量、时态、语气、问句与陈述、专名和呼号。
- 对白、无线电、简报、教程、菜单与装备说明使用重译后的简体中文，尽量让译文贴合英配原意与口吻。
- 翻译时参考了 A9AF 风格：战斗 HUD、装备简称、机体名、呼号、舰名等小尺寸标牌保留英文原文（如 `SPD`、`ALT`、`GUN`、`MSL`、`4AAM`、`MIRAGE 2000-5`、`TASHA`、`PROFESSOR`、`ENDURANCE`），避免中文字数过多导致挤压、截断或乱码。

## 翻译规模与制作方式

- 全表共 **46,825 条**唯一文本、**56,694 个**文本槽位。
- 最终有 **43,106 条**相对原官方中文进行了修改或重译（约 92.1%），累计留下 **34,875 次**逐条修订记录。
- 全表经过 **三遍完整审核**：逐条对照英文原文，反复查漏补缺，力求译文准确、完整并对得上英配。
- 制作过程使用 **GPT 6.3 Astra**、**GPT 6.1 Sol** 与 **DeepSeek V4.1** 协助完成初译、对照与多轮审校。
- 导出的 PAK 内含 `CP_M.dat`、`ON_M.dat`、`CP_Cmn.dat`、`ON_Cmn.dat` 四个文本资源。

## 下载

- 推荐在 GitHub 仓库的 **Releases** 页面下载发布包。
- 也可直接下载仓库中的 `dist/AC8-English-to-Chinese-Mod_P.pak`。

> 如果觉得本项目对你有帮助，欢迎点一个免费的 Star 支持一下。

## 安装

需要准备：

- PC 版《ACE COMBAT 8》（版本 1.1.2.0）。
- UE4SS 与 AC8 Mod Loader 1.3.1（本 Mod 不包含 Loader、DLL 或游戏本体文件，需自行准备）。
- 本 Mod 仅限离线单人模式使用。

步骤：

1. 退出游戏。
2. 将下载的 `AC8-English-to-Chinese-Mod_P.pak` 放入：
   `Game\Binaries\Win64\ue4ss\Mods\IoStoreLoaderMod\AC8-English-to-Chinese-Mod\`
   （在 `IoStoreLoaderMod` 下新建 `AC8-English-to-Chinese-Mod` 文件夹，把 PAK 放进去即可。）
3. 打开 ACE8 Mod Launcher，在 Mods 页面启用本 Mod。若你同时装了其他汉化包，请只保留这一份汉化，不要同时启用多份。
4. 用 ACE8 Mod Launcher 以 **Modded** 模式启动游戏，在游戏内把语言设为简体中文。
5. 可在 `IoStoreLoaderMod\AC8IoStoreLoader.log` 中确认本 Mod 的 PAK 已挂载。

> 安装过程中如果遇到困难，可以询问 AI 工具，或直接把安装流程交给 AI 工具协助处理。

## 卸载

- 退出游戏，在 ACE8 Mod Launcher 的 Mods 页面关闭本 Mod，或删除 `IoStoreLoaderMod\AC8-English-to-Chinese-Mod` 文件夹即可。

## 注意事项

- 仅支持离线单人，请勿在联机模式加载。
- 本仓库不包含游戏本体、原始 PAK/IOStore 文件、可执行文件、UE4SS 或 Mod Loader DLL。
- HUD 标牌、装备简称、机体名、呼号等保留英文原文是刻意设计，并非漏翻。
- 若游戏版本更新导致 Mod Loader 或文本资源不匹配，本 Mod 可能需要重新适配。

## 作者与反馈

- GitHub：Inside2099
- 项目地址：https://github.com/Inside2099/AC8-English-to-Chinese-Mod
- 发现漏译、错译或显示问题，欢迎在 Issues 中反馈。

## 免责声明

本项目为非官方社区作品，与 Bandai Namco Entertainment 及其他原厂无关。《ACE COMBAT 8》的游戏本体、原始资源及相关版权归原权利方所有。
