# Подключение к Яндекс Трекеру

## 1. Получи OAuth-токен

1. Войди в [Яндекс OAuth](https://oauth.yandex.ru/) под аккаунтом, на котором зарегистрировано приложение. Для нового приложения выбери **Для доступа к API или отладки**.
2. В разделе **Доступ к данным** добавь `tracker:read` для поиска и чтения. Для создания задач, комментариев, списания времени и переходов добавь `tracker:write`.
3. Открой карточку приложения и скопируй **ClientID**. Подставь его вместо `CLIENT_ID` в ссылку ниже. Открой ссылку под аккаунтом, от имени которого Codex будет работать с Трекером, и подтверди доступ.

```text
https://oauth.yandex.ru/authorize?response_type=token&client_id=CLIENT_ID
```

Сохрани токен в локальном хранилище секретов или введи его скрыто на шаге 3. При изменении прав приложения выпусти токен заново. Яндекс отзывает старые токены при изменении запрошенных прав. Если токен попал в чат или открытый файл, отзови доступ приложения в Яндекс ID и получи новый токен. [Доступ к API](https://yandex.ru/support/tracker/ru/api/access), [получение токена вручную](https://yandex.ru/dev/id/doc/ru/tokens/debug-token), [отзыв токенов](https://yandex.ru/dev/id/doc/ru/tokens/token-invalidate)

Для федеративного или сервисного аккаунта Yandex Cloud получи IAM-токен по инструкции Трекера и передавай его как `Authorization: Bearer …`. Ниже показано подключение для OAuth. [Доступ по IAM-токену](https://yandex.ru/support/tracker/ru/api/access)

## 2. Найди ID организации

В Трекере открой [Администрирование → Организации](https://tracker.yandex.ru/admin/orgs) и скопируй значение **Идентификатор** нужной организации. Если есть две карточки, выбери заголовок по типу той карточки, из которой скопировал ID.

| Тип организации | Заголовок | Где ещё найти ID |
| --- | --- | --- |
| Яндекс 360 для бизнеса | `X-Org-ID` | [Кабинет организации](https://admin.yandex.ru/), **Общие настройки → Профиль организации** |
| Yandex Cloud / Yandex Identity Hub | `X-Cloud-Org-ID` | [Cloud Center](https://center.yandex.cloud/), под названием организации |

Если страница недоступна, попроси администратора прислать ID и тип организации. В Cloud Center копируй **Идентификатор**. Техническое название организации выводится отдельно. [Справка Трекера](https://www.yandex.ru/support/tracker/ru/user/cli), [ID организации Yandex Cloud](https://yandex.cloud/ru/docs/organization/operations/organization-get-id)

## 3. Проверь REST API

Выполни в Bash. Укажи ключ задачи, которую можешь открыть в Трекере. Токен вводится скрыто, а curl получает заголовок через стандартный ввод. Для Яндекс 360 замени `X-Cloud-Org-ID` на `X-Org-ID`.

```bash
read -rsp 'OAuth-токен: ' TRACKER_TOKEN
printf '\n'
read -rp 'ID организации: ' TRACKER_ORGANIZATION_ID
read -rp 'Ключ доступной задачи: ' tracker_issue_key
export TRACKER_TOKEN TRACKER_ORGANIZATION_ID
export TRACKER_ORG_HEADER=X-Cloud-Org-ID

for tracker_endpoint in myself "issues/$tracker_issue_key?fields=summary,status"; do
  printf '%s → ' "$tracker_endpoint"
  printf 'Authorization: OAuth %s\n%s: %s\n' \
    "$TRACKER_TOKEN" "$TRACKER_ORG_HEADER" "$TRACKER_ORGANIZATION_ID" |
    curl -sS --header @- --output /dev/null --write-out 'HTTP %{http_code}\n' \
      "https://api.tracker.yandex.net/v3/$tracker_endpoint"
done
```

`HTTP 200` на `myself` подтверждает доступ к аккаунту. `HTTP 200` на запросе задачи подтверждает право чтения этой карточки через REST. Оставь терминал открытым для следующего шага. [Профиль текущего пользователя](https://yandex.ru/support/tracker/ru/api/users/get-user-info), [чтение задачи](https://yandex.ru/support/tracker/ru/api/issues/get-issue)

## 4. Подключи MCP в Codex

Добавь или обнови один блок `[mcp_servers.tracker]` в `~/.codex/config.toml`. Ниже конфигурация для Yandex Cloud. Для Яндекс 360 замени ключ `X-Cloud-Org-ID` на `X-Org-ID`. В `env_http_headers` указываются имена переменных окружения.

```toml
[mcp_servers.tracker]
url = "https://mcp.tracker.yandex.net/mcp"
env_http_headers = { Authorization = "TRACKER_MCP_AUTHORIZATION", "X-Cloud-Org-ID" = "TRACKER_ORGANIZATION_ID" }
```

В **том же терминале**, где прошли проверки REST, запусти:

```bash
export TRACKER_MCP_AUTHORIZATION="OAuth $TRACKER_TOKEN"
codex
```

В новой сессии открой `/mcp` и проверь, что там есть `tracker`. Затем попроси `$yandex-tracker прочитай TEAM-123 через MCP`, подставив тот же ключ, который проверял через REST. Подключение подтверждено, когда Codex прочитает задачу через MCP. При запуске из нового терминала загрузи переменные окружения перед запуском Codex. [MCP-сервер Трекера](https://www.yandex.ru/support/tracker/ru/user/mcp-server)

## Если подключение не работает

| Симптом | Что проверить |
| --- | --- |
| OAuth возвращает `400` с сообщением «Неизвестно приложение с таким client_id» | Открой карточку приложения под аккаунтом, на котором оно зарегистрировано. Скопируй `ClientID` заново и собери ссылку. Если приложения нет под этим аккаунтом, проверь, кто его зарегистрировал, или создай новое. |
| REST возвращает `401` | Проверь, что токен актуален и передан с префиксом `OAuth `. После изменения разрешений получи новый токен. |
| REST возвращает `403` | Проверь пару «тип заголовка и ID организации», OAuth-права и права аккаунта в очереди. |
| `myself` возвращает `200`, но карточка не открывается | Проверь ключ задачи и попробуй открыть её в веб-интерфейсе под тем же аккаунтом. |
| В `/mcp` нет `tracker` или MCP возвращает `401`, хотя REST работает | Проверь блок в конфигурации. Запусти новую сессию Codex из терминала с экспортированными `TRACKER_MCP_AUTHORIZATION` и `TRACKER_ORGANIZATION_ID`. Для OAuth первая переменная должна начинаться с `OAuth `. |
| MCP отображается, но отдельные задачи ограничены | Проверь права аккаунта и настройку доступа для AI-инструментов в очереди. |

[Яндекс OAuth](https://yandex.ru/dev/id/doc/ru/tokens/debug-token), [диагностика MCP Трекера](https://www.yandex.ru/support/tracker/ru/user/mcp-server)
