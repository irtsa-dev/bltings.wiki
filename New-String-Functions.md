# String Functions
These functions extend from the current **String** [object/class](https://codedocs.ghtools.xyz/conventions/#objects-and-classes) from **greyscript**.

The following are a list of new functions that can be utilized.
<br />
<br />
<br />
<br />
<br />
<br />

### capitalize
Will capitalize the first letter of said string.
```lua
print("hello!".capitalize)
-- "Hello!"
```
<br />
<br />

### lfill `(amount, filler)`
Will fill space on the left side of the said string using `filler` until the length of the string is equal to `amount`.
```lua
print("hello".lfill(20))
-- "000000000000000hello"


print("hello".lfill(10, " "))
-- "               hello"
```
<br />
<br />

### rfill `(amount, filler)`
Will fill space on the right side of the said string using `filler` until the length of the string is equal to `amount`.
```lua
print("hello".lfill(20))
-- "hello000000000000000"


print("hello".lfill(10, " "))
-- "hello               "
```
<br />
<br />

### format `(Variables)`
Will replace instances of `"{}"` in said string with items given in `Variables` in the order of the given `Variables`.
```lua
print("Hello {}! Today is {}.".format(["User","Friday"]))
-- "Hello User! Today is Friday."
```
<br />
<br />

### group `(groupsize)`
Will split the string into a list comprising of substrings of sizes equal to `groupsize`.
```lua
print("Hello! How are you?".group(3))
-- ["Hel", "lo!", " Ho", "w a", "re ", "you", "?"]
```
<br />
<br />

### list
Will return the string as a list.
```lua
print("hello!".list)
-- ["h", "e", "l", "l", "o", "!"]
```