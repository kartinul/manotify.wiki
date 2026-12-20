# manotify auth

Ask for notification permission without sending anything.

## Synopsis

```
manotify auth [--provisional]
```

## Description

Shows macOS's permission prompt. [send](send) asks on its own the first time, so this is only needed to ask ahead of time, such as in an install script.

## Options

| Option | Description |
|---|---|
| `--provisional` | Skip the prompt. Notifications are delivered quietly to Notification Center until the user chooses. |

## See also

[status](status) · [settings](settings) · [Troubleshooting](Guide-Troubleshooting)
