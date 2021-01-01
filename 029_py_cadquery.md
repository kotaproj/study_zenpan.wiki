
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