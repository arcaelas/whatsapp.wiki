# Examples

Practical examples for common use cases.

---

## Basic Bot

Simple bot that responds to text messages.

```typescript
import { WhatsApp } from "@arcaelas/whatsapp";

async function main() {
  const wa = new WhatsApp();

  // Connection events
  wa.event.on("open", () => console.log("[INFO] Connected"));
  wa.event.on("close", () => console.log("[WARN] Disconnected"));
  wa.event.on("error", (e) => console.error("[ERROR]", e.message));

  // Handle messages
  wa.event.on("message:created", async (msg) => {
    // Ignore own messages
    if (msg.me) return;

    // Only text
    if (msg.type !== "text") return;

    const text = (await msg.content()).toString().toLowerCase();

    // Respond to greetings
    if (text === "hello" || text === "hi") {
      await wa.Message.text(msg.cid, "Hello! How can I help you?");
      return;
    }

    // Commands
    if (text === "ping") {
      await wa.Message.text(msg.cid, "pong!");
      return;
    }

    if (text === "time") {
      const now = new Date().toLocaleString();
      await wa.Message.text(msg.cid, `Current time: ${now}`);
      return;
    }

    if (text === "help") {
      await wa.Message.text(
        msg.cid,
        "*Available commands:*\n\n" +
        "- hello/hi: Greeting\n" +
        "- ping: Connectivity test\n" +
        "- time: Current time\n" +
        "- help: This message"
      );
      return;
    }
  });

  // Connect
  console.log("[INFO] Starting bot...");
  await wa.pair(async (data) => {
    if (Buffer.isBuffer(data)) {
      require("fs").writeFileSync("qr.png", data);
      console.log("[INFO] QR saved to qr.png");
    } else {
      console.log("[INFO] Code:", data);
    }
  });

  console.log("[INFO] Bot ready!");

  // Keep process alive
  process.on("SIGINT", () => {
    console.log("[INFO] Closing...");
    process.exit(0);
  });
}

main().catch(console.error);
```

---

## Command Bot

Bot with command pattern and help system.

```typescript
import { WhatsApp } from "@arcaelas/whatsapp";

type Command = {
  name: string;
  description: string;
  handler: (msg: Message, args: string[]) => Promise<void>;
};

const commands: Command[] = [
  {
    name: "ping",
    description: "Connectivity test",
    handler: async (msg, args) => {
      await wa.Message.text(msg.cid, "pong!");
    },
  },
  {
    name: "echo",
    description: "Repeat message",
    handler: async (msg, args) => {
      const text = args.join(" ");
      await wa.Message.text(msg.cid, text || "Nothing to echo");
    },
  },
  {
    name: "time",
    description: "Current time",
    handler: async (msg, args) => {
      const now = new Date().toLocaleString();
      await wa.Message.text(msg.cid, `Current time: ${now}`);
    },
  },
  {
    name: "help",
    description: "Show commands",
    handler: async (msg, args) => {
      const list = commands
        .map((cmd) => `- /${cmd.name}: ${cmd.description}`)
        .join("\n");
      await wa.Message.text(msg.cid, `*Available commands:*\n\n${list}`);
    },
  },
];

const wa = new WhatsApp();

wa.event.on("message:created", async (msg) => {
  if (msg.me || msg.type !== "text") return;

  const text = (await msg.content()).toString();
  if (!text.startsWith("/")) return;

  const [cmdName, ...args] = text.slice(1).split(" ");
  const command = commands.find((c) => c.name === cmdName.toLowerCase());

  if (command) {
    await command.handler(msg, args);
  } else {
    await wa.Message.text(msg.cid, "Unknown command. Type /help for available commands.");
  }
});

wa.pair(async (data) => {
  if (Buffer.isBuffer(data)) {
    require("fs").writeFileSync("qr.png", data);
  }
});
```

---

## Media Handler

Bot that handles different media types.

```typescript
import { WhatsApp } from "@arcaelas/whatsapp";
import fs from "fs";

const wa = new WhatsApp();

wa.event.on("message:created", async (msg) => {
  if (msg.me) return;

  const buffer = await msg.content();

  // Text message
  if (msg.type === "text") {
    const text = buffer.toString();
    console.log(`[TEXT] ${msg.cid}: ${text}`);

    if (text.toLowerCase() === "send image") {
      const img = fs.readFileSync("./assets/sample.jpg");
      await wa.Message.image(msg.cid, img, "Here's an image!");
    }
  }

  // Image received
  if (msg.type === "image") {
    console.log(`[IMAGE] Received ${buffer.length} bytes`);

    // Save image
    const filename = `image_${Date.now()}.jpg`;
    fs.writeFileSync(`./downloads/${filename}`, buffer);

    await wa.Message.text(msg.cid, `Image saved as ${filename}`);
  }

  // Video received
  if (msg.type === "video") {
    console.log(`[VIDEO] Received ${buffer.length} bytes`);
    const filename = `video_${Date.now()}.mp4`;
    fs.writeFileSync(`./downloads/${filename}`, buffer);

    await wa.Message.text(msg.cid, `Video saved as ${filename}`);
  }

  // Audio received
  if (msg.type === "audio") {
    console.log(`[AUDIO] Received ${buffer.length} bytes`);
    const filename = `audio_${Date.now()}.ogg`;
    fs.writeFileSync(`./downloads/${filename}`, buffer);

    await wa.Message.text(msg.cid, `Audio saved as ${filename}`);
  }

  // Location received
  if (msg.type === "location") {
    const coords = JSON.parse(buffer.toString());
    console.log(`[LOCATION] ${coords.lat}, ${coords.lng}`);

    await wa.Message.text(
      msg.cid,
      `Location received:\nLat: ${coords.lat}\nLng: ${coords.lng}`
    );
  }
});

wa.pair(async (data) => {
  if (Buffer.isBuffer(data)) {
    require("fs").writeFileSync("qr.png", data);
  }
});
```

---

## Poll Bot

Bot that creates and handles polls.

```typescript
import { WhatsApp } from "@arcaelas/whatsapp";

const wa = new WhatsApp();

wa.event.on("message:created", async (msg) => {
  if (msg.me || msg.type !== "text") return;

  const text = (await msg.content()).toString().toLowerCase();

  // Create poll
  if (text === "/poll") {
    await wa.Message.poll(msg.cid, {
      content: "What's your favorite programming language?",
      options: [
        { content: "TypeScript" },
        { content: "Python" },
        { content: "JavaScript" },
        { content: "Go" },
        { content: "Rust" },
      ],
    });
  }

  // Create yes/no poll
  if (text === "/vote") {
    await wa.Message.poll(msg.cid, {
      content: "Do you like this bot?",
      options: [
        { content: "Yes 👍" },
        { content: "No 👎" },
      ],
    });
  }
});

// Handle poll responses
wa.event.on("message:created", async (msg) => {
  if (msg.me) return;

  if (msg.type === "poll") {
    const buffer = await msg.content();
    const poll = JSON.parse(buffer.toString());

    console.log(`Poll received: ${poll.content}`);
    poll.options.forEach((opt: any, i: number) => {
      console.log(`  ${i + 1}. ${opt.content}`);
    });
  }
});

wa.pair(async (data) => {
  if (Buffer.isBuffer(data)) {
    require("fs").writeFileSync("qr.png", data);
  }
});
```

---

## Group Management

Bot for managing groups.

```typescript
import { WhatsApp } from "@arcaelas/whatsapp";

const wa = new WhatsApp();

wa.event.on("message:created", async (msg) => {
  if (msg.me || msg.type !== "text") return;

  const chat = await wa.Chat.get(msg.cid);
  if (!chat || chat.type !== "group") return; // Only in groups

  const text = (await msg.content()).toString().toLowerCase();

  // Pin chat
  if (text === "/pin") {
    await wa.Chat.pin(msg.cid, true);
    await wa.Message.text(msg.cid, "Chat pinned!");
  }

  // Unpin chat
  if (text === "/unpin") {
    await wa.Chat.pin(msg.cid, false);
    await wa.Message.text(msg.cid, "Chat unpinned!");
  }

  // Archive chat
  if (text === "/archive") {
    await wa.Chat.archive(msg.cid, true);
    await wa.Message.text(msg.cid, "Chat archived!");
  }

  // Mute for 1 hour
  if (text === "/mute") {
    await wa.Chat.mute(msg.cid, 60 * 60 * 1000);
    await wa.Message.text(msg.cid, "Muted for 1 hour!");
  }

  // Unmute
  if (text === "/unmute") {
    await wa.Chat.unmute(msg.cid);
    await wa.Message.text(msg.cid, "Unmuted!");
  }

  // Group info
  if (text === "/info") {
    await wa.Message.text(
      msg.cid,
      `*Group Info:*\n\n` +
      `Name: ${chat.name}\n` +
      `ID: ${chat.id}\n` +
      `Pinned: ${chat.pined ? "Yes" : "No"}\n` +
      `Archived: ${chat.archived ? "Yes" : "No"}\n` +
      `Muted: ${chat.muted !== false ? "Yes" : "No"}`
    );
  }
});

wa.pair(async (data) => {
  if (Buffer.isBuffer(data)) {
    require("fs").writeFileSync("qr.png", data);
  }
});
```

---

## Auto Reply

Bot with automatic replies and reactions.

```typescript
import { WhatsApp } from "@arcaelas/whatsapp";

const wa = new WhatsApp();

wa.event.on("message:created", async (msg) => {
  if (msg.me) return;

  // Auto-mark as read
  await wa.Chat.seen(msg.cid);

  if (msg.type === "text") {
    const text = (await msg.content()).toString().toLowerCase();

    // Auto reactions
    if (text.includes("thanks") || text.includes("thank you")) {
      await wa.Message.react(msg.cid, msg.id, "❤️");
    }

    if (text.includes("haha") || text.includes("lol")) {
      await wa.Message.react(msg.cid, msg.id, "😂");
    }

    if (text.includes("congrats")) {
      await wa.Message.react(msg.cid, msg.id, "🎉");
    }

    // Auto replies
    if (text.includes("good morning")) {
      await wa.Message.text(msg.cid, "Good morning! Have a great day!");
    }

    if (text.includes("good night")) {
      await wa.Message.text(msg.cid, "Good night! Sweet dreams!");
    }
  }
});

wa.pair(async (data) => {
  if (Buffer.isBuffer(data)) {
    require("fs").writeFileSync("qr.png", data);
  }
});
```

---

## Custom Engine (Redis)

Example of implementing a custom persistence engine using Redis.

```typescript
import { WhatsApp } from "@arcaelas/whatsapp";
import type { Engine } from "@arcaelas/whatsapp";
import Redis from "ioredis";

class RedisEngine implements Engine {
  private redis: Redis;

  constructor(url: string) {
    this.redis = new Redis(url);
  }

  async get(key: string): Promise<string | null> {
    return await this.redis.get(key);
  }

  async set(key: string, value: string | null): Promise<void> {
    if (value === null) {
      await this.redis.del(key);
    } else {
      await this.redis.set(key, value);
    }
  }

  async list(prefix: string, offset = 0, limit = 50): Promise<string[]> {
    const pattern = `${prefix}*`;
    const keys = await this.redis.keys(pattern);
    return keys.slice(offset, offset + limit);
  }
}

// Use Redis engine
const engine = new RedisEngine("redis://localhost:6379");
const wa = new WhatsApp({ engine });

wa.event.on("open", () => console.log("Connected with Redis engine"));

wa.pair(async (data) => {
  if (Buffer.isBuffer(data)) {
    require("fs").writeFileSync("qr.png", data);
  }
});
```

---

**Back to [[Home]]**
