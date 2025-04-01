Welcome to the simple-cache wiki!

## Cache client methods
* get(string $key): returns the value of the associated key
* getAllKeys(): returns an array with all the keys (only key-value types, not key-list)
* getRem(string $key): returns the value of the associated key and removes key-value from the cache
* exists(string $key): returns true/false if a key exists (only key-value types, not key-list)
* remove(string $key): removes the key-value from the cache
* set(string $key, string $val, int $lifetime = 0): sets a new key-value in the cache, a lifetime can be provided (in seconds)

