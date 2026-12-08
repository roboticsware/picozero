# CLAUDE.md — Antigravity → Claude Code 인수인계 문서

- **작성일**: 2026-12-09 *(macOS `CLAUDE.md` + Windows `ANTIGRAVITY_MIGRATION.md` 통합)*
- **레포지토리**: `https://github.com/roboticsware/picozero`
- **로컬 경로**:
  - **macOS**: `/Users/comseong/dev/picozero_rw`
  - **Windows**: `C:\dev\picozero`
- **Antigravity 대화 이력 요약**:
  - **macOS**: 5개 대화 / 873 스텝 *(다수가 GitBook/ESP32 멀티 레포 워크스페이스 대화이며 본 레포 직접 수정 외 연관 대화 포함)*
  - **Windows**: `0c6dda39`, `f6c6be3d`, `6242cdd7` 등 (2026-11-19 ~ 12-03 작업, `ANTIGRAVITY_MIGRATION.md` 기준)
- **최근 Git 상태**: `HEAD` 커밋 `76f0180` (`docs: add Antigravity to Claude Code migration guide`, 2026-12-08 `ANTIGRAVITY_MIGRATION.md` 추가 / 직전 코드·문서 커밋 `921a1c7`, 2026-12-03)

---

## 1. 프로젝트 개요

- **목적**: Raspberry Pi Foundation의 `picozero` 라이브러리를 포크(fork)하여 Roboticsware 교육·실습용 기능(I2C/GPIO LCD, OLED, Stepper, TouchSensor, WiFi 등)과 다국어 문서를 확장한 Raspberry Pi Pico / Pico W / Pico 2 W용 MicroPython 라이브러리 (`picozero-rw`, 현재 버전 `0.7.1`).
- **기술 스택**:
  - **런타임/언어**: MicroPython (Raspberry Pi Pico / Pico W / Pico 2 W, Python 3 호환 문법)
  - **패키징/배포**: `setuptools` (`setup.py`, `project.toml`), MicroPython `mip` 매니페스트 (`package.json`), PyPI (`picozero-rw`, GitHub Actions OIDC 배포)
  - **문서화**: Sphinx (`docs/conf.py`, `sphinx-rtd-theme`, `sphinx-autorun`), Read the Docs (`.readthedocs.yaml`, `MY_DOC_LANG` 기반 영문/한국어/우즈베크어 빌드, `https://picozero-rw.readthedocs.io/`)
  - **테스트**: `micropython-unittest` 기반 온보드 테스트 (`tests/test_picozero.py`)
- **환경별 로컬 경로 및 연관 저장소**:
  - **macOS**:
    - `/Users/comseong/dev/picozero_rw` (본 저장소)
    - `/Users/comseong/dev/espzero` (`picozero.code-workspace`에 `.`와 `../mu/espzero`가 함께 등록되어 있으며 `WiFi` 헬퍼 등 API 정합성 유지)
  - **Windows**:
    - `C:\dev\picozero` (본 저장소)
    - `C:\dev\espzero` (동일 API 철학의 ESP32 대응 라이브러리)
    - `C:\dev\mu\mu64` (Mu 에디터 내장 리소스 번들: `C:\dev\mu\mu64\mu\resources\pico\picozero\`)
  - **학습 교재 (공통)**: 한국어/우즈베크어 Pico 학습 교재 레포(`python-pico` → `https://jjlee.gitbook.io/python-pico`, `gitbook-python-pico` → `https://roboticsware.gitbook.io/python-pico`)에서 본 라이브러리를 사용하며, `docs/ko/gettingstarted.rst` 및 `docs/uz/gettingstarted.rst`와 상호 연결되어 있습니다.

---

## 2. 디렉토리 구조 및 핵심 파일

```text
picozero_rw/ (Windows: C:\dev\picozero\)
├── picozero/                     # 라이브러리 본체 (0.7.0부터 기능별 모듈화 + lazy loading)
│   ├── __init__.py               # 버전("0.7.1"), _EXPORTS 매핑 및 __getattr__ 기반 지연 로딩
│   ├── core.py                   # pinout, clamp, PinMixin, OutputDevice, InputDevice 등 기반 클래스
│   ├── led.py                    # LED, DigitalLED, PWMLED, pico_led, RGBLED (색상 이름 문자열 지원)
│   ├── sound.py                  # Buzzer, PWMBuzzer, Speaker
│   ├── motor.py                  # Motor, Robot, Rover, Servo
│   ├── stepper.py                # Stepper
│   ├── input.py                  # DigitalInputDevice, Switch, Button, MotionSensor, TouchSensor
│   ├── analog.py                 # AnalogInputDevice, Potentiometer/Pot, TemperatureSensor, Thermistor, DistanceSensor
│   ├── lcd.py                    # LcdApi, I2cLcd, GpioLcd
│   ├── oled.py                   # OLED (SSD1306 / SH1106 I2C 디스플레이)
│   └── wifi.py                   # WiFi (connect, disconnect, start_ap, stop_ap, scan, serve, async_serve)
├── docs/                         # Sphinx 문서 (기본 영문)
│   ├── ko/                       # 한국어 번역 문서 (gettingstarted.rst, recipes.rst, api.rst 등)
│   ├── uz/                       # 우즈베크어 번역 문서
│   ├── examples/                 # 문서용 예제 스크립트
│   ├── images/ & sketches/       # 회로도(3.3V 안전 배선 SVG 등) 및 안내 이미지
│   ├── conf.py                   # Sphinx 설정 (machine/micropython/time.sleep_ms Mock, MY_DOC_LANG 분기)
│   ├── developing.rst            # 빌드·릴리스·테스트 절차 안내
│   └── changelog.rst             # 버전별 변경 이력 (0.7.1까지 기록)
├── tests/
│   ├── README.rst                # Pico 온보드 테스트 실행 및 디버깅 안내
│   └── test_picozero.py          # micropython-unittest 테스트 스위트
├── .github/workflows/workflow.yml  # GitHub Release / 수동 실행 시 PyPI 자동 배포
├── .readthedocs.yaml             # Read the Docs 빌드 설정 (MY_DOC_LANG=en|ko|uz 처리)
├── package.json                  # MicroPython mip 설치용 파일 목록 및 버전 ("0.7.1")
├── setup.py                      # PyPI 패키지 메타데이터 (name="picozero-rw", version="0.7.1")
├── project.toml                  # PEP 621 메타데이터 (파일명이 pyproject.toml이 아닌 project.toml임에 유의)
├── README.rst                    # 저장소 소개 및 문서 링크
├── ANTIGRAVITY_MIGRATION.md      # Windows 측 Antigravity 마이그레이션 인수인계 원본 문서 (76f0180)
├── CLAUDE.md                     # macOS/Windows 통합 인수인계 문서 (현재 파일)
└── picozero.code-workspace       # picozero_rw + ../mu/espzero 멀티 루트 워크스페이스
```

---

## 3. Antigravity 주요 작업 이력 (macOS · Windows 통합)

### 2026-11-19 ~ 11-25: OLED 지원, 모듈화(`v0.7.0`), 서보/스텝퍼 문서 보강
1. **OLED(SSD1306/SH1106) 지원 & 3.3V 안전 회로도 교체 (`60efb53`) 및 `v0.6.3` 릴리스 (`2dc8b5e`, 2026-11-19, Windows 대화 `0c6dda39`)**
   - SSD1306/SH1106 I2C용 `OLED` 클래스를 추가하고, 초음파/LCD 회로도를 3.3V 안전 배선 SVG로 교체(en/ko/uz)했습니다.
   - `changelog.rst`를 업데이트하고 `0.6.3` 태그 및 GitHub 릴리즈를 배포했습니다.
2. **패키지 모듈화 리팩터링 (`6fc4127`, `v0.7.0`, 2026-11-19 ~ 11-25)**
   - Pico W 가용 RAM(180~190KB)에서 단일 파일 `picozero.py`(111KB) 로드 시 `from picozero import pinout; pinout()`만 실행해도 `MemoryError`가 발생하던 문제를 해결하기 위해 `espzero`와 유사한 `picozero/` 기능별 모듈 구조로 분리하고, `__init__.py`에 `_EXPORTS` 기반 지연 로딩(`__getattr__`)을 도입했습니다.
   - `docs/conf.py`(`time.sleep_ms` mock)와 영문/한국어/우즈베크어 `gettingstarted.rst`를 갱신했습니다.
3. **서보 모터(SG-90) `VBUS`(5V) 회로도 수정 & 스텝퍼 모터·가이드 문서 보강 (`82ebcdc`, `0d571b8`, `c173cd9`, `71eb473`, `736cc47`, `3bf5396`, 2026-11-22 ~ 11-25, Windows 대화 `f6c6be3d`, `6242cdd7`)**
   - SG-90 서보 전원 결선을 3.3V → `VBUS` (USB 5V, Pin 40) 회로도로 수정하고, Sphinx RST 백틱 깨짐(``**`VBUS`**``류 중첩 표기 → `` ``VBUS``\ ``)을 en/ko/uz 전체에서 교정했습니다.
   - `espzero` 문서를 참고해 스텝퍼 모터 회로도(SVG) 및 예제 코드를 추가했습니다(초기 커밋 시 신규 SVG 누락을 `71eb473`에서 보완).
   - 3개국어(en/ko/uz) 시작 가이드 및 Thonny 파일 전송 스크린샷을 보강했습니다.

### 2026-11-27 ~ 12-03: RGBLED 색상 문자열, WiFi(`v0.7.1`), 다국어 교재 링크
4. **RGBLED 색상 이름 문자열 지원 (`98c9b0e`, `956df2a`, 2026-11-27)**
   - `RGBLED.color`, `blink`, `pulse`, `cycle`에서 `'red'`, `'cyan'`, `'orange'` 등의 색상 이름 문자열을 지원하도록 확장하고 영문·한글·우즈베크어 `recipes.rst` 및 예제를 업데이트했습니다.
5. **WiFi 헬퍼 추가 및 `v0.7.1` 릴리스 (`b2eeb24`, 2026-11-28)**
   - `espzero.WiFi`와 인터페이스를 맞춘 `picozero/wifi.py` (`WiFi` 클래스)를 추가하고 버전을 `0.7.1`로 올렸습니다 (`v0.7.1` 태그).
6. **우즈베크어 교정 및 한국어/우즈베크어 학습 교재 링크 추가 (`84c19e0`, `921a1c7`, 2026-12-01 ~ 12-03)**
   - 우즈베크어 용어 오탈자(`muharriri` → `editori`)를 수정했습니다(`84c19e0`).
   - macOS 대화 `2bc2ccf2` ("GitBook Repository Translation to Uzbek", 2026-12-03)에서 `docs/ko/gettingstarted.rst` 및 `docs/uz/gettingstarted.rst` 상단에 `.. tip::` 블록을 추가해 한국어 교재(`https://jjlee.gitbook.io/python-pico`)와 우즈베크어 교재(`https://roboticsware.gitbook.io/python-pico`) 링크를 연결했습니다(`921a1c7`).

### 2026-12-08 ~ 12-09: 마이그레이션 문서 동기화
7. **Windows 측 인수인계 문서 반영 (`76f0180`, 2026-12-08)**
   - `git pull`을 통해 Windows 측 Antigravity가 작성한 `ANTIGRAVITY_MIGRATION.md`가 `origin/main`에 반영되었으며, macOS/Windows 양쪽 컨텍스트를 현재 `CLAUDE.md`로 통합했습니다.

### 기타 macOS Antigravity 연관 대화 참고 사항
- 대화 `29e78952` ("GitBook Python Pico Circuit Correction", 2026-11-30, 415 스텝)는 주로 `gitbook-python-pico` / `python-pico` 교재의 Wokwi 예제(`board-pi-pico-2w`, `micropython-20260406-v1.28.0`) 및 회로·코드 오류(`1602a` 직접 연결 시 `GpioLcd` 사용 등)를 수정한 대화입니다. 이 과정에서 일반 `board-pi-pico`에서는 `picozero` 크기로 인해 메모리 문제가 발생할 수 있어 `board-pi-pico-2w`를 사용한다는 점이 확인되었습니다.
- 나머지 3개 대화(`50b98fe1`, `88310249`, `c5ee13b5`)는 `gitbook-python-esp`, `python-esp`, `esp32s3-tflm-micropython` 등 타 레포 중심의 멀티 레포 워크스페이스 대화입니다.

---

## 4. 현재 상태, 연관 저장소 동기화 체크리스트 및 미완료 항목

### 현재 Git 상태
- **브랜치**: `main` (`origin/main`과 동기화 완료, `HEAD` = `76f0180` — `git pull`로 `ANTIGRAVITY_MIGRATION.md` 추가 반영)
- **워킹 트리 (macOS `/Users/comseong/dev/picozero_rw`)**: 기존 추적 파일 변경 없음 (`CLAUDE.md`가 신규 통합 문서로 존재; 로컬 `build/`, `dist/`, `picozero_rw.egg-info/`는 `.gitignore`로 무시됨). Windows(`C:\dev\picozero`) 역시 `v0.7.1` 기준 클린 상태.

### 연관 저장소 동기화 체크리스트
- [ ] **`espzero`** (macOS `/Users/comseong/dev/espzero`, Windows `C:\dev\espzero`): `picozero-rw`가 `espzero`의 기준 API 역할을 하므로 공통 API(`pico_temp_sensor` ↔ `esp_temp_sensor`, `RGBLED` 색상 문자열, `WiFi` 등) 변경 시 양쪽 시그니처·동작 정합성 확인
- [ ] **Mu 에디터 리소스 번들** (Windows `C:\dev\mu\mu64\mu\resources\pico\picozero\`): `picozero/` 패키지 변경 또는 새 버전 릴리스 시 Mu 내장 라이브러리 리소스 동기화
- [ ] **3개국어 문서 & Read the Docs** (`docs/`, `docs/ko/`, `docs/uz/`): 기능/API/버전 변경 시 영문·한국어·우즈베크어 문서(`api.rst`, `recipes.rst`, `gettingstarted.rst`, `changelog.rst`) 동시 갱신 및 RTD 빌드 확인
- [ ] **GitBook 학습 교재** (`python-pico`, `gitbook-python-pico`): 회로도·예제·모듈 사용법 변경 시 Wokwi 예제(`board-pi-pico-2w`) 및 안내 문구 동기화

### 미완료 / 확인이 필요한 사항
- `project.toml`이 표준 파일명(`pyproject.toml`)이 아니며, 내부 `readme = "README.md"` 설정이 실제 루트 파일(`README.rst`)과 불일치합니다. 현재 `.github/workflows/workflow.yml`은 `setup.py` 기반 `python -m build`를 사용 중이므로, 패키징 설정 정리 시 일관성 점검이 필요합니다.
- `tests/test_picozero.py`는 실제 Raspberry Pi Pico 하드웨어 온보드 테스트 기준이며, `0.7.0` 이후 추가된 `OLED`, `WiFi`, `RGBLED` 색상 이름 문자열 등에 대한 테스트 커버리지 확인은 별도로 수행되지 않았습니다.
- 버전 범프 시 `setup.py`, `picozero/__init__.py`, `docs/conf.py` 외에 `package.json`(`mip`용)과 `project.toml`도 함께 동기화해야 합니다.

---

## 5. 설계 결정·주의사항·알려진 이슈

- **Sphinx RST 문법 엄수**: 문서는 Markdown(`.md`)이 아니라 **reStructuredText(`.rst`)**입니다. `**``code``**`처럼 중첩 인라인 마크업을 쓰면 Read the Docs에서 백틱이 그대로 노출됩니다. 인라인 리터럴 뒤 공백 없이 괄호 등이 붙을 때는 `` ``VBUS``\ (USB 5V) `` 형식을 사용하세요.
- **신규 에셋 커밋 누락 주의**: 문서에 새 SVG/이미지/예제 파일을 추가할 때 `git status`로 untracked 파일이 빠지지 않도록 반드시 함께 스테이징하세요.
- **API 일관성**: `picozero-rw`는 `espzero`의 기준 API 역할을 합니다 (`pico_temp_sensor` ↔ `esp_temp_sensor`, `RGBLED` 색상 문자열, `WiFi` 등).
- **하드웨어 배포 경로**: MicroPython `sys.path`가 `['', '.frozen', '/lib']`이므로, Pico 루트(`/picozero/`) 또는 `/lib/picozero/` 어느 쪽에 올려도 동작합니다.
- **메모리 제약 (`MemoryError`)**: 일반 `board-pi-pico` 또는 Pico W(가용 RAM 180~190KB)에서는 전체 모듈을 한 번에 로드하지 않도록 `__init__.py`의 지연 로딩(`_EXPORTS` + `__getattr__`) 구조를 유지해야 하며, Wokwi 예제 등은 `board-pi-pico-2w` 사용을 기준으로 확인되어 있습니다.
- **오디오/비전 미포함**: `espzero 0.1.2`의 카메라(`vision.py`)·I2S 오디오(`audio.py`) 스트리밍은 ESP32-S3 전용이므로 `picozero`에는 해당 사항이 없습니다.

---

## 6. 개발·빌드·테스트·배포 명령어 (macOS · Windows 구분)

### 패키지 빌드 및 배포
- **macOS (`zsh`, `/Users/comseong/dev/picozero_rw`)**:
  ```bash
  cd /Users/comseong/dev/picozero_rw
  python3 setup.py sdist
  # 또는
  python -m build
  ```
- **Windows (`PowerShell`, `C:\dev\picozero`)**:
  ```powershell
  cd C:\dev\picozero
  python setup.py sdist
  # 또는
  python -m build
  ```
- **PyPI 및 릴리즈 절차**:
  1. 버전 동기화(`setup.py`, `project.toml`, `package.json`, `picozero/__init__.py`, `docs/conf.py`) + 3개국어 `changelog.rst` 업데이트
  2. Git tag 생성 및 푸시 → GitHub에서 Release 발행(`published`) 또는 `.github/workflows/workflow.yml`의 `workflow_dispatch` 수동 실행 시 OIDC를 통해 PyPI(`picozero-rw`) 자동 업로드 + Read the Docs 자동 빌드 *(수동 업로드는 `twine upload dist/*`)*
  3. **(Windows)** Mu 에디터 내장 리소스(`C:\dev\mu\mu64\mu\resources\pico\picozero\`) 동기화
- **MicroPython `mip` 설치 매니페스트**: `picozero/` 아래에 새 모듈 파일을 추가/삭제할 경우 `package.json`의 `urls` 배열과 `picozero/__init__.py`의 `_EXPORTS`를 반드시 함께 갱신해야 합니다.

### 문서 빌드 (Sphinx / 다국어)
- 공통 전제: `docs/requirements.txt` (`sphinx-autorun`, `sphinx-rtd-theme`) 설치 (`docs/conf.py`에 `machine`, `micropython`, `time.sleep_ms` Mock 포함)
- **macOS (`zsh`)**:
  ```bash
  cd /Users/comseong/dev/picozero_rw/docs
  make html
  ```
- **Windows (`PowerShell`)**:
  ```powershell
  cd C:\dev\picozero
  sphinx-build -b html docs _build
  ```
- **다국어 문서 컨벤션**:
  - 영문 문서는 `docs/*.rst`, 한국어는 `docs/ko/*.rst`, 우즈베크어는 `docs/uz/*.rst`에 위치합니다.
  - `.readthedocs.yaml`의 `pre_build`에서 `MY_DOC_LANG=ko` 또는 `uz`일 때 해당 디렉토리 파일을 `docs/` 루트로 복사하여 빌드합니다. 로컬에서 다국어 문서를 빌드할 때는 원본 `docs/*.rst`를 덮어쓰지 않도록 주의하고, 기능/API 변경 시 `en`, `ko`, `uz` 3개 언어 문서(`api.rst`, `recipes.rst`, `changelog.rst` 등)를 함께 갱신하세요.

### 테스트 실행
- **Windows (`PowerShell`) 참고 명령**:
  ```powershell
  cd C:\dev\picozero
  pytest                           # 호스트 측 단위 테스트 실행 시
  ```
- **실제 Raspberry Pi Pico 온보드 테스트 (`tests/test_picozero.py`)**:
  `tests/test_picozero.py`는 호스트 PC가 아닌 **실제 Raspberry Pi Pico**에서 실행하도록 설계되어 있습니다 (`docs/conf.py`에서 Sphinx 빌드 시에만 `machine`/`micropython`을 Mock 처리함):
  1. Pico에 `picozero`와 `micropython-unittest` 설치
  2. `tests/test_picozero.py`를 Pico로 복사 후 실행
  3. 상세 스택 트레이스 확인이 필요하면 Pico 상의 `lib/unittest.py` 내 `run_class`에서 `#raise` 주석을 해제

### 버전 관리 컨벤션
- 릴리스 시 버전 문자열을 아래 파일들에서 일관되게 업데이트하고 `docs/changelog.rst` (및 `ko/changelog.rst`, `uz/changelog.rst`)를 갱신합니다:
  - `picozero/__init__.py` (`__version__`)
  - `setup.py` (`__version__`)
  - `docs/conf.py` (`release`)
  - `package.json` (`"version"`)
  - `project.toml` (`version`)

---

## 7. 사용자 선호 및 작업 규칙

- **즉시 적용**: Fast 모드에서는 확인 없이 바로 수정 적용 (단, 사용자가 명시적으로 원인/계획 먼저 보고하라고 한 경우 준수).
- **최소 변경 원칙**: 불필요한 대규모 수정을 지양하고, 근본적이고 통합적인 해결책을 우선 적용.
- **3개국어 동기화**: 기능/문서 변경 시 특별한 언급이 없어도 한국어·영어·우즈베크어 문서를 함께 챙기는 것이 기본 워크플로우.
