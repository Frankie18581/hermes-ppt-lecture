# Hermes PPT Lecture

PPT 课件逐段讲解 — Hermes Agent 自定义 Skill。

## 功能

读取 PPT/PPTX 课件，按章节逐段讲解，用户控制节奏。讲解一段 → 暂停 → 用户说"继续"或提问。

区别于苏格拉底诘问法（主动提问探测盲区），此模式由用户掌控学习节奏，适合结构清晰、内容不深的课件。

## 安装

```bash
mkdir -p ~/.hermes/skills/ppt-lecture
cp SKILL.md ~/.hermes/skills/ppt-lecture/SKILL.md
```

重启 Hermes 即可自动加载。

## 触发方式

用户提供 PPT/PPTX 课件路径，要求"像老师一样讲解"时启用。
