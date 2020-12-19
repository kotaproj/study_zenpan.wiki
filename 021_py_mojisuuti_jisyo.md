# pythonの文字列と数値の変換メモ

## 文字列→数値

### 10進数の文字列からintへ変換

```
>>> moji = '123'
>>> int(moji)
123
```

### 16進数の文字列からintへ変換

```
>>> ba = b'0f'
>>> ba
b'0f'
>>> int(ba, 16)
15
```

## 数値→文字列

### intから16進数表記の文字列（"0x"つき）

```
>>> a = 127
>>> hex(a)
'0x7f'
```

### intから16進数表記の文字列（桁付加）

```
>>> a = 127
>>> format(a, '08x')
'0000007f'
>>> format(a, '08X')
'0000007F'
```

### int ⇒ bytes

http://ni4muraano.hatenablog.com/entry/2017/02/05/102919

```
num = 255
num.to_bytes(2, 'big') # 2バイト、ビッグエンディアン、b'\x00\xff'と出力される
```

### bytes ⇒ int

```
int.from_bytes(b'\x00\xff', 'big') # 255と出力される
```

## 文字列→辞書への変換

- [python3 文字列を辞書に変換](https://qiita.com/lamplus/items/b5d8872c76757b2c0dd9)

```
import ast

str = "{'名前':'太郎', '身長':'165', '体重':'60'}"
dic = ast.literal_eval(str)
print(dic['名前'])
print(type(dic))

↓実行結果↓
太郎
<class 'dict'>
```

