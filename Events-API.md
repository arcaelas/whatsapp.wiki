# Events API

Event system for WhatsApp connection and messages.

---

## Event Emitter

Events are accessed through the WhatsApp instance:

```typescript
const wa = new WhatsApp();
wa.event.on("event_name", (data) => {
  // Handle event
});
```

---

## Connection Events

### open

Fired when the connection is established.

```typescript
wa.event.on("open", () => {
  console.log("Connected to WhatsApp!");
});
```

### close

Fired when the connection is closed.

```typescript
wa.event.on("close", () => {
  console.log("Disconnected from WhatsApp");
});
```

### error

Fired when an error occurs.

```typescript
wa.event.on("error", (error: Error) => {
  console.error("Error:", error.message);
});
```

---

## Message Events

### message:created

Fired when a new message is received or sent.

```typescript
wa.event.on("message:created", async (msg: Message) => {
  console.log(`New message: ${msg.id}`);
  
  if (!msg.me && msg.type === "text") {
    const text = (await msg.content()).toString();
    console.log(`Received: ${text}`);
  }
});
```

### message:updated

Fired when a message is updated (edited, status changed, etc.).

```typescript
wa.event.on("message:updated", (msg: Message) => {
  console.log(`Message updated: ${msg.id}`);
  console.log(`Status: ${msg.status}`);
});
```

### message:deleted

Fired when a message is deleted.

```typescript
wa.event.on("message:deleted", (data: { cid: string; mid: string }) => {
  console.log(`Message deleted: ${data.mid} from chat ${data.cid}`);
});
```

---

## Chat Events

### chat:created

Fired when a new chat is created.

```typescript
wa.event.on("chat:created", (chat: Chat) => {
  console.log(`New chat: ${chat.name}`);
});
```

### chat:updated

Fired when a chat is updated (name, archived, pinned, etc.).

```typescript
wa.event.on("chat:updated", (chat: Chat) => {
  console.log(`Chat updated: ${chat.name}`);
  console.log(`Unread: ${chat.unread}`);
});
```

---

## Contact Events

### contact:created

Fired when a new contact is added.

```typescript
wa.event.on("contact:created", (contact: Contact) => {
  console.log(`New contact: ${contact.name}`);
});
```

### contact:updated

Fired when a contact is updated.

```typescript
wa.event.on("contact:updated", (contact: Contact) => {
  console.log(`Contact updated: ${contact.name}`);
});
```

---

## Event Examples

### Auto-reply Bot

```typescript
wa.event.on("message:created", async (msg) => {
  if (msg.me || msg.type !== "text") return;

  const text = (await msg.content()).toString().toLowerCase();

  if (text.includes("hello")) {
    await wa.Message.text(msg.cid, "Hi! How can I help you?");
  }
});
```

### Message Logger

```typescript
wa.event.on("message:created", async (msg) => {
  const timestamp = new Date(msg.created_at).toISOString();
  const author = msg.me ? "Me" : msg.author;
  
  console.log(`[${timestamp}] ${author} in ${msg.cid}:`);
  
  if (msg.type === "text") {
    const text = (await msg.content()).toString();
    console.log(`  Text: ${text}`);
  } else {
    console.log(`  ${msg.type.toUpperCase()}`);
  }
});
```

### Unread Counter

```typescript
wa.event.on("chat:updated", (chat) => {
  if (chat.unread > 0) {
    console.log(`${chat.name} has ${chat.unread} unread messages`);
  }
});
```

---

## Navigation

- [[Home]] - Back to home
- [[WhatsApp API]] - Main class
- [[Message API]] - Message operations
- [[Chat API]] - Chat management
- [[Getting Started]] - Tutorial
