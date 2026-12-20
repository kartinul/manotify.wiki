# Guide: progress updates

Update one notification in place instead of sending many.

```sh
for p in 20 40 60 80 100; do
  manotify -n ci -I build -t "building" -b "$p%" -s none
  sleep 1
done
```

<img src="img/progress.gif" width="600" alt="one notification updating from 20% to 100%">

The same `-I` replaces the old notification. `-s none` keeps it quiet.

To stack related notifications without replacing them, use `-g`:

```sh
manotify -t "tests passed" -g build
manotify -t "lint passed" -g build
```

Reference: [send: Grouping](send#grouping)
