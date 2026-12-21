# EDA Replatform · Preview 6+7

[한국어](#한국어) · [English](#english) · [Downloads](https://github.com/Phjrab/eda-replatform-releases/releases/tag/v0.7.0-preview.7)

## 한국어

EDA Replatform에서 회로도를 편집하고 내 컴퓨터에서 시뮬레이션한 뒤 파형과 스펙트럼을 살펴보세요. 이번 버전에서는 엔진을 직접 선택하고, 소자별로 어떤 결과를 검증된 범위에서 읽을 수 있는지 확인할 수 있습니다.

### 설치 파일 선택

[이 버전의 배포 페이지](https://github.com/Phjrab/eda-replatform-releases/releases/tag/v0.7.0-preview.7)에서 `v0.7.0-preview.7`의 설치 파일과 `SHA256SUMS`를 함께 받으세요. 설치 파일이 있는 폴더에서 아래 명령으로 확인한 SHA-256 전체가 목록의 같은 파일과 일치해야 합니다.

| 환경 | 설치 파일과 해시 확인 방법 |
| --- | --- |
| Apple Silicon Mac | `shasum -a 256 "EDA-Replatform-0.7.0-preview.7-arm64.dmg"` |
| Windows x64 | `Get-FileHash -Algorithm SHA256 -LiteralPath "EDA-Replatform-0.7.0-preview.7-x64-setup.exe"` |

- **Mac**에서 디스크 이미지를 열고 앱을 응용 프로그램 폴더로 복사하세요. 디스크 이미지를 꺼낸 뒤 복사한 앱을 여세요.
- **Windows**에서 설치 프로그램을 실행하세요. 앱은 [Microsoft WebView2 런타임](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)을 사용합니다.
- 업데이트 파일에는 서명이 있습니다. 설치 앱에는 Apple Developer ID 서명·공증과 Windows 게시자 서명이 없습니다. 출처를 확인할 수 없거나 해시가 다르면 실행하지 마세요. 기기 정책이나 보안 경고를 우회하지 마세요.

### 계산 엔진 설정

앱에는 ngspice가 포함되지 않습니다. 회로 편집은 따로 할 수 있으며 계산에는 **외부 ngspice 47**이 필요합니다.

1. **Mac**에서 [Homebrew](https://formulae.brew.sh/formula/ngspice)를 사용한다면 `brew install ngspice`로 설치하고 `ngspice --version`으로 버전을 확인하세요. **Windows**에서는 [공식 다운로드](https://ngspice.sourceforge.io/download.html)에서 ngspice 47의 Windows x64 배포판을 받아 전체를 압축 해제하세요. 콘솔 실행 파일, 초기화 파일과 코드 모델을 원래 폴더 구조로 유지하세요.
2. 앱의 **설정 → 실행 도구 → 계산 엔진 선택**에서 **선택 정보 확인 → 외부 설치본 찾기**를 누르세요. Windows에서는 버전을 확인할 때 프로그램을 실행하므로 신뢰할 수 있는 설치본만 검색 경로에 두세요.
3. 표시된 SHA-256을 직접 설치한 실행 파일과 비교하세요. 일치하면 **이 설치본 사용**을 선택하고 작업을 저장한 뒤 앱을 완전히 종료하고 다시 여세요. **현재 엔진**에서 적용 결과를 확인하세요.
4. 기본 예제를 열고 **실행**을 누르세요. **파형**에서 출력 신호를 고르세요. **배치 → 실행 상세**를 열면 실제 사용한 엔진을 확인할 수 있습니다. 목록이 길면 **패널 찾기**에서 검색하세요. 소자 값을 바꾸면 이전 결과가 과거 입력에 대한 것임을 표시합니다. 새 입력으로 다시 실행해 비교하세요.

설치본을 찾지 못하면 실행 파일의 전체 경로를 `NGSPICE_BIN`으로 지정한 환경에서 앱을 다시 열고 설치 구조를 확인하세요. 실행 파일을 교체했다면 신뢰할 수 있는 새 파일인지 확인한 뒤 다시 선택하세요.

### 모델과 결과 읽기

- PDK, 공정 모델과 변환본은 제공하지 않습니다. GPDK090 기능은 사용 권한이 있는 PDK를 이 컴퓨터에 별도로 등록하고 해당 등록에 맞는 회로 파일을 준비해야 쓸 수 있습니다. 앱의 외부 PDK 설정에서는 기존 등록 정보를 확인하고 회로 파일을 엽니다. 이 화면에서 신규 PDK를 등록할 수는 없습니다.
- 검증 범위는 소자, 바이어스와 해석 항목마다 다릅니다. 범위 밖이거나 미자격인 결과를 검증된 값으로 사용하지 마세요. 일부 게이트·바디 동작은 참고용입니다. 게이트 누설을 켠 시스템 해석은 아직 수렴하지 않습니다.
- ΣΔ ADC 장시간 비교는 원본 테스트벤치 조건 때문에 두 엔진 간 일치를 확인하는 데만 사용합니다. 이 구간에서 성능을 추정하지 마세요. Spectre와 대조한 결과는 독립 구현의 비교 근거이며 실제 칩 성능이나 설계 사인오프를 보증하지 않습니다.
- 레이아웃 확인에는 별도 도구와 규칙이 필요합니다. 일반판에서는 외부 도구를 설치해도 레이아웃 검증이 자동으로 활성화되지 않습니다.

### AI와 데이터

Mac에서는 **설정 → AI 및 제공자**에서 사용 가능한 연결을 확인하세요. 채팅을 사용하지 않아도 회로를 편집하고 계산할 수 있습니다. 자유 입력은 별도 미리보기 없이 선택한 외부 제공자로 전송될 수 있습니다. 보호 필터가 있어도 설계 원문, 모델, 키와 기밀 정보를 입력하지 마세요. 실행 승인 카드에서는 대상과 조건을 확인하고 거절하거나 한 번만 승인하세요. 외부 서비스 요금이 발생할 수 있습니다. Windows에서는 앱 내 AI 채팅 연결을 지원하지 않습니다.

### 업데이트와 복구

**설정 → 업데이트 → 업데이트 확인**은 배포 채널의 최신 버전을 확인합니다. 이 시험판이 표시되지 않으면 위의 다운로드 링크에서 버전과 해시를 확인해 직접 설치하세요. 앱에서 업데이트를 진행할 때는 회로, 원문과 측정 조건을 저장한 뒤에만 동의란을 체크하고 **다운로드 및 설치**를 누르세요. 앱이 서명과 버전을 확인합니다. 설치 중에는 앱을 강제로 닫지 마세요. Windows에서는 설치 중 앱이 닫힐 수 있습니다. Mac에서는 설치 완료 후 앱을 종료하세요. 직접 다시 열어 버전과 저장한 회로를 확인하세요.

검증에 실패하면 기존 버전과 데이터를 확인하세요. 자동 복구는 제공하지 않습니다. 필요하면 작업 사본을 백업하고 공식 배포 목록에서 이전 설치 파일을 받아 같은 방법으로 해시를 확인하세요.

이 앱은 비공개 소스의 무료 시험판입니다. 사용 조건과 제한은 [LICENSE](LICENSE), 제3자 구성 요소의 조건은 [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES)를 확인하세요.

## English

Edit schematics, simulate locally and review waveforms and spectra in EDA Replatform. This preview lets you select the simulation engine and check which device results fall inside a verified operating range.

### Install and verify

Download the installer and `SHA256SUMS` for `v0.7.0-preview.7` from the [release page for this version](https://github.com/Phjrab/eda-replatform-releases/releases/tag/v0.7.0-preview.7). Run the command for your platform in the download folder. Compare the entire hash with the entry for the same filename.

| Platform | Verify the installer |
| --- | --- |
| Apple Silicon Mac | `shasum -a 256 "EDA-Replatform-0.7.0-preview.7-arm64.dmg"` |
| Windows x64 | `Get-FileHash -Algorithm SHA256 -LiteralPath "EDA-Replatform-0.7.0-preview.7-x64-setup.exe"` |

- **Mac** — Open the disk image, copy the app to Applications, eject the disk image and launch the copy.
- **Windows** — Run the installer. The app uses the [Microsoft WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/).
- Update packages carry an updater signature. The app has no Apple Developer ID signature, Apple notarization or Windows publisher signature. Stop if you cannot verify the source or the hash differs. Respect system warnings and device policies.

### Set up the engine

You can edit without a simulator. To run an analysis, install **external ngspice 47**. The app does not include ngspice.

1. On **Mac**, [Homebrew](https://formulae.brew.sh/formula/ngspice) users can run `brew install ngspice`. Check the installed version with `ngspice --version`. On **Windows**, get the Windows x64 build of ngspice 47 from the [official downloads](https://ngspice.sourceforge.io/download.html). Extract the entire package. Keep the console program, initialization files and code models together in their original folders.
2. Open **설정 → 실행 도구 → 계산 엔진 선택**. Select **선택 정보 확인** to check the current selection, then **외부 설치본 찾기** to find an external installation. On Windows, checking the version runs the program. Use only trusted search locations.
3. Verify the displayed SHA-256 against the executable you installed. If it matches, click **이 설치본 사용**, save your work, quit and reopen the app. Check **현재 엔진** in the same panel.
4. Open the built-in example and click **실행** (Run). Select an output in **파형** (Waveforms). Open **배치 → 실행 상세** (Layout → Run details) to identify the engine for that run. Use **패널 찾기** to find the panel if needed. Edit a component value to see the previous result marked as stale. Run again to compare the response.

If the app cannot find the installation, check the directory structure. You can also set `NGSPICE_BIN` to the full path of the executable and launch the app from that environment. If the executable changes, verify the new file before selecting it again.

### Models and limits

- No PDKs, process models or converted models are included. GPDK090 features require a separate local registration of your authorized PDK and a matching circuit file. The external PDK panel shows existing registrations and opens matching circuits. It does not register new PDKs.
- Qualification depends on the device, bias and observable. Treat results outside the verified range and unqualified results as exploratory. Some gate and body behavior is for reference only. System simulation with gate leakage enabled does not yet converge.
- Conditions in the original testbench limit the long-window ΣΔ ADC comparison to evidence of agreement between engines. Do not infer converter performance from that interval. Comparisons with Spectre evaluate an independent implementation. They do not establish silicon performance or design sign-off.
- Layout checks require external tools and rules. Installing a layout tool alone does not enable verification in this distribution.

### AI and data

On Mac, check available connections under **설정 → AI 및 제공자**. Chat is optional. Free-form text may go to your selected external provider without a separate preview. Keep confidential information, design files, model text and keys out of chat even with filtering enabled. When an action requires approval, check the scope and conditions on its card, then reject it or approve it once. Provider fees may apply. In-app AI chat connections are unavailable on Windows.

### Updates and recovery

Use **설정 → 업데이트 → 업데이트 확인** to check the current release channel. If this preview is absent, follow the download link above and verify the version and hash before installing manually. For in-app updates, save your circuit, source text and measurement settings before giving consent and clicking **다운로드 및 설치**. The updater checks the signature and target version. Allow installation to finish. Windows may close the app during installation. On Mac, quit once installation completes. Reopen the app and verify the version and your saved circuit.

If verification fails, check the existing version and data. There is no automatic rollback. To recover, back up your work and verify a previous installer from the official releases before using it.

This is a free, closed-source preview. See [LICENSE](LICENSE) for terms and restrictions and [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES) for third-party terms.
