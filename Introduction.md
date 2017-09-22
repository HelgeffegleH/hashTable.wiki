This is a custom associative array which can be used in a similar way as AHK's built-in arrays.

## Basic usage

Simple example,

```autohotkey
ht := new hashTable	; Create
ht[key] := value	; Set
value := ht[key]	; Get
ht := ""		; Destroy
```

## Features, a sample

* Fast insertion and and deletion. (`O(1)`)
* Insert from delimited string. See [splitAdd](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#add-multiple-keyvalue-pairs-in-one-call "Visit Hash Table docs")
* Case sensitive keys.
* No _forbidden_ keys.
* [`hasKey`](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#check-if-a-key-is-in-the-table "Visit Hash Table docs"), [`hasVal`](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#check-if-a-value-is-in-the-table "Visit Hash Table docs") and [`count`](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#getting-the-number-of-keyvalue-pairs "Visit Hash Table docs") methods.
* Optionally [persistent](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#persistent-tables), that is, tables can be automatically saved and restored between script runs. :new:
* Easy to extend (or modify) with complied functions.


## Limitations.

* Limited testing.
* One-dimensional.
* No object keys or values. (You can store addresses, eg, `&obj`)
* Due to `DllCall` overhead, smaller hash tables will perform slower than AHK built-in arrays.  A single `get` is likely slower than AHK's built-in arrays unless table / array is very big.


## When to use?

When you need a large, one-dimensional, dynamic, associative array with case sensitive keys. Also when you want to easily keep your data between script runs.

## How does it work?

The basis of a hash table is to transform each key to a hash code, which is then mapped to an index in the hash table. The expected time to set, get or remove an item is `O(1)`, that is, preformance is independent of the number of key/value pairs in the table. For more details see [__About the implementation__.](https://github.com/HelgeffegleH/hashTable/wiki/About-the-implementation)