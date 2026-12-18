# Raw curl walkthrough — 402 → pay → 200

Against `npm run dev` on `localhost:4035` (HTTP) and `2525` (SMTP).

## 1. Free first

```bash
curl -s localhost:4035/health | jq '{smtp, mailboxes, ttlMs}'
```

```jsonc
{ "smtp": { "listening": true, "port": 2525, "domain": "relay.localhost" },
  "mailboxes": 0, "ttlMs": 900000 }
```

If `smtp.listening` is false, don't rent — nothing can deliver to the mailbox.

## 2. Ask without paying

```bash
curl -i -s -X POST localhost:4035/mailbox -H 'content-type: application/json' -d '{"label":"demo"}'
```

```http
HTTP/1.1 402 Payment Required
Access-Control-Expose-Headers: PAYMENT-REQUIRED, PAYMENT-RESPONSE
PAYMENT-REQUIRED: eyJ4NDAyVmVyc2lvbiI6Miwi…
```

The `PAYMENT-REQUIRED` header is the base64 of the same object the body carries:

```jsonc
{
  "x402Version": 2,
  "error": "PAYMENT-SIGNATURE header is required",
  "resource": {
    "url": "http://localhost:4035/mailbox",
    "description": "x402-otp-relay: POST /mailbox",
    "mimeType": "application/json",
    "serviceName": "x402-otp-relay"
  },
  "accepts": [
    { "scheme": "exact", "network": "eip155:84532", "amount": "10000",
      "asset": "0x036CbD53842c5426634e7929541eC2318f3dCF7e",
      "payTo": "0x40252CFDF8B20Ed757D61ff157719F33Ec332402",
      "maxTimeoutSeconds": 60,
      "extra": { "name": "USDC", "version": "2" } },
    { "scheme": "exact", "network": "solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1", "amount": "10000",
      "asset": "4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU",
      "payTo": "WwwuGbqHrwF5RG89KhUbmRWEvjnRH9k5kVM5p7T3WwW",
      "maxTimeoutSeconds": 60,
      "extra": { "feePayer": "<the facilitator's fee payer>" } }
  ],
  "extensions": { "bazaar": { "info": { "input": { … }, "output": { … } }, "schema": { … } } }
}
```

Networks are CAIP-2 ids: `eip155:84532` is Base Sepolia and
`solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1` is Solana Devnet (the defaults). With
`NETWORK=base` they are `eip155:8453` and `solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`.
`amount` is in USDC atomic units (6 decimals): `10000` = $0.01.

## 3. Rent a mailbox ($0.01)

Produce the header with an x402 v2 client (`npm run client`, or see [`agent-client.ts`](./agent-client.ts)). It is the base64 `PaymentPayload` `{ "x402Version": 2, "resource": { … }, "accepted": { <the accepts entry you picked> }, "payload": { … } }`:

```bash
curl -s -X POST localhost:4035/mailbox \
  -H 'content-type: application/json' -H "PAYMENT-SIGNATURE: $X_PAYMENT" \
  -d '{"label":"demo","ttlSeconds":600}' | jq .mailbox.payload
```

```jsonc
{
  "relayAddress": "otp-9dc876f944af47e6978c@relay.localhost",
  "mailboxToken": "cSrQEfBpVBX1nH2k…",
  "expiry": "2026-08-07T16:10:00.000Z",
  "createdAt": "2026-08-07T16:00:00.000Z",
  "label": "demo",
  "pollUrl": "/codes/cSrQEfBpVBX1nH2k…"
}
```

```bash
ADDR=otp-9dc876f944af47e6978c@relay.localhost
TOKEN=cSrQEfBpVBX1nH2k…
```

**`ADDR` is public. `TOKEN` is not.** The address is `otp-<sha256(token)[0:20]>@<domain>` — knowing it gets you nowhere.

The 200 also carries `PAYMENT-RESPONSE`, the settlement receipt:

```bash
echo '<PAYMENT-RESPONSE value>' | base64 -d | jq
# { "success": true, "transaction": "0x…", "network": "eip155:84532", "payer": "0x…" }
```

The payment settles only because the route answered 200. Each paid request needs a
fresh `PAYMENT-SIGNATURE`: a payment is settled once.

## 4. Deliver an email

Real SMTP, by hand:

```bash
printf 'EHLO test.local\r\nMAIL FROM:<noreply@bank.example>\r\nRCPT TO:<%s>\r\nDATA\r\nFrom: Bank Example <noreply@bank.example>\r\nSubject: 481920 is your verification code\r\n\r\nHi,\r\n\r\nYour verification code is 481920.\r\n\r\nIt expires in 10 minutes.\r\nOrder 88123491 - Total $1234.56 - Support +1 415 555 0132\r\n\r\n(c) 2026 Bank Example, Suite 400\r\n.\r\nQUIT\r\n' "$ADDR" | nc localhost 2525
```

```
220 host ESMTP x402-otp-relay
250-host Nice to meet you
250 Accepted
250 Accepted
354 End data with <CR><LF>.<CR><LF>
250 OK: message queued
```

An unknown recipient:

```bash
printf 'EHLO t\r\nMAIL FROM:<a@b.c>\r\nRCPT TO:<otp-nope@relay.localhost>\r\nQUIT\r\n' | nc localhost 2525 | grep 550
# 550 5.1.1 No such mailbox
```

## 5. Poll for FREE

```bash
curl -s localhost:4035/messages/$TOKEN | jq
```

```jsonc
{
  "messageCount": 1,
  "messages": [
    { "id": "msg_a1b2c3d4", "receivedAt": "2026-08-07T16:00:04.210Z",
      "from": "noreply@bank.example",
      "subject": "481920 is your verification code", "codesFound": 1 }
  ],
  "hint": "GET /codes/:token ($0.002) returns the extracted codes themselves."
}
```

Loop this, not `/codes`:

```bash
until [ "$(curl -s localhost:4035/messages/$TOKEN | jq .messageCount)" -gt 0 ]; do sleep 1; done
```

## 6. Pay once for the code ($0.002)

```bash
curl -s localhost:4035/codes/$TOKEN -H "PAYMENT-SIGNATURE: $X_PAYMENT" | jq '.result.payload | {codes, best, links, waitedMs}'
```

```jsonc
{
  "codes": [
    { "code": "481920", "kind": "numeric", "confidence": 0.95,
      "method": "labelled", "source": "subject",
      "context": "481920 is your verification code" }
  ],
  "best": { "code": "481920", "confidence": 0.95, "method": "labelled", "…": "…" },
  "links": [],
  "waitedMs": 4210
}
```

Just the code:

```bash
curl -s localhost:4035/codes/$TOKEN -H "PAYMENT-SIGNATURE: $X_PAYMENT" | jq -r '.result.payload.best.code'
# 481920
```

What did **not** come back, from the same email: `88123491` (order id), `1234.56` (price), `4155550132` (phone), `2026` (copyright year), `400` (suite number).

## 7. Clean up

```bash
curl -s -X DELETE localhost:4035/mailbox/$TOKEN
# { "released": true, "mailboxToken": "cSrQEfBpVBX1nH2k…" }
```

Total: **$0.012**.

## 8. Verify a record

```bash
curl -s -X POST localhost:4035/verify -H 'content-type: application/json' \
  -d "$(curl -s localhost:4035/codes/$TOKEN -H "PAYMENT-SIGNATURE: $X_PAYMENT" | jq -c .result)"
# { "valid": true }
```

## 9. Errors you'll actually hit

```bash
# Expired or unknown token — note this is 404, not an empty result, and it is not charged
curl -s localhost:4035/codes/nonsense -H "PAYMENT-SIGNATURE: $X_PAYMENT" | jq
# { "error": "MAILBOX_NOT_FOUND", "hint": "Unknown or expired mailboxToken. Mailboxes expire; rent a new one." }

# Mail hasn't landed yet — 200 with an empty list, and you paid for it
# { "codes": [], "best": null, "messageCount": 0, "waitedMs": 1200 }

# Garbage payment header  → 402 "invalid PAYMENT-SIGNATURE header: …"
# x402 v1 X-PAYMENT header → 402 "x402 v1 X-PAYMENT header is not accepted: …"
# Wrong network signed    → 402 "unsupported rail: …"
# Settlement failed       → 402 with the facilitator's reason, no content   (not charged)
# Facilitator down        → 502 { "error": "facilitator_unreachable" }   (not charged)
```
