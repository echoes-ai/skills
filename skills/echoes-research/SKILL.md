---
name: echoes-research
description: Query Echoes customer-feedback data. Use whenever the user asks what customers are saying, complaining about, or asking for; or names Echoes. Read this BEFORE calling any Echoes MCP tool.
---

# Research Echoes customer feedback

Echoes holds imported customer feedback as **posts**, tagged with themes, sentiments and
painpoints, and sliced by filters the workspace owner imported.

Each tool documents its own arguments and return shape. What follows is what those
descriptions cannot tell you: the order to call them in, what the filters actually mean,
and where they might mislead you.

## 1. Follow the workflow in order

1. `list_workspaces` — get the workspace id. It is an 8-character opaque string.
   Never guess or reuse one from memory. If it returns more than one workspace and the
   request does not say which, **ask the user** — list the names and let them choose.
   Do not pick for them: every other tool is scoped to one workspace.
2. `list_filters` — the map of the workspace.
   Call it before building any filtered query, even if you think you know the filter.
3. `count_posts` — size the query before reading it. It narrows the same way `get_posts` does, and is cheaper.
4. `get_posts` — read what customers actually said.

Skipping step 2 is the single most common cause of a failed query.

## 2. Never invent a UUID

Every identifier comes from a discovery tool. If you did not read a UUID out of a
tool response in this conversation, you do not have it — go get it.

## 3. Put each identifier in its own argument

Themes, functions, journey points, datasets and painpoints each have a dedicated
argument, and are rejected if passed as the `filter_uuid` of an imported column instead.
Each argument's own description says where its UUIDs come from — read those rather than
guessing.

A theme group is not a filter of its own: to filter by one, pass the UUIDs of all its
themes in `filters.theme_uuids`. A theme listed under `theme_groups[].themes[]` is not
repeated in `themes[]`, so look in both when hunting for one by name.

## 4. Sentiment is post-level, not theme-level

`filters.sentiments` matches the post, not the theme. A post carries sentiment per
theme. Filtering `sentiments: ["negative"]` keeps every post that is negative on *any*
theme.

## 5. A categorical filter shows only its first 200 values

`list_filters` returns up to 200 values per categorical filter, with the real size in
`total_values_count`. When those two differ you are looking at a partial list, so a value
missing from it tells you nothing — and never guess a spelling, because values are matched
exactly. Use `value_prefix` to search the full set and get the exact string back.

## 6. Count before you read

On a broad question, call `count_posts` first:

- Small count → fetch and read the posts.
- Large count → narrow with more filters, or split the question by theme or dataset.

`total_count - empty_count` is how many of those posts have anything readable in them —
size the work by that number, and report it rather than `total_count` when the gap matters.
Those empty posts are still returned by `get_posts` and still take up room in a page, so a
page can carry fewer readable posts than it has posts.

Do not paginate through thousands of posts to answer a question a count answers.

## 7. Paginate with the cursor

`get_posts` returns `next_cursor`. Pass it as `after` for the next page. No `next_cursor`
means you have reached the end. Same pattern on `list_filters` when paging one categorical
filter's values.

Never infer a total from the size of one page — that is what `count_posts` is for.

## 8. Answer from the data

- Attribute every number to `count_posts`, not to how many posts you happened to fetch.
- Say which filters produced the result, so the user can check your slice.
- Bookmark collections are hand-curated by people, not a filter over the workspace —
  treat them as somebody's deliberate selection.
