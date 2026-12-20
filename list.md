# manotify list

List pending (scheduled) and delivered notifications.

## Synopsis

```
manotify list [--pending | --delivered] [-j] [-n <sender>]
```

## Description

Prints one line per notification: its state, ID and title, separated by tabs. With neither filter, lists both.

Lists manotify's own notifications. Add `-n` for a [sender](sender)'s.

## Options

| Option | Description |
|---|---|
| `--pending` | Only scheduled notifications. |
| `--delivered` | Only delivered notifications. |
| `-j, --json` | Print JSON, including when each one fires or fired. |
| `-n, --sender <name>` | Act as this [sender](sender), for notifications it sent. |

## Examples

```console
$ manotify list
delivered	EFEE5283-FC57-4ACA-9E37-C202AB1BB5E9	hot
```

```sh
manotify list --pending -j
```

## See also

[remove](remove) · [send](send#scheduling)
