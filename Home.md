# manotify

Native macOS notifications from the terminal, with ur own icon on the left, buttons, text replies, scheduling, and `--wait` so scripts can ask u things.

<img src="img/sender-gallery.png" width="420" alt="five notifications from five senders, each with its own icon on the left">

```sh
brew install kartinul/tap/manotify
manotify -n ci -sf hammer.fill -c orange -t "build done"
```

## Reference

Every command, every flag, with its syntax and defaults.

| Command | What it does |
|---|---|
| [manotify](manotify) | Overview, global flags, exit status |
| [send](send) | Send a notification (the default command) |
| [list](list) | List pending and delivered notifications |
| [remove](remove) | Remove notifications |
| [badge](badge) | Set the app badge without a notification |
| [sender](sender) | Make and manage senders (`add`, `edit`, `list`, `rm`) |
| [auth](auth) | Ask for notification permission |
| [status](status) | Show what macOS thinks of manotify |
| [settings](settings) | Open System Settings > Notifications |

## Guides

Short how-tos for common jobs.

| Guide | |
|---|---|
| [Senders](Guide-Senders) | Ur own icon and name on the left |
| [Thumbnails](Guide-Thumbnails) | Symbols and images on the right |
| [Buttons and replies](Guide-Buttons-and-replies) | Ask a question from a script |
| [Progress updates](Guide-Progress-updates) | One notification that updates itself |
| [Scheduling](Guide-Scheduling) | Later, at a time, or on repeat |
| [Troubleshooting](Guide-Troubleshooting) | Nothing shows up, permissions, Focus |

Checked against the macOS 27.3 SDK; needs macOS 13+.
