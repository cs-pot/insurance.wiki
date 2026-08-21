# Admin Logout \- Technical Design

### **Technical Design Document**

**Feature:** User Logout **Story:** SCRUM-17 (Subtask: SCRUM-45) **Author:** OlaoluwaOlive **Date:** July 1, 2026

---

*Updated July \[8th 2026\]: Design revised based on Alexander Novash's feedback. Changed endpoint to /api/logout, updated return status to 204, and confirmed Postgres blacklist approach.*

#### **1. Objective**

Implement a secure logout endpoint for InsuraHub that immediately invalidates the current access token so it can't be reused after logout, even before its natural expiry.

> **Resolved: ** Previous auth conflict is settled — see §6. Auth is`spring-boot-starter-oauth2-resource-server` (already on `main`), no custom JWT handling, and immediate revocation is a hard requirement, not optional. Design below reflects that.

---

#### **2. Current Architecture**

- Auth uses `spring-boot-starter-oauth2-resource-server`, already merged to `main` (confirmed by Alexander Novash — SCRUM-21 has moved off the Auth0 beta starter).
- Access tokens are validated by signature against the resource server config; **backend never stores or issues refresh tokens** — refresh is entirely client-side (handled by the UI), per Alexander's confirmation.
- Endpoint is **not** admin-specific — logout applies to any authenticated user regardless of role, so the route should not be scoped under `/admin`.
- **To confirm before starting:**
    1. Will SCRUM-21 land as-is (Auth0 beta starter), or move to `oauth2-resource-server`? This affects where a revocation check would be added.
    2. Are refresh tokens managed entirely client-side via Auth0's SDK, or does our backend ever see/store one?

---

#### **3. Approach**

**Token blacklist is required**, not optional — confirmed by Alexander: *"If a token is still valid after logout... then what's the point in logging out at all?"* Access token lifetime is configured at 5–15 minutes, but that window is still too long to treat as "good enough" on its own.

- On logout, add the token's `jti` (JWT ID) to a blacklist with a TTL equal to its remaining lifetime.
- **Storage: Postgres database.** We will create a `revoked_tokens` table to store the `jti` and `expires_at` timestamp. Since token lifetimes are short (5–15 minutes), table growth is minimal, and a scheduled task can periodically purge expired rows. *(Note: if Redis is already available in our sandbox infrastructure, it would be a great alternative due to native self-expiring keys, but Postgres is the default assumption here to avoid introducing new infrastructure.)*
    - **Tradeoff to note:** the blacklist check runs on *every* authenticated request, not just at logout — so a DB-backed blacklist adds a query to the hot path of the entire API, not a one-off cost at logout time. Acceptable at current scale; worth revisiting with an in-memory/Redis cache layer if request volume or latency becomes a concern later.
- Blacklist check added as a step in the resource-server's token validation chain (e.g., a custom `JwtAuthenticationConverter` or a filter placed after Spring Security's own validation) — exact hook point to confirm once implementation starts.
- No `RefreshTokenService` needed — confirmed there's nothing server-side to revoke; refresh is client-only.
- `/v2/logout` (Auth0 SSO session termination) is **out of scope for this subtask** — confirmed frontend-only concern.

---

#### **4. API Contract**

`POST /api/logout (not /api/admin/logout — applies to any authenticated user, per Alexander's comment)`

`Request:`

`http`

```
POST /api/logout
Authorization: Bearer <access_token>
```

`Success: 204 No Content (changed from 200 — confirmed a response body on logout is unnecessary)`

`Invalid/expired token (401):`

`json`

```
{ "success": false, "message": "Token invalid or already expired" }
```

`Calling this twice, or with an already-expired token, should return the 401 gracefully — not a server error.`

---

#### **5. Implementation Details** *(pending confirmation of §2/§3)*

- **Database (Liquibase)** — Add a changeset creating a `revoked_tokens` table with columns `jti` (String, PK) and `expires_at` (Timestamp).
- `TokenBlacklistService` — `blacklistToken(String jti, Instant expiresAt)` / `isBlacklisted(String jti)`, backed by the Postgres table, storing only the `jti` (never the raw token).
- **Validation chain update** — Add the blacklist check so a blacklisted `jti` is rejected even if the token's signature and expiry are otherwise valid. Needs a look at how `oauth2-resource-server`'s validator/filter chain is structured in the current `main` to find the right hook.
- `LogoutController` — assuming a class-level `@RequestMapping("/api")` (matching the existing `ApiController` pattern), use `@PostMapping("/logout")` (not `@PostMapping("/api/logout")`, to avoid a doubled `/api/api/logout`). Extracts `jti` + remaining TTL from the validated token, calls `blacklistToken(...)`, and returns `ResponseEntity.noContent().build()`.

---

#### **6. Decisions (previously Open Questions — now resolved)**

| Question | Resolution |
| --- | --- |
| Does "JWT" in SCRUM-17 mean custom JWT or token-based auth generally? | Token-based auth generally — Auth0/OAuth2 tokens satisfy it, no custom JWT needed |
| Is SCRUM-21 confirmed, or could it revert to custom JWT? | Confirmed, no reason to revert |
| Which library — Auth0 beta starter or `oauth2-resource-server`? | `oauth2-resource-server` — already on `main` |
| Does backend store/see refresh tokens? | No — refresh is entirely client-side |
| Does logout need to trigger Auth0 `/v2/logout`? | No — frontend-only concern, out of scope here |
| Is immediate revocation a hard requirement? | **Yes** — short expiry alone is not sufficient |
| Expected access token lifetime? | 5–15 minutes |

---

#### **7. Testing Plan**

- Login → logout → call a protected endpoint with the same token → expect **immediate** 401 (blacklist must reject it before natural expiry).
- Call `/api/logout` twice → second call returns 401 gracefully, no server error.
- Blacklist entries in the database expire/no longer match active tokens after the token's own natural expiry — confirm no unbounded growth.
- Non-admin authenticated user can call `/api/logout` successfully (endpoint isn't role-restricted).
