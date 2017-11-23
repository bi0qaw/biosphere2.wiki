## Vector Syntax
`vectors %vectors% linked with density %number%`

## Location Syntax
`%locations% linked with density %number%`

Links all locations or vectors with lines. This expression is best used in combination with the [polygon](Polygon) shape to make some nice star-type shapes. The final expression will look like this:
```
set {_linked::*} to vectors polygon with %number% points and radius %number% linked with density %number%
```
But you can obviously use it with any kind of list of locations or vectors. Just remember that this expression can easily result in thousands of points and could exceed the particle limit.

Here some images for the first few polygons:

Polygon|Linked
---|---
3|![](https://i.imgur.com/YRcjvDA.png)
4|![](https://i.imgur.com/jCaH8Vd.png)
5|![](https://i.imgur.com/CAxK7uN.png)
6|![](https://i.imgur.com/TTHVtFD.png)
7|![](https://i.imgur.com/RKolMMB.png)
8|![](https://i.imgur.com/1M86vMu.png)
9|![](https://i.imgur.com/meiqksO.png)
10|![](https://i.imgur.com/D63n4DS.png)