# Armenian Learn — правила для агентов

## Стек
- Один файл index.html, без сборки и npm
- Tailwind CSS 4 + DaisyUI 5 через CDN
- Vanilla JS, данные в массиве W, прогресс в localStorage

## Правила
- Не менять данные слов без явной задачи
- Не добавлять внешние библиотеки и шрифты кроме уже подключённых
- Кодировка UTF-8, армянский текст выводить как есть
- Меняй только файлы и функции, указанные в текущей задаче
- Не переписывать весь файл, если нужна правка одной функции

## Память проекта
- Текущий статус: HANDOFF.md
- Задачи: openspec/changes/armenian-words/tasks.md
- OpenSpec: openspec/specs/, openspec/changes/, openspec/config.yaml, .cline/skills/, .clinerules/
- Перед началом прочитай эти два файла, после работы обнови HANDOFF.md

## OpenSpec
Для незначительных правок править `index.html` прямо. Для новых функций использовать OpenSpec:
1. `/opsx:propose` — создать change с proposal.md и tasks.md.
2. Согласовать с пользователем.
3. `/opsx:apply` — реализовать задачи по одной.
4. `/opsx:sync` — слить дельта-спеки в openspec/specs/armenian-learn/spec.md.
5. `/opsx:archive` — перенести change в openspec/changes/archive/.
