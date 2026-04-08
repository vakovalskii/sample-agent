# PAC1 Benchmark Agent

## Два агента

### v1 (legacy) — Hybrid Workflow + ReAct
- Точка входа: `main.py`
- 10 hardcoded fastpath-хендлеров + LLM fallback
- 93% задач решаются без LLM
- Команда: `uv run python main.py`

### v2 (current) — Pure LLM ReAct на OpenAI Agents SDK
- Точка входа: `main_v2.py`
- Чистый ReAct: LLM сам решает все задачи через tool_use
- Параллельный запуск до 10 агентов
- XML-структурированный промпт для reasoning-моделей
- Команда: `uv run python main_v2.py`

## Быстрый старт (v2)

```bash
cd pac1-py

# Установить зависимости
uv sync

# Тест на отдельных задачах (playground)
OPENAI_API_KEY=<key> \
OPENAI_BASE_URL=<url> \
MODEL_ID=<model> \
AGENT_CONCURRENCY=5 \
uv run python main_v2.py t01 t42

# Полный прогон на лидерборд (43 задачи, 10 параллельно)
OPENAI_API_KEY=<key> \
OPENAI_BASE_URL=<url> \
MODEL_ID=<model> \
BITGN_API_KEY=<bgn-key> \
BITGN_RUN_NAME=<run-name> \
AGENT_CONCURRENCY=10 \
uv run python main_v2.py
```

## Переменные окружения

| Переменная | Default | Описание |
|---|---|---|
| `OPENAI_API_KEY` | — | API-ключ провайдера |
| `OPENAI_BASE_URL` | — | URL OpenAI-совместимого API |
| `MODEL_ID` | gpt-4.1-2025-04-14 | Имя модели |
| `BITGN_API_KEY` | — | Ключ для лидерборда |
| `BITGN_RUN_NAME` | agent-v2-run | Имя прогона |
| `AGENT_CONCURRENCY` | 10 | Параллельных агентов |
| `AGENT_MAX_TURNS` | 30 | Макс шагов ReAct loop |
| `AGENT_REQUEST_TIMEOUT` | 120 | Таймаут запроса к LLM (сек) |

## Документация

- [Обзор бенчмарка](docs/benchmark-overview.md) — протокол, runtime, типы workspace, outcomes
- [Каталог задач](docs/tasks-catalog.md) — все 43 задачи: текст, outcome, как решать
- [Правила скоринга](docs/scoring-rules.md) — grounding_refs, типичные провалы
- [Конфигурация](docs/configuration.md) — env-переменные, артефакты
- [Архитектура v1](docs/architecture.md) — legacy pipeline с fastpath

## Архитектура v2

```
main_v2.py                       # Оркестрация + параллельный запуск
├── asyncio.Semaphore(CONCURRENCY)
├── asyncio.gather(*tasks)
│
agent_v2/
├── agent.py                     # Agent(OpenAIChatCompletionsModel) + Runner.run
├── config.py                    # Config.from_env()
├── context.py                   # TaskContext (runtime + telemetry)
├── runtime.py                   # AsyncPcmRuntime (async gRPC wrapper)
├── tools.py                     # 11 tools via @function_tool
└── prompts.py                   # XML-промпт (<MAIN_ROLE>, <STRATEGY>, <RULES>...)
```

### ReAct цикл (управляется OpenAI Agents SDK)

```
Runner.run(agent, task_text, context, max_turns=30)
  │
  ├── LLM получает XML-промпт + задачу
  ├── LLM вызывает tool (list_directory, read_file, ...)
  ├── Tool выполняется в sandbox → результат возвращается LLM
  ├── LLM вызывает следующий tool ...
  ├── LLM вызывает report_completion → ответ отправлен в harness
  └── SDK останавливает цикл
```

### XML-промпт (секции)

| Секция | Назначение |
|---|---|
| `<MAIN_ROLE>` | Кто ты, как думать |
| `<WORKSPACE_TYPES>` | Три типа workspace и их структура |
| `<STRATEGY>` | 5-фазный подход: Orient → Understand → Ground → Execute → Complete |
| `<SECURITY>` | Injection detection rules |
| `<RULES>` | 14 конкретных правил |
| `<COMPLETION_FORMAT>` | Формат report_completion и grounding_refs |
| `<TASK>` | Текст задачи (в user message) |
