Variables are great for values that need a byte or more, however, there are instances where you might want to get or set a value less than a single byte. There are a few reason why developers  might want to do this:
1. For reducing file size by combining multiple values together in a single byte. 
	This ->`1010`|`1111` takes up a single byte instead of two bytes like this -> 0000`1010`|0000`1111`
2. For Booleans or flags, which only require a single bit to store it's state.
3. Abstraction. It is harder for a regular human to figure out what a value is when it is stored in binary chunks instead of a hex number.
# Defining a Bitfield
To define a bitfield, write it like a regular variable, except replace the `size` section with `bits`.
```yml
example: # Name of the bitfield
  address: 0x00 # The start of the bitfield.
  bits: # The bits inside the bitfield.
    value1: 4 #This is the size of the value.
    flag1: 1
    value2: 4
    flag2: 1
```
By the way, bitfields are able span across more than 64 bits and be between two bytes, so you do not need to worry about splitting the bitfield into smaller chunks.
## Padding
Sometimes, you might not care about the bits between two values. For this reason, file patterns allow you to add padding by adding the `pad` keyword before an amount of bits, which will skip the value and continue to the next without adding the value to the final result.

```yml
example:
  address: 0x00
  bits:
    value1: 4 
    flag1: pad 1 # The final result will not have flag1, and just skips by one bit.
    value2: 4
    flag2: 1
```
