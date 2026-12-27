# WHOMI: Eyes inside your home for AI assistants (MCP)

WHOMI gives AI assistants eyes inside your home: where your passport is, how many coats you have and which wardrobe they hang in, and which household supplies are about to run out. It is a personal data vault for the offline part of life — wardrobe, belongings, storage slots, floor plan, and supplies — exposed to AI assistants through a remote MCP server and a REST/OpenAPI interface.

- Website: <https://imwhomi.com>
- No-login sample home: <https://imwhomi.com/?demo=1>
- Setup guide (docs): <https://imwhomi.com/docs>
- API description (OpenAPI 1.0): <https://imwhomi.com/openapi.json>
- Remote MCP server: `https://imwhomi.com/mcp`
- Privacy: <https://imwhomi.com/privacy> · Terms: <https://imwhomi.com/terms>

## Why WHOMI

AI assistants are great at online errands — booking, searching, writing, scheduling. They cannot tell you that your passport is in drawer 2-1 of the study cabinet, or that your dish soap has about five days left. WHOMI is the missing offline half: a structured record of your home that any assistant you connect can read (within the categories you grant) and propose changes to (which you approve inside WHOMI).

## Try it without an account

Open <https://imwhomi.com/?demo=1> — a fictional sample home that is stored separately from real user records. Example questions from the setup guide:

- `샘플 집에서 코트 어디 있어?` — Where is my coat in the sample home?
- `샘플 집에서 여권 어디 있어?` — Where is my passport?
- `샘플 집에서 이번 주에 장 봐야 할 거 뭐야?` — What do I need to shop for this week?

In the sample home used for today's screenshots: 12 coats (9 in bedroom 1, 3 in bedroom 2), a passport in slot 2-1 of the study cabinet (alpha room), and three supplies at 7 days or less (toilet paper 3 days, dish soap 5 days, wet wipes 6 days). These are sample records, not a real household.

## What WHOMI keeps

- **Wardrobe** — clothes with photos or built-in default images, organized by home › storage › slot (for example bedroom 1 › built-in closet › 3-2). Enter clothes from a default list or upload several photos; a storage location can be assigned later.
- **Belongings & storage** — items with cabinet/drawer slot photos and item lists.
- **Home floor plan** — rooms, storage units, and a saved illustrative home image.
- **Supplies & shopping** — a supply map with estimated remaining days, a shopping list, and a purchase confirmation that updates the estimate.
- **Personal context** — personality (MBTI or SERIN results), relationships, body measurements, preferences — only what you choose to record and share.
- **AI memory notes** — assistants can propose memory notes (preference, lesson, decision, progress); nothing is saved until you approve it.

## Connect an AI assistant

### Remote MCP (OAuth 2.0)

For assistants that support remote MCP servers:

1. Open your assistant's connector settings and add the server URL: `https://imwhomi.com/mcp`
2. Sign in to WHOMI and choose the categories to share.
3. The assistant can now read the categories you allowed. Proposed changes are waiting for your review in WHOMI.

OAuth 2.0 discovery metadata:

- Protected resource: <https://imwhomi.com/.well-known/oauth-protected-resource>
- Authorization server: <https://imwhomi.com/.well-known/oauth-authorization-server>
- Endpoints: `/authorize`, `/token`, `/register`, `/revoke` (authorization code + refresh token, PKCE `S256`, dynamic client registration; scopes: `vault`, `offline_access`)

Assistants with custom connector support (for example Meta Muse, when supported) can use the same server URL. Exact connection steps differ by assistant.

### REST / OpenAPI with a scoped API key

Assistants that support custom API connections can use the OpenAPI description at <https://imwhomi.com/openapi.json>.

Create a key in WHOMI under AI 연결 → 연결 관리 및 다른 방법 → 고급 · API 연결 키, choosing only the permissions you want. Send requests with `Authorization: Bearer <key>`. Manual API keys are short-lived (24 hours). Never paste a key into a regular chat — enter it only in the assistant's secure connection settings.

### API surface (OpenAPI v1.0)

| Endpoint | Purpose |
| --- | --- |
| `GET /api/setup-guide` | First-run guide and example questions |
| `GET /api/sample-house` · `POST /api/sample-house/action` | The fictional sample home (never personal records) |
| `POST /api/context` | Approved context for the assistant (summary mode first) |
| `GET /api/supplies` | Permitted supplies and shopping list |
| `GET /api/records` | Records allowed by the owner |
| `POST /api/photo` · `POST /api/cabinet-image` · `POST /api/home-image` | Authorized photos and images |
| `POST /api/item-proposals` · `/api/supply-proposals` · `/api/profile-proposals` · `/api/proposals` · `/api/memory-proposals` | Proposals awaiting owner review |

## Access control & privacy

- Access requires authorization. MCP connections do not expose health, asset or debt categories; existing records in those categories remain inside WHOMI.
- Photos are returned only if that photo's sharing permission allows it.
- Every change proposed by an assistant is a proposal the owner reviews and approves in WHOMI.
- Google is used for sign-in; Railway hosts the service; external AI image features may send the selected images and request to OpenAI after notice (see the privacy policy).
- You can revoke an assistant's access under AI connections, and delete your account under 기록 관리 → 계정과 데이터 삭제.

## Status

WHOMI is actively being built. Interfaces and capabilities may change.

Questions: 김인호 (Kim Inho) · <inhokim3977@gmail.com>
