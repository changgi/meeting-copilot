프로젝트 기록 · 기획 → 설계 → 구현 → 실측

# Meeting Copilot 개발 기록

화상회의 중 상대의 말을 실시간으로 전사·번역하고, 질문이 감지되면 **발화가 끝나기 전부터** 내가 그대로 읽을 답변을 준비하는 Windows 오버레이 앱. 기획 프롬프트 한 장에서 시작해, 지금은 완전 로컬·비용 0으로 돌면서 자기 성능을 스스로 계측·검증하는 시스템이 되었다.

이 페이지는 프로젝트의 규범 문서 전체 — **기획서 · 설계서 · 요구사항 · 실행 매뉴얼** — 를 일곱 개의 문서로 묶은 통합 기록이다. 모든 수치·로그·전사·코드·산출물은 지어낸 것이 아니라 저장소의 **실제 파일에서 집계하거나 그대로 인용**했고, 출처 파일 경로를 함께 적었다.

백엔드

23,543행

프론트엔드

6,867행

테스트

689통과

IPC 명령

66종

계측 행

7,585

세션

158

회의 아카이브

175

표현 뱅크

1,393

[허브](../README.md)[1 · 기획](./01-plan.md)[2 · 설계서](./02-design.md) 3 · 개발 기록[4 · 요구사항](./04-requirements.md)[5 · 실제 화면](./05-screens.md)

문서 세트

[§0 개요](#s0) [§1 기획](#s1) [§2 설계 명세](#s2) [§3 구현 연대기](#s3) [§4 현재 시스템](#s4) [§5 검증과 실측](#s5) [§6 설계 대비 이탈](#s6) [§7 한계와 다음](#s7) [§8 운영 · 부록](#s8)

문서 0

## §0 — 한눈에개요

이 문서는 프로젝트의 모든 규범 문서(기획서·설계서·요구사항·실행 매뉴얼)를 하나로 묶고, 각 주장을 저장소의 실제 자료로 뒷받침한 통합 기록이다.

**Meeting Copilot**은 화상회의 중 상대의 말을 실시간으로 전사·번역하고, 질문이 감지되면 내가 그대로 읽을 답변을 준비하는 Windows 오버레이 앱이다. 기본 구성은 API 키 없이 **완전 로컬·비용 0**(faster-whisper + Ollama)으로 동작한다.

**회의 전**

- 회의 자료 업로드(pdf·pptx·docx·xlsx·hwpx) → 요약 학습
- 브리핑 생성 · 용어집 설정
- 페르소나·톤·프로필 설정
- 내 목소리 등록(클로닝)

**회의 중 — 실시간 루프**

- loopback(상대) · mic(나) 캡처 → VAD 절단
- 전사(partial/final) → 문맥 번역
- 질문 판별 → **투기 답변 생성**(발화 종료 전 시작)
- 톤별 후보 3개 · 감정·자료 근거 반영
- 내 목소리로 발화 · 클립보드 복사 · 직접 질문
- 롤링 요약 갱신 · 비용/상태 표시

**회의 후**

- 녹음·전사·요약·회의록·보고서·ics 자동 생성
- 이력 탭에서 재열람·검색
- 자막·영상 후처리 분석, 예시뱅크 학습
- 지표 누적 → 연구 데이터·논문 갱신

### 실제로 쌓인 것

아래는 추정치가 아니라 저장소의 라이브 데이터베이스·로그·아카이브를 직접 집계한 값이다.

세션(DB)

207

발화 턴

2,426

감지된 질문

396

생성된 답변

1,124

롤링 요약

396

지연 계측

7,585

회의 아카이브

175

로그

2.9GB · 91파일

### 문서 세트

[**문서 1****기획**원본 기획 프롬프트 — 문제 정의, 투기 실행 원칙, Phase 로드맵, 초기 스택 제안](#s1) [**문서 2****설계 명세**규범 설계서 전체 — 아키텍처·데이터 모델·DB 스키마·IPC 프로토콜·프롬프트 실물·오류 매트릭스, 각 항목의 구현 상태 대조](#s2) [**문서 3****구현 연대기**M1–M4와 그 이후 확장 — 실제 로그 트레이스·전사 대조·수정 전후 산출물](#s3) [**문서 4****현재 시스템**UI 구조, 66종 명령 지도, 세션 아카이브 산출물 실물](#s4) [**문서 5****검증과 실측**테스트·환경 점검·지연 분포·DB 2,426턴 분석·로그 census·평가 4종·자동 생성 figure](#s5) [**문서 6****이탈 · 한계 · 운영**설계 대비 이탈 회계, 남은 과제, 설치·실행·진단 가이드](#s6)

읽는 법

각 절의 표·차트·로그·코드는 모두 파일 경로를 함께 적었다. 값이 의심스러우면 그 파일을 열어 확인할 수 있고, 결정적인 수치 세 개(질문 판별·투기 임계·번역 chrF)는 `python backend/tools/run_evals.py` 한 명령으로 재현된다. **미달·위반·미검증 항목은 숨기지 않고 그대로 표기한다** — §6이 그 목록이다.

문서 1

## §1 — 출발점기획

문서 `docs/01-기획프롬프트.md` · 121행. 스캐폴딩 이전에 존재한 유일한 입력.

출발은 한 장의 기획 프롬프트였다. Zoom·Teams·Meet 어느 것이든 상관없이, 회의 화면 위에 떠 있는 반투명 창에서 네 가지를 동시에 하는 Windows 앱을 만든다는 것이었다 — **실시간 전사**, **실시간 통번역**, **AI 답변 제안**, **누적 컨텍스트 요약**.

기획서는 이 넷 중 무엇이 진짜 어려운 문제인지를 한 문장으로 못박았고, 이후 모든 설계가 이 문장에서 파생됐다.

> 핵심 차별점은 "질문 듣기와 동시에 답변이 준비되는" 체감 지연 최소화다. STT 완료 → 번역 → 답변 생성을 직렬로 돌리면 실패한 제품이다. 01-기획프롬프트.md §1

그래서 기획 단계에 이미 파이프라인 그림이 들어 있었다. 아래는 기획서 §3에 적혀 있던 원본 다이어그램을 그대로 옮긴 것이다 — 구현된 시스템(§2 그림 1)과 비교해 보면 뼈대가 그대로 살아남았다.

**docs/01-기획프롬프트.md**§3 실시간 파이프라인 (원문 그대로)

```
[Loopback Audio] ─┐
                  ├→ VAD → 스트리밍 STT (partial/final)
[Mic Audio] ──────┘              │
                                 ├→ (partial 수신 즉시) 스트리밍 번역 워커
                                 ├→ (partial 수신 즉시) 질문 판별기 (경량, <300ms)
                                 │        └→ 질문 확률 임계 초과 시
                                 │           투기적 답변 생성 시작 (LLM 스트리밍)
                                 └→ final 확정 시
                                      ├ 번역 확정 렌더
                                      └ 답변 생성 컨텍스트 보정 (필요 시 재생성)
```

### 기획 단계에서 이미 확정된 것

##### 캡처 방식 — 로컬 우선

WASAPI loopback(상대) + 마이크(나). Zoom 앱 등록·승인·웹훅 서버가 전부 불필요하고 회의 플랫폼과 무관하다. Zoom RTMS는 대안으로 남기되 `AudioSource` 인터페이스를 추상화해 나중에 교체 가능하게 하기로 했다.

##### 화자 구분 — 공짜로 얻는다

캡처 소스 자체가 화자 축이다(loopback = 상대, mic = 나). 별도 diarization이 필요 없다. 다자 회의 화자 분리가 필요해지는 시점에만 RTMS로 전환한다.

##### 지연 예산

상대 발화 종료 기준 — 번역 확정 ≤ 1.0초, 답변 초안 첫 토큰 ≤ 1.5초. 투기 실행이 성공하면 발화가 끝나기 *전에* 표시된다.

##### 비기능 요구

API 키는 OS 자격증명 저장소에만. 오디오 원본은 저장하지 않고 텍스트만 로컬 보관. 워커별 장애 격리. 시간당 비용을 상태바에 표시.

#### Phase 로드맵 (기획서 §7)

**PHASE 1 · MVP**

캡처 → 스트리밍 STT → 콘솔에 원문·번역 출력. 지연 측정 로깅 포함.

**PHASE 2**

질문 판별 + 투기적 답변 생성 + Electron/Tauri 오버레이 라이브 뷰.

**PHASE 3**

롤링 요약·요약 탭·회의록 내보내기·톤 프리셋·화면공유 캡처 제외.

**PHASE 4**

AudioSource 추상화 위에 Zoom RTMS 어댑터 추가, 설정 UI 완성.

각 Phase 종료 시 **지연 예산 달성 여부를 실측(타임스탬프 로그)으로 검증할 것**이라는 조건이 붙어 있었다. 이 한 줄이 나중에 프로젝트의 성격 자체를 바꿔놓는다 — §5의 절반은 이 조건의 귀결이다.

기획 단계 제안 스택 (§4) — "더 나은 대안이 있으면 근거와 함께 제시할 것"이라는 단서가 붙어 있었다

| 계층 | 제안 | 선택 기준 |
| --- | --- | --- |
| 오디오 캡처 | soundcard / cpal | 16kHz mono PCM 리샘플 |
| VAD | Silero VAD (ONNX) | 발화 구간 절단·STT 호출 절약 |
| STT | Deepgram / AssemblyAI · 로컬 대안 faster-whisper | partial 지원 여부 |
| 번역·판별·생성 | Anthropic (Haiku=판별·번역, Sonnet=생성) | 모델 라우팅으로 비용/지연 최적화 |
| 런타임 | Python 3.11+ asyncio 단일 프로세스 | 워커 간 asyncio.Queue |
| UI | Electron 또는 Tauri | always-on-top · 반투명 · 클릭스루 |
| 저장 | 로컬 SQLite | 회의록·요약 아카이브 |

문서 2

## §2 — 규범 문서 · 2026-07-14설계 명세

문서 `docs/02-설계서-v1.md` · 485행 · 상태: 확정(Confirmed). 인터페이스·메시지 스키마·상태 머신·지연 예산은 모두 **규범(normative)**이며, 다르게 구현하려면 먼저 사유를 보고하고 개정 이력에 남긴다.

기획서의 "제안"을 "결정"으로 바꾸고 각 결정에 *대안 대비 근거*를 붙인 문서다. 구현이 참조할 단일 기준점이 되도록 데이터 타입·SQL 스키마·JSON 프로토콜·상태 전이·지연 예산을 코드 수준으로 적어 두었다.

확정 스택과 결정 근거 (설계서 §2)

| 계층 | 확정 | 근거 |
| --- | --- | --- |
| 오디오 캡처 | soundcard | Windows 11에서 가상 케이블 없이 loopback 지원. `pyaudiowpatch`는 PortAudio 포크 의존이라 배제 |
| VAD | Silero VAD v5 (ONNX, CPU) | 프레임당 \<1ms, 오프라인, 언어 무관 |
| STT | Deepgram Nova-3 (1순위) faster-whisper (폴백) | interim 지연 \~300ms, `endpointing`으로 발화 종료 감지 내장. 폴백은 오프라인·비용 0 |
| LLM | Haiku = 판별·번역 Sonnet = 생성·요약 | 저지연 경로와 품질 경로를 모델 라우팅으로 분리 |
| UI 셸 | Electron 33+ | `SetWindowDisplayAffinity`를 koffi FFI로 호출. Tauri는 Rust 툴체인 부담으로 배제 |
| IPC | WebSocket 127.0.0.1:8765 | 프로세스 분리로 Python/Node 각자 최적 생태계 사용. localhost 한정 바인딩 |
| 저장 | SQLite (aiosqlite) | 종료 시 Markdown 내보내기 |
| 키 관리 | Windows Credential Manager (keyring) | 평문 키 저장 금지 |

### 시스템 아키텍처

프로세스는 둘이다. Electron이 창·단축키·캡처 제외를 맡고 백엔드 프로세스의 수명을 관리한다. Python 백엔드는 **asyncio 단일 프로세스**이며 스레드는 오디오 캡처 2개만 허용한다. 나머지 워커는 전부 asyncio Task이고, 서로 직접 부르지 않고 **EventBus**로만 통신한다.

**그림 1.** 확정 아키텍처. 실선은 이벤트 흐름, 점선은 관찰(계측)이다. §1의 기획 다이어그램과 뼈대가 같고, EventBus·IPC·저장소가 추가됐다. 워커끼리 직접 호출하지 않는 이 결정 덕분에 §3의 RTMS 어댑터 교체가 파이프라인 코드 수정 없이 성립했다.

EventBus의 실시간성 규칙은 코드에 그대로 박혀 있다 — 구독자 큐가 가득 차면 *가장 오래된 것을 버리고* 새 이벤트를 넣는다. 백프레셔로 전체가 멈추는 것보다 최신 프레임을 살리는 쪽을 택한 것이다.

**backend/core/bus.py**\_offer() — drop-oldest 백프레셔

```
    def _offer(self, topic: str, event: Any) -> None:
        """비블로킹 삽입. 가득 차면 가장 오래된 항목 1개 drop 후 삽입."""
        if self._closed:
            return
        try:
            self._queue.put_nowait((topic, event))
        except asyncio.QueueFull:
            try:
                self._queue.get_nowait()  # 가장 오래된 항목 drop
            except asyncio.QueueEmpty:
                pass
            self._dropped += 1
            # 매 drop마다 로그 폭주 방지: 1, 그리고 이후 32개마다 경고.
            if self._dropped == 1 or self._dropped % 32 == 0:
                log.warning("eventbus.queue_overflow", ...)
```

이 규칙이 이론이 아니라는 증거는 로그에 있다. 저장된 91개 로그 파일(2.9GB) 전체에서 `eventbus.queue_overflow` 경고가 **2,400회** 기록됐다 — 로그 폭주를 막으려고 "첫 drop 1회 + 이후 32회마다 1회"만 남기는 규칙이므로 *실제 drop 수는 그보다 훨씬 많다*. 대부분 GPU가 STT에 붙들려 소비가 밀린 구간이고, 설계가 의도한 대로 *멈추는 대신 버린* 기록이다.

#### EventBus 토픽 — 설계 정의와 실제 이벤트

설계서 §3.3 토픽 정의 · 오른쪽은 로그에 실제로 나타난 이벤트와 전체 발생 횟수

| 토픽 | 발행자 → 구독자 | 실제 로그 이벤트 | 발생 |
| --- | --- | --- | --- |
| audio.frame.{src} | AudioCapture → VAD | audio.source_started | 2,510 |
| stt.partial / stt.final | STT → 번역·판별·답변·IPC | whisper.speech_start / whisper.final | 29,577 / 28,281 |
| nlp.question.detected | 판별기 → 답변생성·IPC | question.detected | 1,444 |
| nlp.answer.\* | 답변생성 → IPC·저장소 | answer.persona / answer.complete | 3,550 / — |
| nlp.summary.updated | 요약기 → IPC·저장소 | (DB summaries 테이블) | 396 |
| sys.status / sys.cost | 각 워커 → IPC | metric.report · live.running | 2,939 / 1,255 |

`whisper.speech_start` 29,577회에 대해 `whisper.final`은 28,281회다 — 차이 1,296건(4.4%)은 발화가 시작됐지만 확정되지 않은 경우로, 세션 종료·소스 전환·§3의 20초 캡이 걸린 구간이다. 이 두 숫자의 간격 자체가 파이프라인이 어디서 발화를 잃는지 보여주는 지표가 된다.

### 규범 데이터 모델

`core/models.py`의 dataclass 필드명이 그대로 IPC JSON 필드가 되므로 변경이 금지됐다. 다섯 개 타입이 파이프라인 전체를 관통한다.

규범 타입 (설계서 §4)

| 타입 | 역할 | 핵심 필드 |
| --- | --- | --- |
| AudioFrame | 캡처 단위 | source, pcm(16k mono s16le), ts_ms |
| TranscriptEvent | 전사 결과 | utterance_id, text, lang, is_final, ts_capture_ms |
| TranslationEvent | 번역 결과 | utterance_id, text, target_lang, is_final |
| QuestionSignal | 질문 판정 | probability, question_type, detected_on |
| AnswerSuggestion | 답변 후보 | answer_id, generation, strategy_ko, script_en, note_ko, tone, is_speculative, status |

`utterance_id`는 partial→final 동안 불변이다. 이 하나의 규칙이 번역·판별·답변·계측을 서로 모르는 채로 같은 발화에 붙일 수 있게 만든다. 저장소는 5개 테이블 (`sessions · turns · answers · summaries · metrics`)이고, **오디오 원본(PCM)은 어떤 경우에도 디스크에 저장하지 않는다**는 규범이 함께 명시됐다 — 이 규범은 나중에 지켜지지 않는다(§6).

### 저장소 스키마 — 설계와 구현, 그리고 실제 적재량

설계서 §4.1의 5개 테이블은 그대로 구현됐다. 다만 두 컬럼이 추가됐는데, 둘 다 설계 이후에 생긴 기능(다자 화자 이름 표시 · 답변의 한국어 대역)이 요구한 것이다. 아래 다이어그램의 붉은 항목이 그 차이다.

**그림 2.** 구현된 SQLite 스키마와 `data/data.db`의 실제 적재량. 붉은 두 컬럼(`speaker_name` · `script_ko`)이 설계서 §4.1 대비 추가분이다. `metrics`는 의도적으로 외래키를 걸지 않는다 — 계측이 저장 실패로 파이프라인을 막으면 안 되기 때문이다.

#### IPC 봉투 — 실제 메시지 형태

**backend/ipc/protocol.py**공통 봉투 {"v","type","ts","payload"} · 실제 직렬화 예

```
// 서버 → 클라이언트 (전사 확정)
{"v":1,"type":"turn.final","ts":1786293104341,"payload":{
   "utterance_id":"15c058ab65724d98b80bab9683d1f388",
   "speaker":"remote","lang":"ko","text":"…","confidence":0.83}}

// 서버 → 클라이언트 (질문 감지)
{"v":1,"type":"turn.question","ts":1786293104344,"payload":{
   "utterance_id":"15c058ab65724d98b80bab9683d1f388","p":0.9,"question_type":"direct"}}

// 클라이언트 → 서버 (재생성)
{"v":1,"type":"cmd.regenerate","ts":1786293107001,"payload":{
   "utterance_id":"15c058ab65724d98b80bab9683d1f388","tone":"diplomatic"}}
```

위 `utterance_id`·`p`·`confidence` 값은 지어낸 것이 아니라 §3에 실린 실제 로그 트레이스에서 그대로 가져온 것이다. 버전 필드 `v`가 다르면 양측 모두 해당 메시지를 무시하고 `sys.status.warnings`에 기록한다.

### 투기 실행 상태 머신

설계서의 핵심이자 프로젝트 전체의 존재 이유다. utterance마다 `SpeculationController` 하나가 아래 전이를 소유한다.

**그림 3.** 투기 실행 상태 머신 (설계서 §5.6). 동시 in-flight 답변 생성은 최대 2개이며, 초과 시 가장 오래된 미확정 스트림을 취소한다. 임계 `0.80`이 실제로 무엇을 하는지는 §5에서 실측된다.

판정 자체는 스무 줄짜리 순수 함수다. 그래서 라벨 없이도 객관적으로 측정할 수 있고, §5의 스윕이 가능했다.

**backend/core/textutil.py**jaccard_similarity — 투기 커밋 판정의 전부

```
def jaccard_similarity(a: str, b: str) -> float:
    """토큰 집합 Jaccard. 둘 다 공집합이면 1.0 (동일한 빈 텍스트)."""
    sa, sb = normalize_tokens(a), normalize_tokens(b)
    if not sa and not sb:
        return 1.0
    if not sa or not sb:
        return 0.0
    inter = len(sa & sb)
    union = len(sa | sb)
    return inter / union
```

**backend/nlp/answer.py**on_final — 커밋 또는 재생성 (구현 후 감정 조건이 추가됐다)

```
        sim = jaccard_similarity(self.spec_partial_text, final_text)
        sim_hit = sim >= SIM_THRESHOLD
        # 투기 답변은 partial 로 생성돼 감정 태그를 반영하지 못한다(감정은 final 에만 존재).
        # 유사도가 높아도 final 에 감정이 감지됐다면 재생성해 감정 조건을 반영한다.
        final_ctx = ctx_factory(final_text)
        self._bus.publish("nlp.speculation.result", (self.utterance_id, sim_hit, sim))
        if sim_hit and not final_ctx.emotion_hint:
            self.state = CONFIRMED
            self.is_speculative = False
            log.info("speculation.hit", utterance_id=self.utterance_id, sim=round(sim, 3))
```

### 지연 예산 — 이 프로젝트를 계속 붙잡은 조건

설계서 §8은 기준점 T0(상대 발화 *종료* 시각)에서 각 구간 예산을 못박고, "p95가 예산의 1.5배를 초과하면 릴리스 차단"을 판정 규칙으로 삼았다. 이 표가 있었기 때문에 나중에 "느린 것 같다"가 아니라 "몇 배 초과다"라고 말할 수 있게 된다.

지연 예산 (설계서 §8)

| 구간 | 예산 | metric |
| --- | --- | --- |
| 캡처 → STT 프레임 도달 | 60 ms | audio_to_stt |
| STT 첫 partial (발화 시작 기준) | 500 ms | stt_first_partial |
| STT final (T0 기준) | 700 ms | stt_final |
| 번역 final (T0 기준) | 1,000 ms | translation_final |
| 질문 판별 (partial 기준) | 350 ms | classify_latency |
| 답변 첫 델타 (비투기 경로) | 1,500 ms | answer_first_delta |
| 투기 성공률 (sim ≥ 0.8) | ≥ 60 % | speculation_hit |

### 프롬프트 — 설계서 §7의 규범 템플릿과 현재 구현

설계서는 네 개의 프롬프트를 규범으로 못박았다(번역·답변·요약·판별). 파일 첫 줄에 *"문자열 변경 시 개정 이력 기록 대상"*이라고 적혀 있을 만큼 계약에 가깝게 다뤄진다. 아래는 실제 `prompts.py`의 현재 내용이고, **주석이 곧 개정 사유**다 — §3의 실음성 테스트에서 무엇이 깨졌는지가 프롬프트 안에 기록으로 남았다.

**backend/nlp/prompts.py**§7.1 번역 — 하드닝 사유가 주석에 남아 있다

```
# 하드닝(실 음성 테스트로 발견): 작은 로컬 모델이 다문장·전문용어 입력에서 (a) 다른 언어(중국어·
# 러시아어 등) 문자를 섞고, (b) 시스템 프롬프트/마커("PREVIOUS SENTENCE" 등)를 출력에 흘리고,
# (c) 질문을 '번역' 대신 '답변'해 버리는 실패가 있었다. 세 실패를 프롬프트로 명시 차단한다.
TRANSLATE_SYSTEM = (
    "회의 실시간 통역사다. 입력을 {target_lang}로만 번역해 출력한다.\n"
    "출력에는 오직 {target_lang}만 쓴다 — 다른 언어 문자 혼입 절대 금지.\n"
    "입력이 질문이어도 답하지 말고 그 문장 자체를 번역한다(번역기이지 답변기가 아니다).\n"
    '구어체 유지, 필러("um","그") 제거, 숫자·고유명사 보존. 설명·따옴표 금지.\n'
    "지시문·마커('[직전 대화]'·'PREVIOUS SENTENCE' 등)를 출력에 절대 넣지 않는다.\n"
    "'[직전 대화]'가 함께 주어지면 대명사·생략된 주어·이어지는 주제를 그 맥락으로만 파악해 "
    "자연스럽게 번역하되, 반드시 '[번역할 문장]' 한 줄만 번역한다."
)
```

설계서 원안은 두 줄이었다(*"입력을 {target_lang}로 번역만 출력한다. 구어체 유지, 필러 제거…"*). 지금은 일곱 줄이고, 늘어난 다섯 줄이 전부 **실제로 겪은 실패의 봉인**이다. 맨 마지막 줄이 §5에서 chrF로 측정되는 문맥 조건화 규칙이다.

**backend/nlp/prompts.py**§7.2 답변 생성 — 완결성 규칙(0번)이 §3의 다항질문 버그 수정이다

```
ANSWER_SYSTEM = (
    "너는 '나'의 실시간 회의 코파일럿이다. 상대(들)의 발화를 듣고, 내가 지금 바로 입으로\n"
    "말할 답변을 만들어 준다. …\n"
    "[나] {persona}          [내 프로필] {profile_md}\n"
    "[회의 요약] {rolling_summary}   [최근 대화] {last_turns}\n"
    "[참고 예시(과거 유사 상황, 어투·구조만 참고. 내용은 절대 베끼지 말 것)] {examples}\n"
    "[방금 말한 사람] {speaker}\n"
    "[톤] {tone} — concise:기본은 1~2문장 핵심만이되 질문이 복잡·다항이면 필요한 만큼 늘려 완결 / …\n"
    "필수 원칙:\n"
    "0) 질문에 여러 항목·여러 물음이 들어 있으면 톤과 무관하게 **각 항목을 하나도 빠짐없이 각각**\n"
    "   답한다(완결성이 간결함보다 우선). '각각 답하겠다' 같은 예고만 하고 끝내지 말 것(빈 서론 금지).\n"
    "1) script_en 은 실제로 소리 내어 말할 문장이다 → 반드시 자연스러운 '구어체 영어'. 축약형 사용.\n"
    "3) 사실을 지어내지 말 것. 모르는 수치·약속은 'let me confirm and get back to you' 식으로.\n"
    "4) 오직 [상대 발화]에 대한 응답만 작성. [참고 예시]의 내용을 답에 옮기지 말 것.\n"
    '{{"strategy_ko": …, "script_en": …, "script_ko": …, "note_ko": …}}'
)
```

설계서의 출력 스키마는 3필드(`strategy_ko · script_en · note_ko`)였는데 지금은 4필드다 — `script_ko`가 추가됐고, 그래서 §4의 DB `answers` 테이블에도 같은 컬럼이 생겼다. 설계 변경 하나가 프롬프트·데이터 모델·저장소·UI를 함께 지나간 흔적이다.

##### §7.3 롤링 요약 — 원안 그대로

`"회의 서기. 기존 요약을 신규 대화로 갱신한다. 출력: 한국어 markdown, 섹션 고정 = ## 논의 흐름 / ## 결정사항 / ## 열린 질문 / ## 내 액션아이템. 350토큰 이내."`\
번역기에 통했던 하드닝을 여기 적용했더니 *오히려 나빠져서* 되돌렸다(§3). 네 문서 중 유일하게 설계 원안이 그대로 살아 있는 프롬프트다.

##### §5.5 질문 판별 — JSON 강제

`{"is_question": bool, "p": float(0~1), "type": "direct|request|opinion|clarify"}`\
LLM은 **휴리스틱이 놓친 것만** 본다. 실제 DB의 질문 유형 분포는 request 182 · direct 174 · clarify 35 · opinion 4로, 설계가 정의한 네 유형이 그대로 채워졌다.

### 오류 처리·복구 — 설계 매트릭스와 실제 발동 기록

설계서 §10은 여섯 가지 장애에 대해 감지 방법과 조치를 못박았다. 아래는 그 매트릭스에 **91개 로그 파일 전체에서 실제로 몇 번 발동했는지**를 붙인 것이다. 설계 문서가 예측한 장애가 현장에서 실제로 일어났는지, 대응이 작동했는지를 보여준다.

장애 / 압력설계된 조치 → 실제 동작실제 발동

GPU VRAM 부족*설계 §5.3 폴백* 설계는 "Deepgram 실패 시 whisper 폴백"만 정의했지만, 실제로 필요한 것은 **GPU 압박에 대한 단계적 적응**이었다. 여유 VRAM이 빠듯하면 정확도를 조금 내주고 GPU를 유지(int8_float16), 더 부족하면 CPU+base로 내려간다. hint: "Zoom/Bandicam/브라우저가 GPU 점유 — CPU+base 로 전환(실시간 우선, 정확도↓)" 485회\
int8 유지 360 · CPU 폴백 125

큐 포화*설계 §3.2 drop-oldest* 구독자 큐 256 초과 시 가장 오래된 항목을 버리고 최신을 넣는다. 백프레셔로 전체가 멈추지 않는다. 2,400회\
경고 기준(1회+32배수)이라 실제 drop은 더 많음

렌더러 오류*설계에 없던 항목* UI에서 난 오류가 콘솔에만 남아 진단이 불가능했다. `cmd.client.log`로 렌더러 오류를 백엔드 로그에 브리지했다 — §3의 설정 화면 크래시를 이 경로로 잡았다. 780회\
client.error

IPC 무인증*설계 §11.5 규범* 토큰 불일치 시 즉시 close(4401). 토큰이 아예 설정되지 않으면 경고를 남기고 localhost 접속을 허용한다 — 개발 편의를 위한 완화이며 §6의 이탈 항목이다. 96회 거부\
auth_failed 96 · no_token 경고 180

경로 이탈 시도*설계에 없던 항목* 이력 열기 명령이 데이터 폴더 밖을 가리키면 거부한다. 실제로 프로젝트 루트를 가리킨 요청이 차단됐다. 48회 차단\
history.open_rejected

API 키 부재*설계 §10 폴백* Deepgram 키가 없으면 keyring 조회 실패를 기록하고 whisper로 폴백한다. 키 없는 완전 로컬 모드가 기본이므로 이 경로가 정상 동작이다. 2회\
keyring.missing_key → whisper 폴백

경고 이벤트 분포 91개 로그 · 총 3,993건 · 9종

eventbus.queue_overflow2,400

client.error780

whisper VRAM → int8360

ipc.no_token180

whisper VRAM → CPU125

ipc.auth_failed96

history.open_rejected48

keyring.missing_key2

deepgram → whisper 폴백2

**그림 4.** 전체 로그에서 `level=warning`인 항목만 집계했다(정보 로그 117,946건은 제외). 경고는 *고장*이 아니라 **설계된 완충 장치가 작동한 횟수**다 — 큐를 버려서 멈추지 않았고, VRAM이 부족해 485번 낮은 정밀도로 갈아탔고, 인증·경로 검사가 144번 요청을 거부했다. 단 하나 예외가 `ipc.no_token` 180건으로, 이것은 완충이 아니라 **규범 미준수 경고**다(§6).

### 설정 스키마

설계서 §12의 `config.yaml`은 거의 그대로 살아 있고, 로컬 모델 항목만 추가됐다.

**config.yaml**현재 저장소의 실제 파일

```
stt:
  provider: deepgram          # deepgram | whisper — 실행 인자가 우선한다
  endpointing_ms: 600
llm:
  provider: ollama            # anthropic | ollama(로컬·무료) | mock
  classifier_model: claude-haiku-4-5
  translator_model: claude-haiku-4-5
  answer_model: claude-sonnet-4-6
  fast_model_local: qwen2.5:3b-instruct     # 번역·판별(로컬)
  answer_model_local: qwen2.5:3b-instruct   # 답변·요약(로컬)
speculation:
  enabled: true
  min_partial_tokens: 6
  similarity_threshold: 0.80  # ← §5에서 이 상수가 실제로 무엇을 하는지 측정한다
cost:
  session_limit_usd: 3.00     # 도달 시 답변생성 중지(전사·번역은 유지)
ui:
  opacity: 0.92
  hotkeys: {toggle: "Ctrl+Shift+Space", clickthrough: "Ctrl+Shift+C"}
```

#### 완료 기준 (DoD)

**M1** 파이프라인 코어 — Replay와 실 loopback 양쪽에서 전사·번역이 콘솔에 흐르고 지표가 기록될 것. **M2** 답변 엔진 + 오버레이 — 질문 감지→투기→확정/취소 전 과정이 UI에서 동작할 것. **M3** 제품화 — 요약·내보내기·폴백 STT·비용 가드·캡처 제외·온보딩 고지. **M4** RTMS 어댑터 — *기존 파이프라인 코드를 한 줄도 고치지 않고* 소스가 교체되면 합격. 즉 M4의 진짜 합격 기준은 기능이 아니라 인터페이스 설계의 검증이었다.

문서 3

## §3 — 구현연대기

규범 마일스톤 M1–M4를 지난 뒤, 프로젝트는 설계서가 정의하지 않은 영역으로 계속 확장됐다. 각 단계의 근거는 저장소에 남은 실제 로그·전사·산출물로 제시한다.

### A. 규범 파이프라인

설계서 §15 M1–M2

1. M1파이프라인 코어

   지정된 구현 순서를 그대로 따랐다 — `models → bus → capture(+ReplayAudioSource) → vad → stt → translator → metrics → app 조립`. 핵심 산출물은 **키 없이 도는 오프라인 경로**다: scripted STT 어댑터, 목 번역기, 에너지 기반 VAD, 픽스처 WAV 생성기를 붙여 API 키·오디오 장치·GPU 없이도 파이프라인 전체가 결정적으로 돈다. 이후 모든 사이클의 회귀 테스트가 이 경로 위에서 돌아간다.

   **환경 이탈** 설계서는 Python 3.11을 요구했으나 개발 머신에는 3.12/3.13만 있었다. 오프라인 검증은 3.12 venv로 진행하기로 하고 기록에 남겼다 — 오늘 `doctor`도 이 항목을 WARN으로 계속 보고한다(§5).
2. M2답변 엔진 + 오버레이

   투기 상태 머신(그림 3)을 구현하고 Electron + React 오버레이를 붙였다. 질문 감지 → 투기 생성 → final 확정 또는 취소·재생성이 UI에서 눈에 보이게 됐다.

   **함정** 프론트 빌드에서 PowerShell 인코딩, koffi를 optional dependency로 처리하는 문제, electron 설정 파일의 CJS 강제 — 세 가지를 넘어야 첫 창이 떴다.

### B. 방향 전환 — 비용 0 로컬

설계서 이탈 · 승인 후 진행

1. M3로컬 OSS 전환 (Ollama + faster-whisper)

   설계서의 1순위 경로는 Deepgram + Anthropic이었다. 상시 켜 두고 회의마다 쓰려니 API 비용과 키 관리가 매번 걸림돌이 됐고, 그래서 **기본 구성을 완전 로컬·비용 0으로 바꿨다**. 클라우드 제공자는 남기되 런타임 전환 옵션이 됐다.

   이 결정이 이 문서의 나머지 절반을 설명한다. 이후의 모든 지연 실측(§5)은 "로컬 소형 모델 구성에서의 값"이고, 설계서 예산은 클라우드 스트리밍 API 기준이었다. 실제 세션 로그의 첫 줄들이 그 구성을 그대로 보여준다.

   **research/logs/backend-20260805-193946.log**세션 기동 — 구성 확정 구간 (실제 로그)

   | 00:49:40.196 | store.connected | path=C:\\zoom-inter\\data\\data.db |
   | --- | --- | --- |
   | 00:49:40.210 | llm.provider | provider=ollama fast=qwen2.5:3b-instruct answer=qwen2.5:3b-instruct |
   | 00:49:40.867 | answer.persona | context=국제회의용 |
   | 00:49:45.920 | phrasebank.loaded | count=1350 |
   | 00:49:45.920 | whisper.domain_prompt | source=remote lang=en on=true |
   | 00:49:56.578 | whisper.loaded | model=large-v3-turbo device=cuda compute_type=float16 |

   기동 16초. LLM은 Ollama qwen2.5:3b, STT는 whisper large-v3-turbo(cuda/float16) — API 키 0개로 도는 구성.

   **함정** GPU cuBLAS 미설치로 whisper가 한동안 CPU 기본이었고, Ollama는 설치본 대신 standalone zip을 번들해야 했다.

### C. 인터페이스 검증

설계서 §15 M4

1. M4RTMS 어댑터 + 다자 화자

   Zoom RTMS를 `AudioSource` 뒤에 어댑터로 붙이고 다중 화자를 표시하게 했다. `--source rtms-replay`로 파이프라인을 **무수정**으로 검증했다 — 설계서가 정한 M4 합격 기준(기능이 아니라 인터페이스 설계의 검증)을 그대로 충족한 지점이다. 오늘 `app.py`의 소스 선택지는 `live · replay · rtms · rtms-replay` 넷이다.

### D. 제품화 확장

설계서 범위 밖 · 쓰다 보니 필요해진 것들

1. TTS내 목소리로 대신 발화

   추천 답변을 화면에서 읽는 대신 **클로닝한 내 목소리로 말하게** 했다. 플러그형 엔진 구조(격리된 subprocess 워커)로 XTTS-v2 → CosyVoice2 → **GPT-SoVITS v2**(한국어 품질 최상, 웜 2.3초)까지 세 엔진이 작동한다. F5-TTS는 Windows torchcodec ABI 문제로 기본 비활성이다.

   **함정** GPT-SoVITS 설치는 jieba_fast 심볼·opencc 휠·g2pk2의 mecab 몽키패치·cwd를 repo 루트로 고정·torch cu121 재설치까지 다섯 단계를 요구했다.
2. ARCH세션 아카이브 + 이력

   세션 종료 시 녹음·스크립트·요약·종합 보고서·회의록·`.ics`·음성 감정 분석을 자동 생성하고 이력 탭에서 다시 열 수 있게 했다. 현재 `data/exports/`에 **175개 회의 아카이브**가 쌓여 있다(§4에 실제 산출물 목록).
3. M5영상 후처리 · 얼굴

   줌 녹화 mp4를 사후 전사하고 표정 감정·얼굴 기반 화자 판별을 붙였다. 웹캠 녹화와 얼굴 등록 포함.

   **고정** opencv는 반드시 4.x — 5.0은 cascade를 번들하지 않아 얼굴 검출이 죽는다.
4. M6파워 기능

   용어집, 직접 질문(`cmd.ask` — 라이브 파이프라인 재사용), 회의 전 브리핑, 하이라이트, 이력 검색, PDF 내보내기, 구글 캘린더 링크, 오류 표면화, 재시작 배지.
5. M7회의 자료 학습 + 코칭

   pdf·pptx·docx·xlsx·hwpx를 업로드하면 요약해 학습하고 답변의 근거로 쓴다. 발언의 방향성·적합성을 코칭하는 패널도 함께.
6. BANK표현 뱅크 1,393개

   회의·토론·일상·산업 직무 표현을 내장해 세 곳에 쓴다 — STT 프라이밍(hotwords), 표현사전 탭, 검색. 실제 라이브에서 어떤 표현이 반복되는지도 누적한다(§5).
7. LEARN자막 분석 + 누적 학습

   자막 대화 파일을 넣으면 발화별 패러프레이즈와 추천 답변 3개를 만들고, 그 결과를 예시뱅크에 쌓아 라이브 답변의 few-shot으로 되먹인다. 실제 `data/answer_examples.json`에 쌓인 항목의 예:

   **data/answer_examples.json**누적된 예시 (실제 파일 발췌)

   ```
   {"q": "Can you justify the budget increase for next quarter?",
    "a": "네, 저는 이 예산 증액이 필요한 이유를 설명드리겠습니다.", "source": "subtitle"}
   {"q": "What is the expected return on that investment?",
    "a": "We're hoping to see a significant boost in productivity with these hires.", "source": "subtitle"}
   {"q": "How do we handle the budget concern?",
    "a": "Let me walk you through our cost plan step by step.", "source": "rated"}
   ```
8. REPLAY녹화 파일 실시간 분석

   녹화 영상·음성을 ffmpeg로 디코드해 `audio.frame`으로 발행 — 전사·번역·질문·답변까지 라이브와 동일한 경로를 태운다. 오프라인에서 전체 체인을 재현하는 가장 강력한 수단이 됐다.
9. DIST포터블 · 크로스플랫폼 런처

   폴더 복사만으로 실행되는 올인원 포터블(`START.bat`)을 만들었다 — 독립 Python 런타임(`._pth` 격리), 모델, Ollama, Electron이 전부 프로젝트 하위에 번들된다. 이후 `launch.py`로 플랫폼을 감지해 Windows/macOS/Linux 실행기를 통일했다.

   **함정** 런처 배치 파일은 ASCII만 — 한글이 들어가면 콘솔 코드페이지에 따라 깨진다. `doctor`가 런처 줄바꿈 규약(.bat=CRLF · unix=LF)까지 점검한다.

### E. 견고성 — 실제로 죽던 것들

실사용에서 드러난 결함

1. BUGVAD 무한 버퍼 → GPU OOM → 재시작 루프

   증상은 "전사도 답변도 전부 안 되고 *연결 대기중*만 반복"이었다. 원인은 로직이 아니라 **VAD에 발화 길이 상한이 없던 것**이었다 — 잡음이 무음 판정을 계속 막아 11분짜리 버퍼가 쌓였고, whisper가 GPU OOM으로 *네이티브* 크래시를 내며 프로세스째 죽었고, 런처가 재시작하며 무한 루프가 됐다.

   해결은 20초 강제 종료 캡, 임계 0.010, 그리고 `backend.log` 파일 싱크였다. 마지막 항목이 가장 중요했다 — 네이티브 크래시는 콘솔에 아무것도 남기지 않아서, 파일 로그가 생기기 전까지는 원인을 볼 수 없었다.

   **backend/audio/vad.py**발화 길이 캡 — 이 6줄이 크래시 루프를 끝냈다

   ```
               # 최대 길이 초과 시 강제 종료 → push_frame 이 END 이벤트를 방출(버퍼 폭주/OOM 방지).
               # 여전히 말 중이면 다음 프레임에서 min_speech_ms 후 새 발화로 재트리거된다.
               if self._triggered and self._active_ms >= self._max_speech_ms:
                   self._triggered = False
                   self._speech_ms = 0
                   self._silence_ms = 0
   ```
2. FIX지연 계측 오염

   `stt_final`이 소스 경합으로 꼬리가 오염돼 560초 같은 값이 섞여 있었다. 어댑터가 보고하는 `stt_latency_ms`를 우선하고 발화별 T0로 교정했다. 이 수정 이후에야 M1 게이트가 의미를 갖게 됐다. 지금도 원본 CSV에는 그 시절 값 3건(>120초)이 남아 있고, 요약에서만 제외하며 제외 사실을 표에 적는다(§5).
3. FIX장시간 세션 메모리 누수 유계화

   수 시간짜리 회의에서 `utterance_id`로 키된 dict들이 조용히 자랐다(질문마다 누적되고 리셋 때만 비워지는 컨트롤러 맵, 상한이 빠진 계측 맵). 진행 중 항목은 보존하면서 축출하는 순수 헬퍼로 유계화하고 1,000발화 테스트로 고정했다.
4. SECIPC 신뢰 경계 하드닝

   명령 파서가 payload의 내용도 크기도 검증하지 않았다. 상한과 clamp 헬퍼를 넣고 핸들러에 배선했다. 위협 모델은 원격 공격자가 아니라 *같은 호스트의 버그 또는 변조된 렌더러*다.

   **backend/ipc/protocol.py**예외를 던지지 않고 값을 강제·제한한다

   ```
   MAX_COMMAND_CHARS = 256 * 1024

   def clamp_int(value: Any, default: int, lo: int, hi: int) -> int:
       """신뢰 못 할 payload 값을 예외 없이 int 로 강제하고 [lo,hi] 로 제한(오형식·범위밖 → 보정)."""
       try:
           n = int(value)
       except (TypeError, ValueError):
           return default
       return max(lo, min(hi, n))
   ```
5. FIXwhisper 반복 환각 · 번역 맥락 주입

   같은 말을 반복해 뱉는 문제를 temperature 폴백 + repetition_penalty + no_repeat_ngram + 구 단위 후처리로 억제했다. 별도로 번역기가 발화를 고립 번역해 대명사·생략·주제가 무너지던 문제는 직전 4턴을 맥락으로 전달해 해소했다 — 효과는 §5에서 chrF로 측정된다.
6. FIX적응형 용어집 — 통제 실험으로 검증

   대화와 회의 자료에서 도메인 용어를 자동 수집해 hotwords로 되먹인다. 핵심 설계는 **피드백 루프 방지** — 오전사된 단어가 다시 프라이밍으로 들어가지 않도록 자료·표현뱅크와 교차 검증한다. 효과는 네 조건 A/B로 측정했고 원자료가 `research/data/stt_priming_ab.json`에 남아 있다. 아래는 그중 가장 극적인 한 문장의 실제 전사다.

   **h_ko3**whisper-base · CPU · 실제 합성 음성 전사 (조건 A vs D)

   참조(gold) 쿠버네티스 클러스터에 카나리 배포로 롤아웃하면서 롤백 전략도 같이 준비해야 합니다. CER

   A · 프라이밍 없음 9번의 디스 클러스 더의 카나리 베포로 롤라우 타면서 롤백 전략도 같이 준비해야 합니다. 27.8%

   D · 용어집 hotwords 쿠버네티스, 클러스터의 카나리 베포로 롤아웃하면서 롤백 전략도 같이 준비해야 합니다. 5.6%

   "쿠버네티스"가 *"9번의 디스"*로 들리던 것이 용어집 주입만으로 복구된다. 다만 정직하게 덧붙이면, D 조건은 hotword 경계에 쉼표를 끼워 넣는 부작용이 있고(위의 "쿠버네티스,"), 다른 문장에서는 "부하"를 "부화"로 새로 틀리기도 했다. 총량으로는 개선이지만 공짜는 아니다 — 조건별 수치는 §5에 있다.
7. E2E실음성 종단 테스트 — 큐레이션 셋이 못 잡는 것들

   합성 음성(Windows SAPI)으로 대본을 읽혀 **실제 파형**을 파이프라인에 통과시키는 상설 검증을 만들었다. 스크립트·WAV·실행 로그를 전부 저장소에 보존해 각 사례가 재현된다. 텍스트 기반 평가가 구조적으로 못 잡는 **7종의 실버그**가 여기서 나왔다.

   실음성 테스트가 발견한 결함 (data/voicetest)

   | # | 증상 | 수정 |
   | --- | --- | --- |
   | 1 | 짧은 영어 질문에 whisper가 엉뚱한 언어 코드를 붙여 *영어→영어 번역*이 됨 | 번역 방향을 세그먼트 태그가 아니라 전사문의 한글 포함 여부로 판정 |
   | 2 | "참석해주셔서 감사합니다"를 *요청*으로 오분류, 정작 "보내주세요"는 놓침 | 요청 어미(주세/주실/주시겠)와 감사 어미(주셔/주신) 분리, 하드 네거티브로 편입 |
   | 3 | 문장 사이 쉼으로 VAD가 쪼갠 긴 질문이 배경을 잃음 | 같은 화자의 직전 발화를 배경으로 복원 |
   | 4 | 다항 질문에 일부만 답하거나 예고만 하고 끝냄 | 답변 프롬프트에 완결성 규칙 추가 |
   | 5 | 파일이 발화 도중 끝나면 마지막 발화가 통째로 유실 | 재생 소스에 무음 꼬리 추가 — VAD는 무음이 있어야 발화를 확정한다 |
   | 6 | 문단 길이 질문에서 소형 번역 모델이 프롬프트 마커를 뱉음 | 번역 프롬프트 하드닝 |
   | 7 | 긴 답변 음성 합성이 \~250자에서 조용히 잘림 | 문장 경계 청킹 — 상한이 언어별(영 250 / 한 95 / 중 82 / 일 71)이라 대상 언어에서 취함 |

   #### 증거 ① 다항 질문 — 수정 전후 실제 생성 결과

   "예산은 충분한지, 일정은 현실적인지, 인력은 적절한지 — 각각 어떻게 보십니까?"라는 3항 질문에 대해 같은 톤(concise)으로 반복 생성한 실제 출력이다.

   ##### 수정 전 · parts 0/3

   Let me address each question individually.

   약속만 하고 답이 없다. 반복 측정 평균 **2.00/3** (detailed 톤에서는 1.00/3)

   ##### 수정 후 · parts 3/3

   Sure, let me address each one individually. First, is the budget sufficient? Second, do you think the timeline aligns with realistic expectations? And third, are the staffing levels adequate…

   모든 반복에서 3/3. 평균 **3.00/3**, 빈 예고문(stub) 0건

   원자료: `data/voicetest/results/multipart_coverage_before.txt` · `_after.txt`

   #### 증거 ② 쪼개진 질문의 배경 복원 — 실제 세션 로그

   긴 한국어 질문이 문장 사이 쉼 때문에 VAD에서 세 발화로 쪼개지고, 질문은 마지막 조각에서만 감지된다. 그 조각만으로는 무슨 얘기인지 알 수 없으므로 앞의 두 발화를 배경으로 되살려 답변을 만든다. 아래는 그 동작이 실제로 남긴 로그다.

   **research/logs/backend-20260809-153458.log**13:30–13:31 · 쪼개진 질문 1건의 전 과정

   | 13:31:01.676 | whisper.speech_start | source=remote |
   | --- | --- | --- |
   | 13:31:06.775 | whisper.final | audio_sec=8.14 lang=ko chars=51 conf=0.84 |
   | 13:31:17.029 | whisper.speech_start | source=remote |
   | 13:31:25.839 | whisper.final | audio_sec=10.68 lang=ko chars=75 conf=0.77 |
   | 13:31:44.341 | whisper.final | audio_sec=8.12 lang=ko chars=54 conf=0.83 |
   | 13:31:44.344 | question.detected | utterance_id=15c058ab… p=0.9 type=direct on=final |
   | 13:31:44.344 | answer.q_background | utterance_id=15c058ab… turns=2 chars=126 |
   | 13:31:44.531 | recorder.finalized | files=2 seconds={remote: 28.1} |
   | 13:31:47.484 | answer.complete | utterance_id=15c058ab… generation=1 speculative=false |

   세 발화(51·75·54자)로 쪼개진 뒤 마지막에서 질문 감지(p=0.9) → 앞선 2턴 126자를 배경으로 복원 → 3.1초 뒤 답변 완료. 투기는 걸리지 않아 speculative=false.

   같은 로그에서 `question.detected`는 330회, `answer.complete`도 330회, `answer.q_background`는 306회 기록됐다 — 감지된 질문의 **93%**가 배경 복원을 거쳤다는 뜻이고, 쪼개진 질문이 예외가 아니라 *기본값*에 가깝다는 증거다.

   같은 방식으로 요약기에도 프롬프트 하드닝을 적용해 봤더니 오히려 나빠져서(섹션 목록을 헤더로 그대로 뱉기 시작) 요약 프롬프트는 건드리지 않기로 했다. 소형 모델의 프롬프트 제약은 단조롭게 이롭지 않으며 단계별로 검증해야 한다.

### F. 계측 · 평가 · 연구

"실측으로 검증할 것"이라는 기획 조건의 귀결

1. EVAL평가 하베스트 4종

   기법마다 측정 도구를 만들었다 — 전사 정확도(WER/CER), 질문 판별(정밀도·재현율), 투기 임계값(완성도별 Jaccard 스윕), 번역(chrF). 결정적인 세 개는 `run_evals.py` 한 명령으로 재현되고, 그 수치가 테스트에 고정돼 있어 코드와 문서가 어긋나면 테스트가 깨진다.
2. PERF동시 다중 프로바이더 비교

   같은 입력을 codex·claude·로컬에 동시에 팬아웃해 속도·비용·품질(익명 LLM 심사)을 맞대결시키는 모드. 가중치 설정, 표본 인지 판정, 다심사 패널 평균, 예산 초과 시 자동 중지, 라운드별 원자료 CSV까지 붙였다.
3. RSCH연구 파이프라인 자동화

   모든 지표를 제공자별로 태깅해 누적하고, 세션 종료 시 `research/`로 내보내며 논문(표·figure 6종)을 자동 갱신한다. 원본 데이터를 타입 있는 엔티티로 개체화하고 **coverage 회계**(원본 = 추출 + 제외)로 "데이터가 전부 추출됐음"을 기계적으로 입증한다.

문서 4

## §4 — 지금현재 시스템

설계서가 정의한 골격은 그대로 남아 있고, 그 위에 제품·분석·연구 계층이 얹혔다.

IPC 명령

66 ← 설계 5

UI 탭

11 ← 설계 4

STT 제공자

7 ← 설계 2

LLM 제공자

5 ← 설계 1

오디오 소스

4 ← 설계 2

TTS 엔진

4 설계 밖

백엔드 모듈

11 패키지

회의 아카이브

175 세션

영역별 현재 기능

| 영역 | 내용 |
| --- | --- |
| **전사** | faster-whisper(large-v3-turbo, VRAM 부족 시 CPU 자동 폴백) · SenseVoice(CPU 실시간·감정 태그) · Deepgram / OpenAI / Gemini / EventCat(런타임 전환) · scripted(테스트) |
| **번역** | 직전 4턴 맥락을 주입해 대명사·생략·주제를 해소하는 문맥 번역(영↔한) |
| **답변 제안** | 질문 감지 → 투기 생성 → final 확정 또는 재생성 · 톤별 후보 3개 · 화자 감정 반영 · 회의 자료·페르소나 근거 · 쪼개진 질문의 배경 복원 |
| **음성 발화** | 답변을 클로닝한 내 목소리로 발화(XTTS · CosyVoice2 · GPT-SoVITS) · 회의 중 즉시 중단 · 언어별 청킹 |
| **다자 회의** | RTMS 다중 화자 + 목소리·얼굴 기반 화자 분리 |
| **분석·학습** | 자막 대화 분석(예시뱅크 누적) · 영상 후처리(전사·표정 감정) · 회의 자료 업로드 → 근거·코칭 |
| **세션 아카이브** | 종료 시 녹음·스크립트·요약·종합보고서·회의록·ics·음성감정 자동 생성 + 이력 탭 |
| **연구 파이프라인** | 지연·신뢰도·비용을 제공자별로 태깅·누적, `research/`로 내보내고 논문·figure 자동 갱신 |

### 오버레이 구조

설계서의 *라이브 · 요약 · 번역 · 메모* 네 탭에서 일곱 개가 더해져 11개가 됐다. 앞의 넷은 회의 *중*에 쓰고, 나머지는 회의 *전후*(준비·복기·비교)에 쓴다 — 이 구분이 프로젝트가 "실시간 보조 도구"에서 "회의 도구 세트"로 넘어간 지점을 보여준다.

라이브 탭 화면 — 상단바, 턴 카드, 질문 뱃지, 답변 카드, 직접 질문 입력

1. **1****상태 바** — STT·LLM 제공자, 누적 비용(`$0.00` — 로컬이라 실제로 0원), 녹음 표시, 글자 크기, 투명도. 설계서 §9.1의 상단 바 요구가 그대로 남아 있다.
2. **2****탭 11개** — 회의 *중* 4개(라이브·자막·요약·번역) + 회의 *전후* 7개 (메모·표현사전·자막분석·성능·비교·이력·설정). 설계서는 4개였다.
3. **3****턴 카드** — 원문 위, 번역 아래의 2줄 구조. partial 은 확정색으로 렌더하지 않는다(§9.2). 번역문의 *일정*에 배경색이 있는 것은 표현 뱅크가 실시간으로 걸린 표시다.
4. **4****질문 뱃지** — 판별기가 `direct` 로 분류한 턴에 붙는다. 좌측 보더 강조도 함께 들어간다.
5. **5****답변 카드** — 질문 턴 바로 아래 삽입. ① 추천 이유(ko) ② 그대로 읽을 영어 ③ 한국어 대역. 톤이 다른 후보가 3개 생성되고, 각 카드에 재생성·발화·복사가 붙는다.
6. **6****직접 질문** — 감지를 놓쳤을 때 직접 입력해 같은 파이프라인을 태운다 (`cmd.ask`, 단축키 `Ctrl+Shift+A`).

**그림 5.** 실제 실행 화면에 영역 번호를 얹은 것(손으로 그린 목업이 아니다). 촬영은 앱 상단바의 캡처 버튼으로 했고, 구성은 `replay` + `whisper base(CPU)` + `Ollama qwen2.5:3b` — API 키 0개다.

### 같은 화면을 실제로 찍으면

위는 레이아웃 규칙을 그린 도해이고, 아래는 **실제로 실행해서 찍은 화면**이다. 이 앱은 화면 공유·녹화에서 자기를 숨기도록 만들어져 있어 바깥 캡처 도구로는 검은 화면만 찍힌다 — 설계서 §5.9의 캡처 제외가 의도대로 동작한 것이다. 그래서 **앱 상단바의 캡처 버튼**을 눌러 저장했다. 구성은 `replay` 소스 + `whisper base(CPU)` + `Ollama qwen2.5:3b`, API 키 0개·비용 0원이다.

라이브 탭 — 영어 질문에 대한 답변 3개

**라이브.** 전사된 영어 질문 아래 한국어 번역이 붙고, 질문으로 판정돼 톤이 다른 답변 3개가 생성됐다. 번역문의 **일정**에 배경색이 있는 것은 표현 뱅크가 걸린 표시다.

라이브 탭 — 한국어 다중 턴과 전사 오류

**라이브(다중 턴).** 두 번째 턴의 `마이그레이션`이 `My creation`으로 잘못 전사됐고, 그 오류가 번역과 답변까지 그대로 따라갔다 — STT 오류가 하류로 전파되는 경로가 한 장에 보인다.

요약 탭 — 네 섹션 롤링 요약

**요약.** 설계서 §7.3이 고정한 네 섹션(논의 흐름·결정사항·열린 질문·내 액션아이템)이 로컬 3B 모델로 채워졌다. 결정사항과 미해결 질문이 실제 대화에서 정확히 분류됐다.

설정 탭 — 프라이버시 기본값

**설정.** §6의 이탈 두 건을 눈으로 확인할 수 있다 — **화면 캡처 허용**은 꺼져 있고(보호 ON, 설계 준수), **녹음 파일**은 켜져 있다(규범 위반).

전체 9장과 화면별 해설: [문서 5 · 실제 화면](../README.md)

### 명령 프로토콜 — 5개에서 66개로

봉투 형식과 토큰 인증은 설계서 그대로 유지한 채 명령만 늘었다. 아래는 실제 코드에서 추출한 전체 목록을 역할별로 묶은 것이다.

###### 세션 *6*

session.reset · session.export · session.finalize · session.memo · archive.options · research.export

###### 답변 *7*

regenerate · set_tone · answer.count · answer.rate · answer.variant · ask · coach

###### 오디오 *3*

audio.devices · audio.select · audio.probe

###### STT · LLM *4*

stt.provider · stt.language · llm.provider · llm.set_key

###### 음성(TTS) *10*

voice.speak · voice.stop · voice.select · voice.enroll · voice.speed · voice.output · voice.status · voice.compare · voice.autospeak · voice.autoconverse

###### 이력 *6*

history.list · history.open · history.search · history.delete · history.export_encrypted · summary.refresh

###### 프로필·설정 *7*

set_profile · set_persona · set_brief · set_glossary · set_speaker_names · set_diarization · set_retention

###### 자료·용어 *6*

materials.add · materials.clear · auto_glossary · learned_glossary.clear · bank.stats · bank.clear

###### 비교·성능 *6*

compare.run · compare.translate.run · compare.stats · compare.config · compare.auto · perf.stats

###### 미디어 *5*

replay.file · replay.stop · video.import · webcam.record · face.enroll

###### 얼굴·표현 *4*

face.list · face.delete · phrasebook.search · phrasebook.stats

###### 진단 *2*

diagnose · client.log — 렌더러 오류를 백엔드 로그로 브리지

### 세션이 끝나면 남는 것 — 실제 아카이브

회의를 끝내면 폴더 하나가 생긴다. 아래는 `data/exports/`에 실제로 쌓인 175개 중 하나의 파일 목록 그대로다.

**data/exports/2026-08-08/195448_회의/** ├─ recording.wav 세션 전체 녹음(믹스) ├─ audio_remote.wav 상대 채널 분리 녹음 ├─ transcript_full.md 시간순 전사 + 번역 ├─ transcript_by_speaker.md 화자별 스크립트 ├─ summary.md 롤링 요약 최종본 ├─ minutes.md 회의록(논의·결정·액션·열린 질문) ├─ report.md / report.html 종합 보고서 ├─ entities.json 개체화된 엔티티 └─ entities_coverage.md 추출 완전성 회계

내용도 실제 파일에서 가져온 것이다 — 화자별 스크립트에는 §3의 A/B 실험에 쓰인 바로 그 문장들이 남아 있다.

**transcript_by_speaker.md**실제 산출물 전문

```
# 화자별 스크립트

## 상대
- 이번 마이그레이션은 마이크로서비스, 아키텍처로 전환하면서 다운타임을 최소화하는 게 관건입니다.
- 쿠버네티스
- 파이프라인, 컨테이너, 오토스케일링, 임계값을 어떻게 잡는게 좋을까요?
```

**entities_coverage.md**"데이터가 전부 추출됐다"를 기계적으로 입증하는 회계표

```
### 회의 데이터 추출 — 엔티티 커버리지(완전성 검증)

Entities extracted: **5** (qa_pair=1, speaker=1, utterance=3).
Completeness: **✓ COMPLETE — every source fully accounted for**.

| Source              | Raw | Extracted | Excluded | Complete |
|---------------------|----:|----------:|---------:|:--------:|
| meeting.utterances  |   3 |         3 |        0 |    ✓     |
| meeting.questions   |   1 |         1 |        0 |    ✓     |
| meeting.ner_scanned |   3 |         3 |        0 |    ✓     |
```

정직하게

위 `minutes.md`의 "논의 내용"란에는 실제로 `(목 분석 — OpenAI/Claude/Ollama 연결 시 상세 분석)`이 들어 있다. 이 세션은 LLM 없이 STT만 돌린 테스트였기 때문이다. 아카이브 *구조*는 완성돼 있지만 요약 품질은 그때 연결된 모델에 달려 있다는 뜻이고, 그 사실이 산출물에 그대로 표시된다.

#### 실행 방식

```
START.bat          # GPU 포터블 — Python·Node·Ollama 설치 불필요 (전부 번들)
START-CPU.bat      # GPU 없이 CPU 로만
run-mac.command    # macOS — 최초 1회 자동 부트스트랩 (런타임 미검증)
run-linux.sh       # Linux — PulseAudio/PipeWire monitor 소스

python backend/app.py --source replay --wav ... --stt scripted --llm mock   # 오프라인·결정적
python backend/app.py --source live --stt whisper --llm ollama              # 완전 로컬·무료
python backend/tools/doctor.py                                              # 환경 자가 점검
```

문서 5

## §5 — 증거검증과 실측

기획서의 "각 Phase 종료 시 지연 예산 달성 여부를 실측으로 검증할 것"이 프로젝트 후반의 성격을 결정했다. 이 절의 모든 수치는 저장소의 실제 데이터에서 계산했고, 세 개 표는 이 문서를 쓰면서 재실행해 얻었다.

### 테스트

2026-08-12 실행 결과

| 대상 | 테스트 | 결과 | 명령 |
| --- | --- | --- | --- |
| 백엔드 (pytest · 65파일) | 586 | 전부 통과 | pytest backend/tests -q |
| 프론트엔드 (vitest · 11파일) | 103 | 전부 통과 | npx vitest run |

테스트는 순수 로직에 집중돼 있다 — 유사도 판정, 부분 JSON 스트림 파서(퍼즈 포함), 휴리스틱 질문 판별, 프로토콜 직렬화, VAD 게이트, 비용 계산, 유계화. 모델이나 API가 필요한 것은 테스트가 아니라 아래의 평가 하베스트가 맡는다.

### 환경 자가 점검 — 오늘 실제 출력

`doctor`는 오디오·모델·GPU·의존성·config·API 키·런처·데이터 완전성·프라이버시를 한 번에 점검한다. 아래는 이 문서를 쓰면서 실행한 **가공하지 않은 출력**이다 — 경고 4건이 그대로 보인다.

**python backend/tools/doctor.py**2026-08-12 실행 · 원문 그대로

| \[ OK \] | 플랫폼: Windows — WASAPI loopback 로 상대 오디오 캡처 |
| --- | --- |
| \[WARN\] | Python: 3.12.6 → 오프라인은 OK. 라이브 캡처·whisper 는 3.11 권장 |
| \[ OK \] | 의존성: 핵심·선택 모두 설치됨 |
| \[ OK \] | config.yaml: 유효 |
| \[ OK \] | API 키: 등록된 키 없음(0/6) — 완전 로컬 모드 |
| \[WARN\] | Ollama(로컬 LLM): http://127.0.0.1:11434 미응답 → \`ollama serve\` 실행 |
| \[ OK \] | GPU(NVIDIA): 여유 VRAM 7259 MiB |
| \[ OK \] | 오디오 장치: loopback 3개 · mic 2개 |
| \[ OK \] | 런처 줄바꿈: 5개 규약 준수(.bat=CRLF · unix=LF) |
| \[ OK \] | 데이터 추출 완전성: 13/13 원본 완전 — 모든 데이터 추출·회계됨 |
| \[ OK \] | IPC 바인딩: 127.0.0.1 |
| \[WARN\] | IPC 인증: 토큰 미설정 — 같은 PC의 임의 프로세스가 접속 가능(프로덕션은 설정) |
| \[WARN\] | 오디오 녹음: 켜짐(WAV 아카이브) → --no-record 로 끄기 |
| \[WARN\] | 보존기간: 무제한 → 보존기간 설정 권장(PIPA §21) |
| \[ OK \] | 전사 로깅: INFO(발화 id·길이만) |
| \[ OK \] | 화면캡처 보호: 켜짐(화면공유서 숨김) |

일부 경고 — 기본 실행은 가능하나 확인 권장. 경고 4건 중 2건(녹음 기본 ON · 보존기간 무제한)은 §6의 설계 이탈과 같은 항목이다.

### 회의에서 실제로 무슨 일이 일어났나 — 라이브 DB 2,426턴

`data/data.db`에는 207개 세션, 2,426개 발화 턴, 396개 질문, 1,124개 답변, 396개 롤링 요약이 실제로 적재돼 있다. 이 데이터는 성능이 아니라 *사용 양상*을 보여준다 — 어떤 언어로, 누가, 얼마나 자주 질문했고, 시스템이 무엇을 만들어 냈는지.

상대 · 한국어 **1,027** (42.3%) 나 · 한국어 **927** (38.2%) 나 · 영어 **277** (11.4%) 상대 · 영어 **195** (8.0%)

화자와 언어의 4분할이 거의 균형을 이룬다 — 이 앱이 **단방향 통역기가 아니라 양방향**이라는 설계 (내 발화도 똑같이 전사·번역한다)가 사용 데이터에 그대로 나타난다. 다만 테스트 대부분이 한국어 합성 음성으로 이뤄져 한국어 비중(80.5%)이 실제 국제 회의보다 높다.

16.3%

##### 질문 감지율

2,426턴 중 396턴이 질문으로 판정. 여섯 발화에 한 번꼴로 답변 카드가 뜬다는 뜻이다.

99.5%

##### 번역 커버리지

2,413/2,426턴에 번역이 붙었다. 빠진 13건은 번역 워커가 스킵한 초단문·오류 케이스다.

13.7%

##### 답변 재생성률

1세대 989건 중 135건이 2세대로 재생성됐다(사용자 요청 또는 투기 미스). 3세대 이상은 0건.

표 1 — 라이브 DB 집계 (`data/data.db` · 2.7MB)

| 항목 | 값 | 해석 |
| --- | --- | --- |
| 질문 유형 · request | 182 (46.0%) | "보내주세요" 류의 **요청**이 최다 — §3에서 이 어미를 놓쳤다가 고친 바로 그 유형이다 |
| 질문 유형 · direct | 174 (43.9%) | 직접 의문문 |
| 질문 유형 · clarify | 35 (8.8%) | 확인·되묻기 |
| 질문 유형 · opinion | 4 (1.0%) | 의견 요구 — 실제로는 매우 드물다 |
| 답변 톤 분포 | 377 / 376 / 371 | concise · detailed · diplomatic 이 거의 정확히 균등 — **질문 하나당 톤 3종을 항상 함께 생성**하는 설계가 확인된다 |
| 질문당 답변 수 | 2.84 | 396질문 → 1,124답변. 3에 못 미치는 것은 일부 생성이 취소·중단된 경우 |
| 답변 상태 | complete 1,124 (100%) | 저장 시점에 미완 상태로 남은 답변이 하나도 없다 — 취소된 세대는 저장되지 않는다 |
| 세션당 요약 수 | 6.9 | 설계 트리거(8턴 또는 90초)가 실제로 세션당 7회 안팎 발동 |
| 평균 발화 길이 | 나 37.4자 · 상대 32.3자 | 최대는 나 3,247자 / 상대 972자 — 3,247자는 §3의 20초 캡 도입 이전에 쌓인 긴 발화다 |

### 시스템이 실제로 겪은 일 — 로그 census

`research/logs/`에는 91개 로그 파일, **2.9GB · 2,467만 줄**이 보존돼 있다. 구조화(JSON) 로그이므로 전수 집계가 가능하다. 프레임 단위 `audio.levels`(수백만 건)를 빼면 **55종의 이벤트, info 117,946건 · warning 3,993건**이 남는다.

이벤트 발생 상위 14 91개 로그 전수 · audio.levels 제외

whisper.speech_start29,577

whisper.final28,281

vad.energy3,611

answer.persona3,550

voice.engine_registered3,270

whisper.domain_prompt3,040

whisper.loaded2,980

metric.report2,939

audio.source_started2,510

eventbus.queue_overflow2,400

store.connected2,355

ollama.warmed1,449

question.detected1,444

ipc.client_connected1,123

**그림 6.** 세 가지가 눈에 띈다. ① `whisper.loaded` 2,980회 — 모델을 그만큼 여러 번 다시 올렸다는 뜻이고, 개발 중 재시작이 잦았음을 보여준다. ② `ollama.warmed` 1,449회는 첫 응답 지연을 없애려 미리 모델을 깨우는 웜업이 실제로 매 세션 돌았다는 기록이다. ③ 로그의 `question.detected` 1,444회는 DB의 396건보다 훨씬 많은데, 로그에는 **저장하지 않는 replay·테스트 실행**까지 포함되기 때문이다 — 두 숫자의 범위가 다르다는 점을 섞지 않고 적는다.

### 파이프라인 지연

누적 계측 7,585행, 158개 세션 기준이다. 기본 구성(로컬 whisper + Ollama, 상당수 CPU 폴백)에서 **5개 구간 중 4개가 예산을 초과한다**. 설계 예산은 클라우드 스트리밍 API(Deepgram interim \~300ms) 기준이었고 현재 기본값은 로컬 소형 모델이므로, 이것은 파이프라인 구조의 실패가 아니라 **M3에서 선택한 비용 0 구성의 대가**다. 다만 예산을 만족한다고 말할 수는 없으므로 그대로 적는다.

단계별 지연 vs 설계 예산 (로그 스케일) p50 (중앙값) p95 (꼬리) 설계 예산

**VAD → 첫 partial 전사**n=2,628 · 예산 500ms

*1,548* *9,138*

**VAD → final 전사**n=2,424 · 예산 700ms

*2,094* *10,470*

**final 전사 → final 번역**n=2,411 · 예산 1,000ms

*3,747* *16,237*

**final 전사 → 질문 판별 (LLM)**n=38 · 예산 350ms

*14* *5,519*

**질문 감지 → 답변 첫 토큰**n=81 · 예산 1,500ms

*20* *1,246*

10ms100ms1s10s

**그림 7.** 단계별 지연(로그 스케일). 점선은 설계 예산이고, 막대가 점선을 넘으면 초과다. 마지막 구간만 예산을 만족하는데, 이는 투기 실행 경로가 실제로 작동한 결과다. 물리적으로 불가능한 3건(>120초, 이미 수정된 초기 계측 경합의 잔재)은 요약에서 제외했고 원본 CSV에는 남아 있다.

표 2 — 단계별 백분위 전개 (게이트: p95 ≤ 1.5× 예산)

| 구간 | 표본 | p50 | p75 | p90 | p95 | p99 | 예산 | 게이트 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| VAD → 첫 partial | 2,628 | 1,548 | 2,809 | 5,677 | 9,138 | 17,683 | 500 | 초과 |
| VAD → final 전사 | 2,424 | 2,094 | 3,828 | 6,995 | 10,470 | 18,572 | 700 | 초과 |
| final 전사 → final 번역 | 2,411 | 3,747 | 6,784 | 11,620 | 16,237 | 40,959 | 1,000 | 초과 |
| final 전사 → 질문 판별 | 38 | 14 | 19 | 48 | 5,519 | 7,507 | 350 | 초과 |
| 질문 감지 → 답변 첫 토큰 | 81 | 20 | 26 | 1,103 | 1,246 | 3,872 | 1,500 | 통과 |

백분위를 펼쳐 보면 질문 판별의 성격이 드러난다 — p50 14ms, p75 19ms, p90 48ms까지는 **로컬 휴리스틱이 LLM 없이 즉답한 구간**이고, p95에서 5.5초로 튀는 것은 휴리스틱이 놓쳐 LLM 왕복이 걸린 소수 사례다. 평균 하나로는 보이지 않는 이중 분포다.

### 지연의 분포 — 평균이 감추는 것

실제 값의 분포는 오른쪽으로 길게 늘어진 형태다. 중앙값 근처에 봉우리가 있고 꼬리가 길다.

STT final 지연 분포 n=2,424 · 500ms 구간 발화 수11.5s 이상(넘침)

***p50 2.09s*** ***p95 10.5s***

02s4s6s8s10s≥11.5s

**그림 8.** STT final 지연의 실제 분포(`research/data/metrics.csv`에서 직접 집계). 최빈 구간은 0.5–1.0초로 *예산에 가깝지만*, 발화의 4%(97건)가 11.5초를 넘으며 꼬리를 만든다. 적응형 STT와 CPU 오프로드가 관리하려는 대상이 바로 이 꼬리다.

### 구성이 바뀌면 값이 바뀐다

누적 표(표 2)는 계측 대부분을 차지하는 이틀(07-14·07-15, 2,241/2,424건)에 지배된다. 같은 지표를 날짜별로 쪼개면 **어떤 모델·장치를 쓴 날이었는지에 따라 5배 이상 흔들린다**는 것이 보인다. 이것이 "현재 시스템은 몇 ms인가"라는 질문에 단일 숫자로 답할 수 없는 이유다.

STT final — 날짜별 p50 / p95 표본 10건 이상인 날만 p50p95예산 700ms

**07-14**n=1,086 · 초기 구성

*1,373* *4,798*

**07-15**n=1,155

*2,903* *13,468*

**07-17**n=49

*3,851* *10,341*

**07-21**n=11 · 최악 구성

*10,415* *16,580*

**08-05**n=28

*3,792* *11,755*

**08-08**n=73 · 가장 최근

*1,786* *4,036*

10ms100ms1s10s

**그림 9.** 같은 지표, 날짜별 분해. 최악의 날(07-21, p50 10.4초)과 가장 최근(08-08, p50 1.79초·p95 4.04초)의 차이는 코드가 아니라 *그날의 모델·장치 구성*에서 온다. 누적 p95 10.5초는 표본이 몰린 초기 이틀을 반영한 값이며, 최근 구성의 꼬리는 4초대다 — 여전히 예산 초과지만 헤드라인 숫자와는 다른 이야기다.

### 계측이 쌓인 방식

158개 세션은 16일에 걸쳐 있고, 발화 수는 고르지 않다 — 실험이 몰린 날과 기능 확인만 한 날이 섞여 있다.

07-14

1,549

24 세션

07-15

1,910

48 세션

07-17

66

13 세션

07-20

2

2 세션

07-21

16

6 세션

07-22

10

10 세션

07-23

4

4 세션

07-25

1

1 세션

07-31

2

2 세션

08-01

1

1 세션

08-02

1

1 세션

08-04

15

7 세션

08-05

38

13 세션

08-06

10

2 세션

08-08

73

23 세션

08-09

3

1 세션

막대 = 계측된 발화 수(로그 스케일) · 아래 숫자는 실제 값 · 2026-07-14 \~ 08-09

### 전사 정확도 — 골드 코퍼스

합성 음성으로 만든 두 개의 골드 코퍼스로 whisper 세 크기를 측정했다. **일반 셋**은 평범한 회의 문장(영 43단어 / 한 89자), **하드 셋**은 도메인 용어가 박힌 문장(영 61단어 / 한 198자)이다.

표 3 — whisper 모델별 WER(영어 단어) / CER(한국어 문자) · 원자료 `stt_gold_eval.json` · `gold_hard_eval.json`

| 모델 | 장치 | 일반 EN WER | 일반 KO CER | 하드 EN WER | 하드 KO CER |
| --- | --- | --- | --- | --- | --- |
| whisper-base | cpu | 0.0% | 4.49% | 3.28% | 8.59% |
| whisper-small | cuda | 0.0% | 0.0% | 3.28% | 7.07% |
| whisper-medium | cuda | 0.0% | 0.0% | 3.28% | **9.09%** |

일반 셋은 base(CPU)조차 영어를 완벽히 받아쓴다 — 이 난이도에서는 모델 크기가 문제가 아니다. 하드 셋에서는 다르다. 그리고 정직하게 짚으면 **medium이 small보다 한국어 CER이 나쁘다**(9.09% vs 7.07%). 큰 모델이 항상 낫다는 가정이 이 코퍼스에서는 성립하지 않는다는 뜻이고, 표본이 10문장 규모라 결론이라기보다 "크기로 해결되지 않는다"는 신호로 읽어야 한다.

### 용어집 프라이밍 — 4조건 통제 실험

§3의 적응형 용어집이 실제로 무엇을 바꾸는지 재기 위해, 같은 오디오·같은 모델(base/CPU)에 프라이밍 조건만 넷으로 바꿔 돌렸다. 두 지표는 서로 다른 척도이므로 나눠 그린다.

프라이밍 조건별 전사 오류율 whisper-base · CPU · 하드 셋 · 낮을수록 좋음

#### 영어 WER

A · 프라이밍 없음3.28%

B · 기본 표현뱅크3.28%

C · 용어집 프롬프트0.00%

D · 용어집 hotwords0.00%

#### 한국어 CER

A · 프라이밍 없음8.59%

B · 기본 표현뱅크9.09%

C · 용어집 프롬프트3.54%

D · 용어집 hotwords2.53%

막대 최대 = 10% · 0%는 최소 폭으로 표시

**그림 10.** 원자료 `research/data/stt_priming_ab.json`(40개 가설 전사 포함). 주목할 점 둘. ① **B(기본 표현뱅크)는 한국어를 오히려 악화시킨다**(8.59% → 9.09%) — 회의 대화에 안 맞는 일반 표현을 밀어 넣으면 손해라는 뜻이고, 이것이 §3의 *적응형* 용어집(그 대화에서 뽑은 용어만)으로 간 이유다. ② 도메인 용어집을 넣으면 한국어 CER이 **8.59% → 2.53%(71% 감소)**, 영어 WER은 0%가 된다.

수치 뒤에 있는 실제 전사도 그대로 남아 있다. 아래 두 사례가 개선과 부작용을 동시에 보여준다.

**h_ko1**개선되지만 새 흠집이 생기는 사례

참조이번 마이그레이션은 마이크로서비스 아키텍처로 전환하면서 다운타임을 최소화하는 게 관건입니다.CER

A이번 마이 그레이션은 마이크로 서비스 아키텍처로 전환하면서 다운 타임을 최소화하는 게 관건입니다.0.0%*

D이번 마이그레이션은 마이크로서비스, 아키텍처로 전환하면서 다운타임을 최소화하는게 관건입니다0.0%*

\* CER은 공백을 무시하므로 띄어쓰기 오류는 점수에 잡히지 않는다. 그래도 *사람이 읽는 자막*으로서는 D가 명백히 낫다 — 지표가 못 보는 개선이 있다는 사례다. 반대로 D는 hotword 경계마다 쉼표를 넣는 부작용이 있다.

**h_ko2**총량은 개선, 국소적으로는 새 오류

참조레거시 시스템과의 에이피아이 호환성을 먼저 검증하고 스테이징 환경에서 부하 테스트를 진행하려고 합니다.CER

A레거쉬 시스템과의 API 호환성을 먼저 검증하고 스테이징 환경에서 부하 테스트를 진행하려고 합니다.13.3%

D레거시, 시스템과 에이피아이 호환성을 먼저 검증하고 스테이징 환경에서 부화 테스트를 진행하려고 합니다.4.4%

### 질문 판별 — 휴리스틱 정확도

LLM 왕복 없이 잡히는 질문을 먼저 거르는 로컬 휴리스틱은 순수 함수라 정확히 측정할 수 있다. 50개 큐레이션 진단 셋(답변할 가치가 있는 29개 / 아닌 21개)으로 재현했고, 이 셋은 *어려운 부정 사례*를 일부러 과표집했다 — 한국어 의문 형태소 유사 표현, 영어 `do`/`have` 명령문, 요청처럼 보이는 한국어 존대 감사 표현.

100.0%

##### 정밀도

거짓 양성 0 — 하드 네거티브(*왜냐하면*, "Have a look", "참석해주셔서 감사합니다")를 전부 거부

96.5%

##### 재현율

1건 놓침 — "You think that will work", 어떤 어휘·형태 단서도 없는 평서문

98.2%

##### F1

50건 · TP 28 · FP 0 · FN 1 · TN 21

거짓 양성 0이 중요한 이유는, 빠른 경로가 오탐하면 *질문이 아닌 발화에 답변 카드가 튀어나오기* 때문이다. 그 구분이 얼마나 미세한지는 실제 패턴 코드의 주석이 잘 보여준다 — 이 주석 자체가 §3의 실음성 테스트에서 나온 교훈의 기록이다.

**backend/nlp/classifier.py**요청 어미와 감사 어미를 가르는 규칙

```
# 요청형 어미(주세요·주시겠·주실래·줘·부탁). **감사 표현('주셔서'·'주신')과 구별**해야 오탐이
# 없다: 요청은 '주세/주실/주시겠/줘', 감사는 '주셔/주신' — '해주'(too broad)는 '참석해주셔서'
# 같은 감사를 오검했다. 또 가장 흔한 요청 '~주세요'가 빠져 '보내주세요'를 놓쳤다(실 음성 발견).
_KO_REQUEST = ("부탁", "주세요", "주시겠", "주실", "주시길",
               "주시기 바", "줄래", "해줘", "보내줘", "주라")
```

놓친 1건은 final 단계의 LLM 판별기가 회수하도록 설계돼 있다. 이 셋은 자연 대화 표집이 아니라 경계 사례 큐레이션이므로, 이 수치는 **알려진 어려운 경우에서의 거동**이지 현장 정확도가 아니다.

### 투기 임계값 0.80은 무엇을 하는가

설계서에 근거 없이 박혀 있던 상수였다. 실제 질문을 토큰 접두 비율로 잘라 (= partial이 얼마나 완성됐을 때 생성이 시작됐는지의 대리 변수) 완성도별 Jaccard를 스윕했다. 라벨이 필요 없는 객관 측정이다.

표 4 — 투기 커밋 작동점

| partial 완성도 | 평균 Jaccard | 커밋률 (≥0.80) |  |
| --- | --- | --- | --- |
| 25% | 0.19 | 0% |  |
| 50% | 0.45 | 0% |  |
| 75% | 0.70 | 6% |  |
| 85% | 0.76 | 31% |  |
| 100% | 1.00 | 100% |  |

결론: **0.80은 보수적이다.** partial이 최종 질문 토큰의 \~85% 이상을 이미 담고 있어야 커밋된다. 질문 감지가 최소 토큰 수에서 일찍 발화하는 경향과 합치면 *긴 질문은 대개 재생성된다*는 뜻이고, 투기의 이득은 짧은 질문과 거의 완성된 partial에 집중된다. 라이브 텔레메트리도 이와 일치한다 — 투기 11건 중 커밋 0건, 평균 유사도 0.663. 설계 목표는 60%였으므로 미달이며, 임계를 낮출지는 "버려진 재생성"과 "낡은 답변 커밋" 중 무엇이 더 비싼가에 달려 있다 — 아직 측정하지 않은 값이다.

### 문맥 조건화 번역

§3의 맥락 주입이 실제로 무엇을 개선하는지 chrF(문자 n-gram F, β=2)로 대조했다. 독립적으로 작성된 gold 대비다.

표 5 — 문맥 조건화 vs 고립 번역 (저자 작성 대조 셋, 예시적)

| 사례 | 문맥 조건화 | 고립 | Δ |  |
| --- | --- | --- | --- | --- |
| EN→KO: "it" → 보고서 | 47.2% | 36.7% | +10.5 |  |
| EN→KO: 생략 "Yes, we did" → 예산 승인 | 77.7% | 31.1% | +46.6 |  |
| KO→EN: "그거" → the deadline | 91.0% | 58.4% | +32.6 |  |
| EN→KO: "them" → 고객사들 | 83.0% | 74.4% | +8.5 |  |
| KO→EN: 주어 생략 → "I" | 72.2% | 24.0% | +48.1 |  |
| **평균** | **74.2%** | **44.9%** | **+29.3** |  |

5/5 전부 문맥 조건화가 우세하고, 격차는 미해소 참조가 얼마나 비싼지에 비례한다 — 대명사 하나 남는 경우(+8.5)와 생략 응답 전체가 무의미해지는 경우(+48.1)의 차이다. 다만 이 셋은 현상을 격리하려고 **저자가 작성**한 것이므로 기법의 *메커니즘*을 보이는 것이지 시스템 수준 번역 품질 점수가 아니다.

### 어떤 표현이 실제로 반복되는가

표현 뱅크 1,393개 중 라이브에서 실제로 히트한 것만 누적한다. 123개 발화에서 53개 표현이 총 249회 걸렸다 — 회의 언어가 생각보다 좁은 어휘에 몰린다는 뜻이고, 프라이밍이 먹히는 이유이기도 하다.

라이브 히트 상위 15 data/phrasebook_stats.json · 123 발화

최소 · minimum24

전략 · strategy20

컨테이너 · container18

파이프라인 · pipeline18

파이프라인 · sales pipeline18

롤백 · rollback15

예산 · budget12

분기 · quarter10

검토 · review8

상황 · situation8

일정 · schedule7

출시 · launch7

분기 · branch5

감사 · audit4

배포 · deployment4

**그림 11.** "분기"가 *quarter*와 *branch* 양쪽으로, "파이프라인"이 *pipeline*과 *sales pipeline* 양쪽으로 걸린 것이 보인다 — 같은 한국어가 문맥에 따라 다른 영어가 되는 경우가 실제로 잡힌다는 뜻이고, §5의 문맥 조건화 번역이 필요한 이유와 같은 현상이다.

### 데이터 추출 완전성

"지표를 다 반영했다"는 주장을 믿으라고 하는 대신 회계로 증명한다 — **원본 = 추출 + 제외**가 원본 13개 전부에서 성립해야 `doctor`가 통과시킨다.

표 6 — 커버리지 회계 (`research/data/coverage.json` 발췌)

| 원본 | 원시 | 추출 | 제외 | 제외 사유 | 완전 |
| --- | --- | --- | --- | --- | --- |
| research.metric_rows | 7,585 | 7,582 | 3 | null 또는 >120초 위생 제외 — 원본 CSV에는 보존 | ✓ |
| research.phrases | 53 | 53 | 0 | — | ✓ |
| research.perf_providers | 4 | 4 | 0 | — | ✓ |
| comparison.answer.quality_scores | 0 | 0 | 0 | 심사 패널 off일 때 품질 점수 없음 | ✓ |

엔티티는 총 62개로 개체화됐다 — `phrase` 53 · `metric_stage` 5 · `provider_stat` 4. 이 회계가 있기 때문에 "3건을 뺐다"는 사실이 문서 어딘가에 묻히지 않고 표에 남는다.

### 자동 생성 산출물 — 세션이 끝날 때마다 갱신되는 figure

아래 여섯 장은 `export_research.py`가 **세션 종료 시마다 실제 데이터로 다시 그리는** 파일이다 (`research/figures/`). 이 문서의 네이티브 차트와 같은 원천에서 나오므로 수치가 일치한다 — 여기 싣는 이유는 연구 파이프라인이 돌아간 결과물 자체를 보이기 위해서다.

자동 생성된 아키텍처 다이어그램

**fig1** — 아키텍처(논문용 자동 생성판)

단계별 지연과 설계 예산 비교 막대그래프

**fig2** — 단계별 지연 vs 예산(그림 7과 같은 데이터)

STT final과 번역 final의 지연 분포 히스토그램

**fig3** — 지연 분포의 오른쪽 꼬리(그림 8의 원본)

투기 실행 타임라인 도해

**fig4** — 투기 실행이 지연을 감추는 방식

투기 커밋 임계값 작동점 그래프

**fig5** — 커밋 작동점(표 4의 그래프)

문맥 조건화 번역과 고립 번역의 chrF 비교

**fig6** — 문맥 조건화 번역 대조(표 5의 그래프)

재현

표 4·5와 질문 판별 수치는 결정적이며 한 명령으로 재현된다 — `python backend/tools/run_evals.py`. 같은 순수 함수가 표·figure·JSON을 모두 만들기 때문에 셋이 어긋날 수 없고, 테스트가 이 수치에 고정돼 있어 코드와 문서 사이의 회귀를 잡는다.

표본이 부족한 것

제공자 비교(LLM·STT·번역 head-to-head)와 투기 커밋률은 **실사용으로 누적**되는 표다. 현재 스냅샷에서는 로컬 구성 하나만 채워져 있고(whisper 167발화 · ollama 답변 21건 · mock 38건) 비교 라운드는 0이다. 이들 수치는 쓸수록 표본이 늘고, 모든 이전 스냅샷이 `research/data/snapshots/<타임스탬프>/`에 보존되므로 *추정치의 궤적* 자체가 감사 가능하다.

문서 6

## §6 — 회계설계 대비 이탈

설계서는 규범 문서이므로, 다르게 구현한 항목은 감추지 않고 사유와 함께 남긴다. 이 표의 절반은 §5의 `doctor` 출력에서 경고로도 나타난다.

이탈 목록

| 항목 | 설계서 v1.0 | 현재 | 사유 / 영향 |
| --- | --- | --- | --- |
| **오디오 원본 저장** | 어떤 경우에도 디스크 저장 금지 *(규범)* | 기본 ON 세션 녹음 | 세션 아카이브(회의록·복기·후처리)가 원본을 요구했다. `--no-record`로 끌 수 있고 `doctor`가 WARN으로 보고하지만, **규범 위반이며 기본값 재검토 대상**이다. 실제로 아카이브마다 `recording.wav`·`audio_remote.wav`가 생성된다(§4). |
| **보존 기간** | 명시 없음 | 무제한 | 175개 아카이브가 자동 삭제 없이 누적 중. `doctor`가 PIPA §21을 근거로 설정을 권고한다. |
| **IPC 토큰** | 일회성 토큰 필수 *(규범)* | 개발 환경 미설정 | 바인딩은 규범대로 127.0.0.1이지만 토큰이 없으면 같은 PC의 임의 프로세스가 접속 가능하다. §3의 payload 하드닝은 정확히 이 위협 모델을 가정한 것이다. |
| **STT 기본** | Deepgram Nova-3 1순위 | faster-whisper 로컬 | 비용 0·오프라인·키 불필요. 대가는 지연(§5) — 예산은 클라우드 스트리밍 기준이었다. |
| **LLM 기본** | Anthropic Haiku/Sonnet | Ollama qwen2.5:3b | 동일. 클라우드는 런타임 전환 옵션으로 유지(anthropic·openai·gemini). |
| **지연 예산** | 5개 구간 전부 충족 | 1/5 통과 | 로컬·CPU 폴백 구성의 직접적 귀결. 구조가 아니라 구성의 문제이지만, 충족한다고 말하지 않는다. 최근 구성(08-08)만 보면 꼬리가 4초대로 내려온다(그림 9). |
| **투기 성공률** | ≥ 60% | 0/11 | 임계 0.80이 보수적임을 실측으로 확인(표 4). 조정은 비용 비대칭 측정 후 결정. |
| **Python** | 3.11 | 3.12.6 | 개발 머신에 3.11 부재. 순수 로직·오프라인 검증에는 영향 없음(482 테스트 통과). |
| **대상 플랫폼** | Windows 11 전용 | + macOS · Linux 런처 | 범용 런처로 확장. 다만 무설치 번들은 Windows용뿐이고 **mac/Linux 런타임은 미검증**이다. |
| **IPC 명령** | 5종 | 66종 | 기능 확장의 결과. 봉투 형식과 버전 필드 규칙은 그대로 유지. |

## §7 — 남은 것한계와 다음

지금 상태에서 정직하게 말할 수 없는 것들과, 그것을 말할 수 있게 만드는 데 필요한 작업.

### 측정의 한계

- **골드 코퍼스가 작고 합성 음성이다.** 일반 셋 영어 43단어·한국어 89자, 하드 셋 61단어·198자 규모다. 표 3의 "0.0%"는 바닥 측정이지 현장 정확도가 아니며, medium이 small보다 나쁜 결과도 이 규모에서는 결론이 아니라 신호다.
- **번역 chrF는 저자 작성 대조 셋이다.** 메커니즘은 보이지만 시스템 점수는 아니다. 로그된 (원문, gold, 출력) 삼중항 평가가 다음 단계다.
- **제공자 비교표는 사실상 비어 있다.** 비교 라운드 0, 채워진 구성은 로컬 하나뿐이다.
- **질문 판별 수치는 경계 사례 셋에서의 거동이다.** 자연 대화 표집에서의 빈도 기반 성능은 별개다.
- **용어 보정 표본은 40클립이다.** 5문장에서 늘렸지만 여전히 합성 음성이고 한 화자(SAPI Heami)다. 사전에 없는 말은 절대 고치지 않으므로 위험은 낮지만, 이득의 크기는 이 코퍼스에 한정된다 — 실제 회의 음성에서의 재측정이 남았다.
- **지연 표본이 초기 이틀에 몰려 있다.** 2,424건 중 2,241건이 07-14·07-15다. 최근 구성을 대표하는 표본을 다시 쌓아야 헤드라인 숫자가 현재를 말하게 된다.

### 이번 촬영에서 새로 확인된 것

이 문서를 위해 앱을 실제로 돌려 화면을 찍는 과정에서, **이미 대응했다고 적어 둔 실패가 아직 살아 있다는 것**이 드러났다. §3의 번역 프롬프트 하드닝은 "다른 언어 문자 혼입 절대 금지"를 명시적으로 차단한다. 그런데 로컬 3B 모델은 여전히 새어 나간다.

번역 탭 — 두 번째 줄이 중국어로 출력된 화면

**그림 12.** 번역 탭의 실제 화면. 첫 줄은 정상적으로 한국어로 번역됐지만, 두 번째 줄이 `도您有預算數字準備好分享嗎。` — **중국어**로 나왔다 (원문: "Do you have the budget numbers ready to share?"). 프롬프트 하드닝이 빈도를 줄였을 뿐 제거하지는 못했다는 뜻이다. 촬영 2026-08-12 · whisper base(CPU) + Ollama qwen2.5:3b.

이 발견 자체가 **화면을 실제로 찍어 본 것의 값어치**다 — 단위 테스트와 큐레이션 평가는 프롬프트에 규칙이 들어 있는지는 검사하지만, 소형 모델이 그 규칙을 지키는지는 검사하지 않는다.

이후 수정됨 — 2026-08-12

두 문제 모두 코드로 고치고 같은 오디오로 재검증했다. 대응은 프롬프트가 아니라 **출력 검사**와 **사후 보정**이다.

**① 번역 언어 이탈** — 출력의 문자 구성을 검사해(`core/textutil.py::wrong_language`) 한자·가나·키릴이 *한 글자라도* 섞이면 교정 지시문을 붙여 최대 2회 재요청하고, 그래도 실패하면 이물 문자를 지워 읽히는지 보고, 그마저 안 되면 `[번역 실패] 원문`으로 표시한다. 허용치를 처음엔 5%로 뒀다가 *"도您, 프로 duct 출시에…"*처럼 한 글자만 섞인 출력이 그대로 통과하는 것을 보고 0으로 내렸다.

처음 구현한 재시도는 **복구가 잘 안 됐다** — 같은 클립 3회 실행에서 3회 모두 `[번역 실패]`로 떨어졌다. 그래서 어떤 재시도가 실제로 듣는지 네 가지를 측정했다 (실패 문장 4종 × 3회): 지시문 없음 41.7% · **교정 지시문 66.7%** · 문장 분할 50.0% · 지시문+분할 58.3%. *문장을 쪼개는 것은 오히려 손해였다.* 결정적인 것은 **정답 예시**였다 — 재시도에 올바른 출력 예 두 개를 함께 보내자 **91.7%**(예시를 대화 턴으로 넣으면 100%)가 됐다. 작은 모델에는 대상 언어를 *설명*하는 것보다 *보여 주는* 편이 훨씬 강하게 작동한다.

재시도 전략 실측 — qwen2.5:3b · 실패 문장 4종 × 3회

| 전략 | 정상 출력 |  |
| --- | --- | --- |
| 지시문 없음(1회차 그대로) | 41.7% |  |
| 문장 분할 | 50.0% |  |
| 교정 지시문 + 분할 | 58.3% |  |
| 교정 지시문 | 66.7% |  |
| **교정 지시문 + 정답 예시** ← 채택 | **91.7%** |  |

적용 후 같은 클립을 3회 다시 돌린 결과: **3회 모두 복구** (`translate.language_recovered` 3건, 실패 0건). 저장된 번역도 *"도와드릴 예산 수치가 준비 되셨나요?"*처럼 정상 한국어다. 회귀 테스트 25개.

**② STT 오류 전파** — 관측된 오전사(*마이그레이션 · 마이크로서비스 · 다운타임 · 레거시 · 쿠버네티스*)가 **전부 표현 뱅크에 없던 단어**였다. IT/DevOps 용어 43개를 뱅크에 넣어 프라이밍 대상으로 만들고(1,350 → 1,393), 그래도 새어 나온 것은 사전에 앵커된 사후 보정으로 되돌린다(`nlp/term_repair.py` — 분리 복원 + 한 글자 오타).

처음 측정은 5문장뿐이라 표본이 너무 작았다. 그래서 도메인 용어가 든 한국어 문장 10개를 새로 합성해 코퍼스를 만들고(`gold_terms.jsonl`) 평가 도구를 분리했다 (`tools/term_repair_eval.py`). **40클립** 기준 결과:

용어 보정 전후 — whisper-base 전사에 보정만 적용

| 코퍼스 | 클립 | CER 전 | CER 후 | 용어 정본 전 | 용어 정본 후 |
| --- | --- | --- | --- | --- | --- |
| gold_terms (신규) | 10 | 8.4% | 8.4% | 17/34 | **24/34** |
| gold_hard | 30 | 8.2% | **7.4%** | 39/54 | **48/54** |

읽는 법이 중요하다. 신규 코퍼스에서 **CER은 그대로인데 용어 정본은 17→24로 늘었다** — CER은 공백을 무시하므로 *"마이 그레이션"* 같은 분리 오류를 아예 못 본다. 그런데 하류 (번역·답변)를 망가뜨리는 것은 바로 그 분리다. 즉 **CER을 해치지 않으면서 실제 피해를 줄인다**는 뜻이고, 이것이 CER 하나만 보면 놓치는 부분이다.

**③ 중간 결과(partial)에는 가드가 없던 문제** — 가드는 확정본에만 걸려 있어서, 스트리밍 중에는 *중국어가 자막에 그대로 흐르다가* 확정 시 교체됐다. 사용자는 그 과정을 다 본다. 중간본에는 재요청을 걸 수 없으므로(스트리밍이 끊긴다) **이물 문자만 지워서 내보내고**, 지운 뒤 남는 게 40% 미만이면 그 조각을 건너뛴다.

이 수정이 만든 회귀 — 테스트가 잡았다

처음엔 중간본에도 확정본과 같은 판정(*"아직 번역이 안 된 것 같다"* 포함)을 걸었다. 그랬더니 **오프라인 목 번역기의 자막이 통째로 막혔다** — 목은 원문을 그대로 돌려주므로 전부 '미번역'으로 걸린 것이다. 정상 스트림의 앞부분도 같은 이유로 막힌다. 중간본은 **이물 문자만** 보도록 판정을 분리해 해결했고, 두 경우를 테스트로 고정했다.

**④ 실패 표시가 정상 번역처럼 보이던 문제** — `[번역 실패] 원문`이 번역 자리에 그냥 텍스트로 들어가 정상 결과와 구분되지 않았다. 오버레이가 이를 별도 상태로 인식해 경고색 + *"번역 실패 · 원문"* 칩으로 표시하고, 내용이 원문이므로 **원문 언어로** 읽어 준다(`frontend/src/translationState.ts`, 순수 함수 + 테스트 7개). **실제 화면으로 확인했다** — 실패 메시지를 흘려 넣어 촬영했고, 결과는 [문서 5](05-화면.html#ui-fail-state)에 있다.

확인하다 잡은 것

첫 촬영에서는 변경이 화면에 **전혀 반영돼 있지 않았다**. 앱이 `frontend/dist`의 **이전 빌드**를 실행하고 있었기 때문이다(소스는 맞았다). 단위 테스트는 통과했으므로 *테스트만 믿었으면 "고쳤다"고 잘못 보고할 뻔했다*. 렌더러를 다시 빌드한 뒤에야 칩이 나타났다 — UI 변경은 빌드까지 해야 검증이 끝난다.

보정은 처음에 *"검증하고"→"검증하다"*, *"합니다"→"합치다"*처럼 동사를 망가뜨려 CER이 8.8%→9.8%로 **악화됐다**. 표현 뱅크에 든 용언 기본형('…다')이 활용형과 편집거리 1이었기 때문이다. 기본형을 오타 후보에서 제외해 해결했고, 그 사례를 테스트로 고정했다.

### 음성인식 교정 — 문맥으로 판단하기

사용자 요청에서 출발했다. *"발음이 약해 '안녕아세요 이븐 프로제트를 마게 된 홍길도입니아'로 들려도 원래 문장으로 복원되게 하고, 문맥에 맞지 않는 부분만 골라 바꿔 달라."*

먼저 제안대로 **언어모델에 복원을 시켰더니 위험했다** — 로컬 3B 모델은 멀쩡한 문장의 띄어쓰기를 무너뜨리고(`공유해 주실 수 있나요` → `공유해주시겠어요?`) 뜻까지 바꿨다(`빠듯해서` → `바빠`). 그래서 **결정적 규칙 + 문맥 판정**으로 갔다.

핵심 관찰은 사용자가 든 예시 그대로다. 음절로 보면 완전히 다른 글자지만 **자모로 펴면 전부 한 자리 차이**다 — 안녕**아**세요/안녕**하**세요(초성), 이**븐**/이**번**(중성), 프로제트/프로젝**트**(종성 탈락).

판단에 쓰는 문맥 세 층 — 위로 갈수록 강한 근거

| 층 | 묻는 것 | 자료 | 예 |
| --- | --- | --- | --- |
| **대화** | 이 회의에서 이미 나온 말인가 | 세션 누적 어절 | 앞서 `이번`이 나왔다면 `이븐`은 오인식 |
| **문장** | 앞뒤 어절과 이어지는가 | 코퍼스 바이그램 17만 | `맡게 된` ○ / `마게 된` × |
| **어휘** | 사전에 등재된 낱말인가 | 형태소 10.7만 · 어절 13.3만 | `부하` ○ → 절대 안 건드림 / `이븐` × |

코퍼스는 라이선스가 명확한 공개 자료를 받아 만들었다 — **KorQuAD v1.0**(CC BY-ND, 한국어 위키 기반) + 프로젝트 자체 회의 표현 1,393개. 원본은 저장하지 않고 집계(어절·바이그램·품사)만 자산으로 남기며, 추출은 격리 venv에서 1회만 하므로 **런타임 의존성이 늘지 않는다**. 영화평 코퍼스(NSMC, CC0)도 후보였지만 오타가 많아 사전을 오염시켜 쓰지 않았다.

#### 문장 구조 — 조사가 성분을 표시한다

한국어는 주어·목적어·술어를 **조사가 표시**하고, 받침 유무가 조사 형태를 강제한다 (예산**을** / 회의**를**, 계획**이** / 일정**이→가**). 그래서 구문 분석기 없이도 *"이 자리에 이 말이 올 수 있는가"*를 판정할 수 있다. 이 규칙이 두 방향으로 일한다 — 호응이 깨진 어절은 **그 자체가 오인식 신호**이고(`프로젝트을`), 어간이 아는 말이면 **조사 쪽이 잘못 들린 것**이므로 그것만 고친다 (`예산를` → `예산을`). `으로/로`의 ㄹ 예외도 규칙에 넣어 `연필로`를 `연필으로`로 바꾸지 않는다.

0/20

##### 정답 문장 훼손

가장 중요한 지표. 멀쩡한 문장을 한 글자도 바꾸지 않는다.

37.5→26.6%

##### 훼손 입력 CER

자모를 무작위로 흘린 입력을 되돌린 결과.

0.15ms

##### 교정 1회

처음엔 **17초**였다 — 삭제 이웃 색인으로 실시간 가능하게 만들었다.

#### 실시간에 쓸 수 있게 만들기

파이프라인에 붙이려고 지연을 재 보니 **교정 한 번이 17초**였다 — 후보를 찾을 때 어절 13만 개를 전부 훑고 있었다(문장 하나에 수십만 번 비교). 자모 한 글자를 뺀 형태를 열쇠로 색인해 두면 거리 1 이내 후보는 반드시 같은 열쇠를 공유하므로, 사전 전체를 볼 필요가 없다.

같은 조건(메모리 추적 켬)에서 측정 — 색인 도입 전후

| 항목 | 전 | 후 | 비고 |
| --- | --- | --- | --- |
| 교정 1회 | 17,252 ms | **0.49 ms** | 추적을 끄면 0.15ms — 실시간 파이프라인에 부담 없다 |
| 자산 메모리 | 115.0 MB | 140.3 MB | **색인만큼 늘었다** — 속도의 대가 |
| 로딩 | 5,951 ms | 6,856 ms | 프로세스당 1회. 추적을 끄면 1.4초 |

메모리가 늘어난 것은 숨기지 않는다 — 후보 색인이 그만큼 자리를 차지한다. 목적지 어절 수를 30,000 → 15,000 으로 줄여 **28.6MB 를 되돌렸고, 그 대가는 CER 0.1%p**였다 (정답 문장 훼손은 양쪽 모두 0). 사전은 프로세스에서 한 번만 읽어 두 소스가 공유한다.

만드는 과정에서 내가 만든 오류들 — 전부 실측으로 잡았다

`합니다→합치다`(용언 기본형을 목적지로 삼음) · `접근하는→접근성는`(용언 어간을 명사로) · `공유해→경유해`(어미를 못 떼어 미등록 판정) · `예산은→예산안`(조사 붙은 정상 어절) · `롤아웃합니다→롤아웃합치다` · `부하→부사`(2음절 중성 변경). 각각 규칙으로 막고 회귀 테스트로 고정했다. **교정기의 진짜 위험은 못 고치는 것이 아니라 맞는 문장을 틀리게 바꾸는 것**이라, 재현율보다 무해성을 먼저 맞췄다.

한계

`예사→예산`·`보화→보안`은 **고치지 않는다** — 둘 다 사전에 있는 진짜 낱말이라 보호 대상이다. 사용자 예시의 `홍길도입니아→홍길동입니다`도 포기했다. 목적지가 용언 기본형(`입니다`)이라 허용하면 `롤아웃합니다`가 깨진다. 또 지금 검사는 **어절 안**의 규칙만 본다 — 중복 주어, 목적어 없는 타동사 같은 문장 성분 수준 검사는 형태소 분석기를 런타임에 붙여야 해서 아직 없다.

### 기능·품질

- **번역 출력 언어 검증.** 해결 출력 문자 검사 + 정답 예시를 붙인 재요청 + 정리 + 원문 표시 사다리. 실측 복구율 91.7%, 실 클립 3/3 복구. 남은 8%는 여전히 원문 표시로 떨어지므로 근본 개선은 더 큰 번역 모델이다.
- **지연.** GPU 상시 사용 또는 클라우드 STT 구성에서의 재측정이 필요하다. 현재 값은 "가장 싼 구성에서의 값"이다.
- **세션 녹음 기본값·보존 기간.** 규범을 어기고 있으므로 기본 OFF로 되돌리거나, 규범을 개정하고 사유를 설계서에 반영해야 한다. 보존 기간 자동 삭제도 같이.
- **IPC 토큰.** 개발 편의로 비워 둔 상태를 프로덕션 기본값으로 바꿔야 한다.
- **macOS/Linux.** 런처는 있으나 런타임 미검증이고, 유일한 실질 블로커는 오디오 loopback이다(mac은 BlackHole 같은 가상 장치 필요).
- **접근성.** 주요 뷰는 배선했으나 나머지 뷰와 포커스 트랩이 남았다.
- **hotword 부작용.** 용어집 프라이밍이 경계마다 쉼표를 넣고 일부 일반어를 새로 틀린다(§5). 총량 개선과 별개로 후처리가 필요하다.
- **투기 임계값.** 0.80을 조정하려면 재생성 낭비 비용과 낡은 답변 커밋 비용의 비대칭을 먼저 측정해야 한다.
- **EventCat 통번역 어댑터.** 배선은 끝났고 실연동은 메시지 파서와 API 호출 두 지점만 남았다.

문서 6 · 운영

## §8 — 운영설치 · 진단 · 부록

`docs/REQUIREMENTS.md`(환경 구성)와 `docs/실행-매뉴얼.md`(플랫폼별 실행)의 내용을 실제 점검 결과와 함께 정리한다.

### 실행 경로 — 무엇을 설치해야 하는가

두 갈래다. **포터블**은 아무것도 설치하지 않는다(독립 Python·모델·Ollama·Electron이 폴더 안에 있다). **소스 실행**은 아래 요구사항을 갖춰야 한다.

##### 포터블 (권장)

폴더를 통째로 복사하고 `START.bat`(GPU) 또는 `START-CPU.bat`을 실행한다. Python·Node·Ollama 설치가 전부 불필요하다. 런처 배치 파일은 콘솔 코드페이지 문제를 피하려고 **ASCII만** 쓴다.

##### 소스 실행 (개발)

`python -m venv .venv` → `pip install -r backend/requirements.txt` → `cd frontend; npm install`. 오프라인 파이프라인은 API 키·오디오 장치·GPU 없이도 돈다 (`--stt scripted --llm mock`).

시스템 사전 요구사항 (REQUIREMENTS.md §1) · 오른쪽은 이 머신의 실제 상태

| 항목 | 요구 | 확인 | 현재 |
| --- | --- | --- | --- |
| Python | 3.11.x (64-bit) | python --version | 3.12.6 |
| Node.js | 20 LTS 이상 (22 권장) | node --version | 20.17 |
| Visual C++ 재배포 | 2015–2022 x64 | onnxruntime·ctranslate2 런타임 의존 | OK |
| CUDA 12 + cuDNN 9 | 선택 — GPU 가속 시 | nvidia-smi | VRAM 7.2GB |
| 오디오 장치 | WASAPI loopback + mic | doctor | loopback 3 · mic 2 |

pip 외 자산 — `python backend/scripts/download_models.py`로 1회 수신

| 자산 | 크기 | 배치 | 비고 |
| --- | --- | --- | --- |
| Silero VAD v5 ONNX | \~2 MB | backend/assets/ | 프레임당 \<1ms, 오프라인 |
| faster-whisper large-v3-turbo | \~1.6 GB | models/ (포터블) 또는 %LOCALAPPDATA% | 미리 받지 않으면 **회의 중에** 1.6GB 다운로드가 시작될 수 있다 |

### 진단 — doctor가 보는 것

실행이 안 되거나 이상하면 `python backend/tools/doctor.py` 하나로 원인을 좁힌다. 16개 항목이 네 부류로 나뉘고, §5에 실제 출력이 그대로 실려 있다.

###### 환경 *5*

플랫폼 · Python 버전 · 의존성 · config.yaml 유효성 · 런처 줄바꿈(.bat=CRLF · unix=LF)

###### 런타임 *4*

Ollama 응답 · GPU 여유 VRAM · 오디오 장치 열거 · API 키 등록 수

###### 보안·프라이버시 *5*

IPC 바인딩 주소 · IPC 토큰 · 오디오 녹음 여부 · 보존기간 · 전사 로깅 레벨 · 화면캡처 보호

###### 데이터 *1*

추출 완전성 회계 13/13 — 원본 = 추출 + 제외가 모든 원본에서 성립하는지

### 증상별 조치 — 실제로 겪은 것들

§3에서 실제로 발생했고 원인이 규명된 사례

| 증상 | 원인 | 조치 |
| --- | --- | --- |
| 상대 소리가 안 잡힌다 | 회의 소리가 나는 출력 장치를 캡처하지 않음 | 설정 → 오디오 → **"🔊 소리 나는 장치 찾기"**로 자동 탐지·전환. 오래 무음이면 상단에 배지가 뜨고 자동 탐지한다 |
| 전사·답변이 전부 안 되고 *"연결 대기중"*만 반복 | VAD 발화 상한 부재 → 버퍼 폭주 → whisper GPU OOM 네이티브 크래시 → 재시작 루프 | 수정됨 20초 캡 도입. 재발 시 `data/logs/backend.log`에서 크래시 직전 구간 확인 |
| 전사가 느려졌다 / 정확도가 떨어졌다 | Zoom·브라우저 등이 GPU를 점유해 VRAM 부족 | 자동 적응(int8_float16 유지 → CPU+base 폴백). 로그의 `whisper.cuda_low_vram_*`로 확인 — 실제 485회 발동 |
| 설정 화면이 하얗게 죽는다 | 렌더러 오류(장치 목록이 undefined인 상태에서 배열 순회) | 수정됨 렌더 오류는 ErrorBoundary로 격리되고 `cmd.client.log`로 백엔드 로그에 남는다(실제 780건) |
| 답변이 안 나온다 (전사는 된다) | Ollama 미기동 | `ollama serve` 실행. `doctor`가 WARN으로 먼저 알려준다 |
| electron을 직접 실행하면 `ipcMain undefined` | 셸 세션에 `ELECTRON_RUN_AS_NODE=1`이 상속됨 | 해당 환경변수를 지우고 실행하거나 `START.bat`을 쓴다 (런처는 정상) |
| 얼굴 검출이 동작하지 않는다 | opencv 5.0은 cascade를 번들하지 않음 | opencv **4.x** 고정 |

#### 저장소 구조

**zoom-inter/** ├─ **backend/** │ ├─ app.py 조립·기동 엔트리 (--source · --stt · --llm …) │ ├─ core/ models · bus · config · metrics · cost · entities · perf_stats · textutil │ ├─ audio/ capture(+replay) · vad · diarize · rtms · manager · probe · monitor │ ├─ stt/ whisper · sensevoice · deepgram · cloud · eventcat · scripted │ ├─ nlp/ translator · classifier · answer · summarizer · prompts · phrasebank │ │ example_bank · term_harvester · provider_compare · subtitle │ ├─ tts/ voice · subprocess_engine · cosy · gsv · f5 │ ├─ video/ postprocess · facial │ ├─ docs/ 회의자료 추출·학습 │ ├─ ipc/ gateway(WS) · protocol │ ├─ store/ db · recorder · exporter · report · analysis │ ├─ tools/ doctor · wer · classifier_eval · run_evals · export_research │ │ render_paper · gen_figures · stt_bench · translation_eval │ └─ tests/ 68 파일 · 586 테스트 ├─ **frontend/** │ ├─ electron/ main · preload · hotkeys · capture_guard │ └─ src/ App · store · ws · components/ (11 탭) · 11 테스트 파일 · 103 테스트 ├─ **docs/** 01 기획 · 02 설계서 · REQUIREMENTS · 실행 매뉴얼 · 이 문서 ├─ **research/** data(metrics.csv · 스냅샷) · figures(6) · logs · paper(md+html) ├─ **data/** exports(175 회의) · voicetest(실음성 자료) · data.db · 통계 JSON ├─ **runtime/ models/** 번들 Python·모델 (포터블) └─ START.bat run.bat run-mac.command run-linux.sh launch.py

#### 재현 명령

```
pytest backend/tests -q                       # 586 백엔드 테스트
cd frontend && npx vitest run                 # 103 프론트 테스트
python backend/tools/run_evals.py             # 표 4·5 + 질문판별 + 용어보정 재현(결정적)
python backend/tools/doctor.py                # §5의 환경·프라이버시 점검 출력
python backend/tools/export_research.py       # 지표 내보내기 + figure·논문 갱신
python backend/tools/stt_gold_eval.py         # 표 3 골드 코퍼스 WER/CER
python backend/tools/stt_priming_ab.py        # 그림 10 프라이밍 4조건 A/B
python backend/tools/stt_gold_eval.py data/voicetest/gold/gold_terms.jsonl base:cpu
python backend/tools/term_repair_eval.py      # 용어 보정 전후(40클립)
```

#### 전역 단축키

| 키 | 동작 |
| --- | --- |
| Ctrl+Shift+Space | 오버레이 숨기기/보이기 |
| Ctrl+Shift+C | 클릭 통과 토글 |
| Ctrl+Shift+S / X | 추천 답변을 내 목소리로 발화 / 중단 |
| Ctrl+Shift+V | 추천 답변(영어) 복사 |
| Ctrl+Shift+A | 상대의 마지막 발화로 답변 생성(감지 놓쳤을 때) |
| Ctrl+Shift+R | 최신 답변 재생성 |
| Ctrl+Shift+1\~4 | 톤 전환 (간결·상세·완곡·단호) |

#### 이 문서의 자료 출처

| 절 | 내용 | 출처 파일 |
| --- | --- | --- |
| §1 | 파이프라인 원본 다이어그램·로드맵 | docs/01-기획프롬프트.md |
| §2 | 스택 근거·데이터 모델·예산 · 코드 발췌 | docs/02-설계서-v1.md · core/bus.py · core/textutil.py · nlp/answer.py |
| §3 | 세션 기동 로그 · 쪼개진 질문 트레이스 | research/logs/backend-20260805-193946.log · backend-20260809-153458.log |
| §3 | A/B 전사 대조 · 다항질문 전후 | research/data/stt_priming_ab.json · data/voicetest/results/\* |
| §4 | 아카이브 파일 목록·산출물 본문 | data/exports/2026-08-08/195448_회의/ |
| §5 | 지연 분포·백분위·날짜별·활동량 | research/data/metrics.csv (7,585행) |
| §5 | 골드 WER/CER · 커버리지 · 표현 히트 | stt_gold_eval.json · gold_hard_eval.json · coverage.json · phrasebook_stats.json |
| §5 | doctor 출력 · 테스트 결과 | 2026-08-12 실행 |
| §5 | 생성 figure 6종 | research/figures/\*.png |

Meeting Copilot 개발 기록 · 작성 2026-08-12\
수치 출처 — 테스트·doctor·평가 3종: 당일 실행 · 지연/분포: 누적 계측 `metrics.csv` 7,585행 / 158세션 / 16일 · 사용 양상: 라이브 DB `data/data.db` 2,426턴 · 이벤트: 로그 91파일 2.9GB 전수 집계 · 전사·프롬프트·아카이브·코드: 저장소 원본 파일 인용\
그림 11점 · 표 6점 · 실제 로그 트레이스 3건 · 소스 코드 발췌 9건\
기획 2026-07 · 설계 확정 2026-07-14 · 본 문서 기준일 2026-08-12