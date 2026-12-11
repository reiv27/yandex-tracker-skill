# Repository instructions

- Start with [SKILL.md](skills/yandex-tracker/SKILL.md) when changing Tracker behavior. Use the [connection guide](skills/yandex-tracker/references/access.md) for authentication and MCP setup.
- Keep organization-specific fields, boards, sprint selection, and workflow rules in the [ROBOLAB template](skills/yandex-tracker/references/robolab-template.md). Preserve exact Tracker labels, field keys, and configured IDs when editing English prose.
- Use placeholders for tokens and client secrets. Use placeholder organization IDs in generic setup examples. Keep real credentials in local environment variables or a secret store.
- Check local Markdown links and the skill frontmatter after editing. Use the bundled skill validator when available. Verify affected operations against the documented API or a simulated response. Live issue changes require a specific user request.
- Write commit messages in English with `NEW:`, `UPD:`, or `FIX:` prefixes. Keep commit messages, pull requests, and repository documents free of agent attribution.

## vkusvill organization

These settings apply to the vkusvill Yandex Cloud organization connected to Tracker.

| Field | Value |
| --- | --- |
| Display name | `vkusvill` |
| Technical name | `aa8ew4af8xc8z1bh` |
| Organization ID | `bpfr3e6s3jut0t8hru17` |

Set `TRACKER_ORGANIZATION_ID` to the organization ID and send it as `X-Cloud-Org-ID`. The technical name is listed for reference.

## Troubleshooting

- **OAuth returns `400 Unknown client_id`.** Use the current `ClientID` from the app's settings under the account that registered it. Check whether the app is still present before retrying the authorization URL.
- **REST returns `401` or `403`.** Check token validity and its authorization scheme first. Then verify the organization ID and header pair, OAuth scopes, and Tracker permissions. An HTTP `200` from `/v3/myself` verifies identity. Check a known issue separately for read access.
- **REST works, but MCP fails.** Check the `tracker` config and start Codex from the shell with `TRACKER_MCP_AUTHORIZATION` and `TRACKER_ORGANIZATION_ID` exported. A server entry in `/mcp` verifies registration. Read a known issue through MCP to verify access. If MCP restricts a particular issue, check the queue's AI-tool access setting. Follow the [connection guide](skills/yandex-tracker/references/access.md) for the full sequence.
- **A write returns a timeout or an ambiguous response.** Read the issue or journal before retrying to avoid duplicate comments or worklogs. Match transitions to the selected board's actual status mapping and resolve active sprints at execution time.
