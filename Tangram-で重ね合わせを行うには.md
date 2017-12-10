Tilezen では client side order range を次のように提案しています。

|z-index|利用法|
| --- | --- |
|0-9|under everything|
|190-199|under water (landuse)|
|290-299|under roads = classic underlay|
|490-499|over all line and polygon features = classic raster map overlay|

Tangram の上に例えば GeoJSON や CenterCross を載せようとしたときに、うまく表示されないという事象はありませんか。その場合には、z-index を 500 よりも上に上げれば大丈夫です。

## See Also
https://github.com/hfu/tangram-ppvt/blob/master/index.html#L17 では、このことを意識しています。

## 出典
https://github.com/tilezen/vector-datasource/blob/master/docs/layers.md