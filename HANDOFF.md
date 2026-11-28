# HANDOFF — Armenian Learn

Текущий статус: сайт готов (index.html, 31 слово), первый коммит 03f118d. Добавлена функциональность OpenSpec (specs, changes, config, Cline SKILLS + RULES).

Решения:
- Стек: один index.html, Tailwind 4 + DaisyUI 5 (CDN), Vanilla JS, localStorage.
- Массив W содержит 31 армянское слово с транскрипцией и переводом.
- Прогресс хранится в localStorage под ключом armenian-learn-v1 (массив изученных индексов).
- Карточка переворачивается при клике; «Знаю» засчитывает слово, «Ещё учу» — пропускает.

OpenSpec:
- Spec: openspec/specs/armenian-learn/spec.md.
- Config: openspec/config.yaml (core profile, tool cline).
- Archive: openspec/changes/archive/.
- Cline SKILLS: .cline/skills/openspec-{propose,explore,apply-change,update-change,sync-specs,archive-change}/SKILL.md.
- Cline RULES: .clinerules/rules/openspec-core.md и .clinerules/workflows/opsx-{propose,apply,archive}.md.

Следующий шаг: использовать /opsx:propose для новой задачи, согласовать, /opsx:apply, /opsx:sync, /opsx:archive. Для мелких правок — прямо в index.html по правилам AGENTS.md.
