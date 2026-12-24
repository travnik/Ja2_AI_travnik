# Правила работы с репозиторием (JA2 1.13 r7609 + AI)

Этот проект представляет собой модификацию на базе **Jagged Alliance 2 v1.13 (сборка 7609 + AI от Seven)**, компилируемую в **Visual Studio 2022**.

## Обязательные источники правды

Перед работой используй документы из папки `docs/` (единый канон; не дублируй их текст в других файлах):

| Файл | Когда читать обязательно |
|---|---|
| `docs/CODING_GUIDELINES.md` | Перед написанием или любой правкой кода. Канон архитектуры (4-Tier Rule), диалекта C++03/C++14, работы с legacy-кодом, savegame и `.vcxproj`. |
| `docs/REFACTORING_GUIDELINES.md` | При явном рефакторинге существующего legacy-кода (перевод C++03 → C++14). |
| `docs/JA2_LANDMINES.md` | Перед PR-ревью, баг-хантингом и правкой перечисленных подсистем (Tile Engine, savegame/`m_*.dat`, team turns, item pool, strategic AI, профили, кодировки/BOM). |
| `docs/AGENTS.md` | Расширенные workspace-инструкции (границы поиска, MCP-инструменты, детали build/analysis-workflow). |

`docs/CODING_GUIDELINES.md` и `docs/REFACTORING_GUIDELINES.md` также подключены автоматически через `opencode.jsonc`.

## Обязательные правила для любого кода

1. **Совместимость с версией 7609+AI:** Используй только API, структуры и типы данных (`INT8`, `UINT16`, `INT32`, `BOOLEAN`, `STR16`), существующие в этой кодовой базе. Не используй классы из ревизий r8000+.
2. **Пропорциональная изоляция (4-Tier Rule):** Выбирай минимальный уровень изоляции по `docs/CODING_GUIDELINES.md` §1 — inline-правка в legacy-функции, файловый `static`-хелпер, `namespace` в отдельном `.h`/`.cpp` или полноценный `class`. Не плоди микpофайлы и не создавай «фейковые классы» из одних `static`-методов.
3. **Декомпозиция:** Разбивай большие методы на более мелкие логические функции с понятными именами.
4. **Без магических чисел и строк:** Выноси все внутренние значения, лимиты и ключи в `const` / `constexpr` или `enum`. Балансные коэффициенты выноси в `.ini`.
5. **Комментарии в коде:** Все комментарии к своим правкам начинай строго с префикса `// travnik:`. В Lua — `-- travnik:`. Не перетегируй чужие комментарии (`// sevenfm:`, `// Flugente:` и т.д.). Тег `// author:` в `docs/CODING_GUIDELINES.md` §4 — это шаблон; в этом репозитории автором является `travnik`.
6. **Формат INI-файлов:** Комментарии к параметрам в `.ini` размещай только на новой строке перед параметром (через `;`). Никогда не пиши комментарии в той же строке после значения.
7. **Целостность проекта и сохранений:** При добавлении полей в игровые структуры (`SOLDIERTYPE`, `OBJECTTYPE` и др.) обязательно обновляй функции `Save` / `Load`. При создании новых `.h`/`.cpp` файлов регистрируй их в `*_VS2022.vcxproj` и `*_VS2022.vcxproj.filters` (см. `docs/CODING_GUIDELINES.md` §5).
8. **Кодировка комментариев:** файлы с русскими комментариями сохраняй в **UTF-8 без BOM** (как в `Feature/ContainerLoot`); не смешивай cp1251 и UTF-8 в одном файле. Не добавляй BOM в legacy-файлы и не удаляй BOM из `Utils/_*Text.cpp` / файлов с не-ASCII `L"..."`. Перед завершением задачи запускай `python docs/check_comment_encoding.py <изменённые файлы>` — он проверяет и отсутствие mojibake (список маркеров задан в самом скрипте).

---

# Workspace Instructions for AI Agents

## 1. Mandatory Coding Standard
- Before writing or modifying any code, read and strictly follow `docs/CODING_GUIDELINES.md`.
- If explicitly asked to refactor existing legacy code, read and follow `docs/REFACTORING_GUIDELINES.md`.
- Before PR reviews and bug hunts, consult `docs/JA2_LANDMINES.md`.
- **Summary of non-negotiable rules:**
  - **Proportional Isolation (4-Tier Rule — see `docs/CODING_GUIDELINES.md` §1):**
    1. **Inline legacy edit (≤ ~20–30 lines):** Localized bugfix or single-use logic in an existing legacy function (C++03 style).
    2. **File-local `static` helper (or existing domain file):** Small helper (~15–80 lines) reused inside one legacy `.cpp`, or an addition that naturally belongs to an existing focused domain file (e.g., `SoldierUtils.cpp`, `TacticalActionHandlers.cpp`).
    3. **Separate `.h`/`.cpp` with a named `namespace` (ISO C++14):** Standalone feature or cross-subsystem helper module whose API is a group of functions with no per-instance state (hide internal helpers/state in an anonymous `namespace` in the `.cpp`; **do not** create all-`static` "fake classes").
    4. **Separate `.h`/`.cpp` with a real C++ `class` (ISO C++14):** Only when you need instantiated objects (multiple instances, scoped multi-phase execution context, RAII, or polymorphism/inheritance). Avoid splitting small features into premature micro-files.
  - Keep all edits in existing legacy files strictly ISO C++03 (`NULL`, legacy typedefs, no `auto`/`nullptr`/lambdas/new STL headers).
  - Never add new global variables or free functions in the global namespace (use a named `namespace` or `class` for new cross-file APIs, an anonymous `namespace` in a new `.cpp`, or file-local `static` in a single legacy `.cpp`).
  - Mark behavioral/logic changes, bugfixes, and feature hooks in existing legacy files with `// travnik: description` (or `// travnik: begin` / `// travnik: end`). Do **not** add tombstone or noise comments for pure deletions, dead-code removal, mechanical `#include` edits, or moving existing declarations into headers (git history tracks those).
  - When an AI agent creates a git commit automatically (or a commit is significantly AI-authored), append an AI attribution tag to the first line of the commit message—such as `(by AI)`, `(by Gemini)`, `(by Claude)`, `(by Codex)`, or `(co-authored with AI/Claude)`—so AI-authored commits are clearly identifiable in `git log`.
  - Only modify `*_VS2022.vcxproj` and `*_VS2022.vcxproj.filters` to register newly created `.h` and `.cpp` files—never change compiler or project settings.
  - Save source files with Russian comments as UTF-8 **without BOM** (matching `Feature/ContainerLoot`); never add a BOM to existing legacy files and never strip the UTF-8 BOM from `Utils/_*Text.cpp` or files with non-ASCII `L"..."` literals. Never mix cp1251/cp1252 and UTF-8 in one file. Before finishing, run `python docs/check_comment_encoding.py <files>` and ensure there is no mojibake in comments.

---

## 2. Repository Search & Context Boundaries
This repository is a large (~1.12M LOC) legacy C/C++ project. To avoid wasting context tokens and slowing down searches:
- **Always scope file searches (`grep`, symbol lookup, directory listing)** to the specific module directories relevant to the active task or feature specification.
- **Do NOT scan or read unrelated subsystems** (such as UI/front-end screens, map/world editors, multiplayer networking, low-level platform/graphics wrappers, or third-party external libraries) unless explicitly instructed by the user.
- When inspecting simulation headers for struct layouts or function signatures, read only the specific declarations needed rather than dumping entire large files into context.

---

## 3. Execution & Build Workflow
1. **Plan First, Code in Phases:** Break implementation into small, logical phases (e.g., class interface & scoring -> state execution -> legacy hook injection).
2. **Verify Compilation Continuously:** After completing each phase, build the VS2022 solution and resolve all compiler errors and warnings before moving to the next phase. For C++ changes use MSBuild on `ja2_VS2022.sln` (see also the build step in `.opencode/skills/ja2-dev/SKILL.md`).
3. **Never Guess Legacy Signatures:** Always verify exact struct fields, enum values, macro definitions, and function signatures in existing headers before writing hook calls.
4. **Preserve Side-Effect Safety:** Verify whether existing legacy functions mutate global buffers or entity state before calling them inside evaluation loops.
