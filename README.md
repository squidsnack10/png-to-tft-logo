# PNG → TFT Logo 素材生成器

把**透明背景的 PNG logo** 一键转换成 STM32 + ST7789 等 TFT 屏可直接显示的
**C 数组素材**（真彩色、抗锯齿、等比不变形、可旋转）。

## 这是什么

一个 Python 素材管线 + 配套 Agent Skill：

- `ds_whale_gen.py` — 转换脚本（Python + Pillow）
- `SKILL.md` — Agent Skill 定义（给 AI 助手用的操作指南；安装到
  `~/.agents/skills/png-to-tft-logo/` 或项目 `.dsh/skills/` 后，
  AI 可直接按此技能帮你处理 logo）

## 效果

- **真彩色**：保留原图多色（RGB565 直接发色），不再只是纯色轮廓
- **抗锯齿**：半透明边缘预混合到白底 → 边缘光滑无锯齿
- **等比不变形**：任意宽高比 logo 缩放居中（不会压扁/拉长）
- **可旋转**：配套 MCU 端 `LCD_BlitRotated()` 实时旋转绘制（F407 FPU 逐像素采样）
- 附带**预览图**：先看白底效果再烧录

## 用法

```bash
# 安装依赖（任选其一）
pip install Pillow

# 转换 logo
python ds_whale_gen.py "D:\你的logo.png"
```

输出（当前目录）：

| 文件 | 说明 |
|:---|:---|
| `whale_src.h` | RGB565 C 数组（高字节在前，1px = 2 字节），可直接 include 进工程 |
| `ds_whale_preview.png` | 白底真彩色预览图 |
| `font_gray*.h` | 配套文字字库（可选，改脚本 `CHARSET` 后生成） |

## 素材要求

- PNG + **透明背景**（本体不透明、背景 alpha=0；白底图先抠白成透明）
- 分辨率尽量大（≥200px），越大边缘越平滑

## MCU 端快速接入（ST7789 示例）

```c
#include "whale_src.h"
/* 静态显示 */
LCD_SetWindow(x, y, x + WHALE_SRC_W - 1, y + WHALE_SRC_H - 1);
/* 逐像素发 Whale_Src 数据（高字节先） */
/* 旋转显示（开机动画） */
LCD_BlitRotated(x, y, 108, 108, Whale_Src, WHALE_SRC_W, WHALE_SRC_H, angle);
```

完整可运行工程示例（按键/LED + SECUR logo 开机动画，固件约 21KB）：
见 STM32F407ZGT6 工程（另存）。

## 常见问题

- **变形**：确保脚本按等比缩放（`scale=min(W/w, H/h)` + 居中）
- **变纯色**：用了旧版只取 alpha 的脚本 → 本版保留 RGB + 预混合
- **白底没抠**：背景 alpha 全 255 → 先抠成透明
- **边缘锯齿**：提高源图分辨率

## License

MIT（如需要，可自行添加 LICENSE 文件）
