# mmail

Keep one public custom-domain identity without splitting `@gmail.com` and custom-domain
traffic across separate Google accounts after Gmail ends third-party "Send as" in January 2027.

- [OPTIONS.md](OPTIONS.md): what's changing, requirements, every option considered (Workspace
  variants including in-place conversion, mmail Outbox, the Gmail app's IMAP accounts, other
  clients, migrating off Gmail, and the rejected relay/fallback approaches), alternative
  workflows, a comparison, and the experiments to run first.
- [DESIGN.md](DESIGN.md): the design for building our own "mmail Outbox" (if staying on
  consumer Gmail: compose in Gmail, dispatch via smtp2go/Forward Email), its web-only mode,
  Sent-copy handling, and an inventory tool.
- [WORKSPACE.md](WORKSPACE.md): pros and cons of Google Workspace for personal use, including
  converting the @gmail.com account. Family groups, Google One and other consumer services
  don't work on Workspace accounts.
- [MIGRATE.md](MIGRATE.md): what you lose by moving mail to another provider (Fastmail,
  Proton, Outlook, iCloud+) against your criteria, a clean-break migration and Google
  Calendar guide, and an optional shadow-archive hybrid that copies mail into Gmail.
- [FILTERING.md](FILTERING.md): exploratory. Better filtering on top of Gmail: native filters
  as code (gmailctl), catch-all aliases routed to plus addresses, a post-delivery watcher on
  mmail's change feed, and political mail as the worked example. Personal use needs no
  Google review.
- [RELAY.md](RELAY.md): exploratory side project. Run our own MX and reverse-alias
  rewriter for zero-tap replies, designed to fail open, with anti-spam, bounces and
  observability. It helps replies only, so it's not the plan.

Status: design only; no code yet.
