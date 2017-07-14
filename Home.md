# Python Basic 2.7
## 一. tube
### 1. tube[0]=value, tube is immutable for first level
```
tu = (1,2,3)
tu[1] = 4
Output->TypeError: 'tuple' object does not support item assignment
tu = (1, [2, 3, 4], 5)
tu[1][0] = 6
print tu
Output->(1, [6, 3, 4], 5)
```
### 2. tube + tube, tube * 3
```
tu = (1,2,3)
print tu + tu
print tu * 3
Output->(1, 2, 3, 4, 1, 1, 2, 3, 4, 1)
        (1, 2, 3, 4, 1, 1, 2, 3, 4, 1, 1, 2, 3, 4, 1)
```
### 3. tube and ()
```
tu = (2)
print type(tu)
tu = (2,)
print type(tu)
tu = 1,2,3
Output-><type 'int'>
        <type 'tuple'>
        <type 'tuple'>
```
### 4. tube method build-in
```
tu = (1, 2, 3, 1)
print tu.index(1)
print tu.count(1)
Output->0
        1
```
## 二. number
```
import math
nua = 3
nub = 4
nuc = -4
print nua / nub
print nua // nub
print nua / nuc
print nua // nuc
print math.floor(2.5)
print math.floor(-2.5)
print math.trunc(2.5)
print math.trunc(-2.5)
Output->0
        0
        -1
        -1
        2.0
        -3.0
        2
        -2
```
