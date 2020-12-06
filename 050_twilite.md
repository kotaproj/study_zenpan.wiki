
## monostickを確認

- twilitedipに、標準アプリを書き込む
  - LED側が動作するモードで回路を組む
- monostikにも標準アプリを書き込む
  - twilite stage起動
  - ビューアをみる

定期的にデータが上がっていることがわかる


## monostickをラズパイで確認

- ラズパイに接続する
  - /dev/ttyUSB0で認識する
- メーカのスクリプト実施する
  - 
```
$ python tw_readwrite.py /dev/ttyUSB0 
```

参考：
- https://mono-wireless.com/jp/products/TWE-APPS/App_Twelite/python_twelite/index.html
- https://qiita.com/yuuhu04/items/b74200404bbc82278358
