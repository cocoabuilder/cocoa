<p align="center"><img src="assets/cocoa-logo.png" width="96" alt="Cocoa"></p>

<h1 align="center">코코아빌더 Cocoa Builder</h1>

<p align="center"><b>일은 코코아에 맡기고, 확인은 휴대폰으로.</b><br>
여러 AI 코딩 에이전트를 한 화면에서 돌리고, 자리를 떠난 뒤에도 휴대폰에서 이어서 확인하고 지시하세요.</p>

<p align="center">
<a href="https://github.com/cocoabuilder/cocoa/releases/latest"><img src="https://img.shields.io/github/v/release/cocoabuilder/cocoa?label=release&labelColor=333333&color=FFE100" alt="최신 판"></a>
<a href="https://cocoabuilder.app/install/"><img src="https://img.shields.io/badge/macOS%20%7C%20Windows%20%7C%20WSL%20%7C%20Linux-333333" alt="macOS, Windows, WSL, Linux"></a>
<a href="https://cocoabuilder.app"><img src="https://img.shields.io/badge/open%20beta-free-3DA639?labelColor=333333" alt="지금은 전체 무료 베타"></a>
</p>

<h3 align="center"><a href="https://cocoabuilder.app/get/mac?from=github">Mac 받기</a> &nbsp;·&nbsp; <a href="https://cocoabuilder.app/get/windows?from=github">Windows 받기</a> &nbsp;·&nbsp; <a href="#설치--install">명령 한 줄로 설치</a></h3>

<p align="center"><a href="https://cocoabuilder.app">cocoabuilder.app</a> · <a href="#english">English</a> · <a href="CHANGELOG.md">변경 기록</a> · <a href="https://github.com/cocoabuilder/cocoa/issues/new/choose">버그 신고·기능 제안</a></p>

<p align="center"><img src="assets/banner-ko.jpg" width="760" alt="비 오는 줄, 모르셨죠? 이제 모니터 앞을 지키지 마세요. 일은 코코아에 맡기고, 확인은 휴대폰으로."></p>

> **이 저장소는 코코아의 공개 창구입니다.** 버그 신고, 기능 제안, 새 소식을 여기서 받습니다.
> 코코아의 제품 소스 코드는 이 저장소에 없으며 공개하지 않습니다.

---

## 설치 · Install

명령 한 줄이면 최신 판이 설치됩니다. 로그인도, 관리자 비밀번호도 필요 없습니다.<br>
One command installs the newest version. No sign-in and no administrator password.

### macOS

```bash
curl -fsSL https://cocoabuilder.app/install.sh | sh
```

### Windows (PowerShell)

```powershell
irm https://cocoabuilder.app/install.ps1 | iex
```

### WSL

```bash
curl -fsSL https://cocoabuilder.app/install.sh | sh
```

WSL 터미널에서 실행하면 윈도우 앱으로 설치되고, 앱 안에서 WSL을 그대로 엽니다.<br>
Run it in your WSL terminal. It installs the Windows app, which opens WSL directly.

### Linux (베타 · beta)

```bash
curl -fsSL https://cocoabuilder.app/install.sh | sh
```

x64 AppImage를 설치합니다(우분투 24.04에서 확인). `cocoa-plant` 로 실행하세요. 처음 켤 때 «WSL 을 찾지 못했습니다» 창이 뜨면 «다시 보지 않기»를 누르면 됩니다.<br>
Installs the x64 AppImage (checked on Ubuntu 24.04). Start it with `cocoa-plant`. If a notice about WSL appears on first launch, choose the second button to dismiss it for good.

### 설치 파일 · Installers

| 컴퓨터 · Computer | 최신 판 받기 · Latest |
|---|---|
| macOS 12+ · Apple silicon | [Cocoa for Mac (DMG)](https://cocoabuilder.app/get/mac?from=github) |
| macOS 12+ · Intel | [Cocoa for Mac, Intel (DMG)](https://cocoabuilder.app/get/mac-intel?from=github) |
| Windows 10 · 11 (x64) | [Cocoa for Windows (EXE)](https://cocoabuilder.app/get/windows?from=github) |
| Linux x64 (베타 · beta) | [Cocoa for Linux (AppImage)](https://cocoabuilder.app/get/linux?from=github) |

- 설치 명령은 받은 파일이 저희가 올린 그대로인지 확인한 뒤에만 설치합니다. 맥은 애플 공증 서명을, 윈도우와 리눅스는 SHA-512 값을 견줍니다. 내용은 [install.sh](https://cocoabuilder.app/install.sh) · [install.ps1](https://cocoabuilder.app/install.ps1) 에서 볼 수 있습니다.<br>The commands install only after checking the file: Apple notarization on macOS, SHA-512 on Windows and Linux.
- 코코아가 켜져 있으면 앱을 끄지 않고 멈춥니다. 앱을 종료한 뒤 다시 실행해 주세요.<br>If Cocoa is running, the command stops without closing it. Quit the app and run it again.
- 윈도우에서 EXE로 설치할 때 «PC 보호» 화면이 뜨면 «추가 정보 → 실행»을 눌러 주세요.<br>If Windows shows a SmartScreen notice for the EXE, choose “More info”, then “Run anyway”.

**휴대폰 · Phone** — iPhone용 코코아모바일은 1월 초 출시 예정입니다. Cocoa Mobile for iPhone is planned for early January.

## 휴대폰에서 이렇게 이어서 해요

<table>
<tr>
<td align="center" width="33%"><img src="assets/phone-room.gif" width="240" alt="휴대폰 대화방에서 AI에게 시험 결과를 다시 보여 달라고 하는 장면"><br><b>대화방처럼 이어서 지시</b><br>컴퓨터에서 맡긴 일을 휴대폰에서 이어 보고, 한 줄로 다음 일을 시킵니다.</td>
<td align="center" width="33%"><img src="assets/phone-voice.gif" width="240" alt="휴대폰에서 말로 지시를 보내는 장면"><br><b>말로 지시</b><br>눌러서 말하면 글로 바뀌어 그 칸의 AI에게 갑니다.</td>
<td align="center" width="33%"><img src="assets/phone-photo.gif" width="240" alt="휴대폰에서 화면 사진을 보내고 AI가 보고 답하는 장면"><br><b>사진 보내고 묻기</b><br>화면을 찍어 보내면 AI가 보고 답합니다.</td>
</tr>
</table>

## 코코아는 이런 앱이에요

| | 앱 | 하는 일 |
|---|---|---|
| 컴퓨터 | **코코아플랜트** (macOS · Windows · Linux 베타) | 한 창을 최대 아홉 칸으로 나눠 칸마다 다른 AI를 띄웁니다. 앱 안 브라우저에서 고칠 곳을 누르면 그 부분이 AI에게 보낼 글에 담깁니다. |
| 휴대폰 | **코코아모바일** (iPhone) | 컴퓨터에서 맡긴 대화를 휴대폰에서 이어 확인하고 지시합니다. 말로 지시하고, 승인이 필요한 일도 휴대폰에서 처리합니다. |

<p><img src="assets/ai-claude.svg" height="36" alt="Claude Code">&nbsp;&nbsp;<img src="assets/ai-openai.svg" height="36" alt="Codex">&nbsp;&nbsp;<img src="assets/ai-googlegemini.svg" height="36" alt="Gemini CLI">&nbsp;&nbsp;<img src="assets/ai-opencode.svg" height="36" alt="OpenCode"></p>

- 연결할 수 있는 AI: **Claude Code · Codex · Gemini CLI · OpenCode** — 쓰던 계정으로 로그인만 하면 됩니다.
- 칸 안에서 `cocoa` 명령으로 칸 나누기, 다른 칸에 일 넘기기, 웹 열기를 합니다. AI도 같은 명령을 씁니다.
- 껐다 켜도 칸 배치와 대화가 그대로 남습니다.

## 요금

지금은 전체 무료 베타테스트 중이라 모든 기능을 무료로 씁니다. 유료 전환은 30일 전에 미리 알려 드립니다.

## 문제를 알려 주실 때

- **버그·기능 제안**: [이슈 열기](https://github.com/cocoabuilder/cocoa/issues/new/choose) — 양식에 판 번호와 기기를 적어 주시면 빨리 찾습니다.
- **보안 취약점**: 공개 이슈 말고 [비공개 신고](https://github.com/cocoabuilder/cocoa/security/advisories/new)로 보내 주세요. 자세한 내용은 [SECURITY.md](SECURITY.md).
- 화면을 붙일 때는 계정·토큰·비밀번호·회사 코드가 보이지 않게 가려 주세요.

## 법적 고지

© 2026 Knilnadda Co. (큰일났다 컴퍼니). All rights reserved.
코코아빌더·코코아플랜트·코코아모바일 사용은 [이용약관](https://cocoabuilder.app/terms)과 [개인정보 처리방침](https://cocoabuilder.app/privacy)을 따릅니다. 이 저장소의 글은 공개되어 있지만, 오픈소스 라이선스를 부여하지 않습니다.

---

## English

<p align="center"><img src="assets/banner-en.jpg" width="760" alt="It's raining. You'd have missed it. Run nine agents on one screen, and keep them moving from your phone after you walk away."></p>

**Run nine coding agents on one screen, and keep them moving from your phone after you walk away.**

> **This repository is Cocoa's public channel** for bug reports, feature requests and release notes.
> Cocoa's product source code is not in this repository and is not open source.

<table>
<tr>
<td align="center" width="33%"><img src="assets/phone-room.gif" width="200" alt="Continuing a conversation with an agent on the phone"><br><b>Pick up the chat</b></td>
<td align="center" width="33%"><img src="assets/phone-voice.gif" width="200" alt="Sending a voice instruction from the phone"><br><b>Talk to it</b></td>
<td align="center" width="33%"><img src="assets/phone-photo.gif" width="200" alt="Sending a screenshot and getting an answer"><br><b>Send a photo, ask</b></td>
</tr>
</table>

- **Cocoa Plant** (macOS · Windows · Linux beta) — split one window into up to nine panes and run a different agent in each. Click an element in the built-in browser and it lands in your prompt.
- **Cocoa Mobile** (iPhone) — pick up the conversations you started on your computer, by text or voice. Planned for early January.
- Supported agents: **Claude Code · Codex · Gemini CLI · OpenCode**.
- Install: [one command for macOS, Windows, WSL or Linux](#설치--install), or download from [cocoabuilder.app](https://cocoabuilder.app/en/install/).
- Everything is free during the open beta. We will tell you 30 days before paid plans start.
- Report a bug or request a feature: [open an issue](https://github.com/cocoabuilder/cocoa/issues/new/choose). Report security issues privately: [SECURITY.md](SECURITY.md).

© 2026 Knilnadda Co. All rights reserved. Use of Cocoa is governed by the [Terms of Service](https://cocoabuilder.app/terms).
