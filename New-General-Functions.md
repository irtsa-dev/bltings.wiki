# General Functions
These functions do not extend from any of the current [object/class](https://codedocs.ghtools.xyz/conventions/#objects-and-classes) from **greyscript**. Instead, these functions are similar to the **System Functions** or "built-in" functions.

The following are a list of new functions that can be utilized.
<br />
<br />
<br />
<br />
<br />
<br />

### factors `(value)`
Will return a list of the factors of said number.
```lua
print(factors(20))
-- [1, 2, 4, 5, 10, 20]
```
<br />
<br />

### factorsPrime `(value)`
Will return a list of the prime factors of the said number.
```lua
print(factorsPrime(20))
-- [2, 2, 5]
```
<br />
<br />

### isPrime `(value)`
Will return true if said number is prime, false if otherwise (1 or 0).
```lua
print(isPrime(7))
-- 1(true)
```
<br />
<br />

### greatestCommonFactor `(Values)`
Will return the greatest common factor of the given `Values`.
```lua
print(greatestCommonFactor([10, 20, 55])
-- 5
```
<br />
<br />

### decimalpercent `(value)`
Will convert the number `value` into percentage form assuming the `value` is a decimal.
```lua
print(decimalpercent(10))
-- 1000
```
<br />
<br />

### percentdecimal `(value)`
Will convert the number `value` into decimal form assuming the `value` is a percentage.
```lua
print(percentdecimal(10))
-- 0.1
```
<br />
<br />

### percentmultiplier `(value)`
Will convert the number `value` into multiplier form assuming the `value` is a percentage.
```lua
print(percentmultiplier(10))
-- 1.1
```
<br />
<br />

### multiplierpercent `(value)`
Will convert the number `value` into percentage form assuming the `value` is a multiplier.
```lua
print(multiplierpercent(10))
-- 900
```
<br />
<br />

### decimalfraction `(value)`
Will convert the number `value` into fraction form assuming the `value` is a decimal.
```lua
print(decimalfraction (10))
-- "61/200"
```
<br />
<br />

### baseToDecimal `(value, base)`
Will convert the number `value` variable assuming base 10 into given `base` base and will return as list.
```lua
print(baseConvert(100, 7))
-- [2, 0, 2]
```
<br />
<br />

### decimalToBase `(value, base)`
Will convert the number `value` variable into base 10 from given `base` and will return as number.
```lua
print(baseToDecimal("4d2", 16))
-- 1234
```
<br />
<br />

### hex `(value)`
Will return the number `value` variable assuming number is base 10 as a hexidecimal string.
```lua
print(hex(100))
-- "64"
```
<br />
<br />

### bin `(value)`
Will return the number `value` variable assuming number is base 10 as a binary string.
```lua
print(bin(100))
-- "1100100"
```
<br />
<br />

### oct `(value)`
Will return the number `value` variable assuming number is base 10 as a octal string.
```lua
print(oct(100))
-- "144"
```
<br />
<br />

### all `(value)`
Will return true if all values in given list `Values` are true.
```lua
print(all([true, true, false])
-- 0(false)
```
<br />
<br />

### any `(value)`
Will return true if at least one values in given list `Values` are true.
```lua
print(any([true, true, false])
-- 1(true)
```
<br />
<br />

### foldercount `(folder)`
Will return how many folders are in the given folder `folder`, will return null if folder is not of type `file`(folder).
```lua
folder = get_shell.host_computer.File("/home")
print(foldercount(folder))
-- 3
```
<br />
<br />

### filecount `(folder)`
Will return how many files are in the given folder `folder`, will return null if folder is not of type `file`(folder).
```lua
folder = get_shell.host_computer.File("/etc")
print(filecount(folder))
-- 3
```
<br />
<br />

### open_ports `(router)`
Will return a list of open used ports on the given router `router`.
```lua
print(open_ports(get_router))
-- [port, port, port, port]
```
<br />
<br />

### closed_ports `(router)`
Will return a list of closed used ports on the given router `router`.
```lua
print(closed_ports(get_router))
-- [port, port]
```
<br />
<br />

### filehash `(file)`
Will return the md5 hash of the file contents of the given file `file`.
```lua
print(filehash(get_shell.host_computer.File("/etc/passwd")))
-- returns "e2d0144aa03278f03fb1d50c1c46b7ca"
```
<br />
<br />

### folderhash `(folder)`
Will return the md5 hash of all child folder and file paths concatenated of the given folder `folder`.
```lua
print(folderhash(get_shell.host_computer.File("/home")))
-- returns "9c746492c2295b799aa637d641b3998a"
```
<br />
<br />

### nlog`(number)`
Will return the natural log of the provided number `number`.
```lua
print(nlog(100))
-- returns 4.62607
```
<br />
<br />

### log10`(number)`
Will return the log with the base of 10 of the provided number `number`.
```lua
print(log10(100))
-- returns 2
```
<br />
<br />

### e
Will return Euler's number.
```lua
print(e)
-- returns 2.718281828459045
```
<br />
<br />

### rndint`(min, max)`
Will return a random whole number between the provided `min` and `max` values inclusive.
```lua
print(rndint(0, 2))
-- returns 1
```
<br />
<br />

### rnduni`(min, max, decimals)`
Will return a random decimal number between the provided `min` and `max` values inclusive, rounded to the given `decimal` decimal places.
```lua
print(rndint(0, 2, 4))
-- returns 1.3455
```