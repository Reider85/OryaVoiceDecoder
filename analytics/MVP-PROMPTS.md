# OryaVoiceDecoder — Промпты фазы MVP (≈ P0)

> Промпты для исполнения задач фазы MVP агентом. Источники правды —
> [`ARCHITECT.md`](ARCHITECT.md), [`BACKLOG.md`](BACKLOG.md) (§1),
> [`ROADMAP.md`](ROADMAP.md) (§1), [`UI-ARCHITECT.md`](UI-ARCHITECT.md) (§7–8).
> Промпты **самодостаточны**: ключевые факты встроены в текст, ссылки `§N` —
> для сверки с источником. Один промпт = одна задача из BACKLOG.
> Язык документов и промптов — русский.

---

## 0. Как пользоваться

1. Выполняй промпты по порядку: `MVP-P01` → `MVP-P23`. Порядок учитывает
   зависимости (ADR-0001 и worker-протокол до supervisor'а, и т. д.).
2. Текст промпта (блок в `text`) вставляется агенту целиком.
3. После каждого промпта: проверь DoD (в конце промпта), прогони команды
   проверки и сделай локальный коммит.
4. **Не выходи за scope фазы**: LanguageRouter, диаризация, WAL, tray-UI,
   egui-окно, OryaMD — другие фазы (см. ROADMAP §2–4).
5. Минимальная рабочая сборка на протяжении всей фазы:
   `cargo build --no-default-features --features en`.

## 1. Контекст фазы (встроен в каждый промпт)

* **Цель MVP**: доказать жизнеспособность конвейера «системный звук →
  стенография в .md по ходу совещания» на CPU-ноутбуке без дискретного GPU
  и получить фактические RTF/RSS fallback-whisper (гипотезы R1/R6/R14/R15 —
  замером до перехода в ALPHA).
* **Exit-критерии** (ROADMAP §1): стенография тестового Zoom-звука пишется в
  .md; лаг p95 ≤ 10 с (временный gate I2); smoke старт/стоп; unit/golden-тесты
  рендерера и сегментатора зелёные; инвариант-тесты I1/I4/I5/I7/I8 именованы
  и зелёны; замер RTF/RSS fallback задокументирован.
* **Инварианты в силе**: I1 (ни одного потерянного интервала речи), I3
  (бюджет RAM одного fallback-движка — замер), I4 (приватность: сеть только
  до старта захвата, аудио/стенограмма не в логах), I5 (append-only
  рендеринг), I7 (нативные движки изолированы в worker-процессах), I8
  (builtin — всегда рабочий путь; в MVP тривиально). WAL (I6) — с ALPHA.
* **Проверяемые риски**: R3 (whisper-rs), R4 (WASAPI), R11 (нативный crash →
  worker), R12 (manifest fallback).
* **Решаемые открытые вопросы**: O11 (частично — IPC pipe как рабочее решение
  MVP), O5 (постановка на гейт ALPHA).

---

## 2. Промпты

### MVP-P01 · B-MVP-01 — Cargo-workspace и крейты-заготовки

**Крейты:** `core`, `app` · **Приоритет:** 1 · **Зависимости:** нет ·
**Источник:** ARCHITECT §3, UI-ARCHITECT §7

```text
Проект OryaVoiceDecoder: фоновый Rust-сервис для Windows-ноутбука (без
дискретного GPU, без Python в рантайме). Конвейер: WASAPI loopback → Silero
VAD → локальный ASR → стриминговая markdown-стенография по ходу совещания.
Фаза MVP (P0): единственный источник — loopback, fallback-ASR
whisper-small-ggml в worker-процессе, builtin-рендерер, CLI-only (без UI).
Действующие инварианты: I1 (нет потерянной речи), I4 (сеть только до захвата),
I5 (append-only), I7 (нативные движки в worker-процессах), I8 (builtin —
всегда рабочий путь); временный gate лага p95 ≤ 10 с.

Задача (B-MVP-01): создать Cargo-workspace и крейты-заготовки.

1. Крейты в crates/: orya-core, orya-capture, orya-vad, orya-routing,
   orya-asr, orya-diar, orya-store, orya-render, orya-render-oryamd,
   orya-app (bin "orya-voice"), orya-log, orya-tests (publish = false).
   Все — заготовки с пустыми lib.rs и общими deps (serde, thiserror и т. п.
   добавляй по мере необходимости крейтов, не «на вырост»).
2. Cargo.toml workspace в корне. Фичи объявлять в крейте orya-app
   (виртуальный workspace не поддерживает [features]):
     default = ["ru", "zh", "en"]
     ru = ["orya-asr/ru"]                  # GigaAM-ONNX + RNNT — BETA
     zh = ["orya-asr/zh"]                  # Paraformer-ONNX — BETA
     en = ["orya-asr/en"]                  # distil-whisper — BETA
     ui = ["dep:orya-ui"]                  # tray/окно — ALPHA (крейта ещё нет)
     oryamd = ["dep:orya-render-oryamd"]   # OryaMD-бэкенд — PROD
   Фичи ru/zh/en пока не включают реальный код спец-движков; fallback
   whisper-small-ggml будет всегда в базовой сборке вне фич.
3. Дерево: crates/, analytics/, models/manifest.toml (заготовка),
   models/cache/ (gitignored), raw/ (gitignored), tests/golden/,
   tests/wav/ (gitignored), xtask/.

DoD: `cargo build --no-default-features --features en` зелёный; `cargo check`
всего workspace зелёный; CI-матрица «минимальная сборка + полная»
задокументирована в README (реальный CI — B-MVP-18). Ничего сверх каркаса.
```

### MVP-P02 · B-MVP-02 — Типы-контракты (orya-core)

**Крейты:** `core` · **Приоритет:** 1 · **Зависимости:** MVP-P01 ·
**Источник:** ARCHITECT §7, §6.1

```text
Контекст: OryaVoiceDecoder, фаза MVP (см. преамбулу фазы в шапке файла;
конвейер loopback → VAD → fallback-whisper в worker'е → builtin-рендер).

Задача (B-MVP-02): реализовать в crates/orya-core типы-контракты стыка
стадий (сериализация serde; WAL — JSONL) точно по ARCHITECT §7:

- SegmentId(pub u64) — глобально монотонный в рамках meeting.
- enum AudioSource { SystemLoopback, Microphone }.
- struct Segment { id, meeting_id, source, start: Duration, end: Duration,
  pcm: Arc<Vec<f32>> }  // 16 кГц mono; таймлайны от старта захвата
- enum Lang { Ru, En, Zh }  // только фактические языки, Lang::Any запрещён
- struct Word { text, start, end }  // в meeting timeline
- struct Transcription { segment_id, text, words, confidence: f32 (0..1),
  engine: EngineId, languages: Vec<Lang> }  // 1+ языков для смешанного
- SpeakerId(pub u8), enum SpeakerReason { TooShort, DiarError } (задел BETA).
- enum StoreEvent { Speech{segment_id, source, start, end},
  Transcript(Transcription),
  Speaker{segment_id, speaker: Option<SpeakerId>, reason},
  Unrecognized{start, end, reason}, System{at, event}, Meta(MeetingMeta) }
  с enum Reason (Empty, ModelUnavailable, Incomplete, EngineError, …).
- struct WalRecord { schema_version: u16, seq: u64, meeting_id, event,
  crc32 } — для ALPHA-WAL, сейчас только схема.
- enum RenderEvent { Line{segment_id, start, end, speaker: Option<SpeakerId>,
  text, languages, engine, confidence}, Unrecognized{...}, System{...},
  SpeakerNames(SpeakerNames) }.
- trait SegmentStore { fn append(&self, ev: StoreEvent) -> Result<Commit,
  StoreError>; fn replay(&self, meeting: MeetingId) -> Result<Vec<WalRecord>,
  StoreError> }, struct Commit { seq: u64 }.
- trait MarkdownRenderer { fn start(&mut self, meta: &MeetingMeta) ->
  Result<PathBuf, RenderError>; fn append(&mut self, ev: &RenderEvent) ->
  ...; fn finish(&mut self, summary: MeetingSummary) -> Result<PathBuf, ...>.
- Схема manifest (§6.1): EngineId, url с pinned revision, sha256, размер,
  лицензия весов/датасета, формат, токенайзер, фронтенд, RSS, мин. версия.
- Ошибки через thiserror: CaptureError, AsrError, RouteError, StoreError,
  RenderError. MeetingId/MeetingMeta/MeetingSummary/EngineId — простые типы.

Правила: PCM — Arc<Vec<f32>>, стадии не мутируют аудио; Speech пишется в
store ДО передачи сегмента в ASR; поздний Speaker после join-таймаута не
вставляется в живую строку (остаётся в WAL).

DoD: unit-тесты сериализации/десериализации всех типов (JSON); все крейты
workspace компилируются; `cargo test -p orya-core` зелёный.
```

### MVP-P03 · B-MVP-03 — WASAPI loopback capture

**Крейты:** `capture` · **Приоритет:** 1 · **Зависимости:** MVP-P02 ·
**Источник:** ARCHITECT §4.1, R4

```text
Контекст: OryaVoiceDecoder, фаза MVP. Захват — единственный активный
источник: системный звук (WASAPI loopback). Capture НИКОГДА не блокируется;
единственная допустимая точка потери аудио — перезапись кольцевого буфера,
которая превращается в явный CaptureGap (инвариант I1).

Задача (B-MVP-03): реализовать WASAPI loopback-захват в crates/orya-capture.

1. Крейты: `wasapi` (или `windows`-rs напрямую), `rtrb` (SPSC ring),
   `rubato` (ресемплинг).
2. Захват вывода активного аудио-устройства → микширование stereo→mono →
   ресемплинг rubato в PCM 16 кГц mono f32 → кадры 32 мс (512 сэмплов) →
   SPSC ring (rtrb) ёмкостью 120 с. Приоритет потока захвата повышен.
3. Нестандартные форматы источников (int16/int24/int32, не 16 кГц, другие
   раскладки каналов) — конвертация форматов до ресемплинга.
4. Неблокирующая запись в ring: если место кончилось и непрочитанные кадры
   перезаписываются — фиксировать CaptureGap { start, end } (в meeting
   timeline от старта захвата) и продолжить. Таймлайн после рестарта
   capture не сбрасывается.
5. Аудио нигде не сохраняется на диск (I4): только RAM.

Тесты: unit-тесты конвертера форматов/ресемплинга/кадров на синтетических
данных; интеграционный тест «захват → ring → чтение» на виртуальном/
синтетическом источнике; тест фиксации CaptureGap при перезаписи. WASAPI
(реальный loopback) — manual-чек по чек-листу B-MVP-21.

DoD: тест на виртуальном/синтетическом источнике проходит; gap фиксируется;
manual-чек: системный звук Zoom читается из ring корректно (16 кГц mono f32).
```

### MVP-P04 · B-MVP-04 — Recon-заготовка capture

**Крейты:** `capture` · **Приоритет:** 2 · **Зависимости:** MVP-P03 ·
**Источник:** ARCHITECT §4.1, §12

```text
Контекст: OryaVoiceDecoder, фаза MVP. Мессенджеры (Zoom/Teams) могут сменить
устройство вывода или разорвать аудио-сессию — захват должен переживать это
без падения (риск R4). Полный listener IMMNotificationClient и resume из сна —
фаза ALPHA (B-ALPHA-10); сейчас — заготовка устойчивости.

Задача (B-MVP-04): минимальное переподключение capture к активному endpoint'у.

1. При разрыве аудио-сессии (ошибка WASAPI / device invalidated): capture-
   поток не падает, а повторяет попытку подключения к текущему активному
   устройству вывода с backoff (например, 100 мс → 1 с → 5 с, max ∞).
2. Разрыв фиксируется как CaptureGap {start, end}; таймлайн (meeting time)
   продолжается без сброса.
3. Оставь расширяемую точку для будущей интеграции listener'а
   IMMNotificationClient (фаза ALPHA), не реализуя его.

DoD: ручная смена устройства вывода по время записи переживается:
capture переподключается, CaptureGap записан, конвейер продолжает работу.
```

### MVP-P05 · B-MVP-05 — Silero VAD + сегментатор

**Крейты:** `vad` · **Приоритет:** 1 · **Зависимости:** MVP-P02, MVP-P03 ·
**Источник:** ARCHITECT §4.1, O4 (постановка)

```text
Контекст: OryaVoiceDecoder, фаза MVP. VAD режет PCM-поток на сегменты речи;
сегменты — готовые единицы для ASR/будущей диаризации (сегментацию не
дублируем — TRIZ Т5). Границы VAD не режутся на подфразы (решение Т4).

Задача (B-MVP-05): Silero VAD через ort (ONNX Runtime, крейт `ort`) +
сегментатор в crates/orya-vad.

1. Модель silero-vad.onnx: добавить в models/manifest.toml (pinned revision,
   sha256) и в xtask download-models (B-MVP-15); инференс покадрово на
   кадрах 32 мс (512 сэмплов 16 кГц).
2. Параметры сегментатора (конфигурируемые, значения по умолчанию из §11):
   pre-roll 200 мс, post-roll 200 мс; закрытие сегмента по тишине ≥ 400 мс;
   максимум речи 12 с — форс-кат в кадре локального минимума энергии в окне
   последней 1 с, иначе жёсткий кат.
3. Сегмент = PCM (Arc) + интервал [start, end] в meeting timeline; на выходе
   — Coverage-интервалы всей речи (для инварианта I1: каждый VAD-интервал
   фиксируется событием Speech).
4. Сегменты отдаются в bounded-канал на ASR; порядок: сначала Speech в
   event log (B-MVP-09), затем передача в ASR.

Тесты: unit на синтетических WAV — границы открытия/закрытия, pre/post-roll,
форс-кат на длинном монологе (>12 с, слово не должно обрезаться в середине
ударной части — проверить по минимуму энергии), покрытие интервалов без
пересечений.

DoD: unit-тесты границ/форс-ката на синтетике зелёные; `cargo test -p orya-vad`.
```

### MVP-P06 · ADR-0001 (эскиз) — Изоляция нативных движков в worker-процессах

**Крейты:** `docs` (analytics/adr/) · **Приоритет:** 1 · **Зависимости:** MVP-P02 ·
**Источник:** ARCHITECT §4.2–4.3, §21/O11, ROADMAP §1 ·
**Выполняется ДО MVP-P08 (worker-процесс)**

```text
Контекст: OryaVoiceDecoder, фаза MVP. Нативный код (ONNX Runtime ort,
whisper.cpp через whisper-rs) не ловится catch_unwind: crash/abort валит
весь процесс; unload() не гарантирует возврат памяти ОС (R11, R14). Решение
архитектуры (Т9): нативные движки живут в дочерних worker-процессах — тот
же orya-voice.exe в режиме --worker <kind>; основной процесс — supervisor.

Задача: написать эскиз ADR-0001 в analytics/adr/ADR-0001-worker-isolation.md.

Обязательные разделы ADR:
1. Контекст и проблема: I7 (каскад деградации), R11/R14; почему не в
   основном процессе (catch_unwind не ловит нативный crash).
2. Решение: процесс на движок; graceful stop + kill = гарантированный
   unload и возврат памяти; фактический RSS worker'а точно измеряется
   (Footprint).
3. Протокол worker'а (эскиз §4.2): запросы Load{engine}, Warmup,
   Transcribe{segment}, Unload, Shutdown, Ping; ответы Ready, Transcribed,
   Error, Footprint, Pong. Задачи/ответы нумеруются job_id; при рестарте
   worker'а незавершённая задача переотправляется один раз, затем —
   fallback/Unrecognized.
4. Транспорт: framed-bincode IPC через именованные pipe (Windows) —
   рабочее решение MVP (O11); shared memory — возможная оптимизация, не
   для MVP. Копия PCM сегмента до 12 с ≈ 750 КиБ по pipe — приемлема.
5. Политики supervisor'а: перезапуск worker'а, один retry, дедлайн задачи
   job_timeout_sec (дефолт 15), глобальный семафор asr.threads
   (auto = physical_cores − 1), bounded очередь задач (capacity 4).
6. Последствия/ограничения: копирование PCM по pipe; два процесса вместо
   одного; план финализации ADR-0001 в BETA (B-X-01).

DoD: файл ADR создан, решения №3–5 согласованы с тем, что далее реализует
MVP-P08/MVP-P09; противоречие, которое разрешает ADR (Т9), указано явно.
```

### MVP-P07 · B-MVP-06 — Fallback-ASR whisper-small-ggml

**Крейты:** `asr` · **Приоритет:** 1 · **Зависимости:** MVP-P02 ·
**Источник:** ARCHITECT §6, R3

```text
Контекст: OryaVoiceDecoder, фаза MVP. В MVP весь ASR — fallback-движок
whisper small multilingual (не .en) через whisper.cpp (крейт whisper-rs,
GGML). Спец-модели GigaAM/Paraformer/distil — фаза BETA; LanguageRouter
ещё нет, фактический язык сегмента определяется whisper detect_language.

Задача (B-MVP-06): реализовать fallback-ASR в crates/orya-asr за трейтом
AsrEngine (точно по §6.1):

pub trait AsrEngine: Send {
    fn languages(&self) -> &'static [Lang];   // fallback: все три
    fn warmup(&mut self) -> Result<(), AsrError>;
    fn transcribe(&mut self, seg: &Segment) -> Result<Transcription, AsrError>;
    fn unload(&mut self);
    fn footprint(&self) -> Footprint;         // фактический/оценочный RSS
}

1. Реализация WhisperSmallGgml: GGML-модель из manifest (pinned revision,
   sha256, квант зафиксирован в manifest); версии крейта whisper-rs — пин
   в Cargo.toml (риск R3).
2. transcribe: сегмент 16 кГц f32 → текст + words (если движок даёт
   таймкоды, конвертировать relative → meeting timeline) + confidence
   (средняя нормализованная вероятность токенов) + languages
   (detect_language на сегменте или результат; для смешанного — все
   фактические).
3. Пустой текст → Err/пометка, чтобы конвейер вернул Unrecognized {Empty}
   (I1: сегмент не опускается молча).
4. Квант GGML зафиксировать в manifest (не менять молча).

Тесты: транскрипция WAV-фикстур ru и en (tests/wav/) — текст непустой,
язык корректен; languages() возвращает [Ru, En, Zh].

DoD: транскрипция WAV-фикстур ru/en работает; `languages()` отдаёт все три
языка; трейт AsrEngine стабилен для worker'а (MVP-P08).
```

### MVP-P08 · B-MVP-07 — Worker-процесс ASR + IPC

**Крейты:** `asr`, `app` · **Приоритет:** 1 · **Зависимости:** MVP-P06 (ADR),
MVP-P07 · **Источник:** ARCHITECT §4.2, I7, R11

```text
Контекст: OryaVoiceDecoder, фаза MVP. Нативный ASR (ort/whisper.cpp) живёт
в дочернем процессе — тот же orya-voice.exe --worker asr; crash нативного
кода не валит сервис (I7, R11). Протокол и транспорт — по ADR-0001
(MVP-P06): framed-bincode через именованный pipe, job_id.

Задача (B-MVP-07): worker-процесс для ASR в crates/orya-app (+ протокол в
orya-asr).

1. Режим запуска: `orya-voice.exe --worker asr --engine whisper-small-ggml`.
2. Протокол: запросы Load{engine}, Warmup, Transcribe{segment}, Unload,
   Shutdown, Ping; ответы Ready, Transcribed{job_id, Transcription},
   Error{job_id, AsrError}, Footprint, Pong. Всё — framed-bincode
   (4-байтовый len-префикс + bincode) через именованный pipe Windows.
3. Worker: одна задача за раз, ORT/whisper сессия с intra-op = 1;
   PCM копируется по pipe (~750 КиБ на 12-с сегмент) и освобождается
   после Transcribed; Шutdown — graceful exit.
4. Supervisor-сторона (заготовка): spawn worker'а, handshake (Ping→Pong,
   Load→Ready), отправка Transcribe{job_id}, приём ответов; EOF/exit
   worker'а фиксируется как ошибка задачи.

Тест: интеграционный (crates/orya-tests) — kill worker'а посреди задачи:
main-процесс детектирует EOF/exit, перезапускает worker'а, задача
выполняется повторно (один retry) и завершается результатом (заготовка
политики — полная в MVP-P09/MVP-P10).

DoD: kill worker'а посреди задачи → перезапуск + retry проходит
(интеграционный тест I7-заготовка); framed-bincode pipe работает.
```

### MVP-P09 · B-MVP-08 — Supervisor-минимум ASR

**Крейты:** `app` · **Приоритет:** 1 · **Зависимости:** MVP-P08 ·
**Источник:** ARCHITECT §4.1, §4.3, §4.2

```text
Контекст: OryaVoiceDecoder, фаза MVP. Supervisor в основном процессе держит
worker-процесс(ы) ASR и гарантирует, что каждая задача рано или поздно
завершится Transcript/Unrecognized — иначе head-of-line в рендере висит
(§10). Полная цепочка retry→fallback — BETA (B-BETA-10); в MVP fallback
один: retry → Unrecognized.

Задача (B-MVP-08): supervisor-минимум в crates/orya-app.

1. Один worker (MVP-P08); per-движок очередь задач bounded (capacity 4):
   при заполнении — backpressure на предыдущую стадию (VAD/Router-канал),
   НО capture не блокируется.
2. Глобальный семафор `asr.threads` одновременно исполняемых задач
   (threads = 0 → auto = physical_cores − 1; intra-op = 1, поэтому
   threads × intra-op ≤ выделенный бюджет ядер).
3. Таймаут задачи job_timeout_sec (дефолт 15 из §11): превышение → worker
   считается зависшим → перезапуск worker'а → задача переотправляется
   один раз → при повторном падении — Unrecognized { reason: EngineError }
   в event log (I1: ни один интервал не исчезает молча).
4. Error от worker'а обрабатывается так же: retry 1 раз → Unrecognized.
5. После Unrecognized/Transcription результат пишется в event log (B-MVP-10)
   и отдаётся assembler'у (MVP-P12).

Тест: движок (mock-движок в тесте) всегда возвращает ошибку → сегмент
получает Unrecognized, сервис жив; kill worker'а — как в MVP-P08.

DoD: движок возвращает ошибку → сегмент Unrecognized, сервис жив
(интеграционный тест); семафор/очередь/таймаут работают.
```

### MVP-P10 · B-MVP-09 — Временный in-memory event log (покрытие I1)

**Крейты:** `store` · **Приоритет:** 1 · **Зависимости:** MVP-P02 ·
**Источник:** ARCHITECT I1, §13 · Персистентная WAL — фаза ALPHA (B-ALPHA-01)

```text
Контекст: OryaVoiceDecoder, фаза MVP. WAL (I6) появляется в ALPHA; в MVP
персистентность не гарантируется, но инвариант I1 (покрытие речи) нужно
обеспечить уже сейчас. Реализация должна садиться за трейт SegmentStore
(§7), чтобы ALPHA заменил её на JSONL-WAL без изменения конвейера.

Задача (B-MVP-09): временный in-memory event log в crates/orya-store.

1. impl SegmentStore для in-memory лога: append (синхронный, ack сразу),
   replay по meeting. Seq — монотонный, назначает единственный writer-поток.
2. Событие Speech фиксируется В WAL ДО передачи сегмента в ASR — это
   жёсткое правило порядка (I1).
3. Каждому Speech соответствует ровно один исход: Transcript(segment_id)
   или Unrecognized (по segment_id); покрытие не пересекается и в сумме
   даёт длительность речи по Speech.

Тест: интеграционный (crates/orya-tests) на WAV-«совещании» через весь
конвейер с инъекциями CaptureGap и ошибок движка: суммарное покрытие
Transcript/Unrecognized по segment_id равно длительности речи по Speech,
пересечений нет, «молчаливых дыр» нет.

DoD: интеграционный тест I1 на WAV-совещании с инъекциями gap/ошибки
зелёный; swap in-memory → WAL в ALPHA не меняет конвейер (трейт один).
```

### MVP-P11 · B-MVP-10 — Builtin-рендерер Markdown

**Крейты:** `render` · **Приоритет:** 1 · **Зависимости:** MVP-P02 ·
**Источник:** ARCHITECT §9, §10.1, I5

```text
Контекст: OryaVoiceDecoder, фаза MVP. Builtin-рендерер — базовый и «всегда
рабочий» путь (I8). Формат заметки — ARCHITECT §9. Append-only (I5):
в штатном режиме прежние байты не меняются; finish() — атомарная замена.

Задача (B-MVP-10): builtin-рендерер в crates/orya-render по §9.

1. start(meta): создаёт notes/<ГГГГ-ММ-ДД_HH-MM-SS Совещание>.md
   (локальное время; коллизия — суффикс -2, -3). UTF-8 без BOM, \n.
   Содержимое: YAML front-matter (title, date ISO, duration "00:00:00",
   languages: [], speakers: 0, source, engines: [], renderer: builtin,
   status: recording) + H1 = title + заготовка блока «Участники»
   («## Участники (переименуйте имена справа от «→»)» + «- Спикер N →
   Спикер N») + «## Стенография».
2. append(ev): строка реплики одним write_all + flush:
   **[HH:MM:SS] Спикер N [ru]** — текст; без спикера:
   **[HH:MM:SS] [ru]** — текст; смешанный: [ru+zh] (порядок первого
   появления); Unrecognized: **[start – end]** — *[не распознано: причина]*.
   Файл открыт с FILE_SHARE_READ|WRITE|DELETE.
3. Экранирование: текст нормализуется в одну строку (\n → пробел),
   markdown-спецсимволы экранируются; YAML-строки квотируются. Спецсимволы
   для golden-тестов: * _ [ ] < > --- \ и unicode.
4. finish(summary): атомарная замена (temp + rename): финальный
   front-matter (status: finished, duration, languages — уникальные в
   порядке первого появления, engines, speakers), финальный маппинг
   участников, раздел «## Служебные события» в конце (System-события
   буферизовались во время записи).
5. Ошибка записи → retry/backoff без потери события (позиция сохраняется).

Golden-тесты: вход (последовательность RenderEvent) → выход .md, с
инъекцией часов/таймзоны/meeting_id (детерминизм); append не меняет
прежние байты (I5); finish атомарен.

DoD: golden-тесты вход/выход с инъекцией часов/таймзоны зелёные; append
не меняет прежние байты (I5); `cargo test -p orya-render`.
```

### MVP-P12 · B-MVP-11 — Assembler-минимум (порядок строк)

**Крейты:** `render` · **Приоритет:** 1 · **Зависимости:** MVP-P10, MVP-P11 ·
**Источник:** ARCHITECT §10

```text
Контекст: OryaVoiceDecoder, фаза MVP. Assembler читает подтверждённые
события store и готовит RenderEvent для рендерера. В MVP диаризации нет —
join Transcript+Speaker не нужен (join и join_timeout_ms 300 — BETA,
B-BETA-25), но упорядочивание (start, segment_id) обязательно: append-only
заметка требует хронологического порядка (head-of-line).

Задача (B-MVP-11): assembler-минимум в crates/orya-render.

1. Читает события из SegmentStore (подтверждённые, в порядке seq);
   Speech — служебное, не рендерится; Transcript → RenderEvent::Line;
   Unrecognized → RenderEvent::Unrecognized; System → буфер для финала.
2. Очередь выдачи упорядочена по (start, segment_id): более поздний сегмент
   ждёт более ранний (head-of-line); строка выдаётся в MarkdownRenderer.
3. confidence/engine/languages — прозрачный прокси из Transcription.
4. Правило I1: Transcript и Unrecognized для одного segment_id не
   дублируются и не пересекаются (проверка в тесте).

Тест: смешанный WAV (несколько сегментов с перемешанным временем
завершения ASR — симулируй случайные задержки) → строки в .md строго
хронологические по (start, segment_id).

DoD: порядок строк хронологический на смешанном WAV (тест зелёный).
```

### MVP-P13 · B-MVP-12 — CLI start/stop/status

**Крейты:** `app` · **Приоритет:** 1 · **Зависимости:** MVP-P09, MVP-P10,
MVP-P12 · **Источник:** ARCHITECT §12, UI-ARCHITECT §7

```text
Контекст: OryaVoiceDecoder, фаза MVP. В MVP UI — только CLI (фича ui не
включается); трей появится в ALPHA через тот же command-канал — поэтому
канал проектируется как единый транспорт команд (§7 UI: контракты в
orya-core, чтобы UI не знал внутренностей).

Задача (B-MVP-12): CLI `orya-voice start/stop/status` в crates/orya-app.

1. Демон-режим: основной процесс держит lifecycle (см. ниже), CLI-команды
   общаются с ним через command-канал (crossbeam-channel; транспорт
   локального CLI→демона — именованный pipe, как у worker'ов, — тот же
   механизм framed-bincode).
2. Команды (сразу как enum UiCommand из §7 UI, подмножество):
   StartCapture, StopCapture, Shutdown (Status, OpenNotes — по возможности).
3. Статус: состояние (Idle | Recording | Degraded | Error), длительность,
   имя файла заметки, базовые счётчики (очередь ASR, Unrecognized) —
   заготовка StatusBus (полный StatusBus ≤ 1 Гц — B-ALPHA-05). Без текста
   стенограммы (I4/U3).
4. Старт захвата: проверка/предзагрузка модели (MVP-P17), запуск capture →
   VAD → ASR → store → assembler → builtin-рендер.
5. Стоп: System-событие «остановлено вручную», стоп capture, drain каналов
   с таймаутом ≤ 5 с (активный сегмент закрывается и форс-катится),
   finish() рендера, остановка worker'а (unload/kill).
6. Оба источника в конфиге → выбирается loopback + warning (v1: ровно один
   источник).

DoD: `orya-voice start/stop/status` работают end-to-end: старт → запись
тестового звука → стоп → готовый .md; smoke старт/стоп зелёный.
```

### MVP-P14 · B-MVP-13 — Логи tracing (NDJSON, приватность I4)

**Крейты:** `log` · **Приоритет:** 1 · **Зависимости:** MVP-P13 ·
**Источник:** ARCHITECT §15, I4

```text
Контекст: OryaVoiceDecoder, фаза MVP. Стенограмма и PCM НИКОГДА не пишутся
в логи (I4) — только таймкоды, ID, счётчики и причины; сообщения об ошибках
не должны включать текст реплик.

Задача (B-MVP-13): логирование в crates/orya-log.

1. tracing + tracing-subscriber: NDJSON, ротация по дате/размеру
   (10 МБ × 7 файлов) в %USERPROFILE%/.orya-voice/logs/.
2. Каждый прогон — с meeting_id (span).
3. Уровни: ERROR — падение стадии/ошибка записи; WARN — восстановление
   (реконнект, fallback, resync); INFO — жизненный цикл (старт, источник,
   сводка, модель); DEBUG — границы сегментов, решения роутера (без текста).
4. Хелпер-правило для всех крейтов: не логировать тексты реплик и PCM;
   код-ревью-скрипт проверки — там же (поиск подозрительных паттернов).

Тест: скан всех логов после golden-совещания (B-MVP-17) — 0 подстрок
стенограммы (мок-совещание с известными текстами реплик), 0 PCM-данных.

DoD: скан логов на golden-совещании — 0 подстрок стенограммы (тест зелёный).
```

### MVP-P15 · B-MVP-14 — Конфиг-минимум (orya.toml)

**Крейты:** `core` · **Приоритет:** 2 · **Зависимости:** MVP-P02 ·
**Источник:** ARCHITECT §11 · Полная карта — ALPHA (B-ALPHA-12)

```text
Контекст: OryaVoiceDecoder, фаза MVP. Полная схема §11 — фаза ALPHA; в MVP —
минимум ключей с безопасными дефолтами. Невалидный конфиг → дефолты по
полям + warning (tracing::warn), а не падение.

Задача (B-MVP-14): serde-схема orya.toml в crates/orya-core.

1. Поддержать секции/ключи (остальные секции §11 — дефолты в ALPHA):
   [meeting] sources = ["system-loopback"], notes_dir = "~/Documents/
   OryaNotes" (~ = %USERPROFILE%), autostart_capture = false;
   [asr] fallback = "whisper-small-ggml", threads = 0 (0 = auto),
   preload_before_capture = true, job_timeout_sec = 15;
   [models] dir = "%LOCALAPPDATA%/OryaVoiceDecoder/models",
   manifest = "models/manifest.toml";
   [privacy] keep_raw_audio = false,
   raw_dir = "%USERPROFILE%/.orya-voice/raw".
2. Все пути поддерживают переменные окружения (%VAR%); значения по полям
   с безопасными дефолтами.
3. Оба источника в конфиге → system-loopback + warning (не ошибка).
4. Читаемые ошибки thiserror; invalid value → поле заменяется дефолтом.

Тест: невалидный конфиг (мусор в полях/типах) → сервис стартует с
дефолтами, warning в логе, не падает; валидный конфиг парсится 1:1.

DoD: невалидный конфиг → дефолты + warning, не падение (тест зелёный).
```

### MVP-P16 · B-MVP-15 — manifest.toml + xtask download-models

**Крейты:** `xtask`, `docs` · **Приоритет:** 1 · **Зависимости:** MVP-P02,
MVP-P05, MVP-P07 · **Источник:** ARCHITECT §6.1, R12, I4

```text
Контекст: OryaVoiceDecoder, фаза MVP. manifest.toml — единственный источник
артефактов: URL с закреплённой ревизией (commit/tag; mutable main
запрещён), sha256, размер, лицензия весов/датасета, формат, токенайзер.
R12: артефактов может не быть — экспорт/публикация — BETA (B-BETA-08);
сейчас нужны только fallback whisper (GGML) и silero-vad (ONNX).

Задача (B-MVP-15): manifest + скачивание моделей.

1. models/manifest.toml (в git): записи для whisper-small-ggml (квант
   зафиксирован) и silero-vad.onnx — URL pinned revision, sha256, размер,
   лицензия, формат, минимальная версия.
2. xtask download-models: скачивание HTTPS из официальных хранилищ
   (HuggingFace/ModelScope или релизы проекта) во временный файл →
   проверка sha256 и размера → атомарное переименование в models/cache/.
   Mutable main в URL → отклонение с ошибкой.
3. CLI-подкоманда: `orya-voice download-models` переиспользует ту же
   логику (пользователь скачивает ДО совещания — I4).
4. Повторный запуск: если файл с совпадающим sha256 есть — skip.

Тесты: скачивание/проверка/переименование на mock-сервере/локальном файле;
mutable main отклоняется; повторный запуск не перекачивает.

DoD: скачивание/проверка/переименование работает; mutable main отклоняется
(тесты зелёные).
```

### MVP-P17 · B-MVP-16 — Preload модели + запрет сети при захвате (I4)

**Крейты:** `app` · **Приоритет:** 1 · **Зависимости:** MVP-P16, MVP-P13 ·
**Источник:** ARCHITECT I4, §4.2, R13

```text
Контекст: OryaVoiceDecoder, фаза MVP. Сеть разрешена ТОЛЬКО до старта
захвата (I4). Во время активного захвата: загрузчик моделей не вызывается;
если модель не скачана — сегмент получает Unrecognized { reason:
ModelUnavailable } (fallback-модели нет), сервис продолжает работать.

Задача (B-MVP-16): preload + сетевой запрет.

1. Старт захвата (CLI/tray-канал): если preload_before_capture = true —
   загрузка fallback (и silero-vad) в RAM (warmup) ДО запуска capture;
   отсутствующая модель → отказ старта с понятным сообщением
   «скачайте модели (orya-voice download-models)» (скачивание при записи
   запрещено I4).
2. Сетевой запрет архитектурно: загрузчик моделей доступен только из
   lifecycle-кода до старта захвата; во время Recording любые запросы
   скачивания отклоняются (не «soft»-запрет, а отсутствие вызова).
3. Тест e2e: mock-запрет сети после preload (мок-downloader, который
   паникует/логирует любое обращение) + полный прогон конвейера на
   WAV-фикстуре → ни одного обращения к загрузчику; логи/WAL без PCM.

DoD: e2e с mock-запретом сети после preload зелёный (I4); прогрев до
старта захвата работает.
```

### MVP-P18 · B-MVP-17 — Golden-фикстуры WAV «совещаний»

**Крейты:** `tests` · **Приоритет:** 1 · **Зависимости:** MVP-P02 ·
**Источник:** ARCHITECT §17, §1 (требование 11)

```text
Контекст: OryaVoiceDecoder, фаза MVP. Интеграционные тесты (§17) гоняют
фиктивный AudioSource — WAV-«совещания» через весь конвейер. Python не
используется в рантайме и не обязателен в CI (требование 11): генерация
фикстур — dev-only.

Задача (B-MVP-17): golden-фикстуры в tests/.

1. Генератор (Rust в xtask или dev-only Python-скрипт в tools/, вызываемый
   вручную): синтетические WAV 16 кГц mono f32:
   - «совещание ru» (речь-заглушка: прерывистые тоны/шум с профилем
     VAD-сегментов 1–12 с, паузы ≥ 400 мс, сегмент >12 с для форс-ката),
   - «совещание en», «смешанное» (ru+en чередование),
   - «шумное» (низкое SNR),
   - «длинный монолог» (60 с непрерывной активности).
   Для реальных речевых образцов: локальные файлы НЕ коммитятся в git
   (tests/wav/ — gitignored); коммитятся только синтетические и
   метаданные (tests/golden/).
2. tests/golden/: JSON-манифесты фикстур (сегменты, паузы, ожидаемые
   интервалы Speech) + expected-фрагменты .md для golden-тестов рендера.
3. Скрипт перегенерации (parity-скрипт) — детерминированный (seed).

DoD: фикстуры в tests/; генерация детерминирована; Python не нужен в CI
(Rust-генератор или dev-only скрипт вне CI).
```

### MVP-P19 · B-MVP-18 — CI-минимум

**Крейты:** `infra` · **Приоритет:** 1 · **Зависимости:** MVP-P01 ·
**Источник:** ARCHITECT §17

```text
Контекст: OryaVoiceDecoder, фаза MVP. Конвейер должен постоянно собираться
и тестироваться на двух ОС; model-зависимые тесты гейтятся кэшем весов.

Задача (B-MVP-18): CI-минимум.

1. ubuntu runner: unit + интеграционные тесты (CPU; ort CPU-стадии;
   golden-фикстуры — из репозитория; Python не требуется).
2. windows-latest job: сборка (минимальная `--no-default-features
   --features en` и полная `--all-features`), clippy, rustfmt, cargo-deny
   (allow-list: MIT, Apache-2.0, BSD-2/3-Clause, ISC, Zlib, Unicode-3.0,
   0BSD; MPL-2.0 — только по ADR).
3. model-тесты (реальный whisper/silero): гейт по кэшу весов
   (actions cache по sha256 из manifest; нет кэша → skip с пометкой).
4. CI-матрица закреплена: минимальная сборка + полная сборка (задел I8:
   сборка без oryamd тривиальна, feature появится в PROD).

DoD: CI зелёный на минимальной и полной сборках; cargo-deny включён;
кэш/гейт model-тестов работает.
```

### MVP-P20 · B-MVP-19 — Инвариант-модуль invariants.rs

**Крейты:** `tests` · **Приоритет:** 1 · **Зависимости:** MVP-P10, MVP-P11,
MVP-P14, MVP-P19 · **Источник:** ARCHITECT §17, §0

```text
Контекст: OryaVoiceDecoder, фаза MVP. Модуль crates/orya-tests/tests/
invariants.rs — именованные тесты инвариантов §0; провал теста обязан
ссылаться на определение инварианта (§0 ARCHITECT.md). Модуль пополняется
на каждой фазе (B-X-04).

Задача (B-MVP-19): именованные инвариант-тесты MVP.

1. I1 — покрытие: WAV-совещание через конвейер + инъекции CaptureGap /
   ошибки движка / kill worker'а → Speech, Transcript, Unrecognized
   покрывают речь без пересечений (MVP-P10). Сообщение провала: ссылка
   на §0/I1.
2. I4 — приватность: e2e с mock-запретом сети (MVP-P17) + скан логов
   (MVP-P14): 0 подстрок стенограммы, 0 PCM, 0 аудиофайлов на диске.
3. I5 — append-only: golden-последовательность append не меняет прежние
   байты; finish() — атомарная замена (MVP-P11).
4. I7 — каскад деградации: движок всегда ошибается / worker убит посреди
   задачи → сервис жив, сегмент Unrecognized, worker перезапущен
   (MVP-P08/P09).
5. I8 — builtin всегда рабочий путь: сборка без feature oryamd проходит
   (тривиально в MVP; полный смысл — PROD).
6. I3 — замер (не гейт в MVP): приватный working set основного процесса +
   worker'а при fallback-движке логируется в бенчмарке (MVP-P21).

DoD: провал теста ссылается на §0; все именованные тесты зелёные в CI.
```

### MVP-P21 · B-MVP-20 — Бенчмарк гипотез RTF/RSS fallback

**Крейты:** `xtask` · **Приоритет:** 2 · **Зависимости:** MVP-P07, MVP-P09 ·
**Источник:** ARCHITECT §14, §18, §6.2 · Вход для гейта ALPHA

```text
Контекст: OryaVoiceDecoder, фаза MVP. Гипотезы §6.2 (fallback small
8–12× realtime; RSS ~1.7 ГиБ на полный набор — в MVP только fallback:
база ~0.2 ГиБ + fallback small ~0.4 ГиБ) обязаны быть проверены замером
ДО перехода в ALPHA (ROADMAP §1: замер RTF/RSS как вход в ALPHA). Замер —
на целевом CPU-ноутбуке (4 ядра, 8 ГиБ), медиана/p95 по N прогонам.

Задача (B-MVP-20): xtask bench.

1. Прогон: прогретая модель (preload+warmup), WAV-фикстуры (короткие
   сегменты 1–12 с + длинный монолог 60 с); измерения:
   - RTF/скорость (audio_duration / processing_time) per-сегмент и
     суммарно, медиана/p95;
   - RSS (Private Working Set) основного процесса и worker'а — пик;
   - лаг видимой строки (write+flush) — заготовка метрики I2.
2. Вывод: NDJSON-отчёт + человекочитаемая сводка.
3. Документирование: раздел в docs/ (или analytics/) с фактическими
   числами и сравнением с гипотезами §6.2 (подтверждено/отклонено);
   вывод для гейта ALPHA: если скорость < 4× → зафиксировать следствие
   (меньше max_segment_sec / другой квант / другой движок — решение R1/R15).

DoD: числа RTF/RSS задокументированы; вывод для гейта ALPHA сформулирован.
```

### MVP-P22 · B-MVP-21 — Manual-чек-лист WASAPI

**Крейты:** `docs` · **Приоритет:** 2 · **Зависимости:** MVP-P03, MVP-P13 ·
**Источник:** ARCHITECT §17, O5

```text
Контекст: OryaVoiceDecoder, фаза MVP. WASAPI-сценарии сложно
автоматизировать в CI (loopback недоступен на ubuntu runner; виртуальное
аудио на Windows runner — открытый вопрос O5, решение к ALPHA). Сейчас —
дисциплинированный ручной протокол.

Задача (B-MVP-21): manual-чек-лист в docs/manual-wasapi-checklist.md.

1. Сценарии (реальный ноутбук): Zoom — системный звук захватывается и
   пишется в .md; Teams; браузерный мессенджер; смена устройства вывода
   посреди записи (переживается с CaptureGap, MVP-P04); сворачивание/
   минимизация мессенджера; пауза/резюм аудио; запись 10–15 минут подряд
   (деградации нет).
2. Для каждого: шаги, ожидаемый результат в .md (таймкоды, отсутствие
   «молчаливых дыр»), что логируется (WARN/CaptureGap).
3. Раздел «Вопрос O5»: колонки «автоматизируемо виртуальным аудио?» и
   «должен ли остаться manual навсегда» — постановка на гейт ALPHA
   (решение — B-ALPHA-18).

DoD: чек-лист файл создан; все сценарии прогнаны на тестовом ноутбуке,
результаты записаны; решение по O5 поставлено на гейт ALPHA.
```

### MVP-P23 — Верификация exit-критериев MVP

**Крейты:** `tests`, `app`, `docs` · **Зависимости:** все MVP-промпты ·
**Источник:** ROADMAP §1, ARCHITECT §13/§17

```text
Контекст: OryaVoiceDecoder, фаза MVP завершена. Задача — формальная
проверка exit-критериев (ROADMAP §1) и подготовка входа в ALPHA.

Чек-лист (каждый пункт — с командой/действием и результатом):
1. cargo test --workspace (unit + golden рендерер/сегментатор) — зелёный.
2. cargo test -p orya-tests --test invariants — I1/I4/I5/I7/I8 именованы
   и зелёны (провал ссылается на §0).
3. CI-матрица зелёная: минимальная `--no-default-features --features en`
   и полная сборка; clippy/rustfmt/cargo-deny.
4. Стенография тестового Zoom-звука пишется в .md (manual-чек MVP-P22).
5. Замер лага на golden-совещании: p95 ≤ 10 с (временный gate I2;
   перфорированные события tracing: последний речевой кадр сегмента →
   первая видимая строка после write+flush).
6. Smoke старт/стоп через CLI: старт → запись → стоп (drain ≤ 5 с) →
   готовый .md, статус корректен.
7. Замер RTF/RSS fallback (MVP-P21) задокументирован; гипотезы §6.2
   подтверждены или отклонены; вывод для гейта ALPHA готов.
8. I3-замер: пик Private Working Set (основной + worker) при
   fallback-движке записан (бюджет полного набора — BETA).
9. Приватность: скан логов/WAL — 0 текста стенограммы, 0 PCM; сеть при
   захвате не вызывается (e2e I4).

Результат: сводка в docs/mvp-exit-report.md; перечисли отклонения и
решения (если gate 10 с не достигнут — останови и вернись к бюджету §14,
не продвигайся «вслепую»).
```

---

## 3. Что НЕ входит в MVP (см. ROADMAP §2+)

WAL/recovery (ALPHA), tray/тосты/single-instance (ALPHA), полный конфиг §11
(ALPHA), mic-источник (ALPHA), resync правок (ALPHA), LanguageRouter и
спец-модели GigaAM/Paraformer/distil (BETA), governor/полный supervisor
(BETA), диаризация ECAPA (BETA), egui-окно (BETA), OryaMD-бэкенд (PROD),
WiX/подпись (PROD).

Дальше — [`ALPHA-PROMPTS.md`](ALPHA-PROMPTS.md).
