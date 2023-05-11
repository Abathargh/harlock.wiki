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
When using byte arrays, the hex-string will not have the '0x' prefix.

**Usage:**

```harlock
>>> hex(255)
0xff
>>> hex(12000)
0x2ee0
>>> hex([0xca, 0xfe, 0x01, 0x02])
cafe0102
```

## from_hex
```from_hex(string) -> array```

Converts a hex-string with no trailing '0x' to an array of bytes

**Usage:**


```harlock
>>> from_hex("beefcafe") 
[190, 239, 202, 254]
>>> from_hex(hex([0xbe, 0xef, 0xca, 0xfe]))
[190, 239, 202, 254]
```

## len
```len(string|array|map|set) -> int```

Returns the length of the passed collection type.

**Usage:**

```harlock
>>> [len("test"), len([1,2]), len({"a": 1, "b": 2, "c": 3}), len(set(1, 2, 3))]
[4, 2, 3, 3]
```

## set
```set(...hashable|iterable) -> set```

Builds a set starting from the passed elements.

If one of the elements is iterable, its elements are iterated instead of adding the iterable itself.

**Usage:**

```harlock
>>> set(3, 4, [5, 7, "test"], {"c": 0})
set(test, c, 3, 4, 5, 7)
```

## type
```type(any) -> string```

Returns the type of the object as a string.

**Usage:**

```harlock
>>> [type(1), type(type), type(fun(x){}), type("test")]
[Int, Builtin Function, Function, String]
```

## open
```open(string, string) -> file```

Attempts to open a file with the name of the first argument, with the file type specified by the second argument.

Valid file types are:
- hex, which creates a new instance of ```Hex File``` type. 
- elf, which creates a new instance of ```Elf File``` type. 
- bytes, which creates a new instance of ```Bytes File``` type. 

**Usage:**

```harlock
>>> var h = open("small.hex", "hex")
>>> h
:100000000C9438000C9442000C9442000C94420072
:100010000C9442000C9442000C9442000C94420058
:100020000C9442000C9442000C9442000C94420048
:100030000C9442000C9442000C9442000C94420038
:100040000C9442000C9442000C9442000C94420028
:100050000C9442000C9442000C9442000C94420018
:100060000C9442000C9442000C9442000C94420008
:1000700011241FBECFEFD0E1DEBFCDBF0E944400F0
:0E0080000C9445000C940000FFCFF894FFCFC5
:00000001FF
>>>
>>> var e = open("small.elf", "elf")
>>> e
ElfFile(@small.elf) {
  Sections: [ .data .text .comment .note.gnu.avr.deviceinfo .debug_aranges .debug_info .debug_abbrev .debug_line .debug_str .debug_line_str .symtab .strtab .shstrtab ]
}
>>>
>>> var b = open("small.bin", "bytes")
>>> b
12, 148, 56, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 12, 148, 66, 0, 17, 36, 31, 190, 207, 239, 208, 225, 222, 191, 205, 191, 14, 148, 68, 0, 12, 148, 69, 0, 12, 148, 0, 0, 255, 207, 248, 148, 255, 207
>>> 
```

## save
```save(hex_file|elf_file|bytes_file) -> no return```

Saves a previously opened file's contents unto the original file.

**Usage:**

```harlock
>>> var b = open("small.bin", "bytes")
>>> save(b)
```

## print
```print(...) -> no return```

Prints every passed object as a string separated by a space, with
a newline character at the end.

**Usage:**

```harlock
>>> print("Hello world!")
Hello world!
```

## as_bytes
```as_bytes(hex_file|elf_file|bytes_file) -> array```

Returns an array containing the passed file as a stream of bytes.

**Usage:**

```harlock
>>> var h = open("small.hex", "hex")
>>> as_bytes(h)
[58, 49, 48, 48, 48, 48, 48, 48, 48, 48, 67, 57, 52, 51, 56, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 55, 50, 13, 10, 58, 49, 48, 48, 48, 49, 48, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 53, 56, 13, 10, 58, 49, 48, 48, 48, 50, 48, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 52, 56, 13, 10, 58, 49, 48, 48, 48, 51, 48, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 51, 56, 13, 10, 58, 49, 48, 48, 48, 52, 48, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 50, 56, 13, 10, 58, 49, 48, 48, 48, 53, 48, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 49, 56, 13, 10, 58, 49, 48, 48, 48, 54, 48, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 67, 57, 52, 52, 50, 48, 48, 48, 56, 13, 10, 58, 49, 48, 48, 48, 55, 48, 48, 48, 49, 49, 50, 52, 49, 70, 66, 69, 67, 70, 69, 70, 68, 48, 69, 49, 68, 69, 66, 70, 67, 68, 66, 70, 48, 69, 57, 52, 52, 52, 48, 48, 70, 48, 13, 10, 58, 48, 69, 48, 48, 56, 48, 48, 48, 48, 67, 57, 52, 52, 53, 48, 48, 48, 67, 57, 52, 48, 48, 48, 48, 70, 70, 67, 70, 70, 56, 57, 52, 70, 70, 67, 70, 67, 53, 13, 10, 58, 48, 48, 48, 48, 48, 48, 48, 49, 70, 70, 13, 10]
```

## contains
```contains(any, array|map|set) -> bool```

Returns true if the collection contains the passed object.

**Usage:**

```harlock
>>> [contains([1, 2], 1), contains({"k1": 0, "k2": 1}, "k1"), contains(set(4, 5, "t"), "t")]
[true, true, true]
```

## hash
```hash(array, string) -> array```

Returns an array containing the computed hash of the passed array, using the specified algorithm.

Currently supported algorightms are:
- sha1
- sha256
- md5

**Usage:**

```harlock
>>> hash([1, 2, 3], "sha1")
[112, 55, 128, 113, 152, 194, 42, 125, 43, 8, 7, 55, 29, 118, 55, 121, 168, 79, 223, 207]
>>> hash([1, 2, 3], "sha256")
[3, 144, 88, 198, 242, 192, 203, 73, 44, 83, 59, 10, 77, 20, 239, 119, 204, 15, 120, 171, 204, 206, 213, 40, 125, 132, 161, 162, 1, 28, 251, 129]
>>> hash([1, 2, 3], "md5")
[82, 137, 223, 115, 125, 245, 115, 38, 252, 221, 34, 89, 122, 251, 31, 172]
```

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
