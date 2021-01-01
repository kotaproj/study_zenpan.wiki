
# 基本的な使い方

## 任意の形から、四角で抜く

```
# https://cadquery.readthedocs.io/en/latest/examples.html#using-point-lists

import cadquery as cq

result = (cq.Workplane("front").lineTo(2.0, 0).lineTo(2.0, 1.0).threePointArc((1.0, 1.5),(0.0, 1.0))
    .close())

result = result.pushPoints( [ (1.0, 1.0), (1.0, 0.5) ] ) 
result = result.rect( 0.15, 0.20 )
result = result.extrude(0.25)

```
![image](https://user-images.githubusercontent.com/59393206/103438312-625bcc80-4c75-11eb-83f1-756debd06115.png)

## スプラインを使用したエッジの定義

```
import cadquery as cq

s = cq.Workplane("XY")
sPnts = [
    (2.75, 1.5),
    (2.5, 1.75),
    (2.0, 1.5),
    (1.5, 1.0),
    (1.0, 1.25),
    (0.5, 1.0),
    (0, 1.0)
]
r = s.lineTo(3.0, 0).lineTo(3.0, 1.0).spline(sPnts,includeCurrent=True).close()
result = r.extrude(0.5)
```
![image](https://user-images.githubusercontent.com/59393206/103438542-3d685900-4c77-11eb-850a-6e4ac3de31ac.png)

## Shellingは、ソリッドオブジェクトを均一な厚さのシェルに

```
import cadquery as cq

result = (
     cq.Workplane("front")
     .box(2, 2, 2)
     .faces("+Z or -X or +X")
     .shell(0.1)
)
```
![image](https://user-images.githubusercontent.com/59393206/103438679-9b497080-4c78-11eb-8e81-c14b3c955399.png)


## 任意の箇所にネジ用穴をあける

```
import cadquery as cq

length = 80.0
height = 60.0
thickness = 10.0
center_hole_dia = 22.0


CBHOLE_NEJIANA = 3.4
CBHOLE_NEJIATAMA = 5.0
CBHOLE_NEJIATAMA_DEPTH = 2.0
CBHOLE_NEJIANA_DEPTH = None


result = (cq.Workplane("XY").box(length, height, thickness) \
            .faces(">Z").workplane() \
            .vertices().center(10.0,20.0) \
            .cboreHole(CBHOLE_NEJIANA, CBHOLE_NEJIATAMA, CBHOLE_NEJIATAMA_DEPTH, depth=CBHOLE_NEJIANA_DEPTH,))
```


![image](https://user-images.githubusercontent.com/59393206/103438845-0300bb00-4c7b-11eb-801a-fa41522a0b6a.png)

