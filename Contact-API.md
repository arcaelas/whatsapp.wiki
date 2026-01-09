# Contact API

Class for contact operations.

---

## Import

The Contact class is accessed through the WhatsApp instance:

```typescript
const wa = new WhatsApp();
// wa.Contact is available after instantiation
```

---

## Properties

Each Contact instance has the following properties:

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | Contact ID (JID) |
| `name` | `string` | Contact name |
| `notify` | `string` | Push name |
| `verified` | `boolean` | Verified contact |

---

## Static Methods

### get()

Get a specific contact.

```typescript
const contact = await wa.Contact.get(jid: string): Promise<Contact | null>
```

**Parameters:**
- `jid` - Contact JID

**Returns:** Contact instance or `null`

**Example:**

```typescript
const contact = await wa.Contact.get("5491112345678@s.whatsapp.net");
if (contact) {
  console.log(`Name: ${contact.name}`);
  console.log(`Verified: ${contact.verified}`);
}
```

### list()

List all contacts.

```typescript
const contacts = await wa.Contact.list(offset?: number, limit?: number): Promise<Contact[]>
```

**Parameters:**
- `offset` - Skip first N contacts (default: 0)
- `limit` - Max contacts to return (default: 100)

**Returns:** Array of contacts

**Example:**

```typescript
const contacts = await wa.Contact.list(0, 50);
contacts.forEach(contact => {
  console.log(`${contact.name} (${contact.id})`);
});
```

---

## Navigation

- [[Home]] - Back to home
- [[WhatsApp API]] - Main class
- [[Chat API]] - Chat management
- [[Message API]] - Message operations
- [[Getting Started]] - Tutorial
