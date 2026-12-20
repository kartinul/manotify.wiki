# manotify status

Show how macOS has set up notifications for manotify. Alias: `doctor`.

## Synopsis

```
manotify status [-j] [-n <sender>]
```

## Options

| Option | Description |
|---|---|
| `-j, --json` | Print JSON. |
| `-n, --sender <name>` | Show a [sender](sender)'s settings instead. Each sender has its own permission. |

## Example

```console
$ manotify status
alert: enabled
alertStyle: banner
authorization: authorized
badge: enabled
bundle: io.github.kartinul.manotify
critical: unsupported
lockScreen: enabled
notificationCenter: enabled
showPreviews: when unlocked
sound: enabled
timeSensitive: unsupported
version: 1.1.0
```

`authorization: denied` means notifications are off. Fix it with [settings](settings).

## See also

[auth](auth) · [settings](settings) · [Troubleshooting](Guide-Troubleshooting)
