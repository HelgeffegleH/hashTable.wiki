## Table of contents

* [Basic key/value methods](https://github.com/HelgeffegleH/hashTable/wiki/Documentation/basic-keyvalue-methods)
	* [Create a new hash table](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#create-a-new-hash-table)
	* [Destroy the hash table](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#destroy-the-hash-table)
	* [Add a key/value pair](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#add-a-keyvalue-pair)
	* [Get a value from a key](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#get-a-value-from-a-key)
	* [Remove a key/value pair](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#remove-a-keyvalue-pair)
	* [Check if a key is in the table](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#check-if-a-key-is-in-the-table)
	* [Check if a value is in the table](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#check-if-a-value-is-in-the-table)
	* [Find a key associated with a value](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#find-a-key-associated-with-a-value)
	* [Add multiple key/value pairs in one call](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#add-multiple-keyvalue-pairs-in-one-call)
	* [Copy key/value pairs from one table to another](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#copy-all-keyvalue-pairs-from-one-table-to-another) 
 :new:
* [Persistent tables](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#persistent-tables)  :new: 

* [Saving and loading to and from file](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#saving-and-loading-the-table-to-and-from-file) :new:
	* [Saving](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#saving)
	* [Loading](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#loading)
	
* [Looping](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#looping-the-hash-table)
	* [Regular For-loop](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#regular-for-loop) :new:
	* [Advanced](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#advanced)
		* [Looping function](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#looping-function)
		* [Looping by value](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#looping-by-value)
* [Misc](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#misc-methods)
	* [Cloning the hash table](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#cloning-a-hash-table)
	* [Getting the number of key/value pairs](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#getting-the-number-of-keyvalue-pairs)
	* [Set / Get the maximum load](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#set--get-the-maximum-load)
	* [Getting the length of the hash table](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#getting-the-length-of-the-hash-table)
	* [Rehashing the hash table (setting the length)](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#rehashing-the-hash-table-setting-the-length)
* [Viewing and printing the table](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#viewing-and-printing-the-table)
	* [Converting to string](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#converting-to-string)
	* [View the table in a TreeView](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#view-the-table-in-a-treeview)
	* [Show table data in a msgbox](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#show-table-data-in-a-msgbox)

## Basic key/value methods.

### Create a new hash table

```autohotkey
ht := new hashTable([length:=23, path:=""])
```

* `length`, specify the desired length of the hash table. The actual length will be greater or equal to `length`. The table's length is automatically expanded as needed.
* `path`, the path, including the filename, to where the table will be saved. Path can be full or relative to the working directory. See [Persistent tables](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#persistent-tables) below.

In the following, `ht` denotes a hash table.

### Destroy the hash table

To free the hash table, simply release the last reference to it,

```autohotkey
ht := ""
```

### Add a key/value pair

	ht[key] := value

* `key`, any string or number that will be associated with `value`.
* `value`, any string or number that will be refered to by `key`.

### Get a value from a key
	
	value := ht[key]

* `key`, the key which `value` is to be retrieved.
* `value`, return, the value associated with `key`, blank if `key` is not associated with any value.

### Remove a key/value pair
```autohotkey
bool:= ht.delete(key)
```
* `key`, the key to remove. If `key` is in the table, its associated value is also removed.
* `bool`, return, `true` if `key` was removed. If `key` is not in the table, `bool` will be `false`.

### Check if a key is in the table
```autohotkey
bool := ht.hasKey(key)
```
* `key`, the string or number to search for.
* `bool`, return, `true` if `key` is associated with a value in the table. Else `false`.

### Check if a value is in the table

	bool := ht.hasVal(value)

* `value`, the string or number to search for.
* `bool`, return, `true` if there is a `key` in the table, associated with `value`. Else `false`.

The search is linear.
### Find a key associated with a value

	key := ht.valGetKey(value)

* `value`, the string or number to search for.
* `key`, return, the _first_ `key` in the table, which is associated with `value`. If `value` is not in the table, `key` is blank.

The search is linear.


### Add multiple key/value pairs in one call
Similar to **AHK's** [`strSplit`](https://lexikos.github.io/v2/docs/commands/StrSplit.htm "Visit ahk docs") and [`object([key1,val1,...,keyN,valN])`](https://lexikos.github.io/v2/docs/Objects.htm#Usage_Associative_Arrays "Visit ahk docs"),

```autohotkey
ht.splitAdd(keys, values [,del:="`n", constVal:=false,isByref:=false])
```

* `keys`, a `del` delimited string of keys to add. Each `key` in `keys` must have a corresponing `value` in `values`
* `values`, a `del` delimited string of values to add. If `constVal` is `true`, `values` is considered to be a single value to be used for every key in `keys`, see `constVal`.
* `del`, as string or number of any length, defining the delimiter in `keys` and `values`. Default is a line break ``"`n"``. 
* `constVal`, specify `true`  if all `keys` should be associated with the same value, that is the parameter `values`.
* `isByref`, specify `true` if `keys` and `values` are passed by address. Default is `false`.

Note, in contrast to `strSplit` and `object`, `splitAdd` can be called multiple times to add new key/value pairs to the same table.

### Example 1

The simplest way,

```autohotkey
keys:="a|b|cd"
values:="1|2|34"
ht.splitAdd(keys, values, "|")	
msgbox(ht["a"] " " ht["b"] " " ht["cd"])	; 1 2 34
```

### Example 2

If `keys` and `values` are huge, passing them by address is more efficient,

```autohotkey
keys:="a|b|cd"
values:="1|2|34"
ht.splitAdd(&keys, &values, "|", constVal:=false, isByref:=true)	; Omit the &-operator if, isByref:=false
msgbox(ht["a"] " " ht["b"] " " ht["cd"])	; 1 2 34
```

### Example 3

To make all keys have the same value, specify `constVal:=true`,

```autohotkey
keys:="a|b|cd"
value:="1|2"
ht.splitAdd(keys, value, "|", constVal:=true)	
msgbox(ht["a"] " " ht["b"] " " ht["cd"])	; 1|2 1|2 1|2
```

**Note**: In example 3, value can contain the delimiter, but doesn't have to.

### Copy all key/value pairs from one table to another

```autohotkey
ht.copyFrom(htb)
```

`htb`, hashTable, the hash table which key/value pairs will be copied and added to `ht`. `htb` is unaffected by the operation. Equal keys in `ht` and `htb` will get the values of those in `htb`. 

## Persistent tables

Persistent tables are automatically saved to file when released (eg on `ht:=""` or `exitApp()`) and loaded back from file on the next script run (or if remade in the same run). You can make your table persistent by specifying a path when creating the table. Example,

```autohotkey
ht := new hashTable(length, "myTables\myTable") ; Full path or relative to the working directory (A_WorkingDir)
```

Tables which were not created as persistent can be made persistent at any time,

```autohotkey
ht.makePersistent(path)
```

* `path`, the path, including the filename, to where the table will be saved. Path can be full or relative to the working directory.

A persistent table can be made _not persistent_ by calling,

```autohotkey
ht.makeNotPersistent()
```

To delete the table from disk, either manually delete it in your file browser, or call

```autohotkey
ht.deletePersistentFile()
```

**Note**: Deleting the persistent file doesn't make the table not persistent, you need to also call `ht.makeNotPersistent()` otherwise the file you deleted will be remade when the table is released.

To check wether a table is persistent, use

```autohotkey
bool := ht.isPersistent()
```

* `bool`, return, `true` if the table is persistent, else `false`.

To check if a persistent table was loaded from file on creation, use

```autohotkey
bool := ht.loadedFromFile()
```

* `bool`, return, `true` if the table was loaded from file on creation, else `false`.

A persistent table's path can be retrieved with,

```autohotkey
path := ht.getPath()
```

* `path`, the path, including the filename, to where a persistent table will be or has been saved to. Path can be full or relative to the working directory.


## Saving and loading the table to and from file

Any table, persistent or not, can be saved to file,

## Saving

```autohotkey
ht.toFile(path)
```

* `path`, the path, including the filename, to where the table will be saved. Path can be full or relative to the working directory.

### Loading

Table data saved to file can be added to any hash table,

```autohotkey
ht.loadFromFile(path)
```

* `path`, the path, including the filename, to where the table will be saved. Path can be full or relative to the working directory.

**Note**: You can use `loadFromFile()` any number of times on any number of files, at any time, on the same table.

## Looping the hash table
There is no way to loop through (_traverse_) a hash table in any meaningful order. The pairs will be visited in a seemingly random order. In addition, the order will not be preserved after rehashing (_expanding_). The hash tables can be looped via ahk's `for`-loop command or via (advanced) function loop. See below.

### Regular for-loop

You can use ahk's built-in `for`-loop to loop the hash table,

```autohotkey
for key [, value] in ht
```

When looping the hash table using the regular `for`-loop, this quote from the ahk documentation applies, _Existing key-value pairs may be modified during the loop, but inserting or removing keys may cause some items to be skipped or enumerated multiple times._

### Advanced

In addition to the regular `for`-loop, you can loop the hash table in compiled `c` code via a callout function, which can be a script function,  `func` or `boundfunc` object, or a pointer to a compiled function.

### Looping function

```autohotkey
[ret:=] ht.forEach(calloutFn [, uParams:=0])
```

* `calloutFn`, a function name, `func` or `boundFunc` object, or a function pointer. This function will be called for each key/value pair in the hash table. See below.
* `uParams`, a pointer which will be passed to `calloutFn`. Intended to pass parameters if `calloutFn` is a function pointer.
* `ret`, return value, one of the following, `0` if the loop was terminated early, `1` if the loop completed, `-2` if the loop was terminated after removing a key/value pair.

__About the callout function__, `calloutFn`. If the callout funtion is **not** a function pointer it should be defined as,

```autohotkey
myFunc([key, value, ind, hash, uParams]){
	return r
}
```
where `ind` is the iteration index, `1,...,`[`count`](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#getting-the-number-of-keyvalue-pairs "See count below"). `hash` is the hash code for `key` and the return value `r` determines how the loop should proceed,

* `r := 1`, proceed with the next key/value pair .
* `r := 0`, break the loop.
* `r := -1`, remove this key/value pair and proceed with the next pair.
* `r := -2`, remove this key/value pair and break the loop.

Note that if the callout function is a `boundFunc`, `myFunc` should be defined as,

```autohotkey
myFunc(boundParam1,...,boundParamN [, key, value, ind, hash, uParams])
```

The callout function is defined in `c` as,

```c
typedef int __cdecl (*calloutFn)(unsigned short*,unsigned short*,unsigned int,unsigned int,unsigned int,void*);
```

Hence, if you pass a function pointer to `forEach()` it must adhere to that definition. Example for a script function, `fPtr := registerCallback("myFunc", "cdecl Fast")`. `Fast` option if ok. Then, 

```autohotkey
myFunc([key, value, ind, cbid, hash, uParams]){
	return r
}
```
where, `key` and `value` are pointers. To retrieve the strings, use, eg `thisKey:=strGet(key)`. `cbid` is for internal use, it is incremented by one, at every call to `forEach`.

**Note** on performance, the fastest way to loop your hash table is via the `forEach()` method using a compiled function, the second fastest is using `registerCallback("scriptFunction","Fast cdecl")`.

### Looping by value
Instead of looping through all key/value pairs, you can visit only those key/value pairs which has a specific value. 

```autohotkey
[ret:=] ht.forEachVal(value, calloutFn [, uParams:=0])
```

* `value`, the value to consider.
* `calloutFn`, same as for `forEach`, except it is only called for key/value pairs which has a value equal to that specified by `value`.
* `uParams`, same as for `forEach`.
* `ret`, same as for `forEach`.

The search for value is linear.

__Note:__ It is not safe to add or remove key/value pairs and then return a negative value from the callout function. The implementation supports nested loops, however,  is is not safe to return a negative value from a nested loop. This might change.

## Misc methods.

### Cloning a hash table

```autohotkey
newHt := ht.clone()
```

* `newHt`, return, a new hash table which have identical key/value pairs, length and maxLoad as `ht`. Changing `ht` after it has been cloned does not affect `newHt`. 

### Getting the number of key/value pairs.

	count := ht.count()

* `count`, the number of key/value pairs in the hash table.

### Set / Get the maximum load

The maximum load defines the maximum number of key/value pairs in the hash table before the table needs expand its length and be rehashed. The hash table is rehashed if `count > maxLoad * length`.

	maxLoad := ht.getMaxLoad()

* `maxLoad`, double, the current maximum load of the hash table.

```autohotkey
[prevLoad := ] ht.setMaxLoad(newMaxLoad)
```

* `newMaxLoad`, double, the new maximum load of the hash table.
* `prevLoad`, double, return, the previous maximum load of the hash table.

### Getting the length of the hash table

	length := ht.length()

* `length`, the length of the hash table. That is the number of hash codes available. The hash codes are `0,...,length-1`.

### Rehashing the hash table (setting the length)

The table is automatically expanded as needed, see the above paragraph. However, it is never automatically scaled down. Whenever desired, you can rehash the table, either expand or scale down by calling,

	[prevLength := ] ht.rehash([newLength:=0])

* `newLength`, the desired new length of the table, if omitted (or `0`), a new length is automatically choosen such that the hash table is half way from reaching its maximum load.
* `prevLength`, return, the previous length of the hash table.

## Viewing and printing the table

The methods for converting to string has been improved and are now usable (i.e., fast) on any size table.

### Converting to string

There are three methods for converting the table data to a string,

	str := ht.toString([del1:="`t=`t",del2:="`n"])

* `del1`, key/value delimiter, the delimiter between a key and its value.
* `del2`, pair delimiter, the delimiter between two pairs.
* `str`, string, a delimited string of the key/value pairs in the table. 

Example output, default delimiters

	keyX	=	valX
	keyY	=	valY
	; ...

To only print the keys,
```autohotkey
str := ht.keysToString([del:="`n"])
```
* `del`, key delimiter, the delimiter between two keys.
* `str`, string, a delimited string of the keys in the table. 

To only print the values,
```autohotkey
str := ht.valsToString([del:="`n"])
```
* `del`, value delimiter, the delimiter between two values.
* `str`, string, a delimited string of the values in the table. 

__Note:__ These methods are not suitable for converting a huge table to a string. 

### View the table in a TreeView

Open a `gui` window with a tree view, where each key/value pair is listed under their respective hash code. The script waits for the window to close before proceeding.

	ht.toTree([opt:=""])

* `opt`, gui control options for the `TreeView`.

__Note: The `toTree` method is not available in the `v1` version.__ Also, you should avoid using this on a huge table, for example, `10000` key/value pairs takes about a second or two, while `100000` takes a few minutes.

### Show table data in a msgbox
Shows the values of the hash tables `tableData` struct, see [`hash.h`](https://github.com/HelgeffegleH/hashTable/blob/master/c%20source/hash.h)

```autohotkey
[str :=] printTableData([show:=true])
```

* `show`, if true the table data is printed in a `msgbox`. If `false`, the msgbox is not shown.
* `str`, return, a string containing the table data.