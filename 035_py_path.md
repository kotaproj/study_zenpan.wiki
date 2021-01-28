# まとまっているサイト

[[Python]ファイル/ディレクトリ操作](https://qiita.com/supersaiakujin/items/12451cd2b8315fe7d054)


# glob.glob

```
from glob import glob

l = glob("/tmp/*.csv")
>>> l
['/tmp/room_co2.csv', '/tmp/env_temp.csv', '/tmp/room_temp.csv']

```

# 拡張子分割 - os.path.splitext()

```
>>> path = "/tmp/room_co2.csv"
>>> path
'/tmp/room_co2.csv'
>>> import os
>>> os.path.splitext(path)
('/tmp/room_co2', '.csv')
```

# ベースファイルの取得 - os.path.basename()

```
>>> os.path.basename(path)
'room_co2.csv'
```

# ファイルの有無 - os.path.exists

```
os.path.exists("./test1/test1.txt")
# True
```
