# EDA Replatform · Preview 8

[한국어](#한국어) · [English](#english) · [Downloads](https://github.com/Phjrab/eda-replatform-releases/releases/tag/v0.8.0-preview.8)

## 한국어

EDA Replatform에서 회로도를 편집하고 내 컴퓨터에서 시뮬레이션한 뒤 파형과 스펙트럼을 살펴보세요. 이번 버전에서는 Mac의 API 채팅으로 회로를 만들고 고칠 수 있습니다. 회로 변경과 계산은 승인한 뒤에만 실행됩니다.

### 설치 파일 선택

[이 버전의 배포 페이지](https://github.com/Phjrab/eda-replatform-releases/releases/tag/v0.8.0-preview.8)에서 `v0.8.0-preview.8`의 설치 파일과 `SHA256SUMS`를 함께 받으세요. 설치 파일이 있는 폴더에서 아래 명령으로 확인한 SHA-256 전체가 목록의 같은 파일과 일치해야 합니다.

| 환경 | 설치 파일과 해시 확인 방법 |
| --- | --- |
| Apple Silicon Mac | `shasum -a 256 "EDA-Replatform-0.8.0-preview.8-arm64.dmg"` |
| Windows x64 | `Get-FileHash -Algorithm SHA256 -LiteralPath "EDA-Replatform-0.8.0-preview.8-x64-setup.exe"` |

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

채팅은 Mac에서만 쓸 수 있습니다. 채팅 없이도 회로를 편집하고 계산할 수 있습니다. **설정 → AI 및 제공자**에서 연결을 확인하세요.

| 연결 | 할 수 있는 일 |
| --- | --- |
| Codex | 질문 |
| Anthropic, OpenAI, Google의 API 키 | 질문, 회로 변경 제안, 계산 요청 |

- **승인:** 회로 변경, 계산, 결과 요약 전송을 각각 승인합니다. 승인한 변경은 한 번의 실행 취소로 되돌릴 수 있습니다.
- **전송 범위:** 질문할 때 같은 대화의 이전 질문, 답변과 도구 결과를 다시 보냅니다. 모델이 요청하면 회로의 소자, 값, 연결과 해석 조건도 보냅니다. 파일과 파형 표본은 보내지 않습니다. 측정점이 한두 개인 계산은 결과 요약이 곧 결과 전체입니다.
- **비공개 회로:** 직접 만들거나 연 회로는 공개로 표시하기 전까지 질문만 할 수 있습니다. 공개 표시는 앱의 확인 창에서만 켤 수 있습니다. 외부 PDK를 쓰거나 넷리스트에서 가져온 회로는 공개로 표시할 수 없습니다.
- **주의:** 자유 입력은 별도 미리보기 없이 외부 제공자로 전송됩니다. 설계 원문, 모델, 키와 기밀 정보를 입력하지 마세요. 제공자 요금이 발생할 수 있습니다.

**이 버전의 채팅은 실제 AI 제공자(API 키)로 확인하지 않았습니다.** 회로 편집은 모의 제공자로만 시험했습니다. 실제 제공자에서는 다르게 동작할 수 있으니 승인 전에 변경 내용을 확인하세요.

### 긴 계산

Mac에서는 긴 과도 해석이 앱과 따로 실행됩니다. 앱을 닫아도 계산이 이어지고, 다시 열면 진행 상태를 볼 수 있습니다. 전체 중지 단추로는 멈추지 않으므로 긴 계산 알림에서 취소하세요. Windows에서는 아직 지원하지 않습니다.

### 업데이트와 복구

**설정 → 업데이트 → 업데이트 확인**은 배포 채널의 최신 버전을 확인합니다. 이 시험판이 표시되지 않으면 위의 다운로드 링크에서 버전과 해시를 확인해 직접 설치하세요. 앱에서 업데이트를 진행할 때는 회로, 원문과 측정 조건을 저장한 뒤에만 동의란을 체크하고 **다운로드 및 설치**를 누르세요. 앱이 서명과 버전을 확인합니다. 설치 중에는 앱을 강제로 닫지 마세요. Windows에서는 설치 중 앱이 닫힐 수 있습니다. Mac에서는 설치 완료 후 앱을 종료하세요. 직접 다시 열어 버전과 저장한 회로를 확인하세요.

검증에 실패하면 기존 버전과 데이터를 확인하세요. 자동 복구는 제공하지 않습니다. 필요하면 작업 사본을 백업하고 공식 배포 목록에서 이전 설치 파일을 받아 같은 방법으로 해시를 확인하세요.

**복구 사본:** 앱을 다시 열면 마지막 회로가 자동으로 열리지 않습니다. **최근 문서와 복구**에서 저장한 회로나 복구 사본을 고르세요. 저장한 회로에서 소자 이동이나 자동 정리를 실행 취소하면 복구 사본에는 취소하기 전 배치가 남습니다. 회로와 값은 같습니다. 되돌린 배치는 저장본에 있습니다.

이 앱은 비공개 소스의 무료 시험판입니다. 사용 조건과 제한은 [LICENSE](LICENSE), 제3자 구성 요소의 조건은 [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES)를 확인하세요.

## English

Edit schematics, simulate locally and review waveforms and spectra in EDA Replatform. In this preview, API chat on Mac can create and edit circuits. Changes and simulations run only after you approve them.

### Install and verify

Download the installer and `SHA256SUMS` for `v0.8.0-preview.8` from the [release page for this version](https://github.com/Phjrab/eda-replatform-releases/releases/tag/v0.8.0-preview.8). Run the command for your platform in the download folder. Compare the entire hash with the entry for the same filename.

| Platform | Verify the installer |
| --- | --- |
| Apple Silicon Mac | `shasum -a 256 "EDA-Replatform-0.8.0-preview.8-arm64.dmg"` |
| Windows x64 | `Get-FileHash -Algorithm SHA256 -LiteralPath "EDA-Replatform-0.8.0-preview.8-x64-setup.exe"` |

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

Chat is available on Mac only and is optional. Check connections under **설정 → AI 및 제공자**.

| Connection | What it can do |
| --- | --- |
| Codex | Answer questions |
| Anthropic, OpenAI or Google API key | Answer questions, propose circuit changes and request simulations |

- **Approval:** You approve circuit changes, simulations and sending a result summary separately. One undo reverts an approved change.
- **What is sent:** Each question resends the earlier questions, answers and tool results of that conversation. If the model asks, the app also sends the circuit's components, values, connections and analysis settings. Files and waveform samples are not sent. For a run with one or two points, the summary is the whole result.
- **Private circuits:** Circuits you create or open are limited to questions until you mark them as public. Only a confirmation window in the app can do that. Circuits that use an external PDK or were imported from a netlist cannot be marked.
- **Caution:** Free-form text goes to the external provider without a separate preview. Keep design files, models, keys and confidential information out of chat. Provider fees may apply.

**Chat in this version has not been checked with a real AI provider (API key).** Circuit editing was tested only with a simulated provider. A real provider may behave differently, so review each change before approving it.

### Long simulations

On Mac, a long transient analysis runs separately from the app. It continues after you close the app, and its progress is shown when you reopen it. The global stop button does not stop it. Cancel it from the long-run notice. This is not yet supported on Windows.

### Updates and recovery

Use **설정 → 업데이트 → 업데이트 확인** to check the current release channel. If this preview is absent, follow the download link above and verify the version and hash before installing manually. For in-app updates, save your circuit, source text and measurement settings before giving consent and clicking **다운로드 및 설치**. The updater checks the signature and target version. Allow installation to finish. Windows may close the app during installation. On Mac, quit once installation completes. Reopen the app and verify the version and your saved circuit.

If verification fails, check the existing version and data. There is no automatic rollback. To recover, back up your work and verify a previous installer from the official releases before using it.

**Recovery copies:** The app does not reopen your last circuit automatically. Choose the saved circuit or its recovery copy under **최근 문서와 복구**. If you undo a part move or an automatic arrangement in a saved circuit, the recovery copy keeps the layout from before the undo. The circuit and values match. The saved copy has the restored layout.

This is a free, closed-source preview. See [LICENSE](LICENSE) for terms and restrictions and [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES) for third-party terms.
