# Message API

Class for message handling and sending.

---

## Import

The Message class is accessed through the WhatsApp instance:

```typescript
const wa = new WhatsApp();
// wa.Message is available after instantiation
```

---

## Properties

Each Message instance has the following properties:

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | Unique message ID |
| `cid` | `string` | Chat ID (JID) |
| `mid` | `string \| null` | Parent message ID (for replies) |
| `me` | `boolean` | `true` if sent by the connected account |
| `author` | `string` | Message author JID |
| `type` | `MessageType` | Message type |
| `mime` | `string` | MIME type for media |
| `caption` | `string` | Caption/text content |
| `status` | `MESSAGE_STATUS` | Message status |
| `starred` | `boolean` | Starred message |
| `forwarded` | `boolean` | Forwarded message |
| `edited` | `boolean` | Edited message |
| `created_at` | `number` | Creation timestamp (ms) |
| `deleted_at` | `number \| null` | Expiration timestamp (ms) for ephemeral messages |

### MessageType

```typescript
type MessageType = "text" | "image" | "video" | "audio" | "location" | "poll";
```

### MESSAGE_STATUS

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

---

## Instance Methods

### content()

Gets the message content as Buffer.

```typescript
const buffer = await msg.content(): Promise<Buffer>
```

**Returns:** `Promise<Buffer>` - Message content

**Example:**

```typescript
wa.event.on("message:created", async (msg) => {
  const buffer = await msg.content();

  if (msg.type === "text") {
    console.log("Text:", buffer.toString());
  }

  if (msg.type === "image") {
    require("fs").writeFileSync("image.jpg", buffer);
  }
});
```

---

## Static Methods

### get()

Gets a specific message.

```typescript
const msg = await wa.Message.get(cid: string, mid: string): Promise<Message | null>
```

**Parameters:**
- `cid` - Chat ID
- `mid` - Message ID

**Returns:** Message instance or `null`

### list()

List messages from a chat.

```typescript
const messages = await wa.Message.list(cid: string, offset?: number, limit?: number): Promise<Message[]>
```

**Parameters:**
- `cid` - Chat ID
- `offset` - Skip first N messages (default: 0)
- `limit` - Max messages to return (default: 50)

**Returns:** Array of messages

### text()

Send a text message.

```typescript
await wa.Message.text(cid: string, text: string, quote_mid?: string): Promise<Message>
```

**Parameters:**
- `cid` - Chat ID
- `text` - Message text
- `quote_mid` - Optional message ID to quote

**Example:**

```typescript
await wa.Message.text("5491112345678@s.whatsapp.net", "Hello!");
await wa.Message.text(cid, "Reply to this", msg.id);
```

### image()

Send an image.

```typescript
await wa.Message.image(cid: string, buffer: Buffer, caption?: string, quote_mid?: string): Promise<Message>
```

### video()

Send a video.

```typescript
await wa.Message.video(cid: string, buffer: Buffer, caption?: string, quote_mid?: string): Promise<Message>
```

### audio()

Send audio or voice note.

```typescript
await wa.Message.audio(cid: string, buffer: Buffer, ptt?: boolean): Promise<Message>
```

### location()

Send a location.

```typescript
await wa.Message.location(cid: string, coords: { lat: number; lng: number }): Promise<Message>
```

### poll()

Send a poll.

```typescript
await wa.Message.poll(cid: string, poll: { content: string; options: Array<{ content: string }> }): Promise<Message>
```

### react()

React to a message with an emoji.

```typescript
await wa.Message.react(cid: string, mid: string, emoji: string): Promise<void>
```

**Example:**

```typescript
await wa.Message.react(msg.cid, msg.id, "❤️");
await wa.Message.react(msg.cid, msg.id, ""); // Remove reaction
```

### forward()

Forward a message to another chat.

```typescript
await wa.Message.forward(cid: string, mid: string, target_cid: string): Promise<Message>
```

### delete()

Delete a message.

```typescript
await wa.Message.delete(cid: string, mid: string): Promise<void>
```

---

## Navigation

- [[Home]] - Back to home
- [[WhatsApp API]] - Main class
- [[Chat API]] - Chat management
- [[Getting Started]] - Tutorial
