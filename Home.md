Welcome to the simple-cache wiki!<br />

Simple-cache is a simple cache system developed in PHP.<br />

There are examples of client and server in the examples folder.<br />

The project is a WORK IN PROGRESS<br />
Currently it can store key-value pairs, key-list will be added...<br />

Do not use it in production environnement.<br />
This software is provided "as is" and without warranty of any kind.<br />

## List of configuration options
* authKey => array('exampleKey')<br />
required, array of strings
* protocol => 'tcp'<br />
optional, string 
* host => 'localhost'<br />
optional, string 
* port => 9999<br />
optional, integer
* maxReadingDelay => 3<br />
optional, integer


## Cache client methods
* get(string $key)<br />
returns the value of the associated key
* getAllKeys()<br />
returns an array with all the keys (only key-value types, not key-list)
* getRem(string $key)<br />
returns the value of the associated key and removes key-value from the cache
* exists(string $key)<br />
returns true/false if a key exists (only key-value types, not key-list)
* remove(string $key)<br />
removes the key-value from the cache
* set(string $key, string $val, int $lifetime = 0)<br />
sets a new key-value in the cache, a lifetime can be provided (in seconds)

