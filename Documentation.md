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


### Check if a key is in the table

	bool := ht.hasKey(key)

* `key`, the string or number to search for.
* `bool`, return, `true` if `key` is associated with a value in the table. Else `false`.

### Check if a value is in the table

	bool := ht.hasVal(value)

* `value`, the string or number to search for.
* `bool`, return, `true` if there is a `key` in the table, associated with `value`. Else `false`.

The search is linear.
### Find a associated with a value

	key := ht.valGetKey(value)

* `value`, the string or number to search for.
* `key`, return, the _first_ `key` in the table, associated with `value`. If value is not in the table, `key` is blank.

The search is linear.
