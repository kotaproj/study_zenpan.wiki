
```
from PIL import Image, ImageDraw, ImageFont


image = Image.new("1", (128, 64))
image

# ドットを配置(2点)
draw.point([(10, 10), (20, 20)], fill='white')
image

# ライン描画
draw.line([(30, 30), (40, 40)], fill='white', width=2)
image
```

# pillow使い方

## 画像読み込み

https://note.nkmk.me/python-pillow-basic/

```
from PIL import Image, ImageFilter

im = Image.open('data/src/lenna_square.png')
```

## 画像保存

https://note.nkmk.me/python-pillow-basic/

```
new_im.save('data/dst/lenna_square_pillow.jpg', quality=95)
```


## 二値化 - 1

```
gray = img.convert("L")                     # グレイスケールに変換
gray.point(lambda x: 0 if x < 230 else x)   # 値が230以下は0になる
```

## 二値化 - 2

https://qiita.com/kikuchiTakuya/items/9c1da0aaaf88f231d2e3

```
import numpy as np 
from PIL import Image
from matplotlib import pylab as plt

img = np.array(Image.open('lena.jpg').convert('L'), 'f')

img = (img > 128) * 255

plt.imshow(img)

plt.show()
```

## pillow <-> numpy変換

https://white-wheels.hatenadiary.org/entry/20100322/p1

### pillow -> numpy

NumpyのarrayからPILへの変換
PILのfromarrayメソッドによって、配列の各値を1byte整数型(0〜255)として画像のpixel値に変換することができます。

```
pilImg = Image.fromarray(numpy.uint8(imgArray))
```

### numpy -> pillow

```
import numpy
import Image
```

PILからNumpyのarrayへの変換
numpyで用意されているasarray関数を使うと、PILのImageオブジェクトを配列に変換することができます。

```
imgArray = numpy.asarray(pilImg)
```
さらに配列の値を書き変えられるようにするためには、writeableフラグをTrueにする必要があるようです。

```
imgArray.flags.writeable = True
```

## 直線、多角形、点

https://note.nkmk.me/python-pillow-imagedraw/

- 直線 : line(xy, fill, width)
  - xy
    - ((x1, y1), (x2, y2), (x3, y3)...)のように2点以上の複数の座標を指定する。
    - 各点を結んだ直線が描画される。
  - width : 線幅（線の太さ）
    - widthで線幅を太くした場合、xyで3点以上指定すると接続部が不格好になる。
- 多角形 : polygon(xy, fill, outline)
  - xy
    - ((x1, y1), (x2, y2), (x3, y3)...)のように3点以上の複数の座標を指定する。
    - 各点と最初と最後の点が結ばれた多角形が描画される。
- 点 : point(xy, fill)
  - xy
    - ((x1, y1), (x2, y2), (x3, y3)...)のように1点以上の複数の座標を指定する。
    - 各点に1ピクセルの点が描画される。

直線（line()）、多角形（polygon()）、点（point()）の例。点は1ピクセルなので見づらいが右側に描画されている。

```
im = Image.new('RGB', (500, 250), (128, 128, 128))
draw = ImageDraw.Draw(im)

draw.line(((30, 200), (130, 100), (80, 50)), fill=(255, 255, 0))
draw.line(((80, 200), (180, 100), (130, 50)), fill=(255, 255, 0), width=10)
draw.polygon(((200, 200), (300, 100), (250, 50)), fill=(255, 255, 0), outline=(0, 0, 0))
draw.point(((350, 200), (450, 100), (400, 50)), fill=(255, 255, 0))
```

## 楕円

```
draw.ellipse((100, 100, 150, 200), fill=(255, 0, 0), outline=(0, 0, 0))
```

## 四角

```
draw.rectangle((200, 100, 300, 200), fill=(0, 192, 192), outline=(255, 255, 255))
```

## 直線

```
draw.line((350, 200, 450, 100), fill=(255, 255, 0), width=10)
```




