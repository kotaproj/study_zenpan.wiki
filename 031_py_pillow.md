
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

