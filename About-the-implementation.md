### Implementation
The table is implemented using _chaning_, or _bucket hashing_.

### C source definition

The table is defined in [`hash.h`](https://github.com/HelgeffegleH/hashTable/blob/master/c%20source/hash.h), specifically,
```c
struct tableData {
	node** nodes;				
	unsigned int* tableSizes;	
	double maxLoad;			
	unsigned int length;		
	unsigned int numkeys;		
	unsigned int nextLenInd;
};
```
where each key/value pair is stored in a node structure, 
```c
struct node {
	node* next;
	unsigned short* key;
	unsigned short* val;
};
```

and placed in the `nodes` array, at the key's corresponding hash code (_bucket_). All keys with the same hash code form a linked list of nodes (_chaning_).

### Hash code

A key's hash code is calculated with the formula,

![hash formula](https://github.com/HelgeffegleH/hashTable/blob/master/wikiImages/hash.png?raw=true)

where `h=h(k)` is the hash code for key `k` of length `l`. `ki` is the unicode value of the `i:th` character in `k`. The hash code is then mapped to an index in the `nodes` array by letting `h = h % length;` where `%` is the _modulus operator_ in `c`

### Table length

The current [length](https://github.com/HelgeffegleH/hashTable/wiki/Documentation#getting-the-length-of-the-hash-table) of the table is stored in `length` member of `struct tableData`. When the table is expanded, the next length is determined by the value at `tableSizes[nextLenInd]`. This array is defined in the AHK code, via `static arraySizes`. Hash tables perform better at lengths that are prime number, hence the fixed list of lengths. When memory is an issue, optimise the load factor and or `static arraySizes`.