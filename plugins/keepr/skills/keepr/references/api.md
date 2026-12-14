# The keepr API, as the skill uses it

Base URL `https://api.keepr.cloud` unless the user
self-hosts. Every call carries the key:

```
Authorization: Bearer kpr_...
```

## What a key can and cannot do

A key is a credential **for a user**, carrying a subset of that user's
authority — never a new account, never admin.

| | |
| --- | --- |
| scopes | each scope a key can carry, and what it allows, is in the contract's `auth.scopes` (§ 7). A call the key's scopes do not cover is refused with **403**, and `requiredScope` names the one it lacks. This skill never deletes |
| collection allowlist | the key sees only the collections it was created for; everything else answers **404**, exactly as an unshared collection would |
| closed to keys entirely | the surfaces only a person signed in to keepr may use (sharing, keys, deleting a collection and others — the contract's `auth.notes` lists them) refuse a key whatever it holds; no scope fixes it. Send the person to keepr |
| archived collection | readable, but every write answers **403** |

Revoking a key takes effect on the next request.

## 1. Who am I / what can I reach

```bash
curl -s -H "Authorization: Bearer $KEEPR_API_KEY" \
  https://api.keepr.cloud/api/user-info

curl -s -H "Authorization: Bearer $KEEPR_API_KEY" \
  https://api.keepr.cloud/api/collections
```

`user-info` is the profile plus, for a key, an `auth` block — the only way a
key can learn its own authority, because the key-management routes are
session-only:

```jsonc example
{ "email": "ada@example.com", "fullName": "Ada Lovelace",
  "auth": { "kind": "api-key", "scopes": ["read", "write"], "collectionIds": ["65a1…"] } }
```

`collectionIds: null` means every collection the owner can reach. An older
deployment returns no `auth` block at all.

Collections come back with `_id`, `name`, `status`, `myAccess` (the
caller's role in that collection) and, on the account's own **personal
collection**, `kind: "personal"` — the catch-all every account has, and the
right home for a note or a to do the user has not said where to put. The
personal collection is listed first. (`kind` is absent on an ordinary
collection; an older deployment never sends it.)

## 2. What does this collection accept

```bash
curl -s -H "Authorization: Bearer $KEEPR_API_KEY" \
  https://api.keepr.cloud/api/collections/<collectionId>/schema
```

Per card writable here, the **ancestor-flattened** element list — so you never
reconstruct card inheritance yourself — rendered twice from one source:
`elements[]` for reading, and `jsonSchema` (draft-07) per card, which is the
better thing to hand a model composing rows.

```jsonc example
{
  "collection": { "id": "…", "name": "My Books", "allowAttachments": true, "maxSizeMb": 100, "status": "active" },
  "cards": [
    { "id": "…", "key": "book", "name": "Book", "parentCardId": null,
      "elements": [
        { "name": "title", "label": "Title", "dataType": "text-small", "required": true, "isTitle": true },
        { "name": "status", "dataType": "choice", "choices": [ { "value": "reading", "label": "Reading" } ] },
        { "name": "shelf", "dataType": "card-lookup", "lookupCardKey": "shelf", "allowMultiple": false },
        { "name": "added", "dataType": "date", "driven": true }
      ],
      "itemTags": "off",               // "chosen" | "every": this card's items are used as tags here
      "jsonSchema": { "type": "object", "properties": { … }, "additionalProperties": false } }
  ],
  "tags": [                            // the collection's tags — the only ones a row may name
    { "id": "…", "name": "Sci-fi", "path": "Genre/Sci-fi", "parentId": "…",
      "restricted": false, "rule": null, "aliases": ["SF"] }
  ],
  "writeContract": { "maxBatch": 200, "idempotency": "source.externalId", "strictDefault": true,
                     "ingestPath": "/api/collections/<id>/ingest" }
}
```

Nothing is cached server-side — ask right before you write. An element marked
`driven` or `sequence` is written by keepr; never send one. What each element
takes is its type plus its options; the contract's `elementTypes` (§ 7) says,
for every type, what to send, and its `elementOptions` what each option on an
element means.

**`tags`** is the collection's tag vocabulary: its own tags, then the ones of
the collection above it (marked `inheritedFrom`), as far as this key may see
them. `path` is how to name a tag that shares its name with another
(`Genre/Sci-fi`). `restricted: true` — it decides who can see what: only a
manager, signed in to keepr, puts it on or takes it off (a key never can),
and a collection may put it on new items of chosen cards
by itself. `rule: { "strict": true }` — a rule applies it and nothing else may; never
send it. **Items used as tags are never listed** (their names are their items'
titles): a card with `itemTags` other than `off` has them, and
`GET /api/tags/search?q=` (below) finds one by title, to send by id. Private
tags are never listed either — no item carries one.

The schema lists the collection's member cards whatever the key's scope, so a
read-only key uses it too: for element names to query on, the title element,
and each card's resolved `primaryDate`.

## 2a. List items

```bash
curl -s -H "Authorization: Bearer $KEEPR_API_KEY" \
  "https://api.keepr.cloud/api/items?collection_id=<collectionId>&q=status%20%3D%20open&limit=25&skip=0"
```

| param | meaning |
| --- | --- |
| `collection_id` | required with `q`; the collection to list |
| `q` | a KQL filter (`references/kql.md`). Malformed → **400** naming the character position; an unknown element name matches nothing, silently |
| `card_id` | one card by id, exact match (`include_descendants=true` to include its children). `card = <key>` inside `q` does the same by key, descendants included |
| `sort_field` | `primaryDate` (the default — each item's card's primary date), `createdAt`, `updatedAt`, `:title` or `:subtitle` (each record by its title or its subtitle; one with none comes last), or an element name (a bare `title` is an element so named). An unknown value falls back to the default rather than erroring |
| `sort_direction` | `asc` or `desc` (default `desc`) |
| `limit` | page size; keepr says its default and the most a page holds (the pointer under this table). A larger limit is cut to the most, not refused |
| `skip` | offset, default 0 |

**Pages and caps.** Every page size and cap the HTTP doors have is keepr's to
say, not this skill's: the items page, the ids a read resolves, a search, a
comments page, a combined list, an upload request's files and how long its link
works, how large an attachment may be. `keepr_schema` prints them under WHAT KEEPR ENFORCES.

Read them from there rather than assume; a limit above a page's most is cut to
it, never refused, and `skip` pages on.

Sorting happens before paging, and empty values sort last whichever the
direction. The response is a **bare array** of items; the total for the whole
filter — not the page — is the **`X-Total-Count`** header.

```jsonc example
[
  { "_id": "66b2…", "collection_id": "65a1…", "card_id": "75a1…",
    "elements": { "title": "Dune", "author": "Frank Herbert", "rating": 5, "read-on": "2026-01-10" },
    "displayValue": "Dune",              // the item's title, server-computed
    "notes": "…",                        // only when the card's Notes field is on
    "tagIds": ["…"],                     // tags applied by hand (absent when none)
    "tagAutoIds": ["…"],                 // tags a rule applied (absent when none)
    "tagTitles": { "<tagId>": { "kind": "tag", "name": "Sci-fi", "restricted": false },
                   "<itemTagId>": { "title": "Mom", "item_id": "…" } },   // what each is called, as far as this key may see
    "myTags": [ { "tagId": "…", "kind": "tag", "name": "To reread" } ],   // the key owner's own private tags
    "owner": "…", "createdAt": "2026-01-11T00:00:00.000Z", "updatedAt": "2026-01-12T00:00:00.000Z" }
]
```

Tags are ids on the item; `tagTitles` names them. A collection tag's entry is
`{ kind: "tag", name }`; an item used as a tag is `{ title }` — or
`{ unavailable: true }` when this key can no longer read that item. An id with
no entry is a tag this key cannot see the name of. `myTags` are the key
owner's own private tags (only they see them; `fromCollection: true` when the
tag is on the collection rather than the item).

Values come back as keepr stores them: a measurement as `{ value, unit, base }`,
money as `{ amount, currency }` with the amount in **minor units** (divide by
10 to the currency's exponent, `currencies.exponents` in the contract), a
place as an address or `{ address, lat, lng }`. The web
address of an item is `https://keepr.cloud/i/<code>` — its short address, from the
item's `code` (`/c/`, `/d/`, `/t/`, `/e/` and `/f/` do the same for a collection, card,
tag, element set and multi add). An item without a `code` yet keeps its long address,
`https://keepr.cloud/collections/<collection_id>/items/<_id>`, which always works.
`GET /api/codes/{kind}/{code}` turns a code back into an id.

`GET /api/items/count` takes the same filter params and returns `{ "count": n }`.

## 2b. One item, or a batch by id

```bash
curl -s -H "Authorization: Bearer $KEEPR_API_KEY" \
  https://api.keepr.cloud/api/items/<itemId>

curl -s -H "Authorization: Bearer $KEEPR_API_KEY" \
  "https://api.keepr.cloud/api/items?ids=<id1>,<id2>,<id3>"
```

A single fetch returns the item above, or **404** when it is missing or not
readable by this key — the two are indistinguishable on purpose.

The batch form returns the **readable subset**, projected to `_id`,
`collection_id`, `card_id` and `elements` (no `displayValue`, no timestamps, no tags),
in no promised order. Missing, invalid and unreadable ids are **silently
omitted**; there is a cap on the ids (`limits.endpoints.itemsByIds`) and extras are
ignored, an unreadable id still counting toward it. A short answer is
therefore "not readable by this key", never "deleted", and never a reason to
retry.

## 2c. Free-text search

```bash
curl -s -H "Authorization: Bearer $KEEPR_API_KEY" \
  "https://api.keepr.cloud/api/search?q=blue%20bottle&types=items&limit=20"
```

| param | meaning |
| --- | --- |
| `q` | required, at least 2 characters after trimming. Items match the way a list's search box does: the **words** are all required (in any field), each a substring, case and accents aside, a `"quoted phrase"` in order, no stemming; collections and cards match the whole text as one substring. For items, a term has a cap on its length and on its words (`limits.kql.maxSearchLength` and `maxSearchWords` in the contract; `kql.md`, "Limits"); past it `items` comes back empty with `itemsRefused: {code, message}` (a 400 when `types=items`) |
| `types` | comma-separated subset of `collections,cards,items`; default all three |
| `limit` | per bucket (the default and the most are `limits.endpoints.search`). No pagination — search is a jump-off, not a listing |

Each bucket uses exactly the read scope of its own list endpoint. Items are
matched on the tags you can read and the element values a list's
search box reads (text, links, rich text, a phone by its digits, a choice by
its label, a location's address, a number sequence as spelled), and on the
record's subtitle wherever the key is shown it as stored (where its person
reads only part of a collection, a subtitle that can name a linked record is
not searched). Each item carries `displayValue`, `displaySubtitle`
when it has one, `score` and a `snippet` whose `in.kind` is `title`,
`subtitle`, `element` or `tag`. The response has every bucket, empty when not
searched:

```jsonc
{ "query": "blue bottle",
  "collections": [ { "_id", "name", "status", "myAccess" } ],
  "cards":       [ { "_id", "name", "key", "description", "scope", "collection_id" } ],
  "items":       [ { "_id", "collection_id", "card_id", "elements", "notes" } ] }
```

Tags have their own search:

```bash
curl -s -H "Authorization: Bearer $KEEPR_API_KEY" \
  "https://api.keepr.cloud/api/tags/search?q=mom&collection_id=<collectionId>"
```

`{ "results": [ { "kind": "private" | "collection" | "item", "tag": { "_id", "name"?, "path"?, "title"? }, "collection"? } ], "more": false }`
— your private tags, collection tags by name or alias, and **items used as
tags by their item's title** (`kind: "item"`, `tag.title`): that `tag._id` is
what a row's `tags` sends to apply one. `collection_id` narrows it to that
collection (its tags and the ones above it; its items and its sub-collections'); `limit` (the most is `limits.endpoints.tagSearch`) and `skip` page it.

## 2d. Totals, counts and averages — charts

keepr works a total, a count, an average or a breakdown out over every item
(docs/SCHEMA.md "Charts"); `charts.md` says when, and how to build the spec.
A read key may ask (they are POSTs that only read). **Always send
`"grade": "export"`**: an assistant's answer leaves keepr, so it counts only
what the person may export, as an item export would.

```bash
# a question that is not saved
curl -s -X POST -H "Authorization: Bearer $KEEPR_API_KEY" -H "Content-Type: application/json" \
  https://api.keepr.cloud/api/collections/<collectionId>/charts/preview \
  -d '{ "grade": "export", "spec": { "card_id": "<card id>",
        "time": { "on": "filled-on", "range": { "preset": "thisYear" } },
        "measures": [ { "key": "spent", "op": "sum", "element": "cost" } ],
        "groupBy": { "on": "filled-on", "bucket": "month" },
        "show": { "type": "table" } } }'

# the saved charts, then one of them (range is optional: it replaces the chart's own)
curl -s -H "Authorization: Bearer $KEEPR_API_KEY" \
  https://api.keepr.cloud/api/collections/<collectionId>/charts
curl -s -X POST -H "Authorization: Bearer $KEEPR_API_KEY" -H "Content-Type: application/json" \
  https://api.keepr.cloud/api/charts/run \
  -d '{ "runs": [ { "chart_id": "<chart id>", "collection_id": "<collectionId>", "grade": "export",
                    "range": { "preset": "last90d" } } ] }'
```

The preview answers `{ spec, warnings, result }`; the batch `{ ranAt, results: [result] }`.
A `result` carries `grade: "export"` (refuse one that does not), `axis.keys` /
`axis.labels` (the rows; a null label is a time bucket, a range or an hour to
spell yourself), `measures[]`, `values[measure][row][series]`, `totals` (the
Overall row, keepr's own figure — never re-add the rows), `range`, `tz` and
`notes` (`{ code, count, message }` — say them). The `card_id` is an id here:
look it up in the schema. Values are raw: **money in minor units** (divide by
10 to the currency's exponent — `currencies.exponents` in the contract, § 7),
a share 0–1, a measurement in the unit `measures[].unit`
names (a two-part unit like `ft-in` as a decimal of its first part: 5.5 is
5 ft 6 in — `units.twoPart` in the contract; `units.symbols` writes `C` as
°C). A refused
spec is a 400 with `code` and `path` (the part of the spec to fix); otherwise
a 403, a 429 (with `retryAfter`) or a 503, each with a message saying what to
do. What only a run can find — too many bars, a filter naming
something gone, a formula too costly, the time limit — is a **200** whose
`result` is `{ ok: false, error: { code, message } }`, on the preview as in a
batch; a batch's runs carry the spec's refusals, and a chart that is gone,
the same way.

## 3. Write rows

```bash
curl -s -X POST -H "Authorization: Bearer $KEEPR_API_KEY" \
  -H 'Content-Type: application/json' \
  https://api.keepr.cloud/api/collections/<collectionId>/ingest \
  -d '{
    "mode": "create",
    "dryRun": true,
    "strict": true,
    "source": { "system": "assistant-import", "ref": "books.csv" },
    "items": [
      { "card": "book",
        "elements": { "title": "Piranesi", "author": "Susanna Clarke", "rating": 5 },
        "source": { "externalId": "978-1-63557-563-4" } }
    ]
  }'
```

| field | meaning |
| --- | --- |
| `mode` | `create` (default) or `upsert` — upsert keys on `source.externalId`. What an omitted element does on each is the contract's `emptyValue` |
| `dryRun` | validate and resolve everything, write nothing |
| `strict` | default `true`: an unknown or driven element name fails the row. `false` drops it silently |
| `source.system` | namespaces your external ids; required if any row carries an `externalId` |
| `items` | the rows. How many a call takes is `writeContract.maxBatch` in the schema, and its size limit is `limits` in the contract |

A row may carry **`tags`** — the item's tags, by name, alias, path
(`Genre/Sci-fi`) or id, from the schema's `tags`; an item used as a tag goes by
its id. keepr resolves them and **never creates a tag**: a name that is not a
tag there fails the row, one that could be two tags fails with its
`candidates` (send the path), and a private tag fails. On an upsert the list
replaces the item's tags — leave `tags` out to keep them, `[]` takes them off —
except that a restricted tag is always kept. A row that adds or takes off a
restricted tag fails: only the person, in keepr, may. A row that succeeded but
left a tag off (it was deleted meanwhile) carries a `warnings` entry saying
so.

**Always 200.** Read the rows, not the status code:

```jsonc example
{ "runId": "…",
  "summary": { "created": 12, "updated": 3, "skipped": 0, "failed": 1 },
  "rows": [
    { "index": 0, "status": "created", "id": "…", "displayValue": "Piranesi", "externalId": "978-…" },
    { "index": 1, "status": "failed", "externalId": "978-…",
      "errors": [ { "element": "rating", "code": "type", "message": "expected number, got \"n/a\"" } ] } ] }
```

Statuses are `created` · `updated` · `skipped` · `failed`; a dry run says
`would-create` / `would-update` instead. **`skipped` means the stored item
already matched exactly** — re-running an identical import is a no-op.

Rows are independent and processed in order: one bad row fails that row, not
the batch. That is also why a *committed* batch with failures should stop you —
a later row may `$ref` a row that never landed.

### Linking rows to each other

Anywhere an item lookup element takes a value:

```jsonc
{ "card": "book", "elements": { "shelf": { "$ref": "shelf-scifi" } },
  "source": { "externalId": "978-1" } }
```

`{"$ref": "<externalId>"}` resolves against `source.system` — first among rows
already settled in this same request, then the database. **Parents first.** A
plain 24-hex id works too, and an `allowMultiple` element takes an array mixing
both forms. The target's card must be the element's `lookupCardKey` (or a
descendant of it), and must be readable by this key.

A lookup may carry a `filter` in the schema: KQL over the target card's items
(`status = active`) that the picker offers first. To list what it offers, AND
it into `?q=` and send `q_stored=true` when you read the target's items: the
list then reads the filter exactly as the strict gate does (a tag by its id, a
term naming something since removed matching nothing), so name a tag in your
own terms there by its id too. With `strict: true` a record
outside the filter is refused (`itemIds` names it); without it any record of
the card is accepted. A value the item already holds always
saves, even if it has since left the filter.

A dry run writes nothing, so an import split over several calls cannot find
what an earlier call only validated. keepr keeps the rows each dry-run call
answered would-create on that call's run, so each later call **names the earlier
ones** by the `runId` they answered with (`priorRuns`, dry runs only; every earlier
runId, up to the cap the contract's `dryRun.priorRuns` states, under the same `importId`) and a `$ref` across batches
dry-runs as it will commit.
Calling the API yourself, send the same: `"priorRuns": ["<runId of call 1>", "<runId of call 2>"]`.
A call whose `runId` came back null (keepr could not write its ledger row) cannot be
named: run the dry run again rather than going on. On a commit `priorRuns` is
refused (`would_create_not_dry_run`): the earlier calls have written their rows.
`wouldCreate` (`{ "card": "shelf", "externalId": "shelf-scifi" }` entries) still
works for a client that carries the rows itself.

### Upsert merges

In `upsert` mode the element keys you send overwrite the stored ones and the
keys you omit are **kept** — as on `PUT /api/items/{id}`, which merges by
default too (since 2026-09-24; `merge: false` replaces the whole map). So a
second pass can enrich records without re-sending everything. The
stored `source` never changes, and `card` cannot change on upsert.
`merge: false` (replace, blanking what a row omits) needs the `delete` scope;
this skill never sends it.

### Finding a person by email

A person element takes an account's id, never a name or an address. Whether an
address has a keepr account is asked only from a person's own signed-in session:
an API key or a connection is refused with a `403` (keepr's own message says
why), so this skill cannot look one up. Leave the element empty and tell the person who is not
assigned and why; they can pick each one in keepr, where the picker finds anyone by
their full address. The people a collection is already shared with are listed by
name, with no address, at `GET /api/collections/{id}/collaborators`.

### Me too — the person's own

A **Me too** count is keepr's: never in a row. The person (or a key acting
for them) says it, or takes it back, through its own door — once each:

```bash
curl -s -X POST -H "Authorization: Bearer $KEEPR_API_KEY" \
  "https://api.keepr.cloud/api/items/<itemId>/confirmations/<element>"     # DELETE takes it back
curl -s -H "Authorization: Bearer $KEEPR_API_KEY" \
  "https://api.keepr.cloud/api/items/<itemId>/confirmations"               # the counts, and whether you did
```

Both answer the count keepr holds now. Who confirmed is the collection's
managers' alone; the contract names the doors and what each refusal means.

### Comments on an item

A key reads an item's comments, and adds one as its person, through these
doors (the contract's `endpoints` and `comments` say what each takes and
refuses). Editing and deleting a comment are the person's, signed in to keepr.

```bash
curl -s -H "Authorization: Bearer $KEEPR_API_KEY" \
  "https://api.keepr.cloud/api/items/<itemId>/comments?skip=0&limit=50"    # oldest first; the total in X-Total-Count
curl -s -H "Authorization: Bearer $KEEPR_API_KEY" \
  "https://api.keepr.cloud/api/items/<itemId>/comments/<commentId>/history" # one comment and its earlier versions
curl -s -X POST -H "Authorization: Bearer $KEEPR_API_KEY" -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"body": "Part ordered; fitting booked for Tuesday."}' \
  "https://api.keepr.cloud/api/items/<itemId>/comments"
```

Make the `Idempotency-Key` once per comment and send the same one if you
retry that add: keepr answers the retry with the comment it already made
instead of adding a second. The rules for what a comment says are in
`adding.md`, "A comment on an item, as the person".

### Combined lists

One kind of record across every collection the person lists (own, shared with
them, global ones they follow), each row naming its collection. The contract's
`endpoints` name the doors (`combinedLists`, `combinedList`, `combinedListItems`,
`combinedListSuggestions`, `combinedListResolve`, `combinedListQuery`); a key
needs only read scope, and acts as its person. `match` is exactly one of
`{ "bundleCard": { "package", "localId" } }`, `{ "card" }`, `{ "cards": [..] }`
or `{ "elementSet" }`; a list reads only so many sources (more is refused,
listing them) and so many rows a page (`limits.endpoints.combinedLists`).

```bash
curl -s -H "Authorization: Bearer $KEEPR_API_KEY" https://api.keepr.cloud/api/combined-lists              # the person's saved lists
curl -s -H "Authorization: Bearer $KEEPR_API_KEY" https://api.keepr.cloud/api/combined-lists/suggestions   # [{ match, label, sources, collections }]
curl -s -H "Authorization: Bearer $KEEPR_API_KEY" "https://api.keepr.cloud/api/combined-lists/<id>/items?limit=25&search=soup"
curl -s -X POST -H "Authorization: Bearer $KEEPR_API_KEY" -H "Content-Type: application/json" \
  -d '{"match": {"bundleCard": {"package": "<id>", "localId": "vehicle"}}}' \
  https://api.keepr.cloud/api/combined-lists/resolve           # the sources, and the elements to filter by (each with a token)
curl -s -X POST -H "Authorization: Bearer $KEEPR_API_KEY" -H "Content-Type: application/json" \
  -d '{"match": {…}, "q": "mileage > 60000", "sort": {"field": "title", "direction": "asc"}, "limit": 25}' \
  https://api.keepr.cloud/api/combined-lists/query              # { items, cursor, sources, unknown? }
```

Page with the answer's `cursor` (send it back as `cursor`, with the same
`match`, `q`, `search` and `sort`); there is no skip. The first page's
`sources[].count` are the per-source counts. A source with `status: "partial"`
was not read in time. A key confined to some collections reads only the sources
inside them, and is refused the saved-list definitions (the list, one list) as
the signed-in person's alone; it can still read a list by id and send a `match`.

## 4. Audit

```bash
curl -s -H "Authorization: Bearer $KEEPR_API_KEY" \
  "https://api.keepr.cloud/api/collections/<collectionId>/ingest-runs?limit=20"
```

Every call — dry runs included — writes one ledger row: who, which key, which
mode, the summary, the item ids. This is the answer to "what did the agent put
in here, and when". Needs `manage` on the collection.

## 5. Attach a file to an item

```bash
curl -s -X POST -H "Authorization: Bearer $KEEPR_API_KEY" \
  -F "file=@receipt.pdf" \
  https://api.keepr.cloud/api/items/<itemId>/attachments
```

Only when the collection's `allowAttachments` is true.

**How large a file may be.** The schema read says it: `collection.maxSizeMb`
is the most one file may be in that collection (its plan's per-file cap
included), and each file element's `maxSizeMb` is that element's **effective**
limit, already no more than the collection's. Check the size before you upload:
a larger file is refused, and keepr's answer names the limit it met. An upload
that would take the collection's owner past their storage is refused too, its
message saying so: tell the person in those words; deleting files makes room,
and only the owner can change what the collection allows.

**Into a file element.** The upload answers the attachment's `_id`. Bind it
with a merge PUT of the item — the id as a single file element's value, or the
element's list with the id appended:

```bash
curl -s -X PUT -H "Authorization: Bearer $KEEPR_API_KEY" -H 'Content-Type: application/json' \
  https://api.keepr.cloud/api/items/<itemId> \
  -d '{ "elements": { "photo": "<attachmentId>" }, "merge": true }'
```

Replacing a file already in the element deletes the old one (softly), so the
key needs the scope for deleting. A refusal carries `element`, keepr's code
and its sentence (the kind of file, the size, how many the element holds). A
bound file cannot be removed with `DELETE …/attachments/{id}` (a 409): clear
the element with a PUT instead.

## 6. Create a card

Needs **manage** on the collection. Ask the user first — this changes the
shape of their data.

```bash example
curl -s -X POST -H "Authorization: Bearer $KEEPR_API_KEY" \
  -H 'Content-Type: application/json' \
  https://api.keepr.cloud/api/card-definitions \
  -d '{ "name": "Book", "key": "book", "collection_id": "<collectionId>",
        "elements": [
          { "name": "title", "label": { "singular": "Title", "plural": "Titles" },
            "dataType": "text-small", "options": { "isTitle": true, "required": true } },
          { "name": "shelf", "label": { "singular": "Shelf", "plural": "Shelves" },
            "dataType": "card-lookup", "options": { "lookupCardId": "<shelf card id>" } } ] }'
```

Every element needs a `name`, a `label` (`{singular, plural}`) and a `dataType`
the contract's `elementTypes` lists. The server slugifies and de-duplicates the `key` you
ask for, so read the key back from the response rather than assuming.

**Give every new card an `icon` and a `color`** (`references/cards.md`, "Every
new card gets an icon and a color"). `icon` is the exact name of an icon in
keepr's catalog, and `color` a hex (`#2f9e44`, `#abc`) or one of the catalog's
hue keys (`emerald`, stored as its hex); `""` is none. The catalog is public:

```bash
curl -s "https://api.keepr.cloud/api/docs/icons?q=book&limit=12"
# { "icons": [{ "name": "BOOK", "category": "…", "keywords": [...] }, …],
#   "hues": [{ "key": "emerald", "label": "Emerald", "hex": "#10A37F" }, …], … }
```

`q` takes words (every one must match; best first; none found is an empty
list). Any other icon name is refused with up to five close matches — on a
create, a change, its preview and a blueprint alike — and nothing is written. A
card that already holds an unknown name keeps saving while its icon is not
changed.

**Several cards at once — a card blueprint** (keepr 2.1; docs/SCHEMA.md "Card
blueprints"). `POST /api/collections/{id}/blueprints/preview` with
`{ "blueprint": { "cards": [...], "collection": { "savedFilters": [...],
"cardLayouts": [...] } } }` checks it and writes nothing (200 `{ wouldApply,
problems[{path, code, message}], steps, summary, previewToken? }`); `…/blueprints/apply` with the
same body plus that `previewToken` creates it all or nothing (201 with each card's `localId`, `id`,
`key`) — the token works as a card change's does (§6a). Cards are named by reference, never by id: `{ "ref": "<localId>" }` for
one in the blueprint (itself too), `{ "key": "work-item" }` for one the
collection has, `{ "globalKey": "person" }` for a global card — as `parentRef`,
an element's `options.lookupCardId`, a rollup's `options.drivenFrom.sourceCardId`,
a layout's `cardRef`.

A blueprint may also bring **new tags** (keepr 2.2): `"collection": { "tags":
[{ "localId": "late", "name": "Late", "parentRef"?: { "ref": "<another tag's
localId>" }, "color"?, "icon"?, "rule"?: { "cardRef": REF, "where": "status =
open", "strict"?: false } }] }` — each optionally **applied by a rule**. Every
rule arrives **paused**: it tags nothing until the person resumes it in keepr
(Settings → Tags), and the apply answers `rules[{ name, enabled: false,
preview: { total, matching } }]`, what each would tag. Filters and rules name
tags by name. The key needs `write` as well as `cards` for tags. A blueprint tag
is never restricted.

## 6a. Change a card — preview first, then PATCH

Both need the **`cards`** scope and `manage` on the collection. Read the card
as stored first; the schema's element list is flattened for readers, not the
shape PATCH takes back:

```bash
curl -s -H "Authorization: Bearer $KEEPR_API_KEY" \
  https://api.keepr.cloud/api/card-definitions/<cardId>
```

That returns the definition — `name`, `key`, `description`, `options`, and
`elements`: the card's **own** elements as `{ name, label: {singular, plural},
dataType, options }`.

**`PATCH /api/card-definitions/{id}` replaces `elements` whole.** Always send
the full array — every element you are keeping, unchanged, plus your changes.
An element left out of the array is removed, and its stored values with it.
The payload is the same content fields as create (`name`, `description`,
`options`, `color`, `icon`, `elements`); system fields are stripped
server-side, and omitting `key` leaves the key alone (sending it re-derives
it, which breaks saved filters and links — don't).

**`POST /api/card-definitions/{id}/change-preview`** takes the **same payload**,
runs every gate PATCH runs, **writes nothing**, and returns what the PATCH
would do, classified — and, when it would apply, keepr's `previewToken`:

```bash
curl -s -X POST -H "Authorization: Bearer $KEEPR_API_KEY" \
  -H 'Content-Type: application/json' \
  https://api.keepr.cloud/api/card-definitions/<cardId>/change-preview \
  -d '{ "elements": [ …the full list… ] }'
```

```jsonc example
{ "card": { "id": "…", "name": "Book", "key": "book", "collectionId": "…" },
  "wouldApply": true,                    // false: the PATCH would be refused, see `refusal`
  "refusal": null,                       // or { "status": 400, "code": "invalid_options", "message": "…" }
  "changes": [
    { "kind": "added",          "element": "isbn",   "dataType": "text-small" },
    { "kind": "removed",        "element": "shelf",  "dataType": "card-lookup", "itemsWithValues": 12, "destructive": true },
    { "kind": "retyped",        "element": "rating", "from": "rating", "to": "number",
                                "conversion": "none", "itemsWithValues": 40, "destructive": true },   // or "measurement"
    { "kind": "optionsChanged", "element": "status", "keys": ["choices"] },
    { "kind": "labelChanged",   "element": "author", "from": "Author", "to": "Writer" },
    { "kind": "reordered" } ],
  "cardFields":  [ { "field": "name", "from": "Book", "to": "Books" } ],
  "sideEffects": [ { "code": "automation_retired", "message": "…" } ],
  "destructive": true,
  "summary": "DESTRUCTIVE — removes shelf (12 items hold a value); …",
  "previewToken": "kpct1.…", "previewTokenExpiresAt": "…" }   // only when wouldApply
```

`removed` and `retyped` are the destructive kinds; `itemsWithValues` is the
count of items holding a value under that element, from the stored data.
A `retyped` with `conversion: "measurement"` is a number ↔ measurement
conversion the PATCH performs (it then carries `options.convertFrom` /
`convertTo` on the element); `conversion: "currency"` is the same for number ↔
currency (`convertFrom: { "currency": "USD" }`; numbers are major units,
rounded to the currency's decimals); `conversion: "none"` means the stored values are
reinterpreted, not converted.

Then, and only after the user has seen that, the PATCH with the identical
payload, plus the preview's token — and, for a destructive change, the card's
name as the preview said it:

```bash
curl -s -X PATCH -H "Authorization: Bearer $KEEPR_API_KEY" \
  -H 'Content-Type: application/json' \
  https://api.keepr.cloud/api/card-definitions/<cardId> \
  -d '{ "elements": [ …the same full list… ], "previewToken": "kpct1.…", "confirmCardName": "Book" }'
```

The guarantee is keepr's: the token is bound to this key, the card as the
preview read it and the exact payload, lasts 30 minutes, and is used once.
Nothing needs keeping on your side; build the payload again from the same spec.
A token that no longer fits — used, expired, a payload or a card that changed —
is refused with nothing changed, and so is a destructive change without the
name: preview again. A blueprint apply (§6) takes its preview's token the same
way, beside `blueprint`.

Answers `{ "status", "payload": <the saved card>, "conversion"?, "conversions"?, "conversionWarning"? }`.
A refusal is the preview's `refusal`: keepr's code and its sentence. A change
that would turn stored single values into lists, or lists into single values,
is refused (409) until the element's options say what to do with them; the
refusal names the answer it waits for, where it goes, the items affected and
a query listing them. An answer that keeps one value and drops the rest is the
user's to choose — ask. A conversion too large to run at once is refused too,
and says so.

`DELETE /api/card-definitions/{id}` exists but this skill does not use it: a
soft delete only an administrator can reverse, done from the web app.

## 7. The live contract (public, no key)

The server publishes what it accepts, for the deployment you are talking to:
element types and what each takes, every error code and what it means, the
limits, the key scopes, currency exponents. This skill states none of it.

```bash
curl -s https://api.keepr.cloud/api/docs            # what documentation exists
curl -s https://api.keepr.cloud/api/docs/contract   # element types, error codes, limits, currency exponents
curl -s https://api.keepr.cloud/api/docs/skill      # this skill, every file inline
```

No `Authorization` header — a client needs these *before* it has a key.

`GET /api/collections/{id}/schema` returns `writeContract.contractVersion` on
every call. Cache it; when it differs from the version you hold, re-fetch
`/api/docs/contract`. While it matches, there is nothing to fetch — the check
costs no extra request.

`/api/docs/contract` is generated from the running server's own constants, so
it always describes *that* deployment.

An older deployment may not have `/api/docs` at all — then a failure's own
message is what it says.

## Failures

A **400** means the envelope was wrong and nothing was written; its message
names the failing rule. Row failures arrive inside a 200: each failed row has
`errors[]`, and each error carries the `element` it is about, keepr's `code`
and its `message`. The message is the explanation; the contract's `errorCodes`
lists every code with its meaning on this deployment. What to do about a
failed row is the same whichever way you reach keepr: `adding.md`, "When a
row fails".

A whole request that is refused carries a `code` and keepr's own sentence, and
the sentence names the part to fix. What a code means before you meet it is
keepr's to say, by the family of the door that answered (a key's scope, a card
change, a layout, a setup, a saved filter, a chart): the contract's `refusals`
lists each with the HTTP status it comes with and how a client meets it (the
body's `code`; a `reason` beside a session-only refusal; an entry of `problems`
in a setup's preview; or one chart's slot in a run).
Never act on a code's name alone: read the sentence, and ask the person when
the way out changes their data.

### HTTP statuses

| status | meaning |
| --- | --- |
| 401 | key missing, revoked, expired, or its owner is inactive |
| 403 | a scope the key lacks (`requiredScope` names it), an archived collection, or a surface closed to keys |
| 404 | the collection isn't visible to this key — wrong id, or outside its allowlist |
| 413 | over the per-call size limit (`limits` in the contract); send fewer rows |
| 429 | rate limited; honour `Retry-After` — except a 429 carrying `resetsAt` (a daily budget spent), which is an answer until then and is never retried |
| 503 | keepr could not answer as asked. Some 503s are an answer, not back-pressure: the same request is refused or stopped again, so change it (or update the API) rather than retry. The body's `code` says which, and the contract's `refusals` says what each means (the `service` family). Any other 503 is back-pressure and worth one more try |
