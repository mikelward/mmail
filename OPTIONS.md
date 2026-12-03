# Options: life after Gmail "Send as" for third-party addresses

Status: draft, 2026-10-15. Companion to [DESIGN.md](DESIGN.md), which covers the
build-it-ourselves path in detail.

## TL;DR

- **Deadline:** Gmail removes "Send as" for non-Google addresses in **January 2027**, in the
  web UI *and* the mobile apps. During Q3–Q4 2026 it "may restrict new configurations".
  So **don't delete, re-add or re-verify** the existing Send-as entries, and don't rotate
  the SMTP credentials behind them. Gmail's own help says a re-verify means delete and
  re-add, and re-adding may already be blocked.
- **Not changing:** inbound forwarding into Gmail, IMAP/POP/Gmail API access, "Send as" for
  Google-hosted identities (other Gmail addresses, Google Workspace addresses), and
  third-party IMAP/SMTP accounts inside the Gmail Android/iOS apps.
- **Ruled out: Google Workspace for the domain (all variants).** A separate Google account for
  `me@example.net` splits `me@gmail.com` and `me@example.net` across two Google accounts
  (R1/R6, Options 1a–1b). Converting your existing account in place (Option 1c,
  [WORKSPACE.md](WORKSPACE.md)) avoids the split, but turns off Family Link and consumer-only
  Google services (Family groups, Google One/AI Pro, YouTube Premium, Fitbit, Android backup),
  violating R8.
- **Three realistic contenders on Android, depending on how close to work Gmail you need to
  stay.** Desktop web satisfies every Must via our serverless MV3 extension (Option 5a: exact
  Gmail web UI R5, zero extra clicks R10, real Sent/threading R9, clean provider reputation
  R7, one consumer Google account R1/R6/R8). On Android, Google's Gmail app drops third-party
  Send-as and lacks extensions and IMAP IDLE push, leaving three practical paths:
  - **Closest all-in-one Gmail-like experience (zero code): Fastmail (Option 10, ~$60/yr).**
    Modern UI with optional **Labels mode**, conversation threading, customizable
    swipe-to-archive on Android, and mostly matching Gmail web shortcuts (`j`/`k`, `c`, `r`,
    `a`, `u`, `y`, `/`), plus **native FCM push** (instant 2FA codes, R7), native
    custom-domain send & Sent (R9), zero extra taps (R10), a cleaner WYSIWYG composer, and
    your single consumer Google account with Family Link (R1/R6/R8). Worth a 2-week trial to
    judge UI feel and spam filtering.
  - **Keep Gmail as store & exact Gmail web ($0): Thunderbird for Android + Option 5a
    (Workflow A).** Modern Material 3 Android UI (replaces FairEmail, ruled out as ugly/dated).
    Because R1 uses one public identity (`me@example.net`), a **single account**
    (`imap.gmail.com` incoming + `mail.smtp2go.com:587` outgoing + `[Gmail]/Sent Mail`) gives
    zero extra taps (R10) and real Sent (R9) without waiting for per-identity SMTP (#1117).
    Caveats: feels more like an IMAP client than Gmail (labels as folders, no tabs) and its
    foreground-service IMAP IDLE push needs a real-world latency test on your phone (R7).
  - **Exact same Gmail Android app as work ($0): Option 4 + Option 5a (Workflow D).** Test
    first in 15 min via E2, but forces a trade-off between **R10** (+2 taps switching From in
    sending-only mode, which keeps instant native FCM push) and **R7** (5–15 min IMAP polling
    in primary-view mode, which gives 0 taps).
- **Ruled out:**
  - **FairEmail** (dated/cluttered UI, fails R5).
  - **Cloud-proxied Android mail apps** (Spark, Edison, Outlook, BlueMail, Canary): store or
    proxy Gmail credentials on third-party servers for FCM push (violates S4) and/or ride on
    Gmail's Send-as (breaks Jan 2027) or lack external custom-SMTP pairing.
  - **Reverse-alias relays** (addy.io, SimpleLogin, or our own) and **self-hosting**: break
    original DKIM, weaken Gmail spam filtering, add a relay hop or IP-reputation/availability
    risk (failing R7 and S1), and relays fail R10 on brand-new recipients.
  - **Bcc-only web extensions (SendAs Bridge, CustomFrom):** Bcc `me@gmail.com` instead of
    filing into Gmail's real `Sent` (`SENT` label), failing R9.
- **Free fallback (gives up R1 & R2):** send from @gmail.com, optionally with Reply-To set to
  the domain address, plus a small exception path for services that check the sender address.
  Option 0 below covers what that looks like and what it costs you.

Placeholders used throughout: `me@gmail.com` is the primary Gmail account; `me@example.net`
is the custom-domain address (and `*@example.net` its other aliases).

## Contents

1. [What's changing (facts)](#1-whats-changing)
2. [Requirements and constraints](#2-requirements-and-constraints)
3. [The options](#3-the-options)
4. [Alternative workflows](#4-alternative-workflows)
5. [Comparison](#5-comparison)
6. [Recommendation and decision tree](#6-recommendation-and-decision-tree)
7. [Experiments to run before January 2027](#7-experiments-to-run-before-january-2027)
8. [Open questions](#8-open-questions)
9. [Sources](#9-sources)

Confidence tags: **(doc)** stated in Google or vendor documentation; **(reported)** from
third parties or user reports; **(untested)** our inference, needs an experiment.

## 1. What's changing

From Google's help article "Learn about changes to third-party email account support in
Gmail" ([17101213][g-17101213]) (doc):

| When | What |
|---|---|
| Q3 2026 | Announcement; in-product notices to affected users. |
| Q3–Q4 2026 | Transition. Existing Send-as, Gmailify and POP keep working, but "Gmail may restrict new configurations". |
| January 2027 | "Send as" for third-party accounts, Gmailify and POP fetch removed. |

- **Removed:** "You will no longer be able to send mail from third-party email accounts in
  Gmail on the web or in the Gmail mobile apps."
- **Kept, Send as:** "You can continue to use 'Send as' for any Google-hosted identities,
  including other Gmail addresses or aliases associated with your Google Workspace account."
- **Kept, mobile apps:** "Access through the Gmail mobile app for Android, iPhone, and iPad
  will not change. You can continue to add and use non-Google accounts in the Gmail mobile
  app."
- **Kept, other access:** IMAP, POP and the Gmail API "remain fully supported."
- **Kept, forwarding:** forwarding from another provider into Gmail keeps working.
- **Google's suggestions:** use the provider's own app, a desktop IMAP/SMTP client, the Gmail
  mobile app, or Google Workspace for a custom domain.
- **Google's warning:** it cautions against third-party tools or extensions that "replicate
  Send as", because they need your credentials or OAuth tokens. Anything we build holds our
  own token in our own project; see DESIGN.md §8.

The general Send-as help page ([22370][g-22370]) now carries the same banner. It also notes
that a bounced Send-as address "must be deleted and added again" to re-verify, which is
another reason not to touch the existing setup until the cutover.

Not covered by the article: whether the *Reply-To* setting on the primary address survives
(§8). It probably does: it is a property of `me@gmail.com`, not a third-party Send-as.

Context: Forward Email has already changed its "Send Mail As using Gmail" FAQ to say the
setup is deprecated and to point users at its webmail and apps ([FE FAQ][fe-faq])
(doc). Hacker News threads show the same confusion about whether custom domains count as
"third-party". By Google's wording, a domain not hosted on Workspace does count.

## 2. Requirements and constraints

Must:

- **R1** One public identity, and no split Google accounts. Correspondents know you as
  `me@example.net`, and `me@gmail.com` and `me@example.net` must not end up routed to two
  separate Google accounts (as happens if you sign up for a new Google Workspace account on
  `example.net` alongside `me@gmail.com`). Staying on consumer Gmail or keeping
  `me@gmail.com` as the account address is **not** required.
- **R2** Recipients see mail from `me@example.net`, DKIM-signed and DMARC-aligned for
  `example.net` (whether hosted directly by the mail provider or sent through an external
  SMTP provider such as smtp2go or Forward Email).
- **R3** Works well on Android, the primary device (heavy daily use).
- **R4** Works acceptably on desktop web (moderate use).
- **R5** Modern, usable, Gmail-like UX on Android and web — as similar as possible to work
  Gmail. Work stays on Google Workspace Gmail (work policy usually rules out third-party
  clients). Personal mail does not strictly have to live inside the Gmail app itself,
  *provided* any separate app or webmail looks modern and matches Gmail's look, feel and
  muscle memory closely (conversation threading, labels/archive workflow, swipe-to-archive on
  Android, familiar search and keyboard shortcuts on web). Dated or cluttered UIs such as
  FairEmail do not qualify.
- **R6** One Google identity (the Google-services side of R1). Calendar invites and
  Drive/Docs shares addressed to either `me@example.net` or `me@gmail.com` must reach the
  same Google account (e.g. through an alternate email on a single consumer account, or an
  in-place conversion where one account keeps both addresses). No *second* Google account,
  Workspace tenant or Cloud Identity tenant may claim `example.net` alongside
  `me@gmail.com`, or people share with two "you"s and the Google identity splits.
- **R7** Fast, reliable, high-availability delivery (inbound and outbound). Mail must arrive
  and send promptly — including **near-instant push notifications on Android (seconds for 2FA
  and login codes, not 15-minute IMAP polling)** — with high availability, and nothing in the
  setup may risk deliverability (no spam-filter blocks, sender-reputation damage,
  shared/residential IP blocklists, broken SPF/DKIM/DMARC, or fragile relays that drop or
  delay mail).
- **R8** A single personal Google account on the phone, and it must support Family Link and
  consumer Google services (Family groups, Google One/AI Pro, YouTube Premium, Play, Fitbit,
  Android backup). Together with R1/R6, this rules out Google Workspace even via in-place
  conversion (Option 1c).
- **R9** Replies stay in the right thread, and sent copies are visible in Sent and searchable
  (in Gmail — Sent, search, Gemini — when Gmail is the mail store).
- **R10** Zero extra taps compared with today, after initial setup.

*Note on tension:* after January 2027, staying strictly inside the **exact** Gmail Android app
forces a trade-off against R10 (+2 taps) or R7 (15-min IMAP polling), because the Gmail
Android app removes third-party Send-as and has no extensions or IMAP IDLE. Using a modern,
Gmail-like alternative on Android (Fastmail or Thunderbird for Android) can meet R7, R8, R9
and R10 together, trading off exact identity with work Gmail (see §5–§6).

Should:

- **S1** Nothing invasive on a critical path.
  - Ideally inbound mail isn't rewritten by anything we build or a third party: Forward Email
    forwards straight into Gmail, as today.
  - On the outbound side, a failure should be visible and safe: the draft stays in Gmail, you
    get told, and Gmail's own Send still works.
  - Background tidying of your own sent copies, like the optional Sent fixer (DESIGN.md
    §4.7), is opt-in, narrowly matched, off the critical path and recoverable: Trash, never
    hard delete.
- **S2** Picks the right domain identity automatically when replying to mail sent to a domain
  address.
- **S3** Low ongoing maintenance and cost.
- **S4** No new party gets broad access to the mailbox.
- **S5** Gmail-style keyboard shortcuts on desktop (near-must: `g i` to go to Inbox, `e`
  archive, `j`/`k` navigate, `r`/`a`/`f` reply/all/forward, `c` compose, `/` search, `#`
  delete) so muscle memory matches work Gmail.

Nice to have:

- **N1** Works for brand-new recipients, not just replies.

## 3. The options

Options are grouped by how much they change. Each says what it is, how it feels day to day,
pros, cons, cost and confidence.

### Option 0 — Just send from @gmail.com

**What it looks like**

- **Inbound:** unchanged. Forward Email keeps forwarding `*@example.net` into Gmail
  indefinitely.
- **Outbound:** after January 2027 every message, reply and forward, on Android and web, goes
  out `From: me@gmail.com`. Gmail simply stops offering `me@example.net` in the From picker.
- **Optional Reply-To:** set Reply-To on the Gmail address to `me@example.net`: Settings →
  Accounts → Send mail as → *Edit info* on the `me@gmail.com` row → "Specify a different
  'reply to' address" ([22370][g-22370]) (doc for the setting; survival untested).
  Replies then come back via the domain and keep the domain as the conversational address.
- **Display name:** stays the same. Gmail and Workspace recipients will additionally see your
  Google profile photo, which helps them recognise you.
- **Exceptions:** the few cases that *must* come from the domain use an exception path (see
  Option 0b).

**Downsides**, starting with the two you raised:

1. **Systems that match on the sender's address.** These include:
   - helpdesks (Zendesk, Freshdesk, Help Scout, ServiceNow, Jira Service Management), which
     file mail from an unknown sender as a new requester or reject it;
   - reply-by-email on GitHub, GitLab, Discourse and Jira, which only accept verified account
     addresses;
   - mailing lists (Mailman, Google Groups, groups.io), which moderate or reject
     non-subscriber posts;
   - "approved sender" ingest addresses (Send-to-Kindle, TripIt, Expensify receipts and
     similar);
   - banks, schools and government portals that whitelist one address.

   *Mitigation:* add `me@gmail.com` as a secondary or verified address where the service
   allows it (GitHub, GitLab, Kindle, TripIt and Expensify do); subscribe `me@gmail.com` to
   lists with delivery off; ask helpdesks to merge identities; route the rest through the
   exception path. The inventory script (§7, E0) tells you how long this list really is.
2. **Confusion and identity dilution.** Recipients' autocomplete and contacts learn
   `me@gmail.com`; reply-alls spread it; over a few years the domain stops being your de facto
   address. That erodes the main reason to own a domain, which is portability. Reply-To only
   partly counters this, because most clients save the From address, not the Reply-To.
3. **Recipients' filters keyed to the domain address.** VIP lists, spam allowlists and
   corporate gateway rules may misfile mail from the new address.
4. **Privacy.** It exposes the Gmail address, which is also your Google account
   login and recovery target.
5. **Lock-in.** Leaving Gmail later becomes harder, because correspondents know the Gmail
   address.

**Pros:** costs nothing, needs no effort and has nothing to break. Every Gmail feature works
everywhere, and Gmail's own DKIM/DMARC is perfectly aligned.

**Verdict:** violates R1 (splits your public identity by exposing `me@gmail.com`) and R2.
Only a zero-effort *fallback* if you're willing to give up R1, or as part of a hybrid
(Option 0b, workflow F in §4).

### Option 0b — Gmail by default, domain on demand

Hybrid of Option 0 and any domain-capable path below. Use `me@gmail.com` for casual and
new mail. Use `me@example.net` only where it matters:

- replies to people and systems that know only the domain address;
- sender-matched systems;
- formal correspondence.

The domain sends go through whichever exception path is cheapest: Forward Email webmail,
Thunderbird, or the mmail Outbox. This still violates R1's one-public-identity
requirement, though it limits dilution to new and casual contacts while keeping the important
relationships on the domain.

### Option 1 — Make the domain a Google-hosted identity (Workspace): rejected

Google keeps "Send as" for Google-hosted identities, so there are three variants:

- **1a (rejected, R1/R6).** One Workspace Business Starter seat (~$84/yr) for `me@example.net`,
  added as a Send-as address in consumer Gmail over `smtp.gmail.com`. Whether consumer →
  Workspace Send-as is meant to survive is unconfirmed either way.
- **1b (rejected, R1/R6).** Sign up for a new Workspace account on `me@example.net` and move
  home mail there, which is Google's own suggestion for custom domains.
- **1c (rejected, R8).** Buy Workspace on your existing `me@gmail.com` account and verify
  `example.net` on it, so `me@example.net` becomes the primary address and `me@gmail.com`
  keeps delivering to the same Google account ([WORKSPACE.md](WORKSPACE.md)).

**1a and 1b violate R1 and R6.** A separate Google account that owns `me@example.net` takes
over that address across Google, even if it is only used for sending:

- `me@gmail.com` and `me@example.net` route to two separate Google accounts.
- Calendar invitations and Drive/Docs shares addressed to `me@example.net` resolve to the
  Workspace account, not `me@gmail.com`.
- Collaborators see two "you"s and share with whichever they picked, so over time you have
  two half-accounts.
- With 1b, Photos, Play, Family and Google One can't follow, so `me@gmail.com` stays alive
  as a second Google account anyway.

The same split happens with anything else that registers `example.net` in a second Google
organization (Cloud Identity Free, Workspace Essentials). **Don't verify `example.net` in a
separate Workspace or Cloud Identity tenant**, not even for a trial.

**1c satisfies R1 and R6, but violates R8.** Converting your existing account in place keeps
one public identity (`me@example.net`) and one Google account (with `me@gmail.com` still
arriving there), so it avoids the account split. It fails R8 because domain-verified
Workspace accounts can't create, join or manage a family group or supervise children with
Family Link, and can't have Google One/AI Pro, YouTube Premium, Play Pass, Fitbit linking or
Android backup; Gemini also loses Personal Intelligence and consumer connected apps, and
undoing the conversion is poorly supported. Keeping a second consumer Google account on your
phone for Family Link brings back the two-account split (R1/R6/R8). Full pros and cons:
[WORKSPACE.md](WORKSPACE.md).

### Option 2 — mmail Outbox: compose in Gmail, dispatch externally (build)

The build-our-own option; full design in [DESIGN.md](DESIGN.md).

- **The loop:** you write (or reply) in the Gmail app as usual, Gemini included, but leave
  the message as a draft instead of pressing Send. A small personal backend watches drafts
  through the Gmail API with push notifications. It offers "Send as me@example.net" via an
  Android notification action, or a button injected into Gmail web by our own extension.
- **What the backend does:** sends the draft's MIME through smtp2go or forwardemail with
  `From: me@example.net`, inserts the sent copy into the original Gmail thread, and deletes
  the draft.
- **Day to day, Android:** reply in Gmail, Bcc `send@example.net` to mark the draft finished,
  then back (the draft is saved) and tap **Send** on the notification. Without that marker,
  the notification only offers **Review**, which opens the draft before sending. That's two
  taps, so a paused, half-written draft can't go out by accident. There's a short undo
  window either way. It's mmail's own: Gmail's Undo Send only delays Gmail's own Send.
- **Day to day, web:** a "Send as ▾" button next to Gmail's Send, plus a guard that catches
  Gmail's own Send on domain threads.
- **Pros:**
  - Gmail stays the store *and* the UI for home and work.
  - Inbound mail is untouched, so Gmail spam filtering, avatars and unsubscribe all work.
  - Works for new recipients.
  - The domain identity is picked automatically from the thread.
  - Needs only narrow Gmail scopes (drafts, metadata, insert).
- **Cons:**
  - **Fails R10 on Android:** requires a Bcc plus 1–2 extra taps on every domain email.
  - Hitting Gmail's own Send by habit sends from `me@gmail.com`. The web guard prevents
    this; Android can only warn after the fact. Gmail's Undo Send lasts about 5 seconds
    on Android, usually too short for a warning to arrive while you can still undo
    (DESIGN.md §2.5).
  - You run a small service: Cloud Run plus Pub/Sub, effectively free.
  - Needs a personal OAuth client with restricted scopes, published "In production" but
    unverified, since "Testing" tokens expire after 7 days (doc).
  - Some API behaviors need confirming (§7, E3), especially that Sent copies still satisfy R9
    after January 2027.
- **Effort:** a usable Android loop in roughly 2–3 weekends; the web extension about 1–2 more.

### Option 3 — Reverse-alias relay: rejected

**What it is.** It's how SimpleLogin and addy.io work, or we could build one on Forward Email
webhooks.

1. Inbound mail is rewritten so each sender appears as a relay address, e.g.
   `alice=example.org@r.example.net`.
2. Gmail's normal Reply goes to that address.
3. The relay swaps in `From: me@example.net` and sends it on.

It gives zero extra taps **only for Reply and Reply-all.** When you type a recipient in To:
(or forward to someone new), Gmail delivers straight from Google to that person's server,
and no relay is in the path. You'd have to type an encoded address like
`bob=example.org@r.example.net`, or pick it from autocomplete next to the real one (failing
R10 and N1 for new recipients). So a relay can only ever be an add-on, never a replacement.

**Rejected for the plan because it hurts R7 (and violates S1).** Every incoming email has to
pass through the rewriter before Gmail sees it. A bug, outage, misjudged authentication
check, shared relay IP reputation issue or vendor problem delays or drops mail, and rewriting
inbound `From:` breaks the original sender's DKIM and weakens Gmail's spam filtering. It
also:

- breaks sender photos and unsubscribe;
- fills autocomplete with relay addresses;
- still leaks `me@gmail.com` whenever you type someone's real address.

**Possible side project:** running our own MX and rewriter (keeping smtp2go for outbound,
with Forward Email as a fail-open backup MX) could mitigate availability risk, though it
still weakens inbound DKIM/spam checks. Written up in [RELAY.md](RELAY.md).

### Option 4 — Gmail Android app: domain identity as an "Other" IMAP account

Use the Gmail app's still-supported third-party account feature.

**Setup:**

1. Add another account → Other → *Personal (IMAP)*, email `me@example.net`.
2. Incoming: `imap.gmail.com` with `me@gmail.com` and an app password. This logs back in to
   your own Gmail.
3. Outgoing: `mail.smtp2go.com:587` (or Forward Email SMTP).
4. Choose how you use it (note: the Gmail Android app does **not** support IMAP IDLE push for
   third-party IMAP accounts; it polls at a fixed interval, reported):
   - **Sending-only mode (sync = Never, notifications = Off):** you still receive all inbound
     mail — including 2FA codes — via your native Google account in the Gmail app (instant
     FCM push, **satisfies R7**) with Gmail tabs and Gemini, and switch *From* to
     `me@example.net` when replying (**+2 extra taps**, fails **R10**).
   - **Primary-view mode (sync = On):** read and reply inside the IMAP account itself.
     Defaults to `From: me@example.net` (**0 extra taps, satisfies R10**) and keeps
     server-side Gmail spam filtering, **but** polling delays new mail by 5–15 minutes
     (**fails R7** for 2FA codes unless you still keep notifications on in the native Google
     account) and loses Gmail tabs and Gemini.

**Pros:** no code and no server; stays inside the Gmail Android app (R5).

**Cons and unknowns (all untested):**

- The app may refuse `imap.gmail.com` in an "Other" account. No reports of refusal were
  found.
- The From switch may not work across accounts on a reply (affects sending-only mode).
- **Sent copies (R9):** the copy may land in a new "Sent" label rather than Gmail's real Sent
  Mail: AOSP Email, the app's ancestor, looks for a folder literally named "Sent" (reported).
  If so, the optional Sent fixer (DESIGN.md §4.7) can re-file those copies. If the app saves
  no copy at all, Option 4 fails **R9**.
- A duplicate account sits in the account switcher.
- App passwords are unavailable with Advanced Protection.
- Android only; web needs something else.

**Verdict:** a 15-minute experiment (§7, E2) to test both modes and check where Sent copies
land (R9). Note that even if E2 passes, Option 4 forces a trade-off between R10 (+2 taps in
sending-only mode) and R7 (15-min polling in primary-view mode).

### Option 5 — Gmail web browser extension

Once Google removes third-party "Send as" in January 2027, an extension can't send through
Gmail's Send-as backend, and browser extensions can't open raw TCP/SMTP sockets. Instead, a
Gmail web extension intercepts **Send** inside `mail.google.com` and submits the message
directly to your outbound provider's **HTTPS API** (both **smtp2go** `POST /v3/email/mime`
and **Forward Email** `POST /v1/emails` with `raw` accept raw RFC 5322 MIME over HTTPS)
(doc).

**5a. Build (serverless MV3 extension, or paired with Option 2):** an InboxSDK-based MV3
extension (MIT/Apache license, actively maintained, v2.2.30 on 2026-10-08) that adds a native
**From** picker (auto-selected on reply from the thread's `To`/`Delivered-To`), intercepts
Gmail's Send and `Ctrl/Cmd+Enter` via `presending` (**zero extra clicks, satisfies R10**),
offers a 5–10s client-side Undo window before transmitting, and fails safe by keeping the
draft open on error (S1) (doc).

- **Serverless mode (when Android doesn't need the Option 2 server):** the MV3 service worker
  uses your own personal GCP OAuth client (`chrome.identity.getAuthToken` on Chrome, or
  `launchWebAuthFlow` + PKCE on any Chromium browser) to fetch authoritative raw MIME via
  `drafts.get(format=raw)` (lossless HTML, attachments, inline images, and
  `In-Reply-To`/`References`), rewrites `From:`, POSTs directly to smtp2go `/v3/email/mime` or
  Forward Email `/v1/emails`, files the Sent copy via `messages.insert` (satisfying **R9** if
  E3b confirms `SENT`; [DESIGN.md §4.7](DESIGN.md#47-sent-copies-special-handling)), and calls
  `drafts.delete` (with `chrome.storage.local` + `chrome.alarms` recovery if the browser exits
  mid-send). Zero backend infrastructure, $0/mo, zero third-party trust, satisfies **every
  Must on desktop web** ([DESIGN.md §3](DESIGN.md#3-architecture),
  [§4.9](DESIGN.md#49-gmail-web-extension-phase-3)).
- **Server-backed mode (when Android needs full Option 2):** the same extension hands the
  draft ID to our Cloud Run `/dispatch` endpoint instead and holds no Gmail OAuth tokens.
- **Bounded compose & filter improvements vs full replacement:** keeping Gmail's compose box
  as the shell preserves Contacts autocomplete, Gemini, Drive link permission checks,
  attachments and cross-device draft sync for free, while still allowing low-risk wins:
  smarter multi-address paste handling, an optional Markdown-to-HTML render pass, and clean
  outbound MIME normalization (text wrapping, quoting, quoted-printable/UTF-8 encoding) inside
  the MIME transformer before submission. Replacing Gmail's WYSIWYG compose dialog wholesale
  is a much bigger rabbit hole — if Gmail's interactive editor is the real pain point, moving
  home mail to Fastmail (Option 10) is more realistic than rebuilding a composer. Separately,
  if Gmail's filter UI is also a frustration, managing native Gmail filters as code with
  `gmailctl` ([FILTERING.md](FILTERING.md)) solves that without changing providers or
  building a client.

**5b. Buy / existing extensions (late 2026):**

| Extension | Architecture | Providers | Pricing | Notes / trade-offs |
|---|---|---|---|---|
| **SendAs Bridge** (Nov 2026) | Direct browser → provider API; no backend server; no Gmail OAuth; Bcc-to-self + filter for Sent history | **smtp2go**, Resend, Brevo, SES, Mailgun, Postmark (no Forward Email) | Free (1 address) / $19 once (multi + catch-all) | Closest off-the-shelf match (doc), currently listed on Microsoft Edge Add-ons only (not found on Chrome Web Store as of Dec 2026). **Fails R9:** Bcc-only copies don't land in Gmail's real `Sent` (`SENT` label) or clear reply nudges. Also carries DOM-scraping fragility and closed-source store auto-update trust on `mail.google.com` + API key. |
| **CustomFrom** (Nov 2026) | Direct browser → provider API; no backend server; no Gmail OAuth; Bcc-to-self | Resend, SES, Postmark, Mailgun | $15 once | **Fails R9** (Bcc-only), and **no smtp2go or Forward Email** (doc). |
| **MailBridge** | Hosted cloud bridge storing encrypted SMTP credentials + Gmail API OAuth tokens | Any SMTP/IMAP | $14+/yr | Violates S4 (third-party server handles mail and credentials) and adds a third-party reliability dependency (R7) (doc). |
| **Plume** (open-source MIT) | MV3 extension + local native-messaging Python helper → SMTP | Apache relay (forkable) | Free | Alpha; plain-text only (no HTML or attachments); needs a local binary per OS (doc). |

**Verdict:** **5a (serverless MV3 extension)** satisfies every Must on desktop web (including
R9 Sent copies and R10 zero extra clicks), with no backend server. **5b (SendAs Bridge /
CustomFrom)** fails R9 because Bcc-to-self doesn't put copies in Gmail's real Sent.

### Option 6 — Gmail add-on (Apps Script)

**Not recommended.** Add-ons do appear in the Gmail Android app, including compose actions.
But a compose trigger only gets the draft's recipients (`draftAccess: METADATA`): no body, no
draft ID. Nor can an add-on send or close the draft (doc). It could only guess which draft to
dispatch.

### Option 7 — Third-party client over the Gmail store

- **Android — Thunderbird for Android (formerly K-9 Mail):** open-source (no third-party
  cloud credential proxy, satisfies **S4**), refreshed Material 3 UI (sender avatars,
  swipe-to-archive, conversation threading — much cleaner than FairEmail), and supports
  **IMAP IDLE push** via an Android foreground service. Although per-identity SMTP
  ([#1117](https://github.com/thunderbird/thunderbird-android/issues/1117)) is still open,
  **under R1 you only send as `*@example.net`**, so a **single account** — incoming
  `imap.gmail.com` + outgoing `mail.smtp2go.com:587` (or Forward Email SMTP) + default
  identity `me@example.net` + Sent folder `[Gmail]/Sent Mail` — gives **zero extra taps
  (R10)** and **real Sent (R9)** without needing a second account (untested: verify in E5
  whether pairing Gmail OAuth2 IMAP with password SMTP works cleanly or needs a Gmail app
  password). **Caveats:** still feels more like a traditional IMAP client than Gmail (labels
  appear as folders, no category tabs or Gemini, persistent foreground-service notification),
  and Thunderbird's own Nov 2026 update notes that IMAP IDLE push setup and reliability on
  Android are still rough edges — test 2FA push latency on your phone before relying on it
  (**R7**, E5).
- **Android — FairEmail (ruled out, R5):** supports Gmail OAuth, per-identity SMTP and
  reliable foreground-service IMAP IDLE push, **but its UI is dated and cluttered**, failing
  **R5**.
- **Android — other modern clients over Gmail:**
  - **Spark, Edison, Outlook, BlueMail, Canary:** modern UIs with FCM push, **but** they
    generally proxy your Gmail OAuth/IMAP credentials through their own cloud servers to
    deliver FCM push (violating **S4** and adding a third-party availability dependency),
    and/or ride on Gmail's Send-as (Spark breaks Jan 2027) or don't cleanly pair Gmail IMAP
    with an external custom SMTP server.
  - **eM Client for Android:** free modern mobile app supporting custom IMAP/SMTP; routes
    mobile push notifications through eM Client's own Azure push server by default (S4 caveat
    unless disabled), and its desktop client lacks per-identity SMTP.
  - **Aqua Mail:** local Gmail OAuth + per-identity SMTP + IMAP IDLE push without a cloud
    proxy (doc), but proprietary subscription and less Material-3/Gmail-like than Thunderbird
    or Fastmail.
  - **Shortwave, Superhuman, Mimestream:** ride on Gmail's own Send-as, so they lose
    third-party custom-domain sending in January 2027 (and Mimestream is macOS-only).
- **Desktop:** **Thunderbird/Betterbird** have per-identity SMTP and per-identity Sent folder
  (doc), though neither has Gmail-style keyboard shortcuts (`g i`, `e`, etc., **S5**) out of
  the box without add-ons like `tbkeys-lite`. eM Client lacks per-identity SMTP.
- **Web:** self-hosted **Roundcube** with the `identity_smtp` plugin (dated UI, fails R5).
- **Pros:** $0, open-source, keeps Gmail as the store and spam filter, real Sent (**R9**),
  zero extra taps (**R10**), and pairs with Gmail web + Option 5a on desktop so desktop web
  stays 100% identical to work Gmail (including every Gmail keyboard shortcut, **S5**).
- **Cons:** feels less Gmail-like than Fastmail or the Gmail app itself (IMAP folder model,
  no tabs or in-app Gemini), and IMAP IDLE push reliability on Android needs testing (**E5**).

**Verdict:** the best $0 Android client over Gmail now that FairEmail is ruled out on UI —
worth a 15-minute E5 test for UI feel and 2FA push reliability, paired with Option 5a on
desktop web.

### Option 8 — Build our own mail client

A Gmail-API Android app plus web app with a custom send path. It satisfies R1–R4, and it's
technically straightforward per message. But rebuilding search, threading, notifications,
offline, attachments, labels, Calendar cards and Gemini to Gmail's standard is a multi-month
project that never finishes. **Not recommended.** Options 5a, 7 and 10 get far more value for
a fraction of the effort.

### Option 9 — Domain mailbox at the provider (Forward Email)

Turn on IMAP storage at Forward Email ($3/mo for 10 GB) and either add `me@example.net` as an
"Other" account in the Gmail Android app (loses FCM push — 15-min polling, failing **R7**) or
use Forward Email's native Android app (`Forward Email: Private Mail`, launched Nov 2026: FCM
or UnifiedPush notifications, swipe-to-archive, threading, color labels) (doc). Desktop:
Forward Email webmail or desktop app. Auto-forward `me@gmail.com` into `me@example.net` and
keep `me@example.net` as an alternate email on your single consumer Google account.

- **Pros:** officially supported by Forward Email; native Send and FCM push in Forward Email's
  own app; satisfies R1/R6/R8/R9/R10 with zero code.
- **Cons:**
  - Domain mail lives outside Gmail, so Gmail search and Gemini don't see it (a forwarded copy
    into Gmail can archive inbound mail, but sent mail isn't there unless synced).
  - No Gmail spam filtering or Gemini on that mailbox, now that Gmailify is gone (doc).
  - Forward Email's native Android app and webmail are much newer and less battle-tested than
    Fastmail for matching work Gmail's UX (**R5**).

### Option 10 — Migrate mail off Gmail (keep one consumer Google account)

Move `example.net` mail to another provider (e.g. Fastmail), forward `me@gmail.com` into it,
and keep your existing single consumer Google account (with `me@example.net` as an alternate
email) for Calendar, Drive, Photos, Family Link and Google One. Because no second Google
account claims `example.net`, this **satisfies R1, R6 and R8**.

If you also enable the Gmail *shadow archive* in [MIGRATE.md §4](MIGRATE.md#4-the-hybrid-fastmail-primary-everything-copied-into-gmail),
leave Gmail's global automatic forwarding **off** and forward `me@gmail.com` using a Gmail
filter that excludes the shadow-archive plus-addresses (`me+fastmail@gmail.com` and
`me+fastmail-sent@gmail.com`); otherwise Gmail's global forwarder loops archive and Auto Bcc
copies back into Fastmail.

What you'd lose by moving mail to another provider (Gemini over mail, Calendar's auto-added
events, Gmail spam filtering, exact work-Gmail chrome), a provider-by-provider table against
your criteria, the loop-free shadow-archive setup ([MIGRATE.md §4](MIGRATE.md#4-the-hybrid-fastmail-primary-everything-copied-into-gmail)),
and the clean-break migration + Google Calendar guide ([MIGRATE.md §5](MIGRATE.md#5-clean-break-from-gmail-migration-and-google-calendar))
are in [MIGRATE.md](MIGRATE.md).

| Option | Price (2026) | Notes |
|---|---|---|
| **Fastmail** | ~$5–6/mo | Custom domain, wildcard send-as, Gmail import, two-way Google Calendar sync, clean WYSIWYG composer, **native FCM push** (instant 2FA codes), strong deliverability/reputation. **Closest non-Gmail UX to work Gmail (R5/S5):** modern clean UI, optional **Labels mode** (tags + All Mail + Archive), conversation threading, customizable swipe-to-archive on Android, and close-but-not-identical web shortcuts (`j`/`k`, `c`, `r`, `a`, `f`, `u`, `y`, `/`, `z` match Gmail; differences: `g` opens a folder/label picker so Inbox is `g` `i` `Enter` instead of instant `g i`, archive-everywhere is `h` instead of `e`, moving to Trash is `d` while `#` only permanently deletes from Trash/Spam, and there is no built-in key remapping) (doc). Android app is a web-wrapper shell; verify feel and spam filtering in a 2-week trial ([MIGRATE.md](MIGRATE.md)). |
| **Self-host** (Stalwart, Mox, Mailcow) | VPS + relay | **Fails R7:** residential IPs are blocklisted, new VPS IPs suffer cold reputation, port 25 is often blocked, and you own availability/on-call. |
| Proton, Zoho, iCloud+, Purelymail, Migadu, MXroute | $10/yr–$5/mo | Viable stores. All satisfy R1/R6/R8/R9/R10 the same way (keeping one consumer Google account), lose Gmail-native mail features, and match work Gmail less closely than Fastmail (R5); verify spam/deliverability (R7) per provider. Proton has Gmail-like web shortcuts (`g i`, `e`, `j`/`k`) but no IMAP on Android and limited body search. |
| Microsoft 365 custom domain | — | No new custom domains since Nov 2023. |

### Cross-cutting: the Sent folder (R9)

Every path except Gmail's own Send (or moving to another full mail store like Fastmail) has
to get the copy into Gmail's real Sent. `SENT` is a system label that can only be set when a
message is created, never added later, so how each option files its copy decides whether it
meets **R9**. Several Gmail features depend on it: the Sent view, threading of replies,
collapsing your own list echoes, and reply nudges.

| Option | Who files the copy | Meets R9 (real Sent & threading)? | Matches what recipients got? |
|---|---|---|---|
| 0 / 0b @gmail.com | Gmail | ✓ | ✓ |
| 2 mmail Outbox / 5a serverless extension | mmail, at send time | ✓ if one of the strategies in [DESIGN.md §4.7](DESIGN.md#47-sent-copies-special-handling) works (E3b) | ✓, or From shows `me@gmail.com` under the fallback |
| 4 Gmail app IMAP identity | the app, via IMAP APPEND | maybe: may create a "Sent" user label instead (E2; Sent fixer can re-file); **fails R9** if no copy is saved | ✓ |
| 5b Direct-API extension (SendAs Bridge, CustomFrom) | Bcc to `me@gmail.com` + Gmail filter | **✗ fails R9** — arrives as incoming mail (no `SENT` label or nudge clearing) | ✓ |
| 7 Thunderbird (or other IMAP client) | the client, via IMAP APPEND | ✓ once pointed at `[Gmail]/Sent Mail` | ✓ |
| 9 / 10 Off-Gmail provider (Forward Email, Fastmail) | the provider | ✓ in the provider's own Sent & threads (✗ in Gmail's `SENT`, even with a shadow archive) | ✓ |

## 4. Alternative workflows

The options above are building blocks. These are complete day-to-day workflows built from
them, ranked roughly by how close they stay to today.

| # | Workflow | Android | Desktop web | Extra effort per domain email (R10) | Built from |
|---|---|---|---|---|---|
| A | **Thunderbird for Android + Gmail web extension** | Thunderbird for Android (single account: Gmail IMAP IDLE + smtp2go + `[Gmail]/Sent Mail`) | Gmail web → Option 5a serverless extension | **0** (Material 3 Android app; exact Gmail web) | 7 + 5a |
| B | **Draft then dispatch** | Gmail app → Bcc `send@` → back → tap notification (or back → Review → Send) | Gmail web → Option 5a extension | +1 tap and a Bcc, or +2 taps (**fails R10**) | 2 (+5a) |
| C | **Move home mail to Fastmail** | Fastmail app (native FCM push, swipe-to-archive, Labels mode) | Fastmail web (Labels mode, Gmail-like shortcuts, clean composer, optional loop-free Gmail shadow archive) | **0** (closest non-Gmail match to work Gmail) | 10 |
| D | **Two-account Gmail app + web extension** | Gmail app IMAP identity (sending-only = +2 taps; primary-view = 0 taps, 15-min polling) | Gmail web → Option 5a serverless extension (Thunderbird/webmail until then) | +2 taps on Android (or 0 taps with polling); **0** on desktop web | 4 + 5a (or 7) |
| E | **Domain on demand** | Gmail app sends as @gmail.com; Thunderbird for the occasional domain send | Gmail web; Thunderbird or webmail for domain sends | 0 normally; switch apps when it matters (fails R1) | 0b + 7 |
| F | **Gmail address, domain replies** | Gmail app as @gmail.com with Reply-To domain | same | 0 (fails R1 & R2) | 0 |
| G | **Defer domain replies to the desk** | Star or label "reply-as-domain" on the phone | Batch replies in Thunderbird | Delay; batching (fails R10) | 7 |
| H | **Separate home client over Gmail** | Thunderbird for Android for home mail; Gmail app for work | Thunderbird for home; Gmail web for work | **0** (less Gmail-like on desktop than A or C) | 7 |

Notes:

- **A and D need no backend server at all.** Option 5a (serverless MV3 extension) satisfies
  every Must on desktop web with zero cloud infrastructure; on Android you choose between
  **A** (Thunderbird for Android: 0 taps + Material 3 + real Sent, verify IDLE push & UI
  feel in E5) and **D** (Option 4 inside the exact Gmail app: bends R10 or R7 push latency,
  pending E2).
- **C (Fastmail)** is the cleanest zero-code option and the closest non-Gmail match to work
  Gmail across both Android and web (Labels mode, swipe-to-archive, Gmail-like shortcuts,
  native FCM push, 0 taps, better WYSIWYG composer).
- **There is no "nothing changes" workflow.** Keeping today's exact Gmail UX without
  compromise requires Google Workspace (Option 1): a separate seat (1a/1b) splits your Google
  accounts (R1/R6), while converting your existing account in place (1c) loses Family Link
  and consumer Google services (R8, [WORKSPACE.md](WORKSPACE.md)).

## 5. Comparison

✓ meets · ~ partial · ✗ fails

| Option | One identity, no split (R1/R6) | Fast, reliable delivery & reputation (R7) | Consumer phone account (R8) | Threading & Sent (R9) | Zero extra taps (R10) | Modern, Gmail-like UI (R5) | Build effort | Running cost | Verdict / blockers |
|---|---|---|---|---|---|---|---|---|---|
| 0 @gmail.com | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | none | $0 | **fails R1 & R2** (fallback only) |
| 0b Hybrid | ✗ | ✓ | ✓ | ✓ | ~ | ~ | none | $0 | **fails R1** (exposes @gmail.com) |
| 1a / 1b Separate Workspace | ✗ | ✓ | ✓ / ~ | ✓ | ✓ | ✓ | none / migration | ~$84/yr | **rejected: splits Google accounts (R1/R6)** |
| 1c Convert to Workspace | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | conversion | ~$84–168/yr | **rejected: loses Family Link & consumer services (R8)** |
| 2 mmail Outbox | ✓ | ✓ | ✓ | ✓ (pending E3b) | ✗ (Android +1–2 taps + Bcc) | ✓ (exact Gmail) | medium | ~$0 | **fails R10 on Android**; fallback if exact Gmail app beats R10 and E2 fails |
| 3 Relay (bought or built) | ~ (leaks on new mail) | ✗ (breaks inbound DKIM/spam; relay hop) | ✓ | ✓ | ✗ (new recipients) | ✓ | none / high ([RELAY.md](RELAY.md)) | $0–120/yr | **rejected: hurts R7, fails R10 on new mail, violates S1** |
| 4 Gmail app IMAP identity | ✓ | ~ (instant push in send-only; 15-min poll in primary view) | ✓ | ? (verify in E2) | ~ (0 in primary view; +2 taps in send-only) | ✓ (Android exact Gmail) | none | $0 | **test E2 first** — exact Gmail app, but bends R10 or R7 push |
| 5a Serverless MV3 extension | ✓ | ✓ (smtp2go / Forward Email API) | ✓ | ✓ (pending E3b) | ✓ | ✓ (web exact Gmail) | low (~1–2 weekends) | $0 | **meets every Must on desktop web** (no backend server) |
| 5b SendAs Bridge / CustomFrom | ✓ | ✓ | ✓ | ✗ (Bcc-only, no `SENT`) | ✓ | ✓ (web exact Gmail) | none | $0–19 once | **fails R9**; closed-source store trust (SendAs Bridge Edge-only as of Dec 2026) |
| 7 Thunderbird for Android (single acct) | ✓ | ~ (IDLE push + smtp2go/FE; verify E5) | ✓ | ✓ (`[Gmail]/Sent Mail`) | ✓ | ~ (Material 3, IMAP-folder feel; FairEmail ruled out) | none | $0 | **best $0 Android client over Gmail**; test E5 & pair w/ 5a on web |
| 7 FairEmail | ✓ | ✓ (IDLE push + smtp2go/FE) | ✓ | ✓ | ✓ | ✗ (dated, cluttered UI) | none | $0–small | **rejected: fails R5 UI** |
| 8 Own client | ✓ | ✓ | ✓ | ✓ | ✓ | ~ | very high | ~$0 | **not recommended** (multi-month rebuild) |
| 9 Forward Email mailbox + app | ✓ (with @gmail.com fwd) | ✓ (own app FCM) / ~ (Gmail app 15-min poll) | ✓ | ✓ (in FE) | ✓ | ~ (new Nov 2026 app; less Gmail-like than Fastmail) | migration | $36/yr | loses Gmail spam/Gemini; newer/less proven than Fastmail |
| 10 Fastmail | ✓ (with loop-free fwd) | ✓ (native FCM push & strong rep; verify spam) | ✓ | ✓ (in Fastmail) | ✓ | ~ / ✓ (closest non-Gmail match: Labels mode, swipes, shortcuts; web-wrapper app) | migration | ~$60/yr | **strongest zero-code all-in-one**; 2-week trial for UI feel & spam ([MIGRATE.md](MIGRATE.md)) |
| 10 Self-host | ✓ | ✗ (IP blocklists/reputation, availability) | ✓ | ✓ | ✓ | ✗ | high + on-call | VPS + relay | **rejected: fails R7** |

## 6. Recommendation and decision tree

**This week:**

1. **Freeze** the current Send-as config. Write down each address, display name, SMTP
   server/port/user, and the Reply-To. Don't rotate the smtp2go or Forward Email passwords
   before January.
2. **E0 — inventory** (§7). Find out how much mail actually goes out as the domain, to whom,
   and which recipients are sender-matched systems.
3. **E2 — Gmail app IMAP identity test** (15 minutes). Tests both sending-only mode (+2 taps)
   and primary-view mode (0 taps, polling latency), and checks whether Sent copies satisfy R9.
4. **E5 — Thunderbird for Android single-account test** (15 minutes) **and/or a 2-week
   Fastmail trial** (on a test address before moving DNS) to compare how close each feels to
   work Gmail on Android and how fast 2FA notifications arrive.
5. **E3 — Gmail API spikes** (if staying on Gmail). One or two evenings, to verify `SENT`
   filing (R9) for Option 5a (or Option 2) before building.

**Then — choose between the three practical paths:**

```
Keep one consumer Google account on your phone (Family Link & consumer services, R8;
no Workspace tenant for example.net).

How do the quick tests (E2, E5, Fastmail trial) come out?
├─ Want the closest modern Gmail-like UX across Android & web, native FCM push,
│  a better WYSIWYG composer, and zero custom code (~$60/yr)?
│  → Workflow C: Fastmail (Labels mode, Gmail-like swipes & shortcuts; optional
│    loop-free Gmail shadow archive, MIGRATE.md §4).
├─ Want to keep Gmail as store/spam filter + exact Gmail web ($0) and Thunderbird
│  for Android feels modern/fast enough on E5?
│  → Workflow A: Thunderbird for Android (single account: Gmail IMAP IDLE + smtp2go
│    + [Gmail]/Sent Mail) + Gmail web w/ Option 5a serverless MV3 extension (no server).
└─ Need the exact Gmail Android app (same app as work)?
   └─ Run E2 (Option 4 IMAP identity in Gmail app):
      ├─ E2 passes R9 (Sent copies work) and you accept either +2 taps (bends R10)
      │  or 15-min IMAP polling (bends R7 fast push)?
      │  → Workflow D: Option 4 on Android + Option 5a serverless MV3 extension on web
      │    (no backend server; Thunderbird or webmail until 5a ships).
      └─ E2 fails, or neither Option 4 mode is acceptable?
         → Workflow B: full mmail Outbox (Option 2) if exact Gmail app beats R10
           (+1–2 taps + Bcc), otherwise pick Workflow C (Fastmail) or Workflow A
           (Thunderbird for Android + 5a).
```

**Why this order.**

- All Workspace variants are ruled out (1a/1b fail R1/R6; 1c fails R8), relays (Option 3) and
  self-hosting fail R7, Bcc-only web extensions (Option 5b) fail R9, FairEmail fails R5 on
  UI, and cloud-proxied Android apps (Spark, Outlook, Edison, etc.) fail S4 and/or lose
  Send-as in Jan 2027.
- On **desktop web**, Option 5a (serverless MV3 extension) meets every Must with zero cloud
  backend while keeping exact work-Gmail UI.
- On **Android**, **Fastmail** (Workflow C) is the cleanest all-in-one fit if its web-wrapper
  app and spam filtering pass a 2-week trial; **Thunderbird for Android + Option 5a**
  (Workflow A) is the best $0 path that keeps Gmail as the store if E5 passes on UI feel and
  IDLE push latency; **Option 4 + Option 5a** (Workflow D) is the fallback if you want the
  literal Gmail app on Android despite its E2 trade-offs.

## 7. Experiments to run before January 2027

| ID | Experiment | Steps | Pass criteria |
|---|---|---|---|
| **E0** | Inventory of domain sending | Google Takeout → Mail → only the *Sent* label (mbox), then a local script (no OAuth needed). Alternatively Gmail search `in:sent from:(*@example.net)`. Count messages and recipients per domain over 1/3/10 years; flag helpdesk domains (zendesk.com, freshdesk.com, helpscoutapp.com, service-now.com, atlassian.net…), list traffic (List-Id on received mail) and ingest addresses. | A CSV of "who knows me only as @example.net" and "who checks my sender address". |
| ~~E1~~ | ~~Consumer → Workspace Send-as~~ | Dropped: separate Workspace seats (1a/1b) split Google accounts (R1/R6). Don't verify the domain in a second Workspace tenant even for a trial. | — |
| **E2** | Gmail app IMAP identity | On Android, set up as in Option 4. Test both (a) replying in the Google account and switching From (+2 taps) and (b) replying inside the IMAP account (0 taps; note minimum poll interval). | The app accepts `imap.gmail.com`. The reply is delivered from `me@example.net` with DKIM pass. **R9 check:** the sent copy shows in the *same Gmail thread* and in Gmail's Sent. Record exactly where it lands: real Sent, another label (fixable by the Sent fixer), or nowhere (fails R9). |
| **E3** | Gmail API behaviours (for Option 5a / Option 2) | With a throwaway OAuth client: (a) `drafts.get format=raw` on a reply drafted in Gmail — does it carry In-Reply-To/References? (b) the Sent filing strategies S1–S5 in DESIGN.md §4.7 (`mmail doctor`): which ones give `SENT`, thread, and show as "me" (R9)? Run now and again after the January cutover. (c) for Option 2 only, the unfiltered `watch` (DESIGN.md §4.2): latency after leaving compose on Android, and how quickly a sent message and a deleted draft appear in history; how often web autosave fires. (d) Does smtp2go keep our Message-ID? (e) Does `messages.send` rewrite a non-alias From? (f) Gmail's Undo Send, on Android and on web: tap Send on a test draft. Does the draft leave `drafts.list` at the tap or when the window closes? When does the `SENT` message appear, and does the watch fire inside the window? After Undo, does the draft come back with the same draft ID and message ID? | (a)–(d) and (f) behave as DESIGN.md assumes (A9 and A10 for (f)); any deviation is noted there. |
| ~~E4~~ | ~~Reverse-alias trial~~ | Dropped: Option 3 hurts R7 (breaks inbound DKIM/spam, adds relay hop), fails R10 on new recipients, and violates S1. | — |
| **E5** | Thunderbird for Android single-account + IDLE push | Install Thunderbird for Android, add one account: incoming `imap.gmail.com` (test OAuth2 first; fall back to app password if mixed auth fails), outgoing `mail.smtp2go.com:587` (or Forward Email SMTP), default identity `me@example.net`, Sent folder `[Gmail]/Sent Mail`. Enable IMAP IDLE push and exempt the app from Android battery optimization. Send a test 2FA/code email while the phone screen is off and reply from the phone. | Notification arrives in seconds (R7), reply goes out `From: me@example.net` with DKIM pass and 0 extra taps (R10), Sent copy lands in `[Gmail]/Sent Mail` in the same thread (R9), and the UI feels modern/usable enough next to work Gmail (R5). |

## 8. Open questions

1. Will the `Reply-To` setting on `me@gmail.com` survive January 2027 (Option 0, workflow F)?
2. After January, will Gmail still recognise `me@example.net` as "me" in thread display and
   in the "to me" search operators once it is no longer a Send-as address? Will copies we file
   still get `SENT`? This affects Option 2's sent copies; see DESIGN.md §4.7. The alternate
   email on the Google account (R6) may be enough.
3. Will the Gmail Android app keep allowing an "Other" IMAP account that points at
   `imap.gmail.com`? (E2; Google could close this.)
4. App passwords: still offered but "not recommended". If they disappear, Option 4 breaks;
   Option 2 is unaffected (it uses OAuth).

## 9. Sources

Google:
- [Learn about changes to third-party email account support in Gmail (17101213)][g-17101213]
- [Send emails from a different address or alias (22370)][g-22370]
- [Upcoming changes to Gmailify & POP (16604719)](https://support.google.com/mail/answer/16604719)
- [Add another email account in the Gmail app (6078445)](https://support.google.com/mail/answer/6078445)
- [Sign in with app passwords (185833)](https://support.google.com/accounts/answer/185833)
- [Gmail IMAP is always on (7126229)](https://support.google.com/mail/answer/7126229)
- [OAuth app testing/publishing status (15549945)](https://support.google.com/cloud/answer/15549945),
  [unverified apps (13463817)](https://support.google.com/cloud/answer/13463817),
  [restricted scopes (13807380)](https://support.google.com/cloud/answer/13807380)
- [Gmail API push notifications](https://developers.google.com/workspace/gmail/api/guides/push),
  [messages.insert](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.messages/insert),
  [messages.import](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.messages/import),
  [threads guide](https://developers.google.com/workspace/gmail/api/guides/threads)
- [Workspace add-ons on mobile](https://developers.google.com/workspace/add-ons/guides/using-addons)
- [Gemini in Gmail by edition (13952129)](https://support.google.com/mail/answer/13952129)
- [Send or unsend Gmail messages (2819488)](https://support.google.com/mail/answer/2819488),
  [Schedule emails to send (9214606)](https://support.google.com/mail/answer/9214606)

Vendors and projects:
- [Forward Email FAQ (Send Mail As deprecation, webhooks, API)][fe-faq],
  [Forward Email REST API (`/v1/emails`, `raw`)](https://forwardemail.net/en/email-api),
  [Forward Email: Private Mail (Google Play)](https://play.google.com/store/apps/details?id=net.forwardemail.mail)
- [Fastmail features (labels, custom swipes)](https://www.fastmail.help/hc/en-us/articles/360058753254-Fastmail-features),
  [Fastmail mobile app](https://www.fastmail.help/hc/en-us/articles/360060590873-The-Fastmail-mobile-app),
  [Fastmail keyboard shortcuts](https://www.fastmail.help/hc/en-us/articles/360058753534-Keyboard-shortcuts)
- [addy.io: sending from an alias](https://github.com/anonaddy/addy.io/blob/master/source/_articles/aliases/sending-email-from-an-alias.md),
  [SimpleLogin reverse alias](https://github.com/simple-login/documentation/blob/master/docs/getting-started/reverse-alias.md)
- [smtp2go API features (`/v3/email/mime`)](https://developers.smtp2go.com/docs/api-features-guide),
  [smtp2go Send an Email](https://developers.smtp2go.com/docs/send-an-email),
  [smtp2go free plan limits](https://support.smtp2go.com/hc/en-gb/articles/223087947)
- [FairEmail FAQ](https://github.com/M66B/FairEmail/blob/master/FAQ.md),
  [Thunderbird Android per-identity SMTP request #1117](https://github.com/thunderbird/thunderbird-android/issues/1117),
  [Planet Thunderbird (Nov 2026 IDLE push update)](https://planet.mozilla.org/thunderbird/)
- [InboxSDK docs](https://github.com/InboxSDK/inboxsdk-docs), [Plume](https://github.com/CalvinKirs/plume)
- [SendAs Bridge (Edge Add-ons)](https://microsoftedge.microsoft.com/addons/detail/hfemmpjpbjhomgmnoekfgjnlplgonjlm),
  [CustomFrom](https://steadytabs.com/customfrom),
  [MailBridge: Gmail Send As deprecated](https://mailbridge.app/posts/gmail-send-as-deprecated-january-2027/)
- [Cloudflare Email Service limits](https://developers.cloudflare.com/email-service/platform/limits/)

Discussion:
- Hacker News [49565693](https://news.ycombinator.com/item?id=49565693),
  [49162481](https://news.ycombinator.com/item?id=49162481),
  [49956092](https://news.ycombinator.com/item?id=49956092)
- [Proton: Gmail ends Send As for third-party addresses](https://proton.me/blog/gmail-ends-send-as-third-party)
- Undo Send on mobile (reported):
  [9to5Google, 2018](https://9to5google.com/2018/08/20/gmail-android-undo-send/),
  [SupportBee](https://supportbee.com/blog/how-to-unsend-email-in-gmail),
  [Proton](https://proton.me/blog/how-to-unsend-email-gmail)

[g-17101213]: https://support.google.com/mail/answer/17101213
[g-22370]: https://support.google.com/mail/answer/22370
[fe-faq]: https://forwardemail.net/en/faq
