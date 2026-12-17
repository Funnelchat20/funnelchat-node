# funnelchat-node

Official Node.js and TypeScript SDK for the [Funnelchat API](https://developers-portal.funnelchat.app/docs/): connect your WhatsApp number, send messages, know when they are read, receive them and handle your groups from your code.

- Every function the developer portal publishes for an API key, typed: see [Every function of the portal](#every-function-of-the-portal).
- TypeScript, ESM and CommonJS. Node 18 or later, with Node's own `fetch`. No runtime dependencies.
- Types generated from the spec the portal publishes, safe retries, pagination with `for await`, typed errors with the `X-Request-Id` of each response, and webhook signature verification.

```bash
npm install @funnelchat-hq/sdk
```

## First use

### 1. Create your key

Creating API keys needs the **Plan API** or the **Plan Zero** (the free trial, which you turn on in the panel, in **Developers**). With either one active, go to **Developers** in the Funnelchat panel and tap **Create key**, with the permissions of what you will use. Copy it: it is shown only once. Keep it in the `FUNNELCHAT_API_KEY` environment variable, where the client reads it.

```ts
import { Funnelchat } from '@funnelchat-hq/sdk';

const funnelchat = new Funnelchat(); // reads FUNNELCHAT_API_KEY
```

### 2. Connect a number

Create a number and show its QR code until it is scanned from WhatsApp → **Linked devices**:

```ts
const { data: device } = await funnelchat.devices.create({ connection: 'qr' });

while (true) {
  const { data: qr } = await funnelchat.devices.qr(device.id);
  if (qr.connected) break;
  show(qr.qr_code); // your code: a PNG data URI, replaced on every turn
  await new Promise((resolve) => setTimeout(resolve, qr.expires_in * 1000)); // 5 seconds
}
```

Is the phone someone else's? Send them a page that shows the QR instead: `const { data: link } = await funnelchat.connectLinks.create({ type: 'qr' })` and share `link.url`. Either way, the `device.connected` webhook says when it is connected. More in [Connect a number](#connect-a-number).

### 3. Send a message

One call, from your number to a phone (with country code, digits only):

```ts
const { message } = await funnelchat.messages.sendDirect({ device_id: device.id, phone: '5491100000000', text: 'Hi Ana!' });
console.log(message.id, message.contact_id, message.status); // msg_Hj2Rw9KpXc5LnT7vQeZ0bYa ctc_ABsza6Ialu1BCUyPFZ8WJvV 'queued'
```

If that phone is not a contact yet, it is created in the workspace of your key; `message.contact_id` is its id. The answer is the queued message: accepted is not delivered yet. With an official number, free text only goes within 24 hours of the contact's last message, so the first message to a new contact is an [approved template](#templates).

### 4. Know when it was read

Subscribe once to `message.status_changed` and verify each delivery with your secret:

```ts
const subscription = await funnelchat.webhooks.create({
  url: 'https://your-app.example/hooks/funnelchat',
  events: ['message.status_changed'],
});
// Keep subscription.secret (FUNNELCHAT_WEBHOOK_SECRET below): it is shown only once.

app.post('/hooks/funnelchat', express.raw({ type: 'application/json' }), (req, res) => {
  const event = Funnelchat.webhooks.constructEvent(req.body, req.get('X-Funnelchat-Signature'), process.env.FUNNELCHAT_WEBHOOK_SECRET!);
  if (event.type === 'message.status_changed' && event.data.status === 'read') {
    console.log(`Message ${event.data.message_id} was read`);
  }
  res.sendStatus(200);
});
```

The status goes `sent`, `delivered`, `read` (or `failed`, with `error`). You can also ask for it: `funnelchat.messages.get(contactId, messageId)`, with `message.contact_id` and `message.id`. More in [Webhooks](#webhooks).

## Receive messages

Add `message.received` to the events of your subscription. Each one brings the message, the contact and the number that received it, the one to answer from:

```ts
if (event.type === 'message.received') {
  const { message, contact, device_id } = event.data;
  console.log(contact.phone, message.text ?? message.type); // text is null for a file without caption

  if (device_id && contact.id) {
    await funnelchat.messages.sendDirect({ device_id, contact_id: contact.id, text: 'Got it, thanks!' });
  }
}
```

`message.type` is one of the types the portal lists (`text`, `image`, `audio`…) or a new one WhatsApp brings before the portal lists it: handle a type you do not know instead of failing.

## Groups

Start from the groups your number is in, read live from WhatsApp, and write to one by its `uid`:

```ts
for await (const group of funnelchat.groups.listByDevice(device.id)) {
  console.log(group.uid, group.name); // '120363000000000001@g.us', 'Customers'
}

const { action_id } = await funnelchat.groups.sendMessage('120363000000000001@g.us', {
  device_id: device.id, // a QR number must be admin of the group
  type: 'text',
  text: 'Hi everyone!',
});
```

To learn who joins and leaves a group, follow it once:

```ts
const { data: followed } = await funnelchat.groups.follow('120363000000000001@g.us', { device_id: device.id });
console.log(followed.imported, followed.is_admin); // true, true
```

- The live list is reused for a minute per number, so a group just created in WhatsApp can take that long to show. A group already in your account brings `device_id`; `funnelchat.groups.list()` lists those.
- Writing to a group that is not in your account follows it first, with the same rules: a number that is not admin of the group answers `422 device_not_group_admin` and nothing is imported. Following needs **Groups and campaigns → Manage groups** (`403 import_permission_required`), takes up to 5 groups per number per minute (`429 import_rate_limited`, with `retryAfter`) and works with QR numbers only (`422 provider_unsupported` with an official one). `followed.imported` is `false` when the group was already in your account.
- The message goes out in the background: `group_action.completed` (with `action.uuid` equal to `action_id`) or `funnelchat.groups.retrieveAction(action_id)` tell you how it went. A file goes as `type: 'image'` (or `video`, `audio`, `document`) with its `https` `media_url`.
- Who joins or leaves a followed group arrives by `group_participant.joined` and `group_participant.left`: `group`, `participant` (`identity`, `identity_type`, `name`) and `campaign`, `null` for a group without a campaign.
- Permissions: **Groups and campaigns → View** to read, **Groups and campaigns → Send** to send and **Groups and campaigns → Manage groups** to follow.

## Workspaces

Each key belongs to the workspace where it was created (the one selected at the top of the panel) and only sees and changes what is in it: numbers, contacts, messages, groups, connect links and webhook subscriptions. Anything of another workspace answers `404`, as if it did not exist. Working for several clients? Create a key in each client's workspace.

Every webhook event says which workspace it belongs to, and a subscription only receives the events of its own workspace:

```ts
const event = Funnelchat.webhooks.constructEvent(rawBody, signature, secret);
console.log(event.type, event.data.workspace_id); // 'message.received', 37
```

An account with a single workspace, or without workspaces, works as always: its events carry the id of its default workspace. The caps of 20 keys and 50 subscriptions count per workspace.

## Every function of the portal

The SDK covers every function the developer portal publishes for an API key, the ones in [More functions](https://developers-portal.funnelchat.app/docs/mas-funciones/) included:

<!-- generated:functions — written by scripts/generate.mjs; do not edit by hand -->
**260 operations and 56 webhook events**, in the 30 groups of the portal (named as the portal names them):

- **[Primer uso](https://developers-portal.funnelchat.app/):** Mensajes.
- **[Funciones de WhatsApp](https://developers-portal.funnelchat.app/docs/mas-funciones/whatsapp/):** Números, Grupos, Contactos, Conversaciones, Atender una conversación, Cola de mensajes de un número, Acciones de grupo, Plantillas, Formularios, Costos y cuentas de Meta, Tu cuenta y tu equipo, Webhooks.
- **[Funciones de la plataforma](https://developers-portal.funnelchat.app/docs/mas-funciones/funnelchat/):** Etiquetas, Campos personalizados, Automatizaciones, Campañas, Envíos programados, Estadísticas, Difusiones, Tableros, Tickets, Notas, Respuestas rápidas, Carpetas de flujos, Puntaje, Ventas, Dominios propios, Conversions API, Alertas.
<!-- /generated:functions -->

The resources ([The pieces](#the-pieces)) wrap the most used ones. Any of them is a typed call with [`request`](#any-route), or `paginate` for a list, by the method and path the portal shows:

```ts
for await (const broadcast of funnelchat.paginate('/api/v1/broadcasts', { query: { perPage: 50 } })) {
  console.log(broadcast.id, broadcast.name);
}

const { data: tickets } = await funnelchat.request('GET', '/api/v1/tickets');
```

Campaigns and scheduled messages to groups are written with a key too: create, edit, pause and delete a campaign (**Groups and campaigns → Edit**), and schedule, edit and cancel a message to groups (**Groups and campaigns → Send**):

```ts
const scheduled = await funnelchat.request('POST', '/api/v1/scheduled-messages', {
  body: {
    name: 'Live class reminder',
    send_at: '2026-12-07 13:00:00', // UTC, as `YYYY-MM-DD HH:MM:SS`: `2026-12-07T13:00:00Z` is a 422
    group_ids: ['grp_AK2GMGeWAAdd8fZbtOVvE3Z'],
    messages: [{ type: 1, value: { message: 'The class starts in one hour!' }, shipping_order: 1 }],
  },
});

await funnelchat.request('POST', '/api/v1/campaigns/{campaign}/status', {
  path: { campaign: 'cmp_A6RMvAOjr0mHuLr08RpcwWu' },
  body: { active: false },
});
```

- A key schedules at most 10,000 sends to groups (groups × blocks × occurrences) in 24 hours: `429 send_budget_exceeded`, with `retryAfter`. A recurrence has to end, after 30 occurrences at most. A message with a risky text or frequency answers `422 risk_not_accepted`, with the detail in `risk`: send it again with `accept_risk: true`.
- Both deletes cannot be undone (`destructive: true` in `routes`). Cancelling a scheduled message stops what was still to go out and ends its recurrence; what was delivered stays in the groups. Deleting a campaign deletes it with its groups in Funnelchat and its statistics; the groups stay in WhatsApp. A campaign with official groups answers `409 campaign_has_official_groups`: delete it from the panel.
- Editing a campaign with a key changes the groups in WhatsApp only with `update_groups: true`. That, creating the groups at once (`auto_create_groups`) and moderation also need **Groups and campaigns → Manage groups**: without it, `403 operate_permission_required` and nothing changes. `photo`, `input_tag` and `output_tag` are set from the panel (`422` with a key).

`routes` lists every operation with its group as the portal names it (`tag`), the category of the group as the portal shows it (`category`), its permission and its summary; `routeGroups` has the groups in the portal's order. An operation with `destructive: true` cannot be undone, such as deleting a number: a script or an AI agent acting on its own should ask a person to confirm before calling it. `destructive: null` means the spec does not say.

---

## Reference

### Client options

| Option | What it is | Default |
|---|---|---|
| `apiKey` | Your key. | `FUNNELCHAT_API_KEY` |
| `environment` | `production` (`https://api.funnelchat.com`) or `staging`. | `production` |
| `baseUrl` | Another base URL, for example the [sandbox](#test-against-the-sandbox)'s; it wins over `environment`. | `FUNNELCHAT_BASE_URL`, or the URL of `environment` |
| `timeoutMs` | Maximum time of each attempt. | `30000` |
| `maxRetries` | Automatic retries (see [Retries](#retries)). `0` turns them off. | `2` |
| `defaultHeaders` | Headers sent with every request. | — |
| `fetch` | Another `fetch` implementation. | Node's |

CommonJS: `const { Funnelchat } = require('@funnelchat-hq/sdk');`. Every request sends `Authorization: Bearer <key>`, `Accept: application/json` and `User-Agent: funnelchat-node/<version> node/<version>`. The key never shows up in a `console.log` of the client or in an error.

### The pieces

| Resource | What it has |
|---|---|
| `funnelchat.devices` | Your WhatsApp numbers: `list` (filter by `external_reference`), `create` (a QR number), `qr`, `retrieve` (with `capabilities`), `update`, `delete`, `status`, `health`, connection history. The `id` of a number is the `device_id` you send with. |
| `funnelchat.connectLinks` | `create`, `get`, `list`, `revoke`: a page where your customer connects a number. |
| `funnelchat.contacts` | `list`, `create`, `upsert`, `retrieve`, `update`, `delete`, the tags and fields of a contact, `metaWindow` (the 24-hour window), notes. |
| `funnelchat.messages` | `send`, `sendDirect`, `sendForm`, `sendContactCard`, `forward`, `get` (one message by id), `list` (the history of a contact), `react`, `removeReaction`. |
| `funnelchat.templates` | `list`, `sync` (bring a number's templates from Meta), `create`, `retrieve`, `update`, `send`, `delete`. |
| `funnelchat.groups` | `listByDevice` (a number's live groups), `follow`, `list`, `retrieve`, participants and their joins and leaves, scheduled messages, actions, `sendMessage` and `retrieveAction`. |
| `funnelchat.webhooks` | Subscriptions (`list`, `create`, `retrieve`, `update`, `delete`, `test`, `listDeliveries`), the catalog (`events`), `verify` and `constructEvent`. |
| `funnelchat.conversations` | `list`, counters, mark everything as read or unread. |
| `funnelchat.forms` | WhatsApp forms: `list`, `templates`, `create`, `retrieve`, `update`, `delete`, `createVersion`, `sync`, `publish`, numbers, `versions`, answers and `metrics`. |
| `funnelchat.tags` | `list`, `create`, `retrieve`, `update`, `delete`, `listContacts`. |
| `funnelchat.customFields` | `list`, `create`, `retrieve`, `update`, `delete`. |

Parameters, bodies and responses are typed from the spec. Every other function of the portal is a typed call too: see [Any route](#any-route).

### Permissions

A key has the permissions ticked when it was created. The panel groups them by area, with one checkbox per level, and this README names each one as the panel shows it, such as **WhatsApp numbers → View**. In the panel, **Send** includes **View** and **Edit**, and **Edit** includes **View**.

| To | You need |
|---|---|
| List numbers, read their status and connect links | **WhatsApp numbers → View** |
| Create numbers, show their QR, create and revoke connect links, delete numbers | **WhatsApp numbers → Create, connect and delete** |
| Create contacts | **Contacts and conversations → Edit** |
| Send messages and templates | **Contacts and conversations → Send** |
| Bring a number's templates from Meta | **Contacts and conversations → Edit** |
| Read groups | **Groups and campaigns → View** |
| Send to a group | **Groups and campaigns → Send** (and **Groups and campaigns → Manage groups** for one not in the account yet) |
| Follow a group | **Groups and campaigns → Manage groups** |
| Webhook subscriptions | **Notifications (webhooks) → View** to read, **Notifications (webhooks) → Manage** for the rest, plus **View** of the area of each event |

### Send a message

Sending with a key follows the WhatsApp rules. **Every send answers right away with the registered message, `status: 'queued'`:** what happens next arrives by the `message.status_changed` webhook, or is read with `messages.get`.

**Open window: free text.** With an official Meta number you can only send free text if the contact wrote to you in the last 24 hours. Check the window first:

```ts
const window = await funnelchat.contacts.metaWindow('ctc_ABsza6Ialu1BCUyPFZ8WJvV', { device_id: 'dev_K7xv2LpQe9TnWc4RsYb1MzA' });

if (window.is_open) {
  const { message } = await funnelchat.messages.send('ctc_ABsza6Ialu1BCUyPFZ8WJvV', {
    device_id: 'dev_K7xv2LpQe9TnWc4RsYb1MzA',
    phone: '5491100000000',            // the phone of the same contact, without +
    text: 'Hi! Here is the info…',
    client_reference: 'order-8841',    // optional: your reference to follow it
  });
  console.log(message.id, message.status); // msg_Hj2Rw9KpXc5LnT7vQeZ0bYa 'queued'
}
```

- **By phone, without `contact_id`:** `sendDirect` and `templates.send` take `phone` (7 to 15 digits, with country code) and create the contact in the workspace of your key when it does not exist yet, as `contacts.upsert` would; the contact stays even if a rule then stops the send. With an official number you can send `whatsapp_id` (Meta's id of the person, such as `US.13491208655302741918`) instead of `phone`; with a QR number that is a `422`. A phone that is a contact of another workspace of your account answers `404`, and nothing is created or sent. With `contact_id` too, `phone` or `whatsapp_id` must be that contact's: otherwise `422 recipient_mismatch`. Creating the contact takes **Contacts and conversations → Edit**, which **Send** includes.
- `message.id` is the same `message_id` of `message.status_changed`. With it, `funnelchat.messages.get('ctc_ABsza6Ialu1BCUyPFZ8WJvV', message.id)` tells you how it is going: `status` moves from `queued` to `sent`, `delivered`, `read` or `failed`, and a `failed` one carries `error` (`code`, `title` and `reason`).
- `client_reference` (1 to 64 visible ASCII characters, no spaces) comes back in the history of the contact and in `message.status_changed`.
- `send` is `POST /api/v1/contacts/{contact}/message` and checks the `phone` (or `whatsapp_id`) of the body against the contact of the route: when it does not match, `422 recipient_mismatch`. `sendDirect` is `POST /api/v1/message/send-message`, with `device_id` and the recipient (`phone`, `whatsapp_id` or `contact_id`) in the body.
- Contact cards (`sendContactCard`) return `{ messages }`, one per card; a forward (`forward`) one item per destination with its `message` (or `null` when that destination was blocked); a template (`templates.send`) and a form (`sendForm`) `{ message }`.

**A file by URL.** `file` is the URL of the file. When it does not end in a known extension (a signed URL, or one without extension), say what it is with `file_type` and, for a document, the name it arrives with:

```ts
await funnelchat.messages.send('ctc_ABsza6Ialu1BCUyPFZ8WJvV', {
  device_id: 'dev_K7xv2LpQe9TnWc4RsYb1MzA',
  phone: '5491100000000',
  file: 'https://files.example.com/download?signature=abc123',
  file_type: 'document',        // image, video, audio, document or sticker
  file_name: 'invoice.pdf',
});
```

Without `file_type`, a URL without a known extension answers `422` with `errors.file_type`, and an unsupported extension `415` (`UnsupportedMediaTypeError`, with `supported_file_types` in `error.body`).

#### Templates

**Closed window: an approved template.** It is the only way to write to a contact after 24 hours with an official number. The route takes the number (`dev_K7xv2LpQe9TnWc4RsYb1MzA`) and the id of the template (`tpl_Vc8Lm2QxR5eYh1TnKw9ZpB3`), from `funnelchat.templates.list()`; send only the ones with `available: true` (Meta pauses or disables the others):

```ts
const { message } = await funnelchat.templates.send('dev_K7xv2LpQe9TnWc4RsYb1MzA', 'tpl_Vc8Lm2QxR5eYh1TnKw9ZpB3', {
  phone: '5491100000000',                       // a new phone becomes a contact, as with sendDirect
  template_variables: { body: { '1': 'Lucía' } }, // the value of each {{n}} of the body, by its number
});
```

A template you created directly in Meta does not appear in `templates.list()`? Bring the number's templates from Meta with `await funnelchat.templates.sync('dev_K7xv2LpQe9TnWc4RsYb1MzA')` and list again (official numbers only; with `status: 'in_progress'`, the rest arrives in a few seconds).

#### When a send is stopped

A send that breaks a rule is neither sent nor stored: you get an error with its `code`.

| Error | What happened | What to do |
|---|---|---|
| `422 window_closed` | Free text with the window closed, on an official number. | Send an approved template. |
| `422 antiblock_duplicate_content` | The same content repeated to the same contact. | Change the text or wait. |
| `422 antiblock_unanswered_limit` | Too many messages in a row to someone who does not answer. | Wait until they answer. |
| `422 recipient_mismatch` | The `phone` or `whatsapp_id` is not the contact of the route. | Use that contact's data. |
| `422 recipient_unsupported` | The contact is a group, a broadcast list or a channel. | Write to a group with `groups.sendMessage`. |
| `422 provider_unsupported` | The number cannot send that. | Check the `capabilities` of the number. |
| `422 device_unavailable` | The number is not connected. | Reconnect it. |
| `429 rate_limited` | You went over the pace of your number. It carries `retryAfter`. | Wait those seconds and retry. |
| `429 mac_lockout_24h` | The account is in the 24-hour lockout after using up the monthly active contacts. | Waiting a few seconds does not fix it. |

`isSendRuleError(error.code)` tells you whether the error is a rejected send; `SEND_ERROR_CODES` has all of them, with their HTTP status. A send is **never retried automatically** (see [Retries](#retries)).

#### A message to a group

`groups.sendMessage(uid, body)` answers `202` with `{ action_id, status: 'queued' }`. The body is `device_id` and `type`: `text` (with `text`, up to 4096 characters) or `image`, `video`, `audio` or `document` (with `media_url`, a public `https` URL that ends in an extension of the type; `caption` for an image or a video, `file_name` for a document). Polls, events, stickers, contacts and locations are not accepted. A QR number goes out at the pace of the scheduled messages; an official number checks the 24-hour window of the group and its quality first.

`groups.retrieveAction(action_id)` brings `status` (`queued`, `running`, `completed` or `failed`), `reason` when it failed and `result`, whose shape depends on the `type` of the action: for a message, `{ message: { uid } }`, with the id of the message in WhatsApp (see [Upgrading from 0.5](#upgrading-from-05)). Its rejections are in `GROUP_ACTION_ERROR_CODES`: `404 device_not_found`, `404 group_not_found`, `422 device_not_connected`, `422 device_not_group_admin` (a QR number that is not admin), `422 device_not_group_number` (an official group of another number), `422 window_closed`, `422 number_restricted`, `422 unsupported_type`, `429 too_many_pending_actions` (50 open actions on the number) and `404 action_not_found` when reading.

### Connect a number

A number belongs to the workspace of the key and takes a slot of the plan, as in the panel. Tag each number with your own `external_reference` (for example the id of your customer): it comes back in the number, in the links and in every `device.*` webhook.

**A connect link** is a single-use page on the Funnelchat domain. Send your customer there: the number is created when they finish.

```ts
const { data: link } = await funnelchat.connectLinks.create(
  {
    type: 'qr',                                     // a number by QR code
    country: 'br',                                  // the country of the phone that will scan the QR
    external_reference: 'customer-81',
    return_url: 'https://your-app.example/whatsapp/done',   // optional, https only
    expires_in_minutes: 1440,                       // 30 to 10080; 24 hours by default
  },
  { idempotencyKey: 'connect-customer-81' },
);
console.log(link.url); // https://api.funnelchat.com/connect/… — it carries the token and is shown only now
```

- Once your customer opens the page, they have 10 minutes to scan the QR.
- `country` (only `qr`, two letters, optional) is the country of the phone that will scan the QR: the WhatsApp session is opened from there, so send it when you know it. It does not go with `device_id` (a reconnection creates nothing), and the link returns it, lowercase.
- `type: 'meta'` (an official WhatsApp Cloud number) takes `allowed_connection_types: ['coexistence', 'dedicated']`, one or both. In production it answers `503 meta_connect_disabled` for now: official numbers are connected from the panel. `provision_us_number: true` (only `meta`) also offers a US number of the pool; it needs `dedicated` and does not go with `device_id` (`422 invalid_request`).
- `device_id` reconnects a number you already have, without taking a new slot; `same_number_as` (only `qr`) adds QR to a number in coexistence.
- You learn the result three ways: the `device.connected` webhook (with `connect_link_id` and `external_reference`), the `return_url` (`?connect_link_id=…&status=completed|failed&device_id=…&error_code=…`), or reading the link:

```ts
const { data } = await funnelchat.connectLinks.get(link.id);
console.log(data.status, data.device_id, data.error_code); // 'completed', 'dev_Bn4YcT1sWk7MfQ9eLxH2VoD', null

for await (const open of funnelchat.connectLinks.list({ status: 'pending', external_reference: 'customer-81' })) {
  await funnelchat.connectLinks.revoke(open.id); // only a pending link; any other answers 409
}
```

**A QR number, without a page.** Create it and show its QR yourself:

```ts
const { data: device } = await funnelchat.devices.create(
  { connection: 'qr', alias: 'Sales', country: 'br', external_reference: 'customer-81' },
  { idempotencyKey: 'qr-customer-81' },
);

const { data: qr } = await funnelchat.devices.qr(device.id);
// qr.qr_code is a PNG data URI (null once connected); ask again after qr.expires_in seconds
// (5 with a QR, 3 while the session starts, 0 once connected).

for await (const number of funnelchat.devices.list({ external_reference: 'customer-81' })) {
  console.log(number.id, number.connection, number.connected);
}
```

- **Ask for the QR every 5 seconds and have it scanned right away.** WhatsApp changes the code every few seconds and an old one no longer links ("can't link the device now"): replace the image with the latest one on each call, and never store, cache or forward a QR.
- An account has at most one QR number waiting to be scanned: creating another answers `409 pending_number_exists`, with that number's `device_id` in `error.body`. Show its QR instead, or delete it.
- `external_reference` changes with `devices.update(id, { external_reference })`.
- `devices.delete(id)` deletes a number and frees its slot. It is irreversible. An official number stops working through Funnelchat but stays registered with Meta; a QR one logs out. It sends `device.deleted`.
- `devices.list(query, options)` takes the query first, like every list. The signature of 0.1.2, `devices.list(options)`, still works.

**`idempotencyKey`** (both creates, 1 to 255 characters) is sent as `Idempotency-Key` and kept 24 hours. The same key with the same body answers the same response without creating another number or link, so after a timeout or a `5xx` you can repeat the call with it. Only a success is replayed, with the `Idempotent-Replayed: true` header (see it with `.withResponse()`); a rejection is evaluated again. On their own, creates follow the rule of writes (see [Retries](#retries)): they are retried only on a `429` or `503`, which guarantee nothing was created.

**The webhooks of numbers:**

| Event | `data` |
|---|---|
| `device.connected` | `device`, `connected_at`, `connect_link_id`. |
| `device.disconnected` | `device`, `disconnected_at`, `connect_link_id`, `reason`: `qr_logged_out`, `meta_account_not_registered`, `shadow_ban_protection`, `provider_error`, `disconnected_by_user` or `unknown`. |
| `device.deleted` | `device`, `deleted_at`, `connect_link_id`. |
| `device.health_changed` | `device`, `previous_state`, `state` (`available`, `limited`, `blocked`, `unknown`), `changed_at`, `connect_link_id`. Official numbers, only when the state changes. |
| `device.quality_changed` | `device`, `previous`, `current` (`GREEN`, `YELLOW`, `RED`), `changed_at`, `connect_link_id`. Official numbers. |
| `device.messaging_limit_changed` | `device`, `previous`, `current` (`TIER_250` … `TIER_UNLIMITED`), `changed_at`, `connect_link_id`. Official numbers. |
| `device.display_name_reviewed` | `device`, `decision` (`approved` or `rejected`), `previous_status`, `status`, `verified_name`, `rejection_reason`, `reviewed_at`, `connect_link_id`. |

- `device` is `{ id, name, number, connection, external_reference }`, where `connection` is `qr`, `coexistence`, `dedicated` or `null`.
- The dates (`connected_at`, `changed_at`…) are ISO 8601 in UTC, ending in `Z`.
- `connect_link_id`: in `device.connected`, the connect link of that connection; in the others, the link that last connected the number. `null` when it did not come from a link.

**When it is refused** (`NUMBER_ERROR_CODES` and `IDEMPOTENCY_ERROR_CODES`):

| Error | What happened |
|---|---|
| `403 numbers_not_included` | The plan does not include numbers. |
| `403 number_limit_reached` | Every number of the plan is in use (`limit`, `used`, `pending_device_ids` in the body). |
| `403 connect_not_allowed` | The account cannot connect numbers now. |
| `409 pending_number_exists` | A QR number is already waiting to be scanned; the body brings its `device_id`. |
| `422 qr_requires_coexistence` | QR can only be added to an official number in coexistence. |
| `422 method_already_present` | The number already has that method; the body brings its `device_id`. |
| `422 invalid_reference_device` | `same_number_as` or `device_id` is not a number of yours that can take it. |
| `422 connection_type_mismatch` | A link with `device_id` of a number that connects another way than `type`. |
| `429 too_many_open_links` | 20 connect links are open. Revoke some. |
| `503 meta_connect_disabled` | Official numbers cannot be connected by link yet. QR links work. |
| `409 link_not_pending` | Revoking a link that already ended. |
| `422 idempotency_key_mismatch` | The key was used with another body. |
| `422 invalid_idempotency_key` | The key is not 1 to 255 characters. |
| `409 operation_in_progress` | The first call with that key is still running. |
| `422 provider_unsupported` | `devices.qr` on an official number. |
| `409` on `devices.qr` | The number cannot connect now: `trial_number_blocked`, `number_suspended_by_plan`, `device_inactive`, `provisioning_quota_exceeded`. |

`NUMBER_ERROR_CODES` lists the rest (`payment_required`, `provider_error`, `device_not_meta`…), with their status; `meta_error` comes with the status Meta gave and Meta's reason in `message`. `isNumberQuotaError(error.code)` tells you whether it was the quota of the plan (`numbers_not_included`, `number_limit_reached`, `pending_number_exists`, `qr_requires_coexistence`, `method_already_present`). `too_many_open_links` and `meta_connect_disabled` are never retried automatically.

### Webhooks

Verify the signature over the **raw body**, exactly as it arrived. If you parse it and serialize it again, the signature changes: use `express.raw`, not `express.json`.

```ts
import express from 'express';
import { Funnelchat, WebhookVerificationError } from '@funnelchat-hq/sdk';

const app = express();

app.post('/hooks/funnelchat', express.raw({ type: 'application/json' }), (req, res) => {
  let event;
  try {
    event = Funnelchat.webhooks.constructEvent(
      req.body,                                // Buffer: the raw body
      req.get('X-Funnelchat-Signature'),
      process.env.FUNNELCHAT_WEBHOOK_SECRET!,  // the full secret, with whsec_
    );
  } catch (error) {
    if (error instanceof WebhookVerificationError) return res.sendStatus(400); // error.reason says why
    throw error;
  }

  res.sendStatus(200); // answer fast (under 10 s) and process later
  queue.push(event);   // deduplicate by event.id: a retry brings the same one
});

function handle(event) {
  switch (event.type) {
    case 'message.received':
      console.log(event.data.device_id, event.data.contact.phone, event.data.message.text);
      break;
    case 'message.status_changed':
      console.log(event.data.message_id, event.data.status, event.data.client_reference);
      break;
    case 'group_participant.joined':
      console.log(event.data.group.uid, event.data.participant.identity);
      break;
    default:
      // A type your code does not know yet: it is not an error, answer 2xx anyway.
  }
}
```

- `constructEvent` verifies the signature and returns the typed event: with `event.type`, TypeScript knows the shape of `event.data`, and every `data` has `workspace_id`. When something fails, it throws `WebhookVerificationError` with `reason`: `missing_header`, `malformed_header`, `timestamp_out_of_tolerance`, `signature_mismatch`, `invalid_body`, `invalid_json`…
- To just get a yes or no, `Funnelchat.webhooks.verify(rawBody, signatureHeader, secret)` returns `true` or `false` and never throws.
- Both reject a signature whose `t` is more than 300 seconds away from your clock. To change it: `{ toleranceSeconds: 600 }` as the fourth argument.
- The algorithm is the portal's: `X-Funnelchat-Signature: t=<unix>,v1=<hex>`, where `v1` is the HMAC-SHA256, with the full secret, of `"<t>." + raw body`, compared in constant time; there can be several `v1`. The tests use the portal's test vectors.
- `webhookEvents` lists the types the SDK knows, with their status (`live` or `planned`).

#### Subscribe

```ts
const subscription = await funnelchat.webhooks.create({
  url: 'https://your-server.example/hooks/funnelchat',
  events: ['message.received', 'message.status_changed', 'device.connected', 'device.disconnected', 'group_participant.joined', 'group_participant.left'],
  description: 'My integration',
});
// Store subscription.id and subscription.secret: the secret is shown only once.
```

- Name every event you want: `message.status_changed` too. `events` is typed with the names the API accepts.
- Permissions: **Notifications (webhooks) → View** to read and **Notifications (webhooks) → Manage** for the rest. Also, a key can only subscribe to events of the areas it can read: **Contacts and conversations → View**, **Groups and campaigns → View** and **WhatsApp numbers → View**. Asking for others is a `422` on `events`.
- A subscription belongs to the workspace of the key that created it and receives only that workspace's events; `list()` brings every subscription of the workspace, also the ones of other integrations. To change the URL use `update(id, …)` (the secret stays). `test(id)` sends a signed `webhook.test` right now and `listDeliveries(id)` is the history.
- A workspace has up to 50 subscriptions, whatever their status: one more answers `422 webhooks_limit_reached` (`WEBHOOK_ERROR_CODES`).
- To rotate the secret, use the panel: that route is not open to API keys.

### Pagination

`list…` methods return a lazy page: nothing is requested until you use it.

```ts
// Every item of every page:
for await (const contact of funnelchat.contacts.list({ perPage: 100, tag_mode: 'any', tag_ids: [12] })) {
  console.log(contact.id);
}

// Page by page:
let page = await funnelchat.tags.list({ perPage: 50 });
console.log(page.data, page.requestId);
while (page.hasNextPage()) {
  page = await page.getNextPage();
}
```

The SDK understands the three ways the API paginates: by page number (`meta.current_page` and `meta.last_page`), by cursor (`meta.next_cursor`) and lists that come whole in an array. The page size is asked with the parameter of each route (`perPage`, `per_page` or `pageSize`, as the spec says).

### Errors

Everything the SDK throws extends `FunnelchatError`. When the API answers with an error, it is an `APIError`:

| Property | What it is |
|---|---|
| `status` | The HTTP status. |
| `code` | The stable `error` of the body (`validation_failed`, `window_closed`, `rate_limited`, `route_not_available`…). Every error of a route open to keys carries one. |
| `message` | The `message` of the body, meant for people. Decide by `status` and `code`, not by `message`. |
| `requestId` | The `X-Request-Id` of the response. **Quote it when you report a problem.** |
| `retryAfter` | The seconds of `Retry-After`, when present. |
| `errors` | In a `422 validation_failed`, the messages per field. |
| `body` | The full body, with the fields of each error. |

Each HTTP status has its class: `BadRequestError` (400), `AuthenticationError` (401), `PermissionDeniedError` (403), `NotFoundError` (404), `ConflictError` (409), `UnsupportedMediaTypeError` (415), `UnprocessableEntityError` (422), `RateLimitError` (429) and `InternalServerError` (5xx); a `402` is an `APIError`. No response: `APIConnectionError`, and `APIConnectionTimeoutError` when it went over `timeoutMs`. Aborted with your own `AbortSignal`: `APIUserAbortError`.

```ts
import { APIError, RateLimitError } from '@funnelchat-hq/sdk';

try {
  await funnelchat.contacts.retrieve('ctc_ABsza6Ialu1BCUyPFZ8WJvV');
} catch (error) {
  if (error instanceof RateLimitError) {
    console.log(`Wait ${error.retryAfter} s`);
  } else if (error instanceof APIError) {
    console.log(error.status, error.code, error.message, error.requestId);
  } else {
    throw error;
  }
}
```

Every area answers errors in the same format, `error` and `message`, and these codes mean the same on any route (`COMMON_ERROR_CODES`):

| Error | What happened |
|---|---|
| `402 payment_required` | The payment of the account is due: settle it in the Funnelchat panel. Retrying does not help. |
| `404 not_found` | It does not exist, or it is of another account or workspace than the key's. |
| `422 validation_failed` | The body or the query is not valid: `errors` has the messages per field. |
| `429 rate_limited` | Too many calls. It carries `Retry-After`: wait that many seconds (`retryAfter`). |

The errors of the API entry and of access control apply to any route (`ACCESS_ERROR_CODES`):

| Error | What happened |
|---|---|
| `401 unauthenticated` | The key is missing or not valid. |
| `403 permission_denied` | The key lacks the permission of the route, such as **WhatsApp numbers → Create, connect and delete**: give the key that permission in the panel. |
| `403 route_not_available` | The route is not open to API keys (or it is turned off). |
| `404 route_not_found` | The route does not exist in the public API. |
| `429 daily_cap_exceeded` | The daily call cap of the key was reached. It carries `Retry-After`. |
| `500 edge_misconfigured` | A problem on our side: report it with the `requestId`. |
| `500 gate_misconfigured` | A problem on our side: report it with the `requestId`. |
| `502 origin_unreachable` | The API could not reach the area of the route. Treat it as a timeout: if it was a write, check whether it was applied before repeating it. |
| `503 gate_unavailable` | The call could not be evaluated and nothing ran. It carries `Retry-After`. |

**The `X-Request-Id` of a successful response** is at hand too: every call returns a promise with `withResponse()`.

```ts
const { data, requestId, response } = await funnelchat.contacts.retrieve('ctc_ABsza6Ialu1BCUyPFZ8WJvV').withResponse();
```

### Retries

- Reads and writes that give the same result when repeated (`GET`, `PUT`, `DELETE`) are retried on a `429`, a `5xx` or a network error (also when `timeoutMs` ran out), up to `maxRetries` times (2 by default).
- Other writes (`POST`, `PATCH`) are retried **only when the API guarantees they were not applied**: `429` and `503`. A `500`, `502` or `504`, a timeout or a dropped connection can come after the write was applied, so the error is thrown right away: read the state before repeating it.
- **A send is never retried automatically**: the `POST`s that need a **Send** permission (messages, forms, cards, forwards, templates, messages to a group and scheduled messages to groups). If a `429 rate_limited` sent nothing and you want the SDK to retry for you, ask for it in that call with `{ retrySend: true }`: it then follows the rule of writes. `mac_lockout_24h`, `mac_limit_reached` and `too_many_pending_actions` are never retried.
- With `Retry-After`, the wait is exactly what it asks for. If it asks for more than 60 seconds, there is no wait: the error is thrown right away with its `retryAfter` and you decide. Without `Retry-After`, the wait is exponential: 0.5 s, 1 s, 2 s… up to 8 s, with some jitter.
- Per call you can change `maxRetries`, `timeoutMs` and `signal`:

```ts
await funnelchat.tags.list({}, { maxRetries: 0, timeoutMs: 5000, signal: AbortSignal.timeout(10_000) });
```

### Any route

`request` calls any route. With a route of the spec (every function the portal publishes), the path parameters, the query, the body and the response are typed:

```ts
const contact = await funnelchat.request('GET', '/api/v1/contacts/{contact}', { path: { contact: 'ctc_ABsza6Ialu1BCUyPFZ8WJvV' } });

const stats = await funnelchat.request('GET', '/api/v1/broadcasts/{broadcast}/statistics', { path: { broadcast: 77 } });
```

A route that is not in the spec yet works the same, untyped (or with the types you pass):

```ts
const result = await funnelchat.request<{ ok: boolean }>('POST', '/api/v1/something-new', { body: { a: 1 } });
```

`paginate` is the same for lists: `for await (const item of funnelchat.paginate('/api/v1/broadcasts'))`.

The query is built the way Laravel reads it: arrays as `key[]=a&key[]=b`, objects with brackets and booleans as `1` and `0`.

The types of the spec are exported too: `paths`, `components`, `operations`, and the shorthands `Body<'/api/v1/tags', 'POST'>`, `Query<'/api/v1/contacts'>`, `ResponseBody<…>`. The `routes` table has every operation with its area, its permission, its group and whether it can be undone (`destructive`); `routeGroups` has the groups of the portal.

### Test against the sandbox

The sandbox imitates the API on your machine: sends with their status cycle, signed webhooks and the WhatsApp rules, without a real account and without sending anything. Start it (it listens on `http://127.0.0.1:4010`):

```bash
npx @funnelchat-hq/sandbox
```

Then point the client at it, with any key shaped like a real one:

```ts
const funnelchat = new Funnelchat({ apiKey: '1|fc_live_sandbox', baseUrl: 'http://127.0.0.1:4010' });
```

Or leave the code as it is and set the base URL in the environment, which the client reads when you do not pass `baseUrl`:

```bash
FUNNELCHAT_BASE_URL=http://127.0.0.1:4010 FUNNELCHAT_API_KEY='1|fc_live_sandbox' node app.js
```

**Without `baseUrl` or `FUNNELCHAT_BASE_URL`, the client calls production**, whatever key you give it: check `funnelchat.baseUrl` before trying anything with a real key. Use `127.0.0.1` rather than `localhost`, which Node 18 may resolve to an address the sandbox does not listen on.

Each session of the sandbox starts with two numbers, an official one (`dev_Sandbox0Oficial00000000`) and a QR one (`dev_Sandbox0QR0000000000000`), and a contact (`ctc_Sandbox0Contacto0000000`, phone `5491100000000`). `POST /_sandbox/reset` starts over, and `GET /_sandbox/state` shows what it holds.

### Pending of the spec

The types come from the spec the developer portal publishes (`spec/funnelchat.json`; where it came from, its URL and its `sha256`, in `spec/procedencia.json`). Where production answers otherwise than that spec says, or the spec shows an event only by an example or without one, a separate layer corrects it, `spec/pending.json`, which generation applies **only while the spec still says exactly what the entry corrects**; each entry cites the production code it was read in:

- what a send answers (`{ message }`, never `null`);
- the `data` of the events the spec shows only by an example, or without one, or vaguer than production sends it, such as the `device.*` events, `message.received`, `message.status_changed` and `group_participant.*`;
- the `type` of a `message.received` message, which takes the types the spec lists or any other string.

The layer never adds an operation or an event the portal does not publish. `src/pending/` has what is not OpenAPI (the `workspace_id` of every event) and `src/core/error-codes.ts` the error codes.

### Upgrading from 0.7

0.8.0 takes the types of the portal spec of 18-11-2026, which match what production takes in these places:

- `messages.sendForm`: `form_id` is the form's `family_id` (`frm_…`), not a version (`frv_…`), which production refuses.
- `templates.send`: `template_variables.body` is an object by the number of each variable, `{ '1': 'Lucía' }`, not a list. `phone` or `whatsapp_id` goes always.
- `templates.create`: `device_id` is required and `params` is `{ body, samples }`.
- A body that needs one of several fields says so: `messages.send` (`phone` or `whatsapp_id`), `messages.sendDirect` (`contact_id`, `phone` or `whatsapp_id`), `contacts.create` (`phone` or `whatsapp_id`) and `contacts.delete` (`contactIds`, or `all: true`). `connectLinks.create`, `groups.sendMessage` and `POST /api/v1/groups` (by `request`) take one of their variants: a Meta link needs `allowed_connection_types` and takes no `country`, and a QR link that reconnects a number takes no `country`.
- A connect link's `url` is `string | null`: only the answer of `create` has it. Its `status` is one of `pending`, `completed`, `failed`, `expired` and `revoked`.
- The `data` of `account.blocked` and the `mac.*` events no longer has a numeric `workspace_id`.
- Without `baseUrl`, the client takes the `FUNNELCHAT_BASE_URL` environment variable before the URL of `environment`.

A body that compiled with 0.7 and stops compiling here was already refused by production.

### Upgrading from 0.6

0.7.0 takes the types of portal v0.7.0, where the API uses **opaque ids**, with no transition: every id of ours that was a number is now a string with a prefix per type, such as `ctc_ABsza6Ialu1BCUyPFZ8WJvV` (three letters, `_`, 23 base62 characters; `^ctc_[A-Za-z0-9]{23}$`). An integer, or an id of another type, answers `404` as if it did not exist. The `uid` of a group, the `uuid` of a campaign, the `uid` of a message, the ids of a WABA and `workspace_id` stay as they were. The portal's **Identifiers** page has the table of prefixes.

- Contacts, numbers (`device_id`), messages, templates, forms (and their versions), tags, custom fields, connect links, flows, campaigns and the rest are `string` in every parameter, body, answer and webhook event: `funnelchat.contacts.retrieve('ctc_…')`, `device_id: 'dev_…'`, `event.data.message_id`, `connect_link_id`. Arrays of ids, such as `contactIds` and `contact_card_ids`, are `string[]`. Your code stops compiling where it passes or compares a number.
- **Store ids as text, as they arrive.** Do not build them, parse them or convert them with `Number()`, and do not rely on their prefix or length beyond the pattern above. A column that held the integer id needs a text type (for example `VARCHAR(40)`).
- The ids you stored before are not valid: read them again from the API (`list`, or the id the webhook brings) and replace them.

### Upgrading from 0.5

0.6.0 takes the types of portal v0.6.16, which change what some calls resolve to:

- `groups.retrieveAction`: `type` and `group` are typed, and `result` is typed by the `type` of the action: `{ participants }`, `{ group, invite_link }`, `{ invite_link }`, `{ message: { uid } }` or `{}`. `result.message` no longer compiles without telling TypeScript which one it is, such as `(result as { message: { uid: string | null } }).message.uid` for a `send_message`; `uid` can be `null`.
- `contacts.update`, `contacts.delete`, `customFields.delete`, `tags.update`, `tags.delete` and `forms.delete` resolve to `unknown`: the API answers them without a body to read. Read the resource again if you need it.
- `forms.createVersion` resolves to `{ data, created, lint, numbers }`, not a string, and `contacts.attachCustomField`, `conversations.countClosed` and the other answers the portal corrected take the shape the API sends.
- The error codes the portal names since v0.6.16 are known codes: `gate_misconfigured`, `device_not_meta`, `device_not_ready`, `unsupported_provider`, `meta_error`, `plan_cap_reached` and `webhooks_limit_reached` (`WEBHOOK_ERROR_CODES`).

### Upgrading from 0.4

0.5.0 types the `type` of a `message.received` message as the types the portal lists or any other string, because a new type can arrive before the portal lists it: a `switch` over it needs a `default`, and an exhaustive check with `never` no longer compiles. The `label` of each answer of `whatsapp_form.completed` is a `string`, never `null`: a question without a label brings its name.

### Upgrading from 0.3

0.4.0 types only what the portal publishes for an API key. Routes it does not publish are closed to keys in production, so these methods are gone:

- `devices.me` and `devices.checkPhone`;
- `templates.quickReplyButtons`;
- `groups.listMessages` (sending to a group, `groups.sendMessage`, stays);
- `conversations.update`;
- `webhooks.rotateSecret` (rotate the secret from the panel).

`request` no longer types the other routes the portal does not publish, among them the panel's webhook endpoints (`/api/v1/webhooks/endpoints…`; the subscriptions of a key are `/api/v1/webhooks`), `POST /api/v1/lead-score/events`, the logs of numbers (`/api/v1/devices/logs` and `/api/v1/devices/{device}/logs…`), `POST /api/v1/devices/{device}/extension-token`, the disconnect survey, the chats and open conversations of a number, the `update-webhook-received…` routes of a number, `GET /api/v1/stats/countries`, the participants and webhooks of a campaign, `GET /api/v1/flows/{flow}/active-contacts-list`, and creating, editing, verifying, testing and deleting an alert destination (`/api/v1/alerts/destinations…`; the rest of `/api/v1/alerts` is published). `webhookEvents` and `WebhookEventType` no longer have the events the portal does not publish: `ai_quota.low_balance`, `ai_quota.topup_succeeded`, `ai_quota.topup_failed`, `billing.plan_blocked` and `subscription.expiring`.

### Development

```bash
npm install
npm run generate:check   # the generated files, the README block and spec/pending.json are up to date
npm run typecheck        # tsc, including the type checks of test/types.test.ts
npm run lint
npm test                 # vitest, no network and no keys: a mocked fetch
npm run build            # dist/ in ESM and CJS, with .d.ts
FUNNELCHAT_SANDBOX_URL=http://127.0.0.1:4010 npm run test:e2e   # against a running sandbox
```

The SDK runs on Node 18 or later; the development tools (vitest 4, eslint 9) need Node 20.19 or later.

Every pull request and every push to `main` runs `.github/workflows/ci.yml`: the checks above on Node 20, 22 and 24, the e2e tests against `@funnelchat-hq/sandbox` at a fixed version (0.7.0; the tests use the ids it seeds, `SEED` in `test/e2e/sandbox.ts`), and the built package on Node 18 (`scripts/smoke.mjs`).

To release, push a `vX.Y.Z` tag on a commit of `main` matching the `version` in `package.json`. `.github/workflows/publish.yml` fails before publishing when the tag does not match or its commit is not on `main`, runs CI on it, and publishes through npm Trusted Publishing, with provenance. A pre-release (`vX.Y.Z-rc.N`, `vX.Y.Z-beta.N`) is published with the `next` dist-tag, never as `latest`.

Everything generated comes from one script:

```bash
curl -fsSo /tmp/funnelchat.json https://developers-portal.funnelchat.app/specs/funnelchat.json
npm run generate -- --spec /tmp/funnelchat.json --source url=https://developers-portal.funnelchat.app/specs/funnelchat.json --source portal_version=v0.7.0
npm run generate   # with the spec in spec/, for example after editing spec/pending.json
```

1. With `--spec`, it copies the spec to `spec/funnelchat.json` and writes `spec/procedencia.json`: where it came from and the `sha256` of the file. Generate only from the spec the portal publishes (`/specs/funnelchat.json`): it carries every function an API key can use, and nothing closed to keys. For a downloaded file, say on the command line where it came from (`--source url=…`) and the version of the portal that published it (`--source portal_version=…`); `--expect-sha256 <hex>` refuses a file whose `sha256` is not the one announced; from a checkout of the portal, the repository, branch and commit are read from git (`--source key=value` and `--domain <area>=<sha>@<branch>@<snapshot_at>` declare what git cannot say; `spec/procedencia.json` marks those fields as declared).
2. It applies `spec/pending.json`, but only while the spec still says what an entry corrects, and lists the entries a new spec made unnecessary so you can delete them from there. An `operationPatches` entry without `while` adds body properties or `parameters` (such as a query filter) one by one, only while the operation lacks them. A `responsePatches` entry, and an event with `x-fc-replace-while`, replace the spec's only while it still matches: a key starting with `/` is a JSON Pointer into the operation or the event (`/responses/200/content/application~1json/schema`), so the entry stops applying, and is listed, as soon as the spec changes that place. It never adds an operation or an event the spec does not publish. A string whose known values the layer lists in `x-extensible-enum` instead of `enum` is typed as those values or any other string.
3. It writes `src/generated/openapi.ts` (with [openapi-typescript](https://openapi-ts.dev)), `src/generated/routes.ts` (every operation, with area, permission, group, category and whether it can be undone, and the groups of the portal), `src/generated/events.ts` (the event catalog and the shape of the `data` of each one) and the block of [Every function of the portal](#every-function-of-the-portal) in this README. The category of each group comes from the spec: `x-fc-categoria` on its `x-tagGroups` entry (or an entry that groups several tags), named and linked as `x-fc-categorias` lists it.

```
spec/            the spec, its provenance and the pending layer
scripts/         generate.mjs (the generator) and format-pending.mjs
src/generated/   generated code (never edited by hand)
src/pending/     what is pending of the spec and is not OpenAPI
src/core/        HTTP, retries, pagination, errors and their codes
src/resources/   the pieces
src/webhooks/    signature and events
test/            vitest; test/e2e against the sandbox
```

## License

[MIT](LICENSE)
