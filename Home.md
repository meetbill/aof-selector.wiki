Welcome to the aof-selector wiki!

> 查看热key
```
cat aof-9321965324.aof| ./aof-selector -s 2| sort | uniq -c | sort -r -n | head -n 20
```