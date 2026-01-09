# WhatsApp API

Main class for WhatsApp connection and management.

---

## Import

```typescript
import { WhatsApp } from "@arcaelas/whatsapp";
```

---

## Constructor

```typescript
const wa = new WhatsApp(options?: WhatsAppOptions);
```

### Options

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `engine` | `Engine` | `FileEngine(".baileys/default")` | Persistence engine |
| `phone` | `string` | `undefined` | Phone number for pairing code |

### Examples

```typescript
// Default (FileEngine)
const wa = new WhatsApp();

// Custom path
import { FileEngine } from "@arcaelas/whatsapp";
const wa = new WhatsApp({
  engine: new FileEngine(".baileys/my-bot"),
});

// With phone for pairing code
const wa = new WhatsApp({
  phone: "5491112345678",
});
```

---

## Properties

### engine

```typescript
wa.engine: Engine
```

The persistence engine used.

### socket

```typescript
wa.socket: WASocket | null
```

The Baileys socket. `null` before connecting.

### event

```typescript
wa.event: TypedEventEmitter<WhatsAppEventMap>
```

Typed event emitter for all WhatsApp events.

### Chat

```typescript
wa.Chat: typeof Chat
```

Chat class bound to this instance.

### Contact

```typescript
wa.Contact: typeof Contact
```

Contact class bound to this instance.

### Message

```typescript
wa.Message: typeof Message
```

Message class bound to this instance.

---

## Methods

### pair()

Connect to WhatsApp and handle QR/pairing code.

```typescript
await wa.pair(
  callback: (data: Buffer | string) => void | Promise<void>
): Promise<void>
```

**Parameters:**
- `callback` - Function called with QR (Buffer) or pairing code (string)

**Example:**

```typescript
await wa.pair(async (data) => {
  if (Buffer.isBuffer(data)) {
    // QR code as PNG
    require("fs").writeFileSync("qr.png", data);
    console.log("Scan qr.png");
  } else {
    // 8-digit pairing code
    console.log("Code:", data);
  }
});
```

### close()

Close the connection.

```typescript
await wa.close(): Promise<void>
```

**Example:**

```typescript
await wa.close();
console.log("Disconnected");
```

---

## Events

See [[Events API]] for complete event reference.

Common events:

```typescript
wa.event.on("open", () => {
  console.log("Connected!");
});

wa.event.on("close", () => {
  console.log("Disconnected");
});

wa.event.on("error", (error) => {
  console.error("Error:", error.message);
});

wa.event.on("message:created", async (msg) => {
  console.log("New message:", msg.id);
});
```

---

## Navigation

- [[Home]] - Back to home
- [[Message API]] - Message operations
- [[Chat API]] - Chat management
- [[Contact API]] - Contact operations
- [[Events API]] - Event system
- [[Engine API]] - Persistence engine
