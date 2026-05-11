# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 对话语言

- 与用户交流时**默认使用简体中文**（解释、步骤、总结、错误说明、提交说明等）。
- 若用户明确要求其它语言，再切换。
- 代码里的变量名、API、以及 `pomodoro.html` 里已有的英文注释可保持英文，不必强行翻译；新增注释按用户习惯即可。

## Project overview

A single-file Pomodoro timer (番茄钟) web app — `pomodoro.html`. No build step, no dependencies. Open the file directly in a browser to run it.

## Architecture

- **CSS custom properties** (`:root` block) define the full dark theme: colors, glow effects, and the break-mode accent. Tweak these to re-theme the app.
- **Timer engine** uses `performance.now()`-based elapsed tracking (not `setInterval` decrement), so the countdown stays accurate even when the tab is backgrounded.
- **State persistence** via `localStorage` (`pomodoro_state` key): completed session count, today's count, and date key for daily reset.
- **Audio feedback** uses the Web Audio API to synthesize chimes and click sounds — no audio files needed.
- **Three timer modes** configured in the `CONFIG` object: `work` (25 min), `shortBreak` (5 min), `longBreak` (15 min), with `longBreakInterval` (every 4 work sessions).
- **SVG ring progress** driven by `stroke-dashoffset` on a circle with circumference ~804.25 (`2 * PI * 128`).
