<div align="center">

<img src="public/brand/mark.png" alt="" width="72" />

# Rockncine

**Watch together, at the same instant.**

Paste a video link, share the room code, and everyone's player stays in sync — with live chat,
presence and screen broadcast alongside.

[**rockncine.vercel.app**](https://rockncine.vercel.app)

[![CI](https://github.com/luqastw/rockncine/actions/workflows/ci.yml/badge.svg)](https://github.com/luqastw/rockncine/actions/workflows/ci.yml)
![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs)
![React 19](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white)
[![MIT](https://img.shields.io/badge/license-MIT-d9a441)](LICENSE)

<img src="docs/screenshots/room.webp" alt="A room with the synchronized player on the left and the live chat on the right" width="100%" />

</div>

## Preview

| Landing | Sign in |
|---|---|
| <img src="docs/screenshots/landing.webp" alt="Landing page with the headline and a preview of a room" /> | <img src="docs/screenshots/login.webp" alt="Sign-in page with the fairy and the email and password form" /> |

<img src="docs/screenshots/rooms.webp" alt="Room list with join-by-code, room creation and a card per room" width="100%" />

The interface is in Brazilian Portuguese. The visual identity is a forest at dusk — moss and pine,
gold titles set in Fraunces, chamfered panels, a low mist and a fairy light — inspired by the woods
of *Ocarina of Time*. This is a personal project, not affiliated with or endorsed by Nintendo.

## Features

### Rooms

- Short 8-character invite codes with no `0/O`, `1/I/L` or `U`, easy to read aloud. The code stays
  masked in the room header until you copy it
- Your room list is ordered by activity, shows what each room is playing and paginates
- The last loaded video is remembered, so a room reopens where it was

### Playback

- Play, pause and seek reach every participant in real time through Liveblocks. Each event carries
  the sender's timestamp, validated on arrival and used for last-write-wins ordering and clock-skew
  estimation, so a machine with a wrong clock still converges
- One overlay bar over every synced source, with keyboard shortcuts: `Space`/`K` play and pause,
  `←`/`→` seek 5 s, `M` mute, `F` fullscreen
- Fullscreen can keep the chat open beside the video
- Captions are off by default, with a toggle where the source supports it
- Economy mode cuts motion for weaker devices and is suggested when one is detected

| Source | Sync |
|---|---|
| YouTube | Full, via the player SDK |
| Vimeo | Full, via the player SDK |
| Direct media (`.mp4`, `.webm`, `.m3u8`) | Full, HLS through `hls.js` |
| Google Drive preview and any other embeddable page | Load only — the source exposes no control API |

### Screen broadcast

For what a link cannot carry, a member can share a screen or tab with the whole room through LiveKit:
720p at up to 60 fps, with audio published in music quality and voice filters off. Late joiners pick
up the ongoing broadcast, and a broadcaster that disappears expires on its own. Without LiveKit
credentials the room simply stays in player mode.

### Chat and presence

- Ephemeral and capped at 30 items — nothing is written to the database
- Grouped messages, day and unread dividers, typing indicator and join/leave notices
- Emoji picker with categories, search and recents
- Messages typed while offline are queued and flushed in order on reconnect; the feed is ordered by
  timestamp
- Multi-line composer (`Enter` sends, `Shift+Enter` breaks the line) with a visible 500-character
  limit
- Every broadcast payload is validated at the boundary: a malformed message is dropped, not rendered

### Accounts

Email and password only. Upload a profile picture (PNG, JPEG or WebP up to 2 MB), re-encoded to a
256 px WebP and shown in chat and presence.

## Stack

| Layer | Tool |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4 |
| Database | PostgreSQL with Prisma |
| Auth | NextAuth (Credentials, JWT sessions) |
| Real-time | Liveblocks (storage, broadcast events, presence) |
| Screen broadcast | LiveKit |
| Players | YouTube IFrame API, `@vimeo/player`, `hls.js` |
| Images | sharp |
| Tests | Vitest 4, Testing Library |
| CI / hosting | GitHub Actions, Vercel, Neon |

## Running locally

You need Node.js 22, PostgreSQL and a [Liveblocks](https://liveblocks.io) project (the free tier
works). [LiveKit Cloud](https://cloud.livekit.io) is optional.

```bash
git clone https://github.com/luqastw/rockncine.git
cd rockncine
npm install

docker run --name rockncine-db -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres:16-alpine

cp .env.example .env
npx prisma migrate deploy
npm run dev
```

The app runs at `http://localhost:3000`.

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | yes | PostgreSQL connection string |
| `NEXTAUTH_SECRET` | yes | Random secret, e.g. `openssl rand -base64 32` |
| `NEXTAUTH_URL` | yes | `http://localhost:3000` in development |
| `LIVEBLOCKS_SECRET_KEY` | yes | Server-side only |
| `LIVEKIT_URL` | no | LiveKit project URL (`wss://…`) |
| `LIVEKIT_API_KEY` | no | Server-side only |
| `LIVEKIT_API_SECRET` | no | Server-side only |
| `RATE_LIMIT_STORE` | no | `postgres` (default) or `memory` for development |

## Quality gate

```bash
npm run gate
```

The single entry point, also run by CI on every push and pull request:
`next typegen` → `tsc --noEmit` → `eslint` → `vitest run` → `next build`. Type generation comes
first because `tsc` depends on generated files that are gitignored. The script also normalizes
`NODE_ENV`, which otherwise breaks the install, the tests or the build depending on its value.

## Architecture notes

**Data model.** `User`, `ProfileImage`, `Room` (invite code, owner, last video), `RoomMember` and
`RateLimit`. There is no `Message` model.

**Render isolation.** The playhead and the chat feed live in stores outside React
(`hooks/usePlaybackClock.ts`, `lib/chat-feed.ts`). A playback tick re-renders only the controls, and
an incoming message re-renders only the log.

**Bundle.** Player SDKs load on demand through `import()`. When introduced, this took the initial
JavaScript of `/rooms/[code]` from 278 KB to 108 KB gzip.

**Security.** `next.config.ts` sets `X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options`,
`Permissions-Policy` and HSTS in production. Room writes check the request origin; registration, room
creation, video loading and avatar upload are rate limited. There is no CSP: rooms embed arbitrary
third-party iframes by design, so embed URLs are protocol-checked at render time.

Feature specs live in [`docs/specs`](docs/specs).

## License

[MIT](LICENSE)

<sub>Screenshots use *Big Buck Bunny*, © Blender Foundation, CC BY 3.0.</sub>
