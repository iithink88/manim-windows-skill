---
name: manim
description: 用 Manim（3Blue1Brown 数学动画引擎，社区版 manim）在本机生成讲解数学/概念的可视化动画视频（mp4）。当用户想要"做个动画讲解XX""用 manim 画一个XX""生成数学动画视频""把XX概念做成动画"时使用。
agent_created: true
---

# Manim 数学动画生成技能

在本机用 **社区版 `manim`**（ManimCommunity/manim）渲染数学/概念动画为 mp4。已预装在本机 venv 中，无需联网、无需显卡，纯 CPU 渲染。

## 环境与路径（本机已配置）

- **Python 解释器（含 manim）**：`C:\Users\lenovo\manim_venv\Scripts\python.exe`
- **ffmpeg**：已装在系统 PATH（`ffmpeg version 8.1.2`，gyan.dev 静态版），渲染直接可用。
- **场景脚本目录**（约定，可改）：`C:\Users\lenovo\manim_scenes\`
- **渲染产物目录**（约定，可改）：`C:\Users\lenovo\manim_output\`
  - 实际结构：`<media_dir>/videos/<脚本文件名>/<分辨率>/<SceneClassName>.mp4`
    - `<脚本文件名>` = 脚本去掉 `.py`（如 `demo.py` → 文件夹 `demo`）
    - `<分辨率>`：`-ql`→`480p15`、`-qm`→`720p30`、`-qh`→`1080p60`、`-qk`→`2160p60`
  - 例：`demo.py` 的 `Demo` 场景用 `-ql` 渲染后位于 `C:\Users\lenovo\manim_output\videos\demo\480p15\Demo.mp4`

## 渲染命令模板

```bash
"C:/Users/lenovo/manim_venv/Scripts/python.exe" -m manim <脚本.py> <SceneClassName> -qm --media_dir "C:/Users/lenovo/manim_output"
```

- `-ql` 低清(快) / `-qm` 中清(默认) / `-qh` 高清 / `-qk` 4K
- 加 `-p` 渲染完自动打开；CPU 机器用 `-qm` 或 `-ql` 即可
- 指定分辨率帧率：`-r 1920,1080 --fps 30`

## 场景脚本约定（重要坑）

1. **不要用 `Tex` / `MathTex`**：它们需要 LaTeX（本机未装 MiKTeX），会报错。
   - 普通文字用 `Text("...", font_size=48)`。
   - 简单公式可用 `MathTex` 仅当已装 LaTeX；当前环境**不装**，故一律用 `Text` 或手写图形。
2. **中文显示**：`Text` 需 CJK 字体，显式指定 `font="Microsoft YaHei"`（Windows 自带雅黑），否则中文会成方框。
   ```python
   Text("二次函数图象", font="Microsoft YaHei", font_size=40)
   ```
3. 常用原语：`Circle / Square / Rectangle / Line / Arrow / Axes / FunctionGraph / Tex(禁用) / Text`。
4. 动画：`Create / Write / Transform / FadeIn / FadeOut / self.play(x.animate.shift/scale/rotate)`。

## 标准工作流

1. 把用户要讲的"概念/例题"转成 manim 场景脚本，写入 `C:\Users\lenovo\manim_scenes\<名字>.py`。
2. 用上面的渲染命令渲染（先用 `-ql` 快速预览，确认无误再 `-qm` 出片）。
3. 渲染成功后，mp4 在 `--media_dir` 下；告知用户路径并可用 present_files 展示。
4. 若渲染报错：先读完整报错——90% 是 LaTeX（用了 Tex/MathTex）或字体缺失，回到上面两条约定修正。

## 示例：画一个会填充的圆 + 中文标签

```python
from manim import *

class Demo(Scene):
    def construct(self):
        c = Circle().set_fill(BLUE, opacity=0.5).set_stroke(BLUE_E, width=4)
        t = Text("圆的面积", font="Microsoft YaHei", font_size=40)
        t.next_to(c, DOWN, buff=0.4)
        self.play(Create(c))
        self.play(Write(t))
        self.wait(1)
```

渲染：`"C:/Users/lenovo/manim_venv/Scripts/python.exe" -m manim demo.py Demo -ql --media_dir "C:/Users/lenovo/manim_output"`

## 已知限制

- 本机无独显、CPU 渲染，复杂场景较慢（中清几十秒到几分钟）；先用 `-ql` 验证。
- 无 LaTeX：不能渲染标准数学公式排版，需用 `Text` 或组合图形近似。
- ffmpeg 必须留在 PATH；若某环境报 "command ffmpeg not found"，需把 `ffmpeg.exe` 所在目录加入 PATH。
