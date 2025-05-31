# 🧠 CacheServer – TCP Memory Cache Server

`CacheServer` is a lightweight, TCP-based memory cache server written in PHP. It supports **key-value storage** and **list-based collections**, with expiration and non-blocking socket support.

---

## ⚙️ Configuration

```php
$config = [
    'authKeys' => ['your-secret-key'],
    'protocol' => 'tcp',         // Default: tcp
    'host' => 'localhost',       // Default: localhost
    'port' => 9999,              // Default: 9999
    'usleep' => 1000,            // Microseconds sleep per loop
    'verbose' => true
];

$server = new CacheServer($config);
$server->run();
```

---

## 📡 Supported Commands

### 🔑 Key-Value

| Command       | Params                     | Description                    |
|---------------|-----------------------------|--------------------------------|
| `set`         | `key`, `val`, `lifetime`    | Store a value with TTL         |
| `get`         | `key`                       | Retrieve a value               |
| `getRem`      | `key`                       | Get and remove a value         |
| `exists`      | `key`                       | Check if key exists            |
| `expire`      | `key`, `lifetime`           | Update TTL                     |
| `remove`      | `key`                       | Delete a key                   |
| `getAllKeys`  | *(none)*                    | List all key names             |

---

### 📋 List-Based

| Command            | Params                      | Description                         |
|--------------------|------------------------------|-------------------------------------|
| `listSet`          | `key`, `val[]`, `lifetime`   | Store an array                      |
| `listGet`          | `key`                        | Retrieve a full list                |
| `listExists`       | `key`                        | Check list existence                |
| `listExpire`       | `key`, `lifetime`            | Update list TTL                     |
| `listRemove`       | `key`                        | Remove the list                     |
| `listAddFirst`     | `key`, `val`, `lifetime`     | Push item(s) at beginning           |
| `listAddLast`      | `key`, `val`, `lifetime`     | Push item(s) at end                 |
| `listGetFirst`     | `key`                        | Peek first item                     |
| `listGetLast`      | `key`                        | Peek last item                      |
| `listGetRemFirst`  | `key`                        | Pop from beginning                  |
| `listGetRemLast`   | `key`                        | Pop from end                        |
| `listGetRem`       | `key`                        | Retrieve and delete the full list   |
| `listGetAllKeys`   | *(none)*                     | Get all list keys                   |

---

## 🧪 Example Message

```json
{
  "authKey": "your-secret-key",
  "command": "set",
  "key": "user_123",
  "val": {"name": "Alice"},
  "lifetime": 3600
}
```

Sent over TCP with a 4-byte big-endian length prefix before JSON content.

---

## ✅ Ping Health Check

```json
{
  "authKey": "your-secret-key",
  "command": "ping"
}
```

Response:

```json
{
  "results": "pong"
}
```

---

## 🔐 Security

- All clients must send a valid `authKey`
- Malformed JSON returns structured error
- Expired data is cleaned every second
- Abrupt disconnections are safely handled

---

## 🧩 License

MIT License