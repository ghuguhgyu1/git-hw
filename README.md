# Домашнее задание к занятию «Git» — Artem Pavlucky

Репозиторий создан как fork шаблона Нетологии: [sys-pattern-homework](https://github.com/netology-code/sys-pattern-homework). Основная ветка в GitHub называется `main`, поэтому команды для основной ветки выполняются с `main` вместо `master`.

## Задание 1. Базовая работа с Git

После клонирования проверил состояние `git status`: рабочее дерево чистое. После редактирования README в статусе появился `modified: README.md`. Команда `git diff` показывает изменения, которые ещё не добавлены в индекс; `git diff --staged` до `git add` пустая.

После `git add README.md` изменения находятся в индексе: `git diff` пустой, а `git diff --staged` показывает подготовленную версию файла. Изменения сохранены коммитом и отправлены в `main`.

- Коммит с оформлением решения: [First commit](https://github.com/ghuguhgyu1/git-hw/commit/991c1eb862d4000431caed7fddee2972d52cf085).

## Задание 2. Игнорирование файлов

После создания `.gitignore` команда `git status` показывает его как новый, неотслеживаемый файл. После `git add .gitignore` он отображается в секции staged changes. Правила исключают байткод Python и содержимое директорий `cache`:

```gitignore
*.pyc
cache/
```

Затем файл закоммичен и отправлен в `main`.

- Коммит с правилами исключения: [История main](https://github.com/ghuguhgyu1/git-hw/commit/72a9e264a182c80df47ef7a00e10b2b4871bce08).

## Задание 3. Ветки и слияние

Создана ветка `dev`. В ней файл `test.sh` прошёл несколько изменений, сохранённых отдельными коммитами; ветка осталась в репозитории. Пока шла работа над функцией, в `main` добавлен отдельный `main.sh`. Затем изменения `dev` объединены с основной веткой merge-коммитом.

- Граф веток и коммитов: [Network graph](https://github.com/ghuguhgyu1/git-hw/network).
- История основной ветки: [Commits](https://github.com/ghuguhgyu1/git-hw/commit/c5a0e4ee3b1efd812222d5834852b5701d8ccd89).

