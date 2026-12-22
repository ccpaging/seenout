# seenout

[![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)](https://go.dev)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://hub.docker.com)
[![License: MIT](https://img.shields.io/badge/license-BSD-green)](LICENSE)

**chat-only IMAP/SMTP. Read = deleted. Local users only. No MX, no AI PRs.**

An IMAP server that takes "mark as read" literally.

Go · Docker · Nginx TLS · tunnel-friendly (cloud forwards, LAN computes)  
Storage: `memory` or `disk`. **Read → gone. Unread → 24–48h.** 5 env vars, that's all.

> ⚠️ Hand-written patches only. At this size an AI writes it "easily" — and grows the scope anyway.

```bash
docker run -d -p 25:25 -p 143:143 \
  -e SEENOUT_STORAGE=memory -e SEENOUT_DOMAIN=chat.local \
  ghcr.io/<you>/seenout:latest
```

<details>
<summary><b>What it is</b></summary>

Not a mail server. A minimal IMAP/SMTP backend for Delta Chat-style clients. Local accounts only — no MX lookup, no relay, no federation. Run the binary on your LAN; put frp / cloudflared / ngrok on a cloud box to forward 993/465 inward. The cloud node stores nothing.

**Lifecycle**
- `\Seen` set by the client → unlink immediately
- Unread kept 24–48h (default 36h), swept on boot + interval
- Only `INBOX` exists; read-once semantics, no extra flag state

**Env vars**

| Var | Default | Meaning |
|---|---|---|
| `SEENOUT_STORAGE` | `memory` | `memory` \| `disk` |
| `SEENOUT_DATA` | `/data` | disk dir |
| `SEENOUT_UNREAD_TTL` | `36h` | clamped 24h–48h, reject on boot if invalid |
| `SEENOUT_DOMAIN` | `localhost` | local account suffix |
| `SEENOUT_LOG_LEVEL` | `info` | debug / info / warn |

**Nginx (TLS termination)**
```nginx
stream {
    server { listen 993 ssl; ssl_certificate a.pem; ssl_certificate_key a.key; proxy_pass 127.0.0.1:143; }
    server { listen 465 ssl; ssl_certificate a.pem; ssl_certificate_key a.key; proxy_pass 127.0.0.1:25;  }
}
```

**Account API** (LAN / tunnel only)
```
POST /internal/account   {"user":"alice","pass":"..."}
```

**Local dev**
```bash
go test ./...
SEENOUT_STORAGE=memory go run ./cmd/seenout
```

- No DB, no Redis, no admin UI, no custom folders
- DKIM / SPF / DMARC / cert renewal: deliberately absent (Nginx owns TLS)
- AI-generated code will not be merged

BSD2. Hand-written patches only.

</details>