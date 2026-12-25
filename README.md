# SuddenGone

**Everything your family will need, sealed until they need it.**

[Live site](https://suddengone.com) · [Three minute film](https://youtu.be/YDFDIaPKQfo) · Built and run by [Mark DeLeap King](https://markdeleapking.com)

![SuddenGone home page](screenshots/desktop.png)

## The problem

After a sudden death, a family has to find every account, policy and paper, usually with no list to start from. The phone has a passcode and the email has a password, and almost everything else resets through those two. The information exists only in one person's head.

## What I built

- **A complete hand-off file.** Accounts and how to get into them, the numbers every form asks for, where the papers are, who to call, and letters that open on a chosen date.
- **Sealed in the browser.** Everything is encrypted on the person's own device before it is saved. The service stores ciphertext and cannot read it.
- **A split key.** Each person you name gets a printed card holding half of the key. The other half is released only after a confirmed passing.
- **Release that cannot be gamed.** A report needs a death certificate, human approval, independent confirmation by someone other than the reporter, and a waiting period. Any sign-in or check-in during the wait cancels it.
- **Never presumed dead.** Silence never releases anything. Someone in hospital or out of reach can be marked "alive but can't check in", and the owner can pause for up to a year.
- **For firms too.** Plans for advisers who look after many families, with the same release rules.

## Watch it

A three minute film on how a sealed file is set up and released to family.

<a href="https://youtu.be/YDFDIaPKQfo"><img src="screenshots/film.jpg" alt="SuddenGone film on YouTube" width="640"></a>

## How release works

```mermaid
sequenceDiagram
  participant M as Member
  participant B as Member's browser
  participant S as SuddenGone
  participant F as Named person
  M->>B: Write the file
  B->>B: Encrypt (AES-GCM, key from PBKDF2)
  B->>S: Store ciphertext only
  S-->>F: Printed card with half the key
  F->>S: Report a passing + certificate
  S->>S: Human approval + independent confirmation
  S->>S: Waiting period (any sign-in cancels)
  S-->>F: Release the other half
  F->>F: Combine halves and open in the browser
```

## Engineering highlights

- **Client-side encryption** with PBKDF2 (600,000 iterations) and AES-GCM through WebCrypto, plus a recovery code the member keeps.
- **Activity checks against false reports.** Account activity after the claimed date flags the report and forces an official check and the longest wait.
- **Release never depends on payment.** Billing stops at release, and an unpaid account still opens for the family.
- **Guard tests on product rules** so the core promises (we can't read it, silence never releases) cannot regress quietly.
- **Two-step sign-in, device list and alerts,** CSV import of saved logins, and per-person previews of exactly what each person will receive.

## Stack

Next.js · TypeScript · WebCrypto · Postgres · Stripe and PayPal · Cloudflare (WAF, Access, Turnstile) · Node test runner

## Screens

<p>
  <img src="screenshots/mobile.png" alt="SuddenGone on a phone" width="300">
</p>

---

<sub>The product source is private. This repository documents the product and the engineering decisions behind it. © 2026 [CloudVerg](https://cloudverg.com/) LLC. All rights reserved.</sub>
