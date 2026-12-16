# EDA Replatform · Preview 5

**EDA Replatform** is a free desktop app for analog and mixed-signal IC design on Apple Silicon Macs and Windows x64. Draw a schematic, simulate it on your own computer with ngspice and inspect waveforms, spectra and measurements in one window.

- **Schematic editing** with familiar Virtuoso-style shortcuts, unlimited undo and saved revisions. Each result stays tied to the revision that produced it.
- **Local simulation.** OP, DC, AC, transient and noise analyses run with your own ngspice installation. Your circuits are not uploaded anywhere.
- **Waveforms and spectra.** Cursors, a waveform calculator, FFT and PSD, plus sigma-delta measurements such as SNDR and ENOB.
- **Bring your own process.** No PDK or process model is included. You can point the app at a PDK installed on your own machine. Results outside a verified range are labelled as reference only.
- **AI assistant (Mac).** Ask the built-in chat to measure or edit a circuit. Every change waits for your approval and can be undone. Private projects are protected by a filter that masks model data, paths and keys.
- **Signed updates.** The app checks for new versions and verifies each update before installing.

This is a preview. Results come from an independent simulator and are not a substitute for foundry sign-off. Each release lists its scope and known limits in the release notes. Installers, update files, the license and third-party notices are published here. Source code is not.


[한국어](#한국어) · [English](#english) · [Downloads](https://github.com/Phjrab/eda-replatform-releases/releases)

## 한국어

회로도를 편집하고 내 컴퓨터의 ngspice로 해석한 뒤 원본 파형과 측정값을 비교하는 데스크톱 앱입니다. 처음에는 **RC low-pass** 예제로 설치 상태를 확인해 보세요.

| 사용 환경 | 처음 설치할 파일 | 계산에 필요한 도구 |
| --- | --- | --- |
| Apple Silicon Mac | `.dmg` | ngspice |
| Windows x64 | `.exe` 설치 프로그램 | ngspice 콘솔 버전 |

### 다운로드와 무결성 확인

1. [공식 배포 목록](https://github.com/Phjrab/eda-replatform-releases/releases)에서 `v0.5.0-preview.5`를 찾아 설치 파일과 같은 버전의 `SHA256SUMS`를 받습니다. `.app.tar.gz`, `.sig`, `latest.json`은 업데이트용입니다.
2. 터미널 또는 PowerShell에서 다운로드 폴더로 이동합니다. 아래 예시의 파일명을 실제로 받은 파일명으로 바꿔 실행하고 같은 이름의 항목과 SHA-256 전체를 비교합니다.
   - Mac에서 `shasum -a 256 "installer.dmg"`
   - Windows에서 `Get-FileHash -Algorithm SHA256 -LiteralPath ".\installer.exe"`
3. 파일이 목록에 없거나 해시가 다르면 실행하지 마세요. 출처를 다시 확인하고 같은 버전의 파일을 다시 받으세요. 해시가 일치해도 배포처를 신뢰할 수 있어야 합니다.

### 설치와 첫 실행

**Mac**에서 디스크 이미지를 열고 EDA Replatform을 응용 프로그램 폴더에 복사합니다. Finder에서 디스크 이미지를 꺼낸 뒤 복사한 앱을 엽니다. 이 시험판에는 Apple Developer ID 서명과 공증이 없습니다. 출처와 해시를 확인했고 개발자 확인 경고만 뜬다면 [Apple 안내](https://support.apple.com/en-us/102445)에 따라 **시스템 설정 → 개인정보 보호 및 보안 → 보안**에서 해당 앱의 **그래도 열기**를 선택하고 확인합니다.

**Windows**에서 설치 프로그램을 실행하고 설치 마법사를 따릅니다. 이 시험판에는 Windows 게시자 서명이 없습니다. 출처와 해시를 확인했고 [SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation)에서 평판 경고만 뜬다면 **추가 정보**를 눌러 파일명을 확인한 뒤 **실행**을 선택할 수 있습니다.

손상이나 악성 코드 경고가 뜨거나 기기 정책이 실행을 차단하면 중단하세요. 보안 설정을 끄지 마세요.

### 외부 도구와 첫 계산

- **Mac**에서 Homebrew를 사용한다면 [ngspice](https://formulae.brew.sh/formula/ngspice)를 `brew install ngspice`로 설치하세요. 필요하면 [KLayout](https://formulae.brew.sh/cask/klayout)도 `brew install --cask klayout`으로 설치할 수 있습니다.
- **Windows**에서는 [ngspice의 공식 다운로드](https://ngspice.sourceforge.io/download.html)에서 64비트 안정판 전체를 받아 압축을 풉니다. `ngspice_con.exe`와 초기화 파일, 코드 모델의 폴더 구조를 유지하세요. [KLayout](https://www.klayout.de/build.html)은 선택 사항입니다. 앱을 다시 열고 **Windows 도구 → 도구 다시 확인**에서 경로와 버전을 확인합니다.
- 실제 계산에는 ngspice가 필요합니다. 앱이 찾지 못하면 `NGSPICE_BIN`을 실행 파일의 전체 경로로 설정하고 그 환경에서 앱을 다시 여세요. 이상적 ΣΔ 예제는 XSPICE가 필요합니다.
- **새 RC 회로**에서 **Run**을 누르고 **Waveforms**의 출력 신호에서 주파수에 따른 이득과 위상을 확인합니다. R1을 바꾸고 적용하면 이전 파형은 과거 입력의 결과가 됩니다. 다시 **Run**을 눌러 변화한 응답을 확인하고 **저장**으로 사본을 보관하세요.

### Mac에서 채팅으로 측정하기

호환되는 서명된 Codex CLI를 설치했다면 **새 RC 회로**에서 값을 바꾸기 전에 **Codex 채팅 → 연결**을 누르세요. 로그인이 필요하면 브라우저에서 직접 완료하세요. 목록에서 이상적 2차 ΣΔ 예제의 OSR 대역 SNDR 측정 질문을 선택하고 **전송 내용 확인**에서 질문과 절차를 읽은 뒤 **질문 보내기**를 누릅니다.

답변이 끝나면 **ΣΔ 측정 검토**를 펼치세요. **거절**을 누르면 계산을 시작하지 않습니다. 같은 질문을 다시 보내면 새로 검토할 수 있습니다. **한 번 승인**을 누르면 연결을 닫고 별도 예제를 로컬에서 계산하거나 검증된 결과를 다시 사용합니다. **실제 파형과 스펙트럼**에서 입력과 DAC 출력, 전력 스펙트럼 밀도를 볼 수 있습니다. 전체 눈금 사인 조건을 선언하지 않아 ENOB는 미평가로 표시됩니다. 측정값은 외부로 전송하지 않습니다.

### 업데이트와 복구

Preview 4에서는 설치 파일로 직접 업그레이드하세요. Preview 5는 창 위쪽 도구 모음 바로 아래의 **업데이트 → 업데이트 확인**에서 안정 채널을 조회합니다. 시험판은 목록에 보이지 않을 수 있으므로 원하는 버전은 공식 배포 목록에서도 확인하세요.

회로와 원문을 저장하고 계산기·스펙트럼·실험 조건도 별도로 저장하세요. 대상 버전을 확인한 뒤 저장 확인 및 설치 동의란을 체크하고 **다운로드 및 설치**를 누릅니다. 앱은 업데이트 파일의 서명과 대상 버전을 검증합니다. 설치 중 강제로 닫지 마세요. Windows는 설치 때 앱이 종료될 수 있습니다. Mac은 설치 완료 안내가 뜨면 직접 앱을 종료하세요. 두 환경 모두 앱을 직접 다시 열고 버전과 저장한 회로를 확인하세요.

검증 실패 시 설치를 중단하고 기존 버전과 데이터를 확인하세요. 시작되지 않으면 먼저 작업 사본을 백업하고 공식 배포 목록에서 이전에 동작한 버전을 받아 해시를 확인한 뒤 설치하세요. 기존 데이터를 삭제하지 말고 회로 사본으로 호환성을 점검하세요. 자동 롤백은 제공하지 않습니다.

### 범위와 이용 조건

- Windows의 AI 채팅은 다음 업데이트에서 제공할 예정입니다. Mac에서는 일부 교육용 회로의 지정된 질문만 보낼 수 있습니다. 비공개 프로젝트에서는 채팅을 사용할 수 없습니다.
- PDK와 공정 모델은 포함하지 않습니다. 레이아웃 검증에는 도구와 규칙의 별도 연결 설정이 필요합니다. 이 시험판에서는 KLayout만 설치해도 자동 검증이 활성화되지는 않습니다.
- 비공개 소스의 무료 시험판입니다. 재배포 및 역공학 제한, 관련 예외와 무보증 조건은 동봉된 `LICENSE`를 확인하세요. 제3자 구성요소에는 `THIRD_PARTY_NOTICES`의 조건이 적용됩니다. 중요한 설계는 원본을 보관하고 결과를 독립적으로 검증하세요.

## English

Edit a schematic, run ngspice on your computer and compare measurements against the original waveforms. Start with **RC low-pass** to check your installation.

| Platform | First installation | Simulation tool |
| --- | --- | --- |
| Apple Silicon Mac | `.dmg` | ngspice |
| Windows x64 | `.exe` installer | ngspice console |

### Download and verify

1. Find `v0.5.0-preview.5` in the [official releases](https://github.com/Phjrab/eda-replatform-releases/releases). Download the installer for your platform and `SHA256SUMS` from that same release. The updater uses `.app.tar.gz`, `.sig` and `latest.json`.
2. In Terminal or PowerShell, go to the download folder. Substitute the actual filename below and compare the full SHA-256 digest with the entry for that file.
   - On Mac, run `shasum -a 256 "installer.dmg"`.
   - On Windows, run `Get-FileHash -Algorithm SHA256 -LiteralPath ".\installer.exe"`.
3. Stop if the filename is missing or the digest differs. Check the source before downloading again. A matching digest alone cannot establish trust in the source.

### Install and open

**Mac** — Open the disk image. Copy EDA Replatform into Applications, eject the image in Finder and open the copy. This preview has no Apple Developer ID signature or notarization. If you trust the source, the digest matches and macOS only warns about an unidentified developer, follow [Apple’s instructions](https://support.apple.com/en-us/102445). In **System Settings → Privacy & Security → Security**, choose **Open Anyway** for this app and confirm.

**Windows** — Run the installer and follow the wizard. This preview has no Windows publisher signature. If you trust the source, the digest matches and [SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) only warns about reputation, select **More info**, verify the filename and use **Run anyway** if available.

Stop on malware or damage warnings, or if device policy blocks the app. Leave system security settings enabled.

### Set up tools and run your first circuit

- On **Mac** with Homebrew, run `brew install ngspice` for [ngspice](https://formulae.brew.sh/formula/ngspice). For optional [KLayout](https://formulae.brew.sh/cask/klayout), run `brew install --cask klayout`.
- On **Windows**, extract the complete stable 64-bit package from [ngspice downloads](https://ngspice.sourceforge.io/download.html). Keep `ngspice_con.exe`, startup files and code models in their original folder structure. [KLayout](https://www.klayout.de/build.html) is optional. Reopen the app and check the paths and versions under **Windows 도구 → 도구 다시 확인** (Windows tools → Check again).
- Simulation requires ngspice. If detection fails, set `NGSPICE_BIN` to the executable’s full path and relaunch the app in that environment. The ideal ΣΔ example requires XSPICE.
- Open **새 RC 회로** (new RC circuit), click **Run** and inspect the output magnitude and phase in **Waveforms**. Change R1 and apply the edit. The previous response now belongs to an older input. Run again to compare the response, then use **저장** (Save) to keep a copy.

### Try a guided measurement on Mac

With a compatible signed Codex CLI installed, open a new, unedited RC circuit. Choose **Codex 채팅 → 연결** (Codex chat → Connect). Sign in with ChatGPT in the browser if prompted. Select the ideal second-order ΣΔ question about in-band SNDR. Review the question and procedure under **전송 내용 확인** and select **질문 보내기** (Send).

After the answer, open **ΣΔ 측정 검토** (Review measurement). **거절** (Reject) leaves the calculation unstarted. To try again, resend the question. **한 번 승인** (Approve once) closes the connection and runs the separate example locally or reuses a verified result. Open **실제 파형과 스펙트럼** to see the input, DAC output and power spectral density. ENOB remains unevaluated because no full-scale sine was declared. The app keeps the measurements local.

### Update and recover

Upgrade from Preview 4 using the installer. In Preview 5, open **업데이트 → 업데이트 확인** (Updates → Check for updates) below the top toolbar. This checks the stable channel. Preview releases may only appear on the official releases page.

Save circuits and source text first. Save calculator, spectrum and experiment settings separately. Check the offered version, tick the consent box and select **다운로드 및 설치** (Download and install). The app verifies the package signature and target version. Let installation finish. The installer may close the app on Windows. On Mac, quit when installation is complete. Reopen the app manually and verify the version and your saved circuit.

If verification fails, stop and check the existing version and your data. If the app will no longer open, back up your work, download a previously working installer from the official releases and verify its digest before installing. Test compatibility with a copy of your circuit. Keep the original data. There is no automatic rollback.

### Scope and terms

- Chat on Mac supports preset questions on selected educational circuits. Chat is unavailable for private projects. Windows AI chat is planned for a later update.
- No PDKs or process models are included. Layout verification requires separate tool and rule configuration. Installing KLayout alone does not enable this feature.
- This free preview is closed source. Read the accompanying `LICENSE` for restrictions on redistribution and reverse engineering, applicable exceptions and the warranty disclaimer. Third-party components are covered by `THIRD_PARTY_NOTICES`. Keep originals and independently verify important design results.
