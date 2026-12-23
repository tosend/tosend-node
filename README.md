# toSend Node.js SDK

Official Node.js SDK for [toSend](https://tosend.com), a transactional email service for apps, websites and agencies.

## What is toSend?

toSend is a transactional email service, in the same category as Postmark, Mailgun, SendGrid and Resend. It delivers the email your app sends, such as password resets, receipts and notifications. It also sends marketing email, such as newsletters, to people who opted in. You can send through the REST API, an SMTP relay, or the free FluentSMTP plugin on WordPress. toSend is built by WPManageNinja, the team behind FluentSMTP, FluentCRM and Fluent Forms.

- One plan with every feature included: verified domains, 14-day searchable logs, automatic suppressions and signed webhooks
- A workspace for each project or client, with its own domains, API keys and sending reputation (the API calls a workspace a team)
- Official SDKs for [Node.js](https://github.com/tosend/tosend-node), [Python](https://github.com/tosend/tosend-python), [Go](https://github.com/tosend/tosend-go), [PHP](https://github.com/tosend/tosend-php) and [Laravel](https://github.com/tosend/tosend-laravel)
- A hosted [MCP server](https://tosend.com/docs/guide/mcp/) to manage your account from Claude, ChatGPT or any MCP client
- Data [stored in the EU](https://tosend.com/eu/)

To send email you need an API key from the [dashboard](https://dash.tosend.com) and a verified sending domain.

[Website](https://tosend.com) · [Docs](https://tosend.com/docs/) · [API reference](https://tosend.com/docs/api/introduction/) · [Pricing](https://tosend.com/pricing/)

## Features

- Send one email, or up to 100 in one batch request
- To, CC and BCC with up to 50 recipients per email, plus reply-to and custom headers
- File attachments and inline images, up to 10 MB per email
- A plain-text version is generated for you when you send only HTML
- Account info: status, credit balance, send rate and the verification status of each domain
- An Admin API client (`ToSendAdmin`) for agencies and platforms: create a workspace for each client, add domains and read their DNS records, create sending keys, manage webhooks and suppressions, and read email logs
- `ToSendError` with the API's message and field errors, and `isValidationError`, `isAuthenticationError` and `isRateLimitError` checks
- No runtime dependencies. TypeScript types are included, with ESM and CommonJS builds
- Node.js 22 or higher

## Installation

```bash
npm install tosend
```

## Quick Start

```typescript
import { ToSend } from 'tosend';

const tosend = new ToSend('tsend_your_api_key');

const response = await tosend.send({
  from: { email: 'hello@yourdomain.com', name: 'Your App' },
  to: [{ email: 'user@example.com' }],
  subject: 'Welcome!',
  html: '<h1>Hello!</h1><p>Thanks for signing up.</p>',
});

console.log(response.message_id);
```

## Usage

### Send an Email

```typescript
const response = await tosend.send({
  from: { email: 'hello@yourdomain.com', name: 'Your App' },
  to: [
    { email: 'user@example.com' },
    { email: 'another@example.com', name: 'John Doe' },
  ],
  subject: 'Hello!',
  html: '<h1>Welcome</h1>',
  text: 'Welcome', // optional
});
```

### With CC, BCC, and Reply-To

```typescript
const response = await tosend.send({
  from: { email: 'hello@yourdomain.com' },
  to: [{ email: 'user@example.com' }],
  cc: [{ email: 'cc@example.com' }],
  bcc: [{ email: 'bcc@example.com' }],
  reply_to: { email: 'support@yourdomain.com', name: 'Support' },
  subject: 'Hello',
  html: '<p>Hello World</p>',
});
```

### With Attachments

```typescript
import * as fs from 'fs';

const response = await tosend.send({
  from: { email: 'hello@yourdomain.com' },
  to: [{ email: 'user@example.com' }],
  subject: 'Your Invoice',
  html: '<p>Please find your invoice attached.</p>',
  attachments: [
    {
      type: 'application/pdf',
      name: 'invoice.pdf',
      content: fs.readFileSync('invoice.pdf').toString('base64'),
    },
  ],
});
```

### Inline Images

Give an attachment a `content_id` and reference it from the HTML with `cid:`:

```typescript
await tosend.send({
  from: { email: 'hello@yourdomain.com' },
  to: [{ email: 'user@example.com' }],
  subject: 'Welcome',
  html: '<img src="cid:logo@yourdomain.com" alt="Logo">',
  attachments: [
    {
      type: 'image/png',
      name: 'logo.png',
      content: fs.readFileSync('logo.png').toString('base64'),
      content_id: 'logo@yourdomain.com',
    },
  ],
});
```

### Batch Sending

Send multiple emails in a single request:

```typescript
const response = await tosend.batch([
  {
    from: { email: 'hello@yourdomain.com' },
    to: [{ email: 'user1@example.com' }],
    subject: 'Hello User 1',
    html: '<p>Welcome!</p>',
  },
  {
    from: { email: 'hello@yourdomain.com' },
    to: [{ email: 'user2@example.com' }],
    subject: 'Hello User 2',
    html: '<p>Welcome!</p>',
  },
]);

response.results.forEach((result) => {
  if (result.status === 'success') {
    console.log('Sent:', result.message_id);
  } else {
    console.log('Failed:', result.message);
  }
});
```

### Get Account Info

```typescript
const info = await tosend.getAccountInfo();

console.log(info.account.status);          // 'active'
console.log(info.account.credit_balance);  // null = no credit limit
console.log(info.account.limit_per_second);

info.domains.forEach((domain) => {
  console.log(domain.domain_name, domain.verification_status);
});
```

## Admin API

`ToSendAdmin` is a separate client for the [Admin API](https://tosend.com/docs/api/admin-api). It takes an admin key (`tsend_admin_...`) and refuses a sending key at construction. Each call needs the matching [scope](https://tosend.com/docs/api/admin-api#scopes) on the key.

```typescript
import { ToSendAdmin } from 'tosend';

const admin = new ToSendAdmin(process.env.TOSEND_ADMIN_KEY!);

// Act on one of your client teams (sends X-Account-Id)
const client = admin.forAccount(4203);

const domain = await client.createDomain('client.example.com');
const detail = await client.getDomain(domain.id);
console.log(detail.dns_records.dkim); // show these records to your client

// Needs api_keys:write and emails:send
const key = await client.createSendingKey('Client: Acme Corp');
console.log(key.api_key); // returned once, store it now

// Needs emails:send
await client.send({
  from: { email: 'hello@client.example.com' },
  to: [{ email: 'user@example.com' }],
  subject: 'Hi',
  html: '<p>Hello</p>',
});
```

Also available: `getInfo` (checks the key and lists its scopes), `listDomains`, `deleteDomain`, `listEmails`, `getEmail`, `listSuppressions`, `deleteSuppression`, `listWebhooks`, `createWebhook`, `updateWebhook`, `deleteWebhook`, `listSendingKeys`, `deleteSendingKey`, `listTeams`, `createTeam` (`createTeam('Acme', { ses_region: 'eu-central-1' })` for an EU team; the region can't be changed later), `updateTeam` and `batch`. List methods take `page` and `per_page` and return `{ data, total, page, per_page }`.

## Configuration

### Simple (API key only)

```typescript
const tosend = new ToSend('tsend_your_api_key');
```

### With Options

```typescript
const tosend = new ToSend({
  apiKey: 'tsend_your_api_key',
  baseUrl: 'https://api.tosend.com', // optional
  timeout: 30000, // optional, in milliseconds
});
```

## Error Handling

```typescript
import { ToSend, ToSendError } from 'tosend';

try {
  const response = await tosend.send({
    from: { email: 'hello@yourdomain.com' },
    to: [{ email: 'user@example.com' }],
    subject: 'Hello',
    html: '<p>Hello</p>',
  });
} catch (error) {
  if (error instanceof ToSendError) {
    console.log('Error:', error.message);
    console.log('Code:', error.code);
    console.log('Errors:', error.errors);

    if (error.isValidationError) {
      // Handle validation error (422)
    }

    if (error.isAuthenticationError) {
      // Handle auth error (401/403)
    }

    if (error.isRateLimitError) {
      // Handle rate limit (429)
    }
  }
}
```

## TypeScript

Full TypeScript support with exported types:

```typescript
import {
  ToSend,
  ToSendError,
  SendEmailParams,
  SendEmailResponse,
  BatchEmailResponse,
  AccountInfo,
  Address,
  Attachment,
} from 'tosend';
```

## MCP server

toSend has a hosted [MCP](https://modelcontextprotocol.io) server, so an AI assistant or coding agent can work with a toSend account directly. It can add a domain and list the DNS records that are missing, create a sending key, look up whether an email was delivered, and list bounces and suppressions. There is nothing to install.

| Setting | Value |
|---|---|
| Server URL | `https://mcp.tosend.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth. You approve the connection in the toSend dashboard and choose the workspace and permissions |

Claude Code:

```bash
claude mcp add --transport http tosend https://mcp.tosend.com/mcp
```

Cursor (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "tosend": { "url": "https://mcp.tosend.com/mcp" }
  }
}
```

Claude, ChatGPT and VS Code are covered in the [MCP guide](https://tosend.com/docs/guide/mcp/). The server is listed in the official [MCP Registry](https://registry.modelcontextprotocol.io) as `com.tosend/tosend`, and the [tosend-mcp repository](https://github.com/tosend/tosend-mcp) has the full tool list.

## API limits and behaviour

| | |
|---|---|
| Base URL | `https://api.tosend.com` |
| Sending key | Starts with `tsend_`. Create it in the [dashboard](https://dash.tosend.com/app/api-keys). It can be restricted to one sending domain |
| Admin key | Starts with `tsend_admin_`. Used only by the Admin API client |
| From address | Must use a domain you have verified in toSend |
| Recipients | Up to 50 per email across `to`, `cc` and `bcc` |
| Attachments | Up to 10 MB per email in total |
| Batch | Up to 100 emails per request |
| Rate limit | The API returns `429` with a `Retry-After` header. Wait that long, then send the same request again |
| SMTP | `smtp.tosend.com` on port 465 (SSL/TLS) or 587 (STARTTLS), if you prefer SMTP to the API |

Full details are in the [API reference](https://tosend.com/docs/api/introduction/).

## Requirements

- Node.js 22 or higher

## License

MIT
