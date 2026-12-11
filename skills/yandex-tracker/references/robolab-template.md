# ROBOLAB issue defaults

Use these defaults for the vkusvill `ROBOLAB` queue. Edit this file to change the defaults or override them in an individual request. Keep the exact Tracker values shown in code formatting.

| Field | Default |
| --- | --- |
| Summary and description | Use `summary` and `description`. Use the user's text when provided. Draft either field from the stated goal and context when needed. |
| Assignee | Use the requester. If they own the current connection, get their `trackerUid` or `cloudUid` from `GET /v3/myself`. If the connection belongs to a different account, resolve the requester from trusted context or clarify. Resolve a named assignee by name, login, or email. If multiple accounts match, ask which one to assign. |
| Initial status | Open (`Открыт`). Use Backlog (`Беклог`) when explicitly requested. |
| Followers | Include `followers` when the user names people to add. |
| Primary project | `Ровер - автономный робот доставщик`. Send `"project":{"primary":29104}`. Leave secondary projects empty. |
| Linked goals | Leave empty. |
| Tags | Read `GET /v3/queues/ROBOLAB/tags` and choose existing tags that fit the issue. If none fit, leave the field empty and report that no tags matched. If the catalog is unavailable, report that it could not be checked. |
| Boards | Send `"boards":[3206,4652,5892]` for `Проекты лаборатории робототехники`, `Доска проекта Ровер - автономный робот доставщик`, and `Проекты стрима Миля`, respectively. |
| R&D category | `nioktr` is `ОКР`. |
| R&D subject | `nioktrFacility` is `Технология автономной навигации мобильных платформ в условиях неструктурированной среды`. |
| Sprint | Use the current active sprint on board `3206` by default. |
| Team | `team` is `Команда Навигация`. |
| Customer | `customer` is `Апаршев Дмитрий Александрович` and `customerMail` is `dit@vkusvill.ru`. |

Fetch the current sprint at creation time through `GET /v3/boards/{boardId}/sprints`. Select the unarchived sprint with status `in_progress`. Use the board the user names when specified. If that board has multiple active sprints or none, clarify the selection before creating the issue. Send the live sprint ID in `sprint` as `[{"id":"SPRINT_ID"}]`.

Send the five custom fields (`nioktr`, `nioktrFacility`, `team`, `customer`, and `customerMail`) as top-level strings. Reread the issue after creating it to verify the status, assignee, primary project, boards, sprint, and custom fields. Return the issue link and report any differences.

When adding a comment, pass `isAddToFollowers=false` to keep the author from being subscribed automatically. Use `true` when the user asks to subscribe.

[Issue field formats](https://yandex.ru/support/tracker/ru/api/issues/request-fields), [queue tags](https://yandex.ru/support/tracker/ru/api/queues/get-tags), [board sprints](https://yandex.ru/support/tracker/ru/api/boards/get-sprints).

## Robotics lab workflow

Board `3206` is the robotics lab project board. Its workflow is **Backlog (optional) → Open → In Progress → Review → Merged → Closed**.

After creation, verify the actual status. The default target is Open (`Открыт`). When the user asks for Backlog (`Беклог`), use the `backlog` status. If the task starts in another status, execute an available transition to the target and reread the issue. If that transition is unavailable, report the actual status and available transitions.

The Merged column (`Влито`) maps to Testing (`Тестирование`, key `testingRightNow`). When closing an issue from Review (`Ревью`), transition to Testing first and verify it. Fetch the issue's available transitions again, then close it and verify the final status. If the issue is already in the Merged column, start with the transition to Closed. Requests to move an issue into In Progress or Review end at the requested stage.

On other boards, fetch `GET /v3/boards/{boardId}/columns` and compare the column mappings with `GET /v3/issues/{key}/transitions`. Follow that board's workflow. If the requested column or transition is unavailable, report what is available and clarify the next step when needed.
