## Basic key/value methods.

[Docs](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#create-a-new-hash-table)

```autohotkey
ht := new hashTable([size:=23])	; Create a new hash table.
ht := ""			; Destroy the hash table
ht[key] := value		; Add a key/value pair.
value := ht[key]		; Get a value from a key.
bool:= ht.delete(key)		; Remove a key/value pair, true if deleted.
bool := ht.hasKey(key)		; Check if a key is in the table, true if key is in table.
bool := ht.hasVal(value)	; Check if a value is in the table, true if value exist in table.
key := ht.valGetKey(value)	; Find a key associated with a value.
ht.splitAdd(keys, values [,del:="`n", constVal:=false,isByref:=false]) ; Add multiple key/value pairs in one call.
```

## Looping

[Docs](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#looping-the-hash-table)

```autohotkey
[ret:=] forEach(calloutFn [, uParams:=0]) 		; Looping the hash table, calloutFn -> myFunc([key, value, hash, uParams]).
[ret:=] forEachVal(value, calloutFn [, uParams:=0])	; Looping by value.
```

## Misc

[Docs](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#misc-methods)

```autohotkey
newHt := ht.clone()				; Clone the hash table.
count := ht.count() 				; Getting the number of key/value pairs.
length := ht.length() 				; Getting the length of the hash table. 
maxLoad := ht.getMaxLoad() 			; Get the maximum load.
[prevLoad := ] ht.setMaxLoad(newMaxLoad)	; Set the maximum load.
[prevLength := ] ht.rehash([newLength:=0])	; Rehashing the table.
```

## Viewing and printing the table

[Docs](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#viewing-and-printing-the-table)

```autohotkey
str := ht.toString([del1:="`t=`t",del2:="`n"])	; Convert the hash table to a string.
str := ht.keysToString(del:="`n")		; Only prints keys.	
str := ht.valsToString(del:="`n")		; Only prints values.
ht.toTree([opt:=""])				; View the table in a TreeView (Only for the v2 version).
[str :=] printTableData([show:=true])		; Show table data in a msgbox.
```