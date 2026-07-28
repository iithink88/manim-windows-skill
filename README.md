# manim 技能分享包（Windows 版）

把「用 manim 做数学/概念讲解动画」的能力打包好，朋友拿到就能照着出片。

## 目录结构

```
manim-skill-share/
├── SKILL.md            # 技能本体：渲染约定、坑说明、工作流（必看）
├── 验证视频/
│   ├── TestScene.mp4   # 英文渲染验证（确认 manim 基本可用）
│   └── CjkTest.mp4     # 中文渲染验证（Microsoft YaHei 字体正常）
├── manim_venv/         # 本机已装好的虚拟环境（见下方「venv 使用说明」）
└── README.md           # 本文件
```

## 环境要求

- **系统**：Windows（已在本机 Windows + 无独显、纯 CPU 渲染验证）
- **Python**：系统 Python 3.11.5（路径 `C:\Program Files\Python311\python.exe`）
  - ⚠️ 不要用 managed 3.13，拿不到原生轮子，容易装失败
- **ffmpeg**：复用系统已有版本（gyan.dev 静态版，已在 PATH）
  - 验证：`ffmpeg -version` 有输出即可；没有就去 https://www.gyan.dev/ffmpeg/builds/ 下静态版，解压后把 `bin` 加入 PATH

## 快速开始（已带 venv 的情况）

若把 `manim_venv` 放在 `C:\Users\lenovo\manim_venv`（和本机相同路径），直接：

```bat
C:\Users\lenovo\manim_venv\Scripts\python.exe -m manim 你的场景.py 你的场景类名 -qm --media_dir C:\Users\lenovo\manim_output
```

- 画质：`-ql` 低清(快) / `-qm` 中清(默认) / `-qh` 高清 / `-qk` 4K
- 渲染产物：`manim_output\videos\<脚本名>\<分辨率>\<场景名>.mp4`
- 加 `-p` 渲染完自动打开

## 一键重装 manim（推荐给朋友，最稳）

venv 是**绑定本机绝对路径**的，换机器/换路径通常跑不起来。朋友在自己机器上按下面 3 步重装最快（约 2 分钟）：

```bat
REM 1. 用系统 Python 3.11.5 建 venv（别用 managed 3.13）
"C:\Program Files\Python311\python.exe" -m venv C:\Users\lenovo\manim_venv

REM 2. 走清华镜像装 manim（直连 PyPI 会超时！必须换源）
C:\Users\lenovo\manim_venv\Scripts\pip install -i https://pypi.tuna.tsinghua.edu.cn/simple manim

REM 3. 确认 ffmpeg 在 PATH
ffmpeg -version
```

装好后用上面的「快速开始」命令渲染即可。

## ⚠️ 关键坑（SKILL.md 里有完整版）

1. **禁用 Tex / MathTex**：本机没装 LaTeX（MiKTeX），用了会报错。普通文字用 `Text("...", font="Microsoft YaHei")`；简单公式用 `Text` + Unicode 上标（如 `a²`）。
2. **中文必须显式指定字体**：`Text("勾股定理", font="Microsoft YaHei")`，否则中文变方框。
3. **直连 PyPI 超时**：装 manim 必须走清华镜像（`-i https://pypi.tuna.tsinghua.edu.cn/simple`），否则装到一半超时失败。
4. **用系统 Python 3.11.5 而非 managed 3.13**：拿原生轮子最稳。
5. **ffmpeg 必须在 PATH**：报 `command ffmpeg not found` 就把 ffmpeg.exe 目录加进 PATH。
6. **CPU 渲染较慢**：复杂场景用 `-ql` 先验证，确认无误再用 `-qm` 出片。

## 验证视频说明

- `TestScene.mp4`：英文场景渲染结果，确认 manim 基本管线可用。
- `CjkTest.mp4`：中文场景渲染结果，确认 `font="Microsoft YaHei"` 下中文正常显示（无方框）。

拿到包后，先看 `SKILL.md`，再照「快速开始 / 一键重装」出片即可。
