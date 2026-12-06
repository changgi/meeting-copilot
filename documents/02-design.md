문서 2 · 규범 문서

# 설계 명세

구현 기준이 되는 규범 설계서 원문 전체(485행)와, 조항별로 지금 코드가 그것을 지키고 있는지의 대조.

[허브](../README.md)[1 · 기획](./01-plan.md)2 · 설계서[3 · 개발 기록](./03-devlog.md)[4 · 요구사항](./04-requirements.md)[5 · 실제 화면](./05-screens.md)

이 문서에 대하여

`docs/02-설계서-v1.md`는 이 프로젝트의 **규범 문서**다 — 인터페이스·메시지 스키마·상태 머신·지연 예산이 전부 구속력을 갖고, 다르게 구현하려면 사유를 남겨야 한다. 아래에 **원문 485행 전체**를 싣되, 먼저 규범 항목별로 지금 어떻게 되어 있는지 대조한다.

## 구조 — 원문의 ASCII 도해를 도형으로

설계서 §3.1과 §5.6은 모노스페이스 아트로 그려져 있다(원문은 아래에 그대로 있다). 같은 내용을 도형으로 옮기면 이렇게 된다 — 지금 코드가 실제로 이 모양이다.

**그림 1.** §3.1 프로세스·워커 구성. 오디오 캡처만 전용 스레드이고 나머지는 asyncio Task 이며, 워커끼리 직접 부르지 않고 EventBus 로만 연결된다(§3.2). 이 결정 덕분에 §5.1의 AudioSource 교체가 파이프라인 수정 없이 성립했다.

**그림 2.** §5.6 투기 실행 상태 머신. 커밋 판정은 토큰 Jaccard ≥ 0.80 이며, 구현에는 여기에 더해 "final 에서 감정이 감지되면 유사해도 재생성" 조건이 추가돼 있다.

## 규범 항목별 구현 대조

설계서 조항 → 현재 코드

| 조항 | 규범 내용 | 구현 | 상태 |
| --- | --- | --- | --- |
| §3.2 | 오디오 캡처만 전용 스레드 2개, 나머지는 asyncio Task | 그대로. 워커 간 통신은 EventBus 단일 경로 | 일치 |
| §3.2 | 구독자 큐 256 초과 시 **가장 오래된 항목 drop** | `core/bus.py::_offer`. 로그에 overflow 경고 2,400회 기록 | 일치 |
| §4 | 5개 dataclass, 필드명 변경 금지(IPC 결합) | 유지. `AnswerSuggestion`에 `script_ko` 1필드 추가 | 확장 |
| §4.1 | SQLite 5개 테이블 | 동일 + `turns.speaker_name`, `answers.script_ko` 2컬럼 추가 | 확장 |
| §4.1 | **오디오 원본은 어떤 경우에도 디스크에 저장하지 않는다** | 세션 녹음이 기본 ON — `recording.wav`·`audio_remote.wav` 생성 | 위반 |
| §5.1 | AudioSource 프로토콜(교체 지점) | live·replay·rtms·rtms-replay 4종이 같은 프로토콜로 교체됨 | 검증됨 |
| §5.2 | VAD 파라미터(threshold·min_speech·min_silence) | 유지 + **max_speech_ms=20초 캡 추가**(버퍼 폭주·OOM 방지) | 확장 |
| §5.3 | Deepgram 기본 / whisper 폴백 | 순서가 뒤집혀 whisper 기본. STT 제공자 7종으로 확대 | 변경 |
| §5.6 | 투기 상태 머신 · Jaccard 임계 0.80 | 그대로 + 감정 감지 시 재생성 조건 추가 | 일치 |
| §6 | IPC 봉투 `{v,type,ts,payload}` | 유지. 클라이언트 명령이 5종 → **66종** | 일치 |
| §7 | 프롬프트 4종(번역·답변·요약·판별) | 번역·답변은 실패 사례를 반영해 대폭 하드닝, 요약은 원안 유지 | 개정 |
| §8 | 지연 예산 5구간 + 투기 성공률 60% | 로컬 구성에서 1/5 통과, 투기 커밋 0/11 | 미달 |
| §11.1 | API 키는 keyring 에만 | 준수. 등록 키 0개(완전 로컬) | 일치 |
| §11.5 | IPC localhost + 일회성 토큰 | 바인딩 준수. 토큰 미설정 시 경고 후 허용(개발 편의) | 완화 |
| §15 | M1–M4 완료 기준 | 네 개 모두 충족(M4는 무수정 소스 교체로 검증) | 완료 |

가장 큰 이탈

§4.1의 **오디오 원본 미저장** 규범이 지켜지지 않는다. 세션 아카이브(회의록·복기·후처리)가 원본을 요구했기 때문이고, `--no-record`로 끌 수 있으며 `doctor`가 경고로 보고한다. 그래도 규범 위반이므로 기본값을 되돌리거나 설계서를 개정해야 한다 — [개발 기록 §6](./03-devlog.md)에 회계돼 있고, [문서 5의 설정 화면](./05-screens.md)에서 그 체크박스를 직접 볼 수 있다.

## 원문 — docs/02-설계서-v1.md

# Meeting Copilot 상세 설계서 v1.0

| 항목 | 내용 |
| --- | --- |
| 문서 상태 | 확정 (Confirmed) — 본 문서의 결정사항은 구현 기준이며, 변경 시 개정 이력에 기록한다 |
| 기반 문서 | meeting-copilot-기획프롬프트.md |
| 대상 플랫폼 | Windows 11 (x64) |
| 작성일 | 2026-07-14 |

---

## 1. 문서 범위와 용어

본 문서는 실시간 회의 통번역 + 답변 제안 오버레이 앱의 **구현 가능한 수준의 설계**를 확정한다. 모든 인터페이스·메시지 스키마·상태 머신·지연 예산은 규범(normative)이며, 구현은 본 문서를 따른다.

| 용어 | 정의 |
| --- | --- |
| Utterance | VAD가 절단한 하나의 연속 발화 구간 |
| Partial | STT가 발화 진행 중 내보내는 잠정 전사 결과 (변경 가능) |
| Final | STT가 발화 종료 후 확정한 전사 결과 (불변) |
| Speculation | Final 확정 전 Partial 기반으로 답변 생성을 선시작하는 것 |
| Turn | 타임라인에 표시되는 발화 1건 (utterance 1:1 대응) |
| Session | 앱 시작\~종료(또는 회의 단위 리셋)까지의 기록 단위 |

---

## 2. 확정 기술 스택과 결정 근거

| 계층 | 확정 | 결정 근거 (대안 대비) |
| --- | --- | --- |
| 백엔드 런타임 | **Python 3.11 + asyncio 단일 프로세스** | 워커 모델이 I/O 바운드(오디오 큐·API 스트림)이므로 GIL 영향 미미. Rust 대비 개발 속도 우위 |
| 오디오 캡처 | **`soundcard` 라이브러리 (WASAPI loopback + mic)** | Windows 11에서 가상 케이블 설치 없이 loopback 지원. `pyaudiowpatch`는 PortAudio 포크 의존이라 배제 |
| VAD | **Silero VAD v5 (ONNX Runtime, CPU)** | 프레임당 \<1ms, 오프라인, 언어 무관 |
| STT | **1순위 Deepgram Nova-3 스트리밍(WebSocket)** / 폴백 **faster-whisper(large-v3-turbo, 로컬)** | Deepgram은 interim(partial) 지연 \~300ms, `endpointing` 파라미터로 발화 종료 감지 내장. 폴백은 오프라인·비용 0 |
| LLM | **Anthropic API**: 질문판별·번역 = `claude-haiku-4-5`, 답변생성·요약 = `claude-sonnet-4-6` (모두 스트리밍) | 판별/번역은 저지연·저비용 경로, 생성은 품질 경로로 라우팅 분리 |
| UI 셸 | **Electron 33+** (오버레이 창) | `SetWindowDisplayAffinity` 네이티브 호출은 `koffi` FFI로 수행. Tauri는 Rust 툴체인 추가 부담으로 배제 |
| UI 프레임워크 | React 18 + Tailwind (단일 renderer) |  |
| IPC | **백엔드 내장 WebSocket 서버(`websockets`, 127.0.0.1:8765) ↔ Electron renderer** | 프로세스 분리로 Python/Node 각자 최적 생태계 사용. localhost 한정 바인딩 |
| 저장소 | SQLite (`aiosqlite`) + 회의 종료 시 Markdown 내보내기 |  |
| 설정 | `config.yaml` + API 키는 **Windows Credential Manager**(`keyring`) | 평문 키 저장 금지 |
| 패키징 | 백엔드: PyInstaller onedir / 프론트: electron-builder. Electron이 백엔드 exe를 child process로 기동 | 단일 설치본 |

---

## 3. 시스템 아키텍처

### 3.1 프로세스 구성

```
┌────────────────────────────── Windows 11 ──────────────────────────────┐
│                                                                        │
│  ┌─────────── Electron (UI 프로세스) ───────────┐                        │
│  │  Main: 창 관리, WDA_EXCLUDEFROMCAPTURE,      │                        │
│  │        글로벌 단축키, 백엔드 프로세스 수명관리   │                        │
│  │  Renderer: React 오버레이 (라이브/요약/번역/메모)│                       │
│  └──────────────△──────────────────────────────┘                        │
│                 │ WebSocket (ws://127.0.0.1:8765, JSON)                 │
│  ┌──────────────▽────────── Python 백엔드 (단일 asyncio 프로세스) ──────┐ │
│  │                                                                    │ │
│  │  AudioCapture(loopback) ─┐                                         │ │
│  │  AudioCapture(mic) ──────┤→ VADWorker → STTAdapter ─┐              │ │
│  │                          │   (Silero)   (Deepgram/   │ Transcript   │ │
│  │                          │              Whisper)     │ EventBus     │ │
│  │                                                      ▽              │ │
│  │   ┌───────────────┬──────────────────┬─────────────────────┐       │ │
│  │   ▽               ▽                  ▽                     ▽       │ │
│  │  TranslationWorker QuestionClassifier AnswerGenerator  Summarizer  │ │
│  │   (Haiku 스트리밍)   (Haiku, 저지연)     (Sonnet, 투기실행)  (Sonnet,   │ │
│  │        │               │                  │              유휴시)    │ │
│  │        └───────────────┴────────┬─────────┴──────────────┘         │ │
│  │                                 ▽                                  │ │
│  │                          IPCGateway(WS) ── SessionStore(SQLite)    │ │
│  └────────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────┘
```

### 3.2 동시성 모델 (확정)

- 오디오 캡처만 **전용 스레드 2개**(loopback, mic)에서 블로킹 read → `asyncio.Queue`로 프레임 push (`loop.call_soon_threadsafe`).
- 그 외 모든 워커는 asyncio Task. 워커 간 통신은 **EventBus(단일 publish → 다중 subscriber queue)** 로 통일한다.
- 각 subscriber queue는 `maxsize=256`, 초과 시 **가장 오래된 항목 drop + 경고 로그** (실시간성 우선, 백프레셔로 전체 정지 금지).

### 3.3 EventBus 토픽 (확정)

| 토픽 | 발행자 | 구독자 |
| --- | --- | --- |
| `audio.frame.{src}` | AudioCapture | VADWorker |
| `stt.partial` / `stt.final` | STTAdapter | Translation, Classifier, AnswerGen, IPC |
| `nlp.translation.partial/final` | TranslationWorker | IPC, SessionStore |
| `nlp.question.detected` | QuestionClassifier | AnswerGenerator, IPC |
| `nlp.answer.delta/complete/cancelled` | AnswerGenerator | IPC, SessionStore |
| `nlp.summary.updated` | Summarizer | IPC, SessionStore |
| `sys.status` / `sys.cost` | 각 워커 | IPC |

---

## 4. 데이터 모델 (규범 타입 정의)

```python
# core/models.py
from dataclasses import dataclass, field
from enum import Enum
import time, uuid

class Speaker(str, Enum):
    REMOTE = "remote"   # loopback 소스
    ME = "me"           # mic 소스

class Lang(str, Enum):
    EN = "en"
    KO = "ko"

def now_ms() -> int:
    return int(time.time() * 1000)

@dataclass
class AudioFrame:
    source: Speaker
    pcm: bytes                 # 16kHz, mono, s16le
    ts_ms: int                 # 캡처 시각 (파이프라인 지연 측정 기준점)

@dataclass
class TranscriptEvent:
    utterance_id: str          # uuid4. partial→final 동안 불변
    source: Speaker
    text: str
    lang: Lang                 # STT가 감지한 언어
    is_final: bool
    ts_capture_ms: int         # 해당 utterance 첫 프레임 캡처 시각
    ts_emit_ms: int = field(default_factory=now_ms)
    stt_confidence: float = 1.0

@dataclass
class TranslationEvent:
    utterance_id: str
    text: str                  # 번역문 (누적 전체 텍스트)
    target_lang: Lang
    is_final: bool
    ts_emit_ms: int = field(default_factory=now_ms)

@dataclass
class QuestionSignal:
    utterance_id: str
    probability: float         # 0.0~1.0
    question_type: str         # "direct" | "request" | "opinion" | "clarify"
    detected_on: str           # "partial" | "final"

@dataclass
class AnswerSuggestion:
    answer_id: str             # uuid4. 재생성 시 새 id
    utterance_id: str          # 답변 대상 질문
    generation: int            # 투기 세대 번호 (재생성마다 +1)
    strategy_ko: str
    script_en: str
    note_ko: str
    tone: str                  # "concise" | "detailed" | "diplomatic" | "firm"
    is_speculative: bool       # partial 기반 생성 여부
    status: str                # "streaming" | "complete" | "cancelled"
```

### 4.1 SQLite 스키마 (확정)

```sql
CREATE TABLE sessions (
  id TEXT PRIMARY KEY, started_at INTEGER NOT NULL, ended_at INTEGER,
  title TEXT, profile_snapshot TEXT  -- 당시 사용자 프로필(JSON) 고정 보관
);
CREATE TABLE turns (
  utterance_id TEXT PRIMARY KEY, session_id TEXT NOT NULL REFERENCES sessions(id),
  speaker TEXT NOT NULL, lang TEXT NOT NULL,
  text_final TEXT NOT NULL, translation_final TEXT,
  is_question INTEGER DEFAULT 0, question_type TEXT,
  ts_capture_ms INTEGER NOT NULL
);
CREATE TABLE answers (
  answer_id TEXT PRIMARY KEY, utterance_id TEXT NOT NULL REFERENCES turns(utterance_id),
  generation INTEGER, tone TEXT, strategy_ko TEXT, script_en TEXT, note_ko TEXT,
  status TEXT, created_ms INTEGER
);
CREATE TABLE summaries (
  session_id TEXT NOT NULL REFERENCES sessions(id),
  seq INTEGER, upto_utterance_id TEXT, summary_md TEXT, created_ms INTEGER,
  PRIMARY KEY (session_id, seq)
);
CREATE TABLE metrics (
  session_id TEXT, utterance_id TEXT, name TEXT, value_ms INTEGER, created_ms INTEGER
);
```

오디오 원본(PCM)은 **어떤 경우에도 디스크에 저장하지 않는다** (규범).

---

## 5. 모듈 상세 설계

### 5.1 AudioCaptureService

- 인터페이스 (RTMS 어댑터 교체 지점):

```python
class AudioSource(Protocol):
    source_id: Speaker
    async def frames(self) -> AsyncIterator[AudioFrame]: ...
    async def close(self) -> None: ...
```

- 구현 `WasapiLoopbackSource`, `MicSource`: 전용 스레드에서 20ms(320 샘플@16kHz) 단위 read. 디바이스 원 샘플레이트(보통 48kHz)를 `soxr`로 16kHz 리샘플.
- 디바이스 분리 실패 대비: 시작 시 디바이스 열거 결과를 `sys.status`로 UI에 전달, 설정에서 디바이스 수동 선택 가능.
- **에코 억제 규칙**: 스피커 출력에 내 목소리가 섞이는 경우(스피커폰)는 지원 범위 외. 헤드셋 사용을 온보딩에서 권고 문구로 고지. (소프트웨어 AEC는 v2 과제)

### 5.2 VADWorker

- Silero VAD v5, 프레임 32ms 윈도. 파라미터 확정: `threshold=0.5`, `min_speech_ms=250`, `min_silence_ms=600`(발화 종료 판정), `pad_ms=120`.
- 발화 시작 → `utterance_id` 발급, 해당 구간 프레임을 STTAdapter로 스트림 전달. 발화 종료 → STT에 finalize 신호.
- Deepgram 사용 시 Deepgram 자체 `endpointing=600`을 신뢰하고 VAD는 **송출 게이팅(무음 구간 미전송으로 비용 절감)** 용도로만 사용한다. 로컬 whisper 폴백 시 VAD가 발화 절단의 단일 기준이 된다.

### 5.3 STTAdapter

```python
class STTAdapter(Protocol):
    async def start(self) -> None: ...
    async def feed(self, frame: AudioFrame) -> None: ...
    async def events(self) -> AsyncIterator[TranscriptEvent]: ...
```

- **DeepgramAdapter (기본)**: 소스별(WS 연결 2개: remote/me) 연결. 파라미터: `model=nova-3, interim_results=true, smart_format=true, endpointing=600, language=multi`(en/ko 자동 감지). 재연결: 지수 백오프 0.5→8s, 재연결 중 프레임은 8s 링버퍼에 보존 후 재전송.
- **WhisperAdapter (폴백)**: faster-whisper large-v3-turbo, VAD 절단 구간 단위 배치 전사. partial은 1.5s 주기 슬라이딩 재전사로 흉내낸다(품질·지연 열세 명시). Deepgram 401/429/연속 3회 연결 실패 시 자동 폴백 + UI 배너 표시.

### 5.4 TranslationWorker

- 트리거: `stt.partial`(단, 직전 번역 요청 후 텍스트 증가분 ≥ 12자일 때만 — 과호출 방지) 및 `stt.final`(항상).
- Haiku 스트리밍 호출, 시스템 프롬프트는 §7.1. 동일 utterance의 신규 요청 발생 시 **진행 중 요청 즉시 abort** (항상 최신 텍스트 1건만 in-flight).
- 방향: `lang==en → ko`, `lang==ko → en`. 내 발화(ME)도 동일 처리(상대에게 말할 영어 확인 용도).

### 5.5 QuestionClassifier

- 트리거: REMOTE 소스의 `stt.partial` 중 토큰 수 ≥ 6 시점부터 1회, 이후 final에서 1회 (utterance당 최대 2회 호출).
- Haiku, `max_tokens=64`, JSON 강제 출력: `{"is_question": bool, "p": float, "type": "direct|request|opinion|clarify"}`.
- 판정 규칙 (확정): `p ≥ 0.65` → `nlp.question.detected` 발행. partial 단계에서 미달했더라도 final에서 재평가.
- LLM 왕복조차 없이 잡을 수 있는 케이스를 위해 **로컬 휴리스틱 선행**: 문두 wh-word/조동사 도치, 문미 `?`, "궁금", "어떻게 생각" 등 패턴 매치 시 p=0.9로 즉시 발행하고 LLM 호출 생략.

### 5.6 AnswerGenerator — 투기 실행 상태 머신 (핵심)

utterance당 하나의 `SpeculationController`가 아래 상태 머신을 소유한다.

```
IDLE ──question.detected(partial)──▶ SPECULATING(gen=1)
SPECULATING ──stt.final 수신──▶ 유사도 판정
    ├─ sim ≥ 0.80 → CONFIRMED (스트림 계속, is_speculative→false 마킹)
    └─ sim < 0.80 → CANCELLED → REGENERATING(gen=2, final 텍스트로 재생성)
IDLE ──question.detected(final, 투기 없었음)──▶ GENERATING(gen=1)
any ──사용자 [재생성/톤변경]──▶ REGENERATING(gen+=1)
any ──새 REMOTE utterance의 question.detected──▶ 기존 스트림 유지, 새 컨트롤러 생성
```

- **유사도 판정**: 투기 시점 partial 텍스트와 final 텍스트를 소문자·구두점 제거 후 토큰 집합 Jaccard. 임계 0.80.
- 취소는 Anthropic 스트리밍 요청의 HTTP abort로 즉시 수행. 취소된 세대의 델타는 IPC로 `answer.cancelled` 통지 후 UI에서 회수(교체 애니메이션).
- 동시 in-flight 답변 생성은 최대 2개 (초과 시 가장 오래된 미확정 스트림 취소). Sonnet, `max_tokens=700`, 출력은 §7.2 JSON 스키마 스트리밍 파싱(부분 JSON 파서: 필드 단위 델타 방출).

### 5.7 Summarizer

- 트리거: (a) 마지막 요약 이후 REMOTE+ME final 턴 8개 누적, 또는 (b) 90초 경과 중 먼저 도래. 단, AnswerGenerator in-flight 중에는 지연(답변 지연 예산 보호 — API 동시성 양보).
- 롤링 방식: `이전 요약 + 신규 턴들 → 갱신된 요약(≤ 350 tokens, ko)`. `summaries.seq` 증가 저장.

### 5.8 IPCGateway

- `websockets` 서버, 127.0.0.1:8765 고정. 최초 접속 시 Electron main이 기동 시 생성한 **일회성 토큰**(env로 백엔드에 전달)을 첫 메시지로 검증. 불일치 시 즉시 close(4401).
- 서버→클라이언트: EventBus 미러링(§6). 클라이언트→서버: 명령 메시지(§6.2).

### 5.9 Electron 셸

- BrowserWindow: `frame:false, transparent:true, alwaysOnTop:'screen-saver', skipTaskbar:true, resizable:true`.
- 화면공유 캡처 제외: `win.setContentProtection(true)` 를 우선 사용(Electron 내장, 내부적으로 WDA_EXCLUDEFROMCAPTURE). 미동작 OS 조합 대비 `koffi`로 `SetWindowDisplayAffinity(hwnd, 0x11)` 직접 호출 폴백.
- 글로벌 단축키 (확정): `Ctrl+Shift+Space` 표시/숨김, `Ctrl+Shift+C` 클릭스루 토글, `Ctrl+Shift+R` 최신 질문 답변 재생성, `Ctrl+Shift+1..4` 톤 전환.
- 백엔드 수명: main이 spawn, 5s 헬스체크(WS ping) 실패 시 재기동(최대 3회 후 오류 다이얼로그).

---

## 6. IPC 메시지 프로토콜 (규범, JSON)

공통 봉투: `{"v":1, "type": string, "ts": int(ms), "payload": object}`

### 6.1 서버 → 클라이언트

| type | payload 핵심 필드 |  |  |
| --- | --- | --- | --- |
| `turn.partial` | `utterance_id, speaker, lang, text` |  |  |
| `turn.final` | `utterance_id, speaker, lang, text, confidence` |  |  |
| `turn.translation` | `utterance_id, text, target_lang, is_final` |  |  |
| `turn.question` | `utterance_id, p, question_type` |  |  |
| `answer.delta` | \`answer_id, utterance_id, generation, field("strategy_ko"\ | "script_en"\ | "note_ko"), delta\` |
| `answer.complete` | `answer_id, tone, is_speculative` |  |  |
| `answer.cancelled` | \`answer_id, reason("resped"\ | "superseded"\ | "user")\` |
| `summary.updated` | `seq, summary_md` |  |  |
| `sys.status` | \`stt("deepgram"\ | "whisper"\ | "down"), audio_devices, warnings\[\]\` |
| `sys.cost` | `session_usd_est, tokens_in, tokens_out, stt_seconds` |  |  |

### 6.2 클라이언트 → 서버

| type | payload |
| --- | --- |
| `cmd.regenerate` | `utterance_id, tone?` |
| `cmd.set_tone` | `tone` (기본 톤 변경) |
| `cmd.set_profile` | `profile_md` (사용자 프로필 텍스트) |
| `cmd.session.reset` / `cmd.session.export` | — / `format:"md"` |
| `cmd.audio.select` | `speaker, device_id` |

버전 필드 `v` 불일치 시 양측 모두 해당 메시지를 무시하고 `sys.status.warnings`에 기록한다.

---

## 7. 프롬프트 설계 (규범 템플릿)

### 7.1 번역 (Haiku)

```
system: 회의 실시간 통역사다. 입력을 {target_lang}로 번역만 출력한다.
구어체 유지, 필러("um","그") 제거, 숫자·고유명사 보존. 설명·따옴표 금지.
user: {text}
```

### 7.2 답변 생성 (Sonnet) — JSON 스트리밍

```
system: 너는 아래 인물의 실시간 회의 코파일럿이다. 상대의 발화(영어)에 대해
이 인물이 "직접 말할" 답변을 준비한다.
[프로필] {profile_md}
[회의 요약] {rolling_summary}
[최근 대화] {last_n_turns(n=10, "SPEAKER: text" 형식)}
[톤] {tone} — concise:2~3문장 / detailed:구조화 5문장 내 / diplomatic:완곡+대안 / firm:입장 고수
반드시 아래 JSON만 출력:
{"strategy_ko": "한 줄 전략", "script_en": "그대로 읽을 수 있는 영어 답변", "note_ko": "발음·뉘앙스·주의점 해설"}
사실을 지어내지 말 것. 프로필/요약에 없는 수치·약속은 "확인 후 회신" 형태로 처리.
user: [상대 질문] {question_text} (질문 유형: {question_type}, 잠정 텍스트 여부: {is_partial})
```

### 7.3 롤링 요약 (Sonnet)

```
system: 회의 서기. 기존 요약을 신규 대화로 갱신한다. 출력: 한국어 markdown,
섹션 고정 = ## 논의 흐름 / ## 결정사항 / ## 열린 질문 / ## 내 액션아이템. 350토큰 이내.
user: [기존 요약]{prev}\n[신규 턴]{turns}
```

---

## 8. 지연 예산 분해 (규범 — metrics 테이블로 실측 검증)

기준점 T0 = 상대 발화 **종료** 시각. 목표: 번역 확정 ≤ 1.0s, 답변 첫 토큰 ≤ 1.5s (투기 성공 시 ≤ 0s).

| 구간 | 예산 | 측정 metric name |
| --- | --- | --- |
| 캡처→STT 프레임 도달 | 60ms | `audio_to_stt` |
| STT partial 첫 방출 (발화 시작 기준) | 500ms | `stt_first_partial` |
| STT final 방출 (T0 기준) | 700ms | `stt_final` |
| 번역 final (T0 기준) | 1,000ms | `translation_final` |
| 질문 판별 (partial 기준) | 350ms | `classify_latency` |
| 답변 첫 델타 (T0 기준, 비투기 경로) | 1,500ms | `answer_first_delta` |
| 투기 성공률 (sim≥0.8 비율) | ≥ 60% | `speculation_hit` |

각 utterance마다 위 지표를 metrics 테이블에 기록하고, 세션 종료 시 p50/p95 리포트를 로그로 출력한다. **p95가 예산의 1.5배를 초과하면 릴리스 차단 기준**으로 삼는다.

---

## 9. UI 상세 설계

### 9.1 레이아웃

- 기본 크기 420×720, 우측 상단 도킹. 상단 바: 탭(라이브·요약·번역·메모) + 상태 점(STT 연결) + 비용 표시 + 투명도 슬라이더.
- **라이브 탭**: 가상 스크롤 타임라인. 턴 카드 = \[화자 뱃지\]\[원문(partial은 회색 이탤릭→final 확정색)\]\[번역(보조색)\]. 질문 턴은 좌측 보더 강조 + "질문" 뱃지.
- **답변 카드**: 질문 턴 직하단 삽입. 헤더(전략_ko, 톤 셀렉터) / 본문(script_en, 폰트 크게 — 읽으며 말하는 용도) / 푸터(note_ko 접기) / 버튼(재생성·짧게·복사). 투기 생성 중에는 카드 우상단 "미리 생성 중…" 라벨, final 확정 시 라벨 제거 또는 교체 애니메이션.
- **요약 탭**: summary_md 렌더 + "지금 갱신" 버튼(`cmd`는 summarizer 강제 트리거).
- **번역 탭**: 번역만 큰 글씨로 흐르는 자막 모드(발표 청취용).
- **메모 탭**: 로컬 자유 메모, 세션 export에 포함.

### 9.2 상태 표현 규칙

- partial 텍스트는 절대 확정색으로 렌더하지 않는다 (오독 방지).
- `answer.cancelled(reason=superseded)` 수신 시 기존 카드 내용을 350ms 크로스페이드로 신규 세대에 교체 — "답이 바뀌는" 어색함 최소화.
- STT 폴백(whisper) 중에는 상단에 노란 배너 "오프라인 전사 모드 — 지연 증가".

---

## 10. 오류 처리·복구 (규범)

| 장애 | 감지 | 조치 |
| --- | --- | --- |
| Deepgram WS 단절 | close/error 이벤트 | 백오프 재연결(0.5→8s), 링버퍼 재전송, 3연속 실패 시 Whisper 폴백 |
| Anthropic 429/529 | HTTP 상태 | 답변: 1회 재시도 후 실패 카드+수동 재생성 버튼. 번역: 해당 utterance 스킵(원문만 표시). 요약: 다음 주기로 연기 |
| 오디오 디바이스 소실 | read 예외 | `sys.status` 경고, 3s 간격 재열기, UI에서 디바이스 재선택 유도 |
| 백엔드 크래시 | Electron 헬스체크 | 자동 재기동(≤3회). SQLite는 트랜잭션 단위 커밋이므로 세션 데이터 보존 |
| WS renderer 단절 | onclose | 지수 백오프 재접속, 재접속 시 `session.replay`(최근 50턴) 요청 |
| 시계 급변(절전 복귀) | ts 역행 감지 | 세션 유지, 지연 metric만 해당 구간 무효 마킹 |

로깅: `structlog` JSON, 파일 로테이션(10MB×5). 전사 텍스트는 DEBUG 레벨에서만 기록(기본 INFO에서는 utterance_id와 길이만).

---

## 11. 보안·프라이버시 (규범)

1. API 키: Windows Credential Manager 저장(`keyring`), 메모리 상 문자열 외 어디에도 미기록.
2. 오디오 원본 미저장. 전사·번역·답변 텍스트만 로컬 SQLite (`%LOCALAPPDATA%\MeetingCopilot\data.db`).
3. 네트워크 송신처는 Deepgram·Anthropic 2곳뿐임을 설정 화면에 명시. 텔레메트리 없음.
4. 첫 실행 온보딩에 고지 문구 고정 표기: "회의 녹취·전사에 대한 상대방 고지는 사용자 책임이며, 소속 기관 규정과 관할 법을 준수해야 합니다." 동의 체크 후 진행.
5. IPC는 localhost + 일회성 토큰. 외부 인터페이스 바인딩 금지.

---

## 12. 설정 스키마 (`config.yaml`)

```yaml
audio:
  remote_device: auto        # loopback 대상 출력 디바이스
  mic_device: auto
stt:
  provider: deepgram         # deepgram | whisper
  endpointing_ms: 600
llm:
  classifier_model: claude-haiku-4-5
  translator_model: claude-haiku-4-5
  answer_model: claude-sonnet-4-6
  answer_tone: concise
speculation:
  enabled: true
  min_partial_tokens: 6
  similarity_threshold: 0.80
cost:
  session_limit_usd: 3.00    # 도달 시 답변생성 중지(전사·번역은 유지) + 배너
ui:
  opacity: 0.92
  hotkeys: {toggle: "Ctrl+Shift+Space", clickthrough: "Ctrl+Shift+C"}
profile_md: |               # 답변 생성기에 주입되는 사용자 프로필
  (설정 UI에서 편집)
```

---

## 13. 디렉터리 구조 (확정)

```
meeting-copilot/
├── backend/
│   ├── app.py                  # 엔트리: 워커 조립·기동
│   ├── core/{models.py, bus.py, config.py, metrics.py}
│   ├── audio/{capture.py, vad.py}
│   ├── stt/{base.py, deepgram_adapter.py, whisper_adapter.py}
│   ├── nlp/{translator.py, classifier.py, answer.py, summarizer.py, prompts.py}
│   ├── ipc/{gateway.py, protocol.py}
│   ├── store/{db.py, exporter.py}
│   └── tests/
├── frontend/
│   ├── electron/{main.ts, capture_guard.ts, hotkeys.ts}
│   └── src/{App.tsx, ws.ts, components/{Timeline,TurnCard,AnswerCard,SummaryView,...}}
├── config.yaml
└── CLAUDE.md                   # Claude Code 하네스 (Windows 경로 공백·PowerShell UTF-8 규칙 포함)
```

---

## 14. 테스트 전략

| 레벨 | 대상 | 방법 |
| --- | --- | --- |
| 단위 | 유사도 판정, 부분 JSON 파서, 휴리스틱 질문판별, 프로토콜 직렬화 | pytest, 골든 케이스 |
| 통합(오프라인) | WAV 재생 → 파이프라인 전체 | **ReplayAudioSource**: 준비된 영어 질문 WAV 세트를 AudioSource로 주입, LLM은 recorded-response 목킹. CI에서 결정적 실행 |
| 지연 실측 | metrics p50/p95 | 실 API 연결 스모크 스크립트 `scripts/latency_bench.py`, §8 예산 대조 리포트 |
| 시나리오 | 투기 취소/재생성, STT 폴백, 재연결 | 통합 하네스에서 장애 주입(WS 강제 close 등) |
| 수동 QA 체크리스트 | 오버레이 캡처 제외(Zoom 공유로 확인), 클릭스루, 한영 혼용 발화 | 릴리스 전 필수 |

---

## 15. 마일스톤별 완료 기준 (Definition of Done)

- **M1 (파이프라인 코어)**: ReplayAudioSource + 실 loopback 양쪽에서 `stt.partial/final`·번역이 콘솔 출력. metrics 기록 동작. `stt_final p95 ≤ 900ms`(실 API).
- **M2 (답변 엔진 + 오버레이)**: 질문 감지→투기 생성→final 확정/취소 전 과정이 UI에서 동작. `speculation_hit ≥ 50%`(초기 기준), answer 첫 델타 p95 ≤ 2.0s.
- **M3 (제품화)**: 요약 탭·세션 export·폴백 STT·비용 가드·캡처 제외·온보딩 고지. §8 전 항목 예산 충족.
- **M4 (RTMS 어댑터)**: `RtmsAudioSource`/`RtmsTranscriptSource` 추가, 다자 화자 표시. 기존 파이프라인 코드 무수정으로 소스 교체 성립하면 합격 (인터페이스 설계 검증).

---

## 16. 개정 이력

| 버전 | 일자 | 내용 |
| --- | --- | --- |
| 1.0 | 2026-07-14 | 최초 확정 |

원문: docs/02-설계서-v1.md v1.0 (2026-07-14, 전문) · 대조 근거: 저장소 코드·DB·로그 실측