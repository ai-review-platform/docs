# AI Review Platform — Documentation

Центральная документация AI Review Platform. Репозиторий содержит системные решения,
бизнес-процессы и материалы, которые относятся сразу к нескольким репозиториям.

Диаграммы архитектуры: [diagrams](diagrams/).

## Статус документации

Документация находится в стадии формирования. Часть материалов описывает целевое
поведение и помечается как проектирование (Design), а не как реализованная
функциональность.

На текущем этапе:

- frontend имеет рабочую инфраструктуру, локализацию и CI, но бизнес-функциональность ещё не реализована;
- backend содержит Go-скелет, точку входа и архитектурные проверки, но HTTP API, базу данных и бизнес-логику ещё не содержит;
- общие CI workflows и actions находятся в репозитории `pipeline`;
- API-контракт и схема базы данных пока не зафиксированы.

## Репозитории

| Репозиторий | Ответственность | Документация |
| --- | --- | --- |
| `docs` | Системная архитектура, бизнес-процессы и сквозные решения | Этот репозиторий |
| `frontend` | React-приложение на TypeScript и Vite | [`frontend/README.md`](https://github.com/ai-review-platform/frontend/blob/main/README.md), [архитектура frontend](https://github.com/ai-review-platform/frontend/blob/main/docs/architecture.md) |
| `backend` | Go-сервис и серверная бизнес-логика | [`backend/README.md`](https://github.com/ai-review-platform/backend/blob/main/README.md), `backend/docs/architecture.md` |
| `pipeline` | Общие GitHub Actions, кэширование и quality gates | [`pipeline/README.md`](https://github.com/ai-review-platform/pipeline) |

## Разделы

- [`DOCUMENTATION_MAP.md`](DOCUMENTATION_MAP.md) — навигация по документации, источники истины и статусы материалов;
- [`flows/authentication.md`](flows/authentication.md) — целевой сценарий аутентификации;
- [`guidelines/testing-principles.md`](guidelines/testing-principles.md) — общие принципы тестирования;
- [`guidelines/testing-guidelines.md`](guidelines/testing-guidelines.md) — тестирование React с Vitest, React Testing Library и Playwright.

## Правило размещения

Системные решения и процессы, общие для нескольких частей продукта, хранятся здесь.
Правила и инструкции, зависящие от конкретного исходного кода или инструмента,
остаются в соответствующем репозитории.

До появления реализованного API, схемы данных или deployment-процесса документация
не должна описывать их как готовые возможности.
