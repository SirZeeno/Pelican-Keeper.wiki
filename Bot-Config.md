# Default Config

```
{
  "InternalIpStructure": "192.168.*.*",
  "MessageFormat": "Consolidated",
  "MessageSorting": "Name",
  "MessageSortingDirection": "Ascending",
  "IgnoreOfflineServers": false,
  "IgnoreInternalServers": false,
  "ServersToIgnore": ["UUIDS HERE"],
  
  "JoinableIpDisplay": true,
  "PlayerCountDisplay": true,
  "ServersToMonitor": ["UUIDS HERE"],
  
  "AutomaticShutdown": true,
  "ServersToAutoShutdown": ["UUIDS HERE"],
  "EmptyServerTimeout": "00:01:00",
  "AllowUserServerStartup": true,
  "AllowServerStartup": ["UUIDS HERE"],
  "UsersAllowedToStartServers": ["USERID HERE"],
  "AllowUserServerStopping": true,
  "AllowServerStopping": ["UUIDS HERE"],
  "UsersAllowedToStopServers": ["USERID HERE"],
  
  "ContinuesMarkdownRead": true,
  "ContinuesGamesToMonitorRead": true,
  "MarkdownUpdateInterval": 30,
  "ServerUpdateInterval": 10,
  
  "LimitServerCount": false,
  "MaxServerCount": 10,
  "ServersToDisplay": ["UUIDS HERE"],
  
  "Debug": true,
  "DryRun": false
}
```

## ⚙️ Network & Structure

* Internal IP Structure
> Defines the internal IP range structure used by the system (e.g., "192.168.*.*"). Useful for matching private/local servers.

## 📜 Message Display & Sorting

### Message Format
> Determines how server information is displayed (e.g., "Consolidated", "Paginated", "PerServer").

- Formats
  - Consolidated
    > Consolidates All Servers into one message (limited to 25 in a single embed)
  - Paginated
    > Flip through multiple servers in one paginated message
  - PerServer
    > Puts each server in its own message (Subject to rate limitation)

### Message Sorting
> Sets the property used for ordering server information (e.g., by "Name", "Status", "Uptime", "None").

- Formats
  - Name
    > Sorts by Alphabetical order
  - Status
    > Sorts by the status (e.g., Starting, Stopping, Online, Offline)
  - Uptime
    > Sorts by the Uptime of the server
  - None
    > Returns them in the order they are in the Panel

### Message Sorting Direction
> Defines whether sorting is "Ascending" or "Descending".

## 📴 Server Visibility & Filtering

### Ignore Offline Servers
> Whether to exclude offline servers from messages.

### Ignore Internal Servers
> Whether to exclude internal servers from messages.

### Servers to Ignore
> A list of UUIDs of Servers that should not appear in the messages. An empty list means none of the servers are ignored.

## 🌐 Server Information Display

### Joinable IP Display
> Toggles whether the joinable IP of a server is shown. (Make sure you have set the correct internal IP structure for the bot to differentiate between local and external servers)

### Player Count Display
> Shows the current and maximum player counts when enabled. Requires adding the servers to the ServersToMonitor JSON with the required information.

### Servers To Monitor
> A List of UUIDs of servers you want to monitor the player count on.

## 📴 Automatic Shutdown

### Automatic Shutdown
> Enables automatic shutdown of idle servers.

### Servers to Auto Shutdown
> A list of UUIDs that are eligible for automatic shutdown. An empty list means all servers that the bot can read the player count on are eligible.

### Empty Server Timeout
> Time threshold (e.g., Days:Hours:Minutes) before shutting down an empty server.

## ▶️ User-Controlled Server Startup

### Allow User Server Startup
> Allows users to start servers via the bot.

### Allow Server Startup
> Restricts which servers (by UUID) users can start. An empty list means all servers are eligible.

### Users Allowed To Start Servers
> Restricts which Users (by UID) can start servers. An empty list means all users are eligible.

## 🛑 User-Controlled Server Startup

### Allow User Server Stopping
> Allows users to stop servers via the bot.

### Allow Server Stopping
> Restricts which servers (by UUID) users can stop. An empty list means all servers are eligible.

### Users Allowed To Stop Servers
> Restricts which Users (by UID) can stop servers. An empty list means all users are eligible.

## 🔄 Continuous Monitoring

### Continuous Markdown Read
> Keeps markdown templates updated continuously.

### Continuous Server To Monitor Read
> Keeps server monitoring data continuously refreshed.

### Markdown Update Interval
> Time (in seconds) between markdown refreshes.

### Server Update Interval
> Time (in seconds) between server status updates.

## 📊 Server Count Controls

### Limit Server Count
> Whether to restrict the number of servers shown.

### Max Server Count
> Maximum number of servers to display if limiting is enabled.

### Servers to Display
> A specific list of UUIDs for servers that should appear in updates.



## 🛠️ Debug & Safety

### Debug
> Enables verbose logging for troubleshooting.

### Dry Run
> Runs the system in test mode without applying real changes.