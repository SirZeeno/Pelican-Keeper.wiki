# Default Config

```json
{
  "InternalIpStructure": "192.168.*.*",
  "MessageFormat": "Consolidated",
  "MessageSorting": "Name",
  "MessageSortingDirection": "Ascending",
  "IgnoreOfflineServers": false,
  "IgnoreInternalServers": false,
  "AdminViewServerList": false,
  "IgnoreServersWithoutAllocations": true,
  "ServersToIgnore": [
    "UUIDS HERE"
  ],

  "JoinableIpDisplay": true,
  "PlayerCountDisplay": true,
  "ServersToMonitor": [
    "UUIDS HERE"
  ],

  "AutomaticShutdown": false,
  "ServersToAutoShutdown": [
    "UUIDS HERE"
  ],
  "EmptyServerTimeout": "00:01:00",
  "AllowUserServerStartup": true,
  "AllowServerStartup": [
    "UUIDS HERE"
  ],
  "UsersAllowedToStartServers": [
    "USERIDS HERE"
  ],
  "AllowUserServerStopping": true,
  "AllowServerStopping": [
    "UUIDS HERE"
  ],
  "UsersAllowedToStopServers": [
    "USERIDS HERE"
  ],

  "ContinuesMarkdownRead": false,
  "ContinuesGamesToMonitorRead": false,
  "MarkdownUpdateInterval": 30,
  "ServerUpdateInterval": 10,

  "LimitServerCount": false,
  "MaxServerCount": 10,
  "ServersToDisplay": [
    "UUIDS HERE"
  ],

  "CustomDateTimeFormat": "HH:mm:ss",
  "CustomTimeZone": "EST",

  "Debug": false,
  "OutputMode": "None",
  "DisableColorOutput": false,
  "DryRun": false,
  "AutoUpdate": false
}
```

## ⚙️ Network & Structure

### Internal IP Structure
> Defines the internal IP range structure used by the system (e.g., `192.168.*.*`). Supports wildcards (`*`) for matching multiple IP addresses. Used to differentiate internal/local server addresses from external/joinable addresses.

## 📜 Message Display & Sorting

### Message Format
> Determines how server information is displayed (e.g., `Consolidated`, `Paginated`, `PerServer`).

- **Formats**
  - **Consolidated**
    > Consolidates all servers into one message (limited to 25 server fields in a single embed).
  - **Paginated**
    > Allows users to flip through multiple servers in a single paginated message using navigation buttons.
  - **PerServer**
    > Puts each server in its own message (subject to Discord rate limitations).

### Message Sorting
> Sets the property used for ordering server information (e.g., `Name`, `Status`, `Uptime`, `None`).

- **Formats**
  - **Name**
    > Sorts servers alphabetically by their names.
  - **Status**
    > Sorts servers by their current status (e.g., Starting, Stopping, Online, Offline).
  - **Uptime**
    > Sorts servers by their uptime.
  - **None**
    > Returns servers in the order they are received from the Panel.

### Message Sorting Direction
> Defines whether sorting is `Ascending` or `Descending`. Applies to the selected Message Sorting property.

## 📴 Server Visibility & Filtering

### Ignore Offline Servers
> Whether to exclude offline servers from messages.

### Ignore Internal Servers
> Whether to exclude internal servers from messages. Uses the `InternalIpStructure` configuration to identify internal IP addresses. Servers are excluded only when all their allocations match the internal IP structure.

### Admin View Server List
> Determines whether the bot retrieves the server list using administrator-level visibility. When enabled, the bot can retrieve servers beyond those normally accessible through its standard client permissions, provided the configured API credentials have the necessary permissions.

### Ignore Servers Without Allocations
> Whether to exclude servers that do not have any network allocations assigned. When enabled, servers without allocations will not appear in the displayed server list.

### Servers to Ignore
> A list of UUIDs of servers that should not appear in messages. An empty list means none of the servers are explicitly ignored.

## 🌐 Server Information Display

### Joinable IP Display
> Toggles whether the joinable IP address of a server is shown. Make sure you have configured the correct `InternalIpStructure` so the bot can differentiate between internal and external addresses.

### Player Count Display
> Shows the current and maximum player counts when enabled. Requires configuring the relevant servers in the server monitoring JSON with the necessary connection information.

### Servers To Monitor
> A list of UUIDs of servers you want to monitor for player counts. Servers must also have the required monitoring information configured for player counts to be retrieved.

## 📴 Automatic Shutdown

### Automatic Shutdown
> Enables automatic shutdown of idle servers. When disabled, the bot will not automatically stop servers based on player inactivity.

### Servers to Auto Shutdown
> A list of UUIDs that are eligible for automatic shutdown. An empty list means all servers that the bot can successfully monitor for player counts are eligible.

### Empty Server Timeout
> The amount of time a server must remain empty before it is automatically shut down. Uses the `HH:mm:ss` time format (e.g., `00:01:00` for one minute). Only applies when Automatic Shutdown is enabled.

## ▶️ User-Controlled Server Startup

### Allow User Server Startup
> Allows users to start servers through the bot. When disabled, user-initiated server startup is unavailable.

### Allow Server Startup
> Restricts which servers (by UUID) users can start. An empty list means all accessible servers are eligible.

### Users Allowed To Start Servers
> Restricts which Discord users (by User ID) can start servers. An empty list means all users are eligible.

## 🛑 User-Controlled Server Stopping

### Allow User Server Stopping
> Allows users to stop servers through the bot. When disabled, user-initiated server stopping is unavailable.

### Allow Server Stopping
> Restricts which servers (by UUID) users can stop. An empty list means all accessible servers are eligible.

### Users Allowed To Stop Servers
> Restricts which Discord users (by User ID) can stop servers. An empty list means all users are eligible.

## 🔄 Continuous Monitoring

### Continuous Markdown Read
> Determines whether the bot continuously reloads its Markdown templates. When enabled, changes to Markdown templates can be applied without restarting the bot.

### Continuous Games To Monitor Read
> Determines whether the bot continuously reloads its game monitoring configuration. When enabled, changes to the monitoring configuration can be applied without restarting the bot.

### Markdown Update Interval
> Time (in seconds) between Markdown template refreshes when Continuous Markdown Read is enabled.

### Server Update Interval
> Time (in seconds) between server status updates. Controls how frequently the bot refreshes server information displayed in Discord.

## 📊 Server Count Controls

### Limit Server Count
> Whether to restrict the number of servers shown in messages.

### Max Server Count
> Maximum number of servers to display when Limit Server Count is enabled.

### Servers to Display
> A specific list of UUIDs identifying servers that should appear in updates. Used to control which servers are included in the displayed server list.

## 🕒 Date, Time & Time Zone

### Custom Date Time Format
> Defines the custom date and time format used when displaying timestamps. Uses formatting patterns such as `HH:mm:ss` for a 24-hour clock with hours, minutes, and seconds.

- **Examples**
  - `HH:mm:ss`
    > Displays time in 24-hour format (e.g., `14:30:45`).
  - `hh:mm:ss tt`
    > Displays time in 12-hour format with AM/PM (e.g., `02:30:45 PM`).
  - `yyyy-MM-dd HH:mm:ss`
    > Displays the full date and time (e.g., `2026-10-30 14:30:45`).
  - `MM/dd/yyyy hh:mm tt`
    > Displays the date and time in a 12-hour format (e.g., `10/30/2026 02:30 PM`).

### Custom Time Zone
> Defines the time zone used when formatting and displaying date/time information. For example, `EST` represents Eastern Standard Time (UTC-05:00). The configured time zone must be recognized by the application's time zone handling implementation.

## 🛠️ Debug, Logging & Safety

### Debug
> Enables verbose logging for troubleshooting. When enabled, the bot may output additional diagnostic information to help identify issues.

### Output Mode
> Determines how the bot outputs logging and diagnostic information. The default value is `None`. Available output modes depend on the logging modes supported by the application.

### Disable Color Output
> Determines whether ANSI color formatting is disabled in console output. When enabled, logs are displayed without color formatting, which can improve compatibility with terminals and logging systems that do not support ANSI colors.

### Dry Run
> Runs the system in test mode without applying real changes. Useful for testing configuration changes and functionality without executing actions that would modify server states.

### Auto Update
> Determines whether the bot automatically checks for and applies available application updates. When disabled, updates must be handled manually.