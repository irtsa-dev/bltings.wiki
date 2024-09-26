# Number Functions
These functions extend from the current **Number** [object/class](https://codedocs.ghtools.xyz/conventions/#objects-and-classes) from **greyscript**.

The following are a list of new functions that can be utilized.
<br />
<br />
<br />
<br />
<br />
<br />

### factors
Will return a list of the factors of said number.
```lua
x = 20
print(x.factors)
-- [1, 2, 4, 5, 10, 20]


print((20).factors)
-- [1, 2, 4, 5, 10, 20]
```
<br />
<br />

### factorsPrime
Will return a list of the prime factors of the said number.
```lua
x = 20
print(x.factorsPrime)
-- [2, 2, 5]


print((20).factorsPrime)
-- [2, 2, 5]
```
<br />
<br />

### isPrime
Will return true if said number is prime, false if otherwise (1 or 0).
```lua
x = 7
print(x.isPrime)
-- 1(true)


print((7).isPrime)
-- 1(true)
```
<br />
<br />

### decimalpercent
Will convert the said number into a percent assuming said number is a decimal.
```lua
x = 10
print(x.decimalpercent)
-- 1000


print((10).decimalpercent)
-- 1000
```
<br />
<br />

### percentdecimal
Will convert the said number into a decimal assuming said number is a percent.
```lua
x = 10
print(x.percentdecimal)
-- 0.1


print((10).percentdecimal)
-- 0.1
```
<br />
<br />

### percentmultiplier
Will convert the said number into a multiplier assuming said number is a percent.
```lua
x = 10
print(x.percentmultiplier)
-- 1.1


print((10).percentmultiplier)
-- 1.1
```
<br />
<br />

### multiplierpercent
Will convert the said number into a percent assuming said number is a multiplier.
```lua
x = 10
print(x.multiplierpercent)
-- 900


print((10).multiplierpercent)
-- 900
```
<br />
<br />

### decimalfraction
Will convert the said number into a fraction assuming said number is a decimal.
```lua
x = 0.305
print(x.decimalfraction)
-- "61/200"


print((0.305).decimalfraction)
-- "61/200"
```