# HANDOFF — Armenian Learn

Текущий статус: сайт готов (index.html, 269 слов), первые шесть уровней сложности реализованы.

Решения:
- Стек: один index.html, Tailwind 4 + DaisyUI 5 (CDN), Vanilla JS, localStorage.
- Массив W содержит 269 армянских слов с транскрипцией, переводом и свойством difficulty (1-6). Все слова имеют валидную армянскую графику.
- Распределение по уровням (по частоте/простоте): L1 A1 — 61 слов, L2 A2 — 40, L3 A2/B1 — 50, L4 B1 — 47, L5 B2 — 39, L6 C1/C2 — 32. Всего 269 слов.
- Прогресс хранится в localStorage: ключ armenian-learn-v1 (все изученные индексы), armenian-learn-level-v1 (текущий уровень), armenian-learn-level-N-v1 (прогресс по каждому уровню N=1..6).
- Карточка переворачивается при клике; «Знаю» засчитывает слово, «Ещё учу» — пропускает.
- Селектор уровней с 6 кнопками (A1 → C1/C2), карточки прогресса по каждому уровню, общий прогресс-бар.
- Переключение уровня сбрасывает индекс текущего слова на 0 внутри уровня.
- Фильтрация слов по текущему уровню в render()/markKnown()/markLearn()/next().

OpenSpec:
- Spec: openspec/specs/armenian-learn/spec.md.
- Config: openspec/config.yaml (core profile, tool cline).
- Archive: openspec/changes/archive/.
- Cline SKILLS: .cline/skills/openspec-{propose,explore,apply-change,update-change,sync-specs,archive-change}/SKILL.md.
- Cline RULES: .clinerules/rules/openspec-core.md и .clinerules/workflows/opsx-{propose,apply,archive}.md.

Следующий шаг: использовать /opsx:propose для новой задачи, согласовать, /opsx:apply, /opsx:sync, /opsx:archive. Для мелких правок — прямо в index.html по правилам AGENTS.md.
