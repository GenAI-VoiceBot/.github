# GenAI VoiceBot

Короткая карта репозиториев: кто за что отвечает.

## Как проходит звонок

Три схемы: живой звонок, вариант с `speech-gateway` и пост-аналитика. Подробные текстовые версии —
в `genai-oncall/topology.md`. Всё, кроме внешнего analytics ASR-узла, живёт на проде
`ubuntu@81.26.182.111`.

### Живой звонок

```mermaid
flowchart TD
  PSTN["PSTN"] --> MF["МегаФон<br/>SIP-транк testrobot"]
  MF -->|"INVITE / BYE / CANCEL"| KAM["kamailio :5065<br/>host network, capacity guard"]
  KAM -->|"SIP-прокси по source IP"| LSIP["livekit-sip :5062<br/>SIP ↔ WebRTC"]
  KAM -.->|"UAC-регистрация"| PG[("postgres :5432<br/>kamailio.uacreg")]
  KAM -.->|"BYE провайдера"| DF[("dragonfly<br/>pub/sub")]
  LSIP --> LK["livekit-server<br/>:7870 API/WS · :7871 WS · :7872/udp RTC"]
  LK --- LKC[("livekit-cache<br/>172.30.0.100")]
  LK --> W["genai-agents-worker-1..8 :9101<br/>VAD → ASR → LLM → TTS, инструменты"]
  W -->|"gRPC InferStream :50051"| TONE["genai-tone-stt-1..8 :9102<br/>ASR живого звонка, T-one ONNX"]
  W -->|"gRPC Bootstrap"| RB["genai-runtime-bootstrap-1 :9092<br/>метрики :9105"]
  W -->|"gRPC ActiveCalls/Sync"| RAC["genai-runtime-active-calls-1 :9091<br/>метрики :9104"]
  W -->|"HTTP :9091"| LLMG["genai-llm-gateway-1 :9109<br/>прокси к llm_providers"]
  W -->|"HTTP /infer :8090"| AS["anti-spoofing-shadow-1..2 :8091<br/>shadow-оценки T-ONE VAD"]
  W -->|"HTTP direct"| LLMP["внешние LLM-провайдеры"]
  W -->|"TTS direct"| TTSP["TTS-провайдер<br/>fish / fish_proxy"]
  W -->|"LiveKit Egress"| S3[("minio :9000<br/>genai/calls/room/")]
  RB -.->|"конфиг агента/пейлоада, TTS/ASR"| DF
  RB -.-> PG
  RAC -.->|"активные звонки, синк 2 с"| DF
  W -->|"publish calls::create, clients::*"| RMQ["rabbitmq :5672<br/>наружу 56722"]
  TONE -.-> PROM["Prometheus"]
```

### Живой звонок с speech gateway

```mermaid
flowchart TD
  RB["genai-runtime-bootstrap-1 :9092"] -->|"bootstrap: transport=gateway (Fish)"| W["genai-agents-worker-1..8 :9101"]
  W -->|"gRPC :9090, DNS round_robin<br/>синтез + Prewarm"| SG["genai-speech-gateway-1..2<br/>gRPC :9090 (infra-network) · метрики :9103"]
  SG -->|"снимок каталога презаписей"| DF[("Dragonfly :6379")]
  SG -->|"WAV презаписей"| S3[("MinIO :9000<br/>S3")]
  SG -->|"Fish TTS: fish / fish_proxy<br/>ротация ключей, failover"| FISH["Fish TTS-провайдеры"]
  SG -.->|"метрики :9103"| PROM["Prometheus"]
  SG -->|"PCM-аудио"| W
  W -->|"воспроизведение в комнате"| LK["LiveKit server"]
  W -.->|"остальной путь звонка, ASR, LLM, запись и calls::create — схема 1"| S1["Схема 1"]
```

### Пост-аналитика

```mermaid
flowchart TD
  W["genai-agents-worker"] -->|"publish calls::create, clients::*"| RMQ["rabbitmq :5672<br/>calls::* / clients::*"]
  RMQ -->|"calls::create<br/>clients::get_or_create_by_phone_number"| CI["genai-call-ingest :9107<br/>AMQP-консьюмер"]
  CI -->|"одна транзакция: calls, clients, messages, метрики + outbox"| PG[("postgres :5432<br/>call_post_processing")]
  CI -.->|"3 неудачные попытки"| FAIL["calls::create::failed"]
  CI --- DF[("dragonfly :6379")]
  subgraph ASR["Внешний analytics-узел ubuntu@158.160.201.41 · 10.130.0.23<br/>на узле работает один из двух вариантов"]
    GIGA["genai-gigaam-stt-1 :50051 · метрики :9102<br/>GigaAM v4 CTC e2e ONNX · gigaam_asr.v1.GigaAMASR<br/>ASR_PROVIDER=gigaam (текущий)"]
    TONE["genai-tone-stt :50051 · метрики :9102<br/>T-one ONNX · tone_asr<br/>ASR_PROVIDER=tone (откат)"]
  end
  PG -->|"claim FOR UPDATE SKIP LOCKED"| BT["genai-background-tasks-1..2 :9106<br/>transcription → audio_quality → analysis → campaign_score → report_upload"]
  BT -->|"скачать запись"| S3[("MinIO :9000<br/>genai/calls/room/")]
  BT -->|"gRPC Transcribe (ASR_PROVIDER=gigaam)"| GIGA
  BT -.->|"gRPC Transcribe (ASR_PROVIDER=tone, откат)"| TONE
  BT -->|"HTTP :9091 или прямой LLM"| LLMG["genai-llm-gateway-1 :9109"]
  LLMG -->|"анализ: классификация, скоринг, возражения"| LLMP["LLM-провайдеры"]
  BT -->|"обновляет calls, call_post_processing, messages"| PG
  BT -->|"артефакты и report_upload"| S3
  PG -->|"claim report_jobs, lease + heartbeat"| RG["genai-report-generator :9108"]
  RG -->|"reports/job-id<br/>XLSX / ZIP / TXT, presigned URL, TTL 24 ч"| S3
  CA["genai-control-api (Go) · метрики :9102<br/>REST/Connect API + SSE"] -->|"читает и заказывает отчёты"| PG
  CA --- DF
  CA -->|"читает и пишет артефакты"| S3
  CA --- RMQ
  WEB["genai-control-web (Node/srvx)<br/>UI app.genai-agents.ru за Traefik"] --> CA
```

## Репозитории

**`genai-agents-worker`** — ведёт звонок: распознавание → LLM → синтез, сценарий открытия,
инструменты, запись, метрики.

**`genai-agents`** — конфиг агентов, провайдеров и кампаний, приём результатов звонков,
LLM-анализ и скоринг, отчёты и веб-интерфейс.

**`genai-tone-stt`** — T-one ASR по gRPC для живых звонков: несколько реплик за воркерами
и откат при проблемах.

**`genai-gigaam-stt`** — GigaAM v4 ASR по gRPC для пост-аналитики звонков: Python/ONNX,
лицензия MIT, метрики `gigaam_asr_*`, контракт `gigaam_asr.v1.GIGAAMASR`.

**`genai-anti-spoofing`** — HTTP-инференс моделей anti-spoofing (Spectra, SVM, LightGBM) для
shadow-анализа звонков: три оценки на запрос. Решение и управление звонком — в воркере.

**`genai-deployment`** — только compose и `make`: базы, брокер, LiveKit, Kamailio, Traefik,
наблюдаемость.

**`genai-contracts`** — proto и биндинги Python/Go. Меняется только здесь, сервисы пиннят commit SHA,
не ветку.

**`genai-prompt-tester`** — прогон одного промпта на фиксированных кейсах и сравнение двух прогонов.

**`genai-scripts`** — офлайн-скоринг выгрузок звонков и сравнение воронок. В проде не крутится.

**`genai-oncall`** — дежурство и разбор инцидентов. С него начинается любая жалоба «что-то не
работает». Доступ только для членов организации.

За что отвечает: runbook на каждый симптом, скрипты диагностики, скиллы и субагенты для агентов,
онбординг дежурного, доступы к наблюдаемости (внутри, read-only) и норма — какие значения метрик
считать здоровыми.

За что не отвечает: архитектура сервисов, контракты между ними и конфигурация прода — это
`genai-deployment` и сервисные репозитории.

**`agent-toolkit`** — общие правила, скиллы и субагенты для всех репозиториев. Ставится один раз на
машину, дальше каждый `AGENTS.md` на него ссылается.

## Агенты и инструменты

В каждом репозитории есть `AGENTS.md` — правила для Codex, Cursor, Claude Code и OpenCode. Общая
часть (скиллы `commit`, `create-branch`, `lint`, `no-comments`, субагенты `checker`, `docs-reader`,
`log-reader`, `reviewer`) лежит в `agent-toolkit`:

```bash
git clone git@github.com:GenAI-VoiceBot/agent-toolkit.git ~/.agent-toolkit
~/.agent-toolkit/install.sh
```

Проверка: `~/.agent-toolkit/install.sh --check`. Обновление: `git -C ~/.agent-toolkit pull`.
Репозиторий private: нужен SSH-ключ с доступом к организации.

## Ветки и релиз

1. Ветка от `dev` (в `genai-contracts` и `genai-prompt-tester` — от `main`).
2. PR в `dev`.
3. Релиз — отдельный PR `dev -> main: <что поменялось>`.
4. В прод идёт только смерженный `main`, через `deploy-prod`.

## Если что-то сломалось

Внутри организации есть репозиторий `genai-oncall`: доступы, runbook на каждый симптом и
read-only скрипты диагностики — с него начинается разбор. Grafana показывает метрики и логи,
GlitchTip — исключения, алерты приходят в Telegram. Нужен доступ — напишите инфраструктурной
команде.
