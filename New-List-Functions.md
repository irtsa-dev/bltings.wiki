# List Functions
These functions extend from the current **List** [object/class](https://codedocs.ghtools.xyz/conventions/#objects-and-classes) from **greyscript**.

The following are a list of new functions that can be utilized.
<br />
<br />
<br />
<br />
<br />
<br />

### max
Will return the largest value in the list.
```lua
print([1, 3, 8, 5, 1, 5, 0].max)
-- 8
```
<br />
<br />

### min
Will return the smallest value in the list.
```lua
print([1, 3, 8, 5, 1, 5, 0].min)
-- 0
```
<br />
<br />

### maxIndex
Will return the index of the largest value in the list.
```lua
print([1, 3, 8, 5, 1, 5, 0].maxIndex)
-- 2
```
<br />
<br />

### minIndex
Will return the index of the smallest value in the list.
```lua
print([1, 3, 8, 5, 1, 5, 0].minIndex)
-- 6
```
<br />
<br />

### hasItem `(item)`
Will return true if the list contains the item provided, false if otherwise.
```lua
print([1, 3, 8, 5, 1, 5, 0].hasItem(8))
-- 1(true)
```
<br />
<br />

### delete `(item)`
Will delete the first instance of the given `item` from list and will also return said list.
```lua
newlist = [1, 2, 2, 1, 3]
newlist.delete(1)
print(newlist)
-- [2, 2, 1, 3]


print([1, 2, 2, 1, 3].delete(1))
-- [2, 2, 1, 3]
```
<br />
<br />

### deleteAll `(item`
Will delete the all instances of the given `item` from list and will also return said list.
```lua
newlist = [1, 2, 2, 1, 3]
newlist.deleteAll(1)
print(newlist)
-- [2, 2, 3]


print([1, 2, 2, 1, 3].deleteAll(1))
-- [2, 2, 3]
```
<br />
<br />

### set
Will delete the all duplicates from list and will also return said list.
```lua
newlist = [1, 2, 2, 1, 3]
newlist.set
print(newlist)
-- [1, 2, 3]


print([1, 2, 2, 1, 3].set)
-- [1, 2, 3]
```
<br />
<br />

### count `(item)`
Will return how many times the given `item` appears in said list.
```lua
print([1, 2, 2, 1, 3].count(2))
-- 2
```
<br />
<br />

### mean
Will return the mean (average) of the said list.
```lua
print([1, 3, 8, 5, 1, 5, 0].mean)
-- 3.28571...
```
<br />
<br />

### median
Will return the smallest value in the list.
```lua
print([1, 3, 8, 5, 1, 5, 0].median)
-- 3
```
<br />
<br />

### mode
Will return the smallest value in the list.
```lua
print([1, 3, 8, 5, 1, 5, 0].mode)
-- 1
```
<br />
<br />

### all
Will return true if all values in said list are true.
```lua
print([true, true, false].all)
-- 0(false)
```
<br />
<br />

### any
Will return true if at least one values in said list are true.
```lua
print([true, true, false].any)
-- 1(true)
```
<br />
<br />

### applyFunction `(func)`
Will apply the given function `func` onto all items in the given list.
```lua
print([1.32, 124.234, 423.3, 32.24545].applyFunction(@floor))
-- [1, 124, 423, 32]
```