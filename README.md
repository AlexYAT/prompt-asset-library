# Prompt Asset Library (pre-alpha)

Локальная библиотека промтов с JSON-first архитектурой.

## Принцип хранения

`1 prompt = 1 JSON file`

Каждый промт хранится как отдельный self-contained JSON-файл в каталоге `prompts/`.

## Структура проекта

```text
prompt-library/
├─ README.md
├─ meta/
├─ prompts/
└─ registry/
   └─ purpose_registry.json
```

## Purpose Registry

Файл `registry/purpose_registry.json` содержит древовидную классификацию назначений промтов.
Связи между узлами задаются через поля `id` и `parent`.
Корневой узел имеет `parent: null`.
На текущем этапе глубина дерева ограничена 3 уровнями.

## Текущие prompt assets

- `prompts/PRM-001_rag_answer_generator.json` — ответы на вопросы строго по retrieved context без внешних знаний.
- `prompts/PRM-002_content_post_generator.json` — генерация структурированного контент-поста по заданным параметрам.
- `prompts/PRM-003_prompt_refactor_assistant.json` — рефакторинг personal prompt по CLEAR в reusable шаблон.

## Как добавить новый prompt

- Создать новый JSON-файл в `prompts/` по формату `PRM-XXX_slug.json`.
- Заполнить основные поля и содержательные блоки prompt.
- Выбрать валидный `purpose_id` из `registry/purpose_registry.json`.
- Добавить `test_cases` для проверки поведения prompt.

## Статус

Проект находится на стадии pre-alpha, поэтому структура и соглашения могут меняться.
