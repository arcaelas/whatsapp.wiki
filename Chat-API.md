# Chat API

Class for chat management and operations.

---

## Import

The Chat class is accessed through the WhatsApp instance:

```typescript
const wa = new WhatsApp();
// wa.Chat is available after instantiation
```

---

## Properties

Each Chat instance has the following properties:

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | Chat ID (JID) |
| `name` | `string` | Chat name |
| `unread` | `number` | Unread message count |
| `archived` | `boolean` | Archived status |
| `pinned` | `boolean` | Pinned status |
| `muted` | `boolean` | Muted status |
| `last_message_at` | `number \| null` | Last message timestamp |

---

## Static Methods

### get()

Get a specific chat.

```typescript
const chat = await wa.Chat.get(cid: string): Promise<Chat | null>
```

**Parameters:**
- `cid` - Chat ID

**Returns:** Chat instance or `null`

**Example:**

```typescript
const chat = await wa.Chat.get("5491112345678@s.whatsapp.net");
if (chat) {
  console.log(`Chat: ${chat.name}`);
  console.log(`Unread: ${chat.unread}`);
}
```

### list()

List all chats.

```typescript
const chats = await wa.Chat.list(offset?: number, limit?: number): Promise<Chat[]>
```

**Parameters:**
- `offset` - Skip first N chats (default: 0)
- `limit` - Max chats to return (default: 50)

**Returns:** Array of chats

**Example:**

```typescript
const chats = await wa.Chat.list(0, 10);
chats.forEach(chat => {
  console.log(`${chat.name}: ${chat.unread} unread`);
});
```

### archive()

Archive a chat.

```typescript
await wa.Chat.archive(cid: string): Promise<void>
```

### unarchive()

Unarchive a chat.

```typescript
await wa.Chat.unarchive(cid: string): Promise<void>
```

### pin()

Pin a chat.

```typescript
await wa.Chat.pin(cid: string): Promise<void>
```

### unpin()

Unpin a chat.

```typescript
await wa.Chat.unpin(cid: string): Promise<void>
```

### mute()

Mute a chat.

```typescript
await wa.Chat.mute(cid: string): Promise<void>
```

### unmute()

Unmute a chat.

```typescript
await wa.Chat.unmute(cid: string): Promise<void>
```

### seen()

Mark chat as read.

```typescript
await wa.Chat.seen(cid: string): Promise<void>
```

**Example:**

```typescript
wa.event.on("message:created", async (msg) => {
  // Auto-mark as read
  await wa.Chat.seen(msg.cid);
});
```

### members()

Get group members (groups only).

```typescript
const members = await wa.Chat.members(cid: string, offset?: number, limit?: number): Promise<Contact[]>
```

**Parameters:**
- `cid` - Group chat ID (must end with `@g.us`)
- `offset` - Skip first N members (default: 0)
- `limit` - Max members to return (default: 100)

**Returns:** Array of Contact instances

**Example:**

```typescript
if (cid.endsWith("@g.us")) {
  const members = await wa.Chat.members(cid);
  console.log(`Group has ${members.length} members`);
}
```

---

## Navigation

- [[Home]] - Back to home
- [[WhatsApp API]] - Main class
- [[Message API]] - Message operations
- [[Contact API]] - Contact operations
- [[Getting Started]] - Tutorial
