To create a valid variable, you must first understand what can and can't be a variable.

# Criteria:
- A single value cannot be less than one byte (8 bits) or greater than 64 bits.
- A valid integer or character (currently signed, aka negative numbers, are not supported.)
- A singular variable or an array.

Now that you understand, lets talk about defining a variable in the File Pattern.

# Defining a Variable
To define a variable, all you need to do is follow this example.
```yml
name: # The name of the variable
   size: u8 # The size of the variable.
   address: 0x00 # The address of the variable.
```
## Names
You can name the variable anything that the YAML format allows as valid name. You can check this by downloading a YAML extension for your favorite editor.
## Sizes
- `u8`
- `u16`
- `u32`
- `u64` (needs to be implemented)
- `char8` (needs to be implemented)
- `char16` (only in arrays for now)
## Addresses
For consistency reasons, try always using hexadecimals instead of regular decimals.
*Use this -> `0x0C`*
*Instead of that -> `12`*
# Arrays
To define an array, place the size of the array in square brackets to the right of the regular size type you want to use:
```yml
example:
   size: char16[0x0C] # or decimal (e.g. 12)
   address: 0xF8
```
