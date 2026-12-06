문서 4 · 환경

# 환경 요구사항

설치·검증 체크리스트 원문 전체와, 이 머신에서 실제로 실행한 환경 점검 결과.

[허브](../README.md)[1 · 기획](./01-plan.md)[2 · 설계서](./02-design.md)[3 · 개발 기록](./03-devlog.md)4 · 요구사항[5 · 실제 화면](./05-screens.md)

이 문서에 대하여

`docs/REQUIREMENTS.md` 원문 전체와, 이 문서를 쓰는 시점에 `python backend/tools/doctor.py`로 실제 점검한 결과를 함께 싣는다.

## 지금 이 머신의 실제 점검 결과

**통과 12**플랫폼 · 의존성 · config · 키 · GPU\
오디오 · 런처 · 데이터 · 바인딩\
전사 로깅 · 캡처 보호

**주의 4**Python 3.12 · Ollama 미기동\
IPC 토큰 미설정 · 녹음 켜짐\
보존기간 무제한

**실패 0**기본 실행을 막는 항목 없음

**점검 항목 16**환경 5 · 런타임 4\
보안·프라이버시 6 · 데이터 1

주의 4건 중 2건(녹음 켜짐 · 보존기간 무제한)은 [개발 기록 §6](../README.md)의 설계 이탈과 같은 항목이다.

doctor 출력 (2026-08-12) — 가공하지 않음

| 항목 | 결과 | 내용 |
| --- | --- | --- |
| 플랫폼 | OK | Windows — WASAPI loopback 로 상대 오디오 캡처 |
| Python | WARN | 3.12.6 — 오프라인은 OK, 라이브 캡처·whisper 는 3.11 권장 |
| 의존성 | OK | 핵심·선택 모두 설치됨 |
| config.yaml | OK | 유효 |
| API 키 | OK | 등록된 키 없음(0/6) — 완전 로컬 모드 |
| Ollama | WARN | 미응답 → `ollama serve` 필요 (실행하면 정상 동작 확인됨) |
| GPU | OK | 여유 VRAM 7,259 MiB |
| 오디오 장치 | OK | loopback 3개 · mic 2개 |
| 런처 줄바꿈 | OK | 5개 규약 준수(.bat=CRLF · unix=LF) |
| 데이터 완전성 | OK | 13/13 원본 완전 — 모든 데이터 추출·회계됨 |
| IPC 바인딩 | OK | 127.0.0.1 |
| IPC 인증 | WARN | 토큰 미설정 — 같은 PC의 임의 프로세스가 접속 가능 |
| 오디오 녹음 | WARN | 켜짐(WAV 아카이브) — `--no-record`로 끄기 |
| 보존기간 | WARN | 무제한 — 자동 삭제 설정 권고(PIPA §21) |
| 전사 로깅 | OK | INFO(발화 id·길이만) — 전사문은 DEBUG 에서만 |
| 화면캡처 보호 | OK | 켜짐(화면공유서 숨김) |

## 설치하지 않고 실행하기

##### 포터블

폴더를 복사하고 `START.bat`(GPU) 또는 `START-CPU.bat`. 독립 Python 런타임·모델·Ollama·Electron 이 전부 폴더 안에 있어 **아무것도 설치하지 않는다**.

##### 소스 실행

아래 원문의 절차대로 venv·npm 설치. 오프라인 파이프라인은 API 키·오디오 장치·GPU 없이도 결정적으로 돈다(`--stt scripted --llm mock`).

## 원문 — docs/REQUIREMENTS.md

# Meeting Copilot — 개발 환경 요구사항 및 설치 가이드 (REQUIREMENTS.md)

설계서 v1.0 (§2 기술 스택) 기준. 대상: Windows 11 x64.

---

## 1. 시스템 사전 요구사항

| 항목 | 요구 버전 | 확인 명령 | 비고 |
| --- | --- | --- | --- |
| Python | 3.11.x (64-bit) | `python --version` | 3.12+는 soundcard/onnxruntime 호환 확인 전까지 금지 |
| Node.js | 20 LTS 이상 (22 권장) | `node --version` | Electron 33 요구사항 |
| Git | 최신 | `git --version` |  |
| Visual C++ 재배포 패키지 | 2015–2022 x64 | — | onnxruntime·ctranslate2 런타임 의존 |
| (선택) CUDA 12 + cuDNN 9 | — | `nvidia-smi` | faster-whisper GPU 가속 시에만 |

\> **경로 주의 (하네스 공통 규칙)**: 사용자 프로필 경로에 공백이 있는 환경("Windows11 K")에서는 > 가상환경을 공백 없는 경로(예: `C:\dev\meeting-copilot\.venv`)에 생성한다. > PowerShell은 세션마다 `[Console]::OutputEncoding = [Text.Encoding]::UTF8` 및 > `$env:PYTHONUTF8 = "1"` 설정을 전제로 한다.

---

## 2. 백엔드 설치 (Python)

```powershell
# 프로젝트 루트에서
cd C:\dev\meeting-copilot\backend

python -m venv C:\dev\meeting-copilot\.venv
C:\dev\meeting-copilot\.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 2.1 requirements.txt 패키지 구성 요약

| 그룹 | 패키지 | 용도 (설계서 참조) |
| --- | --- | --- |
| 오디오 | `soundcard`, `soxr`, `numpy` | WASAPI loopback/mic 캡처, 16kHz 리샘플 (§5.1) |
| VAD | `onnxruntime` | Silero VAD v5 실행 (§5.2) |
| STT | `deepgram-sdk`, `faster-whisper` | 기본/폴백 전사 (§5.3) |
| LLM | `anthropic` | 번역·판별·답변·요약 스트리밍 (§5.4–5.7) |
| IPC | `websockets` | 오버레이 UI와 localhost WS (§5.8) |
| 저장/설정 | `aiosqlite`, `PyYAML`, `keyring`, `pydantic` | SQLite, config, 자격증명, 스키마 검증 (§4, §11, §12) |
| 로깅 | `structlog` | JSON 로그 (§10) |
| 개발 | `pytest`, `pytest-asyncio`, `pyinstaller` | 테스트·패키징 (§14, §2) |

### 2.2 모델 자산 다운로드 (pip 외 자산)

pip로 설치되지 않는 파일 자산 2종은 최초 1회 스크립트로 받는다.

```powershell
python scripts\download_models.py
```

| 자산 | 크기(약) | 배치 경로 | 출처 |
| --- | --- | --- | --- |
| Silero VAD v5 ONNX (`silero_vad.onnx`) | \~2 MB | `backend/assets/` | snakers4/silero-vad 공식 릴리스 |
| faster-whisper `large-v3-turbo` 모델 | \~1.6 GB | `%LOCALAPPDATA%\MeetingCopilot\models\` | Hugging Face (Systran/faster-whisper-large-v3-turbo), 최초 폴백 사용 시 자동 다운로드도 가능 |

\> 오프라인 폴백을 당장 쓰지 않는다면 whisper 모델 다운로드는 생략 가능 — 최초 폴백 전환 시점에 자동 수신된다. 단, 회의 중 1.6GB 다운로드가 시작되는 상황을 피하려면 사전 다운로드를 권장한다.

### 2.3 API 키 등록 (평문 저장 금지 — 설계서 §11)

```powershell
# Windows Credential Manager에 저장 (config.yaml에는 키를 쓰지 않는다)
python - <<'PY'
import keyring
keyring.set_password("meeting-copilot", "anthropic_api_key", "sk-ant-...")
keyring.set_password("meeting-copilot", "deepgram_api_key", "dg-...")
PY
```

---

## 3. 프론트엔드 설치 (Electron)

```powershell
cd C:\dev\meeting-copilot\frontend
npm install
```

### 3.1 package.json 주요 의존성

| 그룹 | 패키지 | 용도 |
| --- | --- | --- |
| 런타임 | `react`, `react-dom` | 오버레이 UI (§9) |
| 런타임 | `react-virtuoso` | 라이브 탭 가상 스크롤 타임라인 |
| 런타임 | `react-markdown` | 요약 탭 markdown 렌더 |
| 런타임 | `koffi` | `SetWindowDisplayAffinity` FFI 폴백 — 화면공유 캡처 제외 (§5.9) |
| 개발 | `electron@33`, `electron-builder` | 셸·패키징 |
| 개발 | `vite`, `vite-plugin-electron`, `typescript` | 빌드 체인 |
| 개발 | `tailwindcss`, `postcss`, `autoprefixer` | 스타일 |

---

## 4. 설치 검증 체크리스트

설치 직후 아래를 순서대로 실행해 환경을 확증한다.

```powershell
# (1) 오디오 디바이스 열거 — loopback 대상이 보여야 함
python -c "import soundcard as sc; print([m.name for m in sc.all_microphones(include_loopback=True)])"

# (2) VAD 로드
python -c "import onnxruntime as rt; rt.InferenceSession('backend/assets/silero_vad.onnx'); print('VAD OK')"

# (3) LLM 연결 (키 등록 후)
python scripts\smoke_anthropic.py     # 'ping' 1회 호출, 첫 토큰 지연 출력

# (4) Deepgram 연결
python scripts\smoke_deepgram.py      # 1초 무음 스트림 왕복 확인

# (5) 프론트 기동
cd frontend; npm run dev              # 오버레이 창 표시 확인
```

| 검증 항목 | 합격 기준 |
| --- | --- |
| (1) loopback 디바이스 | 기본 출력 디바이스의 loopback 항목이 목록에 존재 |
| (3) Anthropic 첫 토큰 | \< 1.5s |
| (4) Deepgram 핸드셰이크 | \< 1.0s |

(1)에서 loopback 디바이스가 비어 있으면 설계서 §2의 유일한 교체 후보인 `pyaudiowpatch>=0.2.12`로 전환한다 (requirements.txt에서 soundcard 행 교체).

---

## 5. 알려진 설치 이슈 (Windows)

| 증상 | 원인 | 조치 |
| --- | --- | --- |
| `pip install soundcard` 후 import 오류 | 32-bit Python | 64-bit Python 3.11 재설치 |
| onnxruntime `DLL load failed` | VC++ 재배포 패키지 누락 | vc_redist.x64 설치 |
| keyring이 키를 못 찾음 | 다른 사용자 계정/권한으로 등록 | 앱 실행 계정과 동일 계정에서 §2.3 재실행 |
| npm install 중 electron 다운로드 실패 | 프록시/방화벽 | `ELECTRON_MIRROR` 환경변수로 미러 지정 |
| PyInstaller 빌드 후 onnx 모델 미포함 | 자산 미수집 | spec 파일 `datas`에 `backend/assets` 추가 (M3 패키징 단계 항목) |

---

## 6. 버전 고정 정책

- `requirements.txt`는 **호환 범위 핀**(`>=,<`)을 사용한다. M3(제품화) 진입 시 `pip freeze > requirements.lock.txt`로 전체 고정본을 생성하고, 이후 CI는 lock 파일로 설치한다.
- 프론트는 `package-lock.json`을 저장소에 커밋한다.
- Python 3.12/3.13 승격은 soundcard·onnxruntime·ctranslate2 3종의 공식 지원 확인 후 별도 이슈로 진행한다.

원문: docs/REQUIREMENTS.md (전문) · 점검: python backend/tools/doctor.py (2026-08-12 실행)