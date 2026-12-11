# Навык для Яндекс Трекера

Навык `$yandex-tracker` ищет, читает и создаёт задачи, редактирует поля, добавляет комментарии, списывает время и выполняет переходы между статусами. Он работает через MCP или REST API с правами твоего аккаунта в Трекере.

## Совместимость с агентами

Навык можно использовать с любым агентом, который может прочитать `SKILL.md` и файлы из `references/` и обращаться к Трекеру через MCP или REST API. [Формат Agent Skills](https://agentskills.io/specification)

- Если клиент поддерживает Agent Skills, установи целиком папку `skills/yandex-tracker/` по правилам этого клиента. Например, в Claude Code помести её в `~/.claude/skills/yandex-tracker/` и вызови `/yandex-tracker`. [Навыки в Claude Code](https://code.claude.com/docs/en/skills)
- Без поддержки Agent Skills укажи агенту путь к [SKILL.md](skills/yandex-tracker/SKILL.md) и попроси прочитать связанные файлы из `references/`.
- Для доступа к задачам подключи официальный MCP-сервер в настройках своего клиента или используй REST API из терминала. Каждый пользователь подключается со своим токеном и ID организации. Доступ определяется правами его аккаунта в Трекере. [Примеры настройки MCP для разных клиентов](https://www.yandex.ru/support/tracker/ru/user/mcp-server#primery-podklyucheniya)

## Установка в Codex

Выполни из корня локальной копии репозитория:

```bash
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/skills/yandex-tracker" "$HOME/.agents/skills/yandex-tracker"
```

Codex читает навык по этой ссылке. Если по этому пути уже есть установка, сначала проверь, куда она указывает. Если навык не появился в списке после установки, перезапусти Codex. [Как Codex находит навыки](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## Подключение

Пройди [пошаговую инструкцию](skills/yandex-tracker/references/access.md). Она ведёт от получения OAuth-токена и ID организации до проверки REST API и запуска Codex с MCP. Начни с чтения одной доступной задачи. После проверки можно выполнять операции записи, если приложению выдано право `tracker:write`.

```text
$yandex-tracker Покажи задачи, назначенные на меня.
```

## Шаблон ROBOLAB

Чтобы изменить исполнителя по умолчанию, проект, доски, выбор спринта, поля или порядок переходов, отредактируй [шаблон ROBOLAB](skills/yandex-tracker/references/robolab-template.md). Параметры конкретного запроса имеют приоритет над шаблоном.

[Инструкции навыка](skills/yandex-tracker/SKILL.md)
