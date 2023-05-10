# Builtins

Builtins are divided into two categories:
- Builtin functions, which are globally available functions.
- Builtin methods, which are methods callable on instances of the harlock types.

## Table of Contents

- [Builtins](#builtins)
  - [Table of Contents](#table-of-contents)
- [Builtin Functions](#builtin-functions)
  - [hex](#hex)
  - [from\_hex](#from_hex)
  - [len](#len)
  - [set](#set)
  - [type](#type)
  - [open](#open)
  - [save](#save)
  - [print](#print)
  - [as\_bytes](#as_bytes)
  - [contains](#contains)
  - [hash](#hash)
- [`array` methods](#array-methods)
  - [array.map](#arraymap)
  - [array.pop](#arraypop)
  - [array.push](#arraypush)
  - [array.slice](#arrayslice)
  - [array.reduce](#arrayreduce)
- [```map``` methods](#map-methods)
  - [map.set](#mapset)
  - [map.pop](#mappop)
- [```set``` methods](#set-methods)
  - [set.add](#setadd)
  - [set.remove](#setremove)
- [```hex``` methods](#hex-methods)
  - [hex.record](#hexrecord)
  - [hex.size](#hexsize)
  - [hex.read\_at](#hexread_at)
  - [hex.write\_at](#hexwrite_at)
  - [hex.binary\_size](#hexbinary_size)
- [```elf``` methods](#elf-methods)
  - [elf.has\_section](#elfhas_section)
  - [elf.sections](#elfsections)
  - [elf.section\_address](#elfsection_address)
  - [elf.section\_size](#elfsection_size)
  - [elf.read\_section](#elfread_section)
  - [elf.write\_section](#elfwrite_section)
- [```bytes``` methods](#bytes-methods)
  - [bytes.read\_at](#bytesread_at)
  - [bytes.write\_at](#byteswrite_at)


# Builtin Functions

The following is a list of the builtin function available within the harlock language, alongside with their signatures.

## hex

```hex(int|array) -> string```

Converts an integer or a byte array to a hex-string.
When using integers, the 

## from_hex
```from_hex(string) -> array```

Converts a hex-string with no trailing '0x' to an array of bytes

## len
```len(string|array|map|set) -> int```

Returns the length of the passed collection type.

## set
```set(...hashable|iterable) -> set```

Builds a set starting from the passed elements.
If one of the elements is iterable, its elements are
iterated instead of adding the iterable itself.

## type
```type(any) -> string```

Returns the type of the object as a string.

## open
```open(string, string) -> file```

Attempts to open a file with the name of the first
argument, with the file type specified by the second argument.

## save
```save(hex_file|elf_file|bytes_file) -> no return```

Saves a previously opened file's contents unto the original file.

## print
```print(...) -> no return```

Prints every passed object as a string separated by a space, with
a newline character at the end.

## as_bytes
```as_bytes(hex_file|elf_file|bytes_file) -> array```

Returns an array containing the passed file as a stream of bytes.

## contains
```contains(any, array|map|set) -> bool```

Returns true if the collection contains the passed object.

## hash
```hash(array, string) -> array```

Returns an array containing the computed hash of the passed
array, using the specified algorithm.

# `array` methods

## array.map

```array.map(function) -> array```

Returns an array where the nth element is equals to the returned value of the passed function being called with the original array nth element as an input argument.

## array.pop
```array.pop() -> any```
Removes the last element from the array and returns it.

## array.push
```array.push(any) -> array```

Adds an element to the tail of the array and returns the new array.
The original array remains unchanged.

## array.slice
```array.slice(int, int) -> array```

Returns a sub-array slicing the original array in the [args[0]:args[1]) interval. This returns a new array and copies each element in the new array. Lists/Maps/Sets/Files are copied as references.

## array.reduce

```array.reduce(function [, any]) -> any```

Applies the passed function to each element of the array; the first argument gets used as the result of the previous iteration. An accumulator init value can be passed as an optional final argument.

# ```map``` methods

## map.set
```map.set(any, any) -> no return```

Adds the (arg[0], arg[1]) key value couple to the map. This mutates the map.

## map.pop
```map.pop(any) -> no return```

Removes the passed key from the map if it exists. This mutates the map.

# ```set``` methods

## set.add
```set.add(any) -> no return```

Adds the element to the set. This mutates the set.

## set.remove
```set.remove(any) -> no return```

Removes the passed element from the set if it exists. This mutates the set.

# ```hex``` methods

## hex.record
```hex.record(int) -> string```

Returns the nth record as a string, if it exists and is a valid index, or an error.

## hex.size
```hex.size(int) -> int```

Returns the size of the file as a number of records it contains.

## hex.read_at
```hex.read_at(int, int) -> array```

Attempts to read arg[1] number of bytes starting from arg[0] position.
This returns an array containing the data that would be found in the
corresponding .bin file obtained from the hex file as a byte stream.

## hex.write_at
```hex.write_at(int, array) -> no return```

Attempts to write the contents of the arg[1] byte array to the  arg[0] position. This mutates the hex file object but not the copy on disk. 

Call the save() function to make the changes persistent.

## hex.binary_size
```hex.binary_size(int) -> int```

Returns the size of the file as the actual number of bytes contained in the data section of the data records found within the hex file.

# ```elf``` methods

## elf.has_section
```elf.has_section(string) -> bool```

Returns whether the elf file contains a section with the passed name or not.

## elf.sections
```elf.sections() -> array```

Returns an array containing the section header names as strings.

## elf.section_address
```elf.section_address(string) -> int```
Returns the address of the specified section, if it exists.

## elf.section_size
```elf.section_size(string) -> int```

Returns the size of the specified section, if it exists.

## elf.read_section
```elf.read_section(string) -> array```

Attempts to read the contents of the specified section, if it exists, and returns it as a byte array.

## elf.write_section
```elf.write_section(string, array) -> no return```
Attempts to write the contents of the arg[1] byte array to the arg[0] section with arg[2] offset. This mutates the elf file object but not the copy on disk.

Call the save() function to make the changes persistent.

# ```bytes``` methods

## bytes.read_at
```bytes.read_at(int, int) -> array```

Attempts to read arg[1] number of bytes starting from arg[0] position.

This returns an array containing the data that would be found in the
corresponding .bin file obtained from the bytes file as a byte stream.

## bytes.write_at
```bytes.write_at(int, array) -> no return```
Attempts to write the contents of the arg[1] byte array to the  arg[0] position. This mutates the bytes file object but not the copy on disk.

Call the save() function to make the changes persistent.
