## ターミナルで以下のコマンドを実行する。
sleepの次の数字はインターバル（秒）

```bash
while true; do ./croning.sh > /dev/null; sleep 3600; done &
```