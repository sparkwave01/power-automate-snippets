# Power Automate expressions

Short, copy-paste-ready expressions from my weekly LinkedIn tips. Newest at the bottom.

## 004: Today's date in a file name

`utcNow()` is UTC. In the evening (US time zones) the UTC date is already tomorrow, so convert before formatting.

Wrong after ~8 PM in New York (summer):
```
concat(formatDateTime(utcNow(), 'MM-dd-yyyy'), '_Daily_Report.xlsx')
```

Convert first, then format:
```
concat(formatDateTime(convertTimeZone(utcNow(), 'UTC', 'Eastern Standard Time'), 'MM-dd-yyyy'), '_Daily_Report.xlsx')
```

Shorter, with the format as the 4th argument:
```
convertTimeZone(utcNow(), 'UTC', 'Eastern Standard Time', 'MM-dd-yyyy')
```

With a day offset (convert **before** `addDays()`):
```
concat(formatDateTime(addDays(convertTimeZone(utcNow(), 'UTC', 'Eastern Standard Time'), variables('date_selection')), 'MM-dd-yyyy'), '_Daily_Report.xlsx')
```

Notes:
- Time zone names are Windows names. `Eastern Standard Time` already includes daylight saving (EDT).
  Others: `Central Standard Time`, `Pacific Standard Time`, `GMT Standard Time`, `W. Europe Standard Time`.
- Test any time of day with a fixed UTC timestamp:
  `convertTimeZone('2026-10-14T01:30:00Z', 'UTC', 'Eastern Standard Time', 'MM-dd-yyyy')` → `10-13-2026`

📎 LinkedIn post: https://www.linkedin.com/feed/update/urn:li:share:7518112317729955840/

## 005: Remove duplicates with union()

There's no `distinct()` function. `union()` returns each value once, so pass the same array twice:
```
union(variables('Locations'), variables('Locations'))
```
`["Boston", "Austin", "Boston", "Denver"]` → `["Boston", "Austin", "Denver"]`

Per row inside a **Select**, e.g. a multi-select column with repeated values:
```
union(item()?['Location'], item()?['Location'])
```

Case-insensitive version (lower-case everything first, using a Select in text mode over the array):
```
Select   From: variables('Locations')   Map (text mode): toLower(item())
union(body('Select'), body('Select'))
```

Notes:
- Case-sensitive: `"Boston"` and `"boston"` are different values.
- Objects only count as duplicates when **every** property matches. To dedupe by one field, Select that field first.
- Quick test in a Compose:
  `union(createArray('Boston','Austin','Boston','Denver','boston'), createArray('Boston','Austin','Boston','Denver','boston'))`

📎 LinkedIn post: https://www.linkedin.com/feed/update/urn:li:share:7523169654593347584/

## 007: A short ID in a file name

`Report.docx` → `Report-a1b2c3.docx`, keeping every dot in the name and the extension.

Two Compose actions first:
- `FileName` — the original name, e.g. `triggerOutputs()?['body/{FilenameWithExtension}']`
- `ShortID` — `toLower(substring(guid(), 0, 6))`

Then:
```
concat(
  join(take(split(outputs('FileName'), '.'), sub(length(split(outputs('FileName'), '.')), 1)), '.'),
  '-',
  outputs('ShortID'),
  '.',
  last(split(outputs('FileName'), '.'))
)
```

| Original | Result |
|---|---|
| `Report.docx` | `Report-a1b2c3.docx` |
| `Budget.xlsx` | `Budget-a1b2c3.xlsx` |
| `Report.v2.final.docx` | `Report.v2.final-a1b2c3.docx` |
| `archive.tar.gz` | `archive.tar-a1b2c3.gz` |

Names without an extension (e.g. `README`). The basic version gives `-a1b2c3.README` (tested); this one gives `README-a1b2c3`:
```
if(
  contains(outputs('FileName'), '.'),
  concat(
    join(take(split(outputs('FileName'), '.'), sub(length(split(outputs('FileName'), '.')), 1)), '.'),
    '-', outputs('ShortID'), '.', last(split(outputs('FileName'), '.'))
  ),
  concat(outputs('FileName'), '-', outputs('ShortID'))
)
```

Notes:
- Meant for everyday file names like `Report.docx` or `Budget.xlsx`. Unusual names (e.g. starting with a dot)
  may need extra handling.
- 6 hex characters ≈ 16.7 million combinations: plenty to keep file names apart in one library.

📎 LinkedIn post: https://www.linkedin.com/feed/update/urn:li:share:7528971487584604160/

## 009: Excel column names and _x0023_

The Excel connector encodes four characters in column names (from Microsoft's
[Excel Online (Business) connector docs](https://learn.microsoft.com/en-us/connectors/excelonlinebusiness/)):

| Character | Encoded |
|---|---|
| `#` | `_x0023_` |
| `.` | `_x002e_` |
| `@` | `_x0040_` |
| `:` | `_x003a_` |

`Order #` → `Order _x0023_`, `No.` → `No_x002e_`. Spaces stay as they are.

JSON row for **Add a row into a table** (e.g. with a table chosen at run time) — use the encoded names as keys:
```json
{
  "Order Date": "@{formatDateTime(utcNow(), 'yyyy-MM-dd')}",
  "Order _x0023_": "@{outputs('OrderNumber')}",
  "Amount": "@{outputs('Amount')}"
}
```

The pattern is `_x` + the character's hex code (4 digits) + `_`. SharePoint uses the same pattern for internal
column names, e.g. a column created as `Unit Price` has the internal name `Unit_x0020_Price`.

To see the real names, run **List rows present in a table** and look at the keys in the raw outputs.

📎 LinkedIn post: https://www.linkedin.com/feed/update/urn:li:share:7532992061365600257/

## 010: Who has the file open?

When **Update file properties** fails because someone has the file open, the error body's `message` contains
`…is locked for shared use by someone@contoso.com.` — read the address and notify that person.

Setup:
1. After **Update file properties**, add the next steps with **Configure run after → has failed**.
2. Condition: `contains(coalesce(body('Update_file_properties')?['message'], ''), 'locked for shared use by')` is `true`
   (other errors would give a wrong result).
3. Compose `LockedByRaw`:
```
first(split(last(split(coalesce(body('Update_file_properties')?['message'], ''), 'locked for shared use by ')), decodeUriComponent('%0D%0A')))
```
   → `someone@contoso.com.` (with the sentence's full stop)
4. Compose `LockedBy` — drop the trailing full stop:
```
if(endsWith(outputs('LockedByRaw'), '.'), substring(outputs('LockedByRaw'), 0, max(sub(length(outputs('LockedByRaw')), 1), 0)), outputs('LockedByRaw'))
```
   → `someone@contoso.com`
   Or both steps in one expression:
```
if(endsWith(first(split(last(split(coalesce(body('Update_file_properties')?['message'], ''), 'locked for shared use by ')), decodeUriComponent('%0D%0A'))), '.'), substring(first(split(last(split(coalesce(body('Update_file_properties')?['message'], ''), 'locked for shared use by ')), decodeUriComponent('%0D%0A'))), 0, max(sub(length(first(split(last(split(coalesce(body('Update_file_properties')?['message'], ''), 'locked for shared use by ')), decodeUriComponent('%0D%0A')))), 1), 0)), first(split(last(split(coalesce(body('Update_file_properties')?['message'], ''), 'locked for shared use by ')), decodeUriComponent('%0D%0A'))))
```
5. Send the note to `outputs('LockedBy')`, e.g. a Teams chat message: the file is locked by you, please close it,
   the flow will try again in 10 minutes.

Works for any email domain. Splitting on `@yourdomain.com` instead only works for one domain.

📎 LinkedIn post: https://www.linkedin.com/feed/update/urn:li:share:7535695624164425728/

## 013: Link to the failed run

Run ID only:
```
workflow()?['run']?['name']
```

Full link, for a failure email or Teams message:
```
concat('https://make.powerautomate.com/environments/', workflow()?['tags']?['environmentName'], '/flows/', workflow()?['name'], '/runs/', workflow()?['run']?['name'])
```

Run it once and check that the link opens before you rely on it. If your flow is in a solution and the link doesn't work,
try `/solutions/~preferred/flows/` instead of `/flows/` (reported by other makers, I haven't tested it).

Put these next to it as text, so the message still helps when the link doesn't open:

| Value | Expression |
|---|---|
| Flow name | type it in as text |
| Time (change the time zone) | `convertTimeZone(utcNow(), 'UTC', 'Eastern Standard Time', 'yyyy-MM-dd HH:mm')` |
| Error message | see [002: Try/Catch](002-try-catch-scope/) |

Limits of the link: run history is kept for 28 days by default, and people with run-only permission can't see it.

📎 LinkedIn post: https://www.linkedin.com/feed/update/urn:li:share:7543467721414606849/
