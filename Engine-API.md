# Engine API

Persistence engine interface for custom storage implementations.

---

## Overview

The Engine interface defines how @arcaelas/whatsapp persists data (sessions, messages, contacts, chats).

By default, `FileEngine` is used, but you can implement your own engine for databases, cloud storage, etc.

---

## Interface

```typescript
interface Engine {
  get(key: string): Promise<string | null>;
  set(key: string, value: string | null): Promise<void>;
  list(prefix: string, offset?: number, limit?: number): Promise<string[]>;
}
```

### Methods

#### get()

Retrieve a value by key.

```typescript
get(key: string): Promise<string | null>
```

**Parameters:**
- `key` - Storage key

**Returns:** Value as string or `null` if not found

#### set()

Store or delete a value.

```typescript
set(key: string, value: string | null): Promise<void>
```

**Parameters:**
- `key` - Storage key
- `value` - Value to store, or `null` to delete

#### list()

List keys with a given prefix.

```typescript
list(prefix: string, offset?: number, limit?: number): Promise<string[]>
```

**Parameters:**
- `prefix` - Key prefix to filter
- `offset` - Skip first N keys (default: 0)
- `limit` - Max keys to return (default: 100)

**Returns:** Array of keys

---

## FileEngine (Default)

Stores data in the file system.

```typescript
import { FileEngine } from "@arcaelas/whatsapp";

const engine = new FileEngine(".baileys/my-bot");
```

**Directory structure:**
```
.baileys/
  my-bot/
    session/
      {key}/index
    contact/
      {jid}/index
    chat/
      {jid}/
        index
        message/
          index
          {mid}/
            index
            content
```

---

## Custom Engine Example

### Redis Engine

```typescript
import { createClient } from "redis";
import type { Engine } from "@arcaelas/whatsapp";

class RedisEngine implements Engine {
  private client: ReturnType<typeof createClient>;

  constructor(url: string) {
    this.client = createClient({ url });
    this.client.connect();
  }

  async get(key: string): Promise<string | null> {
    return await this.client.get(key);
  }

  async set(key: string, value: string | null): Promise<void> {
    if (value === null) {
      await this.client.del(key);
    } else {
      await this.client.set(key, value);
    }
  }

  async list(prefix: string, offset = 0, limit = 100): Promise<string[]> {
    const keys = await this.client.keys(`${prefix}*`);
    return keys.slice(offset, offset + limit);
  }
}

// Usage
const wa = new WhatsApp({
  engine: new RedisEngine("redis://localhost:6379"),
});
```

### MongoDB Engine

```typescript
import { MongoClient, Db } from "mongodb";
import type { Engine } from "@arcaelas/whatsapp";

class MongoEngine implements Engine {
  private db: Db;

  constructor(uri: string, dbName: string) {
    MongoClient.connect(uri).then(client => {
      this.db = client.db(dbName);
    });
  }

  async get(key: string): Promise<string | null> {
    const doc = await this.db.collection("storage").findOne({ _id: key });
    return doc?.value ?? null;
  }

  async set(key: string, value: string | null): Promise<void> {
    if (value === null) {
      await this.db.collection("storage").deleteOne({ _id: key });
    } else {
      await this.db.collection("storage").updateOne(
        { _id: key },
        { $set: { value } },
        { upsert: true }
      );
    }
  }

  async list(prefix: string, offset = 0, limit = 100): Promise<string[]> {
    const docs = await this.db
      .collection("storage")
      .find({ _id: { $regex: `^${prefix}` } })
      .skip(offset)
      .limit(limit)
      .toArray();
    
    return docs.map(doc => doc._id);
  }
}

// Usage
const wa = new WhatsApp({
  engine: new MongoEngine("mongodb://localhost:27017", "whatsapp"),
});
```

---

## Key Format

Keys follow this structure:

- **Session**: `session/{key}`
- **Contact**: `contact/{jid}`
- **Chat**: `chat/{jid}`
- **Message metadata**: `chat/{jid}/message/{mid}`
- **Message content**: `chat/{jid}/message/{mid}/content`
- **Message index**: `chat/{jid}/message/index`

**Note:** JIDs use `_at_` instead of `@` for compatibility.

---

## Navigation

- [[Home]] - Back to home
- [[WhatsApp API]] - Main class
- [[Installation]] - Setup guide
- [[Getting Started]] - Tutorial
