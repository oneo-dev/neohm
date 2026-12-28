---
title: NeoHM 설치
description: macOS, Windows, Linux에 NeoHM을 다운로드하고 설치합니다.
group: 시작하기
order: 2
---

[GitHub Releases](https://github.com/oneo-dev/neohm/releases/latest)에서 NeoHM을 다운로드한 다음, 사용하는 시스템의 순서를 따르세요.

| 시스템 | 지원 환경 | 다운로드 |
| --- | --- | --- |
| macOS | macOS 13 이상, Apple Silicon과 Intel | `.dmg` |
| Windows | x64와 ARM64 | 설치 프로그램 `.exe` |
| Linux | x64와 ARM64 | `install.sh` 또는 `.deb` |

## macOS

1. `.dmg`를 열고 NeoHM을 응용 프로그램 폴더로 드래그합니다.
2. NeoHM은 Apple의 공증을 받지 않아 macOS가 첫 실행을 막습니다. 터미널에서 한 번만 허용하세요.

   ```sh
   xattr -dr com.apple.quarantine /Applications/NeoHM.app
   ```

3. 응용 프로그램에서 NeoHM을 엽니다. 아이콘은 Dock이 아니라 메뉴 막대에 나타납니다.

NeoHM이 [스스로 업데이트](updates.md)할 수 있도록 응용 프로그램 폴더에 그대로 두세요.

## Windows

1. 프로세서에 맞는 설치 프로그램 `.exe`를 실행합니다. x64(`amd64`라고도 합니다)와 ARM64가 있습니다.
2. 설치 프로그램에 서명이 없어 SmartScreen이 경고할 수 있습니다. **추가 정보**를 클릭한 다음 **실행**을 클릭하세요.
3. 시작 메뉴에서 NeoHM을 엽니다. 아이콘은 작업 표시줄의 트레이에 나타나며, 숨겨진 아이콘 사이에 있을 수도 있습니다.

## Linux

root가 아닌 일반 사용자로 터미널에서 실행하세요.

```sh
curl -fsSL https://github.com/oneo-dev/neohm/releases/latest/download/install.sh | sh
```

그런 다음 응용 프로그램 메뉴에서 NeoHM을 엽니다. 빠진 것이 있다고 스크립트가 알려 주면 함께 표시된 명령을 실행하세요.

트레이 아이콘에는 두 가지가 더 필요합니다.

- **AppIndicator 라이브러리**: `libayatana-appindicator3`이며, 기본으로 설치하지 않는 배포판도 있습니다.
- **GNOME을 쓰는 경우**: AppIndicator 확장 프로그램이 필요합니다. 없으면 GNOME이 트레이 아이콘을 표시하지 않습니다.

:::note[.deb 패키지]
Releases에는 컴퓨터의 모든 사용자를 위해 NeoHM을 설치하는 `.deb` 패키지도 있습니다. 이렇게 설치한 NeoHM은 스스로 업데이트하지 않으므로, 앱에서 업데이트하려면 `install.sh`를 사용하세요.
:::

## 다음 단계

[NeoHM을 Home Assistant에 연결하기](connect.md).
