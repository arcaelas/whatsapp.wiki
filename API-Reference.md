# API Reference

Complete documentation of all classes and methods.

---

## Core Classes

### WhatsApp

Main class for WhatsApp connection and management.

**Import:**
```typescript
import { WhatsApp } from "@arcaelas/whatsapp";
```

**Constructor:**
```typescript
const wa = new WhatsApp(options?: WhatsAppOptions);
```

**Options:**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `engine` | `Engine` | `FileEngine(".baileys/default")` | Persistence engine |
| `phone` | `string` | `undefined` | Phone number for pairing code |

**Properties:**
- `engine: Engine` - The persistence engine used
- `socket: WASocket | null` - The Baileys socket
- `event: TypedEventEmitter` - Typed event emitter
- `Chat: typeof Chat` - Chat class bound to instance
- `Contact: typeof Contact` - Contact class bound to instance
- `Message: typeof Message` - Message class bound to instance

**Methods:**

`pair(callback)` - Connects to WhatsApp

```typescript
await wa.pair(async (data: Buffer | string) => {
  if (Buffer.isBuffer(data)) {
    // QR code as PNG
  } else {
    // 8 digit pairing code
  }
});
```

---

### Chat

Class for chat management.

**Access:**
```typescript
const wa = new WhatsApp();
// wa.Chat is available after instantiation
```

**Properties:**

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | Chat ID (JID) |
| `name` | `string` | Chat name |
| `type` | `"contact" \| "group"` | Chat type |
| `content` | `string` | Chat/group description |
| `pined` | `boolean` | Pinned chat |
| `archived` | `boolean` | Archived chat |
| `muted` | `number \| false` | Mute end timestamp or `false` |
| `readed` | `boolean` | If chat is read |
| `readonly` | `boolean` | If chat is read-only |

**Static Methods:**

- `get(cid: string): Promise<Chat | null>` - Get specific chat
- `paginate(offset?: number, limit?: number): Promise<Chat[]>` - Get chats with pagination
- `pin(cid: string, value: boolean): Promise<boolean>` - Pin/unpin chat
- `archive(cid: string, value: boolean): Promise<boolean>` - Archive/unarchive chat
- `mute(cid: string, duration: number): Promise<boolean>` - Mute chat
- `unmute(cid: string): Promise<boolean>` - Unmute chat
- `seen(cid: string): Promise<boolean>` - Mark chat as read

**Examples:**

```typescript
// Get chat
const chat = await wa.Chat.get("5491112345678@s.whatsapp.net");

// List chats
const chats = await wa.Chat.paginate(0, 50);

// Pin chat
await wa.Chat.pin("5491112345678@s.whatsapp.net", true);

// Archive chat
await wa.Chat.archive("5491112345678@s.whatsapp.net", true);

// Mute for 8 hours
await wa.Chat.mute("5491112345678@s.whatsapp.net", 8 * 60 * 60 * 1000);

// Mark as read
await wa.Chat.seen("5491112345678@s.whatsapp.net");
```

---

### Message

Class for message handling and sending.

**Access:**
```typescript
const wa = new WhatsApp();
// wa.Message is available after instantiation
```

**Properties:**

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | Unique message ID |
| `cid` | `string` | Chat ID (JID) |
| `mid` | `string \| null` | Parent message ID (for replies) |
| `me` | `boolean` | If sent by connected account |
| `author` | `string` | Message author JID |
| `type` | `MessageType` | Message type |
| `mime` | `string` | MIME type for media |
| `caption` | `string` | Caption/text content |
| `status` | `MESSAGE_STATUS` | Message status |
| `starred` | `boolean` | Starred message |
| `forwarded` | `boolean` | Forwarded message |
| `edited` | `boolean` | Edited message |
| `created_at` | `number` | Creation timestamp (ms) |
| `deleted_at` | `number \| null` | Expiration timestamp (ms) |

**Message Types:**
```typescript
type MessageType = "text" | "image" | "video" | "audio" | "location" | "poll";
```

**Message Status:**
```typescript
enum MESSAGE_STATUS {
  ERROR = 0,
  PENDING = 1,
  SERVER_ACK = 2,
  DELIVERED = 3,
  READ = 4,
  PLAYED = 5
}
```

**Instance Methods:**

- `content(): Promise<Buffer>` - Get message content as Buffer

**Static Methods:**

- `get(cid: string, mid: string): Promise<Message | null>` - Get specific message
- `paginate(cid: string, offset?: number, limit?: number): Promise<Message[]>` - Get messages with pagination
- `text(cid: string, text: string, mid?: string): Promise<Message>` - Send text message
- `image(cid: string, buffer: Buffer, caption?: string, mid?: string): Promise<Message>` - Send image
- `video(cid: string, buffer: Buffer, caption?: string, mid?: string): Promise<Message>` - Send video
- `audio(cid: string, buffer: Buffer, mid?: string): Promise<Message>` - Send audio
- `location(cid: string, coords: {lat: number, lng: number}, mid?: string): Promise<Message>` - Send location
- `poll(cid: string, poll: Poll, mid?: string): Promise<Message>` - Send poll
- `react(cid: string, mid: string, emoji: string): Promise<boolean>` - React to message

**Examples:**

```typescript
// Send text
await wa.Message.text("5491112345678@s.whatsapp.net", "Hello!");

// Send image with caption
const img = require("fs").readFileSync("photo.jpg");
await wa.Message.image("5491112345678@s.whatsapp.net", img, "Check this!");

// Send location
await wa.Message.location("5491112345678@s.whatsapp.net", {
  lat: -34.6037,
  lng: -58.3816
});

// Send poll
await wa.Message.poll("5491112345678@s.whatsapp.net", {
  content: "Your favorite?",
  options: [
    { content: "Option A" },
    { content: "Option B" }
  ]
});

// React to message
await wa.Message.react("5491112345678@s.whatsapp.net", "MESSAGE_ID", "👍");

// Get message content
wa.event.on("message:created", async (msg) => {
  const buffer = await msg.content();
  console.log(buffer.toString());
});
```

---

### Contact

Class for contact management.

**Access:**
```typescript
const wa = new WhatsApp();
// wa.Contact is available after instantiation
```

**Properties:**

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | Contact ID (JID) |
| `name` | `string` | Contact name |
| `phone` | `string` | Phone number |

**Static Methods:**

- `get(jid: string): Promise<Contact | null>` - Get specific contact
- `paginate(offset?: number, limit?: number): Promise<Contact[]>` - Get contacts with pagination

---

## Events

Events are accessed through `wa.event`:

```typescript
wa.event.on("event_name", (payload) => {
  // handle event
});
```

### Connection Events

| Event | Payload | Description |
|-------|---------|-------------|
| `open` | `void` | Connection established |
| `close` | `void` | Connection closed |
| `error` | `Error` | Connection error |

### Data Events

| Event | Payload | Description |
|-------|---------|-------------|
| `contact:created` | `Contact` | New contact |
| `contact:updated` | `Contact` | Contact updated |
| `contact:deleted` | `Contact` | Contact deleted |
| `chat:created` | `Chat` | New chat |
| `chat:updated` | `Chat` | Chat updated |
| `chat:deleted` | `string` | Chat deleted (cid) |
| `message:created` | `Message` | New message |
| `message:updated` | `Message` | Message updated |
| `message:deleted` | `[string, string]` | Message deleted (cid, mid) |
| `message:reacted` | `[string, string, string]` | Reaction (cid, mid, emoji) |

---

## Persistence Engine

Interface for implementing custom persistence engines.

```typescript
interface Engine {
  get(key: string): Promise<string | null>;
  set(key: string, value: string | null): Promise<void>;
  list(prefix: string, offset?: number, limit?: number): Promise<string[]>;
}
```

**Built-in Engines:**

- `FileEngine` - Default filesystem-based persistence

```typescript
import { FileEngine } from "@arcaelas/whatsapp";

const engine = new FileEngine(".baileys/my-bot");
const wa = new WhatsApp({ engine });
```

---

**Back to [[Home]]**
