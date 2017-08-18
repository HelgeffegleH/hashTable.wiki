# Create a new hash table

	ht := new hashTable([size:=23])

* `size`, specify the desired size of the hash table. The actual size will be greater or equal to `size`. The table's size is automatically expanded as needed.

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
ht.splitAdd(keys,values,del:="`n", constVal:=false,isByref:=false)
```

* `keys`, a `del` delimited string of keys to add. Each `key` in `keys` must have a corresponing `value` in `values`
* `values`, a `del` delimited string of values to add. If `constVal` is true, `values` is considered a single value, see `constVal`.
* `del`, as string or number of any length, defining the delimiter in `keys` and `values`. Default is a line break ``"`n"``. 
* `constVal`, specify true if all `keys` should be associated with the same value, that is the parameter `values`.
* `isByref`, specify true if `keys` and `values` are passed by address. Default is false.

### Example

```autohotkey
keys:="a|b|cd"
values:="1|2|34"
ht.splitAdd(&keys, &values, "|", false, true)	; Omit the &-operator if, isByref:=false
msgbox(ht["a"] " " ht["b"] " " ht["c"])	; 1 2 34
```

### Looping the hash table
There is no way to loop through a hash table in any meaningful order. The pairs will be visited in a seemingly random order.
You cannot use ahk's built-in  `for`-loop to loop the hash table. Instead, you call the method `forEach`,

```autohotkey
[ret:=] forEach(callbackFn[, uParams:=0])
```

* `callbackFn`, a function name, `func` or `boundFunc` object, or a function pointer. This function will be called for each key/value pair in the hash table. See below.
* `uParams`, a pointer which will be passed to `callbackFn`. Intended to pass parameters if `callbackFn` is a function pointer.

About the callback function, `callbackFn`. If the callback funtion is not a function pointer it should be defined as,

```autohotkey
myFunc([key,value,hash,uParams]){
	return r
}
```
where `hash` is the hash code for `key` and the return value `r` determines how the loop should proceed,

* `r := 1`, proceed with the next key/value pair .
* `r := 0`, break the loop.
* `r := -1`, remove this key/value pair and proceed with the next pair.
* `r := -2`, remove this key/value pair and break the loop.

