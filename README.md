# Taskbar for macOS · macOS용 작업표시줄

[Latest release · 최신 버전](https://github.com/Dozziny/MacOS-Taskbar-Releases/releases/latest)

## English

**Taskbar 0.5.7 · Build 51** fixes a shortcut conflict that could lock your Mac when you pressed **Alt+L** in a remote session.

### What changed

- While **Microsoft Remote Desktop, Apple Remote Desktop, Screen Sharing, Jump Desktop or TeamViewer** is in front, Taskbar leaves **Alt (Option)**, **Alt+L** and **Alt+E** to that app. Taskbar won’t open Start, lock your Mac or open Finder. This includes the client’s connection list.
- If you hold Alt+L or Alt+E while switching into a remote app, releasing the keys won’t trigger the pending Mac action.
- When you return to another Mac app, only the shortcuts you had enabled resume. If you disabled them as a workaround, you can turn them back on in **Taskbar settings → General**.

### Install or update

On Taskbar 0.5.0 or later, right-click an empty area of the taskbar and choose **Check for Updates…**. For a first install on an Apple Silicon Mac running macOS 13 or later, download [MacOS_Windows11-Taskbar-v0.5.7-AppleSilicon.zip](https://github.com/Dozziny/MacOS-Taskbar-Releases/releases/download/v0.5.7/MacOS_Windows11-Taskbar-v0.5.7-AppleSilicon.zip), extract it and move **Taskbar.app** to **Applications**.

This build is ad hoc signed. If macOS asks for access again, open **Taskbar settings → Permissions** to review the affected features.

### Verification

All 961 core checks and 46 shortcut checks passed. We simulated switching between local and remote apps and verified that macOS released and restored temporary test shortcuts. We did not send keystrokes to a live Windows session. Your remote client’s keyboard settings still determine what Windows receives.

## 한국어

**Taskbar 0.5.7 · 빌드 51**에서 원격 작업 중 **Alt+L**을 누르면 Mac 화면이 잠길 수 있던 문제를 수정했습니다.

### 변경 사항

- **Microsoft Remote Desktop, Apple Remote Desktop, 화면 공유, Jump Desktop, TeamViewer**가 앞에 있으면 Taskbar가 **Alt(Option) 단독, Alt+L, Alt+E**에 반응하지 않습니다. 시작 메뉴 열기, Mac 화면 잠금, Finder 열기를 일시 중지합니다. 원격 앱의 연결 목록에서도 적용됩니다.
- Alt+L이나 Alt+E를 누른 채 원격 앱으로 전환했다가 키를 떼도 Mac이 잠기거나 Finder가 열리지 않습니다.
- 다른 Mac 앱으로 돌아오면 기존에 켜 둔 단축키만 다시 동작합니다. 충돌 때문에 꺼 두었다면 **작업 표시줄 설정 → 일반**에서 다시 켤 수 있습니다.

### 설치와 업데이트

Taskbar 0.5.0 이상에서는 작업표시줄 빈 곳을 우클릭하고 **업데이트 확인…**을 누르세요. 처음 설치할 때는 [MacOS_Windows11-Taskbar-v0.5.7-AppleSilicon.zip](https://github.com/Dozziny/MacOS-Taskbar-Releases/releases/download/v0.5.7/MacOS_Windows11-Taskbar-v0.5.7-AppleSilicon.zip)을 내려받아 압축을 풀고 **Taskbar.app**을 **응용 프로그램** 폴더로 옮기세요. macOS 13 이상을 사용하는 Apple Silicon Mac용입니다.

임시 서명 빌드라 macOS가 권한을 다시 요청할 수 있습니다. **작업 표시줄 설정 → 권한**에서 해당 기능의 권한을 확인하세요.

### 검증 결과

핵심 검사 961개와 단축키 검사 46개를 통과했습니다. 로컬 앱과 원격 앱 사이의 전환을 모의로 재현해 macOS에서 임시 테스트용 단축키 등록이 해제되고 복원되는 것을 확인했습니다. 실제 Windows 세션에는 키를 보내지 않았습니다. Windows에서 받는 키는 원격 앱의 키보드 설정에 따라 달라질 수 있습니다.
