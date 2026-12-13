# Подключение к Яндекс Трекеру

Для команд в терминале понадобятся Bash и curl. Выбери ключ задачи, которую ты можешь открыть в Трекере. Если у агента уже настроен MCP, начни с чтения этой задачи в шаге 5.

## 1. Получи OAuth-токен

1. В [Яндекс OAuth](https://oauth.yandex.ru/) открой своё приложение. Если создаёшь его впервые, нажми **Создать**, выбери **Для доступа к API или отладки**, укажи название и контактную почту.
2. В разделе **Доступ к данным** добавь `tracker:read` для поиска и чтения. Для создания задач, комментариев, списания времени и переходов добавь `tracker:write`. Если настраиваешь получение токена вручную через веб-платформу, укажи `https://oauth.yandex.ru/verification_code` в поле **Redirect URI**. Сохрани приложение. [Ручная выдача токена](https://yandex.ru/dev/id/doc/ru/tokens/debug-token)
3. Скопируй **ClientID** из карточки сохранённого приложения. Подставь его вместо `CLIENT_ID` в ссылку ниже. Открой ссылку под аккаунтом, от имени которого агент будет работать с Трекером, и подтверди доступ.

```text
https://oauth.yandex.ru/authorize?response_type=token&client_id=CLIENT_ID
```

Полученный токен понадобится на шаге 3. При изменении прав приложения выпусти токен заново. Яндекс отзывает старые токены при изменении запрошенных прав. Если токен попал в чат или открытый файл, отзови доступ приложения в Яндекс ID и получи новый токен. [Доступ к API](https://yandex.ru/support/tracker/ru/api/access), [получение токена вручную](https://yandex.ru/dev/id/doc/ru/tokens/debug-token), [отзыв токенов](https://yandex.ru/dev/id/doc/ru/tokens/token-invalidate)

Для федеративного или сервисного аккаунта Yandex Cloud получи IAM-токен по инструкции Трекера и передавай его как `Authorization: Bearer …`. Ниже показано подключение для OAuth. [Доступ по IAM-токену](https://yandex.ru/support/tracker/ru/api/access)

## 2. Найди ID организации

В Трекере открой [Администрирование → Организации](https://tracker.yandex.ru/admin/orgs) и скопируй значение **Идентификатор** нужной организации. Если есть две карточки, выбери заголовок по типу той карточки, из которой скопировал ID.

| Тип организации | Заголовок | Где ещё найти ID |
| --- | --- | --- |
| Яндекс 360 для бизнеса | `X-Org-ID` | [Кабинет организации](https://admin.yandex.ru/), **Общие настройки → Профиль организации** |
| Yandex Cloud / Yandex Identity Hub | `X-Cloud-Org-ID` | [Дашборд Cloud Center](https://center.yandex.cloud/dashboard), под названием организации |

Если страница недоступна, попроси администратора прислать ID и тип организации. В Cloud Center копируй **Идентификатор**. Техническое название организации выводится отдельно. [Справка Трекера](https://www.yandex.ru/support/tracker/ru/user/cli), [ID организации Yandex Cloud](https://yandex.cloud/ru/docs/organization/operations/organization-get-id)

## 3. Сохрани настройки в `~/.bashrc`

Открой локальный `~/.bashrc` в редакторе и добавь экспорты в конец файла. Подставь токен и ID организации. Если хранишь токен прямо в этом файле, доступ к нему можно ограничить командой `chmod 600 ~/.bashrc`. Если `~/.bashrc` хранится в Git, загружай секрет из приватного файла или менеджера секретов. В примере указан заголовок Yandex Cloud. Для Яндекс 360 задай `TRACKER_ORG_HEADER='X-Org-ID'`.

```bash
export TRACKER_MCP_AUTHORIZATION='OAuth <OAuth-токен>'
export TRACKER_ORGANIZATION_ID='<ID организации>'
export TRACKER_ORG_HEADER='X-Cloud-Org-ID'
```

Если токен уже хранится в `TRACKER_TOKEN`, задай `export TRACKER_MCP_AUTHORIZATION="OAuth $TRACKER_TOKEN"` после строки с токеном. Для обеих проверок нужен полный заголовок с одним префиксом `OAuth `. Примени изменения в открытом интерактивном Bash командой `source ~/.bashrc`.

## 4. Проверь REST API

Замени `TEAM-123` ключом доступной задачи. Команда `bash -ic` загружает `~/.bashrc` в интерактивном режиме и выполняет запросы в том же окружении. Заголовки передаются в curl через стандартный ввод, в выводе видны путь и HTTP-статус.

```bash
bash -ic '
  set +x
  set -e
  : "${TRACKER_MCP_AUTHORIZATION:?}" "${TRACKER_ORG_HEADER:?}" "${TRACKER_ORGANIZATION_ID:?}"
  tracker_issue_key=TEAM-123
  for tracker_endpoint in myself "issues/$tracker_issue_key?fields=summary,status"; do
    printf "Authorization: %s\n%s: %s\n" \
      "$TRACKER_MCP_AUTHORIZATION" "$TRACKER_ORG_HEADER" "$TRACKER_ORGANIZATION_ID" |
      curl -fsS --header @- --output /dev/null --write-out "$tracker_endpoint → HTTP %{http_code}\n" \
        "https://api.tracker.yandex.net/v3/$tracker_endpoint"
  done
'
```

`HTTP 200` на `myself` подтверждает доступ к аккаунту. `HTTP 200` на запросе задачи подтверждает право чтения этой карточки через REST. [Профиль текущего пользователя](https://yandex.ru/support/tracker/ru/api/users/get-user-info), [чтение задачи](https://yandex.ru/support/tracker/ru/api/issues/get-issue)

## 5. Подключи и проверь MCP в Codex CLI

Добавь или обнови блок `[mcp_servers.tracker]` в `~/.codex/config.toml`. Значения в `env_http_headers` — имена переменных без знака `$`. Ключ заголовка организации должен совпадать со значением `TRACKER_ORG_HEADER`. Ниже пример для Yandex Cloud. Для Яндекс 360 замени ключ `X-Cloud-Org-ID` на `X-Org-ID`.

```toml
[mcp_servers.tracker]
url = "https://mcp.tracker.yandex.net/mcp"
env_http_headers = { Authorization = "TRACKER_MCP_AUTHORIZATION", "X-Cloud-Org-ID" = "TRACKER_ORGANIZATION_ID" }
```

Если правильный ID организации уже задан в `http_headers`, сохрани его там и оставь в `env_http_headers` только `Authorization`. Для OAuth используй полный заголовок из шага 3. Параметр `bearer_token_env_var` формирует заголовок с префиксом `Bearer`. [Настройки MCP в Codex](https://developers.openai.com/codex/mcp/)

При первой проверке или после смены токена запусти Codex в отдельном процессе. Так CLI получит экспорты из `~/.bashrc`, даже если общий фоновый процесс запустился раньше.

```bash
bash -ic 'exec codex --no-daemon'
```

Чтобы продолжить существующий диалог, выполни `bash -ic 'exec codex resume --no-daemon'` и выбери его из списка. Если в `codex --help` отсутствует `--no-daemon`, закрой прежний клиент и запусти `bash -ic 'exec codex'`.

В Codex открой `/mcp` и найди `tracker`. Яндекс отдаёт список инструментов ещё до проверки токена. Затем подставь ключ из шага 4 и отправь агенту запрос.

```text
$yandex-tracker Через встроенный MCP tracker прочитай TEAM-123 и верни название и статус.
```

Подключение подтверждено, когда встроенный `get_issue` вернул фактические название и статус. В другом MCP-клиенте укажи тот же URL и заголовки в настройках клиента и выполни ту же проверку чтения. [Настройка MCP для разных клиентов](https://www.yandex.ru/support/tracker/ru/user/mcp-server)

## Если подключение не работает

| Симптом | Что проверить |
| --- | --- |
| OAuth возвращает `400` с сообщением «Неизвестно приложение с таким client_id» | Открой карточку приложения под аккаунтом, на котором оно зарегистрировано. Скопируй `ClientID` заново и собери ссылку. Если приложения нет под этим аккаунтом, проверь, кто его зарегистрировал, или создай новое. |
| REST возвращает `401` | Проверь, что токен актуален и передан с префиксом `OAuth `. После изменения разрешений получи новый токен. |
| REST возвращает `403` | Проверь пару «тип заголовка и ID организации», OAuth-права и права аккаунта в очереди. |
| `myself` возвращает `200`, но карточка не открывается | Проверь ключ задачи и попробуй открыть её в веб-интерфейсе под тем же аккаунтом. |
| В `/mcp` отсутствует `tracker` | Проверь имя секции, URL в конфигурации клиента и запуск по шагу 5. |
| REST читает задачу, а встроенный MCP возвращает `401 authorization-required` | Сделай контрольный запрос ниже. Если он читает задачу, проверь имя переменной `TRACKER_MCP_AUTHORIZATION` в конфиге и перезапусти клиент с экспортами по шагу 5. Затем повтори чтение внутри клиента. |
| MCP возвращает `403 Organization is not available, not ready or not found` | Сверь ID и точное имя заголовка организации в конфиге клиента с шагом 2. |
| MCP возвращает ключ задачи и `restricted` | Очередь ограничивает доступ для ИИ-инструментов. Проверь подключение на задаче из очереди, где чтение разрешено. |

[Яндекс OAuth](https://yandex.ru/dev/id/doc/ru/tokens/debug-token), [диагностика MCP Трекера](https://www.yandex.ru/support/tracker/ru/user/mcp-server)

### Контрольный запрос к MCP из терминала

В интерактивном Bash из шага 3 замени `TEAM-123` ключом той же задачи. Запрос вызывает `get_issue` на MCP-сервере Яндекса с заголовками из этого терминала.

```bash
set +x
curl -sS --header @- \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_issue","arguments":{"issue":"TEAM-123","fields":["summary","status"],"commentsLimit":0}}}' \
  --write-out '\nHTTP %{http_code}\n' \
  'https://mcp.tracker.yandex.net/mcp' <<HEADERS
Authorization: ${TRACKER_MCP_AUTHORIZATION:?}
${TRACKER_ORG_HEADER:?}: ${TRACKER_ORGANIZATION_ID:?}
HEADERS
```

При успехе ответ содержит ключ, название и статус задачи. Формат `text/event-stream` может добавить перед JSON строку `data:`. Даже при `HTTP 200` результат вызова может содержать `isError: true` и код `401`. В этом случае проверь токен и его префикс в терминале. Успех здесь подтверждает доступ к MCP из Bash. Встроенное подключение проверяется чтением из самого агента.
