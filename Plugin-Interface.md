# Plugin Interface

SnowLogger displays structured logs in a docked window inside the GameMaker IDE. You can open the window from the **Plugins** menu or configure it to open automatically when a game starts.

## Interface overview

<img width="1422" height="445" alt="SnowLogger Plugin Interface" src="https://github.com/user-attachments/assets/e5237b92-22cb-45dc-91e4-5e3f20d82b80" />

1. Search bar and search modes
2. Severity filters
3. Pause
4. Follow
5. Clear
6. Log rows and expanded details
7. Copy as JSON

## 1. Search

The search bar filters visible logs as you type. It searches:

- Logger names
- Messages
- Structured data
- Stack-trace frames

The buttons inside the search bar provide three additional modes:

- **Whole word** — matches complete words
- **Case sensitive** — respects uppercase and lowercase characters
- **Regular expression** — interprets the query as a regex pattern

Invalid regular expressions fall back to literal search.

## 2. Severity filters

Select **Filter levels** to choose which log levels are visible:

- Default
- Debug
- Info
- Warning
- Error
- Fatal

Each level can be enabled or disabled independently. Filtering changes the visible logs without deleting retained entries.

## 3. Pause

**Pause** freezes the current presentation while SnowLogger continues receiving and retaining logs.

Disable Pause to display the latest retained logs that match the current search and severity filters.

## 4. Follow

When **Follow** is enabled, SnowLogger automatically scrolls to the latest visible log.

Selecting a row can disable Follow automatically when **Stop following when a row is clicked** is enabled in the preferences.

## 5. Clear

**Clear** removes every retained log from the SnowLogger window.

Clearing the window does not affect the running game or interrupt the listener.

## 6. Log rows

Each log row displays:

- Severity
- Timestamp
- Logger name
- Message

Severity is represented by a colour-tinted icon. Hover over the icon to see the severity name.

Long messages wrap automatically, allowing the row to grow with its content. The timestamp and logger-name columns can be resized by dragging their header dividers.

### Expanded details

Logs containing structured data or stack-trace frames display a disclosure arrow.

Click a row to expand or collapse its details. Expanded content appears as a tree beneath the summary row and can include:

- Canonical log fields
- Nested objects
- Arrays
- Primitive values
- Stack-trace frames

Individual tree branches can also be expanded or collapsed.

## 7. Copy as JSON

Hover over a log row to reveal its copy button.

You can also right-click a row or detail node and select **Copy**. Both actions copy the complete log as formatted JSON.

Copied JSON can contain:

- `timestamp`
- `level`
- `name`
- `message`
- `data`
- `stacktrace`

Private transport metadata is not included.

## Preferences

SnowLogger preferences are available under **Preferences > SnowLogger**.

<img width="817" height="590" alt="SnowLogger Preferences" src="https://github.com/user-attachments/assets/4bf0226c-aa9f-4e5b-b465-42a9c56e9e49" />

| Preference | Default | Description |
| --- | --- | --- |
| **Enabled** | On | Receives logs while a game is running. |
| **Listener port** | `9124` | Local TCP port used to receive logs. |
| **Clear output every run** | On | Clears retained logs when a game run starts. |
| **Stop following when a row is clicked** | On | Disables Follow when a row is selected. |
| **Open the window on run** | On | Opens or focuses SnowLogger when a game starts. |
| **Maximum retained entries** | `2000` | Maximum number of logs retained in the view. |
| **Default colour** | `#9197A3` | Colour for the unnamed default level. |
| **Debug colour** | `#DCE1EB` | Colour for debug logs. |
| **Info colour** | `#509BF5` | Colour for informational logs. |
| **Warning colour** | `#EEB53D` | Colour for warning logs. |
| **Error colour** | `#EB5B5B` | Colour for error logs. |
| **Fatal colour** | `#FF0000` | Colour for fatal logs. |

The listener port must match the port configured by the GameMaker client.

The maximum retained-entry value is limited to between `100` and `50,000`. When the limit is reached, the oldest logs are removed first.

Level colours are loaded when the SnowLogger window opens and refreshed when a new game run begins.