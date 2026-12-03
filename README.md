# Behind the login
*Essential notes by Renato Lins*

![Repository Banner](./banner/repo_banner.png)

A login form looks like the simplest screen of an application: two fields and a button. Behind that button sits one of the most security-critical systems you will ever build or integrate: password storage, sessions, tokens, email delivery, rate limiting, password recovery, multi-factor authentication, third-party identity providers, and the rules that decide what each person is allowed to do once they are in. When it works, nobody notices. When it fails, the headline is a data breach.

This tutorial walks through all of it, piece by piece: what each part is, why it exists, how it fails in the real world, and how to build it properly. It is written for developers who can already build a web application and want to understand what a __professional and modern__ login really involves, including the workflow everyone eventually needs: __"Forgot password?"__

__Which language?__ The concepts, flows and rules in this tutorial are __language-agnostic__. Hashing a password with a slow algorithm, storing only the hash of a reset token, rotating refresh tokens, or checking permissions on the server are the same ideas in Python, Java, C#, Go, PHP, Ruby or Rust. For the examples, the __back end__ is written in __Node.js__ (Express) and the __front end__ in __React__, and every section that has code ends with an "In any language" note that restates the portable rule. Section 1 also has a table mapping each Node tool to its equivalents in other ecosystems.

*Key moments in the history of logging in:*

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["1961: First computer passwords at MIT"] --> B["1994: Cookies are invented at Netscape"]
    B --> C["2012: OAuth 2.0 is published"]
    C --> D["2015: The JWT standard, and Argon2 wins its competition"]
    D --> E["2019: WebAuthn becomes a W3C standard"]
    E --> F["2022: Passkeys backed by Apple, Google and Microsoft"]
    F --> G["2025: NIST favors length over complexity"]
```

## Table of Contents

**Table of Contents**


**Part 1: Foundations**

- [1. Considerations: What is "behind" a login?](#1-considerations-what-is-behind-a-login)
- [2. Authentication, authorization and identity](#2-authentication-authorization-and-identity)
- [3. Why sessions exist: HTTP is stateless](#3-why-sessions-exist-http-is-stateless)
- [4. Anatomy of a modern login system](#4-anatomy-of-a-modern-login-system)
- [5. Threats: what you are defending against](#5-threats-what-you-are-defending-against)
- [6. Cryptography essentials: hashing, signing, encryption, randomness](#6-cryptography-essentials-hashing-signing-encryption-randomness)

**Part 2: Credentials**

- [7. Designing the database for authentication](#7-designing-the-database-for-authentication)
- [8. Sign-up (registration)](#8-sign-up-registration)
- [9. Password storage: hashing done right](#9-password-storage-hashing-done-right)
- [10. Password policy and breached-password checks](#10-password-policy-and-breached-password-checks)
- [11. Secure random tokens: the building block for everything sent by email](#11-secure-random-tokens-the-building-block-for-everything-sent-by-email)
- [12. Email verification](#12-email-verification)
- [13. Login (sign-in) step by step](#13-login-sign-in-step-by-step)
- [14. The login form in React: UX and accessibility](#14-the-login-form-in-react-ux-and-accessibility)

**Part 3: Sessions and tokens**

- [15. Server-side sessions](#15-server-side-sessions)
- [16. Cookies in depth](#16-cookies-in-depth)
- [17. Session lifetime, rotation and fixation](#17-session-lifetime-rotation-and-fixation)
- [18. Stateless tokens: JWT anatomy](#18-stateless-tokens-jwt-anatomy)
- [19. Verifying JWTs correctly (and the classic mistakes)](#19-verifying-jwts-correctly-and-the-classic-mistakes)
- [20. Sessions vs JWT: choosing](#20-sessions-vs-jwt-choosing)
- [21. Access and refresh tokens, with rotation](#21-access-and-refresh-tokens-with-rotation)
- [22. Where the browser keeps credentials](#22-where-the-browser-keeps-credentials)
- [23. Logout, revocation and "sign out everywhere"](#23-logout-revocation-and-sign-out-everywhere)

**Part 4: Password recovery (the "Forgot password?" workflow)**

- [24. The forgot-password workflow: the big picture](#24-the-forgot-password-workflow-the-big-picture)
- [25. Step 1: requesting the reset](#25-step-1-requesting-the-reset)
- [26. Step 2: the reset token and the email](#26-step-2-the-reset-token-and-the-email)
- [27. Step 3: the reset page and setting the new password](#27-step-3-the-reset-page-and-setting-the-new-password)
- [28. Step 4: after the reset](#28-step-4-after-the-reset)
- [29. Sending emails reliably](#29-sending-emails-reliably)
- [30. Attacks on password recovery](#30-attacks-on-password-recovery)
- [31. Change password, change email and other recovery paths](#31-change-password-change-email-and-other-recovery-paths)

**Part 5: Defending the front door**

- [32. Rate limiting, brute force and credential stuffing](#32-rate-limiting-brute-force-and-credential-stuffing)
- [33. CSRF: cross-site request forgery](#33-csrf-cross-site-request-forgery)
- [34. XSS, Content Security Policy and security headers](#34-xss-content-security-policy-and-security-headers)
- [35. CORS and credentials](#35-cors-and-credentials)
- [36. Safe redirects after login (open redirect)](#36-safe-redirects-after-login-open-redirect)

**Part 6: Beyond the password**

- [37. Multi-factor authentication: the factors](#37-multi-factor-authentication-the-factors)
- [38. Authenticator-app codes (TOTP)](#38-authenticator-app-codes-totp)
- [39. Passkeys (WebAuthn)](#39-passkeys-webauthn)
- [40. Magic links and one-time codes](#40-magic-links-and-one-time-codes)
- [41. "Sign in with Google": OAuth 2.0 and OpenID Connect](#41-sign-in-with-google-oauth-20-and-openid-connect)
- [42. Linking accounts without creating a backdoor](#42-linking-accounts-without-creating-a-backdoor)
- [43. Single sign-on (SSO) for companies](#43-single-sign-on-sso-for-companies)
- [44. Step-up authentication and sensitive actions](#44-step-up-authentication-and-sensitive-actions)

**Part 7: Authorization**

- [45. Authorization models: roles, attributes and relationships](#45-authorization-models-roles-attributes-and-relationships)
- [46. Implementing RBAC and ownership rules in Node](#46-implementing-rbac-and-ownership-rules-in-node)
- [47. Broken access control: IDOR and its relatives](#47-broken-access-control-idor-and-its-relatives)
- [48. Multi-tenancy and row-level security](#48-multi-tenancy-and-row-level-security)
- [49. API keys and machine-to-machine access](#49-api-keys-and-machine-to-machine-access)

**Part 8: The front-end side**

- [50. Knowing who is signed in: AuthProvider and useAuth](#50-knowing-who-is-signed-in-authprovider-and-useauth)
- [51. Protecting routes in the browser](#51-protecting-routes-in-the-browser)
- [52. A fetch wrapper that handles authentication](#52-a-fetch-wrapper-that-handles-authentication)
- [53. Authorization in the UI: show what people can do, but never rely on it](#53-authorization-in-the-ui-show-what-people-can-do-but-never-rely-on-it)

**Part 9: Operations**

- [54. Audit logs, monitoring and security notifications](#54-audit-logs-monitoring-and-security-notifications)
- [55. Secrets, keys and configuration](#55-secrets-keys-and-configuration)
- [56. Account lifecycle, privacy and data rights](#56-account-lifecycle-privacy-and-data-rights)
- [57. Testing authentication](#57-testing-authentication)
- [58. Build it or buy it?](#58-build-it-or-buy-it)
- [59. Production checklist and common mistakes](#59-production-checklist-and-common-mistakes)

**Appendix**

- [Proposed exercises](#proposed-exercises)
- [BONUS: Running the example](#bonus-running-the-example)
- [Glossary](#glossary)
- [Further reading](#further-reading)

---

## Part 1: Foundations

### 1. Considerations: What is "behind" a login?

When someone clicks __Sign in__, a surprising amount of work happens in the next few hundred milliseconds: the request is checked against abuse limits, the account is looked up without revealing whether it exists, a deliberately slow function compares the password, a second factor may be requested, a session or token is created and handed to the browser in a way scripts cannot steal, the event is written to an audit log, and a new device may trigger an email. After that, __every single request__ that follows has to answer two questions again: *who is this?* and *are they allowed to do this?*

A professional login is therefore not one feature. It is a set of cooperating parts:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    SU["1. Sign-up<br/>and email<br/>verification"] --> LG["2. Login<br/>password, MFA,<br/>passkey, social"]
    LG --> SE["3. Session<br/>cookie or token,<br/>refresh, logout"]
    SE --> AZ["4. Authorization<br/>roles, ownership,<br/>tenant isolation"]
    FP["Recovery<br/>forgot password<br/>and email delivery"] -. "restores access to" .-> LG
    PR["Protection<br/>rate limits, CSRF,<br/>XSS, CORS"] -.-> LG
    PR -.-> SE
    OP["Operations<br/>audit log, alerts,<br/>secrets, testing"] -.-> LG
    OP -.-> AZ
```

__How this tutorial is organized:__ it follows the life of an account. Part 1 gives the vocabulary and the threat picture. Part 2 covers creating an account and signing in. Part 3 covers staying signed in (sessions, cookies, JWT, refresh tokens). Part 4 is the complete __forgot-password workflow__. Part 5 hardens the front door. Part 6 goes beyond passwords (MFA, passkeys, magic links, "Sign in with Google", SSO). Part 7 is authorization. Part 8 shows how a front end consumes all of this (React is the example, the ideas apply to any front-end technology). Part 9 covers running it in production. The sections build on each other, but each one is written so you can also read it alone.

__The stack used in the examples:__

| Layer | Used here | Why |
|---|---|---|
| Runtime | Node.js 22 or newer (tested on 24) | Built-in `fetch`, `crypto`, ES modules |
| Web framework | Express 5 | Familiar, async handlers work out of the box |
| Database | PostgreSQL, queried with `pg` | Plain SQL is the same everywhere |
| Password hashing | `argon2` | Argon2id is the recommended algorithm |
| Tokens | `jose` | A careful JWT/JOSE library |
| Front end | React 19 with React Router 7 | The most common SPA stack |

__In any language:__ the Node tools above are only one way to express each idea. Wherever you see a package name, there is an equivalent in your ecosystem:

| Idea | In this tutorial | Equivalents in other stacks |
|---|---|---|
| Password hashing | `argon2` | Python `argon2-cffi`, Java Spring Security `Argon2PasswordEncoder`, Go `golang.org/x/crypto/argon2`, PHP `password_hash()` with `PASSWORD_ARGON2ID`, Ruby `argon2` gem, .NET `PasswordHasher` in ASP.NET Core Identity (PBKDF2) or an Argon2 package |
| Secure random values | `crypto.randomBytes` | Python `secrets`, Java `SecureRandom`, Go `crypto/rand`, PHP `random_bytes()`, C# `RandomNumberGenerator`, Ruby `SecureRandom` |
| Server-side sessions | Cookie plus a `sessions` table | Django sessions, Rails sessions, Laravel sessions, Spring Session, ASP.NET Core cookie authentication |
| JWT | `jose` | PyJWT, jjwt or Nimbus JOSE, golang-jwt, `Microsoft.IdentityModel.JsonWebTokens`, `firebase/php-jwt`, ruby-jwt |
| TOTP codes | Own 30 lines (section 38) | pyotp, `java-otp`, `pquerna/otp`, Otp.NET, `spomky-labs/otphp`, ROTP |
| WebAuthn and passkeys | SimpleWebAuthn | py_webauthn, Yubico `java-webauthn-server`, go-webauthn, Fido2NetLib, `web-auth/webauthn-lib`, webauthn-ruby |
| OpenID Connect client | `jose` plus `fetch` | Authlib, Spring Security OAuth2 Client, `go-oidc`, ASP.NET Core OpenID Connect handler, `league/oauth2-client`, OmniAuth |
| Rate limiting | Own limiter, `express-rate-limit` | Rack::Attack, django-ratelimit, Bucket4j, ASP.NET Core rate-limiting middleware |
| Sending email | Nodemailer | Django mail, Jakarta Mail, MailKit, Symfony Mailer, Action Mailer |

Ps. This is an educational tutorial. The code is deliberately compact so the idea is visible, and it is a faithful picture of the standard techniques, but production code also needs logging, monitoring, configuration management and tests (sections 54 to 59). Section 58 discusses when it is wiser not to build any of this yourself.

---

### 2. Authentication, authorization and identity

Three words are constantly mixed up, so fix them early:

| Word | The question it answers | Example |
|---|---|---|
| __Identity__ | Which account is this? | The row in the `users` table with `id = 7f3a...` |
| __Authentication__ (AuthN) | Are you really who you claim to be? | Email and password, a passkey, a code from an app |
| __Authorization__ (AuthZ) | What are you allowed to do? | Only an `admin` may delete users. Only the owner may edit an invoice |

Think of a hotel. At the front desk you show your passport: that is __authentication__. You receive a key card: that is the __proof__ you carry from now on. The card opens your room and the gym but not other guests' rooms or the staff corridor: that is __authorization__. Nobody at the gym door asks for your passport again, they just read the card. Staff can also deactivate a card before checkout, which is the idea behind __revocation__.

Every request to a protected endpoint passes through the same two gates, in this order:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    REQ(["Incoming request"]) --> Q1{"Authentication:<br/>do we know who this is?"}
    Q1 -- "No valid proof" --> R401["401<br/>Not authenticated"]
    Q1 -- "Yes" --> Q2{"Authorization:<br/>may this person do this?"}
    Q2 -- "No" --> R403["403<br/>Forbidden"]
    Q2 -- "Yes" --> OK(["Run the handler"])
```

Two details worth knowing:

- The HTTP status `401` is named __Unauthorized__ but it really means __unauthenticated__: "I don't know who you are." The status `403 Forbidden` means "I know who you are, and the answer is no."
- Sometimes revealing that a resource exists is itself a leak. For private resources, answering `404 Not Found` instead of `403` to people who may not see them is a common and sensible choice (section 47).

__Other words you will meet__ (a longer list is in the [Glossary](#glossary)):

- __Credential__: the secret or device used to prove identity (password, passkey, authenticator app).
- __Factor__: a category of credential: something you __know__ (password), something you __have__ (phone, security key), something you __are__ (fingerprint). Multi-factor authentication combines at least two different categories (section 37).
- __Session__: the server's memory that a person already authenticated. It can be a row in a table or a signed token.
- __Principal__: the authenticated entity making a request. Usually a user, sometimes a service or an API key.

__In any language:__ authentication and authorization are separate steps with separate failure codes. Keep them separate in code too: one piece answers "who", another answers "may they". Mixing them is the root of many access-control bugs.

---

### 3. Why sessions exist: HTTP is stateless

HTTP has no memory. Every request arrives alone, and the server cannot tell that the request it just received comes from the same person as the one a second ago. Proving who you are once is easy. The hard part is carrying that proof, safely, on __every later request__ without asking for the password each time.

The idea shared by every login system is:

1. The user proves their identity once, with a credential.
2. The server hands back a __token of proof__ (a session id, a JWT, a cookie).
3. The browser automatically attaches that token to later requests.
4. The server checks the token instead of the password.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant S as Server
    B->>S: POST /login with email and password
    Note right of S: Verify<br/>the password
    S-->>B: 200 OK and Set-Cookie with the proof
    Note over B,S: The password is never sent again
    B->>S: GET /projects with the Cookie header
    Note right of S: Check the proof<br/>and find the user
    S-->>B: 200 OK with this user's projects
    B->>S: GET /billing with the Cookie header
    Note right of S: Check the<br/>proof again
    S-->>B: 200 OK with this user's billing
```

The proof is now the most valuable thing in the system: whoever holds it __is__ that user for as long as it works. So every design for that proof (sessions, JWTs, refresh tokens) can be judged with the same four questions, which this tutorial asks again and again:

| Question | Why it matters |
|---|---|
| __Can it be forged?__ | Can someone make a valid one without logging in? |
| __Can a stolen copy be used?__ | If it leaks (XSS, a log file, a lost laptop), what can the thief do? |
| __When does it stop working?__ | Does it expire on its own, and after how long? |
| __Can we cancel it early?__ | Can we log out one device, or all of them, right now? |

__In any language:__ HTTP is stateless in every language and framework. Frameworks such as Django, Rails, Laravel, Spring or ASP.NET hide the mechanism behind a "session" object, but underneath it is always this same loop: credential once, proof afterwards.

---

### 4. Anatomy of a modern login system

Here is the full picture that the rest of the tutorial builds, piece by piece:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    B["Browser<br/>React app"] -- "HTTPS, cookies" --> API["API<br/>Node and Express"]
    API --> DB[("PostgreSQL<br/>users, sessions,<br/>tokens, audit log")]
    API --> RL["Rate limiter<br/>memory or Redis"]
    API --> MAIL["Email provider<br/>SMTP or API"]
    API -. "OpenID Connect" .-> IDP["Identity provider<br/>Google, Microsoft"]
    MAIL -- "link or code" --> INBOX["User's inbox"]
    INBOX -. "user clicks the link" .-> B
```

| Component | Responsibility | Covered in |
|---|---|---|
| __Front end__ (React) | Forms, route guards, calling the API, never deciding security by itself | 14, 50 to 53 |
| __API__ (Node) | Verifies credentials, creates sessions, enforces authorization on every request | 8 to 13, 15 to 23, 46 |
| __Database__ | Users, password hashes, sessions, token hashes, audit log | 7 |
| __Rate limiter__ | Slows down guessing and abuse | 32 |
| __Email provider__ | Verification links, reset links, security alerts | 12, 26, 29 |
| __Identity provider__ | Someone else proves the user's identity ("Sign in with Google", company SSO) | 41 to 43 |
| __Audit log__ | A record of who did what, for investigations and alerts | 54 |

__Three ways to organize it:__

| Approach | What it means | Good for |
|---|---|---|
| __Inside your application__ | The code in this tutorial lives in your own back end | Most products, full control, learning |
| __A separate auth service__ | One service (yours or open source such as Keycloak) issues identities for many apps | Several applications sharing one login |
| __A hosted provider__ | Auth0, Clerk, Firebase Authentication, Supabase Auth, Cognito and similar run it for you | Teams that want to move fast and outsource the risk |

Even if you finally choose a hosted provider, understanding the pieces tells you what to ask of it and what is still your responsibility. Section 58 compares the options.

__In any language:__ this layout does not depend on Node or React. The browser talks to an API over HTTPS, the API owns the user database, and everything else (email, rate limiting, identity providers) are services it calls.

---

### 5. Threats: what you are defending against

Security work gets easier when every defense has a named attacker behind it. These are the attacks a login system faces most often, and where this tutorial defends against each:

| Attack | What the attacker does | Main defenses | Sections |
|---|---|---|---|
| __Credential stuffing__ | Tries email and password pairs leaked from other sites | Rate limiting, breached-password checks, MFA | 10, 32, 37 |
| __Brute force__ | Guesses passwords for one account | Rate limiting, slow hashing, strong policy | 9, 32 |
| __Password database leak__ | Steals your `users` table | Argon2id hashes, hashed tokens, no plaintext anywhere | 9, 11 |
| __Phishing__ | Fakes your login page to harvest credentials | Passkeys, security alerts, user education | 39, 54 |
| __Account enumeration__ | Learns which emails have accounts from different error messages or timing | Identical responses and timing | 8, 13, 25 |
| __Session hijacking__ | Steals the session cookie or token | `HttpOnly`, `Secure`, HTTPS, short lifetimes, rotation | 16, 17, 21 |
| __XSS__ | Runs the attacker's script inside your page | Output escaping, Content Security Policy, `HttpOnly` cookies | 34 |
| __CSRF__ | Makes a logged-in browser send an unwanted request | `SameSite`, `Origin` checks, anti-CSRF tokens | 33 |
| __Session fixation__ | Forces a known session id on the victim | New session id after login | 17 |
| __Reset poisoning and takeover__ | Abuses the forgot-password flow | Random single-use hashed tokens, fixed link host, uniform answers | 24 to 30 |
| __Token forgery__ | Edits a JWT or exploits weak verification | Fixed algorithm, signature and claim checks | 18, 19 |
| __Broken access control__ | Changes an id in the URL to read someone else's data | Server-side ownership and permission checks | 45 to 48 |
| __Open redirect__ | Sends users to a malicious site after login | Allow-list for `returnTo` | 36 |
| __MFA fatigue and SIM swapping__ | Spams push approvals, hijacks phone numbers | Number matching, app or key based factors instead of SMS | 37 |
| __Insider and log leaks__ | Passwords or tokens ending up in logs | Log hygiene, audit trails | 54, 55 |

A simple habit that pays off: for every feature, ask __"what would an attacker do with this?"__ A forgot-password page is a way to reset anyone's password if you build it badly. A "this email is already registered" message is a free directory of your users. A readable error from the database is a map of your schema.

__Two principles__ run through every section:

- __Never trust the client.__ Everything the browser sends (including hidden fields, headers and JWT claims it can read) may be forged. Decisions happen on the server.
- __Defense in depth.__ No single control is perfect, so layers back each other up: `HttpOnly` cookies __and__ a Content Security Policy, rate limiting __and__ slow hashing, an API check __and__ a database constraint.

__In any language:__ the attacks are protocol-level and identical everywhere. Frameworks protect you from some of them by default, but you should know which ones, and verify it.

---

### 6. Cryptography essentials: hashing, signing, encryption, randomness

You do not need to understand the mathematics, but you must know which tool does which job. Using the wrong one (for example encrypting passwords, or hashing with MD5) is among the most common mistakes in the field.

| Tool | What it does | Reversible? | Used for | Node |
|---|---|---|---|---|
| __Hash__ (SHA-256) | A fixed-size fingerprint of any input | No | Fingerprinting tokens, integrity checks | `createHash('sha256')` |
| __Password hash__ (Argon2id) | A deliberately __slow__ and memory-hungry fingerprint | No | Storing passwords | `argon2` package |
| __HMAC__ | A fingerprint made with a secret key | No | Signing, verifying that someone with the key made it | `createHmac('sha256', key)` |
| __Symmetric encryption__ (AES-GCM) | Scrambles data with one key | Yes, with the key | Protecting stored secrets (TOTP seeds) | `createCipheriv('aes-256-gcm')` |
| __Asymmetric signature__ (RS256, ES256) | A private key signs, a public key verifies | No | JWTs verified by many services | `jose` |
| __Encoding__ (base64, hex) | Writes bytes as text | Yes, by anyone | Transport formats, __never__ protection | `toString('base64url')` |
| __CSPRNG__ | Cryptographically secure random bytes | n/a | Session ids, reset tokens, salts | `randomBytes()` |

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    subgraph H["Hash: one way"]
        direction LR
        H1["'hello'"] -- "SHA-256" --> H2["2cf24d...9824"]
        H2 -. "no way back" .-> H1
    end
    subgraph E["Encryption: two ways, needs the key"]
        direction LR
        E1["'hello'"] -- "AES + key" --> E2["a9 3f c1 ..."]
        E2 -- "AES + same key" --> E1
    end
    subgraph D["Encoding: two ways, needs nothing"]
        direction LR
        D1["'hello'"] -- "base64" --> D2["aGVsbG8"]
        D2 -- "decode" --> D1
    end
```

The building blocks in Node, in one place:

```javascript
import { createHash, createHmac, randomBytes, timingSafeEqual } from 'node:crypto';

// Hash: the same input always gives the same fingerprint, and you cannot go back
createHash('sha256').update('hello').digest('hex');
// '2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824'

// HMAC: a fingerprint only someone with the key can produce
createHmac('sha256', 'a-long-random-secret').update('user-42').digest('base64url');

// Random: always use the crypto module for security, never Math.random()
randomBytes(32).toString('base64url'); // 256 bits of randomness, 43 URL-safe characters

// Constant-time comparison: takes the same time whether or not the values match
export function safeEqual(a, b) {
  const bufA = Buffer.from(a);
  const bufB = Buffer.from(b);
  return bufA.length === bufB.length && timingSafeEqual(bufA, bufB);
}
```

__Why `timingSafeEqual`?__ Comparing secrets with `===` stops at the first different character, so a guess that matches more leading characters takes a few nanoseconds longer. With enough measurements an attacker can recover a secret character by character. A constant-time comparison removes the signal. It matters for signatures, HMACs and any secret compared directly. (Compared hashes of random tokens leak nothing useful, but the habit is cheap.)

__Salt, pepper and nonce:__

- A __salt__ is random data stored next to each password hash, so that two users with the same password get different hashes and precomputed tables are useless. Modern password hash functions generate and store it for you inside the hash string.
- A __pepper__ is a secret key kept __outside__ the database (in an environment variable or a key vault) and mixed into every password hash. If only the database leaks, the attacker is missing the pepper.
- A __nonce__ (or IV) is a unique value used once per encryption. Reusing one with AES-GCM breaks its security, so generate a fresh random one every time.

__Rules to remember:__

1. __Never invent your own cryptography.__ Compose the standard pieces (as this tutorial does) and nothing more.
2. __Never use `Math.random()`__, timestamps or counters for anything secret.
3. __Never use MD5 or SHA-1 for security__, and never store passwords with a fast hash such as plain SHA-256 (section 9).
4. __Encoding is not encryption.__ A base64 string, including the first two parts of a JWT, can be read by anyone.

__In any language:__ every mainstream language exposes the same primitives: a secure random generator, SHA-2 hashing, HMAC, AES-GCM, and a constant-time comparison. Use the platform's standard library or a well-reviewed one, and avoid anything that calls itself a "simple encryption helper".

---

## Part 2: Credentials

### 7. Designing the database for authentication

Everything that follows stores something, so start with the tables. This is the complete schema used by the examples in this tutorial. Later sections refer back to it.

```mermaid
erDiagram
    users ||--o{ sessions : "has"
    users ||--o{ auth_tokens : "receives"
    users ||--o{ refresh_tokens : "owns"
    users ||--o{ audit_log : "appears in"
    users {
        uuid id PK
        text email UK
        timestamptz email_verified_at
        text password_hash
        text role
        timestamptz disabled_at
    }
    sessions {
        text id_hash PK
        uuid user_id FK
        timestamptz last_seen_at
        timestamptz expires_at
    }
    auth_tokens {
        text token_hash PK
        uuid user_id FK
        text purpose
        timestamptz expires_at
        timestamptz used_at
    }
    refresh_tokens {
        uuid id PK
        uuid family_id
        text token_hash UK
        timestamptz used_at
        timestamptz revoked_at
    }
    audit_log {
        bigint id PK
        text event
        jsonb metadata
    }
```

The core tables above cover accounts, sessions, tokens and the audit trail. The tables below are added when you introduce a second factor, passkeys or social login:

```mermaid
erDiagram
    users ||--o| mfa_totp : "may enable"
    users ||--o{ recovery_codes : "keeps"
    users ||--o{ passkeys : "registers"
    users ||--o{ oauth_accounts : "links"
    users {
        uuid id PK
        text email UK
    }
    mfa_totp {
        uuid user_id PK
        text secret_enc
        bigint last_step
    }
    recovery_codes {
        uuid id PK
        text code_hash
        timestamptz used_at
    }
    passkeys {
        text id PK
        bytea public_key
        bigint counter
    }
    oauth_accounts {
        text provider PK
        text provider_user_id PK
        uuid user_id FK
    }
```

```sql
-- schema.sql (PostgreSQL)

CREATE TABLE users (
  id                uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  email             text NOT NULL,
  email_verified_at timestamptz,
  password_hash     text,                          -- NULL for passkey-only or social-only accounts
  role              text NOT NULL DEFAULT 'user',  -- simple roles. Section 45 shows richer models
  disabled_at       timestamptz,
  token_version     integer NOT NULL DEFAULT 0,    -- bump it to cut off every JWT of this user (section 23)
  created_at        timestamptz NOT NULL DEFAULT now(),
  updated_at        timestamptz NOT NULL DEFAULT now()
);
-- One account per email, regardless of capitalization
CREATE UNIQUE INDEX users_email_key ON users (lower(email));

-- Server-side sessions (section 15)
CREATE TABLE sessions (
  id_hash      text PRIMARY KEY,                   -- SHA-256 of the id that lives in the cookie
  user_id      uuid NOT NULL REFERENCES users (id) ON DELETE CASCADE,
  created_at   timestamptz NOT NULL DEFAULT now(),
  last_seen_at timestamptz NOT NULL DEFAULT now(),
  expires_at   timestamptz NOT NULL,               -- absolute lifetime
  authenticated_at timestamptz NOT NULL DEFAULT now(), -- when the user last PROVED who they are (section 44)
  amr          text[] NOT NULL DEFAULT '{pwd}',    -- how they proved it: pwd, otp, passkey, email, google...
  ip           text,
  user_agent   text
);
CREATE INDEX sessions_user_id_idx ON sessions (user_id);

-- One-time tokens: email verification, password reset, magic links (section 11)
CREATE TABLE auth_tokens (
  token_hash text PRIMARY KEY,                     -- SHA-256 of the token sent by email
  user_id    uuid NOT NULL REFERENCES users (id) ON DELETE CASCADE,
  purpose    text NOT NULL,                        -- 'verify_email', 'reset_password', 'magic_link'
  expires_at timestamptz NOT NULL,
  used_at    timestamptz,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX auth_tokens_user_purpose_idx ON auth_tokens (user_id, purpose);

-- Refresh tokens with rotation (section 21)
CREATE TABLE refresh_tokens (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  family_id  uuid NOT NULL,                        -- all tokens descended from one login
  user_id    uuid NOT NULL REFERENCES users (id) ON DELETE CASCADE,
  token_hash text NOT NULL UNIQUE,
  expires_at timestamptz NOT NULL,
  used_at    timestamptz,
  revoked_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX refresh_tokens_family_idx ON refresh_tokens (family_id);

-- Authenticator-app second factor and its backup codes (section 38)
CREATE TABLE mfa_totp (
  user_id      uuid PRIMARY KEY REFERENCES users (id) ON DELETE CASCADE,
  secret_enc   text NOT NULL,                      -- encrypted, never stored in plain text
  confirmed_at timestamptz,
  last_step    bigint NOT NULL DEFAULT 0           -- blocks replaying the same code
);
CREATE TABLE recovery_codes (
  id        uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id   uuid NOT NULL REFERENCES users (id) ON DELETE CASCADE,
  code_hash text NOT NULL,
  used_at   timestamptz
);

-- Passkeys (section 39)
CREATE TABLE passkeys (
  id         text PRIMARY KEY,                     -- credential id, base64url
  user_id    uuid NOT NULL REFERENCES users (id) ON DELETE CASCADE,
  public_key bytea NOT NULL,
  counter    bigint NOT NULL DEFAULT 0,
  transports text[],
  name       text NOT NULL DEFAULT 'Passkey',      -- so the user can tell them apart
  created_at timestamptz NOT NULL DEFAULT now(),
  last_used_at timestamptz
);

-- WebAuthn challenges: random, single-use, short-lived (section 39)
CREATE TABLE webauthn_challenges (
  challenge_hash text PRIMARY KEY,
  user_id        uuid REFERENCES users (id) ON DELETE CASCADE,  -- NULL when signing in with no typed username
  purpose        text NOT NULL,                                 -- 'register' or 'login'
  expires_at     timestamptz NOT NULL
);

-- "Sign in with Google" and friends (section 41)
CREATE TABLE oauth_accounts (
  provider         text NOT NULL,
  provider_user_id text NOT NULL,
  user_id          uuid NOT NULL REFERENCES users (id) ON DELETE CASCADE,
  created_at       timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (provider, provider_user_id)
);

-- Who did what (section 54)
CREATE TABLE audit_log (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id    uuid REFERENCES users (id) ON DELETE SET NULL,
  event      text NOT NULL,
  ip         text,
  user_agent text,
  metadata   jsonb NOT NULL DEFAULT '{}',
  created_at timestamptz NOT NULL DEFAULT now()
);
```

The examples reach the database through one tiny module. Any driver works, as long as `query(sql, params)` returns the rows:

```javascript
// server/db.js
import pg from 'pg';

const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });

// Always pass user input as parameters ($1, $2...), never by concatenating it into the SQL
export const query = (text, params = []) => pool.query(text, params);
```

Every query in this tutorial uses __parameters__ (`$1`, `$2`). Building SQL by pasting user input into a string is how SQL injection happens, and a login form is the first place attackers try it.

__Design decisions worth copying:__

- __Case-insensitive unique email.__ `Ana@Example.com` and `ana@example.com` must be the same account, and the database (not just your code) must enforce it, because two simultaneous sign-ups can slip past an application-level check.
- __Hashes, not secrets, for anything that acts like a password.__ Session ids and one-time tokens are stored as their SHA-256, so someone who reads the table (a backup, a SQL injection, a curious employee) cannot use them.
- __`password_hash` can be `NULL`.__ Accounts created with a passkey or "Sign in with Google" have no password. Do not store an empty string or a fake hash.
- __Never store:__ plaintext passwords, passwords encrypted with a key you hold (they are recoverable), answers to "security questions", or full tokens.
- __`ON DELETE CASCADE`__ on credentials, so deleting an account (section 56) leaves no orphaned secrets behind.
- __Timestamps instead of booleans__ (`email_verified_at`, `disabled_at`, `used_at`). They answer __when__, they cost nothing, and they are useful in investigations.
- __`timestamptz`__ everywhere, so time zones never make a token live longer or shorter than intended.

Ps. Some teams move credentials into their own `credentials` table (one row per password, passkey or social link) so a user can have several of each. The simple layout above is easier to learn and is enough for most applications.

__In any language:__ this is plain SQL. Any relational database works (MySQL and SQL Server need small syntax changes, such as a different unique-index syntax for case-insensitive emails). Frameworks like Django, Rails, Laravel or ASP.NET Identity generate an equivalent schema for you. Read it once so you know what is in there.

---

### 8. Sign-up (registration)

Creating an account looks trivial, but each step has a trap:

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant A as API
    participant D as Database
    participant M as Email
    B->>A: POST /signup with email and password
    Note right of A: Validate, check<br/>breaches, hash<br/>the password
    A->>D: INSERT user
    D-->>A: id, or a unique violation
    A->>M: Verification email, or a heads-up email
    A-->>B: 202 Same answer in both cases
    Note over B,M: The user clicks the link in the inbox
```

__The enumeration problem.__ If sign-up answers "that email is already registered", anyone can ask your site whether a person has an account, which helps phishing, stuffing and harassment. Two ways to deal with it:

| Approach | What the user sees | Leaks which emails exist? |
|---|---|---|
| Say "already registered" | Immediate, clear message | __Yes__ |
| Same answer for everyone, email decides | "Check your inbox" for every submission. New users get a verification link, existing users get an email saying an account already exists and linking to sign-in and reset | __No__ |

The second approach is what careful sites use. The cost is a small delay for legitimate users. Whichever you choose, __the time taken must also match__: if "already exists" returns in 5 ms and "created" takes 300 ms because of hashing, the timing leaks what the message hid. The code below hashes the password in both cases and sends email in the background to keep them similar.

```javascript
// server/routes/auth.js (sign-up)
import { Router } from 'express';
import { query } from '../db.js';
import { checkPassword, hashPassword } from '../auth/passwords.js';
import { issueToken } from '../auth/tokens.js';
import { queueEmail } from '../auth/mailer.js';
import { verificationEmail, alreadyRegisteredEmail } from '../auth/emails.js';
import { audit } from '../audit.js';

export const router = Router();

export const normalizeEmail = (value) =>
  typeof value === 'string' ? value.trim().toLowerCase() : '';

// Deliberately simple. The real validation is the verification email.
export const isValidEmail = (email) =>
  email.length <= 254 && /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);

router.post('/signup', async (req, res) => {
  const email = normalizeEmail(req.body?.email);
  const password = req.body?.password;

  if (!isValidEmail(email)) {
    return res.status(400).json({ error: 'Enter a valid email address.' });
  }
  const problems = await checkPassword(password, { email });
  if (problems.length > 0) {
    return res.status(400).json({ error: 'Choose a different password.', problems });
  }

  // Hash BEFORE touching the database so both outcomes cost about the same time
  const passwordHash = await hashPassword(password);

  let userId = null;
  try {
    const { rows } = await query(
      `INSERT INTO users (email, password_hash) VALUES ($1, $2) RETURNING id`,
      [email, passwordHash]
    );
    userId = rows[0].id;
  } catch (err) {
    if (err.code !== '23505') throw err; // 23505 = unique_violation: the email already exists
  }

  if (userId) {
    const token = await issueToken(userId, 'verify_email', 24 * 60);
    queueEmail(verificationEmail(email, token));
    await audit('signup', { userId, req });
  } else {
    queueEmail(alreadyRegisteredEmail(email));
  }

  // Exactly the same answer either way
  res.status(202).json({ message: 'Check your inbox to finish creating your account.' });
});
```

__Details that matter:__

- __Normalize before you compare or store.__ Trim whitespace and lowercase. Do not try to be clever by removing dots or `+tags`: that is provider-specific and surprises people.
- __Do not over-validate email addresses.__ The full email grammar is notoriously complicated and long regular expressions reject valid addresses. Check for one `@`, a dot in the domain and a sane length, then let the verification email prove it works.
- __Let the database enforce uniqueness__, and handle the violation. Checking with a `SELECT` first has a race condition: two requests can both see "not found".
- __Do not log the password__, not even on validation errors. Section 54 has more on log hygiene.
- __Keep the response generic__ and let the email carry the real information.

The sign-up form in React:

```jsx
// client/src/pages/SignUpPage.jsx
import { useState } from 'react';
import { api } from '../api/http'; // the small fetch wrapper from section 52

export default function SignUpPage() {
  const [form, setForm] = useState({ email: '', password: '' });
  const [problems, setProblems] = useState([]);
  const [busy, setBusy] = useState(false);
  const [done, setDone] = useState(false);

  const update = (event) => setForm({ ...form, [event.target.name]: event.target.value });

  async function onSubmit(event) {
    event.preventDefault();
    setBusy(true);
    setProblems([]);
    try {
      await api('/api/auth/signup', { method: 'POST', body: form });
      setDone(true);
    } catch (err) {
      setProblems(err.problems ?? [err.message]);
    } finally {
      setBusy(false);
    }
  }

  if (done) {
    return <p role="status">Check your inbox to finish creating your account.</p>;
  }

  return (
    <form onSubmit={onSubmit} noValidate>
      <h1>Create your account</h1>

      <label htmlFor="email">Email</label>
      <input
        id="email" name="email" type="email" autoComplete="email"
        value={form.email} onChange={update} required
      />

      <label htmlFor="password">Password</label>
      <input
        id="password" name="password" type="password" autoComplete="new-password"
        aria-describedby="password-help" value={form.password} onChange={update} required
      />
      <p id="password-help">
        At least 15 characters. A passphrase of a few unrelated words works well.
      </p>

      {problems.length > 0 && (
        <ul role="alert">
          {problems.map((problem) => <li key={problem}>{problem}</li>)}
        </ul>
      )}

      <button type="submit" disabled={busy}>
        {busy ? 'Creating...' : 'Create account'}
      </button>
    </form>
  );
}
```

The attribute `autoComplete="new-password"` tells password managers to offer a generated password and to save it. Section 14 covers the login form's attributes.

__In any language:__ normalize the email, enforce uniqueness in the database, hash before branching, answer the same way for new and existing emails, and let an email prove ownership.

---

### 9. Password storage: hashing done right

The rule is absolute: __the server must never be able to read a user's password.__ It only needs to be able to __check__ a password someone types. A hash function gives exactly that: the same input always produces the same fingerprint, and the fingerprint cannot be turned back into the input.

But not every hash is suitable:

- __A plain hash is too fast.__ A graphics card computes billions of SHA-256 hashes per second, so an attacker who steals the `users` table can try every common password and every dictionary word in minutes.
- __A password hash is slow on purpose__, and the good ones are also __memory-hungry__, so attackers cannot cheaply parallelize on GPUs. One legitimate login costs you a fraction of a second. Guessing billions of passwords costs the attacker years.
- __Each hash has its own random salt__, so identical passwords produce different hashes and precomputed ("rainbow") tables are useless.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TB
    subgraph SIGNUP["At sign-up or password change"]
        direction LR
        S1["Password<br/>typed by<br/>the user"] --> S2["Random salt<br/>is generated"]
        S2 --> S3["Argon2id<br/>slow and<br/>memory-hard"]
        S3 --> S4[("Store one string:<br/>algorithm, parameters,<br/>salt and hash")]
    end
    subgraph LOGIN["At login"]
        direction LR
        L1["Password<br/>typed by<br/>the user"] --> L2["Read parameters<br/>and salt from<br/>the stored string"]
        L2 --> L3["Hash again with<br/>the same salt<br/>and parameters"]
        L3 --> L4{"Same<br/>hash?"}
        L4 -- "Yes" --> L5(["Correct"])
        L4 -- "No" --> L6(["Wrong"])
    end
    SIGNUP -. "later" .-> LOGIN
```

__Which algorithm?__ From the OWASP Password Storage Cheat Sheet, in order of preference:

| Algorithm | Use when | Minimum settings recommended by OWASP |
|---|---|---|
| __Argon2id__ | The default choice for new systems | 19 MiB of memory, 2 iterations, 1 degree of parallelism (or 46 MiB with 1 iteration) |
| __scrypt__ | Argon2id is not available | CPU/memory cost 2^17, block size 8, parallelism 1 |
| __bcrypt__ | Legacy systems | Work factor of 10 or more. Reads only the first __72 bytes__ of the password |
| __PBKDF2__ | FIPS-140 compliance is required | 600,000 or more iterations with HMAC-SHA-256 |

__Never__ use MD5, SHA-1, plain SHA-256, or any "fast" hash for passwords, and never encrypt passwords (encryption is reversible, so the key becomes the single point of failure).

```javascript
// server/auth/passwords.js
import argon2 from 'argon2';

// OWASP minimum for Argon2id: 19 MiB memory, 2 iterations, parallelism 1.
// Benchmark on your own hardware and raise it while a login stays well under a second.
const OPTIONS = {
  type: argon2.argon2id,
  memoryCost: 19456, // in KiB
  timeCost: 2,
  parallelism: 1,
};

// Normalize Unicode so the same typed password always yields the same bytes (NIST: NFC)
const prepare = (password) => password.normalize('NFC');

export const hashPassword = (password) => argon2.hash(prepare(password), OPTIONS);

// Never throws: a malformed hash or wrong password simply means "false"
export const verifyPassword = (hash, password) =>
  argon2.verify(hash, prepare(password)).catch(() => false);

// True when the stored hash was made with weaker settings than OPTIONS
export const needsRehash = (hash) => argon2.needsRehash(hash, OPTIONS);

// A real hash of a throwaway password, computed once at startup. Used so that
// "no such user" takes as long as "wrong password" (section 13).
export const DUMMY_HASH = await hashPassword('this password is never used');
```

The stored value looks like this. It carries its own algorithm, parameters and salt, which is why `verify` needs nothing else, and why you can raise the settings later while old hashes keep working:

```text
$argon2id$v=19$m=19456,t=2,p=1$/fd2gA0tNHbRkE4xvZ98dw$qrPrn7M3ayKwfZTm/eT284VnVelifDbwTcJWe0B1xJQ
 │         │     │               │                      └ the hash itself
 │         │     │               └ the random salt
 │         │     └ memory (KiB), iterations, parallelism
 │         └ Argon2 version
 └ algorithm
```

__Upgrading hashes over time.__ Hardware gets faster, so settings that are strong today are weak in ten years. Because the parameters are inside each hash, you can upgrade lazily: when a user logs in successfully (the only moment you have their plaintext password), check `needsRehash` and store a stronger hash.

```javascript
// inside the login handler, after verifyPassword succeeded
if (needsRehash(user.password_hash)) {
  const upgraded = await hashPassword(password);
  await query('UPDATE users SET password_hash = $1, updated_at = now() WHERE id = $2', [upgraded, user.id]);
}
```

The same trick migrates users away from a legacy algorithm. Detect the old format (for example a bcrypt hash starting with `$2b$`), verify with the old library, and on success store an Argon2id hash. Accounts that never log in again keep the old hash. After a deadline, you can force a reset for them.

__Pepper (optional).__ A pepper is a secret mixed into every hash and kept __outside__ the database. Argon2 has a built-in slot for it (the `secret` option in the `argon2` package). If an attacker steals only the database, they also lack the pepper, which makes cracking infeasible. The trade-off is operational: if you lose or rotate the pepper, every password stops verifying unless you plan for versions. Many teams skip it and invest in Argon2id and breach monitoring first. If you use one, keep it in a secrets manager (section 55).

__Choosing the cost.__ OWASP suggests keeping a hash under a second. A common target is roughly 100 to 500 milliseconds on your production hardware. Two consequences:

- __Slow hashing is a denial-of-service lever__: a flood of login attempts burns CPU and memory. That is one more reason to rate-limit (section 32).
- __Measure it.__ Run `console.time('hash'); await hashPassword('benchmark'); console.timeEnd('hash');` on the real server, not your laptop.

Ps. Node 24.7 and newer also ship a built-in `crypto.argon2()`. It returns only the raw derived key, so you must generate the salt and store the parameters yourself. A library that produces the standard `$argon2id$...` string, as above, is simpler and less error-prone.

__In any language:__ use Argon2id (or scrypt, bcrypt, PBKDF2 in that order) from your platform's well-known library: `argon2-cffi` in Python, Spring Security's `Argon2PasswordEncoder` in Java, `golang.org/x/crypto/argon2` in Go, `password_hash($pw, PASSWORD_ARGON2ID)` in PHP. Store the single encoded string, verify with the library, never compare hashes yourself, and rehash on login when settings improve.

---

### 10. Password policy and breached-password checks

For years, "good password rules" meant: eight characters, one capital, one number, one symbol, change every 90 days. Research showed that these rules push people toward `Password1!` and then `Password2!`. The current guidance, from NIST SP 800-63B-4 (2025), is nearly the opposite:

| Do | Don't |
|---|---|
| Require a minimum length: __15 characters__ when the password is the only factor (8 is allowed if it is always combined with MFA) | Impose composition rules (one uppercase, one symbol...) |
| Accept long passwords: support __at least 64__ characters | Force periodic changes. Force a change only if there is evidence of compromise |
| Allow every character: spaces, Unicode, emoji | Truncate passwords silently |
| Check candidates against a __blocklist__ of known-breached and common passwords | Use "security questions" |
| Allow paste and password managers | Block paste into the password field |
| Tell the user __why__ a password was rejected | Say only "invalid password" |

Why long beats complex: a passphrase such as `correct horse battery staple` is easy to remember, hard to guess and trivially accepted by length rules, while `P@ssw0rd!` passes complexity rules and is in every cracking dictionary.

__Checking against breaches.__ The free __Have I Been Pwned "Pwned Passwords"__ service lets you ask whether a password has appeared in a known breach, __without sending the password__. It uses a technique called __k-anonymity__: you send only the first 5 characters of the password's SHA-1, and receive every known suffix that starts with them. You compare locally.

```mermaid
sequenceDiagram
    autonumber
    participant A as Your API
    participant H as Pwned Passwords API
    Note over A: SHA-1 of the password:<br/>5BAA6 1E4C9B93F3F...
    A->>H: GET /range/5BAA6 (only 5 characters)
    H-->>A: About 800 suffixes with counts
    Note over A: Look for 1E4C9B93F3F...<br/>in the list, locally
```

```javascript
// server/auth/passwords.js (continued)
import { createHash } from 'node:crypto';

export async function isPwned(password) {
  const sha1 = createHash('sha1').update(password).digest('hex').toUpperCase();
  const prefix = sha1.slice(0, 5);
  const suffix = sha1.slice(5);
  try {
    const res = await fetch(`https://api.pwnedpasswords.com/range/${prefix}`, {
      headers: { 'Add-Padding': 'true' },  // pads the answer so its size leaks nothing
      signal: AbortSignal.timeout(2000),
    });
    if (!res.ok) return false;              // fail open: never block sign-ups if the service is down
    const body = await res.text();
    return body.split('\n').some((line) => {
      const [hashSuffix, count] = line.trim().split(':');
      return hashSuffix === suffix && Number(count) > 0; // padded entries have a count of 0
    });
  } catch {
    return false;
  }
}

const MIN_LENGTH = 15; // NIST: 15 when the password is the only factor
const MAX_LENGTH = 128; // far above NIST's 64, but bounded to avoid abuse

// Returns a list of human-readable problems. An empty list means "acceptable".
export async function checkPassword(password, { email = '' } = {}) {
  if (typeof password !== 'string' || password.length === 0) return ['Enter a password.'];

  const normalized = password.normalize('NFC');
  const length = [...normalized].length; // counts characters, not UTF-16 code units
  const problems = [];

  if (length < MIN_LENGTH) problems.push(`Use at least ${MIN_LENGTH} characters.`);
  if (length > MAX_LENGTH) problems.push(`Use at most ${MAX_LENGTH} characters.`);

  const name = email.split('@')[0];
  if (name.length >= 4 && normalized.toLowerCase().includes(name)) {
    problems.push('Do not include your email name in your password.');
  }

  if (problems.length === 0 && (await isPwned(normalized))) {
    problems.push('This password appears in known data breaches. Please choose a different one.');
  }
  return problems;
}
```

__Design choices explained:__

- __Fail open__ on the breach service: if it times out, accept the password. A third-party outage should not stop people from signing up.
- __Check on sign-up, password change and reset__, not on login (you would only learn it, not fix it). Some teams also check at login, when they have the plaintext, and prompt for a change.
- __A strength meter is a hint, not a gate.__ Libraries such as `zxcvbn` estimate how guessable a password is and can give friendly feedback in the browser. Use them to guide, and enforce the real rules on the server.
- __Offer a password generator__ or recommend a password manager. The best password is one nobody has to remember.

Ps. Do not store password history to block re-use unless a regulation requires it, and never show or email a password. If a user forgets it, that is what the recovery flow in Part 4 is for.

__In any language:__ enforce length (15 or more), accept everything, normalize Unicode, check a breach list through k-anonymity, and explain rejections. All of it happens on the server. Client-side checks are only convenience.

---

### 11. Secure random tokens: the building block for everything sent by email

Email verification, password reset, magic links, invitations and session ids all follow the same pattern: __generate an unguessable secret, give it to the user once, and later recognize it.__ Getting this one pattern right makes five features safe. Getting it wrong makes five features exploitable.

__Rules for such tokens:__

1. __Unguessable.__ Generate them with a cryptographically secure random generator (`crypto.randomBytes`), at least 128 bits, preferably 256. Never from `Math.random()`, a timestamp, a counter or the user id.
2. __Stored only as a hash.__ The database keeps the SHA-256 of the token. Only the user's inbox has the original. If the table leaks, the tokens in it are useless.
3. __Single use.__ Mark it used atomically when consumed.
4. __Short-lived.__ Expire it on a schedule suited to its purpose.
5. __Bound to a purpose and a user.__ A verification token must not work as a reset token.
6. __Only the latest counts.__ Issuing a new token invalidates the previous one.

```mermaid
stateDiagram-v2
    [*] --> Issued: random token created,<br/>only its hash is stored
    Issued --> Used: consumed once
    Issued --> Expired: time runs out
    Issued --> Replaced: a newer token is issued
    Used --> [*]
    Expired --> [*]
    Replaced --> [*]
```

__Why a fast hash is fine here.__ Section 9 said fast hashes are dangerous for passwords. That is because passwords are __low entropy__: people choose guessable ones, so speed lets an attacker try them all. A random 256-bit token has no such weakness: there are 2^256 possibilities and no dictionary, so SHA-256 is plenty, and it lets you look the token up by its hash with an index.

```javascript
// server/auth/tokens.js
import { randomBytes, createHash } from 'node:crypto';
import { query } from '../db.js';

export const sha256 = (value) => createHash('sha256').update(value).digest('hex');

// 32 random bytes = 256 bits, written as 43 URL-safe characters
export const newToken = (bytes = 32) => randomBytes(bytes).toString('base64url');

export async function issueToken(userId, purpose, ttlMinutes) {
  // Only the newest link works: discard older unused tokens of the same kind
  await query(
    `DELETE FROM auth_tokens WHERE user_id = $1 AND purpose = $2 AND used_at IS NULL`,
    [userId, purpose]
  );
  const token = newToken();
  await query(
    `INSERT INTO auth_tokens (token_hash, user_id, purpose, expires_at)
     VALUES ($1, $2, $3, now() + ($4 * interval '1 minute'))`,
    [sha256(token), userId, purpose, ttlMinutes]
  );
  return token; // the only place the raw token exists, except for the email it goes into
}

// Read-only check, used to show "this link has expired" before the user types anything
export async function peekToken(token, purpose) {
  const { rows } = await query(
    `SELECT user_id FROM auth_tokens
      WHERE token_hash = $1 AND purpose = $2 AND used_at IS NULL AND expires_at > now()`,
    [sha256(token), purpose]
  );
  return rows[0]?.user_id ?? null;
}

// Atomic: of two simultaneous requests with the same token, exactly one wins.
// The optional `run` lets the caller execute it inside a database transaction (section 27).
export async function consumeToken(token, purpose, run = query) {
  const { rows } = await run(
    `UPDATE auth_tokens SET used_at = now()
      WHERE token_hash = $1 AND purpose = $2 AND used_at IS NULL AND expires_at > now()
      RETURNING user_id`,
    [sha256(token), purpose]
  );
  return rows[0]?.user_id ?? null;
}
```

Two things deserve attention:

- `consumeToken` is a __single `UPDATE ... RETURNING`__ statement, not a `SELECT` followed by an `UPDATE`. With two statements, two parallel requests could both see "unused" and both succeed. One statement lets the database serialize them.
- The raw token appears __only__ in the return value of `issueToken`. Do not log it, and do not store it anywhere else.

__How long should tokens live?__

| Purpose | Typical lifetime | Reasoning |
|---|---|---|
| Email verification | 24 hours | The user may not check email immediately. Little damage if it leaks |
| Password reset | 15 to 60 minutes (30 in this tutorial) | It grants control of the account, so keep the window small |
| Magic link or email code | 10 to 15 minutes | It is a password for one login |
| Invitation | 3 to 7 days | The invitee is a third party with their own schedule |

__Why not use a JWT for these?__ A JWT would need no table, but then you could neither make it single-use nor cancel it without adding the same table back. Random opaque tokens are simpler and revocable, and OWASP's Forgot Password cheat sheet notes that JWTs here introduce extra risks.

Run a cleanup job now and then (`DELETE FROM auth_tokens WHERE expires_at < now() - interval '7 days'`) so the table does not grow forever.

__In any language:__ cryptographically secure random bytes, stored as a hash, consumed with one atomic conditional update, with a purpose and an expiry. `secrets.token_urlsafe(32)` in Python, `SecureRandom` in Java and Ruby, `crypto/rand` in Go, `random_bytes(32)` in PHP all do the first step.

---

### 12. Email verification

An account with an unverified email is an account tied to an address nobody has proven they control. Verification protects against:

- __Typos__: the user mistyped the address and will never receive a reset link.
- __Impersonation__: someone registers with a victim's email to confuse them or to claim their name.
- __Takeover chains__: if you later link "Sign in with Google" by matching email addresses, an unverified address lets an attacker pre-register the victim's email and wait (section 42).
- __Spam and abuse__: throwaway signups using other people's addresses.

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant R as React app
    participant A as API
    participant M as Email
    A->>M: Email with a link<br/>containing the token
    M-->>U: Message arrives in the inbox
    U->>R: Clicks /verify-email?token=...
    R->>A: POST /verify-email with the token
    Note right of A: Consume the token<br/>and mark verified
    A-->>R: 200 OK
    R-->>U: Verified. Go sign in
```

__POST, not GET, consumes the token.__ Many companies run email security scanners that open every link in incoming mail to look for malware. A link that verifies on `GET` would be consumed by the scanner before the person ever clicks it, and they would see "link already used". The pattern is: the link opens a page of your React app (a `GET` that changes nothing), and the page then sends a `POST` that consumes the token.

```javascript
// server/routes/auth.js (email verification)
import { consumeToken, issueToken } from '../auth/tokens.js';

router.post('/verify-email', async (req, res) => {
  const token = typeof req.body?.token === 'string' ? req.body.token : '';
  const userId = await consumeToken(token, 'verify_email');
  if (!userId) {
    return res.status(400).json({ error: 'This link is invalid or has expired.' });
  }
  await query(
    `UPDATE users SET email_verified_at = now(), updated_at = now()
      WHERE id = $1 AND email_verified_at IS NULL`,
    [userId]
  );
  await audit('email_verified', { userId, req });
  res.json({ ok: true });
});

// "Send it again". Always the same answer, so it cannot be used to discover accounts
router.post('/resend-verification', async (req, res) => {
  const email = normalizeEmail(req.body?.email);
  const { rows } = await query(
    `SELECT id FROM users WHERE lower(email) = $1 AND email_verified_at IS NULL`,
    [email]
  );
  if (rows[0]) {
    const token = await issueToken(rows[0].id, 'verify_email', 24 * 60);
    queueEmail(verificationEmail(email, token));
  }
  res.status(202).json({ message: 'If that account needs verification, we sent a new link.' });
});
```

```jsx
// client/src/pages/VerifyEmailPage.jsx
import { useEffect, useRef, useState } from 'react';
import { Link, useSearchParams } from 'react-router';
import { api } from '../api/http';

export default function VerifyEmailPage() {
  const [params] = useSearchParams();
  const [state, setState] = useState('working'); // 'working' | 'done' | 'failed'
  const started = useRef(false); // React StrictMode runs effects twice in development

  useEffect(() => {
    if (started.current) return;
    started.current = true;
    const token = params.get('token');
    window.history.replaceState(null, '', window.location.pathname); // keep the token out of history
    if (!token) return setState('failed');
    api('/api/auth/verify-email', { method: 'POST', body: { token } })
      .then(() => setState('done'))
      .catch(() => setState('failed'));
  }, [params]);

  if (state === 'working') return <p role="status">Verifying your email...</p>;
  if (state === 'done') return <p role="status">Email verified. <Link to="/login">Sign in</Link></p>;
  return <p role="alert">This link is invalid or has expired. <Link to="/resend-verification">Get a new one</Link></p>;
}
```

__What can an unverified user do?__ There are two common policies:

| Policy | Experience | Risk |
|---|---|---|
| __Block login until verified__ | Simple and strict | A user with a typo is locked out of an account they cannot fix |
| __Allow login, restrict features__ | Smoother onboarding. Block sending messages, payments, publishing... until verified | You must remember to check `email_verified_at` before every sensitive action |

Whichever you choose, __never treat an unverified email as proof of anything__: not for linking social accounts, not for invitations, not for password reset (a reset link is sent to the address on file, which is fine, but an unverified address must not unlock another account).

Link format: `https://app.example.com/verify-email?token=<43 characters>`. Always build the host from configuration, never from the request's `Host` header (section 30 explains why).

__In any language:__ send a random single-use token by email, consume it with a state-changing request (not a plain link click), rate-limit resends and answer them uniformly, and treat unverified emails as unproven.

---

### 13. Login (sign-in) step by step

This is the moment everything meets. A well-built login endpoint is less about code than about what it __refuses to reveal__.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A(["POST /login"]) --> B["Rate limit, find the user,<br/>verify the password<br/>(dummy hash if no such user)"]
    B --> C{"Valid user, correct<br/>password, not disabled?"}
    C -- "No" --> C1["401 generic error<br/>plus an audit entry"]
    C -- "Yes" --> D{"Email verified?"}
    D -- "No" --> D1["403 verify your email"]
    D -- "Yes" --> E{"MFA enabled?"}
    E -- "Yes" --> E1["Ask for the second factor<br/>(sections 37 and 38)"]
    E -- "No" --> F["New session and cookie"]
    E1 --> F
    F --> G(["200 with the public user"])
```

__The four golden rules of a login endpoint:__

1. __One generic error for every failure.__ "Email or password is incorrect" whether the email does not exist, the password is wrong or the account is disabled. Different messages tell an attacker which emails are registered.
2. __The same time for every failure.__ If an unknown email returns instantly and a known one takes 200 ms (because hashing only happens when the user exists), the timing alone reveals which accounts exist. The fix: always run a hash verification, using a dummy hash when there is no such user.
3. __Throttle.__ Limit attempts per IP and per account (section 32).
4. __Create a fresh session after success__ (section 17) so a pre-login session id can never become an authenticated one.

```javascript
// server/routes/auth.js (login, me, logout)
import { verifyPassword, needsRehash, hashPassword, DUMMY_HASH } from '../auth/passwords.js';
import { createSession, destroySession } from '../auth/sessions.js';
import { requireAuth } from '../middleware/requireAuth.js';
import { loginGuard, recordLoginFailure, clearLoginFailures } from '../auth/rateLimit.js'; // section 32
import { hasSecondFactor, startMfaChallenge } from '../auth/mfa.js'; // section 37

export const toPublicUser = (u) => ({
  id: u.id,
  email: u.email,
  role: u.role,
  emailVerified: Boolean(u.email_verified_at),
});

router.post('/login', loginGuard, async (req, res) => {
  const email = normalizeEmail(req.body?.email);
  const password = typeof req.body?.password === 'string' ? req.body.password : '';

  const { rows } = await query(
    `SELECT id, email, password_hash, role, email_verified_at, disabled_at
       FROM users WHERE lower(email) = $1`,
    [email]
  );
  const user = rows[0];

  // Always do the expensive work, even if the user does not exist or has no password
  const hash = user?.password_hash ?? DUMMY_HASH;
  const passwordOk = await verifyPassword(hash, password);

  if (!user || !user.password_hash || !passwordOk || user.disabled_at) {
    recordLoginFailure(email); // feeds the per-account throttle (section 32)
    await audit('login_failed', { userId: user?.id ?? null, req, metadata: { email } });
    return res.status(401).json({ error: 'Email or password is incorrect.' });
  }

  clearLoginFailures(email);

  // The password is right: only now is it safe to say more
  if (!user.email_verified_at) {
    return res.status(403).json({ error: 'verify_email', message: 'Please verify your email first.' });
  }

  if (needsRehash(user.password_hash)) {
    await query('UPDATE users SET password_hash = $1, updated_at = now() WHERE id = $2', [
      await hashPassword(password),
      user.id,
    ]);
  }

  // MFA gate: for this account the password is only the first factor (sections 37 and 38).
  // No session yet: the browser gets a 5-minute challenge cookie that opens nothing else.
  if (await hasSecondFactor(user.id)) {
    await startMfaChallenge(res, user.id);
    return res.json({ mfaRequired: true });
  }

  await createSession(res, user.id, req); // always a brand-new session id
  await audit('login_succeeded', { userId: user.id, req });
  res.json({ user: toPublicUser(user) });
});

// Who am I? The React app calls this when it loads (section 50)
router.get('/me', requireAuth, (req, res) => {
  res.json({ user: toPublicUser(req.user) });
});

router.post('/logout', requireAuth, async (req, res) => {
  await destroySession(req, res);
  res.status(204).end();
});
```

__Notes on the code:__

- `user?.password_hash ?? DUMMY_HASH`: when there is no user (or a user without a password, such as a passkey-only account) we still verify against the dummy hash so the response time is the same.
- __The "verify your email" message is only revealed after the correct password__, so it cannot be used to discover accounts.
- `toPublicUser` is an __allow-list__: it names the fields that may leave the server. Never `res.json(user)` with the whole row, because the day someone adds a column (`password_hash`, `mfa_secret`), it leaks.
- The audit log records failures with the attempted email, which feeds alerts (section 54). It never records the password.
- `loginGuard` (section 32) runs first and answers `429` when an IP or an account has failed too often. Every failure feeds it through `recordLoginFailure`.

__A note on account lockout.__ Locking an account after N failures stops guessing, but it also lets an attacker __lock out anyone__ just by typing wrong passwords for their email (a denial of service against the victim). Modern practice prefers __throttling__: slow down after repeated failures, from a given IP and for a given account, rather than locking. NIST asks for rate limiting and allows at most 100 consecutive failed attempts before an authenticator is disabled.

__In any language:__ one generic error, the same work and the same time on every failure branch, reveal specifics only after the password is correct, return an allow-listed user object, and create a fresh session on success.

---

### 14. The login form in React: UX and accessibility

A login form is the one screen every user sees, and small details decide whether password managers work, whether screen readers make sense, and whether people give up.

```jsx
// client/src/pages/LoginPage.jsx
import { useState } from 'react';
import { Link, useLocation, useNavigate } from 'react-router';
import { useAuth } from '../auth/AuthContext'; // section 50
import { destinationAfterLogin } from '../auth/destination'; // section 51

export default function LoginPage() {
  const { login } = useAuth();
  const navigate = useNavigate();
  const location = useLocation();
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [showPassword, setShowPassword] = useState(false);
  const [error, setError] = useState('');
  const [busy, setBusy] = useState(false);

  async function onSubmit(event) {
    event.preventDefault();
    setBusy(true);
    setError('');
    try {
      const result = await login(email, password);
      if (result.mfaRequired) return navigate('/login/verify', { state: location.state }); // section 38
      navigate(destinationAfterLogin(location), { replace: true }); // remembers the page they wanted (sections 36 and 51)
    } catch (err) {
      if (err.status === 429) setError('Too many attempts. Please wait a few minutes and try again.');
      else if (err.code === 'verify_email') setError('Please verify your email first. Check your inbox.');
      else setError('Email or password is incorrect.');
      setPassword(''); // keep the email, clear the password
    } finally {
      setBusy(false);
    }
  }

  return (
    <form onSubmit={onSubmit} noValidate>
      <h1>Sign in</h1>

      {error && <p role="alert">{error}</p>}

      <label htmlFor="email">Email</label>
      <input
        id="email" name="email" type="email" inputMode="email"
        autoComplete="username" autoCapitalize="none" spellCheck={false}
        value={email} onChange={(e) => setEmail(e.target.value)} required autoFocus
      />

      <label htmlFor="password">Password</label>
      <div>
        <input
          id="password" name="password" type={showPassword ? 'text' : 'password'}
          autoComplete="current-password"
          value={password} onChange={(e) => setPassword(e.target.value)} required
        />
        <button
          type="button" onClick={() => setShowPassword((v) => !v)}
          aria-pressed={showPassword}
        >
          {showPassword ? 'Hide' : 'Show'} password
        </button>
      </div>

      <button type="submit" disabled={busy}>{busy ? 'Signing in...' : 'Sign in'}</button>

      <p><Link to="/forgot-password">Forgot your password?</Link></p>
      <p>New here? <Link to="/signup">Create an account</Link></p>
    </form>
  );
}
```

__Why each detail is there:__

| Detail | Reason |
|---|---|
| `autoComplete="username"` and `"current-password"` | These are the signals password managers and browsers use to fill and to offer to save. Without them, autofill breaks and people reuse weak passwords. The email field is the `username` even though it holds an email |
| `autoComplete="new-password"` on sign-up and reset forms | Tells the manager to propose a strong generated password |
| `type="email"`, `inputMode="email"` | Mobile keyboards show `@` and `.` |
| `autoCapitalize="none"`, `spellCheck={false}` | Phones otherwise capitalize the first letter and "correct" addresses |
| Real `<label>` elements | Screen readers announce them. Placeholders vanish while typing and are not labels |
| `role="alert"` on the error | Screen readers announce it immediately when it appears |
| Show/hide password with `aria-pressed` | Fewer typos, much better on phones, still accessible |
| Do not block paste | Pasting from a password manager is the secure workflow. NIST says verifiers should permit paste |
| Disable the button while submitting | Prevents duplicate requests and double submission |
| Keep the email, clear the password after an error | Faster retry, nothing sensitive left in the DOM |
| One generic error message | Same rule as the server: do not reveal which part was wrong |

__More UX that professional logins have:__

- __Do not clear the form__ when the server is unreachable. Show a network error instead of "wrong password".
- __Caps Lock hint__ (`event.getModifierState('CapsLock')`) saves many failed attempts.
- __A visible "Forgot your password?"__ link and a link to sign-up on the same screen.
- __Passkey and social buttons__ ("Continue with Google", "Sign in with a passkey") above or below the form (sections 39 and 41).
- __Keep error text short and actionable__ ("Too many attempts. Try again in 10 minutes."), and read `Retry-After` from the 429 response when you can.
- __Test with a keyboard__ only (Tab, Enter) and with a screen reader at least once.

Ps. `useAuth().login` is defined in section 50. It calls `POST /api/auth/login` and, on success, stores the returned user in React state.

__In any language:__ these are HTML and browser behaviors, not React features. In Vue, Angular, Svelte, server-rendered templates or native mobile apps (where the platforms have their own autofill hints), the same attributes and the same generic error message apply.

---

## Part 3: Sessions and tokens

### 15. Server-side sessions

A __server-side session__ works like a coat check. You hand over your coat and receive a numbered ticket. The number means nothing by itself, and the cloakroom keeps the record: ticket 4711 belongs to you. In web terms, the cookie holds a random, meaningless __session id__, and the server keeps a table that says which user that id belongs to.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant A as API
    participant D as Session store
    B->>A: POST /login
    Note right of A: Password<br/>is correct
    A->>D: Save id hash, user, expiry
    A-->>B: Set-Cookie sid=k3J9x...
    B->>A: GET /me with Cookie sid=k3J9x...
    A->>D: Look up the hash of k3J9x...
    D-->>A: User 42, still valid
    A-->>B: 200 with user 42
```

Measured against the four questions of section 3:

| Question | Answer for a server-side session |
|---|---|
| Can it be forged? | No. An attacker cannot guess a 256-bit random id |
| Can a stolen copy be used? | Yes, until it expires or is deleted. Protect it with cookie flags (section 16) |
| When does it stop working? | When the server says so: it stores the expiry |
| Can we cancel it early? | __Yes, instantly.__ Delete the row and the next request fails |
| Cost | A store every server can reach, and one lookup per request |

The implementation uses the token helpers from section 11 and stores only the __SHA-256 of the id__, exactly like a reset token:

```javascript
// server/auth/sessions.js
import { query } from '../db.js';
import { newToken, sha256 } from './tokens.js';
import { recognizeDevice } from './devices.js'; // section 54

const isProd = process.env.NODE_ENV === 'production';

// The __Host- prefix makes the browser accept the cookie only if it is Secure,
// has Path=/ and no Domain attribute (section 16). It needs HTTPS, so not in local development.
export const SESSION_COOKIE = isProd ? '__Host-sid' : 'sid';

const ABSOLUTE_MS = 12 * 60 * 60 * 1000;        // a session never lives longer than 12 hours
const REMEMBER_MS = 30 * 24 * 60 * 60 * 1000;   // "remember me": 30 days (section 17)
const IDLE_MINUTES = 30;                        // ...and ends after 30 minutes without use

export const cookieOptions = { httpOnly: true, secure: isProd, sameSite: 'lax', path: '/' };

export async function createSession(res, userId, req, { remember = false, amr = ['pwd'] } = {}) {
  const sid = newToken(); // 256 random bits. This exact value lives only in the cookie
  const lifetime = remember ? REMEMBER_MS : ABSOLUTE_MS;
  await query(
    `INSERT INTO sessions (id_hash, user_id, expires_at, ip, user_agent, amr)
     VALUES ($1, $2, $3, $4, $5, $6)`,
    [sha256(sid), userId, new Date(Date.now() + lifetime), req.ip, req.get('user-agent')?.slice(0, 255), amr]
  );
  res.cookie(SESSION_COOKIE, sid, { ...cookieOptions, maxAge: lifetime });
  await recognizeDevice(req, res, userId); // section 54: tells the owner about a browser they have not used before
}

export async function getSession(req) {
  const sid = req.cookies?.[SESSION_COOKIE];
  if (typeof sid !== 'string' || sid.length === 0) return null;

  const { rows } = await query(
    `SELECT s.id_hash, s.authenticated_at, s.amr, u.id, u.email, u.role, u.email_verified_at
       FROM sessions s JOIN users u ON u.id = s.user_id
      WHERE s.id_hash = $1
        AND s.expires_at > now()                                 -- absolute limit
        AND s.last_seen_at > now() - ($2 * interval '1 minute')  -- idle limit
        AND u.disabled_at IS NULL`,
    [sha256(sid), IDLE_MINUTES]
  );
  if (!rows[0]) return null;

  // Refresh the idle timer, but write at most once a minute to spare the database
  await query(
    `UPDATE sessions SET last_seen_at = now()
      WHERE id_hash = $1 AND last_seen_at < now() - interval '1 minute'`,
    [rows[0].id_hash]
  );
  const { id_hash, authenticated_at, amr, ...user } = rows[0];
  return { sessionId: id_hash, authenticatedAt: authenticated_at, amr, user };
}

export async function destroySession(req, res) {
  const sid = req.cookies?.[SESSION_COOKIE];
  if (typeof sid === 'string') await query('DELETE FROM sessions WHERE id_hash = $1', [sha256(sid)]);
  res.clearCookie(SESSION_COOKIE, cookieOptions); // the attributes must match the original cookie
}
```

```javascript
// server/middleware/requireAuth.js
import { getSession } from '../auth/sessions.js';

export async function requireAuth(req, res, next) {
  const session = await getSession(req);
  // The code 'unauthenticated' lets the React app tell "your session is gone" from "that password is wrong" (section 52)
  if (!session) return res.status(401).json({ error: 'unauthenticated', message: 'Not authenticated.' });
  req.user = session.user;
  req.sessionId = session.sessionId;
  req.authenticatedAt = session.authenticatedAt; // when the user last proved who they are (section 44)
  req.amr = session.amr;                         // which methods they used (section 37)
  next();
}
```

```javascript
// In server/app.js (the parts that matter for sessions)
import express from 'express';
import cookieParser from 'cookie-parser';

export const app = express();
app.set('trust proxy', 1);          // behind one reverse proxy, so req.ip is the visitor, not the proxy
app.use(express.json({ limit: '10kb' })); // small limit: login bodies are tiny
app.use(cookieParser());
```

__Practical notes:__

- __Where to keep the table.__ PostgreSQL (as here) is fine to start. Redis is popular for high traffic because it is fast and expires keys on its own. Do __not__ use an in-memory store in production: it forgets everyone on restart and cannot be shared by two servers, so users get signed out at random. The `MemoryStore` of `express-session` says so in its own docs.
- __One lookup per request__ is the price. It is usually cheap (an indexed primary-key read), and a short Redis cache can remove most of it.
- __The idle update is throttled__ to once a minute, so reading a page does not become a database write.
- __Why store the hash.__ If a backup of the `sessions` table leaks, nobody can turn rows into valid cookies.
- `app.set('trust proxy', 1)` must match your real deployment. Without it, every `req.ip` is your load balancer's address, which breaks rate limiting and audit logs. With too many proxies trusted, clients can forge their own IP through `X-Forwarded-For`.

__In any language:__ this is how Django, Rails, Laravel, Spring Session and ASP.NET Core cookie authentication work by default: an opaque id in a cookie, and a server-side record behind it.

---

### 16. Cookies in depth

A cookie is a small piece of text that the server asks the browser to keep and send back on later requests to the same site. Everything about a session cookie's safety is decided by a handful of attributes:

```text
Set-Cookie: __Host-sid=k3J9xVQ...; Max-Age=43200; Path=/; Secure; HttpOnly; SameSite=Lax
```

| Attribute | What it does | Protects against |
|---|---|---|
| `HttpOnly` | JavaScript on the page cannot read the cookie (`document.cookie` hides it) | A script injected through XSS stealing the session |
| `Secure` | The browser sends the cookie only over HTTPS | Reading the cookie on an unencrypted network |
| `SameSite=Lax` | The browser leaves the cookie out of most requests started by __other__ sites | CSRF (section 33) |
| `SameSite=Strict` | Never sent on cross-site requests, even when following a link | CSRF, with a usability cost |
| `SameSite=None` | Sent on every request, including cross-site. Requires `Secure` | Nothing. Needed only for genuine third-party embedding |
| `Path=/` | The cookie applies to the whole site | n/a. Restrict it (for example `/api/auth`) for narrow cookies such as refresh tokens |
| `Domain` | If __set__, the cookie is shared with all subdomains. If __omitted__, only the exact host gets it | Subdomain takeover and cookie injection |
| `Max-Age` / `Expires` | When the browser deletes it. Without either, it is a "session cookie" that ends when the browser closes | Housekeeping. The real limit is on the server |
| `__Host-` name prefix | The browser rejects the cookie unless it is `Secure`, `Path=/` and has __no__ `Domain` | A sibling subdomain overwriting your cookie |

__The three flags you must always set__ on an authentication cookie: `HttpOnly`, `Secure` (in production) and an explicit `SameSite`. Add the `__Host-` prefix whenever you can.

__What "same-site" really means.__ A __site__ is the registrable domain, such as `example.com`. `app.example.com` and `api.example.com` are the __same site__ (even though they are different origins). `example.com` and `example.net` are __cross-site__. This is the key to choosing where to host:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["Browser is about to send<br/>a request to your site"] --> B{"Was it started<br/>from your own site?"}
    B -- "Yes: same-site" --> S1(["Cookie is sent<br/>with any SameSite value"])
    B -- "No: cross-site" --> C{"SameSite value<br/>of the cookie"}
    C -- "Strict" --> N1(["Never sent"])
    C -- "Lax" --> D{"A link click or other<br/>top-level navigation<br/>using GET?"}
    D -- "Yes" --> S2(["Sent"])
    D -- "No: POST, fetch,<br/>iframe, image" --> N2(["Not sent"])
    C -- "None and Secure" --> S3(["Always sent"])
```

__Practical consequences:__

- If the React app and the API live on the __same site__ (`app.example.com` and `api.example.com`, or the same host with `/api`), `SameSite=Lax` cookies work and CSRF is largely handled by the browser.
- If they live on __different sites__ (`myapp.com` and `my-api-service.net`), the cookie becomes a third-party cookie. You would need `SameSite=None`, which removes CSRF protection, and browsers increasingly block third-party cookies. __Avoid this layout.__ Put the API behind the same site, or proxy `/api` through the front-end host.
- `Lax` still lets a normal click on a link from an email to your site arrive logged in, which is why it is the best default for session cookies. `Strict` would show a logged-out page after that click, until a reload.
- Browsers apply `SameSite=Lax` by default when you omit the attribute (Chrome and Edge do, other browsers differ), but never rely on it. Set it explicitly.

__In development.__ Chrome and Firefox accept `Secure` cookies from `http://localhost`, but Safari does not, and neither does any custom local hostname served over plain HTTP. That is why the code in section 15 switches the cookie name and the `secure` flag on `NODE_ENV`. Better still: run a local HTTPS proxy and use the production settings everywhere.

__Debugging.__ In the browser, open DevTools, __Application__ (Chrome) or __Storage__ (Firefox), then __Cookies__. Each flag appears as a column. If a login "works" but the next request is anonymous, the cause is almost always one of: a `Secure` cookie on plain HTTP, a `SameSite` mismatch between sites, a missing `credentials: 'include'` in `fetch` (section 52), or CORS not allowing credentials (section 35).

Cookie size is limited to about 4 KB per cookie, and every request to the site carries them all, so keep them small. A 256-bit session id is 43 characters. A JWT may be several hundred.

__In any language:__ cookie attributes are HTTP and browser behavior, identical everywhere. Every framework exposes them as options on the "set cookie" call. Check the defaults of yours, because some frameworks do not set `HttpOnly` or `Secure` unless you ask.

---

### 17. Session lifetime, rotation and fixation

A session that never ends is a permanent password lying around. Two clocks keep it in check:

- The __idle timeout__ ends a session after a period of __inactivity__ (the user walked away from an open laptop).
- The __absolute timeout__ ends it after a fixed time, __no matter what__ (a stolen cookie cannot be kept alive forever just by using it).

| Kind of application | Idle timeout | Absolute timeout |
|---|---|---|
| Banking, health, admin panels | 5 to 15 minutes | A few hours |
| Typical SaaS product | 30 minutes to a few hours | 8 to 24 hours |
| Social or content site | Days | Weeks |
| "Remember me" session | None, or very long | 30 days |

```mermaid
stateDiagram-v2
    [*] --> Active: successful login
    Active --> Active: request (idle timer resets)
    Active --> ExpiredIdle: idle limit reached
    Active --> ExpiredAbsolute: absolute limit reached
    Active --> Revoked: logout, password change,<br/>sign out everywhere
    ExpiredIdle --> [*]
    ExpiredAbsolute --> [*]
    Revoked --> [*]
```

__"Remember me."__ The checkbox is simply a __longer absolute lifetime__ for this device. The code from section 15 already supports it through `createSession(res, userId, req, { remember: true })`. The sensible rule is to make it a __convenience, not a skeleton key__: a remembered session can read things, but sensitive actions (changing the password or email, deleting the account, payments) ask for the password again (section 44).

__Session fixation__ is an attack on the moment of login. The attacker obtains a session id from your site (for example the anonymous one every visitor gets), plants it in the victim's browser through a crafted link or a vulnerable sibling domain, and waits for the victim to log in. If the server keeps the same id after login and simply attaches the user to it, the attacker's copy of the id is now an authenticated session.

```mermaid
sequenceDiagram
    autonumber
    participant X as Attacker
    participant V as Victim
    participant S as Server
    X->>S: Visits the site
    S-->>X: Anonymous session id abc123
    X->>V: Plants abc123 in the browser
    V->>S: Logs in carrying abc123
    Note over V,S: VULNERABLE: the server keeps<br/>abc123 and attaches the victim
    X->>S: Sends requests with abc123
    S-->>X: Treated as the victim
```

__The fix is one rule: issue a brand-new session id whenever the privilege level changes__, at login above all, but also after a password change, enabling MFA, or a role change. The old id must stop working. This tutorial's `createSession` always generates a new random id, and it never creates anonymous sessions at all, which removes the attack's starting point.

```javascript
// server/auth/sessions.js (continued): replace the session after a sensitive change
export async function rotateSession(req, res, userId, options) {
  await destroySession(req, res);          // the old id stops working
  await createSession(res, userId, req, options); // a fresh random id for the same user
}
```

__More rules for session hygiene:__

- __Never accept a session id from the URL or a form field.__ Cookies only. Ids in URLs end up in logs, browser history and `Referer` headers.
- __Use only the id your server created.__ Do not accept unknown ids and "adopt" them.
- __Regenerate after MFA completes__ as well, so the pre-MFA state cannot be promoted.
- __Optionally cap concurrent sessions__ per user, or show them in an "active sessions" page (section 23).

__In any language:__ idle and absolute timeouts, a fresh id on every privilege change, ids only in cookies. Most frameworks have a one-line "regenerate session id" (`session_regenerate_id()` in PHP, `request.session.cycle_key()` in Django, `reset_session` in Rails, `HttpServletRequest.changeSessionId()` in Java servlets). Use it.

---

### 18. Stateless tokens: JWT anatomy

A __JSON Web Token__ (JWT, pronounced "jot", [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519)) takes the opposite approach to a session id. Instead of a meaningless ticket pointing to a record on the server, the token __carries its own information__, plus a signature that proves the server issued it. A hotel key card that stores "room 214, valid until 11:00" along with a hologram only the hotel can print, so the door needs no phone call to the front desk.

A JWT is three parts, each encoded with base64url and joined by dots:

```text
header . payload . signature
```

A real one, signed with a throwaway key (never use this key):

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
.eyJyb2xlIjoidXNlciIsInN1YiI6IjdmM2E5YzFlIiwiaXNzIjoiaHR0cHM6Ly9hcGkuZXhhbXBsZS5jb20iLCJhdWQiOiJodHRwczovL2FwcC5leGFtcGxlLmNvbSIsImlhdCI6MTc2NzIyNTYwMCwiZXhwIjoxNzY3MjI2NTAwfQ
.CaQWtA9BVSNntzOProVN126rArazgWlUjIVgjqjMyJ8
```

| Part | Decoded | Meaning |
|---|---|---|
| __Header__ | `{"alg":"HS256","typ":"JWT"}` | How it was signed: HMAC with SHA-256 |
| __Payload__ | `{"role":"user","sub":"7f3a9c1e","iss":"https://api.example.com","aud":"https://app.example.com","iat":1767225600,"exp":1767226500}` | The claims: facts about the subject and the token |
| __Signature__ | 43 characters of base64url | `HMAC-SHA256(secret, header + "." + payload)` |

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    H["Header<br/>alg, typ"] --> J["base64url(header)<br/>dot<br/>base64url(payload)"]
    P["Payload<br/>claims"] --> J
    J --> SIG["Sign it with the key<br/>HMAC secret or<br/>private key"]
    SIG --> OUT(["header.payload.signature"])
    J --> OUT
```

__The standard claims__ (names reserved by the standard so every library understands them). Times are Unix time, in seconds since 1 January 1970:

| Claim | Name | Meaning |
|---|---|---|
| `iss` | Issuer | Who created the token |
| `sub` | Subject | Who it is about, usually the user id |
| `aud` | Audience | Which service it is meant for |
| `exp` | Expiration | After this moment it must be refused |
| `nbf` | Not before | Before this moment it must be refused |
| `iat` | Issued at | When it was created |
| `jti` | JWT id | A unique id for this token, useful for revoking one |

Anything else in the payload is a __custom claim__ (`role`, `tenant`...). Keep them few and small, because the token travels with every request.

__A JWT is signed, not secret.__ Anyone who holds a token can read its payload with one line:

```javascript
JSON.parse(Buffer.from(token.split('.')[1], 'base64url').toString());
```

So never put passwords, hashes, personal data or anything private in it. The signature only guarantees that the contents __have not been changed__ since the server issued it. (There is an encrypted variant, JWE, which is rarely needed.)

__How the signature is made.__ The two families of algorithms behave differently:

| | Symmetric (`HS256`) | Asymmetric (`RS256`, `ES256`, `EdDSA`) |
|---|---|---|
| Keys | One shared secret | A private key signs, a public key verifies |
| Who can verify | Anyone holding the secret, __who can also forge tokens__ | Anyone with the public key, who __cannot__ forge |
| Typical use | One application that issues and checks its own tokens | One identity provider, many services that only need to verify |
| Publishing keys | Never | A public JSON endpoint called __JWKS__ lists the public keys, so services can fetch and rotate them |

Compare with sessions (section 15). The server has no table to consult. Verification is just math, so any server holding the key can check any token, with no lookup. That is the whole appeal, and, as the next sections show, also the whole problem.

__In any language:__ a JWT is just `base64url(header).base64url(payload).signature`. Every language has a mature library (`PyJWT`, `jjwt` or Nimbus, `golang-jwt`, `System.IdentityModel.Tokens.Jwt`, `firebase/php-jwt`, `ruby-jwt`). Use one, and never hand-roll the verification.

---

### 19. Verifying JWTs correctly (and the classic mistakes)

Verification is where JWT systems get hacked. Every step below has caused a real vulnerability when skipped. A correct check does __all__ of these, in this order, and rejects the token if any one fails:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A(["Token arrives"]) --> B["1. Exactly three parts<br/>2. Algorithm is on MY allow-list<br/>3. Signature matches my key<br/>4. exp and nbf are valid right now<br/>5. iss and aud are what I expect"]
    B --> C{"Did every check pass?"}
    C -- "Yes" --> D(["Trust the claims"])
    C -- "Any failed" --> X(["Reject with 401"])
```

The `jose` library does every one of those checks when you give it the expected values:

```javascript
// server/auth/jwt.js
import { SignJWT, jwtVerify } from 'jose';
import { randomUUID } from 'node:crypto';

// HS256 needs a secret of at least 32 random bytes. Generate one with:
//   node -e "console.log(require('crypto').randomBytes(48).toString('base64'))"
const secret = new TextEncoder().encode(process.env.JWT_SECRET);
if (secret.length < 32) throw new Error('JWT_SECRET must be at least 32 bytes long');

const ISSUER = 'https://api.example.com';
const AUDIENCE = 'https://app.example.com';

export const signAccessToken = (user) =>
  new SignJWT({ role: user.role, ver: user.token_version })
    .setProtectedHeader({ alg: 'HS256', typ: 'JWT' })
    .setSubject(user.id)
    .setIssuer(ISSUER)
    .setAudience(AUDIENCE)
    .setIssuedAt()
    .setExpirationTime('10m')   // short: a stolen access token dies quickly
    .setJti(randomUUID())
    .sign(secret);

export async function verifyAccessToken(token) {
  const { payload } = await jwtVerify(token, secret, {
    issuer: ISSUER,
    audience: AUDIENCE,
    algorithms: ['HS256'],  // YOUR list, never whatever the token claims
    clockTolerance: 5,      // seconds of allowed clock drift between servers
  });
  return payload;           // jwtVerify throws if anything above fails
}
```

```javascript
// server/middleware/requireJwt.js
import { verifyAccessToken } from '../auth/jwt.js';

export async function requireJwt(req, res, next) {
  const token = req.cookies?.at ?? req.get('authorization')?.replace(/^Bearer /i, '');
  if (!token) return res.status(401).json({ error: 'unauthenticated', message: 'Not authenticated.' });
  try {
    const claims = await verifyAccessToken(token);
    req.auth = { userId: claims.sub, role: claims.role, version: claims.ver };
    next();
  } catch {
    res.status(401).json({ error: 'unauthenticated', message: 'Invalid or expired token.' });
  }
}
```

__The famous mistakes__ (the holes the best-practices document [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725) was written to close):

| Mistake | What happens | The fix |
|---|---|---|
| __`alg: none`__ | The standard allows "unsigned" tokens. Some libraries accepted a token whose header said `none` and skipped the signature | Accept only the algorithms you list |
| __Algorithm confusion__ | The server expects RS256 and holds a public key. An attacker sends an HS256 token signed using that __public__ key as if it were a secret, and a naive library verifies it | Fix the algorithm per key, never read it from the token |
| __Weak or leaked secret__ | An HS256 secret can be brute-forced offline from a single token | At least 32 random bytes, kept in a secret store, never in git |
| __Decode without verifying__ | Libraries often have `decode()` (reads, trusts nothing) and `verify()`. Using the first by mistake means believing anything | Always `verify`. Search your code for `decode` |
| __Skipping `exp`, `iss`, `aud`__ | Expired tokens, or tokens issued for another service, are accepted | Check all three |
| __Secrets in the payload__ | Anyone can read it (section 18) | Identifiers only |
| __Fetching keys from the token__ | A `jku` or `kid` header pointing to an attacker's URL or file path | Take keys from your own configuration or a fixed JWKS URL, never from the token |
| __Long-lived, no revocation__ | A stolen token works for weeks | Short access token plus a revocable refresh token (section 21) |
| __Trusting stale claims__ | The token says `role: admin`, but the user was demoted 5 minutes ago | Short lifetimes, or re-check the role from the database for sensitive actions |

__Rotating keys.__ Give each signing key an id (`kid` in the header) and verify against a set of keys. Publish public keys through a JWKS endpoint (asymmetric algorithms) or keep the old secret around until every token signed with it has expired. With a single `HS256` secret and no plan, rotating it logs everybody out, which is acceptable in an emergency and should be rehearsed.

__In any language:__ all libraries have the same shape: a verify call that takes the key, the __allowed algorithms__, the expected issuer and audience, and throws on any failure. Pass all of them, always, and treat "I couldn't verify it" as "reject".

---

### 20. Sessions vs JWT: choosing

Neither is "the modern one". They make different trade-offs:

| | Server-side session | JWT (stateless token) |
|---|---|---|
| What the client holds | A meaningless random id | The claims themselves, signed |
| Where the truth lives | A table on the server | In the token, protected by the signature |
| Needs a store on every request | Yes (one lookup) | No (just math) |
| Revoke one session instantly | __Yes__ | __No__, not without adding a denylist, a refresh table or a version check |
| Role or permission changes | Take effect on the next request | Take effect when the token expires, unless you re-check |
| Readable by the client | No | Yes, anyone can decode it |
| Size on the wire | About 43 bytes | Hundreds of bytes |
| Works across many services | Needs a shared store | Verified independently by each service |
| Complexity | Low | Higher: key management, refresh tokens, revocation |

__Be honest about "stateless".__ To make JWTs revocable you add a table of refresh tokens (section 21), a denylist, or a user version check (section 23). That is a store again. JWT does not remove the server's memory. It moves it from every request to the occasional refresh.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A{"Is your client a browser<br/>app talking to your own<br/>single back end?"} -- "Yes" --> B(["Use a server-side session<br/>in an HttpOnly cookie"])
    A -- "No" --> C{"Do many separate services<br/>or third parties have to<br/>trust the same login?"}
    C -- "Yes" --> D(["Use short-lived JWTs<br/>signed with asymmetric keys<br/>plus revocable refresh tokens"])
    C -- "No: mobile app or<br/>native client" --> E(["Use short-lived access tokens<br/>and refresh tokens kept in the<br/>platform's secure storage"])
```

__The guidance agrees.__ OWASP's JWT cheat sheet suggests asking whether JWTs are needed at all and using plain sessions when they are not. The IETF's best current practice for browser-based OAuth applications ([RFC 10017](https://www.rfc-editor.org/rfc/rfc10017.html)) lists three architectures in __decreasing order of security__, and the first is the __backend-for-frontend__: the browser holds only a session cookie, and the server holds any tokens and calls other services on its behalf (section 22).

For one application with one back end, a cookie plus a server-side session is simpler, safer and revocable. Reaching for JWT because it sounds modern is one of the most common mistakes in the field. JWT shines where its strengths are real: several services verifying one identity without calling it, mobile and native clients, and third-party APIs.

The remaining sections work with both: the cookie-session variant is the default in this tutorial's examples, and the next section shows the token-pair variant.

__In any language:__ the decision is architectural, not linguistic. The same question ("one back end or many services?") picks the same answer in every stack.

---

### 21. Access and refresh tokens, with rotation

When you do use JWTs, the standard answer to "a JWT cannot be revoked" is __two tokens__ with different jobs:

| | Access token | Refresh token |
|---|---|---|
| What it is | A short-lived JWT | A long-lived, random, opaque value |
| Lifetime | Minutes (5 to 15) | Days to weeks |
| Sent with | Every API request | Only to the refresh endpoint |
| Stored on the server | No | __Yes__, as a hash, so it can be revoked |
| If stolen | Dies within minutes | Dangerous. That is why it is rotated and tightly restricted |

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant A as API
    B->>A: POST /login
    A-->>B: Access token (10 min)<br/>and refresh token R1 (30 days)
    B->>A: GET /projects with the access token
    A-->>B: 200 OK
    Note over B,A: 10 minutes later the access token expires
    B->>A: GET /projects with the old token
    A-->>B: 401 Unauthorized
    B->>A: POST /refresh with R1
    A-->>B: New access token and new refresh token R2
    B->>A: GET /projects with the new token
    A-->>B: 200 OK
```

The revocation window now equals the access token's lifetime: delete a user's refresh tokens and, within minutes, they can no longer get new access tokens.

__Refresh token rotation.__ Each refresh token works __exactly once__. Using it returns a new access token and a __new__ refresh token, and the old one is marked as used. This turns theft into something detectable. All tokens descended from one login share a __family id__. If a token that was already used shows up again, one of two parties has an old copy: either the real user or a thief. The server cannot tell which, so it __revokes the whole family__, and both must log in again.

```mermaid
sequenceDiagram
    autonumber
    participant U as Real user
    participant T as Thief
    participant A as API
    Note over U,A: User logged in and holds R1
    T->>A: Presents a stolen copy of R1
    A-->>T: New pair, R1 is now spent, R2 issued
    U->>A: Later presents R1
    Note over A: R1 was already used,<br/>so someone replayed it
    A-->>U: 401 and the whole family<br/>including R2 is revoked
    T->>A: Presents R2
    A-->>T: 401 R2 is revoked
```

```javascript
// server/auth/refresh.js
import { randomUUID } from 'node:crypto';
import { query } from '../db.js';
import { newToken, sha256 } from './tokens.js';

const REFRESH_DAYS = 30;

async function insertRefreshToken(userId, familyId) {
  const token = newToken();
  await query(
    `INSERT INTO refresh_tokens (family_id, user_id, token_hash, expires_at)
     VALUES ($1, $2, $3, $4)`,
    [familyId, userId, sha256(token), new Date(Date.now() + REFRESH_DAYS * 86_400_000)]
  );
  return token;
}

// At login: a new family
export const startRefreshFamily = (userId) => insertRefreshToken(userId, randomUUID());

export async function rotateRefreshToken(presented) {
  const hash = sha256(presented);

  // Atomic: of two simultaneous requests with the same token, only one gets a row back
  const { rows } = await query(
    `UPDATE refresh_tokens SET used_at = now()
      WHERE token_hash = $1 AND used_at IS NULL AND revoked_at IS NULL AND expires_at > now()
      RETURNING user_id, family_id`,
    [hash]
  );
  if (rows[0]) {
    return { userId: rows[0].user_id, refreshToken: await insertRefreshToken(rows[0].user_id, rows[0].family_id) };
  }

  // Unusable. If it is a real token that was already spent, somebody replayed it
  const { rows: spent } = await query(
    `SELECT family_id FROM refresh_tokens WHERE token_hash = $1 AND used_at IS NOT NULL`,
    [hash]
  );
  if (spent[0]) await revokeFamily(spent[0].family_id);
  return null;
}

export const revokeFamily = (familyId) =>
  query(`UPDATE refresh_tokens SET revoked_at = now() WHERE family_id = $1 AND revoked_at IS NULL`, [familyId]);

export const revokeAllRefreshTokens = (userId) =>
  query(`UPDATE refresh_tokens SET revoked_at = now() WHERE user_id = $1 AND revoked_at IS NULL`, [userId]);
```

```javascript
// server/auth/authCookies.js
const isProd = process.env.NODE_ENV === 'production';
const base = { httpOnly: true, secure: isProd, sameSite: 'lax' };

export function setAuthCookies(res, accessToken, refreshToken) {
  res.cookie('at', accessToken, { ...base, path: '/', maxAge: 10 * 60 * 1000 });
  // The refresh token is sent ONLY to the refresh endpoint, never with ordinary requests
  res.cookie('rt', refreshToken, { ...base, path: '/api/auth/refresh', maxAge: 30 * 86_400_000 });
}

export function clearAuthCookies(res) {
  res.clearCookie('at', { ...base, path: '/' });
  res.clearCookie('rt', { ...base, path: '/api/auth/refresh' });
}
```

```javascript
// server/routes/auth.js (token variant of the refresh endpoint)
import { rotateRefreshToken } from '../auth/refresh.js';
import { setAuthCookies, clearAuthCookies } from '../auth/authCookies.js';
import { signAccessToken } from '../auth/jwt.js';

router.post('/refresh', async (req, res) => {
  const presented = req.cookies?.rt;
  const result = typeof presented === 'string' ? await rotateRefreshToken(presented) : null;
  if (!result) {
    clearAuthCookies(res);
    return res.status(401).json({ error: 'Please sign in again.' });
  }
  const { rows } = await query(
    `SELECT id, email, role, token_version FROM users WHERE id = $1 AND disabled_at IS NULL`,
    [result.userId]
  );
  if (!rows[0]) { clearAuthCookies(res); return res.status(401).end(); }
  setAuthCookies(res, await signAccessToken(rows[0]), result.refreshToken);
  res.json({ user: toPublicUser(rows[0]) });
});
```

__Details that matter:__

- The refresh cookie has `Path=/api/auth/refresh`, so the browser attaches it to that one endpoint only. A bug elsewhere cannot leak it, and every ordinary request stays small.
- __Refresh from a loading tab:__ two browser tabs (or two parallel requests) can try to refresh the same token at once, and the second one looks like a replay. The client should refresh through a __single in-flight promise__ (section 52). Some servers also accept the previous token for a few seconds after rotation (a short grace window) to absorb legitimate races.
- __Absolute lifetime:__ you can cap a family's total life (say 30 days since login) by copying the family's original `expires_at` forward instead of resetting it.
- __Bind to the user:__ always reload the user on refresh, so a disabled user or changed role is noticed.
- On mobile and native clients, the same pair works through the `Authorization: Bearer` header, with the refresh token in the platform's secure storage (Keychain on iOS, Keystore on Android).

__In any language:__ a short signed access token, a long random refresh token stored as a hash, one use per refresh, a family id, and a family-wide revoke on reuse. This is the pattern in the OAuth 2.0 Security Best Current Practice ([RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html)).

---

### 22. Where the browser keeps credentials

If your front end holds a token, where should it live? Each place trades one attack for another:

| Place | XSS (an attacker's script runs in your page) | CSRF (another site makes the browser send a request) |
|---|---|---|
| `localStorage` / `sessionStorage` | The script can __read and steal__ the token, and use it from anywhere, for as long as it is valid | Not affected: the browser never sends it by itself |
| JavaScript variable in memory | A script can still read it while the page is open, but it vanishes on reload and is harder to find | Not affected |
| `HttpOnly` cookie | The script __cannot read__ the cookie. It can still make requests that carry it, while the page is open | The browser sends it automatically, so it needs `SameSite` and an `Origin` check (section 33) |

Read that last cell carefully. `HttpOnly` does not stop XSS from __acting as the user__ while the victim has the page open. It stops the script from __taking the credential away__ and using it later, elsewhere. That is a large difference: it turns a permanent compromise into a temporary one. That is why OWASP and the IETF advise keeping tokens out of web storage and using `HttpOnly; Secure; SameSite` cookies.

__The backend-for-frontend (BFF) pattern.__ If your application also has to call third-party APIs with OAuth tokens (a calendar, a payments API), do not hand those tokens to the browser at all. Let your own server keep them:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    B["Browser<br/>React app<br/>holds only an<br/>HttpOnly session cookie"] -- "cookie" --> BFF["Your back end<br/>session lookup"]
    BFF -- "access token<br/>kept server-side" --> API1["Third-party API"]
    BFF -- "internal call" --> API2["Your other services"]
```

The browser never sees a token, so there is nothing for XSS to steal. It is the first and most secure of the three architectures described in RFC 10017, and it is what the cookie-session approach of section 15 already is.

__Recommendation, in order of preference:__

1. __Server-side session in an `HttpOnly; Secure; SameSite` cookie__ (the default in this tutorial).
2. __A BFF__ when third-party tokens are involved.
3. __Tokens in `HttpOnly` cookies__ (section 21's variant).
4. __Access token in memory__ plus a refresh token in an `HttpOnly` cookie, when browser JavaScript must call a separate API directly.
5. __`localStorage`__: avoid for credentials. If you cannot, make the token very short-lived and invest heavily in preventing XSS (section 34).

__In any language:__ this is about browsers. Native mobile and desktop apps have their own secure stores (Keychain, Keystore, Credential Manager). Never store tokens in plain preferences or files.

---

### 23. Logout, revocation and "sign out everywhere"

Logging out sounds trivial and is frequently implemented wrongly: deleting the cookie in the browser while the session stays valid on the server. Anyone who copied that cookie still has access. A real logout does __all__ of this:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    L(["User clicks Log out"]) --> A["Delete the session row<br/>on the server"]
    L --> B["Revoke the refresh-token<br/>family, if you use tokens"]
    L --> C["Clear the cookies<br/>in the browser"]
    L --> D["Clear client state:<br/>React context and caches"]
    A --> E(["Old cookie is now useless,<br/>even if someone copied it"])
    B --> E
```

__The access-token problem.__ A JWT access token has no server record, so it stays valid until it expires, even after logout. Your options, from simplest to most precise:

| Technique | How it works | Cost |
|---|---|---|
| __Short expiry__ | 5 to 15 minutes. Do nothing else | Cheapest. The window is the token's lifetime |
| __User token version__ | The token carries `ver`. Each user has `users.token_version`. Changing the version invalidates every token of that user | One cached lookup per request |
| __Denylist by `jti`__ | Store the ids of revoked tokens until they would have expired anyway (Redis with a TTL) | A lookup per request, a small store |
| __Server-side sessions__ | There is no such problem: delete the row | One lookup per request, which you already do |

This is the version check, built on the `token_version` column from section 7:

```javascript
// stricter version of server/middleware/requireJwt.js
import { verifyAccessToken } from '../auth/jwt.js';
import { query } from '../db.js';

export async function requireJwt(req, res, next) {
  const token = req.cookies?.at ?? req.get('authorization')?.replace(/^Bearer /i, '');
  if (!token) return res.status(401).json({ error: 'unauthenticated', message: 'Not authenticated.' });
  try {
    const claims = await verifyAccessToken(token);
    const { rows } = await query(
      `SELECT id, email, role, token_version FROM users WHERE id = $1 AND disabled_at IS NULL`,
      [claims.sub]
    );
    // A bumped version (logout everywhere, password change) kills every older token
    if (!rows[0] || rows[0].token_version !== claims.ver) throw new Error('revoked');
    req.user = rows[0];
    next();
  } catch {
    res.status(401).json({ error: 'unauthenticated', message: 'Invalid or expired token.' });
  }
}
```

__Logout this device, logout everywhere, and an "active sessions" page.__ First, one helper that ends everything a user has. It is reused by password changes and resets (sections 27 and 31):

```javascript
// server/auth/revocation.js
import { query } from '../db.js';

// `run` lets callers include it in a database transaction
export async function endAllSessions(userId, run = query) {
  await run('DELETE FROM sessions WHERE user_id = $1', [userId]);
  await run('UPDATE refresh_tokens SET revoked_at = now() WHERE user_id = $1 AND revoked_at IS NULL', [userId]);
  await run('UPDATE users SET token_version = token_version + 1 WHERE id = $1', [userId]); // cuts off JWTs
}
```

Then the routes:

```javascript
// server/routes/sessions.js
import { Router } from 'express';
import { query } from '../db.js';
import { requireAuth } from '../middleware/requireAuth.js';
import { SESSION_COOKIE, cookieOptions } from '../auth/sessions.js';
import { endAllSessions } from '../auth/revocation.js';

export const router = Router();
router.use(requireAuth);

// "Log out" for this device is POST /logout from section 13.

// Every device, including this one. Use after a password change or "I lost my phone"
router.post('/logout-all', async (req, res) => {
  await endAllSessions(req.user.id);
  res.clearCookie(SESSION_COOKIE, cookieOptions);
  res.status(204).end();
});

// "Where am I signed in?"
router.get('/sessions', async (req, res) => {
  const { rows } = await query(
    `SELECT id_hash, created_at, last_seen_at, ip, user_agent FROM sessions
      WHERE user_id = $1 AND expires_at > now() ORDER BY last_seen_at DESC`,
    [req.user.id]
  );
  res.json({
    sessions: rows.map((s) => ({
      id: s.id_hash.slice(0, 16),               // an opaque handle, not the whole hash
      current: s.id_hash === req.sessionId,
      lastSeenAt: s.last_seen_at, ip: s.ip, userAgent: s.user_agent,
    })),
  });
});

// Sign out ONE other device. The user_id condition is what prevents someone from
// ending other people's sessions by guessing ids (section 47)
router.delete('/sessions/:id', async (req, res) => {
  await query(
    `DELETE FROM sessions WHERE user_id = $1 AND left(id_hash, 16) = $2`,
    [req.user.id, req.params.id]
  );
  res.status(204).end();
});
```

__When should sessions be revoked automatically?__ After a __password change or reset__, after enabling or removing MFA, after an email change, when an account is disabled, when an admin changes a user's role downward, and when you detect suspicious activity (a refresh-token replay, for instance). Many sites offer "keep me signed in on this device" while ending the others.

__On the front end__, a logout must also forget everything the previous user could see: reset the auth context, and clear any data caches (React Query, SWR, Redux). Otherwise the next person on a shared computer may see the previous user's data in the page for a moment. Use `POST`, not `GET`, for logout, so that a link or image tag on another site cannot sign people out (a minor but real nuisance, and a CSRF vector).

__In any language:__ delete the server-side record, revoke refresh tokens, clear the cookie, and have a way (short expiry, a version number, or a denylist) to cut off signed tokens that cannot be deleted. Offer "sign out everywhere" and trigger it automatically on credential changes.

---

## Part 4: Password recovery (the "Forgot password?" workflow)

### 24. The forgot-password workflow: the big picture

Every login system eventually needs this screen, because people forget passwords. The common design is the one you have used a hundred times: type your email, receive a link, choose a new password. It looks simple, but think about what it really is: __a second way to log in__, one that proves identity by __control of an email inbox__ instead of a password. If it is built carelessly, the strongest password hashing in the world is irrelevant, because an attacker simply resets the password instead of guessing it.

Here is the complete flow that Part 4 builds, step by step:

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant R as React app
    participant A as API
    participant M as Email service
    U->>R: Clicks Forgot password
    R->>A: POST /password/forgot with the email
    A-->>R: 202 Same answer for every email
    Note right of A: In the background:<br/>find the user,<br/>store the token hash
    A->>M: Send the reset email
    M-->>U: Email with a reset link
    U->>R: Opens /reset-password?token=...
    R->>A: POST /password/reset/validate
    A-->>R: Token is still valid
    U->>R: Types the new password twice
    R->>A: POST /password/reset
    Note right of A: One transaction:<br/>use the token, save the<br/>new hash, end all sessions
    A->>M: Send a password changed notice
    A-->>R: 200 OK
    R-->>U: Redirect to the login page
```

__The principles behind every step__ (they come from the OWASP Forgot Password Cheat Sheet, and each one closes a real attack):

| Principle | Why |
|---|---|
| __The same answer for every email__, in the same time | Otherwise the form tells attackers which emails have accounts (section 25) |
| __A random, single-use, short-lived token__, stored only as a hash | A guessable or reusable token is a master key (sections 11 and 26) |
| __Send the link only to the address on file__, through a side channel | Never show the link or token in the browser, and never let the request choose where it goes |
| __The link host comes from configuration__ | Not from the `Host` header, which an attacker controls (section 30) |
| __Opening the link changes nothing.__ The `POST` that sets the new password consumes the token | Email scanners that follow links must not burn or abuse it (section 27) |
| __The reset page must not leak the token__ | No `Referer`, no analytics, remove it from the address bar (section 27) |
| __After the reset, end all sessions and send a notification__ | An attacker who already had access must be thrown out, and the owner must hear about it (section 28) |
| __Never lock the account__ because someone asked for a reset | Otherwise anyone can lock anyone out |
| __MFA stays on__ | A password reset must not become a way around the second factor (section 28) |
| __Rate-limit__ every endpoint | Email bombing and token guessing both need volume (section 25) |

__What does the forgot endpoint do for each kind of account?__ The visitor always sees the same message, but behind the scenes the cases differ:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A(["POST /password/forgot<br/>valid email format"]) --> B["Answer 202 right away<br/>same text for everyone"]
    B --> C{"Account exists<br/>and is not disabled?"}
    C -- "No" --> C1["Do nothing<br/>(optionally email<br/>'no account found')"]
    C -- "Yes" --> D{"Throttled for<br/>this address?"}
    D -- "Yes" --> D1["Silently send nothing"]
    D -- "No" --> E{"Has a password?"}
    E -- "Yes" --> F["Create the token<br/>Email the reset link"]
    E -- "No: passkey or<br/>social login only" --> G["Email: sign in with Google,<br/>or set a password<br/>with this link"]
```

A few edge cases deserve a decision on day one:

- __Unverified accounts.__ A successful reset proves that the person controls the inbox, so it can also mark the email as verified.
- __Accounts without a password__ (created through Google or a passkey) can use the same flow to __add__ a password, or you can tell them which method they used.
- __Accounts that do not exist.__ Do nothing, or send a short "there is no account for this address" email. The second spares people who typed the wrong address and wonder why nothing arrived, and it reveals nothing to someone who does not control that inbox.
- __Disabled accounts__ get no email. (Do not reveal that either.)

__In any language:__ the flow and the principles are identical in every stack. Frameworks such as Django, Laravel, Rails (Devise) and ASP.NET Identity ship a password-reset flow, and the principles above are a checklist to audit it against.

---

### 25. Step 1: requesting the reset

The request endpoint is the part of the flow that anyone, logged in or not, can call with any email they like. That makes it an __oracle__ (does this account exist?), a __spam cannon__ (send a victim 500 emails), and a __token lottery__ ticket machine, unless you design against each.

The cleverest defense against enumeration is also the simplest: __answer first, work afterward.__ Because the response is sent before the server looks anything up, its content and its timing are identical for every input.

```javascript
// server/routes/password.js (request a reset)
import { Router } from 'express';
import { query } from '../db.js';
import { issueToken } from '../auth/tokens.js';
import { queueEmail } from '../auth/mailer.js';
import { passwordResetEmail, setPasswordEmail } from '../auth/emails.js';
import { normalizeEmail, isValidEmail } from './auth.js';
import { createLimiter } from '../auth/rateLimit.js';   // section 32
import { audit } from '../audit.js';

export const router = Router();

const forgotLimiterByIp = createLimiter({ windowMs: 15 * 60_000, max: 10 });
const forgotLimiterByEmail = createLimiter({ windowMs: 60 * 60_000, max: 3 });

router.post('/password/forgot', async (req, res) => {
  const email = normalizeEmail(req.body?.email);

  // A malformed address says nothing about any account, so it may get its own answer
  if (!isValidEmail(email)) {
    return res.status(400).json({ error: 'Enter a valid email address.' });
  }
  // Per-IP limiting may be visible (it says nothing about accounts)
  if (!forgotLimiterByIp.allow(req.ip)) {
    return res.status(429).json({ error: 'Too many requests. Try again later.' });
  }

  // Answer FIRST. Same body, same time, whatever happens next
  res.status(202).json({
    message: 'If an account exists for that address, we sent a link to reset the password.',
  });

  processResetRequest(email, req).catch((err) => console.error('reset request failed:', err.message));
});

async function processResetRequest(email, req) {
  // Per-address limiting must be SILENT, otherwise it would reveal that the account exists
  if (!forgotLimiterByEmail.allow(email)) return;

  const { rows } = await query(
    `SELECT id, password_hash, disabled_at FROM users WHERE lower(email) = $1`,
    [email]
  );
  const user = rows[0];
  if (!user || user.disabled_at) return;

  const token = await issueToken(user.id, 'reset_password', 30); // 30 minutes
  queueEmail(
    user.password_hash
      ? passwordResetEmail(email, token)
      : setPasswordEmail(email, token) // social or passkey-only account (see below)
  );
  await audit('password_reset_requested', { userId: user.id, req });
}
```

__Why it is built this way:__

- __`res.status(202)` comes first.__ A 200 ms database lookup for real accounts and a 2 ms miss for unknown ones would be measurable. Answering first removes the signal entirely. (On serverless platforms that freeze the process after the response, push the work onto a queue instead of running it after `res.json`.)
- __Two throttles, two behaviors.__ The per-IP limit may show a 429, because it reveals nothing about accounts. The per-email limit must stay __silent__: if the 4th request for `ana@example.com` returned an error but the 4th for `nobody@example.com` did not, you would have rebuilt the oracle. Silently dropping extra requests also stops an attacker from using your server to flood a victim's inbox.
- __No account locking.__ OWASP is explicit: accounts must not be locked in response to a forgot-password attack, because that lets anyone deny access to a known user.
- __`issueToken` invalidates the previous link__, so asking twice never leaves two valid links around.
- __Normalization__ (`normalizeEmail`) means `Ana@Example.com ` finds the same account as `ana@example.com`.
- __The token is never returned in the HTTP response.__ A "helpful" debug field with the link in it is the single most common reset vulnerability found in the wild. It exists only in the email.

The page in React. It always shows the same confirmation, and never says whether the address exists:

```jsx
// client/src/pages/ForgotPasswordPage.jsx
import { useState } from 'react';
import { Link } from 'react-router';
import { api } from '../api/http';

export default function ForgotPasswordPage() {
  const [email, setEmail] = useState('');
  const [sent, setSent] = useState(false);
  const [error, setError] = useState('');
  const [busy, setBusy] = useState(false);

  async function onSubmit(event) {
    event.preventDefault();
    setBusy(true);
    setError('');
    try {
      await api('/api/auth/password/forgot', { method: 'POST', body: { email } });
      setSent(true);
    } catch (err) {
      setError(err.status === 429
        ? 'Too many requests. Please wait a few minutes and try again.'
        : 'Enter a valid email address.');
    } finally {
      setBusy(false);
    }
  }

  if (sent) {
    return (
      <section role="status">
        <h1>Check your email</h1>
        <p>
          If an account exists for <strong>{email}</strong>, we sent a link to reset the password.
          It expires in 30 minutes.
        </p>
        <p>
          Nothing arrived? Check your spam folder, or{' '}
          <button type="button" onClick={() => setSent(false)}>try again</button>.
        </p>
        <p><Link to="/login">Back to sign in</Link></p>
      </section>
    );
  }

  return (
    <form onSubmit={onSubmit} noValidate>
      <h1>Forgot your password?</h1>
      <p>Enter your email and we will send you a link to choose a new one.</p>
      {error && <p role="alert">{error}</p>}

      <label htmlFor="email">Email</label>
      <input
        id="email" type="email" inputMode="email" autoComplete="email"
        autoCapitalize="none" spellCheck={false} required autoFocus
        value={email} onChange={(e) => setEmail(e.target.value)}
      />
      <button type="submit" disabled={busy}>{busy ? 'Sending...' : 'Send reset link'}</button>
      <p><Link to="/login">Back to sign in</Link></p>
    </form>
  );
}
```

Notice the wording: __"If an account exists..."__ This phrasing is honest for everyone and gives away nothing. A line that says "We sent an email to ana@example.com" would be false for addresses without an account, and a line that says "No account found" would be an oracle.

__In any language:__ validate the format only, answer first with a fixed message, work in the background or on a queue, throttle per IP visibly and per account silently, never lock the account, never return the token.

---

### 26. Step 2: the reset token and the email

The token is the key to the account for the next half hour, so it follows every rule of section 11:

| Property | Choice |
|---|---|
| Randomness | 32 bytes from `crypto.randomBytes` (256 bits), written as 43 URL-safe characters |
| Storage | Only `SHA-256(token)`, in `auth_tokens` with the purpose `reset_password` |
| Lifetime | 30 minutes |
| Use | Once. Consumed atomically |
| Quantity | One live token per user. A new request replaces the old one |

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    R["32 random bytes<br/>from the OS"] --> T["Token<br/>q3F7...k2Zw"]
    T -- "inside the link" --> E["Email<br/>sent to the user"]
    T -- "SHA-256" --> H["Token hash"]
    H --> DB[("auth_tokens<br/>hash, user, purpose,<br/>expires_at, used_at")]
    E -. "user opens the link<br/>later" .-> V["API hashes the token<br/>it receives and looks<br/>for a matching row"]
    DB -.-> V
```

Even if someone reads the whole database, they find hashes. Only the person who received the email has a working token.

__The email.__ This is the one message the user is waiting for, probably annoyed, possibly on their phone. It must be clear and safe:

```javascript
// server/auth/emails.js
// The base URL comes from configuration, NEVER from the request (section 30)
const APP_URL = process.env.APP_URL ?? 'http://localhost:5173';

const escapeHtml = (s) =>
  String(s).replace(/[&<>"']/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' })[c]);

const link = (path, token) => `${APP_URL}${path}?token=${encodeURIComponent(token)}`;

export function passwordResetEmail(to, token) {
  const url = link('/reset-password', token);
  return {
    to,
    subject: 'Reset your password',
    text: [
      'Someone asked to reset the password for your account.',
      '',
      'To choose a new password, open this link within 30 minutes:',
      url,
      '',
      'If you did not ask for this, you can ignore this email. Your password will not change.',
    ].join('\n'),
    html: `
      <p>Someone asked to reset the password for your account.</p>
      <p><a href="${escapeHtml(url)}">Choose a new password</a></p>
      <p>This link works once and expires in 30 minutes.</p>
      <p>If you did not ask for this, you can ignore this email. Your password will not change.</p>`,
  };
}

export const verificationEmail = (to, token) => ({
  to,
  subject: 'Confirm your email address',
  text: `Welcome! Confirm your email address within 24 hours:\n${link('/verify-email', token)}`,
  html: `<p>Welcome!</p><p><a href="${escapeHtml(link('/verify-email', token))}">Confirm your email address</a></p>`,
});

export const alreadyRegisteredEmail = (to) => ({
  to,
  subject: 'You already have an account',
  text: `Someone tried to create an account with this address, but one already exists.\nSign in: ${APP_URL}/login\nForgot your password: ${APP_URL}/forgot-password\nIf this was not you, no action is needed.`,
  html: `<p>Someone tried to create an account with this address, but one already exists.</p><p><a href="${APP_URL}/login">Sign in</a> or <a href="${APP_URL}/forgot-password">reset your password</a>. If this was not you, no action is needed.</p>`,
});

// For accounts that never had a password (Google or passkey only)
export const setPasswordEmail = (to, token) => ({
  to,
  subject: 'Set a password for your account',
  text: `You asked to reset a password, but your account signs in without one.\nYou can keep using your usual sign-in method, or add a password here (valid for 30 minutes):\n${link('/reset-password', token)}`,
  html: `<p>You asked to reset a password, but your account signs in without one.</p><p>You can keep using your usual sign-in method, or <a href="${escapeHtml(link('/reset-password', token))}">add a password</a> (valid for 30 minutes).</p>`,
});

export const passwordChangedEmail = (to) => ({
  to,
  subject: 'Your password was changed',
  text: `The password for your account was just changed.\nIf this was you, there is nothing to do.\nIf it was not, reset your password immediately and contact support:\n${APP_URL}/forgot-password`,
  html: `<p>The password for your account was just changed.</p><p>If this was you, there is nothing to do. If it was not, <a href="${APP_URL}/forgot-password">reset your password</a> immediately and contact support.</p>`,
});
```

__Rules for authentication emails:__

- __One purpose, one call to action.__ Say what happened, give one link, say how long it works, and say what to do if it was not the recipient.
- __Never include a password__, new or old, and never the token anywhere except in the link.
- __Provide plain text and HTML.__ Some clients and spam filters prefer it, and it is accessible.
- __Turn off click and open tracking__ for these messages in your email provider. Tracking rewrites the link through the provider's domain, which sends your token to a third party and sometimes breaks it.
- __Escape everything that is not fixed text__ before it goes into the HTML. Names and addresses are user input. An unescaped value can inject links into a message that looks legitimate.
- __Do not trust the sender name for security.__ Teach your users that your emails never ask for a password. They only carry a link to your own domain.
- __The link should be short-lived and obvious__: the subject says "Reset your password", the body repeats the expiry.

Ps. A six-digit __code__ typed into the page is an alternative to a link. It is friendlier on a phone where the email app and the browser are different apps, but six digits have only a million possibilities, so it __must__ expire within minutes and allow only a handful of attempts before it is invalidated (section 40). A long random token in a link needs no such limit.

__In any language:__ build the link from configuration, generate and store the token as in section 11, send both text and HTML, and keep the message minimal. Escaping is the template engine's job: use one that escapes by default (Jinja2, Razor, Twig, ERB, Thymeleaf all do).

---

### 27. Step 3: the reset page and setting the new password

The user clicks the link and lands on `https://app.example.com/reset-password?token=...`. This page is where the token is most exposed, and where the new password is created. The page has to:

1. __Take the token out of the URL immediately__, so it does not stay in the address bar, browser history, a screenshot or the `Referer` of anything the page loads.
2. __Check the token without using it__, so the user learns "this link has expired" before typing a new password.
3. Ask for the new password __twice__ and apply the __same policy__ as sign-up (section 10).
4. Send the token and the password together in one `POST` that __consumes the token__.

```mermaid
stateDiagram-v2
    [*] --> Checking: page opens and the token<br/>is removed from the URL
    Checking --> Ready: the token is valid
    Checking --> Invalid: expired, used or unknown
    Ready --> Ready: password rejected,<br/>user tries again
    Ready --> Done: password saved
    Ready --> Invalid: token used meanwhile
    Invalid --> [*]: offer to request a new link
    Done --> [*]: redirect to login
```

__Why opening the link must not consume the token.__ Many organizations run security gateways that open every link in incoming email to scan it. If your link changed the account on `GET`, the scanner would consume the token before the person ever saw the email, and they would see "this link has already been used". In this design the `GET` only loads your React app. The token is spent by the `POST` that carries the new password.

The server has two endpoints: one read-only check, and one that does the work in a __single database transaction__, so a crash halfway can never leave a spent token and an unchanged password, or the reverse.

```javascript
// server/db.js (continued): a transaction helper
export async function withTransaction(work) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    const result = await work((text, params) => client.query(text, params)); // `run` for this transaction
    await client.query('COMMIT');
    return result;
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}
```

```javascript
// server/routes/password.js (set the new password)
import { withTransaction } from '../db.js';
import { peekToken, consumeToken } from '../auth/tokens.js';
import { checkPassword, hashPassword } from '../auth/passwords.js';
import { endAllSessions } from '../auth/revocation.js';
import { passwordChangedEmail } from '../auth/emails.js';

const resetLimiter = createLimiter({ windowMs: 15 * 60_000, max: 20 });
const limit = (limiter) => (req, res, next) =>
  limiter.allow(req.ip) ? next() : res.status(429).json({ error: 'Too many requests. Try again later.' });

// Read-only: "is this link still good?"
router.post('/password/reset/validate', limit(resetLimiter), async (req, res) => {
  const token = typeof req.body?.token === 'string' ? req.body.token : '';
  if (!(await peekToken(token, 'reset_password'))) {
    return res.status(400).json({ error: 'invalid_token' });
  }
  res.json({ ok: true });
});

router.post('/password/reset', limit(resetLimiter), async (req, res) => {
  const token = typeof req.body?.token === 'string' ? req.body.token : '';
  const password = req.body?.password;

  // 1. Cheap checks first, without spending the token
  const userId = await peekToken(token, 'reset_password');
  if (!userId) return res.status(400).json({ error: 'invalid_token' });

  const { rows } = await query('SELECT email FROM users WHERE id = $1', [userId]);
  const problems = await checkPassword(password, { email: rows[0].email });
  if (problems.length > 0) {
    return res.status(400).json({ error: 'weak_password', problems });
  }

  // 2. The slow hash happens OUTSIDE the transaction, so no database lock is held meanwhile
  const passwordHash = await hashPassword(password);

  // 3. Everything that must succeed together
  const resetUserId = await withTransaction(async (run) => {
    const id = await consumeToken(token, 'reset_password', run); // atomic: only one request can win
    if (!id) return null;                                        // someone used the link a moment ago
    await run(
      `UPDATE users
          SET password_hash = $1,
              email_verified_at = COALESCE(email_verified_at, now()),  -- proving the inbox counts
              updated_at = now()
        WHERE id = $2`,
      [passwordHash, id]
    );
    await endAllSessions(id, run);                                   // see section 28
    await run(`DELETE FROM auth_tokens WHERE user_id = $1 AND used_at IS NULL`, [id]);
    return id;
  });
  if (!resetUserId) return res.status(400).json({ error: 'invalid_token' });

  await audit('password_reset_completed', { userId: resetUserId, req });
  queueEmail(passwordChangedEmail(rows[0].email));
  res.json({ ok: true });
});
```

The reset page in React:

```jsx
// client/src/pages/ResetPasswordPage.jsx
import { useEffect, useRef, useState } from 'react';
import { Link, useNavigate } from 'react-router';
import { api } from '../api/http';

export default function ResetPasswordPage() {
  const navigate = useNavigate();
  const token = useRef(null);              // the token lives only in memory
  const started = useRef(false);           // StrictMode runs effects twice in development
  const [status, setStatus] = useState('checking'); // 'checking' | 'ready' | 'invalid'
  const [password, setPassword] = useState('');
  const [confirm, setConfirm] = useState('');
  const [problems, setProblems] = useState([]);
  const [busy, setBusy] = useState(false);

  useEffect(() => {
    if (started.current) return;
    started.current = true;

    token.current = new URLSearchParams(window.location.search).get('token');
    // Remove the token from the address bar and from the history entry right away
    window.history.replaceState(null, '', window.location.pathname);

    if (!token.current) return setStatus('invalid');
    api('/api/auth/password/reset/validate', { method: 'POST', body: { token: token.current } })
      .then(() => setStatus('ready'))
      .catch(() => setStatus('invalid'));
  }, []);

  async function onSubmit(event) {
    event.preventDefault();
    setProblems([]);
    if (password !== confirm) return setProblems(['The two passwords do not match.']);

    setBusy(true);
    try {
      await api('/api/auth/password/reset', {
        method: 'POST',
        body: { token: token.current, password },
      });
      token.current = null;
      // Do not sign the user in automatically: they log in with the new password
      navigate('/login', { replace: true, state: { notice: 'Password updated. Sign in with your new password.' } });
    } catch (err) {
      if (err.code === 'invalid_token') setStatus('invalid');
      else setProblems(err.problems ?? [err.message]);
    } finally {
      setBusy(false);
    }
  }

  if (status === 'checking') return <p role="status">Checking your link...</p>;
  if (status === 'invalid') {
    return (
      <section role="alert">
        <h1>This link has expired or was already used</h1>
        <p><Link to="/forgot-password">Request a new link</Link></p>
      </section>
    );
  }

  return (
    <form onSubmit={onSubmit} noValidate>
      <h1>Choose a new password</h1>

      <label htmlFor="password">New password</label>
      <input
        id="password" type="password" autoComplete="new-password" required
        aria-describedby="password-help"
        value={password} onChange={(e) => setPassword(e.target.value)}
      />
      <p id="password-help">At least 15 characters. A passphrase of a few unrelated words works well.</p>

      <label htmlFor="confirm">Repeat the new password</label>
      <input
        id="confirm" type="password" autoComplete="new-password" required
        value={confirm} onChange={(e) => setConfirm(e.target.value)}
      />

      {problems.length > 0 && <ul role="alert">{problems.map((p) => <li key={p}>{p}</li>)}</ul>}
      <button type="submit" disabled={busy}>{busy ? 'Saving...' : 'Save new password'}</button>
    </form>
  );
}
```

__Hardening the page itself:__

- __`Referrer-Policy: no-referrer`__ on the response (Helmet sets this by default, section 34), so no request this page makes can reveal the URL.
- __`Cache-Control: no-store`__ so proxies and the back button do not keep the page.
- __No third-party scripts__ (analytics, chat widgets, ad pixels) on this route. They run with full access to the page and would see the token before you removed it.
- __Optional, stronger:__ put the token in the URL __fragment__ (`/reset-password#token=...`) instead of the query string. Browsers never send the fragment to any server, so it cannot appear in your CDN's access logs or a `Referer`. The React page then reads `window.location.hash`. The trade-off is that server-rendered pages cannot see it. Query-string links, as above, remain the most common choice, and the OWASP cheat sheet describes them.

__Why the "repeat the password" field?__ A typo here, with no way to see what was typed, locks the person out of the account they just recovered. (Offering a show/hide toggle, as in section 14, is an equally valid alternative.)

__In any language:__ read the token, remove it from the URL, validate read-only, then do one transactional write that consumes the token and changes the password. Check the policy and hash the password before opening the transaction.

---

### 28. Step 4: after the reset

Setting the new password is not the end. The moment after is when you clean up, because the reset might have been exactly what an attacker wanted, or exactly what a worried owner needs to push an attacker out. The reset transaction of section 27 does the following, and each item has a reason:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A(["Valid token and<br/>acceptable password"]) --> B["One database transaction"]
    B --> C["Mark the token used<br/>and delete the user's other<br/>unused tokens"]
    B --> D["Save the new password hash<br/>Mark the email verified"]
    B --> E["End every session<br/>Revoke every refresh token<br/>Bump token_version"]
    C --> F{"Committed?"}
    D --> F
    E --> F
    F -- "Yes" --> G["Write the audit entry"]
    G --> H["Send the<br/>'password changed' email"]
    H --> I(["Redirect to login<br/>No automatic sign-in"])
    F -- "No" --> J(["Nothing changed:<br/>the link still works"])
```

| Step | Why |
|---|---|
| __Token marked as used__, and the user's other outstanding tokens deleted | A leaked or intercepted link must not be usable again. A pending magic link or older reset must not survive |
| __All sessions ended__ and all refresh tokens revoked | The reason people reset a password is often "someone else may have it". If the attacker's session survives the reset, the reset changed nothing |
| __`token_version` bumped__ | Cuts off JWT access tokens that cannot be deleted (section 23) |
| __Email marked as verified__ | They just proved they control the inbox |
| __Audit entry__ | Part of the account's history (section 54) |
| __"Your password was changed" email__ | If the owner did not do this, this email is their alarm. It is often the only one they get. Never include the password |
| __No automatic sign-in__ | OWASP recommends sending the user to the normal login. Automatic login adds a second path to authentication that has to be secured, and it would skip MFA |
| __MFA stays active__ | A password reset must __never__ disable or bypass a second factor. Otherwise the weakest door (email) opens the strongest lock |

__Account recovery after a suspected compromise__ is bigger than a password reset. An attacker who had access may also have changed the recovery email, added their own passkey or authenticator, or created API keys. When a user says "my account was hacked", the reset email is only the first step. The recovery review should also:

- ask the verified owner to review __recovery email, phone, MFA methods, passkeys and API keys__, and remove anything unfamiliar
- __not restore__ a recovery address that was replaced recently without independent proof (it may have been replaced by the attacker)
- __notify every address on record__, including previous ones for a period
- invalidate outstanding reset links and codes, which the transaction above already does

__Notifications for related events__ follow the same pattern (section 54): email on a new-device login, on a password change, on an email change, on MFA being enabled or disabled, on a new passkey. They cost little, they make attacks visible, and they are what real users notice first.

__In any language:__ do the cleanup in the same transaction as the password change, end every session, keep MFA, notify the owner, do not auto-login, and give the user clear next steps in the email.

---

### 29. Sending emails reliably

Password recovery depends entirely on email arriving. A reset message that lands in spam is a locked account and a support ticket. Reliable delivery is an engineering topic of its own, and these are the essentials.

__Use a transactional email provider__ (Amazon SES, Postmark, SendGrid, Mailgun, Resend, Brevo, or your organization's authenticated SMTP relay) rather than sending directly from your web server. Providers maintain sender reputation, handle retries, expose bounce and complaint data, and give you the DNS records you need.

__Prove the mail is really yours.__ Three DNS-based standards tell receiving servers that a message claiming to be from `example.com` is genuine. Without them, authentication mail goes to spam or is rejected:

| Standard | What it does | What you publish |
|---|---|---|
| __SPF__ | Lists the servers allowed to send mail for your domain | A `TXT` record naming your provider |
| __DKIM__ | A cryptographic signature on each message, verifiable with your public key | A `TXT` record with the public key (your provider generates the pair) |
| __DMARC__ | Tells receivers what to do when SPF/DKIM fail, and where to send reports | A `TXT` record on `_dmarc.example.com`, starting with `p=none` and moving to `quarantine` or `reject` |

__Good habits:__

- __Send authentication mail from a dedicated subdomain__ (for example `mail.example.com`), separate from marketing mail, so a promotional campaign's spam complaints cannot damage the deliverability of password resets.
- __Keep the sender stable__ (`Example <no-reply@mail.example.com>`) and the subject plain and familiar.
- __Disable link and open tracking__ for authentication mail (section 26).
- __Handle bounces and complaints.__ Providers can call a webhook when an address is undeliverable. Stop sending to it, and consider showing the user that their email may be wrong.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    API["API"] -- "enqueue" --> Q[("Queue")]
    Q --> W["Worker<br/>sends, retries"]
    W --> P["Email<br/>provider"]
    P --> I["Recipient's<br/>inbox"]
    P -. "bounces" .-> API
```

The API puts the message on a queue and moves on. A worker sends it and retries on failure, and the provider reports bounces and complaints back through webhooks. __Never make the user's request wait for the mail server.__ SMTP can take seconds or fail. Put the message on a queue and let a worker send it with retries. It also keeps response times identical for existing and unknown accounts (section 25).

```javascript
// server/auth/mailer.js
import nodemailer from 'nodemailer';

// In development there is no SMTP server: print the message, including the link, to the console.
// With SMTP_HOST set (a provider, or a local catcher such as Mailpit) it really sends.
const transport = process.env.SMTP_HOST
  ? nodemailer.createTransport({
      host: process.env.SMTP_HOST,
      port: Number(process.env.SMTP_PORT ?? 587),
      secure: process.env.SMTP_SECURE === 'true',
      auth: process.env.SMTP_USER
        ? { user: process.env.SMTP_USER, pass: process.env.SMTP_PASS }
        : undefined,
    })
  : nodemailer.createTransport({ jsonTransport: true });

const FROM = process.env.MAIL_FROM ?? 'Example <no-reply@example.com>';

// Fire and forget, with a few retries. Production systems use a durable queue instead
// (BullMQ, SQS, a database outbox) so that messages survive a restart.
export function queueEmail(message, attempt = 0) {
  setImmediate(async () => {
    try {
      const info = await transport.sendMail({ from: FROM, ...message });
      if (!process.env.SMTP_HOST) console.log('[dev email]', JSON.parse(info.message));
    } catch (err) {
      console.error('email failed', { attempt, error: err.message }); // never log the message body
      if (attempt < 3) setTimeout(() => queueEmail(message, attempt + 1), 2 ** attempt * 1000);
    }
  });
}
```

__Testing without sending.__ Run a local mail catcher such as __Mailpit__ (a container that exposes an SMTP port and a web inbox), or use Nodemailer's free fake service __Ethereal__ (`nodemailer.createTestAccount()`). Either way you can click the reset link in a real inbox UI during development, and automated tests can read the message instead of guessing.

__Do not log what you send.__ Reset emails contain live tokens, so a mail log is a credentials log. Log the event (`password_reset_email_queued`, the user id), never the body or the link.

__In any language:__ use a provider, set SPF, DKIM and DMARC, send from a dedicated subdomain, send asynchronously through a queue with retries, and keep tokens out of logs. Every ecosystem has an equivalent of Nodemailer (Django's `send_mail`, Jakarta Mail, MailKit, Symfony Mailer, Action Mailer).

---

### 30. Attacks on password recovery

Because the recovery flow is "a login by email", its failures are account takeovers. This is the checklist of attacks that have hit real products, and the defense that stops each:

| Attack | How it works | Defense |
|---|---|---|
| __Account enumeration__ | Different messages or response times reveal which emails are registered | Same answer first, work in the background (section 25) |
| __Host header poisoning__ | The attacker sends `Host: evil.com`. The server builds the reset link from the request, so the victim gets a real email with a link to `evil.com/...?token=` | Build links from fixed configuration (`APP_URL`), never from `Host` or `X-Forwarded-Host` |
| __Token leakage through `Referer`__ | The reset page loads an image or script from another site, and the browser sends the full URL (with the token) | `Referrer-Policy: no-referrer`, remove the token from the URL, no third-party scripts on the page |
| __Token in logs and analytics__ | Query strings are stored by proxies, CDNs, error trackers and analytics | Fragment-based links, redaction in logs, no analytics on the route |
| __Predictable tokens__ | `md5(email + timestamp)`, sequential ids, short numeric codes | 256 bits from a secure random generator |
| __Plaintext tokens in the database__ | A leaked backup becomes a pile of working reset links | Store only the SHA-256 |
| __Reusable or immortal tokens__ | An old email in a compromised inbox still works months later | Single-use, 30 minutes, newest token only |
| __Guessing a short code__ | Six digits tried a million times | Long tokens. If you must use codes: at most 5 attempts, a few minutes, invalidate on failure |
| __Email bombing__ | Requesting thousands of resets for one victim to flood them | Per-address throttle, silent (section 25) |
| __Account lockout as a weapon__ | Triggering resets or failed logins to lock others out | Throttle, never lock (section 13) |
| __Link scanners__ | Email security gateways open links and burn single-use tokens, or follow `GET` actions | Opening changes nothing. A `POST` consumes the token (section 27) |
| __Sessions surviving the reset__ | The attacker's old session still works after the owner reset the password | End all sessions and refresh tokens (section 28) |
| __Reset that bypasses MFA__ | The recovery email unlocks the account without the second factor | Reset changes the password only. MFA stays |
| __Race conditions__ | Two simultaneous requests both use the same token | One atomic `UPDATE ... RETURNING` (section 11) |
| __Token returned by the API__ | A debug field, an error message or a "preview" endpoint exposes the token | The token exists only in the email |
| __Email-change takeover__ | The attacker changes the email on a hijacked session, then resets the password to it | Require the password to change the email, confirm via the new address, and notify the old one (section 31) |
| __Security questions__ | Answers are public or guessable ("mother's maiden name") | Do not use them. NIST says verifiers shall not |
| __SMS as recovery__ | SIM swapping and number recycling | Prefer email plus MFA. Use SMS only as an additional, weaker signal |
| __Open redirect after reset__ | `?next=https://evil.com` sends the user to a fake login page | Allow-list redirect targets (section 36) |

__The host header attack in pictures__, since it is so often missed:

```mermaid
sequenceDiagram
    autonumber
    participant X as Attacker
    participant A as API
    participant V as Victim
    X->>A: POST /password/forgot for the victim<br/>with header Host: evil.com
    Note right of A: VULNERABLE:<br/>link built from Host
    A-->>V: Genuine email with a link<br/>to https://evil.com/reset?token=T
    V->>X: Clicks the link in the email
    Note over X,V: evil.com receives the token T
    X->>A: Uses T on the real site
    A-->>X: Password reset: account taken
```

__Pre-launch checklist for the recovery flow:__

- [ ] Same response body and status for existing and non-existing accounts
- [ ] Response sent before any account lookup, or the work moved to a queue
- [ ] Token: 256 random bits, stored as a hash, single-use, 30 minutes, only the newest valid
- [ ] Link built from configuration, over HTTPS
- [ ] Per-IP and silent per-address throttling on `forgot`, throttling on `validate` and `reset`
- [ ] The link opens a page. A `POST` consumes the token
- [ ] Token removed from the URL, `Referrer-Policy: no-referrer`, no third-party scripts on the page
- [ ] New password passes the same policy as sign-up, entered twice or revealed
- [ ] One transaction: consume token, change password, end all sessions, delete other tokens
- [ ] MFA unaffected. No automatic login
- [ ] "Password changed" email sent. Audit entry written
- [ ] The token never appears in an API response, a log line or an error message

__In any language:__ none of these attacks depends on the language, and every one has been found in real products built in every stack. Walk this table against your framework's built-in reset flow too, because defaults have been wrong before.

---

### 31. Change password, change email and other recovery paths

__Changing the password while signed in__ is a different operation from recovering it. The user is already authenticated, but a stolen session or an unlocked laptop must not be enough to take over the account permanently, so the old password is required again:

```javascript
// server/routes/account.js
import { Router } from 'express';
import { query, withTransaction } from '../db.js';
import { requireAuth } from '../middleware/requireAuth.js';
import { checkPassword, hashPassword, verifyPassword } from '../auth/passwords.js';
import { endAllSessions } from '../auth/revocation.js';
import { rotateSession } from '../auth/sessions.js';
import { queueEmail } from '../auth/mailer.js';
import { passwordChangedEmail } from '../auth/emails.js';
import { audit } from '../audit.js';

export const router = Router();
router.use(requireAuth);

router.post('/password', async (req, res) => {
  const { currentPassword, newPassword } = req.body ?? {};

  const { rows } = await query('SELECT email, password_hash FROM users WHERE id = $1', [req.user.id]);
  const user = rows[0];

  // Re-authenticate: a stolen session alone must not be able to change the password
  if (!user.password_hash || !(await verifyPassword(user.password_hash, String(currentPassword ?? '')))) {
    await audit('password_change_failed', { userId: req.user.id, req });
    return res.status(403).json({ error: 'Your current password is incorrect.' });
  }

  const problems = await checkPassword(newPassword, { email: user.email });
  if (problems.length > 0) return res.status(400).json({ error: 'weak_password', problems });

  const passwordHash = await hashPassword(newPassword);
  await withTransaction(async (run) => {
    await run('UPDATE users SET password_hash = $1, updated_at = now() WHERE id = $2', [passwordHash, req.user.id]);
    await endAllSessions(req.user.id, run); // every device, including this one, for now
  });

  await rotateSession(req, res, req.user.id); // ...and give THIS browser a brand-new session
  await audit('password_changed', { userId: req.user.id, req });
  queueEmail(passwordChangedEmail(user.email));
  res.json({ ok: true });
});
```

Compare the two operations side by side:

| | Forgot password (reset) | Change password |
|---|---|---|
| The user is | Anonymous | Signed in |
| Proof | A token from the inbox | The current password |
| Session afterward | None. Sign in again | A new session on this device. All others are ended |
| Notification | Email | Email |

__Changing the email address__ is more sensitive than it looks, because the email is the account's recovery channel. Whoever controls it can reset the password. A careful flow looks like this:

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant A as API
    participant N as New address
    participant O as Old address
    U->>A: Asks to change the email<br/>and enters the password
    A-->>U: Pending, check the new inbox
    A->>N: Link to confirm the new address
    A->>O: Notice: a change was requested<br/>with a link to cancel it
    U->>A: Clicks the link in the new inbox
    A-->>U: Email changed, other sessions ended
```

- Require the __current password__ (or a fresh passkey or MFA check) to start the change.
- __Confirm through the new address__, so you never switch to an address nobody has proven.
- __Notify the old address__ with a way to cancel, because if the account is being hijacked, the old inbox is the real owner's.
- Treat the change as a credential change: end other sessions, write an audit entry.

__Other recovery paths__ and how much to trust them:

| Method | Strength | Notes |
|---|---|---|
| Email link (this Part) | Reasonable, as strong as the mailbox | The default. Combine with MFA so email alone is not enough |
| __Recovery codes__ | Strong | Ten one-time codes shown at MFA setup, kept by the user (section 38). The correct answer for a lost second factor |
| Backup email or phone | Medium | Verify it when it is added. Treat a recently added one with suspicion |
| __SMS code__ | Weak | Exposed to SIM swapping and recycled numbers. Acceptable as a convenience, not as the only line of defense |
| Security questions | Poor | Answers are guessable or publicly findable. NIST SP 800-63B-4 says not to use them |
| Support-assisted recovery | Depends on the process | Needed eventually. Define a written process with several independent pieces of evidence and a waiting period, because attackers phone support too |
| __No recovery by design__ | Strongest, harshest | Used when a service cannot read user data (end-to-end encryption). Users must keep their own recovery key |

Whatever you offer, make sure __every user always has a way back__ (OWASP says exactly this), and remember that each additional path is also an additional way in.

__In any language:__ require the current password to change credentials, confirm email changes at both ends, end other sessions, notify the owner, and decide the weakest recovery path you are willing to accept, since an attacker will pick it.

---

## Part 5: Defending the front door

### 32. Rate limiting, brute force and credential stuffing

A login form is a free guessing machine unless you ask it to stop. Attackers use three different strategies, and each needs a different defense:

| Attack | What it looks like | What stops it |
|---|---|---|
| __Brute force__ | Thousands of password guesses against __one__ account | A limit on failed attempts per account |
| __Credential stuffing__ | One guess per account, using email and password pairs leaked from __other__ websites, across thousands of accounts, from many IPs | Breached-password checks (section 10), MFA, bot detection, per-IP limits |
| __Password spraying__ | A handful of very common passwords tried against __many__ accounts | A limit per IP, and monitoring of failures across accounts |
| __Abuse of side endpoints__ | Sign-up spam, reset-email bombing, enumeration | Limits on every public endpoint (section 25) |

Credential stuffing is by far the most common in practice: billions of leaked credentials exist, people reuse passwords, and the attacks are cheap and automated. Even strong hashing does not help, because the attacker is submitting a __correct__ password.

__Defense in layers:__

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A(["Login request"]) --> B["Edge: CDN or WAF<br/>bot rules, IP reputation,<br/>global rate limits"]
    B --> C{"App: too many attempts<br/>from this IP?"}
    C -- "Yes" --> X(["429 Retry-After"])
    C -- "No" --> D{"Too many failures<br/>for this account?"}
    D -- "Yes" --> X
    D -- "No" --> E{"Suspicious? New device,<br/>many recent failures"}
    E -- "Yes" --> F["Ask for a CAPTCHA<br/>or an MFA code"]
    E -- "No" --> G["Verify the password"]
    F --> G
```

__What to limit, with sensible starting numbers__ (tune them with your real traffic):

| Key | Counts | Window | Limit |
|---|---|---|---|
| IP address | Every login attempt | 15 minutes | 30 to 100 (generous: offices and mobile carriers share one IP) |
| Account (email) | Only __failed__ attempts | 15 minutes | 5 to 10 |
| Account and IP together | Failed attempts | 15 minutes | 3 to 5 (stricter, and unaffected by other people's IPs) |
| Forgot-password and sign-up | Every request, per IP and per address | 1 hour | 3 to 10 |
| Verification and MFA code entry | Attempts per challenge | Per code | 5 |

NIST SP 800-63B-4 requires rate limiting of failed attempts, and allows no more than 100 consecutive failures on an account before the authenticator is disabled.

__Throttle, don't lock.__ Locking an account permanently after N failures also locks the legitimate owner out whenever an attacker feels like it. Throttling (a temporary limit that expires on its own) stops the guessing without handing attackers a denial-of-service lever. Escalate suspicious traffic to a challenge (CAPTCHA or MFA) rather than a lockout.

This is a limiter that lives in memory, and the login guard built on it:

```javascript
// server/auth/rateLimit.js
// A sliding-window limiter kept in memory. Good for one server process. With several
// servers, the counters must live in a shared store such as Redis (see below).
export function createLimiter({ windowMs, max }) {
  const hits = new Map(); // key -> timestamps (ms) inside the window

  const recent = (key) => {
    const now = Date.now();
    const list = (hits.get(key) ?? []).filter((t) => now - t < windowMs);
    if (list.length > 0) hits.set(key, list);
    else hits.delete(key);
    return list;
  };

  // Housekeeping so abandoned keys do not pile up
  setInterval(() => { for (const key of [...hits.keys()]) recent(key); }, windowMs).unref();

  return {
    count: (key) => recent(key).length,
    // Record one event and return how many fall in the window (capped at max + 1: enough to decide)
    hit(key) {
      const list = recent(key);
      if (list.length <= max) list.push(Date.now());
      hits.set(key, list);
      return list.length;
    },
    allow(key) { return this.hit(key) <= max; },
    isBlocked: (key) => recent(key).length >= max,
    reset: (key) => { hits.delete(key); },
    retryAfterSeconds(key) {
      const list = recent(key);
      return list.length ? Math.max(1, Math.ceil((list[0] + windowMs - Date.now()) / 1000)) : 0;
    },
  };
}

const ipLimiter = createLimiter({ windowMs: 15 * 60_000, max: 50 });        // any attempt, per IP
const failedByAccount = createLimiter({ windowMs: 15 * 60_000, max: 8 });   // FAILED attempts, per account

const tooMany = (res, seconds) => {
  res.set('Retry-After', String(seconds));
  return res.status(429).json({ error: 'Too many attempts. Please try again later.' });
};

// Runs before the login handler. It applies to ANY email string, existing or not,
// so it cannot be used to find out which accounts exist.
export function loginGuard(req, res, next) {
  if (!ipLimiter.allow(req.ip)) return tooMany(res, ipLimiter.retryAfterSeconds(req.ip));
  const account = String(req.body?.email ?? '').trim().toLowerCase();
  if (failedByAccount.isBlocked(account)) return tooMany(res, failedByAccount.retryAfterSeconds(account));
  next();
}

export const recordLoginFailure = (email) => failedByAccount.hit(email);
export const clearLoginFailures = (email) => failedByAccount.reset(email);
```

__Memory is not enough in production.__ Two servers each keep their own counters, so an attacker gets twice the limit, and a restart forgets everything. Use a shared store. The classic Redis pattern is a counter with an expiry, or use a library that implements it correctly (`rate-limiter-flexible`, `express-rate-limit` with a Redis store):

```javascript
// The same idea with Redis (node-redis, Redis 7 or newer): one counter per key, expiring on its own
export const redisLimit = ({ prefix, windowSeconds, max }) => async (req, res, next) => {
  const key = `${prefix}:${req.ip}`;
  const [count] = await redis.multi().incr(key).expire(key, windowSeconds, 'NX').exec();
  if (count > max) return res.status(429).json({ error: 'Too many attempts.' });
  next();
};
```

__Where the visitor's IP comes from.__ Behind a reverse proxy or CDN, `req.ip` is only the real visitor if `app.set('trust proxy', ...)` matches your deployment (section 15). Otherwise every request appears to come from the proxy, and one noisy user would block everybody, or an attacker could forge `X-Forwarded-For`.

__A CAPTCHA step-up.__ When a client looks suspicious (several recent failures, a brand-new device), ask for a challenge before even checking the password. Services such as Cloudflare Turnstile, hCaptcha and Google reCAPTCHA give the front end a widget and give your server a verification endpoint:

```javascript
// server/auth/captcha.js (Cloudflare Turnstile shown. The others follow the same shape)
export async function verifyCaptcha(token, ip) {
  if (typeof token !== 'string' || token.length === 0) return false;
  const res = await fetch('https://challenges.cloudflare.com/turnstile/v0/siteverify', {
    method: 'POST',
    body: new URLSearchParams({ secret: process.env.TURNSTILE_SECRET, response: token, remoteip: ip }),
    signal: AbortSignal.timeout(3000),
  });
  const data = await res.json();
  return data.success === true;
}
```

__Other signals that help against stuffing:__ breached-password detection at login and sign-up, requiring MFA for risky logins, noticing a sudden spike in `login_failed` events across many accounts (section 54), device cookies that mark "this browser logged in successfully before", geographic or network anomalies, and bot-management rules at the CDN or WAF.

__The client side__ should honor `429` and `Retry-After`: show a calm message and disable the button until it is time. Never reveal which limit was hit.

__In any language:__ limit per IP and per account, count failures, answer `429` with `Retry-After`, keep counters in a shared store, and escalate to a challenge instead of locking. Libraries: Rack::Attack (Ruby), django-ratelimit (Python), Bucket4j (Java), the built-in rate limiter middleware of ASP.NET Core, Laravel's `RateLimiter`.

---

### 33. CSRF: cross-site request forgery

You are signed in to your application. In another tab you open a malicious page. That page contains a hidden form that submits to `https://app.example.com/account/email`. Your browser sees a request headed for `app.example.com`, so it __attaches your session cookie__ automatically. The server sees a valid cookie and changes your email address. You never clicked anything on your application. That is CSRF: the attacker cannot read your data, but can make your browser __act__ with your identity.

```mermaid
sequenceDiagram
    autonumber
    participant V as Victim browser
    participant E as evil.example
    participant A as Your API
    V->>E: Opens a malicious page
    E-->>V: Page with a hidden form aimed at your API
    V->>A: POST /account/email with the session cookie
    alt No defenses
        A-->>V: 200 OK, the email was changed
    else SameSite cookie and Origin check
        Note right of A: Cookie withheld,<br/>or Origin refused
        A-->>V: 403 Forbidden
    end
```

CSRF only affects credentials that the browser sends __by itself__, which means cookies (and HTTP basic authentication). An API that reads a token from the `Authorization` header, set by your own JavaScript, is not vulnerable to it.

__Defenses, from strongest to supporting:__

1. __`SameSite=Lax` cookies__ (section 16). The browser withholds the cookie on cross-site `POST`, `fetch`, `iframe` and image requests. This alone stops most CSRF today.
2. __Check the `Origin` header__ on every state-changing request (`POST`, `PUT`, `PATCH`, `DELETE`). Browsers always send it on cross-origin requests and it names the site that started the request. If it is not on your allow-list, answer `403`.
3. __`Sec-Fetch-Site`__ is a newer header that states plainly whether a request is `same-origin`, `same-site`, `cross-site` or user-initiated (`none`). Modern browsers send it. Reject `cross-site`.
4. __A custom header__ such as `X-Requested-With: fetch`. HTML forms cannot add custom headers, and a cross-origin `fetch` with a custom header triggers a CORS preflight that your server refuses (section 35). It is the fallback when neither `Origin` nor `Sec-Fetch-Site` is present.
5. __Anti-CSRF tokens__ (the synchronizer token): the server gives each session a secret value, embeds it in forms or sends it in a response, and requires it back in a header or hidden field. An attacker's page cannot read it. This is the classic defense for server-rendered applications.
6. __Never change state on `GET`.__ Links and images trigger `GET` freely. Logout, delete and "confirm" actions must be `POST` or `DELETE`.
7. __Re-authentication__ for the most sensitive actions (section 44) makes a forged request insufficient anyway.

```javascript
// server/middleware/csrfGuard.js
const SAFE_METHODS = new Set(['GET', 'HEAD', 'OPTIONS']);
const ALLOWED_ORIGINS = new Set([process.env.APP_URL ?? 'http://localhost:5173']);

export function csrfGuard(req, res, next) {
  if (SAFE_METHODS.has(req.method)) return next();

  const origin = req.get('origin');
  if (origin) {
    // 1. A browser told us who started this request: it must be one of ours
    return ALLOWED_ORIGINS.has(origin) ? next() : res.status(403).json({ error: 'Forbidden.' });
  }

  // 2. No Origin. Try the Fetch Metadata header
  const site = req.get('sec-fetch-site');
  if (site) return site === 'cross-site' ? res.status(403).json({ error: 'Forbidden.' }) : next();

  // 3. Neither header: only our own front end sets this custom header
  if (req.get('x-requested-with') === 'fetch') return next();
  return res.status(403).json({ error: 'Forbidden.' });
}
```

```javascript
// In server/app.js (the guard goes in front of every router)
import { csrfGuard } from './middleware/csrfGuard.js';
app.use('/api', csrfGuard);
```

__Login CSRF.__ The login endpoint needs the same guard. Otherwise an attacker can log __your__ browser into __their__ account, and whatever you then type (cards, documents, messages) lands in their account. The guard above is applied to `/api` as a whole, so it covers the login.

__Tokens in a React application.__ If you use cookies for authentication and the front end is on the same site as the API, the layers above are enough, and the React code only needs `credentials: 'include'` and the `X-Requested-With` header (section 52). For server-rendered forms (a classic Express, Django or Rails site), use the framework's built-in CSRF middleware, which implements the synchronizer token for you.

__In any language:__ all frameworks have CSRF support (`csrf_token` in Django and Rails, `@csrf` in Laravel, antiforgery in ASP.NET Core, Spring Security's CSRF filter). Keep it on, and do not disable it "because the API is a SPA backend" unless every authenticated call uses a header-based token.

---

### 34. XSS, Content Security Policy and security headers

__Cross-site scripting (XSS)__ means an attacker's JavaScript runs inside __your__ page. From that moment it is you, as far as the browser is concerned: it can read what the user sees, make requests with their cookies, change the form to send passwords somewhere else, and install a keylogger. It defeats nearly every other protection, so keeping scripts out is part of authentication.

| Type | How it happens |
|---|---|
| __Stored__ | A comment, a profile name or a message containing a `<script>` is saved and shown to others |
| __Reflected__ | A parameter in the URL is echoed into the page unescaped |
| __DOM-based__ | Your own client code writes untrusted data into the page (`innerHTML`, `document.write`) |
| __Supply chain__ | A third-party script (analytics, a chat widget, an npm package) is compromised, and runs with full power on your login page |

__React helps a lot.__ JSX escapes values by default, so `<p>{comment}</p>` is safe even if `comment` contains `<script>`. The danger lives in the exceptions:

```jsx
import DOMPurify from 'dompurify';

// DANGEROUS: raw HTML from a user becomes live markup
const a = <div dangerouslySetInnerHTML={{ __html: comment }} />;

// DANGEROUS: javascript: URLs run code when clicked (user.website = "javascript:steal()")
const b = <a href={user.website}>Website</a>;

// SAFE: let React escape it
const c = <p>{comment}</p>;

// SAFE when you really need HTML (rich text, Markdown output): sanitize it first
const d = <div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />;

// SAFE: only allow http(s) links
const safeUrl = /^https?:///i.test(user.website) ? user.website : '#';
const e = <a href={safeUrl}>Website</a>;
```

__Content Security Policy (CSP)__ is the second line of defense: a response header that tells the browser which scripts it may run and where it may connect. Even if an attacker injects a `<script>`, a strict policy tells the browser to ignore it.

```text
Content-Security-Policy:
  default-src 'self';
  script-src 'self';
  style-src 'self';
  img-src 'self' data:;
  connect-src 'self';
  object-src 'none';
  base-uri 'none';
  form-action 'self';
  frame-ancestors 'none'
```

Read it as: everything only from our own origin, no plugins, no `<base>` tricks, forms can only submit to us, and nobody may put this page in a frame (which stops clickjacking, where an invisible copy of your login page sits under a fake button). If you need inline scripts, use per-response __nonces__ instead of `'unsafe-inline'`. Introduce a policy with `Content-Security-Policy-Report-Only` first, so you can see what it would block without breaking anything.

In Express, the `helmet` package sets a sensible set of headers, and you add your own CSP on top:

```javascript
// server/security.js
import helmet from 'helmet';

export const securityHeaders = helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'"],
      styleSrc: ["'self'"],
      imgSrc: ["'self'", 'data:'],
      connectSrc: ["'self'"],
      objectSrc: ["'none'"],
      baseUri: ["'none'"],
      formAction: ["'self'"],
      frameAncestors: ["'none'"],
    },
  },
  strictTransportSecurity: { maxAge: 63_072_000, includeSubDomains: true }, // 2 years
  referrerPolicy: { policy: 'no-referrer' },
});

// Responses that contain personal or session data must never be cached by proxies or the back button
export function noStore(req, res, next) {
  res.set('Cache-Control', 'no-store');
  next();
}
```

```javascript
// In server/app.js
import { securityHeaders, noStore } from './security.js';
app.use(securityHeaders);
app.use('/api', noStore);
```

__The headers that matter for authentication:__

| Header | Purpose |
|---|---|
| `Strict-Transport-Security` (HSTS) | Tells browsers to use HTTPS only for your domain, which prevents downgrade attacks on the first visit after the first one |
| `Content-Security-Policy` | Limits where scripts run and connect. Contains `frame-ancestors` against clickjacking |
| `X-Content-Type-Options: nosniff` | Stops browsers guessing that an upload is a script |
| `Referrer-Policy: no-referrer` (or `strict-origin-when-cross-origin`) | Stops URLs, which may contain tokens, leaking in `Referer` |
| `Cache-Control: no-store` | Keeps sensitive responses out of shared and browser caches |
| `Permissions-Policy` | Turns off browser features you do not use (camera, microphone, geolocation) |
| `Cross-Origin-Opener-Policy: same-origin` | Isolates your page from windows opened by other sites |

__HTTPS everywhere, always.__ Authentication over plain HTTP exposes passwords, cookies and tokens to anyone on the network. Terminate TLS at a load balancer or CDN, or use a platform that provides certificates (Let's Encrypt, your cloud's certificate manager), redirect HTTP to HTTPS, set `Secure` on cookies and HSTS on responses. Do not mix HTTP resources into HTTPS pages.

__The login page deserves special care:__ keep third-party scripts off it completely, pin and audit your dependencies, and run `npm audit` (or its equivalent) in your pipeline. A compromised analytics script on the login page is a compromised password field.

__In any language:__ headers are set by your web server, framework or CDN, not your language. Check yours with an online scanner or `curl -I`, and copy the table above into your deployment checklist.

---

### 35. CORS and credentials

__Browsers enforce the same-origin policy.__ A script on `https://evil.example` may __send__ a request to `https://api.example.com`, but the browser will not let it __read the response__ unless the API opts in. That opt-in is __CORS__ (cross-origin resource sharing). Two misunderstandings are common, so say them out loud:

- CORS __protects users__, not your server. A hacker's `curl` ignores it completely.
- CORS is __not__ CSRF protection. The request still gets sent. CORS only decides whether the page may read the answer (and, with a preflight, whether certain kinds of requests are sent at all).

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser on app.example.com
    participant A as api.example.com
    B->>A: OPTIONS /login (preflight)<br/>Origin and requested headers
    A-->>B: Access-Control-Allow-Origin: https://app.example.com<br/>Access-Control-Allow-Credentials: true
    B->>A: POST /login with the cookie<br/>and credentials included
    A-->>B: 200 with the same CORS headers
    Note over B,A: Without these headers the browser<br/>hides the response from the page
```

__When does CORS matter?__ Only when the React app and the API are on __different origins__ (a different scheme, host or port: `localhost:5173` talking to `localhost:3000`, or `app.example.com` talking to `api.example.com`). If you serve both from the same origin, with a reverse proxy sending `/api` to your Node server, there is no CORS at all, which is the simplest and safest setup.

__Rules when cookies are involved:__

1. The front end must opt in: `fetch(url, { credentials: 'include' })`.
2. The server must answer `Access-Control-Allow-Credentials: true`.
3. `Access-Control-Allow-Origin` must be one __exact__ origin. The wildcard `*` is __not allowed__ together with credentials.
4. Send `Vary: Origin` so caches do not mix up answers for different origins.

```javascript
// server/cors.js
import cors from 'cors';

const ALLOWED = new Set([process.env.APP_URL ?? 'http://localhost:5173']);

export const corsMiddleware = cors({
  origin: (origin, callback) => callback(null, !origin || ALLOWED.has(origin)), // exact matches only
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'X-Requested-With'],
  maxAge: 600, // the browser may cache the preflight answer for 10 minutes
});
```

__Mistakes that turn CORS into a vulnerability:__

| Mistake | Why it is dangerous |
|---|---|
| Echoing back whatever `Origin` was sent, with credentials allowed | Any website can then read your users' private data with their cookies. It is "CORS off" with extra steps |
| Allowing the `null` origin | Sandboxed iframes and local files send `Origin: null`. Attackers can create them |
| Validating with `origin.endsWith('example.com')` or a loose regex | `https://evilexample.com` and `https://example.com.evil.net` pass. Compare complete, exact origins |
| Allowing every subdomain by pattern | A single vulnerable or abandoned subdomain becomes a doorway |
| Forgetting `Vary: Origin` | A shared cache may hand one origin's response to another |

__Easiest of all: avoid it in development too.__ Let the dev server proxy the API, so the browser sees one origin:

```javascript
// vite.config.js (React development)
export default {
  server: {
    proxy: { '/api': 'http://localhost:3000' },  // the browser talks only to localhost:5173
  },
};
```

__In any language:__ CORS is a browser feature expressed in HTTP headers. Every framework has middleware for it (`django-cors-headers`, `rack-cors`, Spring's `@CrossOrigin`, ASP.NET Core CORS middleware). Allow exact origins, enable credentials only when needed, and prefer a same-origin deployment.

---

### 36. Safe redirects after login (open redirect)

After you sign in, a site often sends you back to where you were heading: `/login?returnTo=/billing`. If the code trusts that value blindly, an attacker can send a victim this link:

```text
https://app.example.com/login?returnTo=https://app-example-login.evil.net
```

The victim sees a __real__ login page on your genuine domain, signs in, and is then redirected to a perfect copy on the attacker's site that says "session expired, please sign in again". That is an __open redirect__, and it makes phishing trustworthy because the first hop is yours. It also appears in logout redirects, password-reset flows and OAuth (`redirect_uri`, section 41).

__Tricky inputs__ that naive checks (like "starts with `/`") miss:

| Input | Why it is dangerous |
|---|---|
| `https://evil.net` | Absolute URL to another site |
| `//evil.net` | Protocol-relative: the browser treats it as `https://evil.net` |
| `/\evil.net` | Browsers treat the backslash like a slash, so this becomes `//evil.net` |
| `javascript:alert(1)` | Runs code when assigned to `location` or an `href` |
| `https://app.example.com.evil.net` | Looks right, but is another domain |

The robust check lets the URL parser decide, and only accepts the result if it stays on your origin:

```javascript
// client/src/auth/safeReturnTo.js
export function safeReturnTo(value, fallback = '/') {
  if (typeof value !== 'string' || value.length === 0) return fallback;
  try {
    const url = new URL(value, window.location.origin);
    if (url.origin !== window.location.origin) return fallback; // another site, or javascript:
    return url.pathname + url.search + url.hash;                // only the path part is used
  } catch {
    return fallback;
  }
}
```

```javascript
// server/util/safeRedirect.js (the same idea, when the server does the redirecting)
const BASE = process.env.APP_URL ?? 'http://localhost:5173';

export function safeRedirect(value, fallback = '/') {
  if (typeof value !== 'string') return fallback;
  try {
    const url = new URL(value.trim(), BASE);
    return url.origin === new URL(BASE).origin ? url.pathname + url.search + url.hash : fallback;
  } catch {
    return fallback;
  }
}
```

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    A["returnTo value<br/>from the URL"] --> B["Parse it with<br/>new URL and your<br/>own origin as base"]
    B --> C{"Same origin<br/>as the app?"}
    C -- "Yes" --> D(["Redirect to<br/>path, query and hash"])
    C -- "No, or it fails to parse" --> E(["Redirect to the<br/>default page"])
```

__Even better: do not put the destination in the URL at all.__ In a React app, a route guard can remember where the user was going in the router's __state__ (`navigate('/login', { state: { from: location } })`, section 51), which no link can forge. Use `returnTo` in the URL only when you must support deep links from outside.

__In any language:__ never redirect to a user-supplied string. Parse it, compare the origin (or look it up in an allow-list of internal routes), and fall back to a default. Frameworks have helpers (`url_has_allowed_host_and_scheme` in Django, `url_for` and `redirect_to` with only-path options in Rails and Laravel).

---

## Part 6: Beyond the password

### 37. Multi-factor authentication: the factors

A password proves one thing: that someone knows a string of characters. Passwords get reused, leaked and phished, so a login that depends on them alone is one data breach away from a takeover. __Multi-factor authentication__ (MFA) asks for proof from a __second, independent category__, so stealing one thing is no longer enough.

| Factor | Category | Phishing-resistant? | Notes |
|---|---|---|---|
| __Password__ | Something you know | No | The baseline |
| __SMS or voice code__ | Something you have (a phone number) | No | Attackers hijack numbers (SIM swapping), numbers get recycled, and messages can be intercepted. NIST SP 800-63B-4 restricts it and requires offering an alternative. Use it only as a last resort |
| __Email code or link__ | Something you have (a mailbox) | No | Exactly as strong as the mailbox. Fine for recovery and for low-risk apps, weak as a "second" factor if the password reset also goes to that mailbox |
| __Authenticator app (TOTP)__ | Something you have (a device with a secret) | No | Free, offline, and universally supported. A fake site can still relay the code in real time (section 38) |
| __Push approval__ | Something you have | No | Vulnerable to "MFA fatigue" (spamming approvals until someone taps Yes). If you use push, require number matching |
| __Recovery codes__ | Something you know (written down) | No | For emergencies only |
| __Passkey or security key__ | Something you have, unlocked by a PIN or biometric | __Yes__ | The browser checks the website's origin, so a look-alike site gets nothing (section 39) |

NIST SP 800-63B-4 states plainly that one-time codes, look-up secrets and out-of-band codes are __not__ phishing-resistant, while cryptographic authenticators can be. In practice: __offer an authenticator app and recovery codes to everyone, and offer passkeys as the strong option.__

__The half-signed-in state is the part people get wrong.__ After the password is accepted and before the second factor arrives, the user is in between. That state must __not__ be a session. If the server creates a real session after the password and merely asks the front end to "show the MFA page", anyone can skip the page by calling an API directly. The safe design uses a short-lived, single-purpose __challenge__ that opens nothing except the second-factor endpoint:

```mermaid
sequenceDiagram
    autonumber
    participant R as React app
    participant A as API
    R->>A: POST /login (email, password)
    Note right of A: Password is right<br/>and MFA is on
    A-->>R: 200 mfaRequired<br/>Set-Cookie: challenge
    Note right of R: Not signed in.<br/>The challenge<br/>opens nothing else
    R->>A: POST /mfa/verify (code)
    Note right of A: Check the code.<br/>5 tries at most
    A-->>R: 200 user<br/>Set-Cookie: session
```

The challenge is just another one-time token (section 11) with its own purpose and a five-minute life, carried in an HttpOnly cookie:

```javascript
// server/auth/mfa.js
import { query } from '../db.js';
import { issueToken, peekToken, consumeToken } from './tokens.js';
import { cookieOptions } from './sessions.js';

export const MFA_COOKIE = process.env.NODE_ENV === 'production' ? '__Host-mfa' : 'mfa';
const CHALLENGE_MINUTES = 5;

export async function hasSecondFactor(userId) {
  const { rows } = await query(
    'SELECT 1 FROM mfa_totp WHERE user_id = $1 AND confirmed_at IS NOT NULL',
    [userId]
  );
  return rows.length > 0;
}

// "This browser just proved it knows the password of user X." Nothing more.
export async function startMfaChallenge(res, userId) {
  const token = await issueToken(userId, 'mfa_challenge', CHALLENGE_MINUTES);
  res.cookie(MFA_COOKIE, token, { ...cookieOptions, maxAge: CHALLENGE_MINUTES * 60_000 });
}

// Who is waiting for a second factor? Returns a user id or null. It does not consume the challenge,
// because a typo must not force the user to type the password again.
export async function readMfaChallenge(req) {
  const token = req.cookies?.[MFA_COOKIE];
  return typeof token === 'string' ? peekToken(token, 'mfa_challenge') : null;
}

// Called once the second factor has been accepted: the challenge cannot be used again
export async function finishMfaChallenge(req, res) {
  const token = req.cookies?.[MFA_COOKIE];
  res.clearCookie(MFA_COOKIE, cookieOptions);
  return typeof token === 'string' ? consumeToken(token, 'mfa_challenge') : null;
}
```

The login route from section 13 already calls `hasSecondFactor` and `startMfaChallenge` right after the password check. Section 38 adds the endpoint that finishes the job.

__Rules for a trustworthy MFA step:__

1. __Enforce it on the server, on every door.__ The most common MFA bug is a forgotten side entrance. Every way of creating a session must either demand the second factor or already be one:

   | Way in | First factor | Second factor demanded? |
   |---|---|---|
   | Email and password | Password | Yes, if the account has one |
   | Magic link (section 40) | Mailbox | Yes, if the account has one |
   | "Continue with Google" (section 41) | The provider | Yes, if the account has one (company SSO is the exception: the company's identity provider sets the policy) |
   | Passkey with user verification (section 39) | Device plus PIN or biometric | No: it already contains two factors |
   | Password reset (section 27) | Mailbox | No session is created at all. MFA stays on |
   | Refresh tokens and API keys | A previous login | They exist only after the MFA step was passed |

2. __Limit the attempts.__ Six digits are only a million possibilities. Five tries per user per five minutes, counted across challenges (section 38 shows it).
3. __Create the real session only now__, as a brand-new id (section 17), and record how the user proved themselves in the session's `amr` column, so sensitive actions can ask for more (section 44).
4. __Plan for loss.__ People lose phones. Give them recovery codes at enrollment, and have a support process that verifies identity by other means (section 28).
5. __Tell the user.__ Email them whenever a factor is added or removed (section 54), and require a recent authentication before changing factors (section 44).
6. __"Remember this device" is optional and sensitive.__ It means a second cookie that says "this browser passed MFA recently". Make it a random, hashed, revocable token with a lifetime of 30 days or less, bound to the user, and drop it on password change.

__In any language:__ the flow is the same everywhere: a password check produces a short-lived, single-purpose challenge, and only the second factor turns it into a session. Frameworks call the in-between state "pre-auth", "partial login" or "MFA pending". Keep it out of the normal session store.

---

### 38. Authenticator-app codes (TOTP)

The six-digit code that changes every 30 seconds in Google Authenticator, Microsoft Authenticator, Authy, 1Password, Bitwarden and similar apps is a __TOTP__: Time-based One-Time Password, defined in [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) on top of the counter-based HOTP of [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226). Both sides hold the same secret and the same clock. Nothing is sent when the code is generated, which is why it works offline.

```mermaid
flowchart LR
    S["Shared secret<br/>20 random bytes,<br/>copied once by QR"] --> H["HMAC-SHA1"]
    T["Time step<br/>unix seconds<br/>divided by 30"] --> H
    H --> X["Dynamic truncation:<br/>take 4 bytes,<br/>keep the low digits"]
    X --> C(["6-digit code"])
```

The phone and the server each run this calculation. The server accepts the current step and one step on either side, to forgive small clock differences. Here is the whole algorithm, about thirty lines, with no library. (In production, a maintained library is fine too. Writing it once is the best way to understand it.)

```javascript
// server/auth/totp.js
import { createHmac, randomBytes, timingSafeEqual } from 'node:crypto';

const ALPHABET = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ234567'; // base32, RFC 4648. Authenticator apps expect it

export function base32Encode(bytes) {
  let bits = 0, value = 0, out = '';
  for (const byte of bytes) {
    value = (value << 8) | byte;
    bits += 8;
    while (bits >= 5) { out += ALPHABET[(value >>> (bits - 5)) & 31]; bits -= 5; }
  }
  if (bits > 0) out += ALPHABET[(value << (5 - bits)) & 31];
  return out;
}

export function base32Decode(text) {
  let bits = 0, value = 0;
  const out = [];
  for (const ch of text.replace(/=+$/, '').toUpperCase()) {
    const index = ALPHABET.indexOf(ch);
    if (index < 0) throw new Error('not base32');
    value = (value << 5) | index;
    bits += 5;
    if (bits >= 8) { out.push((value >>> (bits - 8)) & 255); bits -= 8; }
  }
  return Buffer.from(out);
}

export const generateSecret = () => base32Encode(randomBytes(20)); // 160 bits, the size RFC 4226 recommends

// HOTP: HMAC of an 8-byte counter, then "dynamic truncation" down to a few digits
export function hotp(secret, counter, digits = 6) {
  const message = Buffer.alloc(8);
  message.writeBigUInt64BE(BigInt(counter));
  const hmac = createHmac('sha1', base32Decode(secret)).update(message).digest();
  const offset = hmac[hmac.length - 1] & 0x0f;
  const binary = ((hmac[offset] & 0x7f) << 24) | (hmac[offset + 1] << 16) | (hmac[offset + 2] << 8) | hmac[offset + 3];
  return String(binary % 10 ** digits).padStart(digits, '0');
}

// TOTP: the counter is "how many 30-second steps since 1970"
export const totp = (secret, now = Date.now(), { digits = 6, period = 30 } = {}) =>
  hotp(secret, Math.floor(now / 1000 / period), digits);

// Returns the time step that matched, or null. The caller stores the step to stop replays
export function verifyTotp(secret, code, { now = Date.now(), window = 1, period = 30 } = {}) {
  if (!/^\d{6}$/.test(code)) return null;
  const step = Math.floor(now / 1000 / period);
  let match = null;
  for (let i = -window; i <= window; i++) {
    const expected = Buffer.from(hotp(secret, step + i));
    if (timingSafeEqual(expected, Buffer.from(code))) match = step + i; // no early exit: same work every time
  }
  return match;
}

// The text inside the QR code. Authenticator apps read it as "add this account"
export const otpauthUri = ({ secret, account, issuer }) =>
  `otpauth://totp/${encodeURIComponent(issuer)}:${encodeURIComponent(account)}` +
  `?secret=${secret}&issuer=${encodeURIComponent(issuer)}&algorithm=SHA1&digits=6&period=30`;
```

Two details worth knowing. __SHA-1 is fine here__: HMAC-SHA1 does not suffer from the collision weaknesses of plain SHA-1, and it is what authenticator apps universally implement (some apps ignore the `algorithm` parameter entirely, so changing it breaks users). And the digits come from a modulo of a 31-bit number, which is why a code is always between `000000` and `999999`. The tutorial's own tests check this implementation against the official vectors of RFC 6238 (the secret `12345678901234567890` at time 59 must give `94287082` with eight digits).

__The secret must be encrypted at rest, not hashed.__ This is the opposite of passwords. A password is only ever _compared_, so a one-way hash is enough. A TOTP secret must be _used_ to compute codes, so the server needs it back in plain form. The answer is encryption with a key that lives outside the database, so a stolen database dump alone is useless. AES-256-GCM is the standard choice: it encrypts and detects tampering in one step.

```javascript
// server/auth/crypto.js
import { createCipheriv, createDecipheriv, randomBytes } from 'node:crypto';

// 32 random bytes in base64, kept in your secret manager and NOT in the database (section 55):
//   node -e "console.log(require('node:crypto').randomBytes(32).toString('base64'))"
const key = () => {
  const bytes = Buffer.from(process.env.DATA_ENCRYPTION_KEY ?? '', 'base64');
  if (bytes.length !== 32) throw new Error('DATA_ENCRYPTION_KEY must be 32 bytes in base64');
  return bytes;
};

// Output: v1.iv.ciphertext.tag. The "v1" lets you rotate keys later without breaking old rows
export function encrypt(plain) {
  const iv = randomBytes(12); // a fresh nonce for every encryption. Never reuse one with the same key
  const cipher = createCipheriv('aes-256-gcm', key(), iv);
  const data = Buffer.concat([cipher.update(plain, 'utf8'), cipher.final()]);
  return ['v1', iv, data, cipher.getAuthTag()].map((p) => (typeof p === 'string' ? p : p.toString('base64url'))).join('.');
}

export function decrypt(payload) {
  const [version, iv, data, tag] = payload.split('.');
  if (version !== 'v1') throw new Error('unknown encryption version');
  const decipher = createDecipheriv('aes-256-gcm', key(), Buffer.from(iv, 'base64url'));
  decipher.setAuthTag(Buffer.from(tag, 'base64url')); // a modified ciphertext makes final() throw
  return Buffer.concat([decipher.update(Buffer.from(data, 'base64url')), decipher.final()]).toString('utf8');
}
```

__Enrollment__ has one rule: the factor only counts after the user proves their app works. Otherwise a typo in setup locks them out of their own account the next time they sign in.

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant R as React app
    participant A as API
    U->>R: Turn on two-step verification
    R->>A: POST /mfa/totp/setup
    Note right of A: Needs a recent<br/>sign-in. Save the<br/>secret, unconfirmed
    A-->>R: secret and otpauth URI
    R-->>U: Shows the QR code
    U->>R: Types the code from the app
    R->>A: POST /mfa/totp/confirm
    Note right of A: Code matches:<br/>mark confirmed,<br/>make recovery codes
    A-->>R: 10 recovery codes (once)
    R-->>U: Save these now
```

```javascript
// server/auth/mfa.js (continued): storing and checking the factor
import { randomBytes } from 'node:crypto';
import { withTransaction } from '../db.js';
import { sha256 } from './tokens.js';
import { encrypt, decrypt } from './crypto.js';
import { generateSecret, verifyTotp, base32Encode } from './totp.js';

// Step 1: create an UNCONFIRMED secret. Never overwrite a factor that already works.
export async function beginTotpEnrollment(userId) {
  const secret = generateSecret();
  const { rows } = await query(
    `INSERT INTO mfa_totp (user_id, secret_enc) VALUES ($1, $2)
     ON CONFLICT (user_id) DO UPDATE SET secret_enc = EXCLUDED.secret_enc, last_step = 0
       WHERE mfa_totp.confirmed_at IS NULL
     RETURNING user_id`,
    [userId, encrypt(secret)]
  );
  return rows.length === 1 ? secret : null; // null: a confirmed factor already exists
}

// Step 2: the user typed a code from the app. Right code: confirm, and hand out recovery codes.
export async function confirmTotpEnrollment(userId, code) {
  const { rows } = await query(
    'SELECT secret_enc FROM mfa_totp WHERE user_id = $1 AND confirmed_at IS NULL',
    [userId]
  );
  if (!rows[0]) return null;
  const step = verifyTotp(decrypt(rows[0].secret_enc), code);
  if (step === null) return null;
  await query('UPDATE mfa_totp SET confirmed_at = now(), last_step = $2 WHERE user_id = $1', [userId, step]);
  return replaceRecoveryCodes(userId);
}

// Checking a code at login. A code works once: the step must be newer than the last accepted one.
export async function verifyUserTotp(userId, code) {
  const { rows } = await query(
    'SELECT secret_enc FROM mfa_totp WHERE user_id = $1 AND confirmed_at IS NOT NULL',
    [userId]
  );
  if (!rows[0]) return false;
  const step = verifyTotp(decrypt(rows[0].secret_enc), code);
  if (step === null) return false;
  // One atomic statement, like consumeToken: two simultaneous uses of the same code, one wins
  const claimed = await query(
    'UPDATE mfa_totp SET last_step = $2 WHERE user_id = $1 AND last_step < $2 RETURNING 1',
    [userId, step]
  );
  return claimed.rows.length === 1;
}

export async function removeTotp(userId) {
  await withTransaction(async (run) => {
    await run('DELETE FROM mfa_totp WHERE user_id = $1', [userId]);
    await run('DELETE FROM recovery_codes WHERE user_id = $1', [userId]);
  });
}

// Recovery codes: 80 random bits each, shown once, stored hashed. A fast hash is fine for the same
// reason as in section 11: with this much randomness there is nothing to guess.
const normalizeCode = (code) => code.replace(/[\s-]/g, '').toUpperCase();

export async function replaceRecoveryCodes(userId, count = 10) {
  const codes = Array.from({ length: count }, () => base32Encode(randomBytes(10)).match(/.{4}/g).join('-'));
  await withTransaction(async (run) => {
    await run('DELETE FROM recovery_codes WHERE user_id = $1', [userId]); // the old set stops working
    for (const code of codes) {
      await run('INSERT INTO recovery_codes (user_id, code_hash) VALUES ($1, $2)', [userId, sha256(normalizeCode(code))]);
    }
  });
  return codes; // the only time the user can see them, e.g. "ABCD-EFGH-IJKL-MNOP"
}

export async function useRecoveryCode(userId, code) {
  if (typeof code !== 'string' || code.length > 40) return false;
  const { rows } = await query(
    `UPDATE recovery_codes SET used_at = now()
      WHERE user_id = $1 AND code_hash = $2 AND used_at IS NULL RETURNING id`,
    [userId, sha256(normalizeCode(code))]
  );
  return rows.length === 1;
}
```

The routes tie it together. The first one is the second step of the login from section 37:

```javascript
// server/routes/mfa.js
import { Router } from 'express';
import { query } from '../db.js';
import { audit } from '../audit.js';
import { requireAuth } from '../middleware/requireAuth.js';
import { requireFreshAuth } from '../middleware/requireFreshAuth.js'; // section 44
import { createSession } from '../auth/sessions.js';
import { endAllSessions } from '../auth/revocation.js';
import { createLimiter } from '../auth/rateLimit.js';
import {
  hasSecondFactor, readMfaChallenge, finishMfaChallenge, beginTotpEnrollment, confirmTotpEnrollment,
  verifyUserTotp, useRecoveryCode, replaceRecoveryCodes, removeTotp,
} from '../auth/mfa.js';
import { otpauthUri } from '../auth/totp.js';
import { toPublicUser } from './auth.js';

export const router = Router();

// Counted per USER, not per challenge, so restarting the login does not reset the counter
const attempts = createLimiter({ windowMs: 5 * 60_000, max: 5 });

// Step 2 of the login: the password was right, now the second factor
router.post('/verify', async (req, res) => {
  const userId = await readMfaChallenge(req);
  if (!userId) {
    return res.status(401).json({ error: 'expired', message: 'Your sign-in expired. Please start again.' });
  }
  if (attempts.isBlocked(userId)) {
    res.set('Retry-After', String(attempts.retryAfterSeconds(userId)));
    return res.status(429).json({ error: 'Too many attempts. Please try again later.' });
  }

  const code = typeof req.body?.code === 'string' ? req.body.code.trim() : '';
  const isAppCode = /^\d{6}$/.test(code);
  const ok = isAppCode ? await verifyUserTotp(userId, code) : await useRecoveryCode(userId, code);
  if (!ok) {
    attempts.hit(userId);
    await audit('mfa_failed', { userId, req });
    return res.status(401).json({ error: 'That code did not work. Try again.' });
  }

  attempts.reset(userId);
  if (!(await finishMfaChallenge(req, res))) { // single use, also against two parallel requests
    return res.status(401).json({ error: 'expired', message: 'Your sign-in expired. Please start again.' });
  }
  const { rows } = await query(
    'SELECT id, email, role, email_verified_at FROM users WHERE id = $1 AND disabled_at IS NULL',
    [userId]
  );
  if (!rows[0]) return res.status(401).json({ error: 'expired', message: 'Your sign-in expired. Please start again.' });

  await createSession(res, userId, req, { amr: ['pwd', isAppCode ? 'otp' : 'recovery'] });
  await audit('login_succeeded', { userId, req, metadata: { mfa: isAppCode ? 'otp' : 'recovery_code' } });
  res.json({ user: toPublicUser(rows[0]) });
});

// Enrollment, step 1: needs a recent sign-in (section 44)
router.post('/totp/setup', requireAuth, requireFreshAuth(10 * 60), async (req, res) => {
  const secret = await beginTotpEnrollment(req.user.id);
  if (!secret) return res.status(409).json({ error: 'Two-step verification is already on.' });
  res.json({ secret, uri: otpauthUri({ secret, account: req.user.email, issuer: 'Behind Login' }) });
});

// Enrollment, step 2: prove the app works, receive the recovery codes
router.post('/totp/confirm', requireAuth, async (req, res) => {
  if (attempts.isBlocked(req.user.id)) return res.status(429).json({ error: 'Too many attempts.' });
  const recoveryCodes = await confirmTotpEnrollment(req.user.id, String(req.body?.code ?? '').trim());
  if (!recoveryCodes) {
    attempts.hit(req.user.id);
    return res.status(400).json({ error: 'That code did not match. Check the clock on your phone and try again.' });
  }
  // A privilege change: end every other session and give this device a fresh one (section 17)
  await endAllSessions(req.user.id);
  await createSession(res, req.user.id, req, { amr: [...req.amr, 'otp'] });
  await audit('mfa_enabled', { userId: req.user.id, req, metadata: { factor: 'totp' } });
  res.json({ recoveryCodes });
});

// New recovery codes. The old set stops working
router.post('/recovery-codes', requireAuth, requireFreshAuth(10 * 60), async (req, res) => {
  if (!(await hasSecondFactor(req.user.id))) return res.status(409).json({ error: 'Turn on two-step verification first.' });
  await audit('recovery_codes_regenerated', { userId: req.user.id, req });
  res.json({ recoveryCodes: await replaceRecoveryCodes(req.user.id) });
});

router.delete('/totp', requireAuth, requireFreshAuth(10 * 60), async (req, res) => {
  await removeTotp(req.user.id);
  await endAllSessions(req.user.id);
  await createSession(res, req.user.id, req, { amr: req.amr });
  await audit('mfa_disabled', { userId: req.user.id, req, metadata: { factor: 'totp' } });
  res.status(204).end();
});
```

__Why each detail matters:__

- __Replay protection with `last_step`.__ A code is valid for about a minute (the current step plus one on each side). Without the stored step, someone who watched you type it (or phished it) could reuse it within that minute. With it, each step works once.
- __The verifier checks the code format first__ (`^\d{6}$`) and compares in constant time. Anything else is treated as a recovery code.
- __Recovery codes are consumed with one `UPDATE ... RETURNING`__ (the same atomic pattern as section 11), and regenerating them deletes the old set in the same transaction.
- __Enabling or removing a factor ends all sessions__ and gives the current device a new one, because the privilege level changed.
- __The enrollment secret is shown once__, in the `setup` response, so the user can scan the QR code. It is never returned again. If they leave halfway, the unconfirmed secret is simply replaced by the next attempt.

__The front end.__ Two small React components. The QR code is drawn __in the browser__ from the `otpauth://` text. Never send that text to a third-party "QR code API": the URI contains the secret.

```jsx
// client/src/pages/TotpSetupPage.jsx
import { useState } from 'react';
import { QRCodeSVG } from 'qrcode.react';
import { api } from '../api/http'; // section 52

export default function TotpSetupPage() {
  const [setup, setSetup] = useState(null);       // { secret, uri } while enrolling
  const [recoveryCodes, setRecoveryCodes] = useState(null);
  const [code, setCode] = useState('');
  const [error, setError] = useState('');

  async function start() {
    setSetup(await api('/api/mfa/totp/setup', { method: 'POST' }));
  }

  async function confirm(e) {
    e.preventDefault();
    setError('');
    try {
      const result = await api('/api/mfa/totp/confirm', { method: 'POST', body: { code } });
      setRecoveryCodes(result.recoveryCodes);
      setSetup(null);
    } catch (err) {
      setError(err.message);
    }
  }

  if (recoveryCodes) {
    return (
      <section>
        <h1>Save your recovery codes</h1>
        <p>Each code works once. Keep them somewhere safe. We cannot show them again.</p>
        <ul>{recoveryCodes.map((c) => <li key={c}><code>{c}</code></li>)}</ul>
      </section>
    );
  }

  if (!setup) return <button onClick={start}>Turn on two-step verification</button>;

  return (
    <form onSubmit={confirm}>
      <h1>Scan with your authenticator app</h1>
      <QRCodeSVG value={setup.uri} size={192} />
      <p>Cannot scan? Enter this key by hand: <code>{setup.secret}</code></p>
      <label htmlFor="code">Six-digit code from the app</label>
      <input id="code" value={code} onChange={(e) => setCode(e.target.value)}
             inputMode="numeric" autoComplete="one-time-code" pattern="[0-9]{6}" required />
      {error && <p role="alert">{error}</p>}
      <button>Confirm</button>
    </form>
  );
}
```

```jsx
// client/src/pages/MfaChallengePage.jsx
import { useState } from 'react';
import { useLocation, useNavigate } from 'react-router';
import { useAuth } from '../auth/AuthContext'; // section 50
import { destinationAfterLogin } from '../auth/destination'; // section 51

export default function MfaChallengePage() {
  const { verifyMfa } = useAuth();
  const navigate = useNavigate();
  const location = useLocation();
  const [code, setCode] = useState('');
  const [recovery, setRecovery] = useState(false);
  const [error, setError] = useState('');

  async function onSubmit(e) {
    e.preventDefault();
    setError('');
    try {
      await verifyMfa(code);
      navigate(destinationAfterLogin(location), { replace: true });
    } catch (err) {
      if (err.code === 'expired') return navigate('/login', { replace: true });
      setError(err.status === 429 ? 'Too many attempts. Please wait a few minutes.' : err.message);
    }
  }

  return (
    <form onSubmit={onSubmit}>
      <h1>Two-step verification</h1>
      <label htmlFor="code">{recovery ? 'Recovery code' : 'Code from your authenticator app'}</label>
      <input id="code" value={code} onChange={(e) => setCode(e.target.value)} autoFocus required
             inputMode={recovery ? 'text' : 'numeric'} autoComplete="one-time-code" />
      {error && <p role="alert">{error}</p>}
      <button>Verify</button>
      <button type="button" onClick={() => { setRecovery(!recovery); setCode(''); }}>
        {recovery ? 'Use the app instead' : 'Use a recovery code'}
      </button>
    </form>
  );
}
```

`autoComplete="one-time-code"` lets phones and password managers fill the code, and `inputMode="numeric"` opens the number pad without the problems of `type="number"` (which strips leading zeros and adds spinners).

__Things that go wrong:__

| Problem | Cause | Fix |
|---|---|---|
| "My code is always wrong" | The phone's clock is off by more than a minute | Turn on automatic time. Accept ±1 step on the server (not more) |
| User locked out after losing the phone | No recovery path | Recovery codes at enrollment, and a documented, identity-checked support flow |
| Code accepted twice | No replay protection | Store the last accepted step (above) |
| Secret leaked from a backup | Stored in plain text | Encrypt with a key kept outside the database |
| Attacker tries all million codes | No attempt limit | Five tries per user per five minutes, then a pause |
| Real-time phishing proxy | The user types the code into a fake site, which relays it instantly | Codes cannot fix this. Passkeys can (section 39) |

__In any language:__ TOTP is a standard, so every language has a library: `pyotp` (Python), `pquerna/otp` (Go), `Otp.NET` (C#), `spomky-labs/otphp` (PHP), `ROTP` (Ruby), `com.eatthepath:java-otp` (Java). Whatever you use, do the same four things: encrypt the secret, require a confirmation code before the factor counts, block code reuse, and limit attempts.

---

### 39. Passkeys (WebAuthn)

A __passkey__ replaces the shared secret with a key pair. When the user creates one, their device generates a __private key__ that never leaves it (or its secure backup) and hands the server the matching __public key__. To sign in, the server sends a random challenge, the device signs it, and the server checks the signature. There is no password to steal from your database (a public key is useless to an attacker), nothing to type, and nothing to phish.

The standard behind it is __WebAuthn__ ([W3C Web Authentication](https://www.w3.org/TR/webauthn-3/)), combined with the FIDO2 protocol for authenticators. "Passkey" is the friendly name for a WebAuthn credential that can be synced between a person's devices (iCloud Keychain, Google Password Manager, Windows Hello, 1Password, Bitwarden) and unlocked with a fingerprint, face or PIN.

__Why phishing does not work.__ The browser, not the user, tells the authenticator which website is asking, and the signed data contains that website's origin:

```mermaid
flowchart LR
    F["Fake site<br/>examp1e.com"] --> B["Browser asks the device<br/>for a passkey for<br/>examp1e.com"]
    B --> D{"A key for exactly<br/>that site?"}
    D -- "No: the real passkey<br/>belongs to example.com" --> X(["Nothing to sign,<br/>nothing to steal"])
```

__Vocabulary:__

| Term | Meaning |
|---|---|
| __Relying party (RP)__ | Your website. The party that relies on the authentication |
| __RP ID__ | The domain a passkey is bound to, such as `example.com`. A passkey cannot be used on another domain, so choose the domain with care (a passkey for `app.example.com` can also be registered with RP ID `example.com` to cover all subdomains) |
| __Authenticator__ | Whatever holds the private key: a phone, a laptop, a password manager, a hardware security key |
| __Credential ID__ | A random identifier of one passkey. The server stores it with the public key |
| __Challenge__ | A random, single-use value the server asks the authenticator to sign. It makes every signature unrepeatable |
| __User verification (UV)__ | The device confirmed the person's presence with a PIN or biometric. With UV, a passkey alone is already two factors: something you have and something you are or know |
| __Discoverable credential__ | A passkey that the device can offer without being told who the user is, which enables a "Sign in" button with no username field |
| __Attestation__ | Proof of which authenticator model was used. Most sites do not need it and ask for `none` |
| __Signature counter__ | A number that grows on each use, to detect cloned hardware keys. Synced passkeys usually keep it at 0 |

__The two ceremonies:__

```mermaid
sequenceDiagram
    autonumber
    participant D as Device
    participant R as React app
    participant A as API
    R->>A: POST /passkeys/register/options
    Note right of A: Random challenge,<br/>kept for 5 minutes
    A-->>R: Challenge, site and user
    R->>D: Create a passkey
    Note right of D: User unlocks it.<br/>A new key pair,<br/>for this site only
    D-->>R: Public key and<br/>signed response
    R->>A: POST /passkeys/register/verify
    Note right of A: Check challenge,<br/>origin and RP ID.<br/>Store the public key
```

```mermaid
sequenceDiagram
    autonumber
    participant D as Device
    participant R as React app
    participant A as API
    R->>A: POST /passkeys/login/options
    A-->>R: A new random challenge
    R->>D: Sign this challenge
    Note right of D: Checks the site's<br/>origin, then the<br/>user unlocks it
    D-->>R: Signature
    R->>A: POST /passkeys/login/verify
    Note right of A: Find the public key,<br/>verify the signature,<br/>check the counter
    A-->>R: 200 and session cookie
```

Never write the cryptography yourself. The WebAuthn data formats (CBOR, COSE keys, attestation statements) are intricate, and the checks (challenge, origin, RP ID, flags, signature, counter) must all be done. Use a maintained library. Here is the server with [SimpleWebAuthn](https://simplewebauthn.dev):

```javascript
// server/auth/passkeys.js
import {
  generateRegistrationOptions, verifyRegistrationResponse,
  generateAuthenticationOptions, verifyAuthenticationResponse,
} from '@simplewebauthn/server';
import { query } from '../db.js';
import { sha256 } from './tokens.js';

const APP_URL = process.env.APP_URL ?? 'http://localhost:5173';
const RP_NAME = 'Behind Login';
const RP_ID = process.env.RP_ID ?? new URL(APP_URL).hostname; // domain only: no https://, no port
const ORIGIN = new URL(APP_URL).origin;                       // the exact origin the browser reports

// Challenges are random, single-use and short-lived, exactly like the tokens of section 11
const saveChallenge = (challenge, purpose, userId = null) =>
  query(
    `INSERT INTO webauthn_challenges (challenge_hash, user_id, purpose, expires_at)
     VALUES ($1, $2, $3, now() + interval '5 minutes')`,
    [sha256(challenge), userId, purpose]
  );

// DELETE ... RETURNING is atomic: the first use wins, a replay finds nothing
async function takeChallenge(challenge, purpose, userId = null) {
  const { rows } = await query(
    `DELETE FROM webauthn_challenges
      WHERE challenge_hash = $1 AND purpose = $2 AND expires_at > now()
        AND user_id IS NOT DISTINCT FROM $3::uuid
      RETURNING 1`,
    [sha256(challenge), purpose, userId]
  );
  return rows.length === 1;
}

export async function passkeyRegistrationOptions(user) {
  const { rows } = await query('SELECT id, transports FROM passkeys WHERE user_id = $1', [user.id]);
  const options = await generateRegistrationOptions({
    rpName: RP_NAME,
    rpID: RP_ID,
    userName: user.email,
    userID: Buffer.from(user.id.replaceAll('-', ''), 'hex'), // an opaque id, never the email address
    attestationType: 'none',
    excludeCredentials: rows.map((p) => ({ id: p.id, transports: p.transports ?? undefined })), // no duplicates
    authenticatorSelection: { residentKey: 'required', userVerification: 'required' },
  });
  await saveChallenge(options.challenge, 'register', user.id);
  return options;
}

export async function finishPasskeyRegistration(user, response, name) {
  const verification = await verifyRegistrationResponse({
    response,
    expectedOrigin: ORIGIN,
    expectedRPID: RP_ID,
    expectedChallenge: (challenge) => takeChallenge(challenge, 'register', user.id),
    requireUserVerification: true,
  });
  if (!verification.verified) return false;
  const { credential } = verification.registrationInfo;
  await query(
    `INSERT INTO passkeys (id, user_id, public_key, counter, transports, name)
     VALUES ($1, $2, $3, $4, $5, $6)`,
    [credential.id, user.id, Buffer.from(credential.publicKey), credential.counter, credential.transports ?? [], name]
  );
  return true;
}

// Sign-in without typing anything: no allowCredentials, so the device offers the passkeys it holds
export async function passkeyLoginOptions() {
  const options = await generateAuthenticationOptions({ rpID: RP_ID, userVerification: 'required' });
  await saveChallenge(options.challenge, 'login');
  return options;
}

// Returns the user the passkey belongs to, or null
export async function finishPasskeyLogin(response) {
  if (typeof response?.id !== 'string') return null;
  const { rows } = await query(
    `SELECT p.id, p.public_key, p.counter, p.transports,
            u.id AS user_id, u.email, u.role, u.email_verified_at, u.disabled_at
       FROM passkeys p JOIN users u ON u.id = p.user_id
      WHERE p.id = $1`,
    [response.id]
  );
  const passkey = rows[0];
  if (!passkey || passkey.disabled_at) return null;

  const verification = await verifyAuthenticationResponse({
    response,
    expectedOrigin: ORIGIN,
    expectedRPID: RP_ID,
    expectedChallenge: (challenge) => takeChallenge(challenge, 'login'),
    credential: {
      id: passkey.id,
      publicKey: new Uint8Array(passkey.public_key),
      counter: Number(passkey.counter),
      transports: passkey.transports ?? undefined,
    },
    requireUserVerification: true,
  });
  if (!verification.verified) return null;

  await query('UPDATE passkeys SET counter = $2, last_used_at = now() WHERE id = $1', [
    passkey.id,
    verification.authenticationInfo.newCounter,
  ]);
  return { id: passkey.user_id, email: passkey.email, role: passkey.role, email_verified_at: passkey.email_verified_at };
}
```

```javascript
// server/routes/passkeys.js
import { Router } from 'express';
import { query } from '../db.js';
import { audit } from '../audit.js';
import { requireAuth } from '../middleware/requireAuth.js';
import { requireFreshAuth } from '../middleware/requireFreshAuth.js'; // section 44
import { createSession } from '../auth/sessions.js';
import { createLimiter } from '../auth/rateLimit.js';
import { countLoginMethods } from '../auth/loginMethods.js'; // section 42
import {
  passkeyRegistrationOptions, finishPasskeyRegistration, passkeyLoginOptions, finishPasskeyLogin,
} from '../auth/passkeys.js';
import { toPublicUser } from './auth.js';

export const router = Router();
const byIp = createLimiter({ windowMs: 15 * 60_000, max: 60 });

// Adding a passkey is a sensitive change: it needs a recent sign-in (section 44)
router.post('/register/options', requireAuth, requireFreshAuth(10 * 60), async (req, res) => {
  res.json(await passkeyRegistrationOptions(req.user));
});

router.post('/register/verify', requireAuth, async (req, res) => {
  const name = String(req.body?.name ?? 'Passkey').trim().slice(0, 60) || 'Passkey';
  let ok = false;
  try { ok = await finishPasskeyRegistration(req.user, req.body?.response, name); } catch { /* invalid response */ }
  if (!ok) return res.status(400).json({ error: 'The passkey could not be verified.' });
  await audit('passkey_added', { userId: req.user.id, req });
  res.status(201).json({ ok: true });
});

router.post('/login/options', async (req, res) => {
  if (!byIp.allow(req.ip)) return res.status(429).json({ error: 'Too many attempts.' });
  res.json(await passkeyLoginOptions());
});

router.post('/login/verify', async (req, res) => {
  if (!byIp.allow(req.ip)) return res.status(429).json({ error: 'Too many attempts.' });
  let user = null;
  try { user = await finishPasskeyLogin(req.body?.response); } catch { /* invalid response */ }
  if (!user) {
    await audit('login_failed', { req, metadata: { method: 'passkey' } });
    return res.status(401).json({ error: 'That passkey could not be verified.' });
  }
  // User verification was required, so the passkey already counts as two factors: no MFA step
  await createSession(res, user.id, req, { amr: ['passkey'] });
  await audit('login_succeeded', { userId: user.id, req, metadata: { method: 'passkey' } });
  res.json({ user: toPublicUser(user) });
});

router.get('/', requireAuth, async (req, res) => {
  const { rows } = await query(
    'SELECT id, name, created_at, last_used_at FROM passkeys WHERE user_id = $1 ORDER BY created_at',
    [req.user.id]
  );
  res.json({ passkeys: rows });
});

router.delete('/:id', requireAuth, requireFreshAuth(10 * 60), async (req, res) => {
  // Never remove the last way into the account (section 42)
  if ((await countLoginMethods(req.user.id)) < 2) {
    return res.status(409).json({ error: 'This is your only way to sign in. Add another one first.' });
  }
  const { rows } = await query('DELETE FROM passkeys WHERE id = $1 AND user_id = $2 RETURNING id', [req.params.id, req.user.id]);
  if (!rows[0]) return res.status(404).json({ error: 'Not found.' });
  await audit('passkey_removed', { userId: req.user.id, req });
  res.status(204).end();
});
```

__The checks the library performs for you__, and that you would otherwise have to write: the challenge is the one you issued (and is used once), the origin and RP ID match yours, the type is `webauthn.create` or `webauthn.get`, the user was present and verified, the signature is valid for the stored public key, and the counter never goes backwards. That is why `expectedChallenge` receives a function here: it looks the challenge up in the database and deletes it in one atomic step.

__The front end__ uses the companion browser package. The browser shows the native "Use your passkey" prompt:

```javascript
// client/src/auth/passkeys.js
import { startRegistration, startAuthentication } from '@simplewebauthn/browser';
import { api } from '../api/http'; // section 52

export async function registerPasskey(name) {
  const optionsJSON = await api('/api/passkeys/register/options', { method: 'POST' });
  const response = await startRegistration({ optionsJSON }); // the "Create a passkey?" prompt
  await api('/api/passkeys/register/verify', { method: 'POST', body: { response, name } });
}

export async function signInWithPasskey() {
  const optionsJSON = await api('/api/passkeys/login/options', { method: 'POST' });
  const response = await startAuthentication({ optionsJSON }); // the "Choose a passkey" prompt
  return api('/api/passkeys/login/verify', { method: 'POST', body: { response } }); // { user }
}
```

```jsx
// client/src/components/PasskeyButton.jsx
import { useState } from 'react';
import { useNavigate } from 'react-router';
import { useAuth } from '../auth/AuthContext'; // section 50

export default function PasskeyButton() {
  const { loginWithPasskey } = useAuth();
  const navigate = useNavigate();
  const [error, setError] = useState('');

  async function onClick() {
    setError('');
    try {
      await loginWithPasskey();
      navigate('/', { replace: true });
    } catch (err) {
      // NotAllowedError is what the browser throws when the user cancels the prompt. That is not an error
      if (err.name !== 'NotAllowedError') setError('That passkey did not work. Try another way to sign in.');
    }
  }

  return (
    <>
      <button type="button" onClick={onClick}>Sign in with a passkey</button>
      {error && <p role="alert">{error}</p>}
    </>
  );
}
```

For the smoothest experience, offer passkeys __inside__ the username field with the browser's autofill (called conditional UI): give the input `autoComplete="username webauthn"`, and call `startAuthentication({ optionsJSON, useBrowserAutofill: true })` when the page loads. The user picks the passkey from the same dropdown that suggests saved passwords.

__Design decisions:__

- __Passkey as the only factor, or as a second one?__ With `userVerification: 'required'`, the passkey proves possession __and__ a PIN or biometric, so it can replace password plus MFA (that is what this tutorial does). If you cannot require UV, treat it as one factor and ask for another.
- __Offer passkeys without forcing them.__ Show a "Create a passkey" prompt after a successful password login, and let people add several (laptop, phone, security key). Let them name each one, and show "last used".
- __Keep a way back in.__ A user who loses every device needs a recovery route, and that route becomes the weakest link (section 28). Recovery codes, a verified backup email, and a manual support process all count. Block deleting the __last__ login method (section 42).
- __The RP ID is forever.__ A passkey registered for `example.com` does not work on `example.org`. Decide the domain before launch, and be careful when migrating.
- __Do not use passkeys on a different origin than the one in `APP_URL`__ unless you list it explicitly in `expectedOrigin`. Mobile apps have their own origin format.
- __Treat the credential list as private__: `excludeCredentials` reveals which authenticators an account has, so only send it to the signed-in owner (as above).

__In any language:__ [SimpleWebAuthn](https://simplewebauthn.dev) (Node and browser), `py_webauthn` (Python), `java-webauthn-server` (Java), `go-webauthn` (Go), `Fido2NetLib` (.NET), `web-auth/webauthn-lib` (PHP), `webauthn-ruby` (Ruby). All of them follow the same two ceremonies. The browser API is the same everywhere: `navigator.credentials.create()` and `navigator.credentials.get()`.

---

### 40. Magic links and one-time codes

A __magic link__ is a login by email with no password: the user types an address, gets a link, and clicking it signs them in. It is the password-reset flow of Part 4 turned into the login itself, and it reuses the same building blocks: a random single-use token (section 11), an answer that never reveals whether the account exists (section 25), and a short life (10 minutes).

```mermaid
sequenceDiagram
    autonumber
    participant R as React app
    participant A as API
    participant M as Email
    R->>A: POST /magic/request (email)
    Note right of A: Set a nonce cookie.<br/>Answer 202 at once
    A-->>R: Same answer for<br/>every address
    A->>M: Link with a token<br/>(only if the user exists)
    M-->>R: User opens the link
    R->>A: POST /magic/consume (token)
    Note right of A: Token plus the<br/>cookie must match.<br/>Single use
    A-->>R: Session cookie
```

Two attacks specific to magic links need an extra defense:

- __Login CSRF.__ An attacker requests a link for __their own__ account and tricks you into opening it. You are now signed into the attacker's account and may type private data into it. The defense: tie the link to the __browser that asked for it__. The request sets a random nonce in a cookie, and the token only works together with that cookie. A link opened on another device or forwarded to a victim is rejected.
- __Email scanners.__ Security products open every link in incoming mail. A link that signs in on `GET` would be consumed by the scanner, and the person would find it already used. The nonce cookie protects here too (the scanner does not have it), and the page asks for a click before the `POST`.

```javascript
// server/auth/emails.js (continued)
export const magicLinkEmail = (to, token) => ({
  to,
  subject: 'Your sign-in link',
  text: `Use this link to sign in. It works once, in the browser where you asked for it, for 10 minutes:\n${link('/magic', token)}\n\nIf you did not ask for it, ignore this email.`,
  html: `<p><a href="${escapeHtml(link('/magic', token))}">Sign in</a></p><p>The link works once, in the browser where you asked for it, for 10 minutes. If you did not ask for it, ignore this email.</p>`,
});
```

```javascript
// server/routes/magic.js
import { Router } from 'express';
import { query } from '../db.js';
import { audit } from '../audit.js';
import { newToken, sha256, consumeToken } from '../auth/tokens.js';
import { queueEmail } from '../auth/mailer.js';
import { magicLinkEmail } from '../auth/emails.js';
import { createLimiter } from '../auth/rateLimit.js';
import { createSession, cookieOptions } from '../auth/sessions.js';
import { hasSecondFactor, startMfaChallenge } from '../auth/mfa.js';
import { normalizeEmail, isValidEmail, toPublicUser } from './auth.js';

export const router = Router();

const NONCE_COOKIE = process.env.NODE_ENV === 'production' ? '__Host-ml' : 'ml';
const byIp = createLimiter({ windowMs: 15 * 60_000, max: 10 });
const byEmail = createLimiter({ windowMs: 60 * 60_000, max: 5 });

router.post('/request', async (req, res) => {
  const email = normalizeEmail(req.body?.email);
  if (!isValidEmail(email)) return res.status(400).json({ error: 'Enter a valid email address.' });
  if (!byIp.allow(req.ip)) return res.status(429).json({ error: 'Too many requests. Try again later.' });

  // The nonce goes to the browser for EVERY address, so the response looks the same either way
  const nonce = newToken(16);
  res.cookie(NONCE_COOKIE, nonce, { ...cookieOptions, maxAge: 10 * 60_000 });
  res.status(202).json({ message: 'If an account exists for that address, we sent a sign-in link.' });

  sendMagicLink(email, nonce, req).catch((err) => console.error('magic link failed:', err.message));
});

async function sendMagicLink(email, nonce, req) {
  if (!byEmail.allow(email)) return; // silent, like the forgot-password limit
  const { rows } = await query('SELECT id, disabled_at FROM users WHERE lower(email) = $1', [email]);
  if (!rows[0] || rows[0].disabled_at) return;

  const token = newToken();
  await query(`DELETE FROM auth_tokens WHERE user_id = $1 AND purpose = 'magic_link' AND used_at IS NULL`, [rows[0].id]);
  await query(
    `INSERT INTO auth_tokens (token_hash, user_id, purpose, expires_at)
     VALUES ($1, $2, 'magic_link', now() + interval '10 minutes')`,
    [sha256(`${token}.${nonce}`), rows[0].id] // the hash covers the token AND the browser's nonce
  );
  queueEmail(magicLinkEmail(email, token));
  await audit('magic_link_requested', { userId: rows[0].id, req });
}

router.post('/consume', async (req, res) => {
  const token = typeof req.body?.token === 'string' ? req.body.token : '';
  const nonce = req.cookies?.[NONCE_COOKIE];
  const userId = token && typeof nonce === 'string' ? await consumeToken(`${token}.${nonce}`, 'magic_link') : null;
  if (!userId) {
    return res.status(400).json({
      error: 'invalid_link',
      message: 'This link is invalid, expired, or was opened in a different browser. Ask for a new one.',
    });
  }
  res.clearCookie(NONCE_COOKIE, cookieOptions);

  // Opening the link proves control of the mailbox, so it also verifies the address
  const { rows } = await query(
    `UPDATE users SET email_verified_at = COALESCE(email_verified_at, now()), updated_at = now()
      WHERE id = $1 AND disabled_at IS NULL RETURNING id, email, role, email_verified_at`,
    [userId]
  );
  if (!rows[0]) return res.status(400).json({ error: 'invalid_link', message: 'This link is no longer valid.' });

  // The mailbox is the FIRST factor here. An account with MFA still needs the second one (section 37)
  if (await hasSecondFactor(userId)) {
    await startMfaChallenge(res, userId);
    return res.json({ mfaRequired: true });
  }
  await createSession(res, userId, req, { amr: ['email'] });
  await audit('login_succeeded', { userId, req, metadata: { method: 'magic_link' } });
  res.json({ user: toPublicUser(rows[0]) });
});
```

The page behind the link shows a button, so the `POST` happens on a deliberate click:

```jsx
// client/src/pages/MagicLinkPage.jsx
import { useState } from 'react';
import { useNavigate, useSearchParams } from 'react-router';
import { useAuth } from '../auth/AuthContext'; // section 50

export default function MagicLinkPage() {
  const [params] = useSearchParams();
  const { consumeMagicLink } = useAuth();
  const navigate = useNavigate();
  const [error, setError] = useState('');

  async function onClick() {
    try {
      const result = await consumeMagicLink(params.get('token') ?? '');
      navigate(result.mfaRequired ? '/login/verify' : '/', { replace: true });
    } catch (err) {
      setError(err.message);
    }
  }

  return (
    <section>
      <h1>Sign in</h1>
      <button onClick={onClick}>Continue to the app</button>
      {error && <p role="alert">{error}</p>}
    </section>
  );
}
```

__Codes instead of links.__ A six-digit code that the user types back into the page they requested it from is friendlier on phones (the email app and the browser are different apps) and avoids the "wrong browser" problem. It needs more care, because six digits are only a million possibilities:

```javascript
import { randomInt } from 'node:crypto';
const code = String(randomInt(0, 1_000_000)).padStart(6, '0'); // uniform, not Math.random()
```

- __Single use, 10 minutes at most__ (NIST requires out-of-band codes to expire within 10 minutes and to be accepted once).
- __At most five attempts per code__, then the code is dead and the user asks for a new one. Count attempts per __account__, not just per IP.
- __Store it keyed with a server secret__ (an HMAC), not as a plain SHA-256. With a million possible values, a plain hash can be reversed in an instant if the table leaks. Combine with the user id so identical codes differ.
- __Same answer for unknown addresses__, as everywhere else.

| | Link | Code |
|---|---|---|
| Works across devices | No (same browser, by design) | Yes (type it anywhere) |
| Phishing | Link can be forwarded, nonce blocks it | A fake site can ask for the code and relay it |
| Guessing | Impossible (256 bits) | Possible without attempt limits |
| User effort | One click | Switch apps and type |

__When is passwordless email right?__ For low-risk apps and for people who forget passwords, it removes the password problem entirely, and the account is exactly as secure as the mailbox. For anything valuable, treat the email step as __one__ factor and keep MFA or passkeys on top. Remember that an email-only login makes the email provider a gatekeeper of every account.

__In any language:__ random single-use token, hashed in the database, bound to the requesting browser, short life, uniform response, and `POST` on a click. Libraries and services often call it "email OTP" or "passwordless email".

---

### 41. "Sign in with Google": OAuth 2.0 and OpenID Connect

Social login saves users from yet another password and gives you a verified email address. It is also one of the easiest places to get security wrong, because two different standards are involved and people mix them up:

| | OAuth 2.0 | OpenID Connect (OIDC) |
|---|---|---|
| __Purpose__ | __Authorization__: let an app act on a user's behalf, such as reading their calendar | __Authentication__: tell the app who the user is |
| __Result__ | An __access token__ for calling an API | An __ID token__ (a JWT) with claims such as `sub` and `email`, on top of OAuth |
| __Rule of thumb__ | OAuth alone is not a login system | OIDC is the login layer built on OAuth |

The parties: the __user__ (resource owner), __your app__ (the client), and the __provider__ such as Google (the authorization server). The flow every modern app should use is the __authorization code flow with PKCE__. The old __implicit flow__ (tokens returned in the URL) and the __password grant__ (the user types their Google password into your app) are discouraged or forbidden by the same document, so skip them. The current security best practice ([RFC 9700](https://www.rfc-editor.org/rfc/rfc9700)) requires PKCE for public clients and recommends it for every client, and OAuth 2.1 (a draft) requires it for all.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant A as Your API
    participant G as Google
    B->>A: GET /auth/google
    Note right of A: Make state, nonce<br/>and PKCE verifier.<br/>Keep them in a cookie
    A-->>B: Redirect to Google<br/>with state, nonce and<br/>the PKCE challenge
    B->>G: User signs in, consents
    G-->>B: Redirect to /callback<br/>with code and state
    B->>A: GET /callback
    Note right of A: Compare state.<br/>Then call Google
    A->>G: Code, secret, verifier
    G-->>A: ID token (a JWT)
    Note right of A: Verify signature,<br/>issuer, audience,<br/>expiry and nonce
    A-->>B: Session cookie
```

__What each safeguard stops:__

| Parameter | What it is | What it prevents |
|---|---|---|
| `state` | A random value you generate and check when the user returns | __CSRF on the callback__: an attacker making your app accept their authorization code and sign you into their account |
| `nonce` | A random value that Google copies into the ID token | __Token replay__: an old or stolen ID token being accepted for a new login |
| PKCE (`code_challenge`, `code_verifier`) | A secret you create, send only as a hash first, and reveal when exchanging the code | __Code interception__: whoever steals the authorization code cannot exchange it without the verifier ([RFC 7636](https://www.rfc-editor.org/rfc/rfc7636)) |
| Exact `redirect_uri` | Registered in Google's console and compared character by character | __Open redirect__ of the code to an attacker's page |
| ID token checks | Signature (from the provider's published keys), `iss`, `aud`, `exp` | __Forged tokens__ and tokens meant for another app |

The server code below is for a __confidential client__: your backend holds the client secret and does the code exchange, so no token ever reaches the browser. All the provider-specific details sit in one object, so another OIDC provider is a different object, not different code.

```javascript
// server/auth/oidc.js
import { createHash, randomBytes, timingSafeEqual } from 'node:crypto';
import { createRemoteJWKSet, jwtVerify } from 'jose';

const APP_URL = process.env.APP_URL ?? 'http://localhost:5173';

// Everything that differs between providers. These are Google's published endpoints
// (https://accounts.google.com/.well-known/openid-configuration lists them).
export const google = {
  name: 'google',
  authorizeUrl: 'https://accounts.google.com/o/oauth2/v2/auth',
  tokenUrl: 'https://oauth2.googleapis.com/token',
  jwksUrl: 'https://www.googleapis.com/oauth2/v3/certs',
  issuer: ['https://accounts.google.com', 'accounts.google.com'],
  clientId: process.env.GOOGLE_CLIENT_ID,
  clientSecret: process.env.GOOGLE_CLIENT_SECRET,
  redirectUri: `${APP_URL}/api/auth/google/callback`, // must match the console EXACTLY
};

// PKCE: keep the verifier secret, send only its SHA-256 (the "challenge")
export const challengeFor = (verifier) => createHash('sha256').update(verifier).digest('base64url');
export function createPkcePair() {
  const verifier = randomBytes(32).toString('base64url'); // 43 characters, 256 bits
  return { verifier, challenge: challengeFor(verifier) };
}

export function buildAuthorizationRequest(provider) {
  const state = randomBytes(24).toString('base64url');
  const nonce = randomBytes(24).toString('base64url');
  const { verifier, challenge } = createPkcePair();
  const url = new URL(provider.authorizeUrl);
  url.search = new URLSearchParams({
    response_type: 'code',
    client_id: provider.clientId,
    redirect_uri: provider.redirectUri,
    scope: 'openid email profile', // ask for the minimum: this is a login, not access to Google data
    state,
    nonce,
    code_challenge: challenge,
    code_challenge_method: 'S256',
  }).toString();
  return { url: url.toString(), saved: { state, nonce, verifier } };
}

// Constant-time comparison for the state value
export function sameValue(a, b) {
  const x = Buffer.from(String(a)), y = Buffer.from(String(b));
  return x.length === y.length && timingSafeEqual(x, y);
}

export async function exchangeCode(provider, { code, verifier }) {
  const res = await fetch(provider.tokenUrl, {
    method: 'POST',
    headers: { 'content-type': 'application/x-www-form-urlencoded', accept: 'application/json' },
    body: new URLSearchParams({
      grant_type: 'authorization_code',
      code,
      redirect_uri: provider.redirectUri,
      client_id: provider.clientId,
      client_secret: provider.clientSecret,
      code_verifier: verifier,
    }),
    signal: AbortSignal.timeout(5000),
  });
  if (!res.ok) throw new Error(`token endpoint answered ${res.status}`);
  return res.json(); // { id_token, access_token, ... }
}

// jose downloads the provider's public keys, caches them and handles key rotation
const keySets = new Map();
const keysFor = (provider) => {
  if (!keySets.has(provider.jwksUrl)) keySets.set(provider.jwksUrl, createRemoteJWKSet(new URL(provider.jwksUrl)));
  return keySets.get(provider.jwksUrl);
};

export async function verifyIdToken(provider, idToken, expectedNonce) {
  const { payload } = await jwtVerify(idToken, keysFor(provider), {
    issuer: provider.issuer,      // who issued it
    audience: provider.clientId,  // was it issued for MY app?
    algorithms: ['RS256'],        // pin the algorithm (section 19)
  });
  if (payload.nonce !== expectedNonce) throw new Error('nonce mismatch');
  return payload; // { sub, email, email_verified, name, picture, ... }
}
```

```javascript
// server/routes/google.js
import { Router } from 'express';
import { audit } from '../audit.js';
import { createSession, getSession, cookieOptions } from '../auth/sessions.js';
import { hasSecondFactor, startMfaChallenge } from '../auth/mfa.js';
import { google, buildAuthorizationRequest, sameValue, exchangeCode, verifyIdToken } from '../auth/oidc.js';
import { signInOrCreateFromProvider, linkProvider } from '../auth/oauthAccounts.js'; // section 42

export const router = Router();

const APP_URL = process.env.APP_URL ?? 'http://localhost:5173';
const OIDC_COOKIE = process.env.NODE_ENV === 'production' ? '__Host-oidc' : 'oidc';

// A plain link in the page (<a href="/api/auth/google">), NOT a fetch: the browser must navigate
router.get('/', (req, res) => {
  const { url, saved } = buildAuthorizationRequest(google);
  // Lax is required: the user comes back from google.com through a cross-site navigation
  res.cookie(OIDC_COOKIE, JSON.stringify(saved), { ...cookieOptions, sameSite: 'lax', maxAge: 10 * 60_000 });
  res.redirect(url);
});

router.get('/callback', async (req, res) => {
  let saved = null;
  try { saved = JSON.parse(req.cookies?.[OIDC_COOKIE] ?? 'null'); } catch { /* tampered cookie */ }
  res.clearCookie(OIDC_COOKIE, cookieOptions); // single use

  // Only fixed codes go in the redirect, never text from the request
  const fail = (reason) => res.redirect(`${APP_URL}/login?error=${reason}`);

  if (typeof req.query.error === 'string') return fail('cancelled'); // the user pressed Cancel
  if (!saved || typeof req.query.code !== 'string' || !sameValue(req.query.state ?? '', saved.state)) {
    return fail('state');
  }

  let claims;
  try {
    const tokens = await exchangeCode(google, { code: req.query.code, verifier: saved.verifier });
    claims = await verifyIdToken(google, tokens.id_token, saved.nonce);
  } catch (err) {
    console.error('google sign-in failed:', err.message);
    return fail('provider');
  }
  // An address the provider has not verified proves nothing (section 42)
  if (claims.email_verified !== true || typeof claims.email !== 'string') return fail('unverified_email');

  // "Connect Google" from the settings page (section 42): the person is already signed in, so
  // the session must still belong to the user who started the flow
  if (saved.linkUserId) {
    const session = await getSession(req);
    if (session?.user.id !== saved.linkUserId) return fail('session');
    const linked = await linkProvider(saved.linkUserId, google, claims);
    return res.redirect(`${APP_URL}/settings?linked=${linked ? 'google' : 'taken'}`);
  }

  const outcome = await signInOrCreateFromProvider(google, claims);
  if (outcome.error === 'link_required') return fail('link_required');
  if (outcome.error) return fail('unavailable');

  // Same rule as every other door (section 37): an account with MFA still needs the second factor
  if (await hasSecondFactor(outcome.user.id)) {
    await startMfaChallenge(res, outcome.user.id);
    return res.redirect(`${APP_URL}/login/verify`);
  }
  await createSession(res, outcome.user.id, req, { amr: ['google'] });
  await audit('login_succeeded', { userId: outcome.user.id, req, metadata: { method: 'google', created: Boolean(outcome.created) } });
  res.redirect(`${APP_URL}/`);
});
```

In React it is a plain link, because the browser has to leave your page and travel to Google:

```jsx
<a href="/api/auth/google" className="social-button">Continue with Google</a>
```

__Details that matter:__

- __The identity is `(provider, sub)`, never the email.__ `sub` is a stable, unique id for the person at that provider. Emails change, get reused and reassigned. Section 42 builds on this.
- __Check `email_verified`.__ Only trust an address the provider says it verified.
- __Everything is verified by your server.__ Do not accept an ID token posted by the browser, and do not "decode" one without checking the signature (section 19's mistakes apply here too). The tokens never touch the page, so there is nothing in the browser for an attacker to steal.
- __`state` and the other values live in an HttpOnly cookie.__ It is the simplest stateless option for a server-rendered callback. Section 16 explains why `SameSite=Lax` (not Strict) is needed here.
- __The callback never trusts a returned URL.__ It redirects only to fixed paths on your own origin (section 36).
- __Do not store the provider's access token__ unless you really need to call their API. A login does not need it.
- __Keep the client secret on the server.__ A mobile app or a pure single-page app cannot keep a secret and must use PKCE without one (a "public client"), or go through a backend (section 22).

__Providers are not identical.__ Read the documentation of each, and take these as starting points:

| Provider | Standard | Stable user id | Good to know |
|---|---|---|---|
| Google | OIDC | `sub` | Gives `email_verified`. A `hd` claim identifies a Google Workspace domain |
| Microsoft Entra ID | OIDC | `sub` is unique per app. `oid` with `tid` identifies the person across apps in a tenant | The `email` claim is not guaranteed to be verified or even owned by the user. Do not use it to link accounts |
| Apple | OIDC | `sub` | Can hide the real address behind a relay. The name arrives only on the first sign-in |
| GitHub | OAuth 2.0 only (no ID token for user login) | The numeric `id` from the `/user` API | Fetch `/user/emails` and take an address marked both `primary` and `verified` |

__In any language:__ this flow is identical everywhere, and every web framework has a battle-tested OIDC client: `Authlib` or `social-auth` (Python), `Spring Security` (Java), `golang.org/x/oauth2` with `coreos/go-oidc` (Go), `openid-client` or `Auth.js` (Node), `omniauth` (Ruby), `Socialite` (PHP), built-in handlers (ASP.NET Core). Use the library. What you must still do is the account logic that follows: link carefully (section 42).

---

### 42. Linking accounts without creating a backdoor

A person might sign up with email and password, and later press "Continue with Google" using the same address. Should you treat that as the same account? Convenience says yes. Security says: only under strict conditions. The most severe account-takeover bugs in social login are not cryptographic. They are decisions about this question.

__Three attacks:__

| Attack | How it works | Defense |
|---|---|---|
| __Pre-hijacking__ | The attacker signs up with the victim's email __before__ the victim does, setting their own password and leaving the account unverified. The victim later signs in with Google, the app merges the two, and the attacker's password still works | Never keep a password set by someone who never verified the address. When a provider verifies it, __claim__ the account: wipe the password, end sessions and tokens |
| __Unverified provider email__ | A provider (or a misconfigured tenant) lets users put any email in their profile without checking it. The attacker claims the victim's address there and signs in | Link only on `email_verified: true`, and only with providers you trust to verify. Prefer `(provider, sub)` as the key |
| __Auto-merge into a verified account__ | An attacker who controls a provider account with the victim's address is merged into the victim's real account | Do not merge automatically into an account that has already been verified. Make the user sign in first and connect the provider from their settings |

The decision for a returning Google user:

```mermaid
flowchart TD
    A(["Google gives you<br/>sub and a verified email"]) --> B{"Is (google, sub)<br/>already linked?"}
    B -- "Yes" --> C(["Sign in as that user"])
    B -- "No" --> D{"Does a local account<br/>have this email?"}
    D -- "No" --> E(["Create the account<br/>and link it"])
    D -- "Yes, never verified" --> F(["Claim it: wipe the password,<br/>end sessions, link"])
    D -- "Yes, verified" --> G(["Refuse. Ask the user to sign in<br/>and connect Google from settings"])
```

```javascript
// server/auth/oauthAccounts.js
import { query, withTransaction } from '../db.js';
import { endAllSessions } from './revocation.js';

const PUBLIC_COLUMNS = 'id, email, role, email_verified_at, disabled_at';

export async function signInOrCreateFromProvider(provider, claims) {
  const email = claims.email.trim().toLowerCase();

  // 1. A known identity. (provider, sub) is the only stable key
  const known = await query(
    `SELECT u.id, u.email, u.role, u.email_verified_at, u.disabled_at
       FROM oauth_accounts o JOIN users u ON u.id = o.user_id
      WHERE o.provider = $1 AND o.provider_user_id = $2`,
    [provider.name, claims.sub]
  );
  if (known.rows[0]) {
    return known.rows[0].disabled_at ? { error: 'disabled' } : { user: known.rows[0] };
  }

  return withTransaction(async (run) => {
    const link = (userId) =>
      run('INSERT INTO oauth_accounts (provider, provider_user_id, user_id) VALUES ($1, $2, $3)', [provider.name, claims.sub, userId]);

    const { rows } = await run(`SELECT ${PUBLIC_COLUMNS} FROM users WHERE lower(email) = $1 FOR UPDATE`, [email]);
    const existing = rows[0];

    // 2. Nobody has this address: create the account. The provider verified it
    if (!existing) {
      const created = await run(
        `INSERT INTO users (email, email_verified_at) VALUES ($1, now()) RETURNING ${PUBLIC_COLUMNS}`,
        [email]
      );
      await link(created.rows[0].id);
      return { user: created.rows[0], created: true };
    }
    if (existing.disabled_at) return { error: 'disabled' };

    // 3. A local account exists, and its owner never proved the address: it may be a pre-hijacking.
    //    The provider has just proven it, so the account is now THIS person's. Wipe what the
    //    earlier registrant set: password, sessions, refresh tokens and pending links
    if (!existing.email_verified_at) {
      await run('UPDATE users SET password_hash = NULL, email_verified_at = now(), updated_at = now() WHERE id = $1', [existing.id]);
      await endAllSessions(existing.id, run);
      await run('DELETE FROM auth_tokens WHERE user_id = $1', [existing.id]);
      await link(existing.id);
      return { user: { ...existing, email_verified_at: new Date() }, claimed: true };
    }

    // 4. A verified account already exists. NEVER merge by email alone
    return { error: 'link_required' };
  });
}

// Connect a provider to the user who is signed in. false: that identity belongs to someone else
export async function linkProvider(userId, provider, claims) {
  const { rows } = await query(
    `INSERT INTO oauth_accounts (provider, provider_user_id, user_id) VALUES ($1, $2, $3)
     ON CONFLICT DO NOTHING RETURNING user_id`,
    [provider.name, claims.sub, userId]
  );
  return rows.length === 1;
}
```

__Linking from settings__ is the safe way to join the two worlds. The user is signed in (so we know who they are), proves it again just before (section 44), and goes through Google. In the callback, the saved cookie says which user started the link, and the session must still be that user:

```javascript
// server/routes/google.js (continued): connect Google to the account that is signed in
import { requireAuth } from '../middleware/requireAuth.js';
import { requireFreshAuth } from '../middleware/requireFreshAuth.js'; // section 44

router.post('/connect', requireAuth, requireFreshAuth(10 * 60), (req, res) => {
  const { url, saved } = buildAuthorizationRequest(google);
  res.cookie(OIDC_COOKIE, JSON.stringify({ ...saved, linkUserId: req.user.id }), {
    ...cookieOptions, sameSite: 'lax', maxAge: 10 * 60_000,
  });
  res.json({ url }); // the React app does window.location.assign(url)
});
```

The callback from section 41 already has the matching branch (`saved.linkUserId`): it checks that the signed-in session still belongs to the user who started the link, and connects the provider to __that__ account instead of looking one up by email.

__Never remove the last way in.__ Each credential type (password, passkey, linked provider) can be removed, but not all of them. This helper counts the ways a user can still sign in, and the passkey and provider removal routes consult it:

```javascript
// server/auth/loginMethods.js
import { query } from '../db.js';

export async function countLoginMethods(userId) {
  const { rows } = await query(
    `SELECT (SELECT count(*) FROM users WHERE id = $1 AND password_hash IS NOT NULL)
          + (SELECT count(*) FROM passkeys WHERE user_id = $1)
          + (SELECT count(*) FROM oauth_accounts WHERE user_id = $1) AS n`,
    [userId]
  );
  return Number(rows[0].n);
}
```

```javascript
// server/routes/connections.js
import { Router } from 'express';
import { query } from '../db.js';
import { audit } from '../audit.js';
import { requireAuth } from '../middleware/requireAuth.js';
import { requireFreshAuth } from '../middleware/requireFreshAuth.js'; // section 44
import { countLoginMethods } from '../auth/loginMethods.js';

export const router = Router();

router.get('/', requireAuth, async (req, res) => {
  const [providers, passkeys, user] = await Promise.all([
    query('SELECT provider FROM oauth_accounts WHERE user_id = $1', [req.user.id]),
    query('SELECT count(*)::int AS n FROM passkeys WHERE user_id = $1', [req.user.id]),
    query('SELECT password_hash IS NOT NULL AS has_password FROM users WHERE id = $1', [req.user.id]),
  ]);
  res.json({
    hasPassword: user.rows[0].has_password,
    passkeys: passkeys.rows[0].n,
    providers: providers.rows.map((r) => r.provider),
  });
});

router.delete('/:provider', requireAuth, requireFreshAuth(10 * 60), async (req, res) => {
  if ((await countLoginMethods(req.user.id)) < 2) {
    return res.status(409).json({ error: 'This is your only way to sign in. Add a password or a passkey first.' });
  }
  const { rows } = await query(
    'DELETE FROM oauth_accounts WHERE user_id = $1 AND provider = $2 RETURNING provider',
    [req.user.id, req.params.provider]
  );
  if (!rows[0]) return res.status(404).json({ error: 'Not found.' });
  await audit('provider_unlinked', { userId: req.user.id, req, metadata: { provider: rows[0].provider } });
  res.status(204).end();
});
```

__More linking rules:__

- A user who signed up with Google has no password (`password_hash` is `NULL`, section 7). The forgot-password flow offers them a link to __add__ one (section 25).
- If the provider later reports a different email for the same `sub`, the account is still the same person. Do not create a second account, and do not silently rewrite the account's email: ask the user to confirm (section 31).
- Show the connected methods on the account page and send a notification email when one is added or removed (section 54).

__In any language:__ key identities by `(provider, subject)`, link on verified emails only, claim unverified accounts instead of merging into them, never merge into a verified account without the owner signing in, and never delete the last credential.

---

### 43. Single sign-on (SSO) for companies

When you sell to companies, someone in IT will soon ask: "Does it support SSO?" With __single sign-on__ the company's own identity provider (IdP: Okta, Microsoft Entra ID, Google Workspace, Keycloak, Ping and others) authenticates the employees, and your app trusts its answer. The company enforces its own password rules, MFA, offboarding and audit, once, for every app. Your app becomes the __service provider__ (SP, or "relying party").

Two protocols dominate:

| | OIDC | SAML 2.0 |
|---|---|---|
| __Age and format__ | Newer. JSON and JWT | Older (2005). XML |
| __Typical users__ | Modern apps, anything you build now | Enterprise and public-sector software, many existing IdPs |
| __The flow__ | The one in section 41, with a company-specific provider | The browser carries a signed XML __assertion__ from the IdP to your Assertion Consumer Service (ACS) URL |
| __Implement it by__ | The same OIDC client you already have, with configuration per company | A SAML library. Never parse and verify the XML yourself |

__Logging in with SAML:__

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant S as Your app
    participant I as Company IdP
    B->>S: Open the app, enter work email
    Note right of S: Find the company<br/>from the email domain
    S-->>B: Redirect with<br/>an AuthnRequest
    B->>I: Employee signs in<br/>(and uses MFA)
    I-->>B: Signed assertion
    B->>S: POST to the ACS URL
    Note right of S: Verify signature,<br/>audience, time window<br/>and InResponseTo
    S-->>B: Session cookie
```

__What you build around the protocol:__

- __A table of connections__, one row per company: which protocol, the IdP's metadata or endpoints, its signing certificate or JWKS, the email domains it owns, and a flag "SSO required". Each company configures your app in __its__ IdP admin console and sends you the details (or you publish metadata they upload).
- __Home realm discovery__: ask for the work email first, then choose the sign-in method by its domain. Only accept a domain after the company proved it owns it (a DNS TXT record), or anyone could register `acme.com` and capture its employees.
- __"SSO required" must really close the other doors.__ If the company enforces SSO, password login, magic links and social login for its domain must be refused, or a leaked employee password bypasses the company's MFA.
- __Provisioning.__ Just-in-time creation on the first login is the easy option. __SCIM__ ([RFC 7644](https://www.rfc-editor.org/rfc/rfc7644)) lets the IdP create, update and, above all, __deactivate__ accounts automatically. Deactivation is the reason companies ask for it: when someone leaves, their access to your app must end without a ticket to you.
- __Role mapping.__ Map IdP groups to your roles (section 45), and refresh them on every login so a demotion takes effect.
- __Per-company session policy.__ Some customers want shorter sessions or forced re-authentication (section 44).

```javascript
// Sketch: choose the sign-in method for a work email (not part of the runnable project)
async function connectionForEmail(email) {
  const domain = email.split('@')[1]?.toLowerCase();
  const { rows } = await query(
    `SELECT id, protocol, enforce_sso FROM sso_connections WHERE $1 = ANY (verified_domains)`,
    [domain]
  );
  return rows[0] ?? null; // null: an ordinary account, use the normal login
}
```

__SAML pitfalls:__ the attacks on SAML are mostly about XML. In __signature wrapping__ attacks, the attacker adds a second, unsigned assertion next to the signed one, and a naive parser reads the unsigned one. Use a maintained library (`@node-saml/node-saml` or `samlify` for Node, `python3-saml`, `OpenSAML`, `Saml2` for .NET), and make sure it validates: the signature (with the certificate configured for that company, never one embedded in the message), the `Audience` (your SP id), the `Recipient` and `Destination` (your ACS URL), `NotBefore` and `NotOnOrAfter` with a small clock skew, and `InResponseTo` (matches a request you sent). Remember used assertion ids for a short time to prevent replays.

__Build or buy?__ Per-company SSO, SCIM, domain verification and admin screens are a large amount of work, and the details differ among IdPs. Many teams use an identity provider that offers this as a feature (section 58). Knowing the model lets you evaluate it.

__In any language:__ SSO is the same two protocols everywhere. Pick a vetted SAML or OIDC library for your stack, store configuration per customer, route by verified domain, and enforce "SSO required" server-side.

---

### 44. Step-up authentication and sensitive actions

Being signed in does not mean being sure it is the owner __right now__. A laptop left open, a stolen session cookie, or a malicious browser extension all give someone a valid session. For actions where abuse hurts, ask the user to prove their identity again, even though they have a session. This is called __re-authentication__ or __step-up authentication__ (GitHub calls it "sudo mode").

__Which actions deserve it:__

| Action | Why |
|---|---|
| Change password, email or phone | These are the keys to recovery |
| Add or remove MFA, a passkey or a linked provider | They change who can get in |
| Create or view API keys, export data | Data and access can leave the building |
| Delete the account, change payment details, invite or remove admins | Irreversible or costly |
| Anything an admin can do on other people's accounts | Impersonation is the most dangerous capability |

The mechanism is small. Every session records __when__ the user last proved who they are (`authenticated_at`, set at login, and the `amr` list of how, both from section 15). A middleware refuses the request when that proof is too old, and a separate endpoint refreshes it after the user types their credentials again:

```javascript
// server/middleware/requireFreshAuth.js
// Use it AFTER requireAuth: router.post('/x', requireAuth, requireFreshAuth(10 * 60), handler)
export const requireFreshAuth = (maxAgeSeconds) => (req, res, next) => {
  const ageSeconds = (Date.now() - new Date(req.authenticatedAt).getTime()) / 1000;
  if (!(ageSeconds <= maxAgeSeconds)) {
    // Not "401 you are logged out". A specific code lets the front end ask for the password and retry
    return res.status(401).json({ error: 'reauth_required', message: 'Please confirm it is you to continue.' });
  }
  next();
};
```

```javascript
// server/routes/reauth.js
import { Router } from 'express';
import { query } from '../db.js';
import { audit } from '../audit.js';
import { requireAuth } from '../middleware/requireAuth.js';
import { createLimiter } from '../auth/rateLimit.js';
import { verifyPassword, DUMMY_HASH } from '../auth/passwords.js';
import { hasSecondFactor, verifyUserTotp, useRecoveryCode } from '../auth/mfa.js';

export const router = Router();
const attempts = createLimiter({ windowMs: 15 * 60_000, max: 8 }); // per user, like the login throttle

// The user types their password again (and an MFA code if the account has one)
router.post('/reauth', requireAuth, async (req, res) => {
  if (attempts.isBlocked(req.user.id)) return res.status(429).json({ error: 'Too many attempts. Try again later.' });

  const password = typeof req.body?.password === 'string' ? req.body.password : '';
  const { rows } = await query('SELECT password_hash FROM users WHERE id = $1', [req.user.id]);
  const hash = rows[0]?.password_hash;
  let ok = await verifyPassword(hash ?? DUMMY_HASH, password); // same time whether or not a hash exists
  ok = ok && Boolean(hash);

  if (ok && (await hasSecondFactor(req.user.id))) {
    const code = typeof req.body?.code === 'string' ? req.body.code.trim() : '';
    ok = /^\d{6}$/.test(code) ? await verifyUserTotp(req.user.id, code) : await useRecoveryCode(req.user.id, code);
  }
  if (!ok) {
    attempts.hit(req.user.id);
    await audit('reauth_failed', { userId: req.user.id, req });
    return res.status(401).json({ error: 'That did not match. Try again.' });
  }

  attempts.reset(req.user.id);
  await query('UPDATE sessions SET authenticated_at = now() WHERE id_hash = $1', [req.sessionId]);
  await audit('reauth_succeeded', { userId: req.user.id, req });
  res.json({ ok: true });
});
```

__Accounts without a password__ re-authenticate with what they have: a passkey (run the sign-in ceremony of section 39 and update `authenticated_at`), a fresh Google sign-in (send `prompt=login` and `max_age=0` to the provider and check the `auth_time` claim), or an emailed one-time code.

__In React__, the `api()` wrapper (section 52) catches the `reauth_required` code, opens a dialog, and retries the original request when the user confirms. The user never loses what they were doing:

```jsx
// client/src/components/ReauthDialog.jsx
import { useState } from 'react';
import { api } from '../api/http'; // section 52

// `onDone` lets the wrapper retry the request that was refused
export default function ReauthDialog({ onDone, onCancel }) {
  const [password, setPassword] = useState('');
  const [code, setCode] = useState('');
  const [error, setError] = useState('');

  async function submit(e) {
    e.preventDefault();
    setError('');
    try {
      await api('/api/auth/reauth', { method: 'POST', body: { password, code } });
      onDone();
    } catch (err) {
      setError(err.status === 429 ? 'Too many attempts. Please wait.' : err.message);
    }
  }

  return (
    <dialog open aria-labelledby="reauth-title">
      <form onSubmit={submit}>
        <h2 id="reauth-title">Confirm it is you</h2>
        <label>Password <input type="password" autoComplete="current-password" value={password}
                               onChange={(e) => setPassword(e.target.value)} required /></label>
        <label>Authenticator code (if you use one) <input inputMode="numeric" autoComplete="one-time-code"
                               value={code} onChange={(e) => setCode(e.target.value)} /></label>
        {error && <p role="alert">{error}</p>}
        <button>Continue</button>
        <button type="button" onClick={onCancel}>Cancel</button>
      </form>
    </dialog>
  );
}
```

__Design choices:__

- __How long is "recent"?__ Five to fifteen minutes is typical. Use a shorter window for the most dangerous actions (deleting an account, viewing secrets).
- __Do not make the whole app step up constantly.__ Re-authentication that appears too often teaches people to type their password without thinking, which is what phishers want.
- __OAuth APIs have a standard for this__: [RFC 9470](https://www.rfc-editor.org/rfc/rfc9470) lets an API answer `401` with `error="insufficient_user_authentication"` and tell the client how recently or how strongly the user must authenticate. The `auth_time`, `acr` and `amr` claims of OIDC carry the same information in tokens.
- __Risk-based (adaptive) authentication__ asks for more only when something looks unusual: a new device, a new country, many recent failures, a sensitive action at an odd time. It adds a decision layer on top of the same primitives (CAPTCHA, MFA, re-authentication) and needs good signals to avoid annoying real users.
- __Step-up is not a replacement for authorization.__ It asks "is this really Ana?", not "may Ana do this?" (Part 7).

__In any language:__ record when and how the session was authenticated, check that age on sensitive routes, and give clients a distinguishable error to prompt for re-authentication. Many frameworks call it "sudo mode", "fresh login" (Flask-Login `fresh_login_required`) or "recent authentication".

---

## Part 7: Authorization

Parts 2 to 6 answered "who are you?". This part answers the harder question: "what may you do?" It deserves its own part because it is where most real-world breaches happen. In the [OWASP Top 10:2025](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/), Broken Access Control is still the number one risk (and it now includes server-side request forgery), and OWASP found some form of it in every application it tested.

### 45. Authorization models: roles, attributes and relationships

Authentication happens once per session. __Authorization happens on every request__, for every resource, and it never ends at the login screen. A request arrives with a proven identity, and the server must decide: may __this__ user perform __this__ action on __this__ resource, right now?

__The rule behind everything in this part:__ the decision is made on the __server__, on __every__ request, and the answer is __no unless a rule says yes__ (deny by default). A hidden button in React is a convenience, not a lock (section 53).

__The common models:__

| Model | How it decides | Example | Good for | Watch out for |
|---|---|---|---|---|
| __Role flag__ | One column on the user | `users.role = 'admin'` | Tiny apps, platform staff | It cannot express "admin of company A, viewer in company B" |
| __ACL__ (access control list) | A list per resource of who may do what | "Ana may edit document 7" | Sharing individual files or items | Gets unmanageable at scale. Who can see this? needs a scan of every list |
| __RBAC__ (role-based) | Users hold roles, roles hold permissions | `member` may create projects | Most business apps. Easy to explain and audit | "Role explosion" when you need exceptions. Roles do not know about the specific resource |
| __ABAC__ (attribute-based) | A policy over attributes of the user, the resource and the context | "Doctors may read records of their own department, during working hours" | Fine-grained, contextual rules | Policies are code. They need good tests and tooling to stay understandable |
| __ReBAC__ (relationship-based) | Access follows relationships in a graph | "Editors of a folder may edit the documents inside it" | Sharing models like Google Drive or GitHub | Needs a relationship store. Systems inspired by Google's Zanzibar paper (OpenFGA, SpiceDB) exist for it |

Most applications end up with __RBAC for the broad strokes plus a few attribute or ownership rules__ for the exceptions. That is what the next section builds: roles per organization, and a rule like "members may edit only the projects they created".

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A{"One global split:<br/>admin or not?"} -- "Yes" --> R1(["A role column<br/>on the user"])
    A -- "No" --> B{"Do people belong to<br/>teams or companies?"}
    B -- "Yes" --> R2(["RBAC per organization"])
    B -- "No" --> C{"Do you share<br/>single items?"}
    C -- "Yes" --> R3(["ACL or ReBAC<br/>on top of roles"])
    C -- "No" --> R2
    R2 --> D{"Rules depend on<br/>the item or situation?"}
    D -- "Yes" --> R4(["Add attribute rules<br/>(owner, status, time)"])
    D -- "No" --> R5(["Roles are enough"])
```

__Principles that apply to every model:__

- __Deny by default.__ A new endpoint, a new role or a new permission starts with no access.
- __Least privilege.__ Give each role only what it needs. People who only read should not be able to write.
- __Check the object, not just the action.__ "May this user edit projects?" is not enough. The question is "may this user edit __this__ project?" (section 47).
- __Centralize the rules.__ One place (a `can()` function, a policy file) is easier to review and test than `if (user.role === 'admin')` scattered across fifty handlers.
- __Never trust a role sent by the client.__ Not in the body, not in a header, not in a field of the user profile update (mass assignment, section 47).
- __Separation of duties.__ The person who creates a payment should not be the only one who can approve it.
- __Log denials__ (section 54). A spike in 403s is often the first sign of someone probing.
- __Roles can change.__ Read the role from the database on each request (as below), or accept that a role inside a long-lived token is stale until it expires (section 19).

__In any language:__ these models are independent of the language. Libraries that express them: `Casbin` (many languages), `CASL` (JavaScript), `Pundit` and `CanCanCan` (Ruby), Django permissions and `django-guardian` (Python), Spring Security (Java), policies and gates in Laravel and ASP.NET Core, and Open Policy Agent (OPA) or Cedar for policy-as-code across services.

---

### 46. Implementing RBAC and ownership rules in Node

The example is a small multi-tenant product. People belong to __organizations__ (companies, teams), hold a __role__ in each one, and organizations own __projects__:

```mermaid
erDiagram
    users ||--o{ memberships : "belongs through"
    organizations ||--o{ memberships : "has members"
    organizations ||--o{ projects : "owns"
    memberships {
        uuid org_id PK
        uuid user_id PK
        text role
    }
    projects {
        uuid id PK
        uuid org_id FK
        uuid created_by FK
        text name
    }
```

```sql
-- schema.sql (continued): organizations, memberships and projects (sections 45 to 48)
CREATE TABLE organizations (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name       text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);

-- Who belongs to which organization, and with which role. The role is per organization
CREATE TABLE memberships (
  org_id  uuid NOT NULL REFERENCES organizations (id) ON DELETE CASCADE,
  user_id uuid NOT NULL REFERENCES users (id) ON DELETE CASCADE,
  role    text NOT NULL CHECK (role IN ('owner', 'admin', 'member', 'viewer')),
  PRIMARY KEY (org_id, user_id)
);
CREATE INDEX memberships_user_idx ON memberships (user_id);

CREATE TABLE projects (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id     uuid NOT NULL REFERENCES organizations (id) ON DELETE CASCADE,
  name       text NOT NULL,
  created_by uuid REFERENCES users (id) ON DELETE SET NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX projects_org_idx ON projects (org_id);
```

__Where do roles and permissions live?__ Roles are __data__ (who holds which role, in the database). What each role may do is __code__: it is reviewed in pull requests, versioned with the application and trivially testable. Move it to the database only when customers must define their own roles.

```javascript
// server/auth/permissions.js
export const PERMISSIONS = {
  owner:  ['project:read', 'project:create', 'project:update', 'project:delete', 'member:read', 'member:manage', 'apikey:manage'],
  admin:  ['project:read', 'project:create', 'project:update', 'project:delete', 'member:read', 'member:manage', 'apikey:manage'],
  member: ['project:read', 'project:create', 'project:update', 'member:read'],
  viewer: ['project:read', 'member:read'],
};

export const ROLE_RANK = { viewer: 1, member: 2, admin: 3, owner: 4 };

// Unknown role or unknown permission: no (deny by default)
export const can = (role, permission) => Object.hasOwn(PERMISSIONS, role) && PERMISSIONS[role].includes(permission);

// An attribute rule on top of the role (ABAC-style): members may change only their OWN projects.
// Admins and owners may change any project of the organization
export function canUpdateProject({ role }, project, userId) {
  if (!can(role, 'project:update')) return false;
  return role === 'member' ? project.created_by === userId : true;
}
```

Two middlewares do the plumbing. The first finds out __who the caller is in this organization__, and the second checks one permission:

```javascript
// server/middleware/authorize.js
import { query } from '../db.js';
import { audit } from '../audit.js';
import { can } from '../auth/permissions.js';

const UUID = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;
export const isUuid = (value) => typeof value === 'string' && UUID.test(value);

// Use after requireAuth, on routes that have :orgId in the path
export async function loadMembership(req, res, next) {
  const { orgId } = req.params;
  if (!isUuid(orgId)) return res.status(404).json({ error: 'Not found.' });

  const { rows } = await query('SELECT role FROM memberships WHERE org_id = $1 AND user_id = $2', [orgId, req.user.id]);
  // Not a member: answer 404, so outsiders cannot even tell that this organization exists
  if (!rows[0]) return res.status(404).json({ error: 'Not found.' });

  req.membership = { orgId, role: rows[0].role };
  next();
}

export const requirePermission = (permission) => async (req, res, next) => {
  if (can(req.membership?.role, permission)) return next();
  await audit('access_denied', { userId: req.user?.id ?? null, req, metadata: { permission, orgId: req.membership?.orgId } });
  res.status(403).json({ error: 'forbidden', message: 'You do not have permission to do that.' });
};

// For the few platform-wide staff functions (users.role). Not for customer data
export const requireGlobalRole = (role) => (req, res, next) =>
  req.user?.role === role ? next() : res.status(403).json({ error: 'forbidden' });
```

The routes use them like building blocks. Notice the `org_id` in __every__ query. It is the heart of the next section:

```javascript
// server/routes/projects.js
import { Router } from 'express';
import { query } from '../db.js';
import { audit } from '../audit.js';
import { requireAuth } from '../middleware/requireAuth.js';
import { loadMembership, requirePermission, isUuid } from '../middleware/authorize.js';
import { canUpdateProject } from '../auth/permissions.js';

// mounted at /api/orgs/:orgId/projects, hence mergeParams
export const router = Router({ mergeParams: true });
router.use(requireAuth, loadMembership);

router.get('/', requirePermission('project:read'), async (req, res) => {
  const { rows } = await query(
    'SELECT id, name, created_by, created_at FROM projects WHERE org_id = $1 ORDER BY created_at',
    [req.membership.orgId]
  );
  res.json({ projects: rows });
});

router.post('/', requirePermission('project:create'), async (req, res) => {
  const name = typeof req.body?.name === 'string' ? req.body.name.trim().slice(0, 120) : '';
  if (!name) return res.status(400).json({ error: 'A name is required.' });
  // org_id comes from the verified membership, NEVER from the request body
  const { rows } = await query(
    'INSERT INTO projects (org_id, name, created_by) VALUES ($1, $2, $3) RETURNING id, name, created_by',
    [req.membership.orgId, name, req.user.id]
  );
  res.status(201).json({ project: rows[0] });
});

// The project is looked up WITH its organization: an id from another organization finds nothing
async function findProject(req) {
  if (!isUuid(req.params.id)) return null;
  const { rows } = await query(
    'SELECT id, name, created_by FROM projects WHERE id = $1 AND org_id = $2',
    [req.params.id, req.membership.orgId]
  );
  return rows[0] ?? null;
}

router.get('/:id', requirePermission('project:read'), async (req, res) => {
  const project = await findProject(req);
  if (!project) return res.status(404).json({ error: 'Not found.' });
  res.json({ project });
});

router.patch('/:id', requirePermission('project:update'), async (req, res) => {
  const project = await findProject(req);
  if (!project) return res.status(404).json({ error: 'Not found.' });
  // Role says "may update projects". The attribute rule says "this one?"
  if (!canUpdateProject(req.membership, project, req.user.id)) {
    return res.status(403).json({ error: 'forbidden', message: 'Members can only change their own projects.' });
  }
  // Allow-list of changeable fields. Never pass req.body straight into an UPDATE (mass assignment, section 47)
  const name = typeof req.body?.name === 'string' ? req.body.name.trim().slice(0, 120) : project.name;
  const { rows } = await query('UPDATE projects SET name = $1 WHERE id = $2 AND org_id = $3 RETURNING id, name', [
    name, project.id, req.membership.orgId,
  ]);
  res.json({ project: rows[0] });
});

router.delete('/:id', requirePermission('project:delete'), async (req, res) => {
  const { rows } = await query('DELETE FROM projects WHERE id = $1 AND org_id = $2 RETURNING id', [
    isUuid(req.params.id) ? req.params.id : null, req.membership.orgId,
  ]);
  if (!rows[0]) return res.status(404).json({ error: 'Not found.' });
  await audit('project_deleted', { userId: req.user.id, req, metadata: { projectId: rows[0].id, orgId: req.membership.orgId } });
  res.status(204).end();
});
```

__Managing roles is itself a privileged operation__, and role endpoints are a classic route to privilege escalation. The rules: nobody can grant a role higher than their own, nobody can change the role of someone above them, and an organization must never be left without an owner:

```javascript
// server/routes/orgs.js
import { Router } from 'express';
import { query, withTransaction } from '../db.js';
import { audit } from '../audit.js';
import { requireAuth } from '../middleware/requireAuth.js';
import { loadMembership, requirePermission, isUuid } from '../middleware/authorize.js';
import { PERMISSIONS, ROLE_RANK, can } from '../auth/permissions.js';

export const router = Router();
router.use(requireAuth);

router.get('/', async (req, res) => {
  const { rows } = await query(
    `SELECT o.id, o.name, m.role FROM memberships m JOIN organizations o ON o.id = m.org_id
      WHERE m.user_id = $1 ORDER BY o.created_at`,
    [req.user.id]
  );
  // The permissions of each role go along, so the React app can show only what the user may do (section 53)
  res.json({ organizations: rows.map((o) => ({ ...o, permissions: PERMISSIONS[o.role] })) });
});

// The creator becomes the owner, in one transaction
router.post('/', async (req, res) => {
  const name = typeof req.body?.name === 'string' ? req.body.name.trim().slice(0, 120) : '';
  if (!name) return res.status(400).json({ error: 'A name is required.' });
  const org = await withTransaction(async (run) => {
    const { rows } = await run('INSERT INTO organizations (name) VALUES ($1) RETURNING id, name', [name]);
    await run(`INSERT INTO memberships (org_id, user_id, role) VALUES ($1, $2, 'owner')`, [rows[0].id, req.user.id]);
    return rows[0];
  });
  res.status(201).json({ organization: { ...org, role: 'owner' } });
});

router.get('/:orgId/members', loadMembership, requirePermission('member:read'), async (req, res) => {
  const { rows } = await query(
    `SELECT u.id, u.email, m.role FROM memberships m JOIN users u ON u.id = m.user_id
      WHERE m.org_id = $1 ORDER BY u.email`,
    [req.membership.orgId]
  );
  res.json({ members: rows });
});

router.patch('/:orgId/members/:userId', loadMembership, requirePermission('member:manage'), async (req, res) => {
  const newRole = req.body?.role;
  if (typeof newRole !== 'string' || !Object.hasOwn(ROLE_RANK, newRole) || !isUuid(req.params.userId)) {
    return res.status(400).json({ error: 'Choose a valid role.' });
  }

  const result = await withTransaction(async (run) => {
    // Lock the organization's memberships so two simultaneous changes cannot remove the last owner,
    // and so the caller's rank is read at the moment of the change, not at the start of the request
    const { rows } = await run('SELECT user_id, role FROM memberships WHERE org_id = $1 FOR UPDATE', [req.membership.orgId]);
    const caller = rows.find((m) => m.user_id === req.user.id);
    const callerRank = caller && can(caller.role, 'member:manage') ? ROLE_RANK[caller.role] : 0;
    if (ROLE_RANK[newRole] > callerRank) return { status: 403, message: 'You cannot grant a role higher than your own.' };
    const target = rows.find((m) => m.user_id === req.params.userId);
    if (!target) return { status: 404 };
    if (ROLE_RANK[target.role] > callerRank) return { status: 403, message: 'You cannot change someone with a higher role.' }; // nobody above you
    const owners = rows.filter((m) => m.role === 'owner');
    if (target.role === 'owner' && newRole !== 'owner' && owners.length === 1) return { status: 409 };
    await run('UPDATE memberships SET role = $1 WHERE org_id = $2 AND user_id = $3', [newRole, req.membership.orgId, target.user_id]);
    return { status: 200, from: target.role };
  });

  if (result.status === 404) return res.status(404).json({ error: 'Not found.' });
  if (result.status === 403) return res.status(403).json({ error: 'forbidden', message: result.message });
  if (result.status === 409) return res.status(409).json({ error: 'An organization needs at least one owner.' });
  await audit('member_role_changed', { userId: req.user.id, req, metadata: { target: req.params.userId, from: result.from, to: newRole } });
  res.json({ ok: true });
});
```

Wire the routers in `app.js` (the full wiring is in the BONUS section):

```javascript
// In server/app.js (the authorization routes)
app.use('/api/orgs', orgsRouter);                     // list, create, members
app.use('/api/orgs/:orgId/projects', projectsRouter); // the resources
```

__Notes:__

- __The role comes from the database on every request.__ If an admin demotes someone, the next request already reflects it. (If you embed roles in a JWT, the old role lives until the token expires: section 19.)
- __A `viewer` who tries to create a project gets `403`__ (they know the project list exists, because they can read it). __A stranger gets `404`__ (they should not learn that the organization exists). Section 47 explains this choice.
- __`created_by` and `org_id` are never read from the request body.__ They come from the session and from the verified membership.
- __Authentication versus authorization in status codes:__ `401` means "I do not know who you are" (log in), `403` means "I know who you are, and the answer is no".

__In any language:__ load the caller's role for the resource's tenant, check a permission through one central function, scope every query by tenant, and add attribute rules (owner, status) after the role check. Never accept `org_id`, `owner_id` or `role` from the client.

---

### 47. Broken access control: IDOR and its relatives

The single most common authorization bug has a friendly name: __IDOR__, Insecure Direct Object Reference (also called BOLA, Broken Object Level Authorization, in API security). The app authenticates the user, but then trusts the id in the URL:

```javascript
// VULNERABLE: logged in is not the same as allowed
router.get('/api/invoices/:id', requireAuth, async (req, res) => {
  const { rows } = await query('SELECT * FROM invoices WHERE id = $1', [req.params.id]);
  res.json(rows[0]);
});
// Ana (invoice 1041) tries /api/invoices/1040, then 1039, then 1038... and reads everyone's invoices.
```

```javascript
// FIXED: the owner (or the tenant) is part of the query
router.get('/api/invoices/:id', requireAuth, async (req, res) => {
  const { rows } = await query('SELECT id, total FROM invoices WHERE id = $1 AND owner_id = $2', [req.params.id, req.user.id]);
  if (!rows[0]) return res.status(404).json({ error: 'Not found.' });
  res.json(rows[0]);
});
```

Random ids (UUIDs) make guessing harder, and they are a good idea, but they are __not__ an access control: ids leak through logs, emails, referrer headers, shared screenshots and old links. The check must be there regardless.

__The family of access-control bugs:__

| Bug | What it looks like | Defense |
|---|---|---|
| __IDOR / BOLA__ | Changing an id in the URL or body returns someone else's data | Scope every query by owner or tenant. Check the object, not only the route |
| __Missing function-level checks (BFLA)__ | A normal user calls `/api/admin/users` directly because only the menu was hidden | A permission check on __every__ route. Deny by default |
| __Mass assignment__ | `PATCH /me` with `{"role": "admin"}` and the server copies the whole body into the row | An allow-list of changeable fields. Never `UPDATE users SET ...req.body` |
| __Privilege escalation through role endpoints__ | A manager grants themselves "owner" | Rank checks, "last owner" protection (section 46) |
| __Forced browsing__ | Guessing `/reports/export-all.csv` or `/uploads/other-user/passport.pdf` | Authorization on file downloads too. Do not rely on obscure URLs |
| __Tampered tokens or cookies__ | Editing a `role=user` cookie or an unsigned token | Signed or server-side state only (sections 15 and 19) |
| __Path traversal__ | `GET /files?name=../../etc/passwd` | Resolve paths, then check they stay inside the allowed folder. Better: map ids to files, not names |
| __Server-side request forgery (SSRF)__ | The server fetches a URL supplied by the user and reaches internal services (cloud metadata, admin panels) | Allow-list destinations, block private address ranges, do not forward responses blindly |
| __CORS misconfiguration__ | Credentials allowed for any origin | An explicit allow-list (section 35) |

__Mass assignment, concretely.__ Frameworks make it easy to take a request body and hand it to the database layer. That convenience is also the bug:

```javascript
// VULNERABLE: the client decides which columns change
await User.update(req.body, { where: { id: req.user.id } });
// POST { "displayName": "Ana", "role": "admin", "emailVerified": true }

// SAFE: name the fields, ignore everything else
const { displayName } = req.body ?? {};
await query('UPDATE profiles SET display_name = $1 WHERE user_id = $2', [String(displayName).slice(0, 80), req.user.id]);
```

__404 or 403?__

| Situation | Answer | Reason |
|---|---|---|
| The resource belongs to someone else, and its existence is itself private (invoices, other tenants, private profiles) | `404` | `403` would confirm "this exists", which helps an attacker enumerate |
| The caller can see the resource but lacks the permission for this action (a viewer trying to delete) | `403` | They already know it exists. A clear answer helps legitimate users |
| The caller is not authenticated | `401` | Different problem: prove who you are first |

__Make the safe path the easy path.__ Teams stay safe when the secure version is the one that takes the least typing:

- A small helper per resource (`findProject(req)` above) that __always__ scopes by tenant, so handlers never write the raw query.
- Database defense in depth, so that a forgotten `WHERE` does not leak (section 48).
- A test that visits every route without credentials and expects `401` (an allow-list for the few public ones):

```javascript
// An automated "default deny" check (Node 20+ built-in test runner, supertest or fetch against a running app)
import test from 'node:test';
import assert from 'node:assert/strict';

const PUBLIC = new Set(['POST /api/auth/login', 'POST /api/auth/signup', 'GET /api/health']);
const routes = listRoutes(app); // e.g. with express-list-endpoints

for (const { method, path } of routes) {
  if (PUBLIC.has(`${method} ${path}`)) continue;
  test(`${method} ${path} requires authentication`, async () => {
    const res = await fetch(base + path.replace(/:\w+/g, '00000000-0000-0000-0000-000000000000'), { method });
    assert.ok([401, 404].includes(res.status), `got ${res.status}`);
  });
}
```

- __Two-user tests__: for every resource, create it as user A and try to read, change and delete it as user B. This is the single most valuable authorization test, and the examples of this tutorial are tested exactly that way.

__In any language:__ treat every identifier from the client as hostile. Look resources up through the owner or tenant, check the permission centrally, copy only allow-listed fields from request bodies, and write the two-user test.

---

### 48. Multi-tenancy and row-level security

A __multi-tenant__ application serves many customers (tenants: companies, teams, workspaces) from one deployment. The nightmare scenario is one tenant seeing another's data. There are three ways to organize the data, and the choice is about isolation versus cost:

| Layout | How | Isolation | Cost and effort |
|---|---|---|---|
| __Shared tables, `org_id` column__ | Every row says which tenant owns it (this tutorial) | Logical: every query must remember the filter | Cheapest. Scales to many small tenants. The usual choice |
| __Schema per tenant__ | A Postgres schema for each customer | Stronger | Migrations run per tenant. Hard past a few thousand tenants |
| __Database per tenant__ | A separate database for each customer | Strongest. Per-customer backup and residency | Most expensive. Suited to few, large or regulated customers |

With shared tables, one forgotten `WHERE org_id = ...` in one query leaks data. Code review catches most of them, tests catch more, and __the database itself can be the last wall__: PostgreSQL __row-level security__ (RLS) attaches a rule to the table, and the database silently hides every row that does not satisfy it, whatever the application's SQL says.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["Request"] --> B["App checks the user's<br/>membership of the org"]
    B --> C["Transaction sets app.org_id"]
    C --> D["Query runs,<br/>even a careless one"]
    D --> E["Database RLS policy<br/>filters the rows"]
    E --> F(["Only this tenant's<br/>rows come back"])
```

```sql
-- schema.sql (continued): row-level security (section 48)

-- The application connects as THIS role. It owns nothing and is not a superuser,
-- because owners and superusers skip row-level security.
CREATE ROLE app_user NOLOGIN;  -- in production: a role with LOGIN and a password from your secret manager
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_user;

ALTER TABLE projects ENABLE ROW LEVEL SECURITY;

-- current_setting(..., true) returns NULL (or an empty string, after a transaction that set it ended).
-- NULLIF turns both into NULL, and a comparison with NULL is never true. If the application forgets
-- to set the tenant, it sees NOTHING. That is the safe failure
CREATE POLICY tenant_isolation ON projects
  USING (org_id = NULLIF(current_setting('app.org_id', true), '')::uuid)
  WITH CHECK (org_id = NULLIF(current_setting('app.org_id', true), '')::uuid);
```

`USING` filters what can be read, updated or deleted, and `WITH CHECK` stops inserting or moving a row into another tenant. The application sets the tenant at the start of a transaction:

```javascript
// server/db.js (continued): run work as one tenant
export async function withTenant(orgId, work) {
  return withTransaction(async (run) => {
    // The third argument `true` makes the setting local to this transaction (like SET LOCAL)
    await run(`SELECT set_config('app.org_id', $1, true)`, [orgId]);
    return work(run);
  });
}
```

```javascript
// Usage: even this deliberately careless query only returns the current tenant's rows
const rows = await withTenant(req.membership.orgId, async (run) => (await run('SELECT * FROM projects')).rows);
```

__The traps:__

- __Transaction-local only.__ With a connection pool, a plain `SET app.org_id = ...` stays on the connection and leaks into the __next request__ that borrows it, which is worse than having no protection. `set_config(..., true)` inside a transaction resets automatically at commit or rollback.
- __The application role must not be the table owner or a superuser.__ Both bypass RLS. Run migrations with an owner role, and run the app with `app_user`. (`ALTER TABLE ... FORCE ROW LEVEL SECURITY` also applies it to the owner.)
- __Cover every table that has tenant data__, and the ones reached through views, joins or functions. Views run with their owner's rights unless created with `security_invoker` (PostgreSQL 15 and later).
- __Test it with the policy as the only protection__: a query without any `WHERE` must return only your own tenant.
- __RLS is a seatbelt, not a steering wheel.__ Keep the application-level checks too. RLS cannot express "members may edit only their own projects" as clearly as code, and it does not help when the code reads data into a cache.

__Beyond the database, tenant data hides in other places.__ Isolation must hold in each of them:

| Place | The leak | The fix |
|---|---|---|
| __Caches__ (Redis, CDN, in-memory) | A key like `projects:list` shared by all tenants | Put the tenant in every key: `org:{id}:projects` |
| __File storage__ | `/uploads/report.pdf` readable by anyone with the link | Per-tenant prefixes, signed short-lived URLs, authorization on download |
| __Search indexes__ | One index with no tenant filter | A mandatory tenant filter in every query, or one index per tenant |
| __Background jobs__ | A job that loses the tenant context and runs across all rows | Pass the tenant id in the job and set it before running |
| __Logs and error reports__ | One tenant's data in another's support view | Keep tenant ids in logs. Restrict who can read raw logs |
| __Emails__ | The wrong "from" or link domain | Build links from the tenant's own configuration |
| __Identity__ | The same email in two tenants | Decide: one global user with memberships (this tutorial) or separate users per tenant |

__How does the request say which tenant it means?__ By the URL path (`/api/orgs/:orgId/...`, as here), by subdomain (`acme.example.com`) or by a header. Whichever you choose, the server must __verify that the signed-in user belongs to that tenant__ (the membership check) and must never assume it. A tenant claim inside a JWT is fine only as a hint that is rechecked for sensitive operations.

__In any language:__ every tenant-owned row carries a tenant id, every query is scoped by it, and the database enforces it a second time. Row-level security exists in PostgreSQL, SQL Server and Oracle. MySQL does not have it (use views or application filters, or isolate by database).

---

### 49. API keys and machine-to-machine access

Not every caller is a person in a browser. Scripts, integrations, CI jobs and other services need to call your API without a login form. The mechanism differs, and so do the risks:

| Mechanism | What it is | Typical use |
|---|---|---|
| __API key__ (personal access token) | A long random secret that a user or organization creates | Scripts and integrations written by your customers |
| __OAuth 2.0 client credentials__ ([RFC 6749, section 4.4](https://www.rfc-editor.org/rfc/rfc6749#section-4.4)) | The client exchanges its id and secret for a short-lived access token | Service-to-service calls in a larger system |
| __Mutual TLS__ | Both sides present certificates | High-security internal traffic |
| __Cloud workload identity__ | The platform issues short-lived credentials to a running service | Services inside AWS, GCP or Azure, with no stored secret at all |
| __Signed requests__ (webhooks) | The sender signs the body with a shared secret | Receiving events from other systems |

__Designing an API key.__ Treat it like a password for a robot. It must be revocable, limited in power, traceable to an owner and visible in logs without being exposed:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["User creates a key in the dashboard"] --> B["Server makes 32 random bytes<br/>and a readable prefix"]
    B --> C["Stores the prefix and the SHA-256 only"]
    C --> D(["Shows the full key exactly once"])
    D --> E["Client sends it as<br/>Authorization: Bearer"]
    E --> F["Server hashes it, finds the row,<br/>checks expiry, scope and revocation"]
```

```sql
-- schema.sql (continued): API keys (section 49)
CREATE TABLE api_keys (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id       uuid NOT NULL REFERENCES organizations (id) ON DELETE CASCADE,
  created_by   uuid REFERENCES users (id) ON DELETE SET NULL,
  name         text NOT NULL,
  prefix       text NOT NULL,                      -- the first characters, safe to show: "bl_live_Ab3dE9"
  key_hash     text NOT NULL UNIQUE,               -- SHA-256 of the whole key
  scopes       text[] NOT NULL,                    -- what the key may do, e.g. {projects:read}
  last_used_at timestamptz,
  expires_at   timestamptz,
  revoked_at   timestamptz,
  created_at   timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX api_keys_org_idx ON api_keys (org_id);
```

```javascript
// server/auth/apiKeys.js
import { query } from '../db.js';
import { newToken, sha256 } from './tokens.js';

export const SCOPES = ['projects:read', 'projects:write'];

// The visible prefix identifies the kind of secret, which also lets secret scanners find leaked keys
export async function createApiKey({ orgId, userId, name, scopes, expiresInDays = 90 }) {
  const key = `bl_live_${newToken(32)}`;
  const { rows } = await query(
    `INSERT INTO api_keys (org_id, created_by, name, prefix, key_hash, scopes, expires_at)
     VALUES ($1, $2, $3, $4, $5, $6, now() + ($7 * interval '1 day'))
     RETURNING id, name, prefix, scopes, expires_at`,
    [orgId, userId, name, key.slice(0, 14), sha256(key), scopes, expiresInDays]
  );
  return { key, ...rows[0] }; // `key` exists only in this response. Only its hash is stored
}

// Middleware: Authorization: Bearer bl_live_...  (never a query-string parameter: URLs end up in logs)
export const requireApiKey = (scope) => async (req, res, next) => {
  const match = /^Bearer (bl_live_[A-Za-z0-9_-]{43})$/.exec(req.get('authorization') ?? '');
  if (!match) return res.status(401).json({ error: 'A valid API key is required.' });

  const { rows } = await query(
    `SELECT id, org_id, scopes FROM api_keys
      WHERE key_hash = $1 AND revoked_at IS NULL AND (expires_at IS NULL OR expires_at > now())`,
    [sha256(match[1])]
  );
  if (!rows[0]) return res.status(401).json({ error: 'A valid API key is required.' });
  if (!rows[0].scopes.includes(scope)) return res.status(403).json({ error: 'forbidden', message: `This key lacks the ${scope} scope.` });

  // Record usage at most once a minute, to see unused or suspicious keys without a write per request
  query(`UPDATE api_keys SET last_used_at = now() WHERE id = $1 AND (last_used_at IS NULL OR last_used_at < now() - interval '1 minute')`, [rows[0].id])
    .catch(() => {});
  req.apiKey = { id: rows[0].id, orgId: rows[0].org_id, scopes: rows[0].scopes };
  next();
};
```

```javascript
// server/routes/apiKeys.js
import { Router } from 'express';
import { query } from '../db.js';
import { audit } from '../audit.js';
import { requireAuth } from '../middleware/requireAuth.js';
import { requireFreshAuth } from '../middleware/requireFreshAuth.js'; // section 44
import { loadMembership, requirePermission, isUuid } from '../middleware/authorize.js';
import { createApiKey, requireApiKey, SCOPES } from '../auth/apiKeys.js';

// People manage keys here: /api/orgs/:orgId/api-keys
export const router = Router({ mergeParams: true });
router.use(requireAuth, loadMembership, requirePermission('apikey:manage'));

router.get('/', async (req, res) => {
  const { rows } = await query(
    `SELECT id, name, prefix, scopes, last_used_at, expires_at, revoked_at, created_at
       FROM api_keys WHERE org_id = $1 ORDER BY created_at DESC`,
    [req.membership.orgId]
  );
  res.json({ apiKeys: rows });
});

router.post('/', requireFreshAuth(10 * 60), async (req, res) => {
  const name = typeof req.body?.name === 'string' ? req.body.name.trim().slice(0, 80) : '';
  const scopes = Array.isArray(req.body?.scopes) ? [...new Set(req.body.scopes)] : [];
  if (!name || scopes.length === 0 || !scopes.every((s) => SCOPES.includes(s))) {
    return res.status(400).json({ error: `Give the key a name and at least one scope of: ${SCOPES.join(', ')}.` });
  }
  const created = await createApiKey({ orgId: req.membership.orgId, userId: req.user.id, name, scopes });
  await audit('api_key_created', { userId: req.user.id, req, metadata: { keyId: created.id, scopes } });
  res.status(201).json({ apiKey: created }); // the only time the full key is returned
});

router.delete('/:id', async (req, res) => {
  const { rows } = await query(
    `UPDATE api_keys SET revoked_at = now() WHERE id = $1 AND org_id = $2 AND revoked_at IS NULL RETURNING id`,
    [isUuid(req.params.id) ? req.params.id : null, req.membership.orgId]
  );
  if (!rows[0]) return res.status(404).json({ error: 'Not found.' });
  await audit('api_key_revoked', { userId: req.user.id, req, metadata: { keyId: rows[0].id } });
  res.status(204).end();
});

// Machines call here: GET /api/v1/projects with a Bearer key. The key belongs to ONE organization
export const publicApi = Router();
publicApi.get('/projects', requireApiKey('projects:read'), async (req, res) => {
  const { rows } = await query('SELECT id, name, created_at FROM projects WHERE org_id = $1 ORDER BY created_at', [req.apiKey.orgId]);
  res.json({ projects: rows });
});
```

__Why it is built this way:__

- __Shown once, stored hashed.__ Like session ids and reset tokens, the database holds only the SHA-256. A fast hash is correct here because the key has 256 random bits (section 11). Losing the table does not lose the keys.
- __A recognizable prefix__ (`bl_live_`) lets users tell keys apart in a list (`bl_live_Ab3dE9...`), lets support talk about a key without seeing it, and lets secret-scanning tools (GitHub's among them) detect a key committed to a repository. Use a different prefix for test keys.
- __Scopes and an expiry.__ A key for reading projects should not be able to delete them. A 90-day default pushes people to rotate.
- __Created and revoked by authorized people__, with fresh authentication for creation (section 44). Revocation is immediate, because every request looks the key up.
- __A key belongs to one organization.__ The tenant comes from the key row, never from the request.
- __Header only.__ Do not accept keys in the URL, and do not log the `Authorization` header (section 54).

__Never put an API key in code that runs in a browser or a mobile app.__ Anyone can read it. Those clients use user login (a session or tokens through a backend, section 22). Keys are for servers and scripts.

__Webhooks: authenticating the other side's messages.__ When another system sends your server events, anyone who finds the URL could send fakes. The standard defense is a signature over the body, made with a secret shared in advance. Include a timestamp in what is signed, and reject old ones, so a captured message cannot be replayed later:

```javascript
// server/auth/webhookSignature.js
import { createHmac, timingSafeEqual } from 'node:crypto';

// Header format: t=<unix seconds>,v1=<hex HMAC-SHA256 of "<t>.<raw body>">
export const signWebhook = (secret, rawBody, now = Date.now()) => {
  const t = Math.floor(now / 1000);
  return `t=${t},v1=${createHmac('sha256', secret).update(`${t}.${rawBody}`).digest('hex')}`;
};

export function verifyWebhook(secret, rawBody, header, { toleranceSeconds = 300, now = Date.now() } = {}) {
  const parts = Object.fromEntries(String(header ?? '').split(',').map((p) => p.split('=')));
  const t = Number(parts.t);
  if (!Number.isFinite(t) || typeof parts.v1 !== 'string') return false;
  if (Math.abs(now / 1000 - t) > toleranceSeconds) return false; // too old (or from the future)
  const expected = createHmac('sha256', secret).update(`${t}.${rawBody}`).digest();
  const given = Buffer.from(parts.v1, 'hex');
  return given.length === expected.length && timingSafeEqual(given, expected);
}
```

Two details: verify against the __raw__ request body (in Express, keep it with `express.raw()` or the `verify` option of `express.json()`), because re-serialized JSON differs byte by byte. And compare with `timingSafeEqual`, as everywhere a secret is checked.

__In any language:__ random key with a prefix, stored as a hash, shown once, scoped, expiring, revocable, tied to one tenant, sent in a header. For service-to-service traffic prefer short-lived tokens (client credentials, workload identity) over long-lived keys. For webhooks: HMAC signature over timestamp plus raw body, constant-time compare, tolerance window.

---

## Part 8: The front-end side

The server decides everything that matters. The front end has three jobs: __know__ whether and who the user is, __guard__ the screens that need a sign-in, and __talk__ to the API correctly. Done well, the front-end code is small, boring and free of secrets. These jobs are the same in any front-end technology. React is only the __example__ used here (React 19 and React Router 7, imported from `react-router`): the same ideas, a place that holds the session state, a guard in front of protected screens and one careful API client, map directly onto Vue, Svelte, Angular, Solid or plain pages, and only the syntax changes.

### 50. Knowing who is signed in: AuthProvider and useAuth

Every component needs to answer "who is the user?" The standard React answer is a __context__ at the top of the tree, filled by asking the server once (`GET /api/auth/me`, section 13). The browser holds only an HttpOnly cookie that JavaScript cannot read, so __the server is the only source of truth__, and the front end asks.

The state has __three__ values, not two, and the third one prevents a classic bug:

```mermaid
stateDiagram-v2
    [*] --> loading
    loading --> authenticated : /me answers 200
    loading --> anonymous : /me answers 401
    loading --> error : network or server error
    error --> loading : retry
    anonymous --> authenticated : login succeeds
    authenticated --> anonymous : logout or session ends
```

With only `isLoggedIn: true | false`, the app starts as "false" and the guard redirects a signed-in user to the login page before `/me` has answered (a redirect flash, or worse, a loop). With `loading`, guards wait.

```jsx
// client/src/auth/AuthContext.jsx
import { createContext, useCallback, useContext, useEffect, useMemo, useState } from 'react';
import { api, setAuthHooks } from '../api/http'; // section 52
import { signInWithPasskey } from './passkeys';  // section 39

const AuthContext = createContext(null);

// Tells the other open tabs "something changed": sign in or out in one, all of them follow
const channel = typeof BroadcastChannel === 'undefined' ? null : new BroadcastChannel('auth');

const ANONYMOUS = { status: 'anonymous', user: null };

export function AuthProvider({ children }) {
  const [state, setState] = useState({ status: 'loading', user: null });

  // Ask the server who we are. The answer is the only truth: nothing is stored in the browser
  const refresh = useCallback(async () => {
    try {
      const { user } = await api('/api/auth/me');
      setState({ status: 'authenticated', user });
    } catch (err) {
      // 401 means "nobody is signed in". Anything else (offline, 500) is a different problem
      setState(err.status === 401 ? ANONYMOUS : { status: 'error', user: null });
    }
  }, []);

  useEffect(() => { refresh(); }, [refresh]);

  // The API wrapper reports when a request proved the session is over (expired, revoked, signed out elsewhere)
  useEffect(() => setAuthHooks({
    onSessionEnded: () => setState((s) => (s.status === 'authenticated' ? ANONYMOUS : s)),
  }), []);

  // Another tab signed in or out
  useEffect(() => {
    if (!channel) return undefined;
    const onMessage = () => refresh();
    channel.addEventListener('message', onMessage);
    return () => channel.removeEventListener('message', onMessage);
  }, [refresh]);

  // Coming back to a tab that sat in the background for hours: has the session expired meanwhile?
  useEffect(() => {
    const onVisible = () => { if (document.visibilityState === 'visible') refresh(); };
    document.addEventListener('visibilitychange', onVisible);
    return () => document.removeEventListener('visibilitychange', onVisible);
  }, [refresh]);

  // Each sign-in method ends the same way: the server set the cookie, we store the public user
  const signedIn = useCallback((user) => {
    setState({ status: 'authenticated', user });
    channel?.postMessage('changed');
  }, []);

  const login = useCallback(async (email, password) => {
    const result = await api('/api/auth/login', { method: 'POST', body: { email, password } });
    if (result.mfaRequired) return { mfaRequired: true }; // the second factor comes next (section 38)
    signedIn(result.user);
    return { mfaRequired: false };
  }, [signedIn]);

  const verifyMfa = useCallback(async (code) => {
    signedIn((await api('/api/mfa/verify', { method: 'POST', body: { code } })).user);
  }, [signedIn]);

  const loginWithPasskey = useCallback(async () => {
    signedIn((await signInWithPasskey()).user);
  }, [signedIn]);

  const consumeMagicLink = useCallback(async (token) => {
    const result = await api('/api/auth/magic/consume', { method: 'POST', body: { token } });
    if (result.mfaRequired) return { mfaRequired: true };
    signedIn(result.user);
    return { mfaRequired: false };
  }, [signedIn]);

  const logout = useCallback(async () => {
    try {
      await api('/api/auth/logout', { method: 'POST' }); // the server deletes the session (section 23)
    } finally {
      setState(ANONYMOUS);
      channel?.postMessage('changed');
      // Also forget data the previous user loaded. On a shared computer, the next person must not see it.
      // With TanStack Query that is: queryClient.clear()
    }
  }, []);

  const value = useMemo(
    () => ({ ...state, isAuthenticated: state.status === 'authenticated', login, verifyMfa, loginWithPasskey, consumeMagicLink, logout, refresh }),
    [state, login, verifyMfa, loginWithPasskey, consumeMagicLink, logout, refresh]
  );

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

export function useAuth() {
  const value = useContext(AuthContext);
  if (!value) throw new Error('useAuth must be used inside <AuthProvider>');
  return value;
}
```

__Choices worth understanding:__

- __Nothing sensitive is stored in the browser.__ No token in `localStorage` (section 22), no copy of the user in `localStorage`, and the JWT (if you use one) is never decoded to make decisions. The user lives in React state, and `/me` repopulates it after every reload.
- __Cross-tab sync.__ `BroadcastChannel` lets a logout in one tab take effect in the others immediately, instead of the other tabs discovering it on their next failed request.
- __Re-checking on focus.__ A tab that was hidden for the whole afternoon calls `/me` when it becomes visible. It costs one cheap request and turns a confusing failure into a clean sign-out.
- __The API wrapper can end the session too.__ If any request comes back with "your session is gone", the wrapper calls `onSessionEnded`, so every screen reacts the same way, wherever the request came from.
- __`logout` always clears local state__, even when the request fails (for example, offline). Showing "signed in" after the user pressed "Sign out" is the worst outcome.
- __All sign-in methods look alike to the UI__: password, second factor, passkey and magic link each end by calling `signedIn(user)`. Adding another method means adding a function, not rewriting the screens.

Wire it at the top of the app. The order matters: the router first (guards use `useLocation`), then the provider:

```jsx
// client/src/main.jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { BrowserRouter } from 'react-router';
import { AuthProvider } from './auth/AuthContext';
import { ReauthProvider } from './auth/ReauthProvider'; // section 52
import App from './App';

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <BrowserRouter>
      <AuthProvider>
        <ReauthProvider>
          <App />
        </ReauthProvider>
      </AuthProvider>
    </BrowserRouter>
  </StrictMode>
);
```

In development `StrictMode` runs effects twice, so you will see `/me` called twice. That is intentional and harmless, because the call is idempotent.

__In any language:__ the front end asks the server who the user is and keeps the answer in memory. Redux, Zustand, Pinia, NgRx or a plain service all work. What matters is the three states, the single source of truth, and not persisting identity in storage that scripts can read.

---

### 51. Protecting routes in the browser

A __route guard__ keeps people from landing on screens that make no sense for them: a dashboard for someone not signed in, a login form for someone who is. It is a __user experience__ feature, and the server still checks every API call (a guard that someone bypasses in DevTools reveals only an empty shell, because the data never arrives).

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A(["Visit a protected URL"]) --> B{"Auth status?"}
    B -- "loading" --> C["Show a spinner.<br/>Do not redirect yet"]
    B -- "anonymous" --> D["Redirect to /login<br/>and remember where<br/>they were going"]
    B -- "authenticated" --> E(["Render the page"])
    B -- "error" --> F["Show 'cannot reach the server'<br/>with a retry button"]
    D --> G["After login: go back to<br/>the remembered page"]
```

```jsx
// client/src/auth/RequireAuth.jsx
import { Navigate, Outlet, useLocation } from 'react-router';
import { useAuth } from './AuthContext';
import { destinationAfterLogin } from './destination';

// A "layout route": everything nested inside it needs a signed-in user
export function RequireAuth() {
  const { status, refresh } = useAuth();
  const location = useLocation();

  if (status === 'loading') return <p role="status">Loading...</p>;
  if (status === 'error') return <button onClick={refresh}>Cannot reach the server. Try again</button>;
  if (status === 'anonymous') {
    // `state` lives in the browser history entry. A link from another site cannot set it
    return <Navigate to="/login" replace state={{ from: location }} />;
  }
  return <Outlet />;
}

// The opposite: the login and sign-up pages make no sense for someone already signed in
export function RedirectIfAuthenticated() {
  const { status } = useAuth();
  const location = useLocation();
  if (status === 'loading') return <p role="status">Loading...</p>;
  if (status === 'authenticated') return <Navigate to={destinationAfterLogin(location)} replace />;
  return <Outlet />;
}
```

```javascript
// client/src/auth/destination.js
import { safeReturnTo } from './safeReturnTo'; // section 36

// Where should the user land after signing in?
export function destinationAfterLogin(location) {
  const from = location.state?.from; // set by RequireAuth above
  if (from?.pathname) return safeReturnTo(`${from.pathname}${from.search ?? ''}${from.hash ?? ''}`);
  // A deep link from outside (/login?returnTo=/billing) is checked before it is trusted (section 36)
  return safeReturnTo(new URLSearchParams(location.search).get('returnTo'));
}
```

The route table groups pages by who may see them:

```jsx
// client/src/App.jsx
import { Route, Routes } from 'react-router';
import { RequireAuth, RedirectIfAuthenticated } from './auth/RequireAuth';
import LoginPage from './pages/LoginPage';
import SignUpPage from './pages/SignUpPage';
import ForgotPasswordPage from './pages/ForgotPasswordPage';
import ResetPasswordPage from './pages/ResetPasswordPage';
import VerifyEmailPage from './pages/VerifyEmailPage';
import MfaChallengePage from './pages/MfaChallengePage';
import MagicLinkPage from './pages/MagicLinkPage';
import Dashboard from './pages/Dashboard';
import SecuritySettingsPage from './pages/SecuritySettingsPage';
import OrgPage from './pages/OrgPage';
import NotFoundPage from './pages/NotFoundPage';

export default function App() {
  return (
    <Routes>
      {/* Only for visitors who are NOT signed in */}
      <Route element={<RedirectIfAuthenticated />}>
        <Route path="/login" element={<LoginPage />} />
        <Route path="/signup" element={<SignUpPage />} />
        <Route path="/forgot-password" element={<ForgotPasswordPage />} />
      </Route>

      {/* Open to everyone: they are reached from emails and in-between steps */}
      <Route path="/login/verify" element={<MfaChallengePage />} />
      <Route path="/reset-password" element={<ResetPasswordPage />} />
      <Route path="/verify-email" element={<VerifyEmailPage />} />
      <Route path="/magic" element={<MagicLinkPage />} />

      {/* Only for signed-in users */}
      <Route element={<RequireAuth />}>
        <Route path="/" element={<Dashboard />} />
        <Route path="/settings/security" element={<SecuritySettingsPage />} />
        <Route path="/orgs/:orgId/*" element={<OrgPage />} />
      </Route>

      <Route path="*" element={<NotFoundPage />} />
    </Routes>
  );
}
```

The login page (section 14) and the second-factor page (section 38) both finish with `navigate(destinationAfterLogin(location), { replace: true })`, and the login page passes `location.state` along to the second-factor page, so the remembered destination survives the extra step.

__Things to get right:__

- __Never redirect while `loading`.__ This is the single most common bug in React authentication code.
- __Use `replace`__ so the login page does not stay in the history. Otherwise "Back" returns to a redirect and traps the user in a loop.
- __Remember the whole location__ (path, query and hash), not just the path, so `/orgs/7/projects?tab=billing#invoice-4` survives the login.
- __Prefer router state over a URL parameter__ for the return address (section 36), and validate the parameter when you must accept one.
- __Do not use a stored flag__ (`localStorage.isLoggedIn`) to decide what to render. It can be stale, forged or left by a previous user.
- __Guards are not security.__ Anyone can open DevTools and call the API directly or render the route anyway. They improve the experience, and the server stays the gatekeeper.

If you use React Router's data APIs (`createBrowserRouter`), the same idea fits in a `loader`, which runs before the page renders and can redirect without a spinner:

```javascript
// With createBrowserRouter: check before rendering. Not part of the runnable example
import { redirect } from 'react-router';
import { api } from '../api/http';

export async function requireUserLoader({ request }) {
  try {
    return (await api('/api/auth/me')).user;
  } catch (err) {
    if (err.status !== 401) throw err;
    const url = new URL(request.url);
    throw redirect(`/login?returnTo=${encodeURIComponent(url.pathname + url.search)}`);
  }
}
```

__In any language:__ a guard is a wrapper that shows a loading state, then either the page or a redirect to login that remembers the destination. Angular calls it a `CanActivate` guard, Vue Router has `beforeEach`, and Next.js and Nuxt use middleware (which can check the session cookie on the server before any HTML is sent).

---

### 52. A fetch wrapper that handles authentication

Every request in the app should be made the same way: same headers, same credentials, same error shape, and the same reaction to "you are not signed in". A tiny wrapper around `fetch` does that, so no component repeats it (and no component forgets it).

What it does:

- Sends the __cookie__ (`credentials: 'include'`) and the anti-CSRF header (`X-Requested-With`, section 33).
- Turns failures into one `ApiError` with `status`, `code`, `problems` and `retryAfter`, which the pages in this tutorial already use.
- On `401 unauthenticated`: tells the app the session ended (and, in the token variant, refreshes the access token __once__ and repeats the request).
- On `401 reauth_required`: asks the user for their password through a dialog, then repeats the request (section 44).

```mermaid
sequenceDiagram
    autonumber
    participant C as Components
    participant H as api() wrapper
    participant A as API
    C->>H: Request A and request B
    H->>A: A with an expired token
    H->>A: B with an expired token
    A-->>H: 401 and 401
    Note over H: One shared refresh,<br/>not two
    H->>A: POST /auth/refresh
    A-->>H: New cookies
    H->>A: A again and B again
    A-->>H: 200 and 200
    H-->>C: Both results
```

The "one shared refresh" matters. With rotating refresh tokens (section 21) a refresh token works once, so two simultaneous refreshes look like a stolen token being replayed and revoke the whole family. The wrapper keeps __one promise__ for the refresh in flight, and every request that needs it waits on the same one (a "single-flight").

```javascript
// client/src/api/http.js
const BASE = import.meta.env?.VITE_API_URL ?? ''; // empty: same origin, through the dev proxy (section 35)

// true only for the access + refresh token variant (section 21). With server-side sessions, leave it false
const USES_REFRESH_TOKENS = false;

export class ApiError extends Error {
  constructor(status, body, retryAfter) {
    super(body?.message ?? (typeof body?.error === 'string' ? body.error : `Request failed (${status})`));
    this.name = 'ApiError';
    this.status = status;            // 401, 403, 429...
    this.code = body?.error;         // 'verify_email', 'reauth_required', ... or the message itself
    this.problems = body?.problems;  // a list of validation messages, when the server sends one
    this.retryAfter = Number(retryAfter) || null; // seconds, from a 429 response
  }
}

// Other parts of the app plug into the wrapper here (AuthProvider and ReauthProvider)
const defaults = { onSessionEnded: () => {}, reauth: null };
const hooks = { ...defaults };

// Returns a function that removes the hooks again (convenient for useEffect cleanup)
export function setAuthHooks(next) {
  Object.assign(hooks, next);
  return () => { for (const key of Object.keys(next)) hooks[key] = defaults[key]; };
}

// Single-flight refresh: everybody who needs a new access token waits for the SAME request
let refreshing = null;
const refreshOnce = () => (refreshing ??= fetch(`${BASE}/api/auth/refresh`, {
  method: 'POST',
  credentials: 'include',
  headers: { 'X-Requested-With': 'fetch' },
}).then((res) => res.ok, () => false).finally(() => { refreshing = null; }));

export async function api(path, options = {}) {
  const { method = 'GET', body, headers, signal, retried = false } = options;

  let res;
  try {
    res = await fetch(`${BASE}${path}`, {
      method,
      credentials: 'include', // send and receive the cookies
      signal,
      headers: {
        Accept: 'application/json',
        'X-Requested-With': 'fetch', // a header a cross-site form cannot add (section 33)
        ...(body !== undefined && { 'Content-Type': 'application/json' }),
        ...headers,
      },
      body: body === undefined ? undefined : JSON.stringify(body),
    });
  } catch (err) {
    if (err.name === 'AbortError') throw err;
    throw new ApiError(0, { error: 'network', message: 'Cannot reach the server. Check your connection and try again.' });
  }

  const data = res.status === 204 ? null : await res.json().catch(() => null);
  if (res.ok) return data;

  if (res.status === 401 && !retried) {
    const code = data?.error;
    if (code === 'reauth_required') {
      // Sensitive action: ask for the password, then repeat the request (section 44)
      if (hooks.reauth && (await hooks.reauth())) return api(path, { ...options, retried: true });
    } else if (code === 'unauthenticated') {
      // No valid session or token. Perhaps an expired access token: try ONE refresh, then ONE retry
      if (USES_REFRESH_TOKENS && path !== '/api/auth/refresh' && (await refreshOnce())) {
        return api(path, { ...options, retried: true });
      }
      hooks.onSessionEnded();
    }
  }
  throw new ApiError(res.status, data, res.headers.get('Retry-After'));
}
```

The re-authentication dialog (section 44) is wired in through the hook. It must be __one__ dialog even if three requests need it at once:

```jsx
// client/src/auth/ReauthProvider.jsx
import { useEffect, useRef, useState } from 'react';
import { setAuthHooks } from '../api/http';
import ReauthDialog from '../components/ReauthDialog'; // section 44

export function ReauthProvider({ children }) {
  const [open, setOpen] = useState(false);
  const waiting = useRef(null); // { promise, resolve }, shared by every request that is waiting

  useEffect(() => setAuthHooks({
    reauth: () => {
      if (!waiting.current) {
        let resolve;
        const promise = new Promise((r) => { resolve = r; });
        waiting.current = { promise, resolve };
        setOpen(true);
      }
      return waiting.current.promise;
    },
  }), []);

  function finish(confirmed) {
    waiting.current?.resolve(confirmed);
    waiting.current = null;
    setOpen(false);
  }

  return (
    <>
      {children}
      {open && <ReauthDialog onDone={() => finish(true)} onCancel={() => finish(false)} />}
    </>
  );
}
```

The server side of the contract is small: when there is no valid session or token, `requireAuth` (and `requireJwt`) answer `401` with the code `unauthenticated`, so the wrapper can tell "your session is gone" apart from "that password is wrong":

```javascript
// What requireAuth (section 15) and requireJwt (section 19) answer when there is no valid session or token
res.status(401).json({ error: 'unauthenticated', message: 'Not authenticated.' });
```

__How pages use it__ (any component, no auth code in sight):

```jsx
// client/src/components/ProjectList.jsx
import { useEffect, useState } from 'react';
import { api } from '../api/http';

export default function ProjectList({ orgId }) {
  const [projects, setProjects] = useState(null);
  const [error, setError] = useState('');

  useEffect(() => {
    const controller = new AbortController(); // cancels the request if the component goes away
    api(`/api/orgs/${orgId}/projects`, { signal: controller.signal })
      .then((data) => setProjects(data.projects))
      .catch((err) => { if (err.name !== 'AbortError') setError(err.message); });
    return () => controller.abort();
  }, [orgId]);

  if (error) return <p role="alert">{error}</p>;
  if (!projects) return <p role="status">Loading...</p>;
  return <ul>{projects.map((p) => <li key={p.id}>{p.name}</li>)}</ul>;
}
```

For real applications, put `api()` underneath a data library (TanStack Query, SWR, RTK Query) as its fetcher. They give caching, retries and loading states, and the authentication behavior stays in one place.

__Rules of thumb:__

- __Same-origin is simplest.__ Serve the front end and the API from one site (or proxy `/api`, section 35), and cookies, CSRF protection and CORS stay simple.
- __Never put tokens in URLs__ and never log request bodies of login forms.
- __Do not retry non-idempotent requests automatically__ after network failures (a payment could happen twice). The wrapper retries only after a refresh or re-authentication, where the first attempt was refused outright.
- __Handle 429 politely.__ Show the wait (`err.retryAfter`) instead of letting users hammer the button.

__In any language:__ one HTTP client function that attaches credentials, normalizes errors and handles "unauthenticated" and "step-up required" in one place. With Axios that is an interceptor, in Angular an `HttpInterceptor`, in Vue a plugin around `fetch`. Whatever the tool, serialize token refreshes so parallel requests share one.

---

### 53. Authorization in the UI: show what people can do, but never rely on it

The server decides (Part 7). The UI's job is to avoid offering buttons that will only produce an error, which is good manners, not security. Anything the browser holds can be changed by whoever sits in front of it: hidden buttons can be revealed, route guards bypassed, and the JavaScript bundle is public. The server must refuse the request regardless.

To avoid two copies of the rules (which drift apart), the __server tells the client what the user may do__. The list of organizations returned in section 46 carries each role's permissions, and a small context exposes them:

```jsx
// client/src/auth/Can.jsx
import { createContext, useContext, useMemo } from 'react';

const PermissionsContext = createContext([]);

// Wrap the screens of one organization. `permissions` comes from GET /api/orgs (section 46)
export function PermissionsProvider({ permissions, children }) {
  const value = useMemo(() => new Set(permissions), [permissions]);
  return <PermissionsContext.Provider value={value}>{children}</PermissionsContext.Provider>;
}

export const useCan = (permission) => useContext(PermissionsContext).has(permission);

// <Can permission="project:delete"><DeleteButton /></Can>
export function Can({ permission, fallback = null, children }) {
  return useCan(permission) ? children : fallback;
}
```

```jsx
// Usage
import { Can, useCan } from '../auth/Can';

function ProjectRow({ project, onDelete }) {
  const canUpdate = useCan('project:update');
  return (
    <li>
      {project.name}
      <button disabled={!canUpdate} title={canUpdate ? '' : 'Only members can edit projects'}>Rename</button>
      <Can permission="project:delete"><button onClick={() => onDelete(project.id)}>Delete</button></Can>
    </li>
  );
}
```

__Hide or disable?__ Hide actions that make no sense for the role (a viewer never needs a "Delete" button). Disable, with an explanation, actions that are ordinarily available but not right now (a button that needs a role the person could ask for). A control that silently does nothing is the worst choice.

__Things that look secure and are not:__

| Habit | Why it is not protection |
|---|---|
| Hiding an admin menu | The API is still callable with `fetch` or curl. Only the server refuses |
| Not shipping the "admin" code to normal users (code splitting) | Reduces download size and tidiness. Anyone can request the chunk, and the code holds no secrets anyway |
| Checking `user.role === 'admin'` in a component | The user can change React state in DevTools. Display only |
| Putting an API key or secret in `VITE_` environment variables | They are compiled into the public bundle. Only values meant to be public belong there |
| Rendering all data, then hiding fields with CSS | The data was already sent. Filter on the server |
| Role stored in `localStorage` | Editable by the user, and stale after a demotion |

__Let the server's answer win.__ If the UI offered something and the server refuses (`403`, because the role changed since the page loaded), show a clear message and refresh the permissions. Do not treat it as an application crash:

```jsx
try {
  await api(`/api/orgs/${orgId}/projects/${id}`, { method: 'DELETE' });
} catch (err) {
  if (err.status === 403) setMessage('You no longer have permission to delete this project.'); // and refetch the permissions
  else if (err.status === 404) setMessage('This project no longer exists.');
  else throw err;
}
```

__Test it__ with React Testing Library: render a screen as a viewer and as an owner, and check which controls exist. Combine that with the server-side two-user tests (section 47), which are the ones that guard the data.

__In any language:__ the server sends capabilities (permission names, or booleans like `canDelete` on each item), the UI renders from them, and the server re-checks on every call. Many APIs embed the capabilities in the resource itself (for example `{ id, name, actions: ['update'] }`), which avoids guessing from roles.

---

## Part 9: Operations

### 54. Audit logs, monitoring and security notifications

Prevention is only half of security. The other half is __noticing__. An attacker who guesses one password will not announce it, a customer whose account was taken over may not know for weeks, and a bug in your authorization check looks exactly like normal traffic until someone reads the data. The __audit log__ is the diary of your authentication system: who did what, from where, and when.

Four different people read that diary, and each asks a different question:

| Reader | Question | What helps |
|---|---|---|
| The user | "Was that sign-in me?" | A "recent activity" page and emails about important changes |
| Support | "Why can't this customer get in?" | `login_failed`, a reset requested yesterday, a locked-out second factor |
| Engineering and security | "Is something wrong right now?" | Queries and alerts over the last minutes |
| Auditors and lawyers | "Who deleted this project, and when?" | A complete, tamper-resistant history |

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    E["Something happens<br/>login, reset,<br/>role change"] --> A["audit()<br/>one function,<br/>one table"]
    A --> T[("audit_log")]
    A --> N["Email the owner<br/>when it matters"]
    T --> U["Account page:<br/>recent activity"]
    T --> D["Detection queries<br/>and alerts"]
    T --> S["Support and<br/>investigations"]
```

__What to record.__ Every entry answers: __who__ (the user id, or none plus the attempted email for a failed login), __what__ (a stable, machine-readable event name), __when__ (the server's clock, in UTC), __where__ (IP address and user agent), __how__ (the method, such as `password` or `passkey`) and __which object__ (ids, never content). Failures are separate events, because they are the signal. These are the events the earlier sections already write:

| Area | Events |
|---|---|
| Sign-in | `login_succeeded` (with `metadata.method`), `login_failed`, `mfa_failed`, `reauth_succeeded`, `reauth_failed` |
| Account and credentials | `signup`, `email_verified`, `password_reset_requested`, `password_reset_completed`, `password_changed`, `password_change_failed`, `mfa_enabled`, `mfa_disabled`, `recovery_codes_regenerated`, `passkey_added`, `passkey_removed`, `provider_unlinked`, `magic_link_requested` |
| Access and keys | `access_denied`, `api_key_created`, `api_key_revoked` |
| Administration | `member_role_changed`, `project_deleted` |
| Lifecycle (section 56) | `email_change_requested`, `email_changed`, `email_change_cancelled`, `account_deletion_requested`, `account_deletion_cancelled`, `account_deleted`, `data_exported` |

__What never goes into any log:__ the whole point of the earlier sections (hashes, one-way tokens, encrypted secrets) is defeated if the same value appears in plain text in a log file, which is usually kept longer, copied more widely and protected less than the database.

| Never log | Why | Log this instead |
|---|---|---|
| Passwords, old or new, even wrong ones | People mistype their real password, or put it in the email field | Only that the attempt failed |
| Session ids, JWTs, refresh tokens, API keys | Anyone who reads the log can use them | A key id or the first characters of the hash |
| Reset and magic links, one-time tokens | Each is a password for one action | That a link was sent, and to which user id |
| TOTP codes and recovery codes | Same | That a verification failed |
| The `Authorization` and `Cookie` headers, `Set-Cookie` | They carry the above | Nothing |
| Full request and response bodies of auth routes | They contain all of the above | Method, path, status, duration |
| Secrets in error messages and stack traces | A database error can echo a connection string | A short error code |

The audit function below enforces this in code, so a careless `metadata: { body: req.body }` cannot undo it:

```javascript
// server/audit.js
import { query } from './db.js';
import { notifyOwner } from './auth/notify.js'; // below

// Names that are never stored, however deeply they are nested (compared in lower case)
const SENSITIVE = new Set([
  'password', 'currentpassword', 'newpassword', 'token', 'accesstoken', 'refreshtoken', 'secret',
  'authorization', 'cookie', 'otp', 'code', 'recoverycode', 'apikey', 'privatekey',
]);
const EMAIL_SHAPE = /^[^\s@]+@[^\s@]+$/;

// A copy that is safe to store: sensitive keys replaced, long text cut, depth and size limited
export function scrub(value, depth = 0) {
  if (typeof value === 'string') return value.length > 200 ? `${value.slice(0, 200)}...` : value;
  if (value === null || typeof value !== 'object') return value;
  if (depth >= 4) return '[too deep]';
  if (Array.isArray(value)) return value.slice(0, 20).map((v) => scrub(v, depth + 1));
  return Object.fromEntries(
    Object.entries(value).map(([key, v]) => {
      if (SENSITIVE.has(key.toLowerCase())) return [key, '[redacted]'];
      // The "email" of a failed login is whatever was typed in that box, and sometimes it is a password
      if (key === 'email' && typeof v === 'string' && !EMAIL_SHAPE.test(v)) return [key, '[not an email]'];
      return [key, scrub(v, depth + 1)];
    })
  );
}

export async function audit(event, { userId = null, req, metadata = {} } = {}) {
  try {
    await query(
      `INSERT INTO audit_log (user_id, event, ip, user_agent, metadata) VALUES ($1, $2, $3, $4, $5)`,
      [userId, event, req?.ip ?? null, req?.get?.('user-agent')?.slice(0, 255) ?? null, JSON.stringify(scrub(metadata))]
    );
  } catch (err) {
    // A broken log should not take sign-in down with it, but it must never fail silently:
    // alert on this line. (Regulated systems choose the opposite: no audit entry, no action.)
    console.error('audit write failed', { event, error: err.message });
  }
  notifyOwner(event, userId, req); // not awaited: the response does not wait for an email
}
```

The table also needs the two indexes that make the queries below fast, and one rule that makes the log trustworthy: __the application's database user can add rows but never change or delete them__. An attacker who breaks into the app, or an employee with the app's credentials, then cannot erase their traces. Deletion happens only in a scheduled retention job that runs with a different, more privileged account.

```sql
-- schema.sql (continued): the audit log
CREATE INDEX audit_log_event_time_idx ON audit_log (event, created_at DESC);
CREATE INDEX audit_log_user_time_idx  ON audit_log (user_id, created_at DESC);

-- Append only. (app_user is the limited database role from section 48)
REVOKE UPDATE, DELETE, TRUNCATE ON audit_log FROM app_user;
```

__Retention.__ Keep security events long enough to investigate a slow breach (12 to 24 months is common) and no longer than you can justify, because IP addresses and emails in the log are personal data (section 56). Partition the table by month so that dropping a month is instant. For stronger tamper evidence, also stream the events to storage you do not control from the application (a log service, a SIEM, or object storage with write-once retention).

__Application logs are a different thing.__ The audit log is a business record with a fixed shape. The application log (errors, slow queries, requests) is for debugging, and it leaks in more creative ways. Configure the logger to redact before writing, and keep stack traces away from clients:

```javascript
// logger.js (an example with pino. Every logger has an equivalent setting)
import pino from 'pino';

export const logger = pino({
  redact: {
    paths: ['req.headers.authorization', 'req.headers.cookie', 'res.headers["set-cookie"]', '*.password', '*.token', '*.code'],
    censor: '[redacted]',
  },
});
```

Remember that __URLs are logged by everything between the browser and your code__ (CDN, load balancer, proxy, analytics, error tracker). That is one more reason tokens belong in a `POST` body or in the URL fragment, and not in a query string that a server sees (section 30).

#### Telling the user: security notifications

The audit event is the one place that knows something important happened, so it is also the place to decide whether to tell the owner. A message nobody asked for, sent to the address on file, is how most people discover a takeover. Send one for:

| Event | Why the owner must know |
|---|---|
| Sign-in from a browser the account has not used before | The most common signal that a password leaked |
| Password changed or reset (section 28) | The classic takeover step |
| Email address change requested or completed (section 56) | The attacker's route to permanent control. The __old__ address is told |
| Second factor, passkey or recovery codes added or removed (sections 37 to 39) | An attacker adds their own, or removes yours |
| A sign-in method disconnected (section 42) | Same |

Every message follows the rules of section 26: say what happened, when, from which browser and address, and what to do if it was not them. __Never include a link that logs in or approves something__ (the user may be at a phishing page), and prefer pointing to your normal site.

```javascript
// server/auth/emails.js (continued)
export const securityNoticeEmail = (to, what, { ip, userAgent } = {}) => {
  const details = [ip && `IP address: ${ip}`, userAgent && `Browser: ${String(userAgent).slice(0, 120)}`].filter(Boolean);
  return {
    to,
    subject: 'Security notice for your account',
    text: [
      what,
      '',
      ...details,
      `Time: ${new Date().toISOString()} (UTC)`,
      '',
      'If this was you, there is nothing to do.',
      `If it was not, reset your password now: ${APP_URL}/forgot-password`,
    ].join('\n'),
    html: `<p>${escapeHtml(what)}</p>
      <p>${details.map(escapeHtml).join('<br>')}<br>Time: ${new Date().toISOString()} (UTC)</p>
      <p>If this was you, there is nothing to do. If it was not, <a href="${APP_URL}/forgot-password">reset your password</a> now.</p>`,
  };
};

export const newDeviceEmail = (to, { ip, userAgent }) =>
  securityNoticeEmail(to, 'Your account was just signed in to from a browser we have not seen before.', { ip, userAgent });
```

```javascript
// server/auth/notify.js
import { query } from '../db.js';
import { queueEmail } from './mailer.js';
import { securityNoticeEmail } from './emails.js';

// The audit events the owner should hear about, and the sentence they are told
const NOTICES = {
  mfa_enabled: 'Two-step verification was turned on for your account.',
  mfa_disabled: 'Two-step verification was turned off for your account.',
  recovery_codes_regenerated: 'Your recovery codes were replaced. The old ones no longer work.',
  passkey_added: 'A passkey was added to your account.',
  passkey_removed: 'A passkey was removed from your account.',
  provider_unlinked: 'A connected sign-in method was removed from your account.',
};

export function notifyOwner(event, userId, req) {
  if (!userId || !Object.hasOwn(NOTICES, event)) return; // hasOwn: an event called "constructor" must not match
  (async () => {
    const { rows } = await query('SELECT email FROM users WHERE id = $1', [userId]);
    if (rows[0]) queueEmail(securityNoticeEmail(rows[0].email, NOTICES[event], { ip: req?.ip, userAgent: req?.get?.('user-agent') }));
  })().catch((err) => console.error('notification failed', { event, error: err.message }));
}
```

__"New browser" detection__ needs a way to recognize a browser. IP addresses and user agents change too often to be useful, so the standard technique is a __device cookie__: after a successful sign-in the server gives the browser a random id (one year, `HttpOnly`) and remembers its hash for that account. Next time, a known cookie means a known device. The very first device of an account is not announced, because there is nothing to compare it with.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    A["Sign-in<br/>succeeds"] --> B{"Device cookie<br/>known for<br/>this account?"}
    B -- "Yes" --> C(["Update last seen<br/>No email"])
    B -- "No" --> D{"First device<br/>of this account?"}
    D -- "Yes" --> E(["Remember it<br/>No email"])
    D -- "No" --> F(["Remember it and<br/>email the owner"])
```

```sql
-- schema.sql (continued): the browsers an account has signed in from
CREATE TABLE known_devices (
  user_id       uuid NOT NULL REFERENCES users (id) ON DELETE CASCADE,
  device_hash   text NOT NULL,                     -- SHA-256 of the random id in the device cookie
  first_seen_at timestamptz NOT NULL DEFAULT now(),
  last_seen_at  timestamptz NOT NULL DEFAULT now(),
  ip            text,
  user_agent    text,
  PRIMARY KEY (user_id, device_hash)
);
```

```javascript
// server/auth/devices.js
import { query } from '../db.js';
import { newToken, sha256 } from './tokens.js';
import { queueEmail } from './mailer.js';
import { newDeviceEmail } from './emails.js';

const isProd = process.env.NODE_ENV === 'production';
export const DEVICE_COOKIE = isProd ? '__Host-did' : 'did';
const ONE_YEAR_MS = 365 * 24 * 60 * 60 * 1000;

// Called by createSession (section 15), so every way of signing in goes through it.
// Returns true when this browser was new to the account AND the owner was told.
export async function recognizeDevice(req, res, userId) {
  const presented = req.cookies?.[DEVICE_COOKIE];
  const deviceId = typeof presented === 'string' && presented.length >= 16 ? presented : newToken(16);
  const deviceHash = sha256(deviceId);
  const userAgent = req.get('user-agent')?.slice(0, 255) ?? null;

  res.cookie(DEVICE_COOKIE, deviceId, { httpOnly: true, secure: isProd, sameSite: 'lax', path: '/', maxAge: ONE_YEAR_MS });

  const seen = await query(
    `UPDATE known_devices SET last_seen_at = now(), ip = $3 WHERE user_id = $1 AND device_hash = $2 RETURNING 1`,
    [userId, deviceHash, req.ip]
  );
  if (seen.rowCount > 0) return false;

  const { rows } = await query('SELECT count(*)::int AS devices FROM known_devices WHERE user_id = $1', [userId]);
  await query(
    `INSERT INTO known_devices (user_id, device_hash, ip, user_agent) VALUES ($1, $2, $3, $4) ON CONFLICT DO NOTHING`,
    [userId, deviceHash, req.ip, userAgent]
  );
  if (rows[0].devices === 0) return false; // the first browser ever: nothing to compare with

  const { rows: users } = await query('SELECT email FROM users WHERE id = $1', [userId]);
  if (users[0]) queueEmail(newDeviceEmail(users[0].email, { ip: req.ip, userAgent }));
  return true;
}
```

`createSession` (section 15) gets one more line, after it sets the session cookie: `await recognizeDevice(req, res, userId);`. If you use the token variant of section 21 instead of sessions, call it from your login route.

__What the user sees.__ The same table feeds an activity page, a short list of recent security events (never internal ones such as `access_denied`):

```javascript
// server/routes/account.js (continued): "recent activity" for the account page
const VISIBLE_EVENTS = [
  'login_succeeded', 'login_failed', 'password_changed', 'password_reset_completed',
  'mfa_enabled', 'mfa_disabled', 'passkey_added', 'passkey_removed',
  'recovery_codes_regenerated', 'provider_unlinked', 'email_changed',
];

router.get('/activity', async (req, res) => {
  const { rows } = await query(
    `SELECT event, ip, user_agent, created_at, metadata->>'method' AS method
       FROM audit_log WHERE user_id = $1 AND event = ANY($2) ORDER BY created_at DESC LIMIT 20`,
    [req.user.id, VISIBLE_EVENTS]
  );
  res.json({ activity: rows.map((r) => ({ event: r.event, at: r.created_at, ip: r.ip, userAgent: r.user_agent, method: r.method })) });
});
```

#### Noticing attacks: detection queries

You do not need a security product to start. A handful of queries over `audit_log`, run every few minutes by a scheduler, catches the attacks of section 5:

```sql
-- 1. Credential stuffing: one address tries many different accounts
SELECT ip, count(*) AS failures, count(DISTINCT metadata->>'email') AS accounts
  FROM audit_log
 WHERE event = 'login_failed' AND created_at > now() - interval '15 minutes'
 GROUP BY ip HAVING count(DISTINCT metadata->>'email') >= 10
 ORDER BY failures DESC;

-- 2. A password guessed: a success that follows a streak of failures on the same account
SELECT s.user_id, s.ip, s.created_at
  FROM audit_log s
 WHERE s.event = 'login_succeeded' AND s.created_at > now() - interval '15 minutes'
   AND (SELECT count(*) FROM audit_log f
         WHERE f.event = 'login_failed' AND f.user_id = s.user_id
           AND f.created_at BETWEEN s.created_at - interval '15 minutes' AND s.created_at) >= 5;

-- 3. Someone probing for other people's data: many refused requests by one user
SELECT user_id, count(*) AS denied
  FROM audit_log
 WHERE event = 'access_denied' AND created_at > now() - interval '10 minutes'
 GROUP BY user_id HAVING count(*) >= 20;
```

| Signal | Likely meaning | Reaction |
|---|---|---|
| Many `login_failed` for many accounts from few IPs | Credential stuffing | Tighten the limits, turn on the CAPTCHA (section 32), block the range |
| Failures, then success on one account | A guessed or stuffed password | Force a reset, notify the owner, review that account |
| Spike of `password_reset_requested` | Email bombing or enumeration attempt | Check the per-address throttle (section 25) |
| `mfa_failed` for one user | Someone has the password and is guessing codes | Notify the owner. Consider a temporary pause |
| `access_denied` flood from one user | Someone enumerating ids (section 47) | Review that user. Rate-limit by user |
| Unexpected `member_role_changed` to owner or admin | Privilege escalation | Page a human |
| `audit write failed` in the application log | Your diary is broken | Fix it first |

Two warnings. __Alert on a few high-signal things__ and put the rest on a dashboard: an alert that fires daily is ignored by Friday. And __test your alerts__ the way you test backups, by causing the event on purpose (a script that fails ten logins) and checking that a human is told.

__In any language:__ one function writes every security-relevant event to an append-only table, secrets are scrubbed before they reach any log, the owner is emailed about changes that matter, and a few queries or a log platform turn the history into alerts. Frameworks add hooks for this (Django signals, Rails `ActiveSupport::Notifications`, Spring Security's authentication events, ASP.NET Core's `ILogger` scopes), and managed identity services expose the same events through their log APIs.

---

### 55. Secrets, keys and configuration

Everything in this tutorial rests on a few values that must stay secret: the key that encrypts TOTP secrets, the key that signs tokens, the database password, the email provider's key. Losing one of them is not a bug, it is an incident, and how you handle them is as much part of "authentication" as the hashing algorithm.

| Secret | Used for (section) | If it leaks | Rotated by |
|---|---|---|---|
| `DATABASE_URL` (password) | Everything | Full read and write of every table | New database user, then remove the old one |
| `DATA_ENCRYPTION_KEY` | Encrypting TOTP secrets (38) | Together with a database dump, every second factor can be reproduced | A key version and re-encryption (below) |
| `JWT_SECRET` or a private signing key | Signing access tokens (18, 19) | Anyone can mint a token for any user | A key id (`kid`) and an overlap period (below) |
| SMTP password or email API key | Sending reset links (29) | Attacker sends mail as you. Can read what you send, if the provider logs it | New key at the provider |
| `GOOGLE_CLIENT_SECRET` and other OAuth secrets | Sign in with Google (41) | Someone can impersonate your app to the provider | Rotate in the provider's console |
| `TURNSTILE_SECRET` | CAPTCHA (32) | The CAPTCHA can be bypassed | Rotate in the provider's console |
| Webhook signing secrets | Verifying callers (49) | Anyone can forge events | Per-customer secret, with two valid at once during the change |
| SAML certificates and SCIM tokens | Enterprise SSO (43) | Impersonation of company users | Overlapping certificate, coordinated with the customer |

Things that look like secrets but are not: the `client_id`, the public key of a signing pair, the RP ID, `APP_URL`. Do not hide them, but __do check them__: a wrong `APP_URL` is a phishing link in your reset emails.

__The rules:__

- __Not in git, ever.__ Not even in a private repository, and not "just for now". Commit a `.env.example` with placeholders and put `.env` in `.gitignore`. Turn on secret scanning (GitHub push protection, `gitleaks`, `trufflehog`) so a mistake is caught before the push.
- __Not in the front end.__ Everything in a React bundle is public. Only values prefixed `VITE_` (or `NEXT_PUBLIC_`, `REACT_APP_`) reach the browser, so a secret with that prefix is published (section 53).
- __Not in logs, images or CI output.__ Do not `echo` secrets in a pipeline and do not bake them into Docker images (`ENV` and `COPY .env` are readable by anyone with the image). Pass them at start-up.
- __Different in every environment.__ A leak from a laptop must not work in production. Production secrets are readable by as few people and systems as possible.
- __Least privilege.__ The web application connects as the limited database user of section 48, not as the owner. Migrations use another account. A reporting tool uses a read-only one.
- __Generated, not invented.__ From a secure random generator, long enough: 32 bytes (256 bits) for keys. A secret you can remember is a password.
- __A plan to change them.__ If rotating a key requires a rewrite or an outage, nobody will do it the day it matters.

__Where to keep them.__ The usual shape is: a secret manager holds the truth, the platform hands the values to the process as environment variables (or files) when it starts, and the code only ever reads `process.env`.

| Option | Notes |
|---|---|
| Cloud secret managers (AWS Secrets Manager, Google Secret Manager, Azure Key Vault) | Access control, audit log and rotation features built in. The default on a major cloud |
| HashiCorp Vault or similar | Self-hosted or managed. Can hand out short-lived database credentials |
| Platform environment settings (Vercel, Render, Fly.io, Railway, Heroku) | Fine to start. Know who in the team can read them |
| Encrypted files in the repository (SOPS, sealed secrets) | Secrets travel with the code, decrypted only in the deployment |
| Kubernetes `Secret` objects | Base64 is __not__ encryption. Enable encryption at rest and restrict who can read them |
| A `.env` file on a server | Acceptable for a single small server. Permissions `600`, never in the repository |

__Check configuration when the server starts__, and refuse to run if it is wrong. A missing key discovered at 3 a.m. by the first user who enables MFA is a worse failure than a deploy that stops immediately. The check below also catches the development shortcuts that must never reach production (the console "mail" transport of section 29 prints reset links in the log):

```javascript
// server/config.js
// A value that is obviously not a real secret
const PLACEHOLDER = /^(change.?me|secret|password|example|test|todo|x+)$/i;

const decodesTo32Bytes = (value) => Buffer.from(value ?? '', 'base64').length === 32;

// Returns a list of problems, naming the SETTING and never printing its value (the list goes to a log)
export function configProblems(env = process.env) {
  const problems = [];
  const prod = env.NODE_ENV === 'production';

  try {
    const appUrl = new URL(env.APP_URL ?? 'http://localhost:5173');
    if (prod && appUrl.protocol !== 'https:') problems.push('APP_URL must be an https:// address in production');
  } catch {
    problems.push('APP_URL is not a valid URL');
  }

  if (prod) {
    for (const name of ['DATABASE_URL', 'SMTP_HOST', 'MAIL_FROM', 'DATA_ENCRYPTION_KEY']) {
      if (!env[name]) problems.push(`${name} is missing`);
    }
  }
  if (env.DATA_ENCRYPTION_KEY && !decodesTo32Bytes(env.DATA_ENCRYPTION_KEY)) {
    problems.push('DATA_ENCRYPTION_KEY must be 32 random bytes in base64');
  }
  // Only the token variant (section 18 onward) uses JWT_SECRET. If it is set, it must be strong
  if (env.JWT_SECRET !== undefined && (env.JWT_SECRET.length < 32 || PLACEHOLDER.test(env.JWT_SECRET))) {
    problems.push('JWT_SECRET must be at least 32 random characters');
  }
  // A half-configured provider is a bug waiting for the first click on "Sign in with Google"
  if (Boolean(env.GOOGLE_CLIENT_ID) !== Boolean(env.GOOGLE_CLIENT_SECRET)) {
    problems.push('GOOGLE_CLIENT_ID and GOOGLE_CLIENT_SECRET must be set together');
  }
  return problems;
}

export function assertConfig(env = process.env) {
  const problems = configProblems(env);
  if (problems.length > 0) throw new Error(`Invalid configuration:\n - ${problems.join('\n - ')}`);
}
```

Call `assertConfig()` first thing in `server/index.js` (the appendix has the full file). Generating a good value is one line, and works in any shell that has Node:

```text
node -e "console.log(require('node:crypto').randomBytes(32).toString('base64'))"
```

#### Rotating keys without logging everyone out

Rotation means replacing a key on a schedule (once a year, or when someone with access leaves) and __immediately__ when it may have leaked. The trick is the same for every kind of key: for a while, __the system must accept both the old and the new__.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    A["1. Create<br/>the new key"] --> B["2. Deploy: accept<br/>old and new"]
    B --> C["3. Deploy: sign<br/>with the new key"]
    C --> D["4. Wait until old<br/>tokens expire"]
    D --> E["5. Remove<br/>the old key"]
```

For __signed tokens__, give each key an id (`kid`) in the token header. The verifier picks the key by that id, so tokens signed with yesterday's key still work until they expire (15 minutes for an access token, so the overlap is short):

```javascript
// Rotation-ready token signing and checking with jose (a variant of section 19)
import { SignJWT, jwtVerify } from 'jose';

// Newest first. The first key signs, all of them verify. The previous one is removed after the overlap
const keyring = [['2026-06', process.env.JWT_SECRET], ['2026-01', process.env.JWT_SECRET_PREVIOUS]]
  .filter(([, secret]) => secret)
  .map(([kid, secret]) => [kid, new TextEncoder().encode(secret)]);

export const sign = (claims) =>
  new SignJWT(claims).setProtectedHeader({ alg: 'HS256', kid: keyring[0][0] }).setIssuedAt().setExpirationTime('15m').sign(keyring[0][1]);

export const verify = (token) =>
  jwtVerify(
    token,
    (header) => {
      const entry = keyring.find(([kid]) => kid === header.kid);
      if (!entry) throw new Error('unknown key id');
      return entry[1];
    },
    { algorithms: ['HS256'] }
  );
```

For __encrypted data__ at rest, the version prefix of section 38 (`v1.iv.ciphertext.tag`) is what makes rotation possible. Encrypt new values with the newest key, decrypt each value with the key its prefix names, and run a background job that re-encrypts old rows. When no `v1.` value is left in the database, retire the old key:

```javascript
// crypto.js, rotation-ready (a variant of the module in section 38)
import { createCipheriv, createDecipheriv, randomBytes } from 'node:crypto';

const KEYS = {
  v2: Buffer.from(process.env.DATA_ENCRYPTION_KEY, 'base64'),
  v1: process.env.DATA_ENCRYPTION_KEY_V1 ? Buffer.from(process.env.DATA_ENCRYPTION_KEY_V1, 'base64') : null, // until re-encryption is finished
};
const CURRENT = 'v2';

export function encrypt(plain) {
  const iv = randomBytes(12);
  const cipher = createCipheriv('aes-256-gcm', KEYS[CURRENT], iv);
  const data = Buffer.concat([cipher.update(plain, 'utf8'), cipher.final()]);
  return [CURRENT, iv, data, cipher.getAuthTag()].map((p) => (typeof p === 'string' ? p : p.toString('base64url'))).join('.');
}

export function decrypt(payload) {
  const [version, iv, data, tag] = payload.split('.');
  const key = Object.hasOwn(KEYS, version) ? KEYS[version] : null;
  if (!key) throw new Error('unknown or retired encryption key version');
  const decipher = createDecipheriv('aes-256-gcm', key, Buffer.from(iv, 'base64url'));
  decipher.setAuthTag(Buffer.from(tag, 'base64url'));
  return Buffer.concat([decipher.update(Buffer.from(data, 'base64url')), decipher.final()]).toString('utf8');
}

// The re-encryption job: for each row, encrypt(decrypt(value)), in small batches
```

Larger systems use __envelope encryption__: a managed key service (AWS KMS, Google Cloud KMS, Azure Key Vault, Vault Transit) holds one master key that never leaves the service and wraps the data keys. Rotating the master key then does not require re-encrypting the data.

__When a secret leaks__, in this order:

1. __Replace the secret__ (the steps above, without the overlap if it is a signing key: everyone signs in again). Cleaning the git history comes second: assume it has been copied already.
2. __Invalidate what it protected.__ A leaked signing key means all tokens are suspect (bump `token_version`, section 23). A leaked database password means reading the audit log for what it did.
3. __Find out how it leaked__ (a log, a screenshot, a public repository, a former contractor), and fix that.
4. If personal data may have been accessed, follow the notification duties in section 56.

__In any language:__ read secrets from the environment or a secret manager and never from source files, validate them when the process starts, give keys an id or version so two can be valid at once, and practice rotating before you need to. Every framework has a settings convention for this (Django `settings.py` with `django-environ`, Spring `application.yml` with Vault, Laravel `.env`, ASP.NET Core user secrets and Key Vault, Rails credentials).

---

### 56. Account lifecycle, privacy and data rights

Tutorials usually stop at "the user is signed in". But an account has a whole life: it is created, verified, used, changed, sometimes abused, and one day closed. The end of that life is where two kinds of trouble live: __takeovers__ (changing the email address is the favorite step of an attacker) and __legal duties__ (people have the right to see and erase their data).

```mermaid
stateDiagram-v2
    [*] --> Unverified: sign-up
    Unverified --> Active: email verified
    Active --> Disabled: blocked by an admin
    Disabled --> Active: unblocked
    Active --> Closing: owner asks to delete
    Closing --> Active: restored within 14 days
    Closing --> [*]: purged after 14 days
```

#### Changing the email address

Section 31 drew the flow and its rules. Here it is as code, with one extra table for the change that is waiting for confirmation:

```sql
-- schema.sql (continued): account lifecycle (section 56)
-- One change of email address waiting for confirmation, per account
CREATE TABLE email_changes (
  user_id      uuid PRIMARY KEY REFERENCES users (id) ON DELETE CASCADE,
  new_email    text NOT NULL,
  confirm_hash text NOT NULL UNIQUE,   -- SHA-256 of the token sent to the NEW address
  cancel_hash  text NOT NULL UNIQUE,   -- SHA-256 of the token sent to the OLD address
  expires_at   timestamptz NOT NULL
);

-- An account that asked to be deleted (section 56)
ALTER TABLE users ADD COLUMN deletion_requested_at timestamptz;
```

```javascript
// server/auth/emails.js (continued)
export const emailChangeConfirmEmail = (to, token) => ({
  to,
  subject: 'Confirm your new email address',
  text: `Someone asked to use this address for an account.\nTo confirm it, open this link within 2 hours:\n${link('/confirm-email-change', token)}\nIf this was not you, ignore this message. Nothing will change.`,
  html: `<p>Someone asked to use this address for an account.</p><p><a href="${escapeHtml(link('/confirm-email-change', token))}">Confirm the new address</a> (valid for 2 hours).</p><p>If this was not you, ignore this message. Nothing will change.</p>`,
});

// Goes to the OLD address, which is the real owner's if the account is being hijacked
export const emailChangeNoticeEmail = (to, newEmail, cancelToken) => ({
  to,
  subject: 'A change of your email address was requested',
  text: `A change of the email address of your account to ${newEmail} was requested.\nIf this was you, there is nothing to do. The new address still has to confirm.\nIf it was not you, stop it now. This also signs out every device:\n${link('/cancel-email-change', cancelToken)}`,
  html: `<p>A change of the email address of your account to <b>${escapeHtml(newEmail)}</b> was requested.</p><p>If this was you, there is nothing to do. The new address still has to confirm.</p><p>If it was not you, <a href="${escapeHtml(link('/cancel-email-change', cancelToken))}">stop it now</a>. This also signs out every device.</p>`,
});

export const emailChangedEmail = (to, newEmail) => ({
  to,
  subject: 'The email address of your account was changed',
  text: `The account that used this address now uses ${newEmail}, and every device was signed out.\nIf this was not you, contact support right away.`,
  html: `<p>The account that used this address now uses <b>${escapeHtml(newEmail)}</b>, and every device was signed out.</p><p>If this was not you, contact support right away.</p>`,
});

export const deletionScheduledEmail = (to, days, token) => ({
  to,
  subject: 'Your account will be deleted',
  text: `Your account is closed and will be permanently deleted in ${days} days.\nChanged your mind? Restore it before then:\n${link('/cancel-deletion', token)}\nIf you did not ask for this, restore the account with that link and change your password immediately.`,
  html: `<p>Your account is closed and will be permanently deleted in ${days} days.</p><p>Changed your mind? <a href="${escapeHtml(link('/cancel-deletion', token))}">Restore it</a> before then.</p><p>If you did not ask for this, restore the account and change your password immediately.</p>`,
});
```

```javascript
// server/routes/lifecycle.js (changing the email address)
import { Router } from 'express';
import { query, withTransaction } from '../db.js';
import { audit } from '../audit.js';
import { requireAuth } from '../middleware/requireAuth.js';
import { requireFreshAuth } from '../middleware/requireFreshAuth.js'; // section 44
import { createLimiter } from '../auth/rateLimit.js';                 // section 32
import { newToken, sha256 } from '../auth/tokens.js';
import { endAllSessions } from '../auth/revocation.js';
import { queueEmail } from '../auth/mailer.js';
import { alreadyRegisteredEmail, emailChangeConfirmEmail, emailChangeNoticeEmail, emailChangedEmail } from '../auth/emails.js';
import { normalizeEmail, isValidEmail } from './auth.js';

export const router = Router();

const requestLimiter = createLimiter({ windowMs: 60 * 60_000, max: 5 });  // per signed-in user
const linkLimiter = createLimiter({ windowMs: 15 * 60_000, max: 20 });    // per IP, for the links in emails
const limitLinks = (req, res, next) =>
  linkLimiter.allow(req.ip) ? next() : res.status(429).json({ error: 'Too many requests. Try again later.' });

// 1. Ask for the change: signed in, and recently proven to be them (section 44)
router.post('/email', requireAuth, requireFreshAuth(10 * 60), async (req, res) => {
  if (!requestLimiter.allow(req.user.id)) return res.status(429).json({ error: 'Too many requests. Try again later.' });
  const newEmail = normalizeEmail(req.body?.newEmail);
  if (!isValidEmail(newEmail) || newEmail === req.user.email.toLowerCase()) {
    return res.status(400).json({ error: 'Enter a different, valid email address.' });
  }

  const { rows: taken } = await query('SELECT 1 FROM users WHERE lower(email) = $1', [newEmail]);
  if (taken.length > 0) {
    queueEmail(alreadyRegisteredEmail(newEmail)); // the owner of that address hears about it. The requester learns nothing
  } else {
    const confirm = newToken();
    const cancel = newToken();
    await query(
      `INSERT INTO email_changes (user_id, new_email, confirm_hash, cancel_hash, expires_at)
       VALUES ($1, $2, $3, $4, now() + interval '2 hours')
       ON CONFLICT (user_id) DO UPDATE
         SET new_email = $2, confirm_hash = $3, cancel_hash = $4, expires_at = now() + interval '2 hours'`,
      [req.user.id, newEmail, sha256(confirm), sha256(cancel)]
    );
    queueEmail(emailChangeConfirmEmail(newEmail, confirm));               // proves the new address exists and is theirs
    queueEmail(emailChangeNoticeEmail(req.user.email, newEmail, cancel)); // lets the old address stop it
  }
  await audit('email_change_requested', { userId: req.user.id, req });
  res.status(202).json({ ok: true }); // the same answer in both cases
});

// 2. The link in the NEW inbox (opened by anyone who holds the token, signed in or not)
router.post('/email/confirm', limitLinks, async (req, res) => {
  const token = typeof req.body?.token === 'string' ? req.body.token : '';
  let change = null;
  try {
    change = await withTransaction(async (run) => {
      // One atomic statement takes the pending change, so two clicks cannot both apply it (section 11)
      const { rows } = await run(
        `DELETE FROM email_changes WHERE confirm_hash = $1 AND expires_at > now() RETURNING user_id, new_email`,
        [sha256(token)]
      );
      if (!rows[0]) return null;
      const { user_id: userId, new_email: newEmail } = rows[0];
      const { rows: before } = await run('SELECT email FROM users WHERE id = $1', [userId]);
      // If somebody registered that address in the meantime, the unique index refuses (error 23505)
      await run(`UPDATE users SET email = $1, email_verified_at = now(), updated_at = now() WHERE id = $2`, [newEmail, userId]);
      await endAllSessions(userId, run);                                          // a credential changed: everyone signs in again
      await run('DELETE FROM auth_tokens WHERE user_id = $1 AND used_at IS NULL', [userId]); // reset links sent to the OLD address die
      return { userId, oldEmail: before[0].email, newEmail };
    });
  } catch (err) {
    if (err.code !== '23505') throw err;
  }
  if (!change) return res.status(400).json({ error: 'This link is invalid or has expired.' });

  queueEmail(emailChangedEmail(change.oldEmail, change.newEmail));
  await audit('email_changed', { userId: change.userId, req });
  res.json({ ok: true });
});

// 3. The link in the OLD inbox: "this was not me". Somebody holds a session they should not have
router.post('/email/cancel', limitLinks, async (req, res) => {
  const token = typeof req.body?.token === 'string' ? req.body.token : '';
  const { rows } = await query('DELETE FROM email_changes WHERE cancel_hash = $1 RETURNING user_id', [sha256(token)]);
  if (!rows[0]) return res.status(400).json({ error: 'This link is invalid or has expired.' });
  await endAllSessions(rows[0].user_id);
  await audit('email_change_cancelled', { userId: rows[0].user_id, req });
  res.json({ ok: true });
});
```

Three details carry the security. The answer to the request is the __same__ whether or not the new address already has an account (section 8), the pending change is taken by __one atomic statement__ (section 11), and __cancelling signs everything out__, because a change nobody asked for means somebody else is inside the account. One honest limit: if the attacker also controls the new inbox and confirms immediately, the cancel link is gone. That is why the confirmation goes to the old address too, why a recovery process exists (section 28), and why services with high stakes add a waiting period (say 48 hours) before the new address takes effect.

#### Closing the account

Deleting an account is irreversible, so it needs the same care as changing the password: a fresh proof of identity (section 44) and a __grace period__. The grace period protects against a mistake and against an attacker who deletes the account to cause harm. During it the account is blocked (`disabled_at`, which every sign-in path and `getSession` already respect), the owner gets an email with a restore link, and a scheduled job deletes the data when the period ends.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["Owner asks to delete,<br/>after a fresh sign-in"] --> B{"Last owner of an<br/>organization that<br/>has other members?"}
    B -- "Yes" --> C(["409: hand over the<br/>ownership first"])
    B -- "No" --> D["Block the account,<br/>end all sessions,<br/>email a restore link"]
    D --> E{"Restored within<br/>14 days?"}
    E -- "Yes" --> F(["The account is<br/>active again"])
    E -- "No" --> G(["The scheduled job<br/>deletes the data"])
```

```javascript
// server/routes/lifecycle.js (closing the account)
import { consumeToken, issueToken } from '../auth/tokens.js';
import { SESSION_COOKIE, cookieOptions } from '../auth/sessions.js';
import { deletionScheduledEmail } from '../auth/emails.js';

export const GRACE_DAYS = 14;

router.post('/delete', requireAuth, requireFreshAuth(10 * 60), async (req, res) => {
  // An organization must never be left without an owner: the user hands it over first
  const { rows: blocking } = await query(
    `SELECT o.id, o.name
       FROM organizations o
       JOIN memberships me ON me.org_id = o.id AND me.user_id = $1 AND me.role = 'owner'
      WHERE NOT EXISTS (SELECT 1 FROM memberships x WHERE x.org_id = o.id AND x.role = 'owner' AND x.user_id <> $1)
        AND EXISTS (SELECT 1 FROM memberships x WHERE x.org_id = o.id AND x.user_id <> $1)`,
    [req.user.id]
  );
  if (blocking.length > 0) return res.status(409).json({ error: 'transfer_ownership', organizations: blocking });

  await withTransaction(async (run) => {
    // Both columns get the same timestamp, so "restore" lifts only the block that THIS request created
    await run('UPDATE users SET deletion_requested_at = now(), disabled_at = now(), updated_at = now() WHERE id = $1', [req.user.id]);
    await endAllSessions(req.user.id, run);
  });
  const token = await issueToken(req.user.id, 'cancel_deletion', GRACE_DAYS * 24 * 60);
  queueEmail(deletionScheduledEmail(req.user.email, GRACE_DAYS, token));
  await audit('account_deletion_requested', { userId: req.user.id, req });
  res.clearCookie(SESSION_COOKIE, cookieOptions);
  res.status(202).json({ ok: true, deletesAfterDays: GRACE_DAYS });
});

// The link in the email. The owner cannot sign in any more, so the token is the proof
router.post('/delete/cancel', limitLinks, async (req, res) => {
  const token = typeof req.body?.token === 'string' ? req.body.token : '';
  const userId = await consumeToken(token, 'cancel_deletion');
  if (!userId) return res.status(400).json({ error: 'This link is invalid or has expired.' });
  await query(
    `UPDATE users
        SET disabled_at = CASE WHEN disabled_at = deletion_requested_at THEN NULL ELSE disabled_at END,
            deletion_requested_at = NULL, updated_at = now()
      WHERE id = $1 AND deletion_requested_at IS NOT NULL`,
    [userId]
  );
  await audit('account_deletion_cancelled', { userId, req });
  res.json({ ok: true });
});
```

When the grace period is over, one job does the deleting. Foreign keys with `ON DELETE CASCADE` (section 7) remove sessions, tokens, devices, passkeys, factors, linked providers and memberships. `ON DELETE SET NULL` keeps what the person created for others (projects) but anonymous. The audit log is the delicate part: it is kept for security investigations, but must stop pointing at a person:

```javascript
// server/jobs/housekeeping.js
import { withTransaction, query } from '../db.js';
import { audit } from '../audit.js';
import { GRACE_DAYS } from '../routes/lifecycle.js';

// Run it every hour (cron, a platform scheduler, pg_cron). In production it needs the database OWNER's credentials:
// the application's own role may not change audit rows (section 54), and this job must
export async function purgeDeletedAccounts({ graceDays = GRACE_DAYS } = {}) {
  const ids = await withTransaction(async (run) => {
    const { rows } = await run(
      `SELECT id FROM users WHERE deletion_requested_at < now() - ($1 * interval '1 day') FOR UPDATE`,
      [graceDays]
    );
    const ids = rows.map((r) => r.id);
    if (ids.length === 0) return ids;
    // The history stays, but no longer identifies anybody: no address, no browser, no attempted emails
    await run(`UPDATE audit_log SET ip = NULL, user_agent = NULL, metadata = '{}' WHERE user_id = ANY($1)`, [ids]);
    await run('DELETE FROM users WHERE id = ANY($1)', [ids]);
    // Organizations nobody belongs to any more go with them (their projects follow, by cascade)
    await run(`DELETE FROM organizations o WHERE o.created_at < now() - interval '1 day'
                 AND NOT EXISTS (SELECT 1 FROM memberships m WHERE m.org_id = o.id)`);
    return ids;
  });
  for (const id of ids) await audit('account_deleted', { metadata: { userId: id } });
  return ids.length;
}

// The same job keeps the tables small
export async function deleteExpiredRecords() {
  await query(`DELETE FROM sessions WHERE expires_at < now()`);
  await query(`DELETE FROM auth_tokens WHERE expires_at < now() - interval '7 days'`);
  await query(`DELETE FROM email_changes WHERE expires_at < now() - interval '7 days'`);
  await query(`DELETE FROM refresh_tokens WHERE expires_at < now() - interval '7 days'`);
}
```

__Backups.__ Deleted data survives in backups until they rotate. That is accepted by regulators as long as backups are kept for a short, documented period, are never restored into production without re-applying the deletions, and say so in your privacy policy.

#### Exporting the data

People have the right to receive what you hold about them in a portable format. It is also a good test of whether you know what you store. The rule is an __allow-list of columns__: the export contains the person's data, never hashes, tokens or secrets (their purpose is to stay unreadable, even to the owner):

```javascript
// server/routes/lifecycle.js (exporting the data)
router.get('/export', requireAuth, requireFreshAuth(10 * 60), async (req, res) => {
  const id = req.user.id;
  const [profile, sessions, devices, passkeys, providers, organizations, activity] = await Promise.all([
    query('SELECT id, email, email_verified_at, created_at FROM users WHERE id = $1', [id]),
    query('SELECT created_at, last_seen_at, ip, user_agent FROM sessions WHERE user_id = $1', [id]),
    query('SELECT first_seen_at, last_seen_at, ip, user_agent FROM known_devices WHERE user_id = $1', [id]),
    query('SELECT name, created_at, last_used_at FROM passkeys WHERE user_id = $1', [id]),
    query('SELECT provider, created_at FROM oauth_accounts WHERE user_id = $1', [id]),
    query('SELECT o.name AS organization, m.role FROM memberships m JOIN organizations o ON o.id = m.org_id WHERE m.user_id = $1', [id]),
    query('SELECT event, ip, user_agent, created_at FROM audit_log WHERE user_id = $1 ORDER BY created_at', [id]),
  ]);
  await audit('data_exported', { userId: id, req });
  res.set('Content-Disposition', 'attachment; filename="my-data.json"');
  res.json({
    exportedAt: new Date().toISOString(),
    profile: profile.rows[0],
    signedInOn: sessions.rows,
    knownBrowsers: devices.rows,
    passkeys: passkeys.rows,
    connectedProviders: providers.rows,
    organizations: organizations.rows,
    securityActivity: activity.rows,
  });
});
```

For large accounts, build the file in a background job and email a time-limited download link instead of answering the request, and keep the link protected the same way as any other sensitive token.

#### Privacy: what the authentication system knows about people

An authentication system collects more personal data than it seems, so list it, justify it and give each item a lifetime:

| Data | Where | Why you hold it | Suggested lifetime |
|---|---|---|---|
| Email address | `users` | Identify, contact, recover | While the account exists |
| Password hash | `users` | Verify the password | While the account exists |
| IP address, browser | `sessions`, `known_devices`, `audit_log` | Detect abuse, show "where you are signed in" | Sessions: until they expire. Audit: 12 months, then delete |
| Email typed in a failed login | `audit_log.metadata` | Detect credential stuffing | Weeks (clear it earlier than the rest of the row) |
| TOTP secret, passkey public keys | `mfa_totp`, `passkeys` | Second factor | While enabled |
| Linked provider ids | `oauth_accounts` | Sign in with Google | While linked |

The laws differ, but the principles that matter to this system are the same in the __GDPR__ (European Union), the __LGPD__ (Brazil) and similar laws such as the CCPA/CPRA in California:

- __Collect only what you need, keep it only as long as you need it__ (minimization and storage limitation). An IP address in a log is personal data, so the retention periods above are a legal matter too.
- __Say what you do and why__ in a privacy notice, and use data only for that purpose. A phone number given for two-step verification must not end up in a marketing list.
- __People can ask__ to see their data, correct it, take it with them (the export above) and have it erased (the deletion above). Answer within the legal deadline, and verify who is asking first, with the same fresh proof the routes above require.
- __Secure the data__ is itself a duty. The hashing, encryption, access control and audit log of this tutorial are how you show it.
- __Breaches must be reported.__ Under the GDPR, to the supervisory authority within 72 hours of learning of a breach that puts people at risk. Under the LGPD, to the national authority (ANPD) and to the affected people within three business days, according to its Resolution CD/ANPD 15/2024. Know the deadline before you need it, keep a written incident record, and see section 59 for what to do first.
- __Cookies.__ The session and device cookies of this tutorial are strictly necessary for the service the user asked for, which is generally exempt from consent banners under the ePrivacy rules. Analytics and advertising cookies are not, and they do not belong on the login page (section 34).

__Staff access is part of privacy.__ If support or admins can see accounts, give them the least they need, log every look (`audit`), and if you offer "sign in as this user" for support, make it explicit: a reason is required, the user is told, a banner shows that it is an impersonation session, and it cannot change credentials or perform the actions of section 44.

This section is engineering guidance, not legal advice. Your counsel or data protection officer decides your lawful bases, retention periods and notices.

__In any language:__ email change needs a proof from both addresses and ends other sessions, deletion needs a fresh proof and a grace period and cascades from one place, exports are allow-lists, and retention periods are written down. Frameworks help with the mechanics (Django's `User.delete()` with `on_delete`, Rails `dependent: :destroy`, Laravel soft deletes, Spring Data repositories), but the policy is yours.

---

### 57. Testing authentication

Authentication has a property that makes it unusually easy to get wrong: __the bugs are invisible while you use the system correctly__. A missing ownership check works perfectly for honest users. A reset token that can be used twice works perfectly the first time. Only a test that behaves like an attacker finds them, which means most of the valuable tests are __negative__: they try something that must fail and check that it does.

| Layer | What it catches | Example here | Runs |
|---|---|---|---|
| __Unit tests__ | Logic errors in pure functions | `can()` denies unknown roles. TOTP matches the RFC vectors. `safeRedirect` rejects `//evil.net` | Every save |
| __Integration tests__ against a real database | Broken flows, wrong status codes, missing cleanup | Sign-up, verification, login, reset, logout. A used token fails the second time | Every commit |
| __Two-user tests__ | Broken access control (IDOR, tenant leaks) | B asks for A's project and gets `404` | Every commit |
| __End-to-end tests__ in a real browser | Cookies, redirects, CSP, the React pages | Sign in, reload, still signed in. A passkey with a virtual authenticator | Every merge |
| __Automated scanners__ | Known classes of flaws, vulnerable dependencies, leaked secrets | OWASP ZAP baseline scan, `npm audit`, `gitleaks`, Semgrep | Every merge, and nightly |
| __A human attacker__ | What nobody thought of | A penetration test before launch and after major changes | Yearly, or on big changes |

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["Commit"] --> B["Unit tests and lint"]
    B --> C["Integration and two-user tests<br/>on a real database"]
    C --> D["Dependency and secret scans"]
    D --> E["End-to-end tests in a browser"]
    E --> F["Deploy to staging and scan it"]
    F --> G(["Production"])
```

__Test against the real database.__ Mocking the database in an authentication test hides the exact things that fail: unique indexes, atomic `UPDATE ... RETURNING`, cascades, row-level security. Use a throwaway PostgreSQL (a container, or an in-process engine such as PGlite) and start every run from the schema. __Test the real application__, through HTTP, as a client would: start it on a random port and call it with `fetch`. That way middleware order (CSRF guard before routers, section 33) is under test too.

The helpers below give a test a "browser" that keeps cookies, its own IP address (so the rate limiter does not mix tests together) and a way to read the emails the application sends:

```javascript
// server/test/helpers.js
import { createApp } from '../app.js'; // the appendix has this file

export async function startServer() {
  const server = createApp().listen(0); // port 0: the operating system picks a free one
  return { base: `http://localhost:${server.address().port}`, close: () => server.close() };
}

let visitors = 0;

// A tiny browser: it remembers cookies and speaks like the real front end
export class Browser {
  jar = new Map();
  ip = `10.1.${Math.floor(visitors / 250)}.${(visitors++ % 250) + 1}`; // each visitor has its own address ("trust proxy" honours it)

  constructor(base) { this.base = base; }

  async request(method, path, body) {
    const res = await fetch(this.base + path, {
      method,
      headers: {
        'content-type': 'application/json',
        origin: 'http://localhost:5173',  // what the CSRF guard and CORS expect (sections 33 and 35)
        'x-requested-with': 'fetch',
        'x-forwarded-for': this.ip,
        cookie: [...this.jar].map(([name, value]) => `${name}=${value}`).join('; '),
      },
      body: body && JSON.stringify(body),
    });
    for (const line of res.headers.getSetCookie()) {
      const [pair] = line.split(';');
      const [name, ...rest] = pair.split('=');
      const value = rest.join('=');
      if (value === '' || /max-age=0/i.test(line)) this.jar.delete(name); else this.jar.set(name, value);
    }
    return { status: res.status, body: await res.json().catch(() => null) };
  }
}

// In development the mailer prints each email instead of sending it (section 29). Tests collect those
export function captureEmails() {
  const inbox = [];
  const original = console.log;
  console.log = (...args) => (args[0] === '[dev email]' ? inbox.push(args[1]) : original(...args));
  return { inbox, restore: () => { console.log = original; } };
}

export async function nextEmail(inbox, { to, subject }, timeoutMs = 3000) {
  const deadline = Date.now() + timeoutMs;
  while (Date.now() < deadline) {
    const i = inbox.findIndex((m) => m.to[0].address === to && subject.test(m.subject));
    if (i >= 0) return inbox.splice(i, 1)[0];
    await new Promise((resolve) => setTimeout(resolve, 25));
  }
  throw new Error(`no email to ${to} matching ${subject}`);
}

export const tokenIn = (email) => new URL(/https?:\/\/\S+/.exec(email.text)[0]).searchParams.get('token');
```

Now the tests themselves. Notice what they check: not only that the happy path works, but that __the old thing stops working__.

```javascript
// server/test/auth.test.js
import { test, before, after } from 'node:test';
import assert from 'node:assert/strict';
import { randomUUID } from 'node:crypto';
import { startServer, Browser, captureEmails, nextEmail, tokenIn } from './helpers.js';
import { query } from '../db.js';
import { hashPassword } from '../auth/passwords.js';

let app;
const { inbox, restore } = captureEmails();
before(async () => { app = await startServer(); });
after(() => { app.close(); restore(); });

// A fast path to an account. Sign-up itself is covered by the first test
async function createUser() {
  const email = `u-${randomUUID().slice(0, 8)}@example.com`;
  const password = `${randomUUID()}-tutorial`;
  const { rows } = await query(
    `INSERT INTO users (email, password_hash, email_verified_at) VALUES ($1, $2, now()) RETURNING id`,
    [email, await hashPassword(password)]
  );
  return { id: rows[0].id, email, password };
}

async function signIn(user) {
  const browser = new Browser(app.base);
  const res = await browser.request('POST', '/api/auth/login', { email: user.email, password: user.password });
  assert.equal(res.status, 200);
  return browser;
}

test('sign up, verify the email, sign in and out, and a stolen cookie dies with the logout', async () => {
  const email = `ana-${randomUUID().slice(0, 8)}@example.com`;
  const password = `${randomUUID()}-tutorial`;
  const me = new Browser(app.base);

  assert.equal((await me.request('POST', '/api/auth/signup', { email, password })).status, 202);
  const mail = await nextEmail(inbox, { to: email, subject: /Confirm/ });
  assert.equal((await me.request('POST', '/api/auth/verify-email', { token: tokenIn(mail) })).status, 200);

  assert.equal((await me.request('POST', '/api/auth/login', { email, password })).status, 200);
  assert.equal((await me.request('GET', '/api/auth/me')).body.user.email, email);

  const attacker = new Browser(app.base);
  attacker.jar = new Map(me.jar); // a copy of the cookies, as an attacker who stole them would have

  assert.equal((await me.request('POST', '/api/auth/logout')).status, 204);
  assert.equal((await me.request('GET', '/api/auth/me')).status, 401);
  assert.equal((await attacker.request('GET', '/api/auth/me')).status, 401); // the session is gone on the server
});

test('a wrong password and an unknown address get exactly the same answer', async () => {
  const user = await createUser();
  const visitor = new Browser(app.base);
  const wrongPassword = await visitor.request('POST', '/api/auth/login', { email: user.email, password: 'not-the-password-1' });
  const unknownUser = await visitor.request('POST', '/api/auth/login', { email: 'nobody@example.com', password: 'not-the-password-1' });
  assert.equal(wrongPassword.status, 401);
  assert.deepEqual(wrongPassword, unknownUser); // same status, same body (section 13)
});

test('a reset link works once and signs every device out', async () => {
  const user = await createUser();
  const phone = await signIn(user);
  const laptop = await signIn(user);
  const visitor = new Browser(app.base);

  assert.equal((await visitor.request('POST', '/api/auth/password/forgot', { email: user.email })).status, 202);
  const token = tokenIn(await nextEmail(inbox, { to: user.email, subject: /Reset/ }));
  const newPassword = `${randomUUID()}-fresh`;

  assert.equal((await visitor.request('POST', '/api/auth/password/reset', { token, password: newPassword })).status, 200);
  assert.equal((await visitor.request('POST', '/api/auth/password/reset', { token, password: `${newPassword}x` })).status, 400); // used
  assert.equal((await phone.request('GET', '/api/auth/me')).status, 401);   // every session ended (section 28)
  assert.equal((await laptop.request('GET', '/api/auth/me')).status, 401);
  assert.equal((await visitor.request('POST', '/api/auth/login', { email: user.email, password: user.password })).status, 401); // old password
  assert.equal((await visitor.request('POST', '/api/auth/login', { email: user.email, password: newPassword })).status, 200);
});

test('a session past its lifetime stops working', async () => {
  const user = await createUser();
  const browser = await signIn(user);
  // The database clock decides expiry, so move the row into the past instead of waiting
  await query(`UPDATE sessions SET expires_at = now() - interval '1 second' WHERE user_id = $1`, [user.id]);
  assert.equal((await browser.request('GET', '/api/auth/me')).status, 401);
});

test('another user cannot read or delete my project, and cannot tell that it exists', async () => {
  const [ana, bob] = [await createUser(), await createUser()];
  const [anaBrowser, bobBrowser] = [await signIn(ana), await signIn(bob)];
  const orgId = (await anaBrowser.request('POST', '/api/orgs', { name: 'Ana Inc' })).body.organization.id;
  const projectId = (await anaBrowser.request('POST', `/api/orgs/${orgId}/projects`, { name: 'Secret' })).body.project.id;
  const url = `/api/orgs/${orgId}/projects/${projectId}`;

  assert.equal((await bobBrowser.request('GET', url)).status, 404);                    // not 403: it does not confirm the project exists
  assert.equal((await bobBrowser.request('DELETE', url)).status, 404);
  assert.equal((await new Browser(app.base).request('GET', url)).status, 401);         // not signed in at all
  assert.equal((await anaBrowser.request('GET', url)).status, 200);                    // and Ana's project is still there
});
```

Pure functions deserve plain unit tests, with the official test vectors where a standard exists:

```javascript
// server/test/units.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { can } from '../auth/permissions.js';
import { totp } from '../auth/totp.js';
import { safeRedirect } from '../util/safeRedirect.js';

test('can() denies by default', () => {
  for (const role of [undefined, null, '', 'root', 'constructor', '__proto__']) assert.equal(can(role, 'project:read'), false);
  assert.equal(can('viewer', 'project:delete'), false);
  assert.equal(can('owner', 'project:delete'), true);
});

test('TOTP matches the RFC 6238 test vector', () => {
  // The secret "12345678901234567890" in base32, at 59 seconds, with 8 digits
  assert.equal(totp('GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ', 59_000, { digits: 8 }), '94287082');
});

test('safeRedirect rejects every trick of section 36', () => {
  for (const bad of ['https://evil.net', '//evil.net', '/\\evil.net', 'javascript:alert(1)']) assert.equal(safeRedirect(bad), '/');
  assert.equal(safeRedirect('/billing?tab=2'), '/billing?tab=2');
});
```

Run them with `node --test` (the runner is built into Node, no framework to install). A few habits make these tests worth having:

- __Write the negative half.__ For each rule ("one use", "ends sessions", "other tenants see nothing"), one assertion that the allowed thing works and one that the forbidden thing fails. A test that cannot fail is decoration.
- __Break the code on purpose__ now and then (delete the ownership check, drop `used_at IS NULL` from the token update) and confirm that a test goes red. This is manual mutation testing, and it is the quickest way to learn which of your tests are real. Tools such as Stryker automate it.
- __Control time where it lives.__ Expiry of sessions and tokens is decided by the __database clock__ (`now()` in SQL), so move rows into the past. Code that reads `Date.now()` (such as `requireFreshAuth`) can use `mock.timers.enable({ apis: ['Date'] })` from `node:test`.
- __Test statuses and bodies, not stopwatch time.__ "Same answer for known and unknown users" is a stable test. "Takes the same number of milliseconds" is flaky in CI. Measure timing separately and occasionally.
- __Read the emails.__ Most authentication flows pass through an inbox. A real catcher such as Mailpit (it exposes the received messages over an HTTP API) is the end-to-end version of `captureEmails()`.
- __Keep hashing realistic.__ If argon2 slows the suite, create users directly in the database (as `createUser` does) rather than weakening the parameters. If you add a test-only setting, make it impossible to enable in production (section 55).

#### In a real browser

End-to-end tests check what only a browser can: cookies and redirects, the CSP, React's guards, and the browser's own WebAuthn dialog. Playwright and Cypress both drive a real browser. Passkeys can be tested without hardware because Chromium offers a __virtual authenticator__ over the DevTools protocol:

```javascript
// e2e/passkey.spec.js (Playwright)
import { test, expect } from '@playwright/test';

test('register a passkey, sign out and sign in with it', async ({ page, context }) => {
  const cdp = await context.newCDPSession(page);
  await cdp.send('WebAuthn.enable');
  await cdp.send('WebAuthn.addVirtualAuthenticator', {
    options: { protocol: 'ctap2', transport: 'internal', hasResidentKey: true, hasUserVerification: true, isUserVerified: true, automaticPresenceSimulation: true },
  });

  await page.goto('/login');
  await page.getByLabel('Email').fill('ana@example.com');
  await page.getByLabel('Password').fill(process.env.E2E_PASSWORD);
  await page.getByRole('button', { name: 'Sign in' }).click();

  await page.goto('/account/security');
  await page.getByRole('button', { name: 'Add a passkey' }).click();
  await expect(page.getByText('Passkey added')).toBeVisible();

  await page.getByRole('button', { name: 'Sign out' }).click();
  await page.goto('/login');
  await page.getByRole('button', { name: 'Sign in with a passkey' }).click();
  await expect(page).toHaveURL('/');
});
```

For TOTP, an end-to-end test computes the code itself with the same `totp()` function, from the secret the page displays. Keep these tests few and about journeys. The logic is already covered below the browser, where it is faster and less flaky.

__What to cover.__ This table is a starting list. Each row is one test, and each is a section of this tutorial turned into an assertion:

| Area | The test | Expected | Section |
|---|---|---|---|
| Enumeration | Log in with a wrong password and with an unknown email | Same status and body | 13 |
| Enumeration | Ask for a reset for a known and an unknown address | Same `202` | 25 |
| Tokens | Use a reset link twice, and one that has expired | Second use and expired both fail | 11, 27 |
| Tokens | Consume one token with two parallel requests | Exactly one succeeds | 11 |
| Sessions | Replay the cookie after logout | `401` | 23 |
| Sessions | Compare the session id before and after login | Different (no fixation) | 17 |
| Sessions | Reset the password with sessions open on two devices | Both end | 28 |
| MFA | Log in with the right password on an account with MFA | No session, only a challenge | 37 |
| MFA | Reuse a TOTP code within its step | Refused | 38 |
| Authorization | User B asks for user A's resource, in every route | `404` | 47 |
| Authorization | A viewer calls a write route | `403` | 46 |
| Authorization | Send `{ "role": "admin" }` in a profile update | Ignored | 47 |
| Tenants | Query with the tenant setting missing | No rows | 48 |
| CSRF | Post without the custom header | `403` | 33 |
| CORS | Preflight from a foreign origin | No allow headers | 35 |
| Rate limits | The 11th login attempt in the window | `429` | 32 |
| OAuth | Wrong `state`, `nonce`, `aud`, `iss`, expired or badly signed ID token | Refused | 41 |
| Redirects | `returnTo=//evil.net` | Falls back to `/` | 36 |
| Headers | Fetch a page | CSP, HSTS, `nosniff`, `no-store` present | 34 |
| Secrets | Start with a weak or missing key in production | The process refuses to start | 55 |

__How this tutorial was checked.__ The server code blocks of this document (the ones that start with a `// server/...` path) were extracted from the text and run against a real PostgreSQL engine, and the React components were run in a simulated browser against that live server. The sign-up, login, recovery, MFA, passkey and magic-link flows, a mock identity provider for section 41, the two-user tests of section 47 and the key rotations of section 55 were all executed, not just read. The exceptions are the pieces that need an outside service or a real browser (the CAPTCHA call of section 32, the email provider, the Playwright test above) and a few short illustrations. If you copy the code, copy tests like these with it.

__In any language:__ test through the HTTP interface against a real database, write the negative case for every security rule, make two users and let one attack the other, control time at the database, and run scanners in the pipeline. Every ecosystem has the tools: pytest and Django's test client, JUnit with Spring's MockMvc and Testcontainers, RSpec request specs, PHPUnit with Laravel's HTTP tests, xUnit with ASP.NET's `WebApplicationFactory`.

---

### 58. Build it or buy it?

After 57 sections, an honest question: should you build all this? Sometimes yes, and very often no. This tutorial exists so that you __understand__ authentication well enough to do either one properly: to build the pieces you must own, and to judge, configure and verify the ones you buy. A hosted service you cannot evaluate is a risk of its own.

There are three ways to "not build it all":

| Option | Examples (not endorsements. Check each one's current status and pricing) | You get | You still carry |
|---|---|---|---|
| __A library or your framework's module__ | Auth.js, Passport, Better Auth (Node). Django `allauth`, Devise (Rails), Spring Security, ASP.NET Core Identity, Laravel Fortify | Tested building blocks inside your own code and database | Wiring, sessions, recovery, MFA, operations, upgrades |
| __A self-hosted identity server__ | Keycloak, ZITADEL, Authentik, Ory (Kratos and Hydra) | Standard protocols (OIDC, SAML), login screens, MFA, SSO, admin console, data on your servers | Running, patching and backing it up. It is a critical production system |
| __A hosted identity service__ | Auth0, Clerk, Amazon Cognito, Firebase Authentication, Supabase Auth, Stytch, WorkOS | Most features on day one, the vendor operates and patches it, compliance reports | Cost that grows with users, dependence on the vendor, integration work |

Supabase Auth is a useful example of a design that ties back to this tutorial: it is an open-source service on top of PostgreSQL, it issues a JWT, and your database policies read the user from that token (`auth.uid()`), the same idea as the row-level security of section 48, only with the tenant replaced by the user.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["You need<br/>sign-in"] --> B{"Is identity<br/>your product?"}
    B -- "Yes" --> C(["Build it, with<br/>specialists"])
    B -- "No" --> D{"Must user data<br/>stay on your<br/>own servers?"}
    D -- "Yes" --> E(["Self-hosted server,<br/>or a library"])
    D -- "No" --> F{"Small team, tight<br/>deadline, need SSO<br/>or compliance?"}
    F -- "Yes" --> G(["Hosted service"])
    F -- "No" --> H(["A library inside<br/>your framework"])
```

__Reasons to build__ (or to use a library and own the rest): identity __is__ your product or deeply tied to it, unusual requirements no vendor supports, strict data-location rules, a need to avoid per-user pricing at very large scale, and a team that can keep it secure over years. __Reasons to buy__: the team is small, identity is not what you sell, you need enterprise SSO and compliance quickly, and you prefer someone else's on-call rotation for the part that breaks at night. The costs people forget on the building side are not the first version, which is a few weeks. They are the __years afterwards__: MFA, passkeys, new attacks, breach monitoring, support for "I lost my phone", SSO requests from every enterprise customer, audits.

__Buying authentication does not buy authorization.__ This is the most common misunderstanding. A provider proves who the person is and may deliver roles or groups, but the rules of your application (who may delete this project, which tenant a row belongs to) remain yours. All of Part 7 still applies, and so do these:

| Still your job with any provider | Section |
|---|---|
| Verify the tokens it issues correctly (algorithm, issuer, audience, expiry, signature keys) | 19, 41 |
| Keep your own user record and your own id, mapped to the provider's `sub` | 41, 42 |
| Protect your own session or token storage, CSRF, XSS and CORS | 22, 33 to 35 |
| Decide account linking rules and the "last login method" safety | 42 |
| Authorize every request, isolate tenants | 45 to 48 |
| Verify the webhooks the provider sends you | 49 |
| Delete and export user data in both systems | 56 |
| Audit log of __your__ events and alerts | 54 |

__How to evaluate a provider__, in the order of questions that matter:

- __Can you leave?__ Does it speak standard OIDC and SAML? Can you export users, and __password hashes__ (ask in writing, in which format)? Lock-in is a feature of the contract, not only of the code.
- __What is its security record?__ Public incident history, penetration tests, certifications, how it hashes passwords, breached-password checks, brute-force protection, MFA and passkey support.
- __Control you need.__ Session and token lifetimes, revocation, custom claims, branding of pages and emails (from your domain, with your SPF and DKIM, section 29), a real audit log you can export.
- __Where is the data?__ Region and sub-processors, which decides whether your privacy duties (section 56) can be met.
- __What happens on its worst day?__ If the service is down, can your users still use the parts of your app that are already signed in? What is the uptime record and the status page?
- __Price at scale.__ Many are priced per monthly active user, and the jump from a free tier to a big bill is steep. Model your expected growth, not today's count.

__Keep your own user id.__ Whatever you choose, give your users table its own primary key and store the provider's id next to it (the `(provider, provider_user_id)` pair of section 41). Foreign keys all over your database pointing at "the vendor's id" are what turn a switch of vendor into a rewrite.

#### Moving passwords from another system

Moving to your own system, or away from an old one, has one well-known trick: you never need your users' passwords, because you can __upgrade each hash the next time its owner signs in__. The old hash is verified once, the typed password is hashed with Argon2id, and the row is replaced:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["Sign-in with a password"] --> B{"Old hash format?"}
    B -- "No" --> C["Verify with Argon2id"]
    B -- "Yes" --> D["Verify with the old algorithm"]
    D -- "Right" --> F["Re-hash with Argon2id<br/>and save it"]
    D -- "Wrong" --> G(["Refuse"])
    C --> H(["Continue the login"])
    F --> H
```

```javascript
// server/auth/legacyPasswords.js
import bcrypt from 'bcryptjs'; // or the native `bcrypt` package: the same two calls
import { query } from '../db.js';
import { hashPassword, verifyPassword } from './passwords.js';

// Legacy hashes are recognized by their format. bcrypt hashes start with $2a$, $2b$ or $2y$
const isBcrypt = (hash) => typeof hash === 'string' && /^\$2[aby]\$/.test(hash);

// Use it in the login route in place of verifyPassword (section 13). userId is null for the dummy hash
export async function verifyAndUpgrade(userId, hash, password) {
  if (!isBcrypt(hash)) return verifyPassword(hash, password);

  const ok = await bcrypt.compare(password, hash).catch(() => false);
  if (ok && userId) {
    await query('UPDATE users SET password_hash = $1, updated_at = now() WHERE id = $2', [await hashPassword(password), userId]);
  }
  return ok;
}
```

Accounts whose owners never sign in keep their old hash, so decide on a deadline: either __wrap__ every old hash at once (store `argon2(oldHash)` and mark the row, so a login computes the old hash then the wrapper), or send a "please reset your password" email to the rest and remove their old hashes. The same pattern moves you between any two algorithms, including from an old Argon2 setting to a stronger one, which is what `needsRehash` already does in section 9.

__In any language:__ buy what is not your product, own what is your business rules, check what you buy against the same list you would use to build, keep your own user ids, and keep a way out. Whether you build, adopt a framework or pay a vendor, sections 45 to 49 (authorization) and 54 to 57 (operations) are always yours.

---

### 59. Production checklist and common mistakes

This last section is a checklist to copy into a pull request, a launch review or a security questionnaire, followed by the mistakes that cause real incidents.

#### Before launch

__Passwords and accounts__ (sections 7 to 13)

- [ ] Passwords are hashed with Argon2id (or scrypt, or bcrypt), with parameters benchmarked on the production hardware, and old hashes are upgraded at login
- [ ] The policy follows NIST: minimum length (15 without MFA, 8 with), a maximum of at least 64, no composition rules, no forced periodic changes, paste allowed, breached passwords refused
- [ ] Sign-up, login and reset answer the same for known and unknown emails (text, status and time)
- [ ] Emails are normalized (trim, lowercase) and unique through a database index
- [ ] Email verification uses single-use, expiring, hashed tokens, consumed by `POST`

__Sessions and tokens__ (sections 15 to 23)

- [ ] Cookies are `HttpOnly`, `Secure`, `SameSite`, with the `__Host-` prefix, and carry no data of their own
- [ ] Session id is replaced at login and after every privilege change. Idle and absolute timeouts exist
- [ ] JWTs, if used: fixed algorithm, issuer and audience checked, short lifetime, refresh tokens rotated with reuse detection, a kill switch (`token_version`)
- [ ] Logout deletes the server-side session. "Sign out everywhere" exists and runs after password changes
- [ ] No token or session id in `localStorage`, in a URL, or in a log

__Recovery__ (sections 24 to 31)

- [ ] The reset link is built from configuration, never from the `Host` header
- [ ] Reset tokens: 256 bits, hashed at rest, 30 minutes, single use, newest wins
- [ ] A reset ends all sessions, keeps MFA, does not sign in automatically, and sends a "your password changed" email
- [ ] SPF, DKIM and DMARC are published. Click tracking is off for authentication emails
- [ ] Changing the email needs a fresh proof and a confirmation from both addresses

__The front door__ (sections 32 to 36)

- [ ] Rate limits per IP __and__ per account, throttling instead of locking
- [ ] CSRF defense on every state-changing route, including login
- [ ] CSP, HSTS, `nosniff`, `Referrer-Policy`, `no-store` on API responses
- [ ] CORS allow-list with exact origins, never `*` with credentials
- [ ] Redirects after login go through `safeRedirect`
- [ ] No third-party scripts on the login and reset pages

__Second factors and social login__ (sections 37 to 44)

- [ ] MFA is offered to everyone and required for admins. Passkeys are offered
- [ ] The half-signed-in state grants nothing. TOTP codes cannot be replayed. Recovery codes are hashed
- [ ] OAuth: PKCE, `state`, `nonce`, verified ID token, `email_verified` required, `(provider, sub)` as the identity
- [ ] Linking never merges into a verified account by email alone. Nobody can remove their last sign-in method
- [ ] Sensitive actions require recent authentication

__Authorization__ (sections 45 to 49, 53)

- [ ] Deny by default. Every route checks membership and permission on the server
- [ ] Every query that fetches by id also filters by owner or tenant. Unauthorized reads answer `404`
- [ ] Mass assignment is blocked by allow-lists. Role changes obey the escalation rules and the last-owner rule
- [ ] Row-level security or an equivalent is the second wall for multi-tenant data
- [ ] API keys are hashed, scoped, expiring and revocable. Webhooks are signed with a timestamp
- [ ] The UI hides what people cannot do, and the server refuses it anyway

__Operations__ (sections 54 to 57)

- [ ] Every security event is in the append-only audit log, scrubbed of secrets. No secret is in any other log
- [ ] The owner is emailed about new devices, password and email changes, and factor changes
- [ ] Alerts exist for credential stuffing, repeated denials and a failing audit log, and someone has tested them
- [ ] Secrets live in a manager, differ per environment, and are checked at startup. Rotation has been practised
- [ ] Deletion, export and retention work. Breach notification deadlines are known
- [ ] The negative tests of section 57 run in CI, with dependency and secret scans
- [ ] A written incident plan exists, and the "sign everyone out" command is known and tested

#### The mistakes behind real incidents

| Mistake | What goes wrong | Fix | Section |
|---|---|---|---|
| Checking permissions only in the UI | `curl` ignores the hidden button | Check in the API | 53 |
| Fetching by id without checking the owner | Changing the number in the URL shows other people's data | Filter by owner or tenant in the query | 47 |
| "No such user" and "wrong password" differ | Free list of your customers | One message, one timing | 13 |
| Reset token stored in clear text, reusable, or long-lived | A leaked backup or an old email takes over accounts | Hash, single use, 30 minutes | 26 |
| Reset link built from the `Host` header | The victim receives a real email pointing to the attacker | Fixed `APP_URL` | 30 |
| A reset that leaves sessions alive | The attacker stays signed in | End all sessions | 28 |
| JWT with `alg` taken from the token, or no expiry | Forged or immortal tokens | Fixed algorithm, 15 minutes | 19 |
| Token in `localStorage` | One XSS and every token is gone | `HttpOnly` cookies | 22 |
| Auto-merge accounts by email | Pre-hijacking and takeover through social login | Claim rules and verified email | 42 |
| Lockout after N failures | Anyone can lock anyone out | Throttle instead | 32 |
| SMS as the only second factor | SIM swapping | App, passkey or security key | 37 |
| OAuth without `state`, `nonce` or PKCE | Login CSRF and code injection | All three | 41 |
| Logging requests in full | Passwords and tokens in the log platform | Redaction and allow-lists | 54 |
| A secret in git, or in the front-end bundle | Public the moment it is pushed | Secret manager, scanning, rotation | 55 |
| No audit log, no alerts | A breach found by the press, not by you | Section 54 | 54 |
| Disabling CSRF "because it is an SPA" | Cookie-authenticated routes are exposed | Keep the guard | 33 |
| Admin impersonation without a trace | Nobody can tell who did what | Reason, banner, audit entry | 56 |
| Trusting a client-side redirect target | Open redirect, trustworthy phishing | `safeRedirect` | 36 |

#### When something goes wrong

Decide before the incident who is in charge, how to reach them, and what the first command is. The first hour looks like this:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    A["1. Detect<br/>an alert or<br/>a report"] --> B["2. Contain<br/>sign out all,<br/>rotate secrets"]
    B --> C["3. Investigate<br/>read the<br/>audit log"]
    C --> D["4. Fix<br/>close the hole,<br/>restore access"]
    D --> E["5. Notify<br/>users and<br/>authorities"]
    E --> F["6. Learn<br/>change the<br/>process"]
```

- __Contain.__ Stop the bleeding before understanding everything. The "panic button" below signs everyone out and invalidates all outstanding tokens. Rotate the secrets that may be exposed (section 55). Block the offending IP ranges, and if one feature is the hole, switch it off.
- __Investigate.__ The audit log (section 54) answers who, what, when and from where, which is why it must live somewhere an attacker cannot rewrite. Preserve evidence before cleaning up.
- __Fix and recover.__ Close the hole, then make users whole: forced password resets for affected accounts, review of recovery emails and factors (section 28).
- __Notify.__ Affected people, and the authorities when personal data is involved, inside the deadlines of section 56. Say what happened, what data, what you did, and what they should do. Do not minimize.
- __Learn.__ A short written review without blame, and one concrete change to the process or the code.

```sql
-- The panic button. Run it, then tell people why they have to sign in again
DELETE FROM sessions;                                                        -- every browser session
UPDATE refresh_tokens SET revoked_at = now() WHERE revoked_at IS NULL;      -- every refresh token
UPDATE users SET token_version = token_version + 1;                         -- every outstanding JWT
DELETE FROM auth_tokens WHERE used_at IS NULL;                              -- pending reset and magic links
```

__In any language:__ a checklist beats memory. Put this one in your repository, adapt it to your stack, and review it whenever authentication changes.

---

## Appendix

### Proposed exercises

Reading builds understanding, but breaking and building makes it stick. Each exercise names the sections it uses, and the tip is an outline of the answer, not the full code. Do them in the project of the bonus section below. Write the failing test first (section 57).

1. __Audit your own enumeration.__ With `curl`, sign up, log in and ask for a password reset using an email that exists and one that does not. Compare status codes, bodies, headers and response times (run each 20 times and compare the median). _Sections 8, 13, 25._
   <details><summary>Tip</summary>Bodies and statuses should be identical. If times differ, look for work done only on one branch (hashing, a database write, an email send). The fix is "answer first, work in the background" for the reset, and a dummy hash for the login.</details>

2. __Break the reset flow on purpose.__ Remove `AND used_at IS NULL` from `consumeToken`, then write the test that catches it. Do the same with "end all sessions after the reset". _Sections 11, 27, 28, 57._
   <details><summary>Tip</summary>The test is "use the same link twice, the second answer is `400`" and "a session opened before the reset answers `401` afterwards". If you cannot make a test fail by breaking the code, the test is not testing anything.</details>

3. __Add "trust this browser for 30 days" to skip the second factor.__ Design it before you code it. _Sections 37, 38, 54._
   <details><summary>Tip</summary>A random id in an `HttpOnly` cookie, stored hashed per user with an expiry, exactly like the device cookie of section 54. It must be removed when the password changes or the factor is removed, never skip MFA for sensitive actions (section 44), and the owner gets an email when a browser is trusted.</details>

4. __Build the "where am I signed in" page in React.__ List `GET /api/account/sessions`, mark the current one, and add "sign out" per row and "sign out everywhere". _Sections 23, 50, 52._
   <details><summary>Tip</summary>The current session comes from the `current` flag, not from comparing cookies in the browser. After "sign out everywhere", clear the auth context and every data cache, then navigate to the login page.</details>

5. __Warn before the session expires.__ Two minutes before the idle timeout, show a dialog with "Stay signed in" that calls an endpoint which extends the session. _Sections 15, 17, 52._
   <details><summary>Tip</summary>The server decides: expose `expiresAt` from `/me`, and let the client only schedule the dialog. Any authenticated request already moves the idle timeout, so the button can be a plain `GET /me`. Do not extend past the absolute lifetime.</details>

6. __Add a `billing` role__ that can read members and manage nothing else. _Sections 45, 46, 47._
   <details><summary>Tip</summary>Three places must agree: the `PERMISSIONS` map, the `CHECK` constraint of `memberships.role` and `ROLE_RANK` (billing is not "above" member, so decide how the escalation rules treat it). The test of section 46 that compares the map with the constraint should fail until all three are updated.</details>

7. __Add "Sign in with GitHub".__ GitHub speaks OAuth 2.0 but not OpenID Connect, so there is no ID token. _Sections 41, 42._
   <details><summary>Tip</summary>Keep PKCE and `state`. Fetch the user from the GitHub API with the access token, take the numeric `id` as the provider id (never the login name, which can change hands), and read the verified primary email from the emails endpoint. Treat the email as verified only when GitHub says it is.</details>

8. __Make an email change wait 48 hours.__ The new address takes effect only after a delay, and the old address can cancel until then. _Sections 31, 56._
   <details><summary>Tip</summary>Add `confirmed_at` to `email_changes`. Confirming only sets it, and the housekeeping job applies changes whose `confirmed_at` is older than 48 hours. The cancel link keeps working until the job has run.</details>

9. __Write a detection query__ for "a user signed in from more than five different devices in a day". Run it against the audit log and the device table. _Sections 54, 56._
   <details><summary>Tip</summary>`SELECT user_id, count(*) FROM known_devices WHERE first_seen_at > now() - interval '1 day' GROUP BY user_id HAVING count(*) > 5`. Then decide what the alert does: a human, an email to the owner, or a forced re-authentication.</details>

10. __Put row-level security on `api_keys`__ and prove it with a test in which the application role asks for another organization's keys. _Sections 48, 49._
    <details><summary>Tip</summary>Enable RLS, add the same `tenant_isolation` policy, and run the query inside `withTenant(otherOrg, ...)`. Remember that the lookup of a key by its hash happens __before__ any tenant is known, so that one query needs a deliberate, narrow exception (a `SECURITY DEFINER` function, or a separate role).</details>

11. __Share the rate limiter between servers.__ Replace the in-memory `createLimiter` by one that counts in Redis or PostgreSQL. _Section 32._
    <details><summary>Tip</summary>Keep the same interface (`allow`, `isBlocked`, `hit`, `reset`). A fixed window is `INCR` plus `EXPIRE`. Decide what happens when the store is down (for login, fail closed is usually wrong for users and fail open is wrong for attackers: pick one on purpose and alert on it).</details>

12. __Threat-model your own application.__ Draw its login, recovery and authorization flows and, for each arrow, ask the six STRIDE questions: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege. _Sections 5, 59._
    <details><summary>Tip</summary>Spoofing maps to this tutorial's Parts 2 to 6, tampering to token and cookie integrity, repudiation to the audit log, disclosure to enumeration, logs and IDOR, denial of service to rate limits and lockouts, elevation to Part 7. Finish with the ten items you would fix first.</details>

---

### BONUS: Running the example

The code in this tutorial is written to be __read__, but it is also written to be __run__. This section turns the text into a working project.

#### Get the code as files

Every code block that starts with a path comment (`// server/auth/sessions.js`, `// client/src/main.jsx`) is a piece of that file. Some files are shown in several steps, with the later blocks marked "(continued)". The script below collects the pieces of each file in reading order, merges their `import` lines, and writes the files. It also gathers the SQL blocks that start with `-- schema.sql` into one `schema.sql`. Save it as `scripts/extract.mjs`:

```javascript
// scripts/extract.mjs
// Usage: node scripts/extract.mjs README.md app
import fs from 'node:fs';
import path from 'node:path';

const [readme, outDir] = process.argv.slice(2);
if (!readme || !outDir) { console.error('Usage: node scripts/extract.mjs README.md <output folder>'); process.exit(1); }
if (fs.existsSync(outDir) && fs.readdirSync(outDir).length > 0) { console.error(`${outDir} is not empty`); process.exit(1); }

const markdown = fs.readFileSync(readme, 'utf8');
const files = new Map(); // path -> { imports: Map(module -> parts), order: [modules], bodies: [] }
let schema = '';

// A code block opens and closes with three backticks at the start of a line
const FENCE = '`'.repeat(3);
const blocks = new RegExp(`^${FENCE}([a-zA-Z]*)\\r?\\n([\\s\\S]*?)^${FENCE}`, 'gm');

for (const [, lang, code] of markdown.matchAll(blocks)) {
  const firstLine = code.split('\n')[0];
  if (lang === 'sql' && /schema\.sql/.test(firstLine)) { schema += `${code}\n`; continue; }
  if (!['javascript', 'js', 'jsx'].includes(lang.toLowerCase())) continue;

  const header = /^\/\/ ((?:server|client\/src)\/[\w/.-]+\.jsx?)/.exec(firstLine);
  if (!header) continue; // an illustration, not a file
  if (!files.has(header[1])) files.set(header[1], { imports: new Map(), order: [], bodies: [] });
  const file = files.get(header[1]);

  const body = [];
  for (const line of code.split('\n')) {
    const match = /^import\s+(.+?)\s+from\s+'([^']+)';?\s*$/.exec(line);
    if (!match) { body.push(line); continue; }
    const [, specifiers, module] = match;
    if (!file.imports.has(module)) { file.imports.set(module, { def: null, ns: null, named: new Set() }); file.order.push(module); }
    const entry = file.imports.get(module);
    const named = /\{([^}]*)\}/.exec(specifiers);
    if (named) named[1].split(',').map((n) => n.trim()).filter(Boolean).forEach((n) => entry.named.add(n));
    const rest = specifiers.replace(/\{[^}]*\}/, '').replace(/,/g, ' ').trim();
    if (rest.startsWith('* as')) entry.ns = rest; else if (rest) entry.def = rest;
  }
  file.bodies.push(body.join('\n'));
}

for (const [name, file] of files) {
  const imports = file.order.map((module) => {
    const { def, ns, named } = file.imports.get(module);
    const parts = [def, ns, named.size ? `{ ${[...named].join(', ')} }` : null].filter(Boolean);
    return `import ${parts.join(', ')} from '${module}';`;
  });
  const target = path.join(outDir, name);
  fs.mkdirSync(path.dirname(target), { recursive: true });
  fs.writeFileSync(target, `${imports.join('\n')}\n\n${file.bodies.join('\n\n')}\n`);
}
fs.mkdirSync(outDir, { recursive: true });
fs.writeFileSync(path.join(outDir, 'schema.sql'), schema);
console.log(`${files.size} files and schema.sql written to ${outDir}`);
```

Run `node scripts/extract.mjs README.md app`. You get this layout (`client/` holds the React sources only, to be dropped into a Vite project):

```text
app/
├── schema.sql
├── server/
│   ├── app.js                  the Express application (below)
│   ├── index.js                starts it (below)
│   ├── audit.js  config.js  cors.js  db.js  security.js
│   ├── auth/                   passwords, tokens, sessions, jwt, refresh, mfa, totp, passkeys, oidc, devices ...
│   ├── middleware/             requireAuth, requireFreshAuth, requireJwt, csrfGuard, authorize
│   ├── routes/                 auth, password, sessions, account, lifecycle, mfa, passkeys, magic, google, ...
│   ├── jobs/housekeeping.js
│   ├── util/safeRedirect.js
│   └── test/                   helpers.js, auth.test.js, units.test.js
└── client/src/                 main.jsx, App.jsx, api/, auth/, components/, pages/
```

The extracted `server/auth/jwt.js`, `refresh.js`, `requireJwt.js` and `authCookies.js` belong to the __token variant__ of Part 3. The session variant does not use them, and you can delete them if you keep sessions.

#### The Express application

The routers are mounted in a deliberate order. __Security middleware first__ (headers, body limit, cookies, then CORS, `no-store` and the CSRF guard in front of every `/api` route), routers next, and the error handler last. Wiring them in a different order is a classic way to leave one route unguarded, so the whole thing lives in one function that the tests can call:

```javascript
// server/app.js
import express from 'express';
import cookieParser from 'cookie-parser';
import { securityHeaders, noStore } from './security.js';
import { corsMiddleware } from './cors.js';
import { csrfGuard } from './middleware/csrfGuard.js';
import * as auth from './routes/auth.js';
import * as password from './routes/password.js';
import * as reauth from './routes/reauth.js';
import * as magic from './routes/magic.js';
import * as google from './routes/google.js';
import * as lifecycle from './routes/lifecycle.js';
import * as sessions from './routes/sessions.js';
import * as account from './routes/account.js';
import * as connections from './routes/connections.js';
import * as mfa from './routes/mfa.js';
import * as passkeys from './routes/passkeys.js';
import * as orgs from './routes/orgs.js';
import * as projects from './routes/projects.js';
import * as apiKeys from './routes/apiKeys.js';

export function createApp() {
  const app = express();
  app.set('trust proxy', 1);             // one reverse proxy in front, so req.ip is the visitor (section 15)
  app.use(securityHeaders);              // section 34
  app.use(express.json({ limit: '10kb' }));
  app.use(cookieParser());
  app.use('/api', corsMiddleware, noStore, csrfGuard); // sections 33 and 35: in front of EVERY router below

  // Signing in, recovering and linking (Parts 2, 4 and 6)
  app.use('/api/auth', auth.router, password.router, reauth.router);
  app.use('/api/auth/magic', magic.router);
  app.use('/api/auth/google', google.router);
  app.use('/api/lifecycle', lifecycle.router);

  // The signed-in user's own account (these routers require a session)
  app.use('/api/account', sessions.router, account.router);
  app.use('/api/account/connections', connections.router);
  app.use('/api/mfa', mfa.router);
  app.use('/api/passkeys', passkeys.router);

  // Organizations, roles and projects (Part 7)
  app.use('/api/orgs', orgs.router);
  app.use('/api/orgs/:orgId/projects', projects.router);
  app.use('/api/orgs/:orgId/api-keys', apiKeys.router);
  app.use('/api/v1', apiKeys.publicApi); // the machine-to-machine API (section 49)

  app.use('/api', (req, res) => res.status(404).json({ error: 'not_found' }));

  // Last: whatever went wrong, the client gets a short code and the log gets no body, header or cookie
  app.use((err, req, res, next) => {
    console.error('unhandled error', { method: req.method, path: req.path, error: err.message });
    const status = err.status >= 400 && err.status < 500 ? err.status : 500; // body-parser: 400 or 413
    res.status(status).json({ error: status === 500 ? 'server_error' : 'bad_request' });
  });
  return app;
}
```

```javascript
// server/index.js
import { assertConfig } from './config.js';

assertConfig(); // section 55: stop here, with a clear message, if the configuration is wrong

// Loaded only after the check, so a missing key fails with that message and not deep inside a module
const { createApp } = await import('./app.js');
const { purgeDeletedAccounts, deleteExpiredRecords } = await import('./jobs/housekeeping.js');

const port = Number(process.env.PORT ?? 3000);
createApp().listen(port, () => console.log(`API ready on http://localhost:${port}`));

// Hourly housekeeping (section 56). In production use a real scheduler and the owner's database account
setInterval(() => {
  purgeDeletedAccounts()
    .then(() => deleteExpiredRecords())
    .catch((err) => console.error('housekeeping failed', err.message));
}, 60 * 60_000).unref();
```

#### Dependencies, configuration and services

```json
{
  "name": "behind-login-example",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "node --watch --env-file=.env server/index.js",
    "start": "node --env-file=.env server/index.js",
    "test": "node --test \"server/test/*.test.js\""
  },
  "dependencies": {
    "@simplewebauthn/server": "^14.1.0",
    "argon2": "^0.45.2",
    "bcryptjs": "^3.0.3",
    "cookie-parser": "^1.4.7",
    "cors": "^2.8.6",
    "express": "^5.3.0",
    "helmet": "^8.3.0",
    "jose": "^6.2.19",
    "nodemailer": "^10.6.3",
    "pg": "^8.23.1"
  }
}
```

Versions move on. Take the current ones from npm, and run the tests after every upgrade. The front-end side of the examples (React) adds `react`, `react-dom`, `react-router`, `@simplewebauthn/browser` and `qrcode.react`.

| Variable | Used for | Section |
|---|---|---|
| `NODE_ENV` | `production` turns on `Secure` cookies, `__Host-` names and the startup checks | 16, 55 |
| `APP_URL` | The public address of the front end. Source of every link in emails, of CORS and of redirects | 30, 35 |
| `PORT` | Where the API listens (default 3000) | |
| `DATABASE_URL` | PostgreSQL connection string | 7 |
| `DATA_ENCRYPTION_KEY` | 32 random bytes in base64, encrypts TOTP secrets | 38, 55 |
| `JWT_SECRET` | Only for the token variant | 18, 55 |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM` | Email delivery. Without `SMTP_HOST`, emails are printed to the console | 29 |
| `RP_ID` | The domain passkeys are bound to (defaults to the hostname of `APP_URL`) | 39 |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | "Sign in with Google" | 41 |
| `TURNSTILE_SECRET` | The CAPTCHA check | 32 |

```text
# .env.example: copy to .env (which is in .gitignore) and fill in. Never commit real values
NODE_ENV=development
APP_URL=http://localhost:5173
PORT=3000
DATABASE_URL=postgres://postgres:postgres@localhost:5432/behind_login
# node -e "console.log(require('node:crypto').randomBytes(32).toString('base64'))"
DATA_ENCRYPTION_KEY=
# Development mail: run Mailpit (below) and uncomment
# SMTP_HOST=localhost
# SMTP_PORT=1025
```

```yaml
# docker-compose.yml: PostgreSQL and a mail catcher for development
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: behind_login
    ports: ["5432:5432"]
  mail:
    image: axllent/mailpit
    ports: ["1025:1025", "8025:8025"]   # SMTP, and the inbox at http://localhost:8025
```

#### Run it

```text
docker compose up -d                                   # PostgreSQL and Mailpit
node scripts/extract.mjs README.md app && cd app       # the code as files
npm install                                            # with the package.json above
psql postgres://postgres:postgres@localhost:5432/behind_login -f schema.sql
npm run dev                                            # the API on http://localhost:3000
npm test                                               # the tests of section 57
```

For the front end, create a Vite React project, copy `client/src` into it and add one setting. With a proxy the browser talks to a single origin, so there is no CORS to configure and cookies behave as they will in production:

```javascript
// client/vite.config.js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: { proxy: { '/api': 'http://localhost:3000' } },
});
```

__Things to know__ before you trust it with real users:

- __It connects as the database owner__ in this setup, and owners skip row-level security (section 48). To see RLS work, give `app_user` a password and a `LOGIN` right, and connect as it.
- __The rate limiter and the "who is blocked" state live in memory__ (section 32), so they reset on restart and are not shared between servers (exercise 11).
- __Outgoing email is a fire-and-forget queue__ (section 29). A durable queue is the production version.
- __`server/auth/captcha.js`__ is a call to an outside service and is not exercised by the tests. Check it against your provider's documentation.
- __It is an educational baseline__, as the note in section 1 says. Run the checklist of section 59 before you ship it, and keep it updated, because the dependencies and the attacks will.

---

### Glossary

| Term | Meaning | Section |
|---|---|---|
| __ABAC__ | Attribute-based access control: decisions use attributes of the user, the resource and the context | 45 |
| __ACL__ | Access control list: a list on each resource of who may do what | 45 |
| __AMR__ | "Authentication methods references": how the user proved who they are (`pwd`, `otp`, `passkey`...) | 37, 44 |
| __Argon2id__ | The recommended slow, memory-hard function for hashing passwords | 9 |
| __Audit log__ | An append-only record of security-relevant events | 54 |
| __Authentication__ | Proving who someone is | 2 |
| __Authorization__ | Deciding what an authenticated identity may do | 2, 45 |
| __BFF__ | Backend for frontend: a small server of your own that keeps tokens away from the browser | 22 |
| __Brute force__ | Trying many passwords against one account | 32 |
| __CORS__ | The browser rules for which other origins may call your API | 35 |
| __Credential stuffing__ | Trying leaked email and password pairs from other breaches across many accounts | 32 |
| __CSP__ | Content Security Policy: tells the browser where scripts may load and run | 34 |
| __CSRF__ | Making a signed-in browser send a request its owner did not intend | 33 |
| __Entropy__ | Measure of unpredictability, in bits. 256 random bits cannot be guessed | 6, 11 |
| __Envelope encryption__ | Data keys wrapped by a master key kept in a key service | 55 |
| __HMAC__ | A hash that needs a secret key. Used for signatures, TOTP and webhooks | 6, 38, 49 |
| __HSTS__ | Header that makes browsers use HTTPS only for your domain | 34 |
| __IdP__ | Identity provider: the system that authenticates people (Google, Okta, Keycloak...) | 41, 43 |
| __IDOR__ | Insecure direct object reference: reading another person's data by changing an id | 47 |
| __JWT__ | JSON Web Token: a signed set of claims | 18, 19 |
| __`kid`__ | Key id in a token header, telling the verifier which key to use | 55 |
| __Magic link__ | A one-time link sent by email that signs the user in | 40 |
| __MFA__ | Multi-factor authentication: two or more different kinds of proof | 37 |
| __Nonce__ | A value used once. In OIDC it ties an ID token to one login request | 41 |
| __OAuth 2.0__ | A framework for delegated authorization, used for "Sign in with..." | 41 |
| __OIDC__ | OpenID Connect: an identity layer on top of OAuth 2.0, with the ID token | 41 |
| __Open redirect__ | A redirect to an address chosen by an attacker | 36 |
| __Passkey__ | A WebAuthn credential: a key pair, with the private key kept on the user's device | 39 |
| __Pepper__ | A secret added to password hashing, stored outside the database | 9 |
| __PKCE__ | Proof Key for Code Exchange: protects the OAuth authorization code from interception | 41 |
| __RBAC__ | Role-based access control | 45, 46 |
| __ReBAC__ | Relationship-based access control: decisions follow relationships between objects | 45 |
| __Refresh token__ | A long-lived token used to get new short-lived access tokens | 21 |
| __RLS__ | Row-level security: the database filters rows by policy | 48 |
| __RP ID__ | Relying party id: the domain a passkey is bound to | 39 |
| __Salt__ | A random value, different for each password hash | 9 |
| __SAML__ | An XML-based single sign-on protocol, common in enterprises | 43 |
| __SameSite__ | Cookie attribute controlling whether cookies travel with cross-site requests | 16, 33 |
| __SCIM__ | A standard to create and remove users in your app from the company's IdP | 43 |
| __Session__ | The server's memory of a signed-in user, found through an id in a cookie | 3, 15 |
| __Session fixation__ | Making a victim use a session id the attacker already knows | 17 |
| __SSO__ | Single sign-on: one login at the company IdP gives access to many apps | 43 |
| __Step-up authentication__ | Asking for a fresh or stronger proof before a sensitive action | 44 |
| __`token_version`__ | A counter on the user that invalidates every outstanding JWT when raised | 23 |
| __TOTP__ | Time-based one-time password: the six-digit code of authenticator apps | 38 |
| __WebAuthn__ | The browser standard behind passkeys and security keys | 39 |
| __XSS__ | Cross-site scripting: running an attacker's script in your page | 34 |

---

### Further reading

__Standards and guidance__

- [NIST SP 800-63B-4: Digital Identity Guidelines, Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html), the source of the password rules of section 10
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/): [Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html), [Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), [Forgot Password](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html), [Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html), [Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html), [CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html), [Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) and [Secrets Management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/): a numbered checklist for the whole of this tutorial, and [A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) from the Top 10
- RFCs: [6238 TOTP](https://www.rfc-editor.org/rfc/rfc6238), [6749 OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749), [7636 PKCE](https://www.rfc-editor.org/rfc/rfc7636), [7519 JWT](https://www.rfc-editor.org/rfc/rfc7519), [8725 JWT best practices](https://www.rfc-editor.org/rfc/rfc8725), [9700 OAuth 2.0 security best current practice](https://www.rfc-editor.org/rfc/rfc9700), [9470 step-up authentication](https://www.rfc-editor.org/rfc/rfc9470), [9106 Argon2](https://www.rfc-editor.org/rfc/rfc9106)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) and the [WebAuthn specification](https://www.w3.org/TR/webauthn-3/)

__Guides and documentation__

- [passkeys.dev](https://passkeys.dev/) and [SimpleWebAuthn](https://simplewebauthn.dev/), for passkeys in practice
- [MDN: HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies) and [MDN: Web Authentication API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API)
- [Have I Been Pwned: Pwned Passwords API](https://haveibeenpwned.com/API/v3#PwnedPasswords), the k-anonymity range service of section 10
- [PostgreSQL: Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [Node.js: the built-in test runner](https://nodejs.org/api/test.html) and [`crypto`](https://nodejs.org/api/crypto.html)

__Privacy law__ (read the official texts, and talk to a lawyer)

- [GDPR, full text](https://gdpr-info.eu/) and the Brazilian [LGPD (Lei 13.709/2018)](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)
