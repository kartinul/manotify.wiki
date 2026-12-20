Put a symbol or an image on the right of a notification.

<img src="img/thumbnail.png" width="420" alt="notification with a red flame thumbnail on the right">

```sh
manotify -t "hot" -b "cpu at 97°C" -sf flame.fill -c red
```

This only happens without `-n`. With `-n`, the same flags set the sender's left icon.

## Style the symbol

```sh
manotify -t "hot" -sf flame.fill -c "#ff9500" -C white --weight bold
manotify -t "wifi" -sf wifi --value 0.3
manotify -t "rain" -sf cloud.sun.rain.fill --style palette --palette white --palette yellow --palette cyan
```

| Style | Looks like |
|---|---|
| `mono` | <img src="img/style-mono.png" width="400" alt="mono"> |
| `hierarchical` | <img src="img/style-hier.png" width="400" alt="hierarchical"> |
| `palette` | <img src="img/style-palette.png" width="400" alt="palette"> |
| `multicolor` | <img src="img/style-multi.png" width="400" alt="multicolor"> |

## Use an image

```sh
manotify -t "cat" -i ~/Desktop/cat.png
```

<img src="img/image.png" width="400" alt="a picture as the thumbnail">

Ur file is copied, never moved.

Reference: [send: Icon](send#icon) · [send: Attachments](send#attachments)
