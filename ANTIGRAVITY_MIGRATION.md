# Antigravity → Claude Code 마이그레이션 인수인계 문서 (`picozero`)

> 작성일: 2026-12-08  
> 이 문서는 Antigravity 에이전트가 `C:\dev\picozero` 저장소에서 수행한 작업 이력과 컨텍스트를 Claude Code가 이어받아 작업할 수 있도록 정리한 인수인계 문서입니다.

---

## 1. 프로젝트 개요 & 기술 스택
- **프로젝트**: **picozero-rw** (`https://github.com/roboticsware/picozero`) — Raspberry Pi Pico / Pico W용 초보자 친화 MicroPython 라이브러리 포크
- **로컬 경로**: `C:\dev\picozero` (활성 브랜치: `main`, 현재 버전: `0.7.1`)
- **문서 사이트**: Read the Docs (`https://picozero-rw.readthedocs.io/`, 한국어/영어/우즈베크어 3개국어 Sphinx `.rst` 문서)
- **연관 저장소**: `C:\dev\espzero` (동일 API 철학의 ESP32 대응 라이브러리), `C:\dev\mu\mu64` (내장 리소스 번들)
- **구조**:
  - `picozero/`: 0.7.0부터 단일 파일(`picozero.py`)에서 **기능별 패키지 모듈 구조**로 리팩터링됨 (Pico W 메모리 부족 `MemoryError` 방지)
  - `docs/` (영어), `docs/ko/` (한국어), `docs/uz/` (우즈베크어)
  - `tests/`, `setup.py`, `project.toml`, `package.json` (`mip` 설치용)

---

## 2. 빌드·테스트·문서·릴리즈 방법 (Windows / PowerShell)
```powershell
cd C:\dev\picozero
pytest                           # 단위 테스트
sphinx-build -b html docs _build # Sphinx 문서 로컬 빌드 (docs/conf.py에 time.sleep_ms mock 포함)
```
- **배포/릴리즈**:
  - `setup.py` / `project.toml` / `package.json` 버전 동기화 + 3개국어 `changelog.rst` 업데이트
  - Git tag 생성 및 푸시 → GitHub Release 게시 → Read the Docs 자동 빌드
  - Mu 에디터(`C:\dev\mu\mu64\mu\resources\pico\picozero\`)에도 라이브러리 리소스를 동기화해야 함

---

## 3. Antigravity 수행 작업 이력

### 2026-11-19 (대화 `0c6dda39`, 커밋 `60efb53`, `2dc8b5e`, `6fc4127`)
1. **OLED(SSD1306/SH1106) 지원 & 3.3V 안전 회로도 교체 (`60efb53`)** 및 **`0.6.3` 릴리즈 (`2dc8b5e`)**:
   - SSD1306/SH1106 OLED 지원 추가, 초음파/LCD 회로도를 3.3V 안전 SVG로 교체 (en/ko/uz).
   - `changelog.rst` 업데이트 및 `0.6.3` 태그/GitHub 릴리즈 배포.
2. **모듈화 리팩터링 (`6fc4127`, `v0.7.0`)**:
   - Pico W 가용 RAM(180~190KB)에서 단일 파일(111KB) 로드 시 `from picozero import pinout; pinout()`만 실행해도 `MemoryError`가 발생하던 문제 해결.
   - `picozero`를 `espzero`와 유사한 패키지 모듈 구조로 분리하고 `docs/conf.py`(`time.sleep_ms` mock), `gettingstarted.rst`(en/ko/uz) 갱신.

### 2026-11-22 ~ 11-25 (대화 `f6c6be3d`, `6242cdd7`, 커밋 `82ebcdc`, `0d571b8`, `c173cd9`, `71eb473`, `736cc47`, `3bf5396`)
3. **서보 모터(SG-90) `VBUS`(5V) 회로도 수정 & 스텝퍼 모터 문서 추가**:
   - SG-90 서보 전원 결선을 3.3V → `VBUS` (USB 5V, Pin 40) 회로도로 수정하고, Sphinx RST 백틱 깨짐(`**``VBUS``**` → `` ``VBUS``\ ``)을 en/ko/uz 전체에서 수정.
   - `espzero` 문서를 참고해 스텝퍼 모터 회로도(SVG) 및 예제 코드를 추가 (초기 커밋 시 신규 SVG 파일 누락을 `71eb473`에서 보완).
   - 3개국어(en/ko/uz) Getting Started 가이드 및 Thonny 파일 전송 스크린샷 보완.

### 2026-11-27 ~ 12-03 (커밋 `98c9b0e`, `956df2a`, `b2eeb24`, `84c19e0`, `921a1c7`)
4. **RGBLED 색상 이름 문자열 지원 & `WiFi` 헬퍼 추가 (`v0.7.1`)**:
   - `RGBLED`에서 `'red'`, `'cyan'`, `'orange'` 등 색상 이름 문자열 지원 및 3개국어 레시피/예제 반영 (`98c9b0e`, `956df2a`).
   - `espzero`와 호환되는 `WiFi` 헬퍼 클래스 추가 및 `0.7.1` 릴리즈 (`b2eeb24`).
   - 우즈베크어 용어 교정(`muharriri` → `editori`) 및 한/우 튜토리얼 링크 추가 (`84c19e0`, `921a1c7`).

---

## 4. 주요 설계 결정·주의사항·알려진 이슈
- **Sphinx RST 문법 엄수**: 문서는 Markdown(`.md`)이 아니라 **reStructuredText(`.rst`)**입니다. `**``code``**`처럼 중첩 인라인 마크업을 쓰면 Read the Docs에서 백틱이 그대로 노출됩니다. 인라인 리터럴 뒤 공백 없이 괄호 등이 붙을 때는 `` ``VBUS``\ (USB 5V) `` 형식을 사용하세요.
- **신규 에셋 커밋 누락 주의**: 문서에 새 SVG/이미지/예제 파일을 추가할 때 `git status`로 untracked 파일이 빠지지 않도록 반드시 함께 스테이징하세요.
- **API 일관성**: `picozero-rw`는 `espzero`의 기준 API 역할을 합니다 (`pico_temp_sensor` ↔ `esp_temp_sensor`, `RGBLED` 색상 문자열, `WiFi` 등).
- **하드웨어 배포 경로**: MicroPython `sys.path`가 `['', '.frozen', '/lib']`이므로, Pico 루트(`/picozero/`) 또는 `/lib/picozero/` 어느 쪽에 올려도 동작합니다.
- **오디오/비전 미포함**: `espzero 0.1.2`의 카메라(`vision.py`)·I2S 오디오(`audio.py`) 스트리밍은 ESP32-S3 전용이므로 `picozero`에는 해당 사항이 없습니다.

---

## 5. 미완료 작업 / 다음 할 일
- 현재 `main` 브랜치 작업 트리 깨끗함 (`v0.7.1`).
- 향후 `espzero`와 공통 API 추가 시 3개국어(`docs/`, `docs/ko/`, `docs/uz/`) 동기화 및 `C:\dev\mu\mu64` 리소스 동기화 유지.

---

## 6. 사용자 선호 및 작업 규칙
- **즉시 적용**: Fast 모드에서는 확인 없이 바로 수정 적용 (단, 사용자가 명시적으로 원인/계획 먼저 보고하라고 한 경우 준수).
- **최소 변경 원칙**: 불필요한 대규모 수정 지양.
- **3개국어 동기화**: 기능/문서 변경 시 특별한 언급이 없어도 한국어·영어·우즈베크어 문서를 함께 챙기는 것이 기본 워크플로우.
