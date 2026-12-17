# Taskbar for macOS · macOS용 작업표시줄

[Latest release · 최신 버전](https://github.com/Dozziny/MacOS-Taskbar-Releases/releases/latest)

## English

**Taskbar 0.5.6 · Build 50** reduces background work while the taskbar is idle and opens the Network overview from the Ethernet icon. It runs on Apple Silicon Macs with macOS 13 or later.

### What changed

- **Network.** Click the Ethernet icon to see Wi-Fi, VPN, Firewall and other services together, even if System Settings last showed one connection. If Settings is open, General may appear briefly during navigation. Your network settings stay unchanged.
- **Desktop and Trash.** With desktop arrangement on, adding, renaming or removing items triggers a layout check. Taskbar also reacts to dragging icons and connecting drives. The Trash icon refreshes when items change. If macOS restricts notifications, move the pointer over the icon to check again.
- **Input and sound.** The input indicator, volume and mute icon respond to system changes even when the sound panel is closed. Switching audio outputs moves the volume controls to the new device.
- **App badges.** Taskbar groups repeated changes and checks again after 10 seconds of inactivity because some Dock versions do not send badge notifications. A new count may take a few seconds to appear.

### Install or update

On v0.5.0 or later, right-click an empty area of the taskbar and choose **Check for Updates…**. For a first install, download [MacOS_Windows11-Taskbar-v0.5.6-AppleSilicon.zip](https://github.com/Dozziny/MacOS-Taskbar-Releases/releases/download/v0.5.6/MacOS_Windows11-Taskbar-v0.5.6-AppleSilicon.zip), extract it and move **Taskbar.app** to **Applications**.

This build is ad hoc signed. If macOS asks for access again, open **Taskbar settings → Permissions** and review the affected features, including window control and Finder automation.

### Verification

All 961 core checks passed. We checked both display layouts and opened the Network overview from a closed Settings app and from an existing Ethernet detail view. In three 35-second runs per version with two off-screen taskbars, mean process CPU use went from **2.06% to 0.66%**. This test covers the tray and views. Actual use varies with the features you enable.

Short checks found no leaks in either version. Long-running memory use, incoming KakaoTalk and flow messages, and physical Bluetooth headset changes still need live testing.

## 한국어

**Taskbar 0.5.6 · 빌드 50**은 대기 중 반복 작업을 줄이고 유선 네트워크 아이콘에서 네트워크 첫 화면을 열도록 개선했습니다. macOS 13 이상을 사용하는 Apple Silicon Mac용입니다.

### 변경 사항

- **네트워크** — 마지막에 특정 연결의 상세 화면을 봤어도 유선 아이콘을 누르면 Wi-Fi, VPN, 방화벽과 다른 서비스가 한눈에 보입니다. 시스템 설정이 이미 열려 있으면 이동 중에 ‘일반’ 화면이 잠깐 보일 수 있습니다. 네트워크 설정값은 바뀌지 않습니다.
- **바탕화면과 휴지통** — 바탕화면 정렬을 켜면 항목을 추가·삭제하거나 이름을 바꿀 때 배치를 확인합니다. 아이콘 드래그와 드라이브 연결에도 반응합니다. 휴지통은 내용이 바뀔 때 아이콘을 갱신합니다. macOS가 변경 알림을 제한하면 아이콘에 마우스를 올려 다시 확인할 수 있습니다.
- **한영 표시와 소리** — 소리 패널을 닫아 둬도 입력기, 음량, 음소거 표시가 시스템 변경에 맞춰 갱신됩니다. 출력 기기를 바꾸면 새 기기의 음량을 표시합니다.
- **앱 알림 배지** — 연속된 변경을 한 번에 처리합니다. 일부 Dock 버전은 배지 변경을 알려주지 않아 알림이 없으면 10초 뒤 다시 확인합니다. 새 숫자가 표시되기까지 몇 초 걸릴 수 있습니다.

### 설치와 업데이트

v0.5.0 이상에서는 작업표시줄 빈 곳을 우클릭하고 **업데이트 확인…**을 누르세요. 처음 설치할 때는 [MacOS_Windows11-Taskbar-v0.5.6-AppleSilicon.zip](https://github.com/Dozziny/MacOS-Taskbar-Releases/releases/download/v0.5.6/MacOS_Windows11-Taskbar-v0.5.6-AppleSilicon.zip)을 내려받아 압축을 풀고 **Taskbar.app**을 **응용 프로그램** 폴더로 옮기세요.

임시 서명 빌드라 macOS가 권한을 다시 요청할 수 있습니다. **작업 표시줄 설정 → 권한**에서 창 제어, Finder 자동화 등 사용 중인 기능의 권한을 확인하세요.

### 검증 결과

핵심 검사 961개를 통과했습니다. 두 화면의 배치를 확인했고, 시스템 설정이 닫혀 있을 때와 이더넷 상세 화면이 열린 상태에서 네트워크 첫 화면으로 이동하는 동작을 확인했습니다. 화면 밖에 작업표시줄 두 개를 구성하고 버전별로 35초씩 3회 측정한 결과, 테스트 프로세스의 평균 CPU 사용률이 **2.06%에서 0.66%로** 줄었습니다. 작업표시줄 화면과 상태 표시 기능을 측정한 값이며 실제 사용량은 켜 둔 기능에 따라 달라집니다.

단기 검사에서는 두 버전 모두 메모리 누수가 검출되지 않았습니다. 장시간 실행 시 메모리 추이, 카카오톡·flow의 실제 메시지 수신과 블루투스 이어폰 연결·해제는 추가 확인이 필요합니다.
