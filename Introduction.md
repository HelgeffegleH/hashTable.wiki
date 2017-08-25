# Hash table

This is a custom associative array which can be used in a similar way as AHK's built-in arrays. Simple example,

```autohotkey
ht := new hashTable	; Create
ht["key"] := value	; Set
msgbox(ht["key"])	; Get
```

The basis of a hash table is to transform each key to a hash code, which is then mapped to an index in the hash table. The expected time to set, get or remove an item is `O(1)`, independent from the number of key/value pairs in the table.