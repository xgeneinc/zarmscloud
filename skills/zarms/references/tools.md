# ZARMS MCP tools

Tool schemas (parameters, enums) come from the MCP server itself; read them from the tool list. This table only says when to use each tool.

| Area     | Tool                                                                 | Use for                                                                                     |
| -------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Schema   | `describe_collections`                                               | Built-in and custom field keys, types, required flags. Call before touching custom fields   |
| Schema   | `list_field_definitions`                                             | Custom field definitions in detail                                                          |
| Records  | `get_record`, `set_custom_fields`                                    | Read a record; set custom field values                                                      |
| Search   | `search`                                                             | Keyword search across cards, boards, members and tags in one call (no AI, no credits). Each hit has `path` and `url`. Use `types` to narrow |
| Search   | `semantic_search`                                                    | Find by meaning from a question (ZARMS AI, **consumes ZARMS Credits**, see `creditsUsed`). Only when keyword / condition search fails. Fails with a `hint` if the team setting 「MCPでZARMS AIを利用する」 (`mcpAiEnabled`) is off, the plan has no AI, or credits run out |
| Boards   | `search_boards`, `get_boards`                                        | Find boards and read them (`include: ["report"]` adds the AI report and forecast)           |
| Boards   | `create_board`, `update_board`, `duplicate_board`                    | Create, rename or copy a board                                                              |
| Cards    | `search_cards`                                                       | Filter by text, board, status, priority, person, ball holder, overdue, dates, custom fields |
| Cards    | `get_cards`                                                          | Details for one or more cards (`cardIds` accept ids, card URLs and `#123`): steps, comments, Drive links, document copy as `documentBody.markdown` (Markdown), advice. `include: ["tools", "predecessors"]` adds tools and predecessor cards |
| Cards    | `create_cards`, `update_card`                                        | Create (always an `items` array, even for one card; `boardId: null` is My Board) or edit. Optional `description` fills a Google Doc after creation |
| Cards    | `update_card` (`bodyEdits`, `bodyAppend`)                            | Edit the card's Google Doc body: `bodyEdits: [{oldText, newText}]` replaces one match inside a single paragraph (read from the live doc, not the copy); `bodyAppend` (Markdown) appends, or creates the body if there is none. Not combinable with `body`. Check `warnings` (`body_edit_not_found` etc.) |
| Cards    | `update_card` (`status`), `move_card`                                | Change status (this also moves the ball); move between boards or positions                  |
| Cards    | `update_card_predecessors`                                           | Add or remove predecessor cards (`add` / `remove`)                                          |
| Cards    | `set_card_archived`                                                  | Tidy up (no delete). `archived: true` needs `confirmCardName`; undo with `undoOperationId`  |
| Cards    | `duplicate_card`, `set_card_following`                               | Copy; follow or unfollow                                                                    |
| Comments | `list_comments`, `get_comment`, `add_comments`, `update_comment`     | Conversation on a card (`add_comments` takes a `comments` array, even for one)              |
| Comments | `set_comment_archived`, `delete_comment`                             | Hide or restore (`archived`); remove. `delete_comment` is irreversible, confirm first       |
| People   | `list_members`, `list_directory_members`                             | Team members and their user ids (`userIds`); the directory, incl. people not yet signed in (`memberIds`) |
| People   | `set_member_boards`                                                  | Which boards a member can see                                                               |
| Me       | `get_me`                                                             | The connected user, and `access`: `readOnly`, `unavailableTools` with reasons, `notices`. Check it before trying writes |
| Settings | `get_settings`, `update_settings`                                    | `scope`: team (Owner/Manager only), notifications (your own), inbound_email (your My Board email intake) |

MCP resources (read only when needed): `zarms://docs/custom-field-filters` (`customFieldFilters` syntax), `zarms://docs/migration` (moving from Notion / Trello), `zarms://docs/daily-work` (answering "today's work / progress").

Where a tool takes a user id (`assigneeUserId`, `processedBy`, `reviewedBy`, `receivedBy`, `createdByUserId`, `mentionToUserId`, absence and workload `userId`), pass `"me"` for the connected user. `search_cards.boardId` also accepts a board name.

Steps (ステップ) are read through `get_cards`. There are no dedicated step tools; steps are edited in the ZARMS app.

REST equivalents live under `https://app.zarms.cloud/api/v1`; see https://app.zarms.cloud/api-docs.
