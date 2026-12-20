# manotify badge

Set the app badge without sending a notification.

## Synopsis

```
manotify badge <count> [-n <sender>]
```

## Arguments

| Argument | Description |
|---|---|
| `<count>` | Badge number, 0 or more. `0` clears it. |

## Options

| Option | Description |
|---|---|
| `-n, --sender <name>` | Badge this [sender](sender) instead of manotify. |

## Examples

```sh
manotify badge 3
manotify badge 0 -n ci
```

## See also

[send](send#sender-and-badge) (`--badge` sets it while sending)
