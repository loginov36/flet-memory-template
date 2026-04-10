# Flet Project Template с системой памяти

Шаблон для разработки приложений на Python + Flet.
Включает автоматическую систему памяти на базе claude-memory-compiler.

## Быстрый старт

1. Скопируй папку шаблона
2. Открой в Claude Code
3. Отредактируй CLAUDE.md — опиши свой проект в разделе "Контекст"
4. Начинай разрабатывать — система памяти заработает автоматически

## Структура

```
my-project/
├── RAF/              # внешние документы для обработки
├── daily/            # логи сессий (автоматически)
├── knowledge/        # база знаний (автоматически)
│   ├── index.md
│   ├── concepts/
│   ├── connections/
│   └── qa/
├── hooks/            # хуки Claude Code
├── scripts/          # compile.py, query.py, lint.py
├── AGENTS.md         # спецификация компилятора
├── CLAUDE.md         # инструкции (редактировать под проект)
└── README.md
```

## Команды

```bash
uv run python scripts/compile.py         # компилировать знания
uv run python scripts/query.py "вопрос"  # спросить базу
uv run python scripts/lint.py            # проверить базу
```

## Как работает память

```
Каждая сессия → hooks/session-end.py → daily/YYYY-MM-DD.md
                                      ↓
                              scripts/compile.py
                                      ↓
                           knowledge/concepts/*.md
                                      ↓
                    следующая сессия: агент знает контекст
```

## Первое использование для нового проекта

1. Открой CLAUDE.md и заполни раздел "Контекст проекта"
2. Начни первую сессию — опиши агенту что будешь строить
3. После закрытия сессии запусти: `uv run python scripts/compile.py`
4. Со второй сессии агент уже помнит контекст
