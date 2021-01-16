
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
