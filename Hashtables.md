# Hashtables
* Hash: this is the result of some algorithm taking an incoming string and converting it into a value that could be used for either security or some other purpose
* Buckets: A bucket is what is contained in each index of the array of the hashtable. Each indicie is a bucket
* Collisions: A collision is what happens when more than one key gets hashed to the same location of the hashtable
* Why do we use hashtables: hold unique values, dictionary, library
* What are hashtables: data structure that utilize key value pairs. This means every Node or Bucket has both a key, and a value
* hashtable is the ability to store the key into this data structure, and quickly retrieve the value
* hash: encode the key that will eventually map to a specific location in the data structure that we can look at directly to retrieve the value
* hashing structure: their output is determined only by their input. The same key should always produce the same hash code.
* creating a hash: created from an array
* collisions: occurs when more than one key hashes to the same index in an arrayThe more keys you have hashed to a specific index, the more key/value pair combos you can potentially have
* two keys ever ultimately resolved to the same index, then two calls to .Add(key, val) with different keys would overwrite each other
* what hash maps do to store values: accept a key, calculate the hash of a key, use modulus to convert the hash into an array index, store the key with the value by appending both to the end of a linked list
* what hash maps do to read a value: accept a key, calculate the hash of the key, use modulus to convert the hash into an array index, use the array index to access the short LinkedList representing a bucket, search through the bucket looking for a node with a key/value pair that matches the key you were given
* Bucket sizes: Hash Maps can have any number of buckets. If it only has a few buckets then it will be densely full and have many collisions. If it has multiple buckets then  it will be more sparsely populated, there will be less collisions, but there may be a lot of extra empty space
* Internal methods: Add(), Find(), Contains(), GetHash()
Add(): 1) send the key to the GetHash method 2)Once you determine the index of where it should be placed, go to that index 3)Check if something exists at that index already, if it doesn’t, add it with the key/value pair 4)If something does exist, add the new key/value pair to the data structure within that bucket
* Find(): takes in a key, gets the Hash, and goes to the index location specified. index location is found in the array, it is then the responsibility of the algorithm the iterate through the bucket and see if the key exists and return the value
* Contains(): method will accept a key, and return a bool on if that key exists inside the hashtable. best way to do this is to have the contains call the GetHash and check the hashtable if the key exists in the table given the index returned
* GetHash(): accept a key as a string, conduct the hash, and then return the index of the array where the key/value should be placed.