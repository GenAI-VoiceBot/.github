# GenAI VoiceBot

Короткая карта репозиториев: кто за что отвечает.

## Как проходит звонок

```mermaid
flowchart LR
  SIP[SIP-транк] --> KAM[Kamailio]
  KAM --> LSIP[LiveKit SIP]
  LSIP --> LK[LiveKit server]
  LK --> W[genai-agents-worker]
  W -->|gRPC| ASR[genai-tone-stt]
  W -.->|gRPC, пост-звонок| GIGA[genai-gigaam-stt]
  W -->|gRPC| B[genai-agents]
  W -->|HTTP| LLM[LLM / TTS]
  B --> DB[(PostgreSQL / MinIO / Dragonfly)]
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
