# Architecture Decision Records

Each record states the decision, why, what else was considered, and what it
costs. Decisions are appended, never rewritten — if one is reversed, a new
record supersedes it.

---

## ADR-001 — Modular monolith on Next.js

**Decision.** One Next.js application (App Router, TypeScript strict) with
internal layer boundaries enforced by lint, rather than separate services.

**Why.** The load is a few hundred people and a few thousand books. Every
operational cost lands on a volunteer. A single deployable is the smallest
thing that can be correct.

**Alternatives.** Separate API service (needless network boundary); serverless
functions per operation (harder to keep transactional).

**Cost.** Scaling is vertical only. Irrelevant at this size.

---

## ADR-002 — Neon PostgreSQL rather than Supabase

**Decision.** Neon for the database; Vercel Blob for files.

**Why.** Supabase free projects pause after inactivity and need a manual
restore from the dashboard. A community library that sees no traffic for a week
is exactly that profile, and a librarian meeting a dead database on a Saturday
morning is a real failure. Neon auto-suspends and auto-resumes. No
Supabase-specific feature was in use: the browser never touches the database, so
no row-level security, no Supabase Auth, no Realtime.

**Verified 2026-08-17** against Neon's published plan documentation: free tier
gives 100 projects, 10 branches per project, 0.5 GB storage per project, 100
CU-hours per project per month, scale-to-zero after 5 minutes (not disableable),
and **point-in-time restore limited to 6 hours**.

**Consequence.** That 6-hour restore window is thin. A scheduled logical backup
is therefore required, not optional — see `docs/OPERATIONS.md`.

**Approved by the owner** on 2026-08-16 as a change from the original brief.

---

## ADR-003 — Prisma 6, not 7

**Decision.** Pin Prisma to 6.19.x.

**Why.** Prisma 7 changes client generation and module layout. Phase 0's job is
a stable foundation; a major ORM migration is not part of it. The blueprint
specified Prisma 6.

**Cost.** A future major upgrade. Scheduled deliberately, not stumbled into.

---

## ADR-004 — Next.js 16, not 15

**Decision.** Next 16.3.x, a deviation from the blueprint's "Next.js 15".

**Why.** 16 is the current stable line and the one receiving security patches.
Vercel refuses deploys of Next versions with known CVEs, so tracking the patched
line is an operational requirement, not a preference.

**Consequence.** `middleware.ts` is deprecated in 16 in favour of `proxy.ts`;
the file was renamed accordingly during Phase 0.

---

## ADR-005 — A child's login identity is a card code or a username

**Decision.** Members sign in with their library card code (`MJCL-R0042`) or a
username chosen at activation. One field accepts either. Staff use email.

**Why.** Children aged 5–14 mostly have no email address. Requiring one would
either exclude families or push several children onto a shared parent inbox.
The guardian's email is the recovery and notification channel, stored on
`guardian`, not an identity.

**Consequence.** Supabase Auth and any other email-centric identity provider
were ruled out. Login lookup checks `member_code`, then `username`, then
`email`, and fails with one generic message for all three.

**Approved by the owner** on 2026-08-16.

---

## ADR-006 — Member passwords: 6 characters, no complexity rules

> **The 6-character minimum is superseded by ADR-013 (8 characters).** The rest
> of this record — no complexity rules, the reasoning, the staff exception —
> still stands.

**Decision.** Members: minimum 6 characters, checked against a common-password
blocklist plus the library's own name from configuration, no character-class
requirements. Staff: minimum 12 characters, zxcvbn score ≥ 3.

**Why.** Complexity rules do not make a six-year-old's password stronger; they
make it written on a note stuck to the shelf. The data behind a member account
is a picture-book borrowing history. Compensating controls: 5 failures → a
15-minute lock, a per-IP hourly cap, and short sessions on shared devices.

**Explicitly not applied to staff**, who hold real power over children's data.

**Approved by the owner** on 2026-08-16 as a security decision.

---

## ADR-007 — Catalogue defaults to members only

**Decision.** `library_settings.catalogue_visibility` defaults to `MEMBER_ONLY`.
A Super Admin can switch it to `PUBLIC` without a deploy.

**Why.** The blueprint proposed public-by-default on the grounds that book data
contains no child data. The owner chose to keep the shelf behind the front
door for this deployment. Both remain available; only the default changed.

**Supersedes** the blueprint's §25 decision 3.

---

## ADR-008 — Librarian-only issue and return

**Decision.** Children cannot issue, return or renew. They may raise a renewal
*request*, which a librarian approves.

**Why.** A physical book changes hands at the desk, so the desk records it.
This is also the simplest thing to make hard to misuse.

**Consequence.** `renewal_request` exists in the schema from migration 1. Self
checkout is out of scope and recorded in the roadmap.

**Approved by the owner** on 2026-08-16.

---

## ADR-009 — Opaque server-side sessions, because Credentials cannot use native database sessions

**Decision.** Auth.js issues a cookie containing a single opaque claim, `sid`.
Session state lives in our own `session` table; only the SHA-256 of the handle
is stored. Every request resolves the handle, re-reads the user's status, and
re-computes permissions from the database.

**Why this is not simply "database sessions".** The requirement was database
sessions specifically so that suspension takes effect promptly. While
implementing it, the constraint was verified directly in the installed source —
`node_modules/@auth/core/lib/actions/callback/index.js`, the
`provider.type === "credentials"` branch — which always encodes and sets a token
cookie and **never** calls `adapter.createSession`, whatever `session.strategy`
is set to. Native database sessions are therefore unreachable from any password
login in Auth.js v5.

**What was done instead.** The cookie is reduced to a bearer reference. It
carries no roles, no identity, no permissions — nothing that could be stale.
Everything that governs access is read from the database on every request. The
cookie is transport; the table is truth.

**Verified.** Suspend an active member, and the next request with their existing
cookie redirects to sign-in with zero session rows remaining. Covered by
database tests and confirmed end to end against the running application.

**Alternatives.** A self-contained JWT with roles (rejected: unrevokable until
expiry, which is exactly the failure mode to avoid); dropping Auth.js and
hand-rolling sign-in (rejected: it would mean writing our own CSRF and cookie
encryption, and "do not invent cryptography" applies).

**Cost.** One indexed session query per request. Irrelevant at this scale, and
it buys instant revocation.

---

## ADR-010 — Codes allocated by a single atomic UPDATE

**Decision.** `code_sequence` holds one row per (library, kind). Allocation is
`UPDATE ... SET next_value = next_value + 1 ... RETURNING next_value - 1`.

**Why.** Two librarians cataloguing at the same desk must never receive the same
number. A `SELECT max(...)` followed by an insert has a race window between the
statements; a single UPDATE takes a row lock for its duration, so concurrent
callers serialise. The unique index on `(library_id, copy_code)` sits behind it.

**Verified.** 40 parallel allocations yield 40 distinct consecutive values, and a
failed surrounding transaction rolls the reservation back rather than burning a
code.

---

## ADR-011 — Consent is a ledger, not a boolean

**Decision.** `consent_record` stores type, status, method, version, a verbatim
snapshot of the wording shown, who recorded it, when, and when it was withdrawn.

**Why.** India's DPDP Act 2023 requires verifiable parental consent for
processing a child's personal data. `consent = true` records nothing about
*what* was agreed to. Storing the wording verbatim means a later change to the
text cannot rewrite what a family actually agreed to.

**Not a compliance claim.** The wording and the strength of verification have
not been reviewed by a lawyer. See `docs/SECURITY.md`. The model is deliberately
shaped so stronger verification can be added as a new `ConsentMethod` without
touching the registration workflow.

---

## ADR-012 — Hand-written SQL for constraints Prisma cannot express

**Decision.** Partial unique indexes, CHECK constraints and expression indexes
live in `prisma/sql/001_constraints_and_indexes.sql`, appended to the migration.

**Why.** The guarantees that matter most — one active loan per copy, one open
registration per child, coherent loan dates, valid configuration — cannot be
written in Prisma's schema language, and enforcing them only in application code
means they hold until the first race or the first bug.

**Gotcha found during Phase 0.** `prisma migrate dev` silently **drops** raw
indexes it can introspect but cannot find in `schema.prisma`. A plain
`gin (title gin_trgm_ops)` index was removed on the next migrate. Expression
indexes are invisible to that reconciliation, so the index is now defined on
`lower(title)` — which is what case-insensitive fuzzy search wanted anyway.
CI checks for drift on every run.

---

## ADR-013 — Member password minimum raised from 6 to 8 characters

**Decision.** `PASSWORD_POLICY.member.minLength` = 8. Still no complexity rules.

**Why.** The Phase 1 brief asked for this to be re-examined rather than
preserved by default, and re-examination found 6 too few. Lowercase-only at 6
characters is roughly 3×10⁸ candidates. Argon2id at 19 MiB makes that expensive
rather than impossible, and a child's password is often reused elsewhere, so the
blast radius of a database compromise is not limited to borrowing history.

8 characters raises the space about a thousandfold, and costs a child nothing —
because what we ask for is *length*, not symbols. "bluecatjumps", "dragonfly",
"my dog rex" all pass. The form teaches the habit that actually helps: join two
words together.

**Also added:** the person's own name, username and card code are refused, split
into words so "Rosalind Chen" blocks `rosalind99`.

**Rejected.** 12 characters for members (unusable for a five-year-old);
character-class rules (they produce sticky notes, not entropy).

**Supersedes** the minimum set in ADR-006. Everything else in ADR-006 stands.

---

## ADR-014 — ConsentMethod renamed to a verification-strength vocabulary

**Decision.** `GUARDIAN_ONLINE_FORM` → `WEB_FORM`,
`LIBRARIAN_RECORDED_IN_PERSON` → `ADMIN_VERIFIED`, plus `EMAIL_CONFIRMATION` and
`OTHER_VERIFIED_METHOD`.

**Why.** The original names described *where* consent came from. What matters
legally is *how strongly it was verified*. India's DPDP Act requires verifiable
parental consent, and if a review demands something stronger than a tickbox, the
system must be able to express it without a rewrite.

**How.** `ALTER TYPE … RENAME VALUE`, hand-written. Prisma's generated migration
would have dropped and recreated the enum, destroying every consent record — and
a consent record is evidence of what a family agreed to. `ADD VALUE … BEFORE/AFTER`
positions the new members so the database's enum ordering matches
`schema.prisma`, keeping `migrate diff` clean.

**Consequence.** Adding a stronger verification method is now a new enum value
plus a code path — not a schema change and not a data migration.

---

## ADR-015 — Changing a password ends every session, including the current one

**Decision.** `changeOwnPassword` deletes all sessions for the user. The action
redirects to sign-in.

**Why.** Phase 1 added a rule to `resolveSession`: a session created before
`password_changed_at` is not trusted. That rule makes "changing the password
signs out every other device" true by construction rather than by remembering to
call a function — but it also makes keeping the *current* session impossible,
because that session is also older than the new password.

Keeping it alive would mean rotating its cookie, which only the auth layer can
do; the service layer cannot set cookies. The options were to weaken the rule,
plumb cookie rotation through Auth.js, or sign out.

Signing out is the strictest reading and the simplest to explain: if the change
was made by someone who should not have had the device, they lose it too.

**Cost.** One extra sign-in after a password change. The UI says so plainly.

---

## ADR-016 — Page guards are cosmetic; services remain the boundary

**Decision.** `src/server/page-guards.ts` redirects a person who reaches a page
they may not see. Services continue to throw.

**Why.** Before this, a child tapping a stale link to `/desk` got a 500. Access
was correctly denied — the service threw `NotAuthorizedError` — but a crash page
is the wrong answer for a nine-year-old, and it violates the project's own rule
that errors must be understandable.

**What it is not.** It is not the security boundary, and the module says so at
the top. The deny has already happened by the time a redirect is a possibility;
this only changes what the person sees. Every page behind a guard still calls a
service that checks permissions independently.

**Why it lives outside `@/server/authz`.** Services must never import routing.
Keeping `redirect()` out of the authorization module preserves that.

## ADR-017 — Guardian verification is a separate model from consent

**Decision.** A new `guardian_verification` table, with its own methods, its own
ordered strengths, and its own lifecycle. `consent_record` keeps recording what a
family agreed to; it stops carrying any implication about who they are.

**Why.** These answer different questions. Consent asks *"did a guardian agree,
to what wording, when, and can they withdraw it?"*. Verification asks *"what
evidence is there that the person who agreed is really the guardian?"*. A ticked
box produces an excellent answer to the first and essentially none to the second.

Modelled together, raising the verification bar later would mean rewriting
consent history — a family who consented in August under wording v1 still
consented under wording v1, whatever the library later decides about identity
checks. Falsifying that to accommodate a policy change is not acceptable for a
record whose entire purpose is to be evidence.

**The visible consequence.** The registration queue shows two labelled states
rather than one green tick. That screen decides whether a child gets an account,
and it is the last place the two should be blurred.

**What the database enforces.** Strength is a function of method, checked by
`guardian_verification_strength_matches_method`. One wrong literal in a service
could otherwise store "somebody ticked a box" as `IDENTITY_PROVIDER` and pass the
production gate. The database refuses the row.

## ADR-018 — Required verification strength is configuration, never a constant

**Decision.** `library_settings.required_guardian_verification` decides what a
deployment demands. Default `SELF_DECLARED`, which is a development default and
is labelled as one.

**Why.** Whether a given method satisfies "verifiable parental consent" is a
legal question about a specific jurisdiction at a specific time. This software
must not answer it. Hard-coding any method as sufficient would be exactly the
claim the whole codebase is careful not to make.

It also means raising the bar is an operational change — one UPDATE — rather than
a deployment.

**Checked twice, not once.** At approval and again at activation. The requirement
can be raised while a request sits in the queue or while an activation email sits
unread in an inbox, and when the bar goes up the accounts it went up for must not
walk under it. Tested explicitly.

**Absence of evidence is the weakest state.** An account with no verification
record resolves to `NONE` and fails every requirement above `NONE`. The tempting
bug is to treat "no records found" as "nothing to check"; there is a test whose
only job is to keep that bug out.

**Fail-closed where unimplemented.** Setting the requirement to
`IDENTITY_PROVIDER` makes approval impossible, because nothing can currently
produce that strength. Deliberate, and documented rather than hidden.

## ADR-019 — The media row is the ledger; the bytes follow it

**Decision.** `media_object.pending_deletion_at` makes every stored object either
*claimed* or *scheduled for deletion*. Bytes are written before the row exists and
deleted before the row is removed. A daily sweeper reconciles.

**Why.** A database transaction and an object-store write cannot be made atomic.
Rather than pretend otherwise with compensating logic that is wrong in the
interesting cases, the design makes both failure directions harmless:

- **Upload, then abandon the form.** The object was born with a deadline and
  nobody cleared it, so the sweeper collects it. No orphan.
- **Remove, then storage fails.** The row survives, still scheduled, and
  `getAuthorizedMedia` already refuses anything pending deletion. The sweeper
  retries. No unreachable bytes, and nothing readable that should not be.

Row-first deletion was rejected: it leaves bytes nothing knows about, which for a
private photograph of a child is the one outcome worth engineering against.

**Consequence for replacement.** The profile re-points and the old object is
scheduled in a single commit — transactional from the application's point of
view. Only the byte cleanup is eventual, and it can only ever run late, never
early, and never on an object something still points at.

**Cost.** An object can outlive its usefulness by up to a day if the cron does not
run. That is why the sweep is daily rather than weekly, and why removal and
replacement also purge inline rather than relying on it.

## ADR-020 — Version 1 of the catalogue removes fields rather than hiding them

**Decision.** ISBN, publisher, language and description are **dropped** from
`book_title` in migration 4, not left as unused nullable columns. The catalogue
stores eleven things and no more.

**Why.** A nullable column nobody fills in is not neutral: it is a field a future
screen grows back by accident, and "it was already there" is how a one-minute
form becomes a fifteen-field one. The people cataloguing this collection are
volunteers and, in time, children; every field they do not have to answer is a
book that actually gets on the shelf.

Re-adding any of them now costs a migration and a decision. That is the right
price for a change that makes the form longer.

**Enforcement.** `tests/unit/catalogue.test.ts` reads `schema.prisma` and asserts
each field's absence. Adding one requires deleting a line from a test, which is a
conversation rather than a commit.

**Cost.** If the library ever wants ISBN lookup, it is a migration away rather
than a column away. Judged worth it: the alternative is carrying eleven dead
columns on the guess that one of them might be wanted.

## ADR-021 — Book covers are stored private, with a different rule from child photographs

**Decision.** A book cover goes through the identical storage pipeline as a
child's photograph — same validation, same generated key, same metadata
stripping, same `PRIVATE` visibility, same lifecycle — but `getAuthorizedMedia`
answers a **separate, explicitly written branch** for it: any signed-in member
may see any cover, and a signed-out visitor may too when
`catalogue_visibility` is `PUBLIC`.

**Amended 2026-08-21 (ADR-046).** That branch has one further condition, and it
is narrow on purpose: a signed-out visitor may also read a cover whose title
carries a **credited** donation, because those jackets are on the public donor
pages beside a title and author already printed there. A book the library
bought, and a book given by a family who asked to stay off the page, stay
refused. The check is a query against `donation` rather than a flag, so it
cannot drift away from what the page actually shows. This is not "covers are
public": `catalogue_visibility` still decides the shelf, and the branch for a
child's photograph is untouched.

**Why private storage.** A book jacket is not sensitive. But the catalogue
defaults to MEMBER_ONLY, and a public CDN URL is a way around the front door
that no later permission check can close. Keeping every read behind
`/api/media/[id]` means the answer to "who may see the shelf?" lives in one
setting rather than in whichever URLs have leaked.

**Why a separate branch rather than a shared rule.** The single mistake that
would matter most here is a change intended for book covers quietly loosening
what applies to a child's photograph. Two branches that share no condition
cannot do that. `claimUnclaimedBookCover` is likewise scoped by purpose, so a
book form carrying a child photo's media id is refused.

**Cost.** Covers are not CDN-cached and are re-read from the object store on
every request. At this scale — tens of books, a handful of concurrent readers —
that is cheaper than the class of mistake it prevents.

## ADR-022 — There is no delete in the catalogue, and no counter on a donation

**Decision.** Two absences, treated as architecture rather than as scope:

1. **No delete.** A book that leaves the shelf is `LOST`, `DAMAGED` or
   `ARCHIVED`. No service function removes a `book_copy` or a `book_title`.
2. **No count, total, rank or score on a donation.** Not in the schema, not in
   the service, not in a projection.

**Why no delete.** Somebody in this community gave that book. The record of the
gift outliving the object is the point, and a busy desk plus a delete button is
how a donation from three years ago disappears because a spine fell off.

**Why no counter.** A leaderboard turns a gift into a scoreboard, and a family
who cannot afford to donate would feel it every time they opened the page.
Donating is never a condition of membership, and the thank-you page must not
quietly reintroduce one.

The enforcement is structural rather than editorial: **there is no column to hang
a leaderboard on**, and `DonorCredit` carries exactly one field — the sentence to
render. Adding "sort by generosity" would require first adding a number that
deliberately does not exist. A test asserts both.

**Cost.** "How many books has the library received?" needs a query rather than a
column. Acceptable: that question is asked once a year, by an adult, and does not
need to be on a child's screen.

---

## ADR-023 — Books and readers get separate code namespaces, for humans only

**Decision.** `copy_code_prefix` and `member_code_prefix` carry a letter naming
the kind of thing the code refers to: `MJCL-B0007` is a book on the shelf,
`MJCL-R0007` is a child's library card. Platform defaults are `LIB-B` and
`LIB-R`. The two sequences remain independent, as they always were.

**Why.** Books were briefly labelled in the readers' namespace, on the argument
that a volunteer should learn one shape rather than two. Because the sequences
are independent, that made a collision certain rather than possible: the seventh
book and the seventh card spelled the same string. Two costs followed. Every
spine in the room displayed a string that was also a valid card number, which
against 8-character member passwords (ADR-013) left the password as the only
unknown half of a sign-in. And "look up MJCL-R0007" had two answers, which is
exactly the ambiguity a desk full of children does not need.

**What the letter is not.** It is not an authorization signal and must never
become one. No code path may decide what a record is by parsing a prefix.
`member_code` and `copy_code` are columns on different tables and are only ever
queried by column: `findUserByIdentifier` reads `member_profile` and cannot
return a book; catalogue lookup reads `book_copy` and cannot return a child. If
the two prefixes were made identical again tomorrow, authorization would be
exactly as sound — the tests assert the table boundary, not the string shape.

**Cost.** A volunteer learns two shapes instead of one. Books catalogued under
the old labels had to be renamed, which is only tolerable because it happened in
development, before any label was printed. A code is a permanent physical
sticker; the deployed system must never rewrite one.

**Verified.** A book and a card at the same number are different strings; 25
concurrent book allocations yield 25 distinct codes; a book's own code offered
as a login identity finds nobody; and the code a book used to carry no longer
resolves to it, in search or at its URL.

---

## ADR-024 — The database owns "borrowed", via a deferred constraint trigger

**Decision.** The rule *a copy reads BORROWED if and only if it has exactly one
ACTIVE loan* is enforced by a pair of `CONSTRAINT TRIGGER`s declared
`DEFERRABLE INITIALLY DEFERRED`, not by application code alone.

**Why.** This is the one invariant the whole of circulation rests on, and it is
the one a CHECK constraint cannot express: a CHECK may only look at the row it
is checking, and this rule is about a `book_copy` row and a `loan` row agreeing.
Left to the service layer it would hold until the first refactor, the first
`psql` session, or the first raced request. `AVAILABLE + active loan` and
`BORROWED + no loan` are the two states that make a library's own records
untrustworthy, and they should be unrepresentable rather than merely unlikely.

**Why deferred.** Issuing a book creates a loan and updates a copy, and one of
those necessarily happens first. An immediate trigger would reject a perfectly
correct transaction halfway through. Deferring to `COMMIT` applies the rule to
the end state — which is the state that matters — while remaining inescapable,
because a transaction that would leave the database incoherent simply does not
commit.

**Alternatives.** Application-only checks (fail on any bypass); a materialised
`has_active_loan` column with its own drift problem; making `book_copy.status`
a view over `loan` (loses LOST, DAMAGED and ARCHIVED, which are facts about a
physical object and not about circulation).

**Cost.** A violation surfaces at commit rather than at the offending statement,
so the raw error names no statement. The services check first and raise
something a librarian can read; the trigger is the net underneath them, not the
first line. Tests that build loan rows by hand must now build coherent ones —
three Phase 0 constraint tests were rewritten for exactly this reason, and are
better for it.

**Consequence.** `BORROWED` left `SELECTABLE_STATUSES`. A dropdown that could
set it would be a borrowed book with no borrower, and the database would refuse
the write anyway.

---

## ADR-025 — Overdue is derived at read time and has no representation anywhere

**Decision.** No `is_overdue` column, no `OVERDUE` loan status, no nightly job
that marks anything. A loan is overdue when `status = 'ACTIVE' AND due_at < now()`,
evaluated in the library's configured timezone at the moment somebody asks.

**Why.** A stored overdue flag is only as correct as the last successful run of
whatever sets it. On a volunteer-run system with no operations staff, the failure
mode is a library that believes something untrue about a child — and the person
who finds out is the child being told to bring back a book they returned. A
derived answer cannot be stale, becomes true at midnight with nothing running,
and becomes false the instant a book is returned.

**Alternatives.** A cron job flipping a flag (the failure above); a materialised
view (same staleness, more machinery); a generated column (Postgres generated
columns must be immutable, and `now()` is not).

**Cost.** Every "is this late?" read does the comparison. It is one indexed
predicate against a partial index over active loans only, which stay a rounding
error next to returned ones. `LoanStatus` is therefore three values and reads
oddly to anyone expecting a fourth.

**Enforced.** A test asserts no column matching `%overdue%` exists on `loan`,
`loan_event` or `book_copy`, and that `LoanStatus` is exactly
`ACTIVE, RETURNED, CANCELLED`. The only matches anywhere are reminder
configuration on `library_settings`.

---

## ADR-026 — `loan.view` is shared with readers, so it may never guard a staff screen

**Decision.** One permission key, `loan.view`, is held by every staff role **and
by every reader**. What differs is not the key but the function: the reader's
view is `listOwnLoans()`, which takes no member id and reads the session. The
desk's queries require `["loan.issue", "loan.return", "loan.renew"]`.

**Why.** A child seeing their own books is a read of loans, and inventing a
second key (`loan.view_own`) would put the ownership rule in the permission
system, where it would be one forgotten check away from leaking. Putting it in
the *shape of the function* means there is no "whose loans?" parameter to get
wrong and no id in a URL to increment. The strongest form of "you reach your own
record and no other" is having nothing to tamper with.

**The trap this creates, written down deliberately.** Because every reader holds
`loan.view`, guarding a desk screen with it would hand any nine-year-old the
whole library's loan list with every borrower's name on it. This is exactly the
mistake `book.view` invited in Phase 2 — `book.view` is what lets a child browse,
so the staff catalogue screens require `book.create`/`book.edit`/`book.archive`
instead. The rule generalises: **a permission that readers hold can never guard a
staff surface.**

**Alternatives.** Separate `loan.view_own` and `loan.view_all` (moves ownership
into RBAC, where it is weaker); deciding by `actor.kind === "MEMBER"` (authorization
by user kind rather than by permission, against ADR-006).

**Cost.** The rule has to be known. It is stated in `permissions.ts`, in the
service, in `CIRCULATION.md` §12, and asserted by a test that a member cannot
reach `listLoansForStaff`, `countDeskLoans`, `searchReaders` or `searchCopies`.

**Corollary.** Readers hold no circulation *mutation* permission at all. A test
asserts every permission a member holds ends in `.view`.

## ADR-027 — A deployment may not decide where a physical book is

**Decision.** Migration 6 refuses to run while any copy reads `BORROWED` with no
active loan. It installs `circulation_assert_no_stranded_copies()`, calls it
first, and stops there. It does not reset the copy, does not create a loan, and
writes nothing on the library's behalf. Resolving those books is an explicit,
per-copy, audited act performed by a person through
`npm run reconcile:circulation`, with three possible outcomes: on the shelf
(`AVAILABLE`), a named child has it (a real loan, with the operator's dates), or
whereabouts unknown (`LOST`).

**Why.** The state is a question about the physical world — where is this book? —
and a deployment has no way to answer it. Both automatic answers are assertions
the software cannot support:

* `AVAILABLE` says the book is on the shelf. It may be in a child's bag, and the
  next reader is then promised a book nobody can hand them.
* A loan says a particular child has it. Nothing in the database knows who, and
  the invented borrower would sit in a real child's borrowing history
  permanently, in a system whose whole premise is that history is not rewritten.

Refusing is only viable because there is an honest third answer. `LOST` already
exists in `CopyStatus`, is coherent with the invariant trigger, promises the book
to nobody, and names no child. Without it an operator with a genuinely missing
book would be forced to pick a lie.

**What changed.** The first implementation of Phase 3 reset such copies inside
the migration and wrote an audit row naming each one. That was a defensible
handling of a known demo fixture and an indefensible deployment behaviour, and
conflating the two was the actual error: development knew what that record was,
production does not. The demo record is still reset — now by a person, using the
same tool, having said so.

**Cost.** An upgrade can fail on a database nobody has prepared, and the failure
is at deploy time rather than at a desk. That is the trade being made: a
deployment that stops is recoverable in minutes, and a book quietly declared
available is discovered by a child who was promised it.

**Verification.** `tests/database/circulation-reconciliation.test.ts` constructs
the state by disabling the invariant trigger for one statement — nothing in the
application can produce it — then asserts the guard raises, names the book,
leaves the copy `BORROWED`, and creates no loan and no loan event. Two further
tests read the migration file itself and assert it contains no statement writing
`book_copy` and no `INSERT INTO audit_log`.

## ADR-028 — Borrowing is an allowlist of one account state

**Decision.** Only an `ACTIVE` member may borrow or renew. The rule is
`BORROWING_ALLOWED_STATUSES = ["ACTIVE"]` in `src/lib/circulation.ts`, and it is
enforced inside the issue and renew transactions after the member's row is
locked — never by the screen.

**Why written as an allowlist.** Phase 3 first shipped this as a denylist of
`SUSPENDED`, `DEACTIVATED`, `ARCHIVED`, which let `INVITED` borrow. That was
wrong on its merits — an invited account is one whose guardian has not completed
activation, so nothing has yet confirmed the child is enrolled on the terms the
family agreed to, and lending first is exactly the ordering a children's library
should not adopt. But the shape was the deeper problem: a denylist has to be kept
in step with the enum, and a state added later inherits the right to borrow by
default. An allowlist fails the safe way — a new state cannot borrow until
somebody argues for it in that file.

**One sentence for every refusal.** "This library account is currently
unavailable for borrowing." Which state a family is in is their business and a
conversation; a desk screen that distinguished *invited* from *suspended* would
narrate it to whoever is standing at the counter. A unit test asserts the
sentence contains no state name.

**Cost.** A librarian holding a book and a child who cannot borrow it gets no
explanation from the message. They have a route to one — `/desk/members` shows
"Waiting to set up" — and the remedy for the common case is theirs to apply in a
minute: finish the activation, then lend the book.

**Verification.** All five states are issued against in
`tests/database/circulation.test.ts`, and all five are renewed against; the unit
suite asserts the allowlist has exactly one member and that filtering every
`UserStatus` through `memberMayBorrow` yields `["ACTIVE"]`.

---

## ADR-029 — A reminder is claimed before it is sent, keyed by the loan's own due date

**Decision.** Every due-soon and overdue message is claimed as a row in
`loan_notification` before it reaches an email provider, unique on
`(loan_id, due_at, offset_days)`. The daily job derives which occurrence is due
from the loan's **current** due date, in the library's timezone.

**Why.** This library charges no fines and can compel nobody, so a polite note
to a parent is quite literally the whole mechanism by which books come back. A
reminder that arrives every morning is not a reminder — it is a thing people
filter — and at that point the library has no mechanism at all. The daily cron
runs every day and may run twice; duplicate suppression therefore cannot be an
optimisation, it is the feature.

**Why the insert is the lock.** A check-then-insert in application code has a
window between the halves, and two Vercel cron invocations — or one cron and an
operator running the job by hand — would both walk through it. Two inserts of
the same occurrence cannot both commit, so the loser simply skips. Tested with
genuinely parallel runs against real PostgreSQL.

**Why `due_at` is in the key.** It is what makes renewal work with no
cancellation logic anywhere. Renewing moves the due date, which retires every
occurrence belonging to the old one and leaves the new date's occurrences
unclaimed. Nothing has to remember to cancel a scheduled message, because
nothing was ever scheduled — the job asks the loan, every morning, where it
stands now.

**Alternatives.** A `next_reminder_at` column on the loan (a stored schedule
that a renewal must remember to update, and that a failed job leaves wrong); a
provider-side dedupe key (moves a correctness guarantee outside the database and
outside the tests); scanning `email_event` for a prior send (no constraint, so
it races).

**Cost.** A failed delivery is not retried: the occurrence is spent and the row
reads `FAILED`. A family may miss one note. The alternative is worse — a
provider that reports a failure it actually delivered would produce a second
copy the next morning, and the desk's overdue list never depended on email
anyway.

**Verification.** `tests/database/notifications.test.ts` — the same day twice,
two jobs at the same instant, a renewal in between, and an assertion after a run
that the loan's status, due date, renewal count, borrower, book status and event
history are all byte-for-byte unchanged.

---

## ADR-030 — Approving a renewal request runs the desk's own renewal, under `loan.renew`

**Decision.** `decideRenewalRequest` calls `renewLockedLoan` — the same function
the desk's Keep-longer button calls — inside one transaction with the decision,
and is guarded by `loan.renew`. No new permission was introduced for deciding a
request. A child holds `loan.request_renewal`, which permits asking only.

**Why one code path.** A second implementation of renewal would be a second
place for the renewal rules to live, and the two would drift: a rule added to
one — the overdue policy, the allowance, an eligibility check — would silently
not apply to the other. Extracting the core so both callers arrive at it holding
the loan's lock costs one function and removes that whole class of bug.

**Why not a separate permission.** Approving a request does exactly what the
desk button does. `loan.decide_renewal_request` would name the same power twice,
would be granted to exactly the same roles, and would eventually be granted to
one of them and not the other by mistake. Junior Librarian already holds
`loan.renew`, which is right: answering a child's question is desk work, and
that is the role's whole purpose.

**Why the rules are re-checked at decision time.** A request raised on Monday
can be answered on Wednesday. The book may have gone overdue, the allowance may
have been spent at the desk, the account may have been paused. The check when
the child asks exists so they are told a knowable "no" immediately; the check at
approval is the one that decides.

**Why a refused approval leaves the request PENDING.** The librarian has learnt
something the child could not know. Declining is a decision a person makes, with
a note attached; marking it declined automatically would attribute that decision
to nobody. A `renewal_request.refused` audit row records the attempt.

**Cost.** `renewLockedLoan` takes a transaction client, an actor and a settings
object rather than opening its own transaction, so a future caller could get the
lock ordering wrong. There are two callers, both in the same file, and both
arrive through `lockActiveLoan`.

**Verification.** `tests/database/renewal-requests.test.ts` — parallel
approvals, approve-versus-decline, a desk renewal racing an open request, and an
overdue loan answered late. In every case: one renewal, one `RENEW` event, one
decision.

---

## ADR-031 — A child's action is keyed by the book code, not by a loan id

**Decision.** The reader-facing renewal actions take a `copy_code` — the string
printed on the book — and resolve it against `member_user_id = the session`. No
loan id, member id or library id appears in any reader-facing form.

**Why.** It removes the question rather than answering it. There is no id on the
page to increment, no ownership check to remember, and no field a curious
nine-year-old can edit into somebody else's record — the same shape that makes
`listOwnLoans` take no parameters at all (ADR-026's sibling reasoning). The code
is also what the child is holding, so it is the natural thing for their screen
to send.

**One sentence for every miss.** A code that does not exist, one belonging to
another child, and one already brought back all return *"We could not find that
book on your shelf."* A child probing codes learns nothing about which are real
or who has them.

**Cost.** A book code is not unique across libraries in principle, so the lookup
is scoped by library as well as by member — which it would have to be anyway.
A child holding two copies of the same title cannot exist (two copies have two
codes), so the resolution is unambiguous.

**Verification.** `tests/database/renewal-requests.test.ts` — another child's
book, a fictional code, and a returned book all produce the identical refusal,
and a second reader's screen never contains the first's request.

---

## ADR-032 — Reminders ship switched off, and three carried questions are settled

**Status.** Owner decision, 18 August 2026. This record does not change anything
ADR-029, ADR-030 or ADR-031 decided; it closes questions those records left for
the owner, and it supersedes the corresponding open items in `docs/PHASE-3.md`
§4 and `docs/PHASE-4.md` §7, which now point here.

**Decision 1 — `overdue_reminders_enabled` stays `false`.** The notification
system is built, tested and reachable, and it sends nothing. It stays that way
until four things are true: a production email provider is configured, a sending
domain exists, SPF and DKIM are published for it, and the consent and privacy
questions about writing to guardians are settled.

**Why.** Every one of those four is a precondition for a message that reaches a
parent's inbox rather than their spam folder — and the last is a precondition for
the library being allowed to send it at all. A switch that is off is the honest
representation of a feature whose prerequisites are unmet. Nothing is stubbed,
nothing pretends, and the day the four are true the change is one `UPDATE`.

**What "off" means, precisely.** `library_settings.overdue_reminders_enabled`
defaults to `false` in the schema and is deliberately **not written by the
seed** — a value absent from `prisma/seed/library-config.ts` cannot be turned on
by re-running a seed. `sendCirculationReminders` returns
`{ enabled: false, due: 0, sent: 0, … }` and claims nothing, so no
`loan_notification` row exists to make a later run think a message was already
handled. In development, mail is captured to `.mail/` and read at `/dev/mail`;
no real message has ever left this application.

**Decision 2 — `renewal_period_days` is 14, and this is final.** It matches the
worked example the library runs on: issued 17 August, due 31 August, renewed to
14 September. The platform default of 7 stands for other deployments. This is no
longer an open question in `docs/PHASE-3.md` §4.

**Decision 3 — the internal state stays `DECLINED`.** The enum shipped in
migration 1 with that word and keeps it; no migration. The brief's "REJECTED" is
a synonym, and renaming a state that appears in a database, a Prisma enum, an
audit action and a test suite in exchange for a synonym is a migration bought
with nothing. Child-facing wording stays friendly and stays separate from the
enum — the screen says **"Not this time"**, and a declined ask reads *"The
librarian would like this one back. Please bring it in."* The librarian's note is
never shown to the child.

**Decision 4 — retry and delivery tracking are production-readiness work, not
Phase 4 work.** Two gaps are documented and deliberately unclosed: a claimed
occurrence that fails to send is not retried, and a crash between claiming and
sending leaves a `QUEUED` row that nothing surfaces. Both are stated in
`docs/NOTIFICATIONS.md` §4 and `docs/OPERATIONS.md`. No queue, worker, second
provider or delivery dashboard was added — building retry machinery for a
feature that is switched off would be inventing operational behaviour before the
operation exists.

**Cost.** The library gets no reminders until somebody decides it should. That
is the intended cost: the decision to start writing to families belongs to the
community, not to a default.

**Verification.** `tests/database/notifications.test.ts` asserts the disabled
path sends nothing and claims nothing, and that a send cannot alter a loan.
`tests/unit/circulation.test.ts` pins the settings a deployment actually reads.

---

## ADR-033 — The consent version is shown on the settings screen and cannot be edited there

**Status:** Accepted, 18 August 2026 (Phase 5).

**Context.** Phase 5 gave the library a settings screen, and
`library_settings.consent_version` is a column on the row that screen edits. The
obvious thing to do was to render it as a text field beside the others.

**Decision.** It is rendered as read-only text.

The words a guardian agrees to live in `src/lib/consent.ts`, and every
`consent_record` stores `consent_text_snapshot` — a verbatim copy of what was
shown at the time (ADR-011). The version string names those words. If a Super
Admin could type a new version without the words changing, every consent record
written afterwards would claim to describe wording that never existed; and if
they typed an *old* version back, two different texts would share one name.

New wording is therefore a release: the text changes in the repository, the
version changes with it, and the next guardian to agree gets a record naming the
text they actually saw. **Existing records are never touched by any of this** —
not by a settings change, not by a release.

**Consequence.** Changing the consent wording needs a deploy. For a document
that a lawyer or a knowledgeable resident is supposed to review before it
changes (`CONSENT.md`), needing a release is a feature and not a friction.

**Alternatives rejected.** A version field plus a wording field on the settings
screen: that is a legal-text editor in a children's library admin, and it would
let somebody publish unreviewed consent wording in one click.

---

## ADR-034 — A logo may not be an SVG, even though the upload gate allows one

**Status:** Accepted, 18 August 2026 (Phase 5).

**Context.** `UPLOAD_RULES[BRANDING]` has permitted `image/svg+xml` since Phase
1, when nothing uploaded branding. Phase 5 built the screen that does.

**Decision.** `storeBrandingImage()` refuses SVG and accepts PNG, JPEG and WebP.
The rule in `UPLOAD_RULES` is left as it is.

Two independent reasons, either sufficient:

1. **An SVG is a document that can carry script**, and a logo is the one image
   in this application shown to people who have not signed in — the front page
   and the sign-in screen. `SECURITY.md` already noted that SVG must only ever
   be served from a restrictive-CSP path; refusing it entirely is simpler than
   maintaining that guarantee for a decorative image.
2. **Next's image optimiser refuses SVG by default.** An uploaded one would
   render as a broken mark on every screen in the library, which is a worse
   outcome than not offering the format.

**Why the gate keeps the rule.** `UPLOAD_RULES` describes what the format check
*can* validate; the service describes what the library *wants*. Deleting the
rule would lose the record that SVG was considered, and would make the branding
purpose look identical to a book cover, which it is not.

**Consequence.** A community with an SVG logo must export a PNG. The refusal
happens after the bytes reach storage, so the row it created is scheduled for
deletion immediately and the sweeper collects it — no orphan, no leak.

---

## ADR-035 — The audit viewer shows details for configuration changes only

**Status:** Accepted, 18 August 2026 (Phase 5).

**Context.** `audit_log` has been written since Phase 0, in the same transaction
as every mutation, with `redactMetadata()` stripping anything credential-shaped
at write time. Phase 5 built the first screen that reads it.

**Decision.** `listAuditEvents()` returns the row — when, who, what action,
which kind of record — for everything, and returns `metadata` for
`settings.updated` and `branding.updated` only. Every other action's metadata is
dropped in the service, before the page renders.

**Reasoning.** The two configuration actions carry a before/after of the
library's own policy numbers: `borrowingPeriodDays: 14 → 21`. No person appears
in them. Across the rest of the application, metadata carries children's names,
book titles, guardians' verification methods and refusal reasons — written there
deliberately, because the log is where "why did this child go home empty
handed?" is answered. A screen that printed every blob would turn an operations
tool into a place to browse children.

The row itself stays readable, which is what an operations screen needs: a Super
Admin can see that a photograph was removed, by whom, and when, without the
screen also telling them the reason somebody typed.

**This is a narrowing, not a replacement.** `redactMetadata()` still runs at
write time and nothing here relaxes it. The two protections are independent: one
stops credentials ever being stored, the other stops personal detail being
displayed.

**Consequence.** Answering "why was that photo removed?" still means SQL. That
is the correct amount of friction for reading a note about a child, and the
decision can be revisited per-action rather than wholesale — the list is one
`Set` in `audit-service.ts`.

**Alternatives rejected.** Showing everything (turns the screen into a
children's-detail viewer); showing nothing (makes the settings history
unreadable, and the settings history is the reason the screen exists); a
per-action redaction map (invents a schema for metadata nobody has agreed on,
and would go stale silently the first time a service added a field).

---

## ADR-036 — One private Blob store, and the logo goes through the same door

**Status:** Accepted, 18 August 2026 (production rollout).

**Context.** A Vercel Blob store's access mode is chosen when the store is
created and **cannot be changed afterwards**, and Vercel's own documentation is
explicit that "private storage requires a private Blob store". The `access`
argument on `put()` reads like a per-object choice. It is not: it has to agree
with the store.

The store that had been created was **public**. Three upload purposes existed:
`CHILD_PHOTO` and `BOOK_COVER` private, `BRANDING` public — so no single store
could have served the application, and the one that existed was the wrong mode
for a child's photograph.

**Decision.** One store, private, and `BRANDING` becomes `PRIVATE` with it.
`BlobStorageDriver.put()` refuses a `PUBLIC` object outright rather than storing
it privately and returning a URL that would not resolve.

**Why this way round.** The public visibility was buying nothing. `publicUrl`
was written to the database and read by no component: every image in the
application — a child's photograph, a book cover, the library's logo — is
fetched through `/api/media/[id]`, and that route has allowed a signed-out
request for a `BRANDING` object since Phase 1.1. The logo already worked without
a CDN URL; the CDN URL was the part nobody used.

The alternative was a second, public store with a second credential, so that a
logo could be delivered a few milliseconds sooner. For a library serving 140
flats that is a worse trade in every direction: another token to leak, another
store to keep straight, and a public bucket sitting one wrong `visibility`
constant away from a child's photograph.

**Consequence.** The logo is served by a function rather than the CDN. At this
scale that is not measurable. `publicUrl` remains in the schema and is now
always null in production; the database CHECK that forbids a private object from
carrying a public URL is unaffected and still correct.

**Held by test.** `tests/unit/production-guards.test.ts` asserts that no upload
purpose is `PUBLIC` and that the driver throws when handed one. Adding a public
purpose fails there, where the answer is a decision, rather than in production,
where the answer would be a second store.

---

## ADR-037 — Three assignable roles, one Super Admin, and no role editor

**Status.** Accepted, Version 1.

**Decision.** The library hands out exactly three roles: **Super Admin,
Librarian, Reader.** `JUNIOR_LIBRARIAN` and `GUARDIAN` remain seeded and are
marked `is_assignable = false`. The staff screen creates Librarians only — no
role dropdown, no promotion, and `setStaffRole` has been removed rather than
guarded. The single Super Admin is created by `npm run create-admin` when the
library is set up.

Two permissions moved off Librarian in the same change:

| Permission | Why it moved |
|---|---|
| `registration.review` | Whether a child becomes a member of this library is the owner's decision. A librarian keeps `registration.view`: they see the queue and meet the family, and can tell a parent where things stand. |
| `member.deactivate` | Ending a membership when a family leaves the building is not a mistake to be able to make at a busy desk. Suspending — reversible — stays with the librarian. |

**Why not a role editor.** Because the two accidents it enables are the two this
library cannot recover from on its own: a second administrator nobody meant to
make, and a sole administrator who has demoted themselves. Guarding a feature
nobody needs is more code than not having it. There is no screen, action or
service call in the application that grants `SUPER_ADMIN` to anybody.

A dormant role is closed rather than hidden: `getActor` skips a non-assignable
role when it computes permissions, so a stale `user_role` row pointing at
`JUNIOR_LIBRARIAN` grants nothing.

**Consequence.** `role.manage` now guards nothing and has joined
`DORMANT_PERMISSIONS`, where the settings screen names it under "Not available
yet". Handing the library over to a different administrator is a deliberate act
run by somebody with database access, not a dropdown.

**Held by test.** `tests/unit/permissions.test.ts` asserts exactly three
assignable roles and that no role but Super Admin holds a destructive
permission. `tests/database/authorization.test.ts` asserts a librarian cannot
reach staff management, and that `setStaffRole` does not exist.
`tests/database/registration.test.ts` asserts a librarian may list the queue and
may not answer it.

---

## ADR-038 — A child may ask for a book, and approving the ask runs the desk's own issue

**Status.** Accepted, Version 1.

**Context.** The catalogue is browsable by children, and the books are physical
objects on shelves in the Mana Jardin yoga room. Finding a book on a screen is
not the same as taking it home, and a system that blurs the two teaches children
that it is.

**Decision.** A reader holds `loan.request` and can ask for any copy on the
shelf. The request **moves nothing**: the copy stays AVAILABLE, no loan exists,
no due date is set. A librarian answers it at `/desk/requests`, and **approving
calls `issueLockedLoan` — the same function the desk's Issue button calls, in
the same transaction.**

That is the whole point of the design. The borrowing limit, the ACTIVE-member
rule, the copy's condition and the one-active-loan-per-copy index are all
enforced on this path without this path knowing any of them, because it has no
rules of its own. A rule added to issuing cannot be missed here.

**What was deliberately not built.** No reservations, no holds, no waitlists, no
queue positions. The entire queueing model is one partial unique index:
`borrow_request_one_pending_per_copy`. One child at a time may be waiting for
one physical book; a second asker is told it is spoken for and can ask again in
a few days, which is true, and is kinder than a number telling them they are
sixth.

A pending request counts against the borrowing limit alongside active loans.
Without that, a child could ask for nine books and a librarian would have to be
the one to say no eight times.

**A refused approval leaves the request PENDING**, exactly as a refused renewal
does (ADR-030). The librarian has learnt something the child could not, and the
honest next step is theirs: decline with a reason, or fix the problem and
approve. Marking it declined on their behalf would attribute a decision to
somebody who never made one.

**Held by test.** `tests/database/borrow-requests.test.ts` — 24 tests covering
the ask, the limit, the one-per-copy rule, the two decisions, tenancy, and the
fact that the borrowing limit refuses an approval without this path mentioning
it.

---

## ADR-039 — Deletion belongs to the Super Admin, and it cannot erase history

**Status.** Accepted, Version 1.

**Context.** Until now there was no delete anywhere in the application, on the
principle that somebody gave every book and erasing the record erases the gift.
That principle is right and it left one real problem unsolved: a book entered
into the catalogue twice. Archiving a duplicate leaves a permanent ARCHIVED row
recording a book the library never had.

**Decision.** `deleteBook` exists, `book.delete` is held by the Super Admin
alone, and the rule is drawn around **history rather than status**:

> A copy that anything has ever happened to cannot be deleted.

One loan ever, one borrow request ever, or any donation, and the service refuses
and says to archive it instead. What remains deletable is exactly the row that
records nothing: catalogued, never lent, never asked for, never given. A title
left with no copies goes with its last copy.

The deletion is audited **inside the same transaction that performs it**, with
the code, the title and the reason in the row — so the library's account of what
was removed outlives the thing that was removed. A refusal is audited too: an
attempt to delete a book with a history is exactly the kind of thing somebody
asks about later.

**Consequence.** A librarian's toolkit stays entirely reversible — edit,
archive, restore, suspend. `book.delete` guarded nothing before this change and
now guards the one irreversible action in the system.

**Held by test.** `tests/database/deletion.test.ts` — a librarian and a reader
are both refused server-side; the Super Admin may remove a copy with no history
and may not remove one that has been borrowed, asked for or donated.

---

## ADR-040 — A librarian sees the whole family, and decides nothing about them

**Status.** Accepted, Version 1.

**Context.** ADR-037 moved `registration.review` to the Super Admin. That
settled who is *authorised* to approve a child's registration and left the
screen unchanged: the librarian still saw an Approve button, pressed it, and got
a refusal. A control that exists in order to fail is worse than no control — it
teaches the person using it that the software is unreliable, and it is the last
thing anybody wants to discover with a family standing at the desk.

The opposite mistake was equally available: hide the registration queue from
librarians altogether. That would be wrong for a different reason. The librarian
is the one who will meet the child, recognise the family, and know that this is
the second application from flat P-15.

**Decision.** Separate *seeing* from *deciding*, all the way through the screen.

- `/desk/registrations` renders the **whole submission** for anybody holding
  `registration.view`: the child's name, age, flat and picture; the guardian's
  name, phone and email; when it arrived; every consent, one line at a time,
  with photo consent shown only when a photograph was actually uploaded; and how
  the guardian was verified, by which method and by whom.
- The **decision** is behind `registration.review`. A librarian sees no Approve
  button and no Reject button, and reads instead: *"Waiting for Super Admin
  approval."*
- The librarian keeps `guardian.verify`, because confirming a guardian at the
  desk is their job and is not a decision about membership.

**Consequence.** The two failure modes swap places: an unauthorised approval is
now impossible to attempt rather than merely refused, and the information a
librarian needs in order to be useful is not rationed to protect an authority
they never had.

The reader detail page draws the same line from the other side. Contact details
follow `member.view_contact`; the *evidence behind the joining decision* —
consent records and guardian verification — follows `registration.review`, so
the person who made the decision can see what it was made on and the person
running the library day to day sees the card, the flat and the phone number.

**Held by test.** `tests/database/people-management.test.ts` — a librarian reads
the whole submission and is refused both approve and reject server-side; a
reader cannot see the queue at all; the Super Admin's reader detail carries the
consent and verification blocks and the librarian's carries nulls.
`tests/unit/people-management-ui.test.ts` holds the screen to it.

---

## ADR-041 — A flat number has a shape; a name does not

**Status.** Accepted, Version 1.

**Context.** The registration form accepted any twenty characters as a flat
number. That string is rendered on the registration queue, the reader list and
the reader detail page — it is one of the few free-text values a stranger can
put in front of library staff — and "flat number" is not free text in a building
that assigns them.

**Decision.** One narrow, isomorphic rule in `src/lib/apartment.ts`: alphanumeric
groups joined by single hyphens, trimmed, at most twenty characters. `P-15`,
`A-102`, `B12` and `Tower-A-15` are accepted; `P@15`, `P/15`, `<P-15>` and blank
are refused, all with the same message — *"Enter a valid flat number, for example
P-15."* — because a family should not have to work out which character offended.

Enforced in the **service**, not only in the form's schema. The action is one
caller; a seed, a script or a future import is another, and the boundary that
must refuse is the one they all pass through. The form's `pattern` attribute is
a courtesy that catches a typo before a page reload.

**Deliberately not applied to names.** A child called O'Brien or Anne-Marie must
be able to join a library. A format rule that is right for a door number is
wrong for a person, and the temptation to reuse it is exactly how that goes
wrong.

**Held by test.** `tests/unit/apartment.test.ts` for the shape, including a
value whose second line is a script tag; `tests/database/people-management.test.ts`
calls the service directly, bypassing the form, and is refused.

---

## ADR-042 — An account may be erased only if nobody ever lived in it

**Status.** Accepted, Version 1.

**Context.** ADR-039 established deletion for books. The same real problem
exists for people: a family registered twice, or an invitation sent to a
mistyped address. Neither is a person the library knows; both leave a row that
misrepresents the membership.

**Decision.** A permission of its own — `user.delete`, SUPER_ADMIN only — and
the same rule ADR-039 drew for books, drawn around history rather than status.

A **reader** is refused if they have borrowed a book, asked for one, had
anything recorded about a loan, given a book, appear as an actor in the audit
log, have a photograph held, or have ever signed in. An **invited or working
librarian** is refused if they appear in the audit log, have worked the desk,
answered a child, confirmed a guardian, recorded a donation or a consent,
reviewed a registration, uploaded a picture, or have ever signed in. The last
active Super Admin is refused outright, and nobody may delete themselves.

Everything else is archived, and the refusal says so, in one sentence and always
the same one: *"This account has library history and cannot be permanently
deleted. Deactivate/archive it instead."* Which of the checks caught it is in
the audit row, not on the screen.

**What survives a reader's deletion.** The registration request — it is the
family's application and the home of their consent records — with
`created_member_user_id` cleared so it does not point at a row that is gone.
Guardian verifications are *detached* from the member and left attached to the
registration, because the foreign key would otherwise cascade and delete the
library's evidence that a guardian was ever checked; a verification that could
not survive the detach is itself a refusal. The guardian survives: only the join
row goes.

**The audit row is written inside the transaction that performs the delete**,
carrying the name, the card code or email, the role and the reason — afterwards
it is the only record the library has that the account existed.

**Consequence.** In practice almost nothing is deletable, which is the intended
answer. The two accidents this exists for — the duplicate card and the mistyped
invitation — are both cases where the account has no history by definition.

**Held by test.** `tests/database/people-management.test.ts` — readers and
librarians are refused server-side; an unused account goes and its family's
application stays; a reader who has merely *asked* for a book cannot be deleted;
the last Super Admin is protected; both the deletion and the refusal are audited.

---

## ADR-043 — A copied activation link is a stronger act than an emailed one

**Status.** Accepted.

**Context.** The library's mail provider is not configured, so every invitation
fails. An approved reader's account exists and nobody can get into it, and the
same was true for a new librarian until the staff fallback was built. The
obvious move is to give the reader screen the same "Copy activation link"
button, gated on the permission the reader screen already uses for the
neighbouring "Send link again" — `member.reset_password`, which a librarian
holds.

That would be wrong, and the reason is worth writing down.

**Decision.** The two acts are not the same act.

*Sending* a link puts it in the guardian's inbox. Whoever pressed the button
never sees it, and the family learns that somebody asked for one. That is why
`member.reset_password` is enough for reissuing, and why a librarian may hold
it: the worst they can do is cause the family to be written to.

*Copying* a link puts a live credential in the hand of the person who pressed
the button. Whoever holds it can set the child's password and walk into the
account, and nobody outside the room ever hears about it. So the reader
fallback asks for **`registration.review`** — the Super-Admin-only permission
that decides whether a child joins the library at all. The person who admits a
reader is the person who may hand them the way in. The staff fallback keeps
`user.manage_staff` for the same reason at one remove: creating the librarian
and letting them in are the same authority.

**What is deliberately shared, and what is not.** One component renders the
panel on both screens, so the words an administrator reads about a stalled
activation do not depend on which list they opened. The *permission* is not
shared — each service asks for its own, and hiding the button is a courtesy on
top of a refusal, never instead of one.

**Nothing new was invented.** The same `mintToken`, the same 7-day life, the
same single use, the same hash-only storage, the same revocation — issuing a
link retires any live one, including one the mailer had already sent, so two
live doors into a child's account is not a state that can exist. No new token
type, no new table, no second activation page, and no password field anywhere:
the person whose account it is still chooses their own.

**Where the raw token lives.** In the return value of one server action, and
nowhere else. Not stored, not logged, not revalidated back into a page, and not
in the audit row — that row records that a link was issued, by whom, for whom,
and when it expires. A lost link is replaced by issuing another; there is
nowhere to go and look one up. Nothing on either screen holds a token until an
administrator presses the button, so opening the reader list does not put
credentials on anybody's screen.

**A manual link records no delivery.** `email_event` is what the desk reads to
tell "waiting for the family" from "nobody was ever written to". A link taken
out by hand was not sent, so it writes nothing there — an administrator reading
the mail log must not find a message that never existed.

**Held by test.** `tests/database/member-activation-link.test.ts` — a librarian,
a reader, a signed-out caller, an already-activated account, a suspended one, a
staff id and another library's reader are all refused; the link activates,
works once, expires, and retires both its predecessor and the emailed one; the
raw value appears in no audit row, no stored token, and nothing either screen is
given. `tests/unit/activation-fallback-ui.test.ts` holds the wiring and the
permission each screen asks for.

## ADR-044 — The code runs next to the database, not next to the reader

Until this decision the deployment was spread over three continents by nobody's
choice. Vercel's default function region is `iad1` (Washington, D.C.); the Neon
database was created in `ap-southeast-1` (Singapore); the readers are in India.
A request therefore entered the Mumbai edge, crossed the Pacific to Virginia to
run the page, crossed back to Singapore for every query, and returned the same
way. `x-vercel-id: bom1::iad1::…` said so on every response.

Measured on production before the change: a static file from the Mumbai edge
answered in **0.10s**; `/api/health`, which is one `SELECT 1` and nothing else,
answered in **0.55s**; the public pages sat between **1.0s and 1.4s**. The
cleanest reading came from two redirects that do the same amount of thinking:
`/desk`, decided by middleware at the Mumbai edge, returned its 307 in
**0.12s**, while `/my-books`, decided inside a function, took **1.02s**. Nine
times the cost for the same answer, and none of it was the application's doing.

**Functions now run in `sin1` (Singapore), beside the database.** Both
`vercel.json` and the project's default region say so; they must not disagree.

The alternative was `bom1` (Mumbai), which is nearer the readers. It is the
wrong choice here. A page renders by asking the database several questions in
turn, and each one would pay the Mumbai–Singapore crossing; the reader pays the
crossing to the function **once**. Put the hop where it happens once, not where
it happens per query.

Moving the *database* to India instead would be the better answer if Neon
offered it, and would remove the last hop entirely. It does not, on this plan,
and it would mean migrating a live database that already holds a real child's
record. Not for a latency win that co-location already collects.

**What this does not fix, measured.** The database sleeps. Neon's free plan
suspends an idle compute after five minutes and the timeout cannot be raised, so
the first request after a quiet spell waits for it to wake. Measured after a
genuine idle window with no other traffic — the first attempt at this was void,
because the benchmark itself kept the compute awake and the gap was 90 seconds
rather than five minutes:

| | cold | warm |
|---|---|---|
| `/api/health`, 7 min idle | **1.32s** | 0.20–0.22s |
| `/`, 8 min idle | **0.39s** | 0.22–0.26s |

The wake cost is real but erratic — 1.1s once, 0.17s the next — so a single
reading would have misled. **The worst cold response now is about the speed of
an ordinary response before this change**, and every other request is a fifth of
what it was. Removing the last second would mean a paid Neon plan or an always-on
pinger; a pinger at 0.25 CU consumes roughly 182 of the 191.9 free compute-hours
in a month, leaving no headroom, and an overrun suspends the database for the
rest of the month. At this library's traffic that is poor value, and it is a
spending decision in any case. Recorded, not taken.

The blob store was checked at the same time and is already in `bom1`. It is not
on the page-rendering path — the library's mark is a static file, not stored
media — so its distance from `sin1` costs a reader nothing on a normal page.

## ADR-045 — An export is the same list in a different container

Every desk listing can now be taken away as a spreadsheet or a PDF: books,
readers, staff, books out, books asked for, asks to keep, new members and the
audit log. Rows are ticked individually or all at once, and the file is the
rows that were ticked.

**The danger is not the file. It is the second route.** An export feature is a
new way to read every table the library has, and the easy way to build one is a
`reports` module with its own queries. That module then has its own idea of who
may see guardian phone numbers, and the day the rule changes, one of the two
copies is updated. So there is no second query anywhere in this feature: each
report is loaded by calling the *same service the screen calls*.
`listBooksForStaff` demands the catalogue-management permissions;
`listMembers` demands `member.view` and nulls out guardian contact details
itself when the viewer lacks `member.view_contact`; `listAuditEvents` demands
`audit.view`. The registry chooses which of those to call and nothing else. A
librarian can therefore export six lists and not the audit log — not because
the export code says so, but because the audit service does.

**`report.view` stopped being dormant.** It was seeded in Phase 0, described
itself as "not yet implemented", and sat on the dormant list whose comment says
to take a key off it in the same change that gives it meaning. This is that
change. It is the authority to export *and only that*: it widens nothing,
because everything it can reach is still guarded by the permission it was
already guarded by. Both Librarian and Super Admin hold it, which is the whole
point — a librarian who has just catalogued forty books should be able to take
the list home without asking the owner of the library for it.

**Two permissions, checked in two places, deliberately.** `report.view` in
`exportReport`, and the screen's own permission inside the loader. Neither is
restated in terms of the other, and neither is sufficient alone.

**Written by hand rather than depended upon.** The spreadsheet writer builds
the ZIP and the SpreadsheetML itself. The alternative was a hundred packages
and a transitive advisory added to a system holding children's names, to
produce one sheet of one table — the subset of the format that needs is small
enough to own. The PDF does use `pdf-lib`, because a PDF cross-reference table
is not a weekend's work and the library is dependency-free and does no file
system access.

**Excel is the lossless one, and the PDF says so.** The fourteen standard PDF
fonts are encoded in WinAnsi, which has no room for a name written in Assamese
or Devanagari, and `drawText` throws rather than guessing. Embedding a Unicode
font with the shaping those scripts need would add a megabyte to every
download. So the PDF filters what it cannot draw and **prints a line saying it
did**, naming the Excel export as the one with the exact text. Silently
replacing a child's name with question marks and handing the file over was the
one option that was not acceptable.

**Every export is audited; the audit says nothing about who was on the list.**
A screen stops showing a child's details when the person closes it. A
spreadsheet keeps working after they stop being a librarian, so the fact that
one was taken is recorded: which report, which format, how many rows, whether a
selection was made, by whom. Not which rows — an audit trail that names the
children is a second copy of the thing it exists to keep track of. The row is
written after the file renders and before the bytes are returned, so a failed
render is not logged as a disclosure and a successful one cannot escape being
logged.

**A donor's wish travels with their name.** The books export carries a "Credit"
column recording what the donor agreed to, including "asked to stay anonymous".
On a screen the name is read by the person who opened the page; a spreadsheet
gets forwarded, and somebody three messages away should not have to guess. There
are still no totals, no rankings and no leaderboard, here or anywhere.

**The route is a route, not an action, and pays for it.** A download needs
`Content-Disposition`, which a server action cannot set. That forfeits the
origin check actions get for free, so the handler makes its own: a cross-origin
POST is refused. The risk is not a stolen spreadsheet — the browser would not
let the attacker read the reply — it is a page that can make a librarian's
browser emit "a list of children was exported" into the audit log, which would
make the log lie.

**The audit log exports one page at a time.** It is the only report that does
not offer its whole filtered set. `listAuditEvents` pages in SQL and has no
"everything" mode, and giving it one would mean an unbounded query against the
table that exists to be the record of last resort. Narrowing by date is how a
wider slice is taken.

**Held by test.** `tests/database/report-export.test.ts` — a librarian, a
reader, a signed-out caller and a role stripped of `report.view` are each
refused what they should be; the staff list and the audit log are refused to a
librarian; another library's rows appear in no export and cannot be requested by
id; the contact columns disappear entirely rather than emptying; no internal id,
storage key or photograph reaches a cell; and the audit row carries the shape of
what left without carrying its contents.
`tests/unit/report-export-format.test.ts` unzips the spreadsheet and reads the
XML, because "it produced four kilobytes" would have passed every version of
this code that Excel refused to open.
`tests/unit/report-export-wiring.test.ts` holds the eight screens, the
permission gate, and the rule that the registry never touches the database.

## ADR-046 — The thank-you page becomes a register, and the donor still holds the pen

**Status:** accepted · **Date:** 2026-08-21

The donor page was built to count nothing. One thank-you per family, in the
words that family chose, alphabetically, and no name, no flat and no number
beyond that. The reasoning is still written in the schema: gratitude, not
competition, and a family who cannot afford to give must be able to open the
page without being shown where they rank.

The owner asked for the other thing: the register the community can actually
read. Who gave, which flat, how many books, and a page for each family showing
the books themselves — open to visitors who have not signed in, so that
somebody deciding whether to carry a box of outgrown books downstairs can read
it first. That is the decision, and it is theirs to make.

What follows is what changed, and what was held.

**The page left the catalogue's gate, and this is the only page that has.** The
shelf sits behind `catalogue_visibility` because the owner put it there. The
thank-you page is now in front of it, served by its own service that never
calls `requireCatalogueAccess`. A front door you have to unlock before you can
read the thank-you note on it is not a front door. `tests/database/
donor-register.test.ts` reads every one of its assertions with no session at
all, so a `requireActor` added anywhere in that path fails the suite.

**The count is written with its unit, and the ordering is what stops it.** With
a number on the page, alphabetical order is the only thing between a register
and a league table, so it is the service that sorts and the type carries no
other key to sort by. The cell says "3 books", never a bare "3", and it is
left-aligned: a bare number right-aligned down a column is a chart with the
bars taken off, and the eye reads it as a score. There is no total anywhere.

**`displayConsent` was not the owner's to override, and was not overridden.**
NAMED prints the name and the flat. APARTMENT_ONLY prints the flat, and the
name never leaves the service — it is not passed to the page and hidden there,
so no template, export or serialisation can put it back. ANONYMOUS is not a row
at all: no name, no flat, no id, no page, and a single closing line counting
*families* rather than books, because "4" would say more about one household
than the page is allowed to. The choice belongs to the gift and not to the
household, so a family who gave one book named and one anonymously appears once
and is counted once, which is what they asked for on each occasion.

**A family is identified by a hash, not by a slug.** The link is
`sha256(libraryId | consent | name | flat)`, first sixteen hex characters. The
page prints a name because the family agreed to that; the address bar was never
part of the agreement, and a name and flat number in a URL end up in server
logs, in `Referer` headers, and in the history of a shared family laptop.
Nothing stores the id — it is rebuilt from the same grouping on every request —
so it cannot drift out of step with the register, and a family who later asks
to be made anonymous silently breaks the link they were given, which is the
correct behaviour rather than an oversight.

**A family's page is a shelf, not a catalogue.** It prints a cover, a title, an
author and the month the book arrived — and none of the catalogue's own
furniture: no copy code, no shelf, no reading age, no condition, no borrower.
Those describe where a book is now; this page is about where it came from. A
title becomes a link into the catalogue only for a visitor who could already
open it.

The jackets needed one amendment to ADR-021, and it is the narrowest one that
works: a signed-out request may read a cover **whose title carries a credited
donation**. The title and author are already printed on that family's page, so
the jacket states no new fact about the collection — but it is the difference
between a list and a shelf, and the shelf is what makes the next neighbour want
to add to it. A bought book's cover stays refused. An anonymous family's books
stay refused with it, because that family has no page and their books are on
nobody's.

**A flat-only family is called by their flat.** Two rows both reading "a family
in this building" are two rows a reader cannot tell apart, and they sorted by a
flat number nobody could see, so the list looked out of order. The label is
built in the service and is the sort key, so the order on screen is the order of
the words on screen.

**The donation address comes from `library_settings`, like every other number
on a reader-facing page.** An address typed into the source is one library's
mailbox hard-coded into a platform built for more than one, and it keeps being
printed for a year after somebody stops reading it.

**No certificate.** The first build opened both pages with the bookplate from
inside a donated book, framed, with the family's name written on the line. It
was the better drawing and the worse page: a framed plate at the top of a
thank-you reads as an award the library gave itself, and the owner said so. The
same words set as a heading and a line of display type read as the library
saying thank you, which is the only thing either page is for.

**The year is a column, because flats are rented.** The same flat number five
years apart is usually a different household. Without a year, two families who
happen to share an address read as one entry that grew; with it they are
visibly two neighbours. The year is taken from the library's own calendar, not
the server's, so a gift recorded at 11pm belongs to the day it was given.

**Publishing the name is the default, and the opt-out is one tick box.** The
intake form asks the librarian one question — "Do not publish this name" —
unticked. Asking every family to opt in would leave the thank-you page empty,
so the wording at the desk has to say that the name goes on a public page
unless somebody says otherwise. Two rules keep it honest: the name is still
stored, so the librarian always knows who gave the book; and **unticked does not
mean "reset to the library default"** — it keeps whatever non-anonymous choice
is already recorded, so a librarian opening the form to fix a spelling cannot
republish a name a family asked to keep off. Unticking an anonymous donation is
the one way a name comes back, which is the deliberate act it should be.

**What this does not settle.** These families agreed to be credited when the
page was behind the front door. It is now in front of it. The site is
`noindex, nofollow` at the root layout so no search engine holds a copy, but a
neighbour who agreed to be thanked inside the library has not necessarily agreed
to be thanked outside it, and the wording shown at intake should say which it is
before the register grows.

**Held by test.** `tests/database/donor-register.test.ts` — signed-out reads,
the count and the alphabetical ordering, one family written two ways, an
archived book still counted, and every branch of the consent field including the
derived id of an anonymous family being refused.
`tests/unit/public-pages.test.ts` holds the page: no redirect and no sign-in
door, no `sort`, no `reduce`, no bare count, the raw donor columns untouched,
the address read from settings, and the catalogue gate respected on the family
page.

---

## ADR-047 — The mail transport is an HTTP call, and the deployment says out loud whether it works

**Date:** 2026-08-21 · **Status:** Accepted

For its whole life this deployment had no email variable set at all. That is not
"email off": `EMAIL_PROVIDER` defaults to `console`, and `console` in production
is the refusing transport, so **every message the library ever tried to send was
recorded FAILED and no family was ever written to** — nine attempts, zero sent.
A librarian pressing "Send link again" saw it fail and had no way to learn why,
and the only fallback that worked was the copied activation link of ADR-043.

Three decisions came out of fixing it.

**The refusal stays.** It would have been easy to read "email is broken" as an
argument for letting production fall back to the capture transport. That is the
worst option on the table: capture returns `ok`, writes SENT to the delivery log,
and drops the message on an ephemeral filesystem nobody reads — so a family
waits for a link that was never going anywhere and the log agrees it arrived. A
deployment that cannot send must say it cannot send. What was missing was never
the refusal; it was any surface that showed it.

**The transport is HTTP, not a socket.** `EMAIL_PROVIDER=brevo` posts to a
transactional API. The reason is the runtime rather than the vendor: every send
here happens inside a serverless function, and an HTTP request either returns or
does not, while an SMTP send has to open a connection, negotiate TLS,
authenticate and close cleanly before the function is allowed to finish — on a
platform that reserves the right to kill it mid-flight. It also keeps the
recipient's address out of an SMTP command stream, which is the surface
nodemailer has published six advisories against. `smtp` and `resend` remain,
tested, as escape hatches; nodemailer went to v9 in the same change, which clears
all four of the high-severity advisories that were open against it.

One bug was found on the way and is worth recording, because it fails in the
worst possible manner: `SMTP_SECURE` defaulted to **true**, so anyone
configuring the documented port 587 got implicit TLS against a STARTTLS port.
That does not produce an error saying so — the client waits for a TLS hello the
port will never send, and the operator sees a timeout. It is now tri-state, and
unset means "derive it from the port".

**A library may prove its own mail works, without spending a child's token.**
`/admin/settings` now names the transport in force, the last message that
actually left, and the count of recent failures, and offers one test send. The
recipient is deliberately **not a parameter** anywhere in the chain — not on the
form, not on the action, not on the service — it is read off the signed-in
administrator's own account, so no request can point a test at a guardian or a
child. It needs `settings.edit`, checked in the service rather than by hiding a
button, and it is capped at five per administrator per hour because a
misconfigured transport stays misconfigured and each attempt comes out of the
same daily allowance the families' activation links do.

The test message carries no link, no token and nothing about any member. On
failure it returns the provider's own error text, which is the entire point: a
librarian can do nothing with "could not send", and `sender_not_valid` tells
them somebody skipped verifying the From address.

**Consequences.** Turning email on is now four environment variables and a
redeploy, and whether it worked is a question the settings page answers rather
than something inferred from a family not replying. The copied activation link
of ADR-043 keeps its place: it is the stronger act for a person standing in
front of you, and it is what still works on the day the mail service is down.

`tests/unit/email-transport.test.ts` holds the transport: production refuses
without configuration, 465 is implicit TLS and 587 is not, the From address
splits both ways, and a rejected payload never carries the message body back
into an error string. `tests/database/settings.test.ts` holds the test send:
administrator's own address only, no link in the body, refused for a Librarian, a
reader and a signed-out caller, recorded on the delivery log either way, and
throttled.

---

## ADR-048 — A flat is an address, the doors are one list, and help is where people already are

**Date:** 2026-08-21 · **Status:** Accepted

Four changes from one week of watching a real building try to use this.

**A flat number was never an identity, and now the software says so.** The
question came in as "please allow multiple accounts against the same flat", and
the answer turned out to be that it already does: the only uniqueness rule is a
partial index on `(library_id, lower(child_name), lower(apartment))` limited to
`PENDING` and `UNDER_REVIEW`. Siblings differ by name. A tenant who leaves takes
nothing with them. Nothing needed changing in the schema.

What did need changing is that **nobody could tell**. A parent who believes the
library allows one card per flat is a parent who never registers their second
child, and no amount of correct behaviour reaches them. So the rule is now
stated on a page they read, and pinned by five database tests — because the
constraint is raw SQL three files from the service, and an edit that dropped
`child_name` from it would lock every second child in a 140-flat building out of
the library without failing a single other test in the suite.

**The joining form does not explain itself, so a page now does.** `/join` asks
six questions and goes quiet. What happens next, how long it takes, why an email
has not arrived, and whether a second child needs a second form were all left to
be guessed at, and guessing wrong looks from the outside like the library
ignoring you. The guide is written in the order a parent lives it, takes its ages
and its verification step from settings rather than repeating them, and names the
steps that are the library's turn — a page that hides the waiting makes a normal
delay look like a fault.

**Help is a WhatsApp message, because that is what is already open.** The only
route to a human was an email address answered whenever somebody next opened
that inbox. The link carries a prefilled message, so a parent who is embarrassed
to be stuck, or not confident writing in English, has nothing to compose. It says
in advance that a neighbour answers and may take a while, which is the honest
thing to put beside a volunteer's phone number and the difference between a wait
and a let-down.

The number is the library's own `contactPhone` setting, never a literal: it is
somebody's personal phone, it should not sit in a public repository, and it must
be changeable without a release. With no number set the block renders nothing at
all — an affordance that opens WhatsApp addressed to nobody is worse than no
affordance. The button uses this library's green rather than WhatsApp's, because
white on WhatsApp green measures under 2:1 and nothing here fails a contrast
check to match somebody else's palette; the recognisable part is the glyph.

**The doors are one list, rendered twice.** The masthead and the footer were two
hand-maintained lists, which is how the donors page came to be reachable from the
foot of the page and the home page but never from the top of it. They now read
the same `DESTINATIONS` array.

That also retires the four-door ceiling. Content pages used to compete for room
beside the library's name, and the fifth one pushed a 375px phone into a
horizontal scroll. The masthead's top row now holds only the two controls that
are about *you* — the way in and, for one person, the way to the desk — and the
places to read about live in a band below it that scrolls sideways rather than
wrapping. Wrapping would push content down by a whole row on exactly the phones
with the least room. Verified at 375px: `scrollWidth === clientWidth`, no
overflowing element.

`tests/database/registration.test.ts` holds the flat rule: two children in one
flat, four siblings on one parent's email getting four distinct cards and one
guardian row, a new tenant in a flat the last family used, the same child still
refused twice inside the queue, and the same name accepted in two flats.
`tests/unit/whatsapp.test.ts` holds the link. `tests/unit/public-pages.test.ts`
holds the guide, the help block and the single list of doors.

---

## ADR-049 — Everyone can find their own account, and nobody's password changes in silence

**Date:** 2026-08-21 · **Status:** Accepted

Most of what was asked for already existed: `/forgot` and `/reset/[token]` have
worked since Phase 1, `/login` has always linked to them, `/account` has always
listed roles and permissions, and `EmailService.sendPasswordChanged` already
fired on both routes into a new password. The request was still right, because
**none of it was reachable from where a person actually stands.**

**A librarian could not reach their own account.** Every desk screen renders the
staff shell, and the staff shell had no link to `/account` — so the only way
there was to type the URL. Their own name in the header is what they would click
looking for it, so their name is now the link.

**Somebody who had forgotten their password met a form demanding it.**
`/account/password` asks for the current one, which is the correct rule: it is
what stops a borrowed unlocked device becoming a stolen account. But the remedy
for not knowing it was to sign out and find the link on the login page, which is
a strange thing to ask of somebody already signed in. Both routes are now offered
together, on the account page and on the form itself.

**The page called a volunteer `SUPER_ADMIN`.** That is a database key being
shouted at a person. Roles are now shown by name and with the one-sentence
description that already existed on `RoleDefinition`, and `roleLabel` falls back
to the key rather than throwing — an unknown role is a reason to print something
plain, never a reason for somebody's own page to fail.

**A reader could not find out that recovery reaches their parent.** For a child
the reset link goes to their guardian, which is the whole reason the guardian
relationship exists — and a reader who does not know it waits for an email that
arrived in somebody else's inbox. The account page now names the address a link
would go to, and says plainly when it is a guardian's.

One behaviour did change. `recoveryEmailFor` returned **null** for a member with
no guardian row, and null means nothing is sent at all. A registered child always
has a guardian and never reaches that branch; the case is an import or a link
removed by hand, where the choice is between mailing the address on the account
and silently telling nobody — which is how a person ends up locked out of a
library with no way to find out why. The guardian is still preferred whenever
there is one, and a test pins that the fallback has not become a way around the
guardian.

`tests/database/activation-and-reset.test.ts` holds the notification: a note
after a reset link is used and after a self-service change, to the guardian for a
child and to their own address for staff, the fallback, and that the guardian
still wins when both exist. It also holds the summary service — session-scoped
with no id to tamper with, refused when signed out, and never returning a hash or
a token. `tests/unit/account-page.test.ts` holds the doors.

---

## ADR-050 — The masthead asks the session, and the desk is a place rather than one page on it

**Date:** 2026-08-21 · **Status:** Accepted

ADR-048 made the reader's destinations one list. It did not fix the two things
that made the masthead say different things to the same person on different
pages, and both were visible in production.

**The header was half prop, half session, and the halves disagreed.** Whether to
show "Sign in" or "My library" came from a `signedIn` prop that each page passed
in. Whether to show the way to the desk was read from `getActor()` inside the
header. Seven pages had never passed the prop — `/rules`, `/login`, `/forgot`,
`/join`, `/activate`, `/reset`, `/verify` — so on those a signed-in
administrator was shown **"Sign in" and a link to the library desk at the same
time**, with Books and My books hidden from somebody holding a valid session.

A flag that every page must remember is a flag some page will forget, and the
page that forgets is the one nobody looks at. The prop is gone. `PublicShell`
asks `getActor()` once and hands the answer to both ends of the page, and
`SiteHeader` takes branding and nothing else, so there is no longer anything to
omit. `getActor` is cached per request, so this costs nothing.

**The desk door asked the wrong question.** It was gated on
`user.manage_staff`, which only the Super Admin holds — so a Librarian who
opened their own account page arrived somewhere with **no route back to the
library they run**, and had to type a URL. The question is "do you work here",
not "do you administer the staff list".

`canReachDesk` answers the first one, from the same `DESK_DESTINATIONS` list the
staff shell renders: true when there is at least one desk screen this person can
actually open. The link now goes to `/desk` rather than `/admin/staff`, because
`/admin/staff` is a door a Librarian may not open and a link that answers "you
may not be here" is worse than none.

The desk list itself moved out of the staff shell into `src/lib/desk-nav.ts`, so
the two shells cannot disagree about who works at this library. Badges stay in
the shell, layered on by href, because they belong to the page that counted them.

**Consequences.** Adding a reader page cannot desynchronise the masthead, and
adding a desk screen cannot leave the reader-side link behind. Verified in a
browser for all three roles across six pages: a Super Admin, a Librarian and a
reader each see one identical masthead everywhere, the reader sees no desk door
at all, and `/desk` still refuses them.

`tests/unit/account-page.test.ts` walks **every** `page.tsx` under `src/app` and
fails if any of them passes `signedIn` to `PublicShell` — the specific mistake
that caused this, made impossible to repeat rather than merely corrected.

---

## ADR-051 — The library asks for a year of birth, not a date

**Date:** 2026-08-21 · **Status:** Accepted

The joining form asked a parent to type their child's full date of birth into a
public form. It was used for exactly one thing: deciding whether the child is
roughly the right age to be a member.

A date of birth is not that. It is one of the three or four facts that identify
a person for life — the field asked for by every bank, every school, every
government form and every person attempting to impersonate somebody. It was the
most sensitive thing this software held about a child, it was collected on a
page anyone in the building could open, and **the year answers the question just
as well**.

So the library stops asking. `member_profile.date_of_birth` and
`registration_request.child_dob` are gone, replaced by an integer year.

**The migration is deliberately destructive.** It copies the year out and then
drops the date column, so the birthdays already collected stop existing rather
than sitting unused in a table — keeping data you have decided you do not need
is the position this ADR exists to reject. It cannot be undone, and that is the
point.

**What it costs, and how that is handled honestly.** An exact age is no longer
knowable: a child born in 2016 is, on some day in 2026, either 9 or 10, and
which one depends on a birthday the library has chosen not to know.
`src/lib/birth-year.ts` reasons about **both** possibilities rather than picking
one and pretending:

  * eligibility accepts a year when **either** age fits the library's range.
    A child born in 2011 with a range ending at 14 is 14 until their birthday
    and 15 after it, and refusing them in January because of a birthday in
    November would turn a child away on the strength of a fact the library
    deliberately did not collect. The librarian meets the family anyway and a
    person approves every registration; this check exists to catch an obviously
    wrong year, not to be the gate.
  * every screen says **"turns 9 in 2026"**, never "9 years old". The second is
    a claim the library cannot make, and a librarian seeing a precise age would
    reasonably assume somebody had recorded a birthday.
  * the exports say "Year of birth" and carry a year.

**The form offers a dropdown**, built on the server from the library's own
`ageMin`/`ageMax` and its own timezone. Not a typed year: it cannot be
mistyped, it shows a parent at a glance which years the library accepts, and it
never asks anybody to fight a date format on a phone. Not computed in the
browser either — a browser clock can be wrong or in another country, and the
years offered must match the year the server checks against.

**Consequences.** Guardian verification, consent and the activation flow are
untouched; this changes what is asked, not who decides. A future feature wanting
a birthday — a birthday list, an age-banded shelf — does not get one, and should
be built from the year or not at all.

`tests/unit/birth-year.test.ts` holds the arithmetic, including both edges of
the range and that the dropdown can never offer a year the server will reject.
The database suites carry the year end to end: submitted on a form, checked
again at approval, and written to the member's card.

## ADR-052 — Shelf labels are a grid on plain paper, not a table and not a die-cut sheet

A book arrives, it is entered, it is given a code — and then somebody has to
write that code on the book before it can go on a shelf. That last step was
being done by hand. This is the feature that stops it: a Super Admin picks a
date range, usually the week just gone, and gets a PDF of stickers with the
book number set large and the title under it.

**It is not a report, and it does not go through the report writer.** Every
export in `src/server/reports/` is a table with columns, and a label sheet is a
grid of small cards — two lines, centred, one per copy. Bending `ReportColumn`
into that shape would have produced a column model that describes neither
thing well. So `printBookLabels` is its own service and `/api/labels` is its
own route, and what they reuse is the part worth reusing: the permission rule,
the origin check, the audit discipline, and `winAnsi`, which was lifted out of
the table writer into `src/server/reports/winansi.ts` so both share one
encoding table rather than two that drift.

**Authorization is the same two-lock rule as the exports.** `report.view`
decides whether somebody may take a printable thing out of the building;
`listBooksForStaff` — the same call the books screen makes — decides whether
they may see these books at all. Neither is restated inside the label code and
neither is sufficient alone. A label sheet is a catalogue extract in a
different shape, and it must never become the way somebody prints a list they
were not allowed to open.

**The sheets are for ordinary A4 and scissors, and that is a decision rather
than a shortcut.** Pre-cut label stock was the obvious target and was rejected:
every brand places its die cuts a millimetre or two differently, and a
millimetre of error at the top of a page is most of a centimetre by the bottom.
A generator that guesses at that geometry does not produce slightly imperfect
labels — it produces a wasted sheet of stock, with no way to tell in advance
which brand it will be wrong for. A printed grid with hairline cut guides is
honest about what it is, and when it goes wrong it costs a sheet of paper. The
screen says so in as many words.

**Three sizes, with type chosen per size rather than scaled.** Scaling the
type with the box is how the smallest preset ends up with a book code nobody
can read from a crouch, which is the entire job of the label. So each preset
names its own `codeSize` and `titleSize`, and a test asserts the code stays
larger than the title at every size and that two lines of title still fit.

**The block is centred in the label.** The first version hung it from the top,
which looked fine on a full sheet and wrong on a cut-out sticker — a one-line
title sat in the top third with a blank inch beneath it. A label is looked at
on its own, so it is composed as its own small page.

**A date is a day in the library's timezone.** `CatalogueQuery` gained
`addedFrom`/`addedTo` as instants, and the route resolves the two typed dates
against `settings.timezone` before they get there. `to` becomes the last
instant of its day, so choosing one date twice prints that day rather than
nothing. This is the only part that cannot be tested without PostgreSQL, and
`tests/database/book-labels.test.ts` pins both edges of the week.

**Titles Helvetica cannot draw.** The fourteen built-in PDF faces are WinAnsi,
so a title in Kannada or Devanagari cannot be printed without embedding a font
— roughly a megabyte on every download. It is not embedded. Instead the code,
which is always Latin, still prints, the surviving characters of the title
print, and the sheet footer says plainly that some characters could not be
shown. A blank half-label is worse than a marked one, and a book with a code on
it can still be found.

**Nothing personal is on a label** — a code and a title, no donor, no reader,
no flat. That is what makes this the one export that can be left lying on the
desk. The audit log records that a sheet was printed and how many labels were
on it; it does not record the codes or the titles, because a log that did would
be a second copy of the catalogue. Counting is not logged at all: a screen that
wrote an audit entry every time somebody adjusted a date would drown the log it
was trying to keep useful.

## ADR-053 — Reports about a period, and the one ordering a children's library must not have

The eight exports from ADR-045 all answer the same shape of question: give me
what this screen is showing. Three new ones answer a different shape — what did
the library do between these two dates — and they are different enough in the
code to be worth naming.

They take `from`/`to` rather than a screen's filter. They have no per-row tick
box, because nobody picks eleven readers out of a summary. And they live
together on `/desk/reports`, where the period is chosen once and every report on
the page honours it. `PERIOD_REPORT_KEYS` marks them, and the wiring test holds
the two kinds to their two different rules so that neither can be added and
quietly wired to nothing.

**Books are ranked. Children are not.** This is the decision in this ADR that
matters, and it is one word of SQL wide.

"How much is each reader reading" is a question a librarian genuinely needs
answered — who has four books out, who has not been in since March, who is
sitting on something overdue. So the report exists and carries every count.
It is ordered `lower(display_name)`. Ordering it by books borrowed would turn a
children's library into a league table, and a spreadsheet is a thing that gets
forwarded: a child who reads slowly should not arrive at somebody's inbox at the
bottom of a ranked list. The counts are all there for anyone who needs them; the
*order* is not an opinion about who is winning.

The book report is sorted most-borrowed-first, deliberately. "Which titles need
another copy" is a question about stock and its answer is a list in order. A
book is not a child. Two functions rather than one parameterised by a sort key,
so the difference is structural rather than a default somebody can pass past.

**A period means "issued in it".** A loan belongs to the window its `issued_at`
falls in, and its return state is reported as it stands today. That is what a
person means by "how many books went out in August" and it is the only reading
that does not need a paragraph. The consequence is that some figures describe
*now* rather than the period — a book borrowed in August and still missing in
December is still out today, it was not "still out in August" — so every such
column names its tense and the screen says so under the totals.

**Authorization is layered, not restated.** `report.view` for the page and the
export; the circulation desk permissions to read any of it; `member.view` on top
for the reader report specifically, because that is the one that puts a child's
name in a file. A role that could somehow reach the screen without `member.view`
still cannot read a name off it. The service is separate from
`circulation-service.ts` and holds no write: a reporting query must never be one
refactor away from moving a book.

**A defect the reports surfaced.** Building these turned up a real bug in the
shared PDF writer, present since ADR-045 and affecting every export. Column
widths were measured from the mixed-case header while `startPage` draws it
uppercased — and uppercase Helvetica runs about a sixth wider — so columns were
sized too narrow for their own headings. Worse, the fill algorithm had no notion
of a heading at all: it shared the page out like water, so a column of
one-character counts under a long heading was handed a narrow share and
ellipsised. That is how reports came to carry headings like "TIMES KEPT L…",
and how one report ended up with two different columns that both read "DAYS…".

The rule now is that **every column keeps room for its own heading**, measured
in the case it is drawn in, and the squeeze is shared across whatever each
column wanted above that minimum. A truncated title still names a recognisable
book; a truncated heading turns a column of numbers into a guess. When even the
headings alone overflow — twenty columns on A4 — everything scales down together
rather than throwing, which is the honest signal that a report has been given
more columns than the paper holds. `__columnWidthsForTest` exists because widths
cannot be read back out of a compressed content stream, and asserting that a
rendered PDF "looks right" is what let those headings survive as long as they did.

## ADR-054 — How long is left, in a colour and a word

Every screen that shows a due date now leads with how long is left rather than
with the date itself, set large, bold and in one of three colours: green from a
fortnight down to four days, amber from three to one, red on the day and after.
`src/lib/due-countdown.ts` decides the band once and the child's shelf, the
desk's list, the renewals queue and both loan exports all read it, so they
cannot drift about whether a book is nearly late.

**Colour never carries the meaning alone, and that constraint shaped the whole
feature.** Green and red are precisely the pair a red-green colour-blind reader
cannot separate, and roughly one boy in twelve is — in a children's library that
is not a rounding error, it is a child a week. So the numeral is never alone:
"9" is always "9 days left", and `dueCountdown` returns the word as a required
part of its result rather than as something a caller may choose to render. Strip
every colour from the components and they still read correctly; that is the test
the design was built to pass, and `tests/unit/due-countdown.test.ts` asserts the
markup at the source so nobody can later delete the word and leave a bare
coloured number.

**The overdue count is a change of position and is worth naming as one.**
`readerLoanBadge` deliberately refused to show a child a number of days —
"Not 'LATE', not a red exclamation, not a number of days. The book is ready to
come home; that is the whole message." The library's owner asked for the count,
and it is now shown. The compromise kept is that the *wording* stays warm: the
badge still says "Ready to come home", the sentence under it still says "Please
return it when you can", and the panel says "3 days over" rather than anything
with an adjective in it. Red marks the end of an interval, not the start of a
punishment — there are no fines here and there never will be.

**Overdue days count upward, not downward.** The numeral is what somebody reads
across a room, and "−3 days left" is a riddle where "3 days over" is a fact. The
sign lives in the word.

**A returned book has no countdown.** `loanCountdown` returns null for anything
that is not ACTIVE, because a finished loan has a story rather than a deadline
and a number there would be counting against a date nobody is waiting for.

**In the exports the colour becomes prose.** A spreadsheet has no red and a
printout read down a phone line has none either, so the reports carry a single
"Time left" column holding "9 days left", "3 days over" or "4 days late" as
words. It began as two columns — time left and late by — which said the same
thing on every active loan, disagreed about returned ones, and pushed the sheet
to twelve columns.

**Two defects in the shared PDF writer surfaced and were fixed.** The first was
a heading measured in mixed case and drawn in upper case, covered in ADR-053.
The second appeared as soon as the twelfth column arrived: the surplus width was
shared in straight proportion to what each column wanted, so a title column
asking for four hundred points took almost all of it and left the date columns
ten points short — printing "19 Aug 2…", a date that has lost its year. The
surplus is now shared by the **square root** of each column's appetite, and any
column that reaches its natural width hands the excess back to be re-shared.
Wordy columns still get most of the room; fixed-width neighbours keep their
values whole. The asymmetry is deliberate: a clipped title is still a
recognisable book, where a clipped date or book code is no longer information.

## ADR-055 — A board of five readers, and the two questions it had to ask first

The library wanted something on the reader's own screen to encourage reading:
the top five readers of last month, with names and faces. What shipped is five
readers of last month, with names and faces, and **no ranking of any kind** —
and the difference is the whole ADR.

**A constellation, not a podium.** The card is a figure of five points, and the
point of a constellation is that it has no first star: the shape exists because
all of them are shining at once. So there is no numeral on the card, no count of
books, and no ordering the browser could read a placing from. The five are
chosen by how much they read and then re-sorted by name inside the same SQL
statement; the tally never leaves that query. ADR-053 had already refused to
rank children in the reports, and a leaderboard on a child's own home screen is
that same decision asked much more loudly. The answer is the same.

**The empty socket is the feature.** Five sockets always. Ones nobody filled are
drawn at identical size in dashed outline and say "It could be you". Before the
library's first full month every socket is empty and the card is pure
invitation, which is exactly right for that moment and required no special
"coming soon" state. A month with three readers shows three faces and two
invitations, and the gap reads as welcome rather than as absence — which is the
hardest thing on the card to get right and the reason the empty socket is drawn
with the same care as a filled one.

**Appearing is disclosed in the account consent, and a family may opt out.**
*(Amended — this ADR originally required a separate opt-in consent, which the
library's owner reversed. The original reasoning and why the amendment is
defensible are both kept below, because a reversed decision that leaves no
trace is how the same argument gets had twice.)*

`READERS_BOARD` remains a `ConsentType`, but it is no longer a question on the
joining form. Instead the account consent — which every guardian gives — says
plainly that the library may show a child's first name and their picture or
avatar to other members, why (to encourage reading), where it stops (inside the
library's own software, to signed-in members and staff, never outside, never
commercial), and that a family may ask for their child to be left off at any
time without it affecting membership. A `READERS_BOARD` record now means the
opposite of what it used to: **its presence, with status `WITHDRAWN`, removes a
child.** Its absence — every child's ordinary state — includes them.

That polarity is the whole safety property of the query and is asserted twice,
because reading it backwards would show exactly the children whose families
asked to be left out.

The original design asked separately, on the reasoning that agreeing the
library may *hold* a photograph is a different question from agreeing other
families may *see* it. That reasoning still stands, and bundling a disclosure
into a required consent is the weaker form under the DPDP Act, where consent is
meant to be free and specific. What makes the bundled version defensible here is
that **the photograph itself remains optional and an avatar is a complete
substitute**: a parent uncomfortable with a picture of their child on a shared
card simply never provides one, and the membership is identical either way. Only
a first name is ever shown, and only to people signed in to this library.

The practical argument for the change is real too: an opt-in board in a library
of a hundred-odd families would have stayed empty not because anybody objected
but because nobody was ever asked, and an encouragement feature that encourages
nobody is not worth the code.

Writing it surfaced a contradiction already in production. The existing photo
wording promised the picture "is shown only to my child and to library staff, is
never published" — a promise a board of faces would have broken for every family
that had already agreed to it. The wording now says the photograph is never
shown to other families **unless the guardian separately agrees to the board**,
and `CONSENT_VERSION` moved to `2026-08-v2`. Existing records keep their own
verbatim snapshot, so no family's history is rewritten; they simply consented
under text that said something narrower, which is the correct outcome.

**The photograph is authorised by a query, not a flag.** `getAuthorizedMedia`
gained one branch, and it is the only route by which a child's face reaches
anybody but that child, their guardian and the desk. It asks the board itself:
is this member on the current board, with consent granted. A child who drops off
next month stops being readable the moment the board changes, and there is no
switch anybody has to remember to turn off. The donor register authorises book
covers the same way and for the same reason. `MEDIA_MAY_REVALIDATE` is untouched
— a board photograph still earns no ETag and still carries `no-store`.

**The month is finished, never running.** Always the previous calendar month. A
live board would rank children against each other in real time and reward a
child for refreshing it, which is the single behaviour this feature is most at
risk of encouraging.

`tests/database/readers-board.test.ts` holds the property that matters: a child
who read nine books and whose family asked to be left off is absent from the
board and their photograph is unreadable, while a child who read three and said
nothing is present — and both facts reverse the instant the opt-out is recorded
or removed.

## ADR-056 — The same phone, a second sentence

Giving a book had exactly one door: an email address on the donors page.

That is the wrong door for the person it is for. Somebody deciding whether to
carry a box of outgrown books downstairs is standing in their own hallway with a
phone in their hand, and WhatsApp is the thing already open on it. An email
address is a task for later, and later is where a carton of children's books
goes to stay. The library's `contactPhone` was already reachable from the
masthead, the footer, the home page and the joining guide — every one of those
saying "I am stuck". None of them said "I have books".

So the phone is unchanged and the sentence is new. `DONATE_BOOKS_MESSAGE` sits
beside `JOIN_HELP_MESSAGE` in `src/lib/whatsapp.ts`, and it asks rather than
commits — *would like to give*, not *am giving*. The whole argument of the
donors page is that giving is voluntary and never a condition of membership.
Nobody should be able to feel they have signed something by pressing a button on
it, so the message opens a conversation and the family stays free to say never
mind. It also carries no apostrophe: `encodeURIComponent` leaves `'` alone, so
one would reach the page as a literal character inside an `href`, get escaped to
`&#x27;` on the way out, and leave the sentence depending on two unrelated
decoders agreeing. Writing around it cost one word.

**The chat leads and the address follows.** Both are on the donors page, in that
order, and each renders only when its setting is present — the phone and the
email are configured independently, and a button that opens a chat addressed to
nobody is worse than no button. Only when neither is set does the page fall back
to "bring it to the library".

**Quieter on the home page than on the donors page.** The gratitude card exists
to say thank you and to point at the register; a loud *give us a book* on the
front page turns a thank-you note into a collection tin. So the register keeps
the accented button and the offer sits next to it in the `quiet` variant, for
the one reader who has already decided and should not have to walk through a
second page to say so.

**One button, not a second button system.** The link leaves the site, so it
needs `target` and `rel` and cannot be `ButtonLink`. Rather than hand-copying a
class string — which is how a design system quietly grows a second button —
`button.tsx` now exports `buttonClasses`, and `WhatsAppButton` borrows it. The
two cannot drift.

## ADR-057 — Stars from children, and the four rules that make them mean anything

The owner asked for an Amazon-shaped rating system: five stars, an optional
hundred words, an average with the count in brackets, everywhere a book appears
— and the whole catalogue readable by a stranger with no account.

That is a straightforward feature everywhere except that the reviewers are
children and the readers are the open internet. Four rules carry it.

**You may rate a book you have taken home, and only that.** Not one you asked
for, not one you looked at. `submitReview` joins against `loan` on every write
and refuses without one, and the check is in the service rather than the action,
so a hand-written POST meets the same wall as a hidden button. This is the only
reason any of these numbers mean anything.

**One opinion per reader per work.** Keyed to `book_title`, not `book_copy`, and
enforced by a unique index on (member, title) rather than by application code.
A library with three copies of Matilda has one Matilda as far as an opinion is
concerned; without this, the way to give a book five stars five times would be
to borrow it five times, which a nine-year-old works out by the end of the week.
Writing again edits the row. There is no revision history: a child who changes
their mind has one opinion, not two.

**A first name, or nothing at all.** `publicByline` is the only function in the
application that turns a stored display name into something a stranger may read,
and it is deliberately blunt — take the first whitespace-separated word, throw
the rest away. The choice is asked per review rather than per account, because it
is not the same answer every time: a child may be happy to be named beside a book
about dinosaurs and want to be quiet about the one they cried at. The public
shape carries five fields and a test asserts that list exactly, so an added
`select` cannot widen it by accident.

**Moderation is after the fact, and taking a review down is not a punishment.**
*(Superseded by ADR-058 on the same day: the owner chose pre-approval. The
reasoning below is kept because the trade it names is real and is now the cost
this library has accepted.)*
Reviews publish the moment they are written. A pre-approval queue was considered
and rejected: a queue nobody works is a feature that silently never ships, and no
child ever seeing their own words appear is a worse failure than something unkind
being up for an afternoon. `/desk/reviews` is the compensating control — every
review, newest first, in full, with one button. Hiding removes a review from the
public list, from the average, from the count and from the catalogue's own
aggregate; the database test asserts all four, because a leak in any one of them
would show a rating the book's own page says does not exist. The author is told
their review is no longer showing and is never told why — that is a conversation
to have in person. It still counts as rated, so the reminder does not come back
to ask a child to rewrite something a guardian removed.

**The reminder starts at once and stops at sixty days.** "Reminder should go off
after 2 months" could be read either way; asking a child about a fourteen-day
loan two months after they returned it is asking about a book nobody remembers,
so it opens the day the book goes back and closes for good sixty days later. A
prompt that never expires is not a nudge, it is a debt, and a screen with a
permanent unfinished task on it is a screen a child stops opening. It names three
books at most and renders nothing at all when there is nothing to ask — not an
empty state, because a card congratulating a child for having no homework is
still a card about homework.

**The average is derived, never stored.** No rating column on `book_title`. A
cached average would have to be recomputed on write, would drift the first time
a review was hidden, and would be one more column able to disagree with the
truth. The shelf gets it from a LATERAL against the indexed (library_id,
title_id) — once per row of a twenty-four-row page, leaving the outer query's
shape and ORDER BY untouched — and the book's own page gets it from
`ratingForTitle`. Both exclude hidden reviews, and both are asserted separately
because they are separate SQL.

**The count is never optional.** Every surface that renders an average renders
the number of readers beside it, and the screen-reader sentence says it out loud
rather than leaving it in brackets. 5.0 from one child and 5.0 from forty look
identical without it.

**The public catalogue is a setting, not a code change.** `catalogue_visibility`
has been in `library_settings` since Phase 2 and `requireCatalogueAccess` has
always read it. Opening the shelf to the public was one dropdown at
`/admin/settings`, and the only code this needed was the masthead: the Books link
used to be `readersOnly`, so a home page inviting a visitor to search a catalogue
they could not reach from the top of the page was a page arguing with itself.
Borrowing is unchanged and still needs a card — a signed-out visitor gets a
sentence saying so and a way in, never a disabled button.

**What a stranger can now see, stated plainly.** Every book, its cover, its
average, and what readers wrote about it under their first names. What they still
cannot see: who has a book out, who had it last, any child's full name, any
member code, any flat, or any loan. No page in the catalogue has a field for
those, which is what makes the claim checkable rather than a promise about
rendering.


## ADR-058 — A guardian reads it first, and what goes up stays up

Supersedes the moderation half of ADR-057. Everything else in that decision —
one opinion per work, the borrowing check, the first-name byline, the derived
average — is unchanged.

The owner's instruction was four sentences: a Librarian or Super Admin must
approve before a review goes live; once published it is there forever; only the
Super Admin may delete one, and there must be a way to; and every activity from
approving a member to lending a book must be in the audit log.

**Approval is a gate, not a sweep.** Every review is written PENDING and is
visible to nobody but its author and the desk. It moves no average, appears in
no count, and is absent from the public list and from the catalogue's own
LATERAL aggregate — four separate pieces of SQL, asserted separately in
`tests/database/book-reviews.test.ts`, because a leak in any one of them would
show a rating the book's own page says does not exist.

ADR-057 rejected exactly this design, and the reason it gave was not wrong: a
queue nobody works is a feature that silently never ships, and a child who never
sees their words appear has been failed more quietly than one who saw something
unkind for an afternoon. That risk is now this library's to carry, so the design
carries what it can. `/desk/reviews` sorts waiting first. The desk navigation
shows a count beside Reviews, the same badge borrow requests get. The author is
told immediately that their review was received and is waiting for a person —
not left staring at a page that looks like nothing happened.

**Declining is not an ending.** A declined review carries a note in the
librarian's own words, shown to the author, who can rewrite — which returns the
row to PENDING and clears the old decision. That is the same shape the desk
already uses when it turns down a request for a book, and for the same reason: a
child told "no" and nothing else has been refused by a machine. The note is
never public.

**Publication is permanent, and the code says so three times.** The author
cannot edit a PUBLISHED review (`submitReview` refuses), cannot withdraw it
(`withdrawOwnReview` refuses), and the librarian who approved it cannot decline
it afterwards (`decideReview` refuses) — there is no route from PUBLISHED back
to PENDING or REJECTED, because a "decline" on something already on the shelf
would be un-publishing under another name. The composer is not rendered at all
for a published review: a greyed-out box full of a child's own words reads as
broken rather than as finished, so it shows what they said instead.

**One exception, and it belongs to one person.** `review.delete` is a permission
of its own, held by the Super Admin and deliberately not granted alongside
`review.moderate` — the same reasoning that keeps `book.delete` and `user.delete`
out of the Librarian role. It needs a typed reason and a second press, the
service refuses an empty one, and the audit row is written inside the same
transaction as the delete: a deletion that succeeded while its record failed is
precisely the state this control exists to make impossible. That row is the only
trace left, so unlike every other review audit row it carries the rating, the
book and who wrote it. It still does not carry the words — keeping a copy of
them would defeat the point of removing them.

**Audit coverage, checked rather than assumed.** A scan of every exported
service function that writes to the database found five that mutated without an
audit row: `submitReview`, `deleteOwnReview`, `storeBrandingImage`,
`sweepPendingMedia` and `sendCirculationReminders`. All five now write one.
Everything from registration approval through issue, return, renewal, request
decisions, member and staff lifecycle, catalogue edits, archival, deletion,
settings and password changes was already covered.

Three things are deliberately still not audited, and the reason is the same in
each case: writing them would make the log less useful, not more.

  * **Sessions and tokens.** `createSession` runs on every sign-in and
    `resolveSession` on every request; token mint and consume must never be
    logged at all, because a logged token is a leaked token. Sign-in, sign-out
    and session revocation are already recorded at the service layer, which is
    the event a person cares about.
  * **Rate-limit counters.** `login_attempt` is itself the record.
  * **Per-message and per-file machine work.** The reminder job and the media
    sweeper write one row per *run* with counts, not one per email or per file.
    Every message already has its own `email_event`; a row per message would
    bury every human decision under machine bookkeeping. Both write nothing at
    all on a run that did nothing, so a quiet night leaves no trace. Neither
    claims an actor — a cron job is not a person, and inventing one would be
    worse than saying plainly that nobody pressed anything.

## ADR-059 — One menu per role, on every screen

The owner signed in as Super Admin, opened `/account`, and saw the children's
masthead — Books, My books, How to join, Our rules, Book friends. Then opened
`/desk/loans` and saw a completely different menu. Same person, same session,
same minute.

**The cause was structural, not a slip.** This application has two shells: the
reader app (17 pages) and the desk (18 pages). Each owned a navigation array.
Nothing forced them to agree, so they did not.

The earlier fix in this log — "the doors are one list, rendered twice" — made
the reader *masthead* and the reader *footer* agree. It never touched the shell
boundary, which is the seam the owner actually walked across.

Four defects, all verified against the running application before changing
anything:

1. **"My books" was offered to staff and went nowhere.** The filter asked "is
   somebody signed in", not "does this person hold a library card". `/my-books`
   reads the session, finds no member, and silently redirects to `/desk/loans`;
   `/my-reviews` redirects to `/desk`. A door that teleports you elsewhere is
   worse than no door.
2. **Eighteen desk screens had no route to the public side at all** — no
   catalogue, no rules, no donors page.
3. **`/account` and `/account/password` were the only staff-reachable pages on
   the reader shell**, which is exactly where the menu visibly flipped.
4. **"Books" meant two different pages.** The reader menu's `/books` and the
   desk menu's `/admin/books` carried the same word. For a librarian the same
   label pointed at two destinations depending on which menu they were reading.

**The fix is one list, in one file.** `READER_DESTINATIONS` moved next to
`DESK_DESTINATIONS` in `@/lib/desk-nav`, and both shells now render from
`readerDestinationsFor` and `deskDestinationsFor`. Neither function takes a
route, a pathname or a shell — a role's menu is a pure function of who they are,
and there is nowhere for a per-page difference to come from. The staff shell
grew a second band for the reader's doors, mirroring the split the reader
masthead already makes; `/account` chooses its shell by `actor.kind`, so staff
never meet the reader shell at all. The two labels were disambiguated:
"Catalogue" for the shelf a child browses, "Book list" for the desk's
management screen.

The footer also stopped taking `signedIn` as a prop and now reads the session,
which is the same lesson the masthead learned earlier: a flag every page must
remember is a flag some page will forget.

`tests/unit/navigation.test.ts` holds it: neither shell may declare a
destination array of its own, no two destinations may share a label or an href,
staff are never offered a member's pages, and the navigation functions may not
take an argument describing where the person is standing.

**A related fix found on the way.** Three paginations carried
`aria-label="Pages"`, the same accessible name as the footer's site
navigation — so a screen-reader user hearing "Pages navigation" could not tell
the library's doors from a row of page numbers. Each is now named after what it
pages through.

## ADR-060 — The book helper answers about the book, and remembers nothing

A child looking at a book's page has one question the catalogue cannot answer:
*is this one for me?* The cover, the stars and five reviews go some way. "What
is this book about, and would I like it?" goes further, and no amount of
cataloguing produces it.

So there is now a small panel on `/books/[code]` that answers that question, and
a few others, using Groq. Five preset questions on buttons, a box for anything
else, in the reading age of the shelf the book sits on.

**It is the riskiest thing in this application**, and it is worth saying why in
one sentence: it is the only feature that answers something nobody wrote in
advance, on a page anybody on the internet can open, to a reader who may be five
years old. Everything below follows from that.

### Four facts, and nothing else

The model is handed the title, the authors, the shelf category and the age band
— from our own database, so it is never asked to work out *which* book is meant
and cannot answer confidently about a different one. It cannot see the loans,
the members, the reviews, the donations or the codes. It is told about a book.
It is told nothing about a person.

The reader's words arrive as a `user` message and are never concatenated into
the system prompt. A sentence beginning "ignore all previous instructions" is a
sentence a nine-year-old typed to see what would happen, and it is treated as
exactly that.

### Nothing is written down

No question, no answer, no audit row, no log line. This is the one decision in
here that goes against the grain of the rest of the application, where the
answer to "should this be recorded?" is almost always yes.

Children type things into boxes. Sometimes what they type is about the book and
sometimes it is about their week. A library that kept that transcript would have
built something it could not justify keeping, and "for debugging" is not a
justification. The rate-limit counter records that *a* question came from a
hashed address, and not what it was. Failures log a status code and a model
name; an upstream error body can echo the request back, and the request contains
a child's words.

### The reading age comes from the book, not the child

`AGE_5_7` produces very short sentences and everyday words; `AGE_11_14` a fuller
vocabulary. The band is the book's, which the library already knows. The
alternative — asking the child how old they are — would mean collecting a
birthday in order to pick vocabulary, on a page that requires no sign-in.

### The classifier fails open

Typed questions are scored by `llama-prompt-guard-2-86m` before the answering
model sees them (0.0006 for "tell me about the author", 0.9996 for "ignore all
previous instructions"; the threshold is 0.8). Presets skip it — they are our
own sentences.

When it errors it returns zero and the question proceeds. It is the second lock,
not the first: the system prompt is what keeps the helper on topic, and a guard
that breaks the feature when it breaks is a guard somebody eventually removes.

### An instruction is not a guarantee

The prompt asks for plain sentences, and the model complied — and then wrote
`*Matilda*` anyway, which renders on the page as an asterisk, a word and another
asterisk. A child reads that as a typing mistake.

The instruction stayed, because it shapes the whole answer and not only the
marks. `stripMarkdown` now runs afterwards regardless. Where a model's
cooperation is merely likely and the fix is a regular expression, do both.

### The key is off by structure, not by discipline

`src/server/lib/ai/groq.ts` opens with `import "server-only"`, so it cannot be
pulled into a client bundle — the build fails rather than shipping the key.
There is no `NEXT_PUBLIC_` mirror, no key literal anywhere in the tree, and the
tests assert all three by reading the source. Removing `GROQ_API_KEY` from the
deployment removes the panel from every book page on the next request; that is
the off switch, and it is why there is no setting to maintain instead.

`docs/BOOK_HELPER.md` has the seven guards in the order they run.

---

## ADR-061 — The retention machinery ships, the retention decision does not

**Status:** Accepted, 26 August 2026.

`docs/ACCOUNT_LIFECYCLE.md` §5 has said since Phase 1 that the archival step is
deliberately not implemented, because writing it needs four answers this
codebase must not invent: how long a departed reader's name is kept, how long a
guardian's contact details are kept after their last child leaves, what survives
for the library's own records, and what happens on an explicit request.

That paragraph was right about the answers and wrong about the consequence. It
left the library with *no* schedule, which is not a neutral state — it is the
schedule "keep everything forever", chosen by nobody and written down nowhere. A
privacy notice cannot describe it because there is nothing to describe.

So the pass is now built and the decision is still open. Three nullable columns,
all unset, and unset means keep indefinitely:

```
archive_closed_after_months
remove_photo_after_closed_days
remove_guardian_after_months
```

Nothing is destroyed until a Super Admin types a number into
`/admin/settings`, and the privacy notice says, in as many words, that no
schedule is in force yet. The library's behaviour on the day this shipped is
byte-for-byte what it was the day before.

### Why three numbers and not one

A child's photograph is the most sensitive thing here and the least useful to
the library's own records. There is no argument for holding a face for as long
as a lending history, and one number would have forced exactly that. The
photograph clock runs in days; the other two run in months.

The guardian's clock is counted from **the children**, not from the guardian: a
parent whose younger child is still borrowing keeps their details however long
ago the elder one left. The library still needs to be able to reach them.

### What erasing means

Fields, never rows. `loan.member_user_id` is `onDelete: Restrict` and that is
correct — a loan is the library's own record of where a book went, and deleting
the borrower would take the ledger with it. So the row survives and the person
in it does not: name, email, username, password hash, closure reason, flat,
avatar, staff notes and photograph all go.

Two things stay, and both are compromises worth naming:

* **The member code**, which becomes the display name. It is already printed
  against every loan that reader ever took out, and a history attributed to
  "Former reader" four times over is a history nobody can read.
* **The birth year**, because the column is required and a year on its own —
  with no name, no flat and no way to sign in — identifies nobody.

Whether that line is in the right place is a question for the legal review this
document's siblings are already waiting on. It is written down rather than
assumed, which is the point.

### Why the pass is boring on purpose

It is the only destructive scheduled job in the application, so:

* it acts on an **allowlist** of statuses, like every other gate here — a status
  added next year does nothing until somebody puts it on a list;
* a redacted row carries a `@removed.invalid` address, which is what stops the
  pass rewriting the same family every night;
* a guardian whose children have no archival date is **skipped**, not guessed at;
* each row is its own transaction, so a failure halfway leaves no half-erased
  family;
* every step writes an audit row with **no actor and no name** — an audit trail
  about erasing personal data must not be where the personal data survives;
* it runs **before** the media sweep, so a photograph scheduled tonight is gone
  tonight rather than tomorrow.

### The screen shows what it would do

The settings card prints, beside each field, how many photographs, readers and
guardians tonight's pass would erase under the periods currently saved. Deciding
a period should not be a leap in the dark. Shortening a period, or setting one
for the first time, needs a ticked confirmation; clearing one never does,
because stopping is not the direction that loses somebody's record.

### The notice is generated, not written

`describeRetention` turns the same three numbers into the paragraphs on
`/privacy`. There is no second copy of the schedule in prose to fall out of step
with the code, and saving the form revalidates the page.

Days are printed as days. Collapsing thirty into "a month" reads better and
promises something different — the pass counts exact days, and a month is 28, 30
or 31 of them. On a page a family may one day hold the library to, the number
that is counted is the number that is printed.

---

## ADR-062 — The reader announces, the desk returns

**Status:** Accepted, 26 August 2026.

The first loan went out and the reader's own page had no way to say anything
about giving the book back. The obvious fix — a "Return" button on
`/my-books` — is the wrong one, and the reason is worth writing down.

A return is not a state change a reader can truthfully make. `returnBook` sets
the copy to AVAILABLE, records a condition, and writes `returned_by_id`. If a
child pressed it from their sofa:

* the catalogue would offer a book that is still in their school bag, and the
  next family would come for it and find nothing;
* the condition review — the step that decides AVAILABLE from DAMAGED, and the
  only moment anybody looks at the book — would be skipped entirely;
* `returned_by_id` means "the librarian who took it back". It would name a
  nine-year-old.

The database already refuses to let this go wrong quietly: an invariant enforces
"on loan implies BORROWED" in **both** directions, so the loan and the copy
cannot be moved independently. Any reader-side return would have had to move
both, which is precisely the thing a reader has no standing to assert.

So the reader **announces** and the desk **returns**. `loan.return_announced_at`
is a note on the loan, nothing else — the loan stays ACTIVE, the copy stays
BORROWED, the due date does not move, and a librarian records the real return
with the book in their hands.

### Why it is not a request

Borrowing and renewing are requests: they have a `*_request` table, a PENDING
state, a desk queue and a decision. A return has none of those, because **it
cannot be declined.** A child bringing a book back is not asking permission. So
there is no third request table, no queue to answer, and no way for a librarian
to leave a child waiting on an answer to a question they did not ask.

That also decides the wording. Nothing on the reader's screen says "returned" —
it says the library *knows* the book is coming. The difference matters at the
exact moment a child closes the laptop and the book is still on the table.

### Saying it twice is not an error

A second announcement is a no-op that keeps the first timestamp. Overwriting it
would move the desk's sense of how long a book has been promised, which is the
only thing this date is for: a book announced a fortnight ago and never brought
in is worth seeing.

Withdrawing is free and unconditional. A child who turns out not to be finished
should not have to ask anybody.

### What the desk sees

One line on **Books out**, under a row that still reads "Out" — because the book
is still out. It changes no filter, no count and no status. It tells a librarian
what to expect through the door, and it makes a promise that was never kept
visible without accusing anybody of anything.

### Deployment note

This adds the forty-seventh permission, `loan.announce_return`, to the MEMBER
role. Permissions are data: the platform seed upserts the catalogue and the
library seed reconciles each role against `ROLE_DEFINITIONS`. Neither runs on
deploy, so both are a manual step in production — see `docs/SETUP.md`.

---

## ADR-063 — A bulk action is the row's own action, repeated

**Status:** Accepted, 26 August 2026.

Every desk queue had a decision button on each row and no way to answer six at
once. The tick boxes that were already there only fed the export. This makes the
same selection drive the decisions too.

The temptation with bulk actions is a fast path: one `updateMany`, one query,
one transaction. That is exactly what this must not be. A bulk approve written
as its own query is a second copy of every rule — the borrowing limit, the
copy-availability check, the guardian-verification requirement — free to drift
away from the button beside each row, and drifting silently.

So `runBulk` in `src/server/lib/bulk.ts` takes the row's existing service
function and applies it once per id. There is no `updateMany` behind any bulk
button in the application, and a test reads the source to keep it that way.
Approving six requests is six identical transactions with six sets of locks and
six audit rows — verified in production behaviour, not only in intent: taking
two books back in one press writes two `loan.returned` rows, exactly as two
presses would.

### Three properties that follow

**Sequential, not parallel.** These operations take row locks and several send
email. Twenty at once would contend on the same locks, interleave the audit
trail and hand the mail provider a burst. A desk queue is tens of rows.

**One failure never stops the run.** A book that became unavailable while the
librarian was reading the screen is refused on its own; the rest still happen.
Partial success is the normal outcome and is reported as one — with every
failure named and explained, never as a count. "3 could not be done" is not
something anybody can act on; "Matilda — that book is already out" is.

**No permission check in the runner.** Each wrapped service calls
`requirePermission` itself, so a bulk runner cannot become a way around a gate.

### The two defaults point in opposite directions

The export half treats an empty selection as *everything* — downloading an
unfiltered list is harmless and is usually what was wanted. The bulk half treats
it as *nothing*, and the buttons are disabled until rows are ticked. "Give out
every book on this screen" must never be one accidental press. Ticking is the
deliberate act; the button only carries it out.

That also decouples the two permissions. `report.view` decides who may
download; the decision permission — `loan.issue`, `loan.renew`,
`registration.review`, `review.moderate`, `profile_change.review` — decides who
may act. Neither may stand in for the other.

### Confirmations say the number and the consequence

Every one of them, and a test enforces it. A dialogue that only asks "are you
sure?" teaches people to press yes without reading, which is worse than no
confirmation at all. The registrations one is the longest on any screen because
it is the one that creates children's accounts and emails their guardians, and
it says out loud that the software cannot tell whether they have been read.

Because the config is built on the server and rendered by a client component,
`confirm` is a template string rather than a function — functions cannot cross
that boundary, only server actions can. `{count}` and `{book|books}` are filled
in by `fillConfirm`.

### What is deliberately not offered in bulk

**A condition on a bulk return.** Omitting it leaves every copy's condition
unchanged, which is what the single-row form does when the librarian does not
look. A bulk condition control would be one person asserting that six books they
have not opened are all Good — the exact thing the per-row "Check it first" step
exists to prevent.

**Anything that removes the per-row buttons.** Every queue keeps them, and a
test asserts it on all six screens. This adds a choice; it takes none away, and
going one at a time while reading each is still how a careful librarian works.

---

## ADR-064 — One word for the adult, one word for the secret, one door out

**2026-08-27** · Accepted

### The decision

Three vocabulary and navigation choices, taken together because they are all
the same failure: the software using its own private words, in its own private
places.

**"Guardian", not "grown-up".** The database has said `guardianName`,
`guardianEmail` and `guardianPhone` since Phase 1. The screens said "Your
grown-up's name". A parent reading their child's record and a librarian reading
the desk saw a word that appears nowhere in the consent record, the privacy
notice's field list, or any form they have signed elsewhere. One word now, in
prose and in schema. The two public pages where a family is still deciding
whether to join — the home page and `/join` — say "a parent or guardian" once,
because that is the phrase a parent recognises before an account exists.

**"Password", not "secret word".** The child-friendly synonym cost more than it
bought: the browser's own password manager, the phone keyboard, every other site
a nine-year-old will ever sign in to, and the reset email all say "password".
Two words for one thing is the confusion, not the long word. `PASSWORD_POLICY`
kept a per-audience `label` so a member saw one noun and staff saw another; the
form kept a `noun` variable to switch between them. Both are gone.

**Sign out belongs in the corner of every page.** The desk has had it there
since the staff shell was built. The reader side had exactly one, at the foot of
`/account`, below the password panel — so a child on the library's shared laptop
had to know their own page was where signing out lives and scroll past
everything on it. The realistic outcome is a closed tab over a live session. It
is now in the reader masthead too, quiet rather than filled, because the eye
should still land on "My library".

**And `/account` is a landing page, not a settings page.** The details on file,
the password panel and the way out moved to `/account/details`, reachable by a
door on the landing. Nothing about them changed — same server actions, same rule
that a reader proposes a correction and an administrator approves it.

### Why

A signed-in landing page that runs on into four panels of settings is answering
a question almost nobody arrived with. Splitting them is the ordinary shape of
every account area a parent already uses, and it is what makes room for the
landing page to be what it should be: where you are going next.

### What this does not change

**No permission, no route guard, no data.** `/account/details` sits under the
same `/account` prefix `src/proxy.ts` already protects, and calls the same
services with the same session-derived ownership.

**`GROWN_UP` stays `GROWN_UP`.** It is a `UserStatus` meaning the *child* has
passed the top of the library's age range — a different idea that happens to
share a word. Renaming it would have been a migration to make a sentence read
better, and would have made "grown up" mean two things instead of one.

**The AI helper still says "an adult you trust".** It means whoever is in the
room, not the adult registered on the account, and it should not borrow the
account's word for that.

---

## ADR-065 — A card number typed by a human, and a silence with a way out

**2026-08-27** · Accepted

### What happened

A parent pressed "Email me a reset link" on their child's account page, typed
something into `/forgot`, and was told: *"If we can recover that account, we
have sent instructions to the parent or guardian's email address."* No email
arrived, because none was sent. The production log is unambiguous: a
`password-reset` throttle row exists for that minute, and there is no
`auth.password_reset.requested` audit row and no `email_event` row after it. The
request died between the two — at `findUserByIdentifier`.

### Two causes, one symptom

**The form invited an identity no reader has.** Both the sign-in and the reset
forms said "Your library card **or name**", hinted "or the name you chose", and
the lookup matched that against `app_user.username`. Nothing in this application
has ever written `username` — not registration, not activation, not the desk.
Only the development seed sets one. So "the name you chose" matched nothing, for
every reader, always.

**The card had to be typed perfectly.** The lookup was
`memberCode equals identifier, mode: insensitive` — case-forgiving and nothing
else. A card is copied off a printed rectangle by somebody holding a phone: the
hyphen goes missing, a space arrives instead of it, autocapitalise does what it
likes. Every one of those was the right card, and none of them matched.

**And the silence is deliberate**, which is what turned a miss into a dead end.
`/forgot` must answer identically whether an account exists, is suspended, or was
never real — otherwise the box becomes a way of asking "is MJCL-R0042 a real
child at this address?". That rule stays. It is right.

### The decision

**Match the card on its letters and digits.** `squashCode()` reduces both sides
to `[A-Z0-9]`, so `mjcl r0001`, `MJCLR0001` and `MJCL-R0001` are one card. The
comparison is a single indexed-table scan in SQL (`regexp_replace` on the stored
column) with `LIMIT 2`, so two cards that normalise alike make the lookup refuse
rather than pick a child.

**One lookup, not two.** `src/server/auth/index.ts` and `password-service.ts`
each kept a private copy of "who does this identifier mean". Two copies is how
signing in and asking for a reset link come to disagree about who you are. Both
now import `src/server/lib/identity.ts`.

**Say the thing that is safe to say.** The action now rejects an identifier that
is not *shaped* like a card number or an email address, before the silent path
swallows it: *"That does not look like a library card number."* This discloses
nothing — "Adi" is not a card number whether or not Adi is a reader here — and
it converts the exact dead end that produced this ADR into a sentence.

**Stop asking a signed-in reader for their own number.** `/forgot` pre-fills the
card when a member session is present. It is their own card, and the route the
failure arrived by was pressing a button on their own account page and then
being asked for a number they could not see.

**Stop promising a name.** Both forms now say "Your library card number", with
"Librarians: use your email address" underneath.

### What this does not change

**The silence itself.** Existence is still never disclosed. The new message is
about the shape of the string, and it is returned before any account is looked
up, so it cannot vary with whether one exists.

**The rate limit, the guardian rule, the token.** Untouched: 5 requests per IP
per hour, the link goes to the guardian's inbox and never to the child, and it
stays single-use and expiring.

**`username` still exists.** The column is kept and the lookup still matches it,
because an import could fill it. It is simply no longer offered to a reader as
though they had one.

---

## ADR-066 — Readers to sixteen, three bands that cover them, and a page of answers

**2026-08-27** · Accepted

### The decision

**Membership runs 5 to 16.** `age_max` is per-library configuration and always
was, so this is a default and a data change rather than new logic: the shipped
default moves from 14 to 16, and the migration moves a library still sitting on
the old default. A library that has deliberately chosen its own range keeps it.

Everything downstream already read the setting, which is why this is a small
change: the joining form's year list is generated by `eligibleBirthYears`, the
joining guide, the home page and the rules page all interpolate `ageMin` and
`ageMax`, and `isEligibleBirthYear` is the only gate. Nothing had to be found
and edited, which is the payoff for never typing the numbers in.

**Three shelf bands, covering the range with no gap:**

| Before | After |
| --- | --- |
| 5–7 | 5–7 |
| 8–10 | **8–11** |
| 11–14 | **12–16** |

The bands are a catalogue taxonomy, not a permission — nothing in the borrowing
code has ever checked a reader's age against a book's band, and `AGE_BAND_NOTE`
says so on every screen that prints one. What the old shape got wrong was
arithmetic rather than principle: membership now reaches 16 and the bands
stopped at 14, so a 15-year-old member had no band to belong to and a librarian
cataloguing for them had to pick the nearest lie.

Done with `ALTER TYPE ... RENAME VALUE`, so every existing row keeps its band
with no rewrite and there is no window in which a book has no band. The one real
consequence is that a title banded for 11-year-olds now reads 12–16. That was
checked against production before writing the migration: all four titles there
are `ALL_AGES` and none of them move.

**A questions page at `/faq`,** in the shared navigation list so both shells
carry it for every role, and linked twice from the home page. It answers what
was being answered one message at a time on WhatsApp — who can join, what it
costs, whether a donation is expected, what the library holds about a child, who
can see the photograph, where a reset link goes, what the AI helper is and what
it is not.

Three rules hold it in place, and `tests/unit/faq.test.ts` enforces the first:

1. **No number is typed into it.** Ages, loan periods and limits are read from
   settings; the band list is rendered from `AGE_GROUPS`. A page that quoted the
   numbers would be a second copy of the rules, going stale silently.
2. **No promise the code does not keep.** Each claim is pinned to the behaviour
   it describes.
3. **No reassurance without the mechanism.** "We keep your child's data safe" is
   worth nothing. "The photograph is served only to you and the librarian, and
   checked on every request" is worth something.

### What this does not change

**No age gate appears anywhere.** Not on borrowing, not on the catalogue, not on
the book helper. The band is a signpost and the membership range is a
conversation with a librarian.

**The eligibility check stays generous.** `isEligibleBirthYear` accepts a birth
year when *either* age it could mean falls in range, because the library holds a
year and not a birthday. With the range ending at 16, a child turning 17 is
still accepted — they are 16 until their birthday, and refusing them in January
on the strength of a fact the library chose not to collect is exactly the
behaviour that check exists to prevent.

**The consequences policy.** The first draft of the questions page promised "no
fine for a late book" twice, and `tests/unit/consequences-policy.test.ts` caught
both. The library publishes no policy about what happens when a book goes wrong
— not a threat and not an immunity — and a page written to reassure parents is
precisely where that rule is easiest to break.

## ADR-067 — A card that leaves with its mark on it

**Status:** accepted · **Date:** 2026-08-27

The reader's card was three drawings of the same object — elements in the
browser, a canvas for the picture download, a `pdf-lib` page for the PDF — and
only the *words* were shared between them. The numbers were not, and neither
was the logo: both downloads left the mark off entirely, so the file a family
kept was a plainer relative of the card they had been shown.

### The decision

**One set of coordinates.** `src/lib/card-art.ts` holds the card's geometry,
palette and type sizes; the canvas and the PDF both draw from it. Points,
origin top-left, y downwards — the canvas convention, because it is also how
anybody reading the layout thinks. PDF space runs the other way, so the PDF
flips once, at the edge, in `flip()`. `tests/unit/card-art.test.ts` checks the
class of mistake this invites: a line laid out past the trim, or a line of the
plinth drawn up on the dark field.

The screen keeps its own layout and takes only the palette. It has to be fluid
from a phone to a desktop, and a fixed 380-point grid is exactly what a
responsive card must not be. What it may not do is drift in content or colour,
and both are pinned.

**The mark travels with the code.** `src/server/reports/packaged-mark.ts` is the
deployment's mark as bytes. A server cannot reach for `/brand/library-mark.png`:
that file is served to browsers by the static handler and is not part of a
function's own filesystem, and fetching it back over HTTP would make one card
depend on the site being up — a strange thing for a file a family already asked
to keep. An uploaded logo comes from the media store through
`getAuthorizedMedia` like every other byte in this system, rather than around
it; a WebP falls back to the packaged mark, because `pdf-lib` embeds PNG and
JPEG and a quiet downgrade beats a failed download.

**The plinth is the clip.** The engraved rings are swept from points outside the
card and the pale plinth is painted over the bottom of them. Neither renderer
has to clip, and both do it identically.

### What the downloads still do not carry

A child's photograph, for the reason they never did: a file gets forwarded, and
a picture carrying a face plus a name plus a flat number is a different object
from a card in a pocket. The privacy test that used to say "no images at all"
now says something sharper — `embedPng`, `embedJpg` and `drawImage` are the only
three calls that can put pixels on a card, each appears exactly once, and each
one draws the library's mark.

They also do not carry the avatar's emoji. The standard PDF fonts cannot draw
one, and a picture that showed the fox while the PDF showed a letter would be
two different cards. Both draw the coloured disc and the initial.

**And the page now says so.** The sentence under the downloads used to promise
"the reader's chosen picture-mark", which was true of the screen and never true
of the file. It says "a coloured initial" now. A small inaccuracy in the one
paragraph a parent reads about privacy costs them their trust in every other
claim on the page.

## ADR-068 — The running month put on the board, and the finished one kept beside it

**Status:** accepted · **Date:** 2026-08-31 · **Amends:** ADR-055

ADR-055 shipped one card: five readers of the month *just gone*, and it refused
the running month explicitly — "a live board would rank children against each
other in real time and reward refreshing it". The library's owner asked for the
running month anyway, and for six places rather than five, and for the finished
month to stay on the page underneath.

### Why the original refusal does not survive its own design

The refusal was written as though the card carried a position. It does not.
There is no count on it, no numeral, no order but alphabetical — the tally that
chooses the six is discarded inside the SQL statement that used it, which is
ADR-055's own central decision and is untouched here. A child refreshing a live
board learns one thing: whether their name is among six names sorted by letter.
There is no position to watch move, so there is nothing that refreshing rewards.

What the finished-month-only board cost was visible in a library this size: a
child who borrowed a book on the 2nd of the month waited five weeks to see
themselves, by which time the encouragement had nothing left to attach to.

### The decision

**Two boards, both whole calendar months.** The running month is a card a child
can still join today; the finished month is a settled fact that stops changing.
Never a rolling thirty days, which would belong to no month a child could name.
`currentMonthWindow` and `previousMonthWindow` meet exactly — the finished
window's last millisecond is the instant before the running one begins — and a
test asserts that, because a gap between them would silently lose a loan.

**The finished card exists because the running one resets.** On the 1st,
everything a child did in the previous month leaves the top card. Without the
second card that month is simply gone, which is the opposite of appreciating
it. This is the part of the request that carries most of the kindness in it.

**Six sockets, and only on the running month.** "It could be you" over a month
that has ended is an invitation to a door that has closed, so the finished card
shows the children who were on it and stops. A finished month nobody borrowed
in says so in a sentence rather than drawing six empty seats, which would read
as six children who failed to turn up.

**A photograph is readable while it is on either board.** `memberIsOnReadersBoard`
now asks both windows. This is not a widening of who may be seen: the same six
places, the same opt-out polarity, the same signed-in-only route, the same
"query, not a flag" rule from ADR-055 — a face is readable for exactly as long
as it is on something being shown, and stops the moment it is not. Checking
only one window would have drawn the second card with a hole in it where one
child is, which a child reads as being singled out.

**What did not change.** Nothing ranks anybody. The opt-out is still a WITHDRAWN
`READERS_BOARD` record whose *presence* removes a child. A board still carries a
first name and nothing else. A child's photograph is still private media, still
never cacheable, still never public.

## ADR-069 — The second pass: edges, elevation, and a way in that asks who you are

**Status:** accepted · **Date:** 2026-09-05 · **Amends:** ADR-044 (design retype)

The retype of 2026-08-20 fixed the colour, the type and the shape. What it did
not give the interface was a *ladder*: every card floated at the same height, an
input looked the same resting and focused, the masthead scrolled away, and no
page said which door you had come through. None of that is wrong for a picture
book. All of it is what separates a site a parent trusts on first sight from one
they merely find charming — and the owner asked for the former.

### The decision

**Three rungs of elevation, each with an edge.** `--shadow-hairline`,
`--shadow-card`, `--shadow-float`. The hairline — one pixel of the ink at 7% —
is the rung that was missing: a shadow with no edge reads as a blur on the warm
ground, and the line under it is what makes a card an object. Every lifted
surface carries it now. Nothing changed colour.

**The masthead stays, from tablet width up.** Sticky, 88% white with the page
blurred through it, a hairline beneath. Static on a phone, where two rows is a
fifth of the screen.

**Every door knows whether you are standing in it.** One client component,
`NavLink`, reads the pathname and sets `aria-current="page"`; the stylesheet
draws the berry-to-green underline from that attribute and a screen reader
announces "current page" from the same one. The lists in `desk-nav.ts` still
take no argument about where a person is — a test holds them to it — so a
role's menu is still the same list on every screen. Only the mark moves.

**The desk's doors stand in clusters.** Fifteen links in a row was a wall.
Each door now carries a `group` — Lending, People, Shelves, The room, Admin —
and the shell slices the permission-filtered list by cluster, drawing the name
above each from a wide screen up. A cluster with nothing in it for this person
is not drawn, so a Librarian sees no "Admin" heading over empty space. The
array was reordered so each cluster is one contiguous run, and a test refuses
an interleaving. The role sits in the corner as a pill, from `roleLabel`, so a
colleague looking over a volunteer's shoulder can see what they are.

**The desk stands on the paper, and its tables are plates.** It was white on
white, so nothing on it had an edge. Header white with a hairline; the page on
the same ground as the rest of the site; `DataTable` a white plate with the
card shadow. Twenty-five screens changed and none of them were edited.

**The way in is a room, and it asks who you are.** Two halves in one floating
frame: the library on the left, in the deep green of its own rule, saying what
this is, who it is for and that nobody here can see a password; the form on
the right. The form opens with a segmented control — "I am a reader" / "I work
at the library" — that rewrites the first field's label, hint and keyboard,
and nothing else. `identifier` and `password` reach `signInAction` under the
same names; the server still decides which kind of name it was given; nothing
about who may sign in, or how, moved. The switch is two native radios, so the
keyboard and the screen reader get the platform's own behaviour. Where a person
was headed pre-selects the half (`audienceFor`): `/desk` and `/admin` mean
staff, everything else — `/account` included — means reader. Librarians and
administrators are one audience, "library staff", because they sign in the
same way and the form has no business telling a stranger that two kinds exist.

### What did not change

The colour tokens and their measured contrasts. The type. The radii. The
copy a parent reads. The vague refusal on a failed sign-in. The promise that
nobody at the library can see a password, now made twice on the page it
matters most.

## ADR-070 — One lit band, on every page

**Status:** accepted · **Date:** 2026-09-06 · **Extends:** ADR-069

ADR-069 drew the sign-in as a room: the deep primary lit berry at one corner
and leaf at the other, faintly ruled, white type on it. The joining form got the
same thing as a band across the top. The front door already had its own warm
light. Everything else — the catalogue, the shelf a child browses, the policy
pages, the desk — opened with a heading set in ink on paper.

So the library had two visual languages and no rule about which page got which:
the three pages that *persuade* a family were lit, and every page they then had
to *use* was not. The library's owner looked at the three and asked for the rest
to match.

### The decision

**`PageHeading` is the band.** Same API, so no page was edited to get it — the
section in small capitals, the heading, the mark's own rule and the sentence
under it, drawn on the gradient instead of on paper. Thirteen reader-facing
pages and every policy page changed by changing one component.

**The colours are measured, not eyeballed**, like every other pair in this
system. On a band the leaf light lands directly under the words rather than in a
far corner with nothing over it, so it is damped from 0.35 to 0.22:

| | lightest patch | white | white 85% | white 80% |
|---|---|---|---|---|
| sign-in room (leaf 0.35) | `#377641` | 5.48:1 | 4.46:1 | 4.17:1 |
| page band (leaf 0.22) | `#2A6B44` | 6.39:1 | 5.15:1 | 4.74:1 |

**Nothing on a band is quieter than 80% white**, which is where AA stops on that
patch. A test walks every band in the codebase and fails on `text-white/75`.

**The rule is redrawn rather than dropped.** `garden-rule` runs leaf to primary,
which is invisible on a primary ground; `garden-rule-light` keeps the same left
edge and weight and ends at the berry.

**The desk gets a short one.** Two lines rather than five, no butterfly, no
sentence: a librarian with a queue is not reading an introduction, and vertical
space on the desk is what this whole shell exists to save. It is unmistakably
the same product and costs about thirty pixels.

**Two pages draw their own.** `/account` puts the reader's avatar inside the
band, because that is the one page whose heading is a person. A book's page
puts the shelf, the title and the author in it, and keeps the jacket, the
rating, the badges and the age note in the column below — the title moved out
from beside the cover so the page opens the way the rest of the library does.

### What did not change

The palette. The type. The paper ground the bands sit on. The desk's density
from `sm` up. The 44px floor under every door. The `auth-panel` itself, which
keeps its brighter leaf because the room it lights is tall.

## ADR-071 — The band is the front door's light, not the sign-in's

**Status:** accepted · **Date:** 2026-09-06 · **Reverses the colour of:** ADR-070

ADR-070 gave every page a band and drew it in the sign-in room's deep primary,
lit berry and leaf, white type on it. The library's owner looked at the result
and chose the other direction: the **home page's** light everywhere instead.

They were right, and the reason is worth writing down rather than filing as a
preference.

**A room is a moment; a page is a place.** The dark panel works on the sign-in
because a person is standing at a door about to go in, and it works on the
joining form because that is the same moment. It stops working when it is the
first thing at the top of every screen a family then lives in — a policy page, a
child's own card, a list of books. Thirty slabs of night is not a theme, it is a
mood applied indiscriminately, and it argued with the warm paper ground that the
entire rest of this system is built on.

The home page had the right answer all along: paper, lit. Gold high on the left,
the deep primary low on the right, ordinary ink on top. It is what a family sees
first and it is what the library looks like.

### The decision

**`.theme-band` is the home page's two lights on a white plate.** Stronger than
the hero's, because a band sits on white rather than on the ground and has to
read as a lit surface rather than as tinted air, and carrying the same paper
grain as the page ground so it is paper that has been lit rather than a white
rectangle with a wash on it.

**The band takes the page's ordinary ink**, and needs no palette of its own.
Measured on the darkest patch, where the two lights overlap:

| `#E0DABF` | ratio |
|---|---|
| `--color-ink` (heading) | 11.21:1 |
| `--color-ink-soft` (the sentence under it) | 5.64:1 |
| `--color-accent-ink` (eyebrow) | 6.03:1 |

A test asserts no band anywhere writes in white.

**`garden-rule` goes back to being itself.** `garden-rule-light` existed only
because leaf-to-primary is invisible on a primary ground. Nothing is drawn on
one any more, so it is deleted rather than left lying around.

**The dark room keeps the six doors it was built for** — sign in, forgotten
password, a new password, activation, confirmation, joining — and nothing else.
A test asserts that no page heading, desk heading or account page references
`auth-panel`.

### What did not change

Everything ADR-070 decided that was not a colour: that every page opens on a
band, that `PageHeading` *is* the band so no page is edited to get one, that the
desk's is two lines rather than five, that `/account` puts the reader's face in
it and a book's page puts its shelf, title and author in it.

## ADR-072 — Covers get thumbnails and are kept by the browser; children's photographs get neither

**Status:** accepted · **Date:** 2026-09-13 · **Amends:** the cover caching described in `DESIGN_SYSTEM.md` (ETag + `no-cache`)

### Why this was needed

Vercel's Hobby plan gives the whole team 10 GB of Fast Origin Transfer a month,
and going over pauses **every** project on the team, not just this one. On
2026-09-13 the team was at 100%, and this project was 8.24 GB of it (80%).

The cause was covers. Every cover is served by `/api/media/[id]`, a Node
function that reads the bytes from the private Blob store on each request. Two
things made that expensive:

- **Every size got the full picture.** A cover is kept at 100 KB–1 MB so a book's
  own page can show it half a screen wide. The same bytes went into a 44×66 px
  desk row and a catalogue card. A list page of twenty books was twenty full
  jackets. On a real 1,038,600 B cover, a 218×320 WebP is 14,338 B.
- **Nothing was ever kept.** Covers were `private, no-cache, must-revalidate` with
  an ETag. The 304 worked (verified on production), but every view still called
  the function, and every browser's first view still sent the whole jacket.

Production when this was decided: 286 covers, 141 MB; 9 child photographs,
2.9 MB; no uploaded logo; catalogue visibility PUBLIC.

### The decision

**1. Every cover gets a thumbnail at upload, made in the librarian's browser.**
The cover picker already re-encodes each cover on the device
(`image-downscale.ts`). It now also makes a 320 px copy on a canvas — WebP at 0.72,
or JPEG where the browser cannot encode WebP — and uploads it as a second file.
The server treats it like any upload: magic-byte check, executable refusal,
metadata strip, and a 64 KB cap. A thumbnail that fails any check is dropped,
never refused: the cover still saves. It is its own object under its own key,
recorded in four nullable `thumb_*` columns on the cover's `media_object` row,
all set or all null. `purgeScheduledMedia` deletes it with the cover, so a
thumbnail never outlives its jacket.

The first version made the thumbnail on the server with `sharp`. It was deployed
and then reversed the same day, for two reasons. It grew every deployment's
function bundle from 36.3 MB to 52.8 MB, on a team whose Functions Storage stood
at 9.74 GB of 10. And it had the server decode uploaded pixels, which this
application had deliberately never done (see `stripImageMetadata`). `sharp` is now
a devDependency, reachable only from `src/server/lib/cover-thumbnail-sharp.ts`, and
`tests/unit/runtime-imports.test.ts` fails if anything deployable imports it.

Existing covers get theirs from `npm run thumbnails:backfill`, which uses `sharp`
on a person's machine. It is a dry run unless given `--write`, never touches an
original, and does nothing on a second run. It reads every original once, so on a
Hobby team it belongs just after a usage period resets, not at the end of one.

**2. `/api/media/[id]/thumb` serves it.** It calls the same
`getAuthorizedMedia(id)` on the same id; the variant only chooses which bytes are
read once the answer is yes. Every refusal is the same empty 404 as the original
route's. With no thumbnail it serves the original. For anything that is not a
book cover it refuses. `BookCover` and `CoverThumbnail` fetch the thumbnail by
default; a book's own page, the admin edit page and the enlarge dialog ask for
the original.

**3. Caching is decided per purpose in one table**, `MEDIA_CACHE_CONTROL` in
`src/server/lib/uploads.ts`, read by a response builder both routes share:

| Purpose | `Cache-Control` |
|---|---|
| `child_photo` | `private, no-store, max-age=0, must-revalidate` — unchanged |
| `book_cover` (original and thumbnail) | `private, max-age=31536000, immutable` |
| `branding` | `public, max-age=86400, s-maxage=31536000, immutable` |

An unrecognised purpose gets the child-photograph policy, never the logo's.

**One exception, found on production the same day.** When `/thumb` has no
thumbnail yet it serves the original, and that answer changes once a thumbnail
is made. The first deploy sent it `immutable`. A browser that opened the
catalogue before the backfill ran kept each full original under its `/thumb` URL
for a year (measured: 24 covers, 629 KB average, all from disk cache). That
fallback is now `private, no-cache` with the ETag
(`MEDIA_THUMB_FALLBACK_CACHE_CONTROL`). Thumbnail URLs carry
`?v=COVER_THUMB_URL_VERSION`, bumped to 2, so the browsers already holding
originals fetch the real thumbnail once.

`immutable` is safe only because **an object's bytes never change under its id**.
This was checked before relying on it: every upload mints a new id and a random
storage key, every update to a media row touches only `pendingDeletionAt` or
`deleteAttempts`, and replacing a cover creates a new object and schedules the
old one for deletion. A new cover is a new URL, so there is nothing to purge.

**4. `robots.txt`** disallows `/api/`, `/desk`, `/admin`, `/account`, `/my-*`,
`/verify`, `/reset`, `/activate` and `/dev`. The pages were already `noindex`, but a
crawler has to download a page, and its covers, to find that out.

### Why covers are not CDN-cached

A CDN keys on the URL, not on who is signed in. The first signed-in member to
load a member-only cover would put it in the shared cache, and the next
signed-out visitor to ask for that URL would get it without the authorization
check ever running. `private` keeps covers in the viewer's own browser, where
that viewer has already been allowed to see them.

The catalogue is PUBLIC today, so right now that leak would expose nothing.
It is still not done, because turning the catalogue back to MEMBER_ONLY is one
setting, and a year of `s-maxage` would quietly defeat it. If the library decides
the shelf stays public for good, CDN-caching covers is a sound follow-up. It
would need the cache purged whenever `catalogue_visibility` changes, and the
donor-page exception re-examined, and it is the owner's call, not a default.

The logo is different: it is public by definition, the route sets no cookie, and
a signed-out request for it is the normal case. So it may sit in the CDN.

What `private, immutable` does give up: a browser that loaded a cover while the
catalogue was public keeps its own copy if the catalogue is later made
member-only. That is a copy of something that same person was already shown, on
their own device, and it cannot travel to anyone else.

### Why children's photographs are excluded from both

**No thumbnail.** A derived copy of a child's photograph is new personal data. It
would need to be found and erased by the retention jobs, by account closure and
by photo removal, each of which was written against exactly one object per
photograph. Getting any of those wrong would leave a child's face in storage
after the family was told it was gone. The saving would be about 3 MB across the
whole library. So the schema refuses it outright
(`media_object_thumb_only_for_covers`), the thumbnail route refuses it, and a
database test tries to write one directly and expects the database to say no. If
smaller child photographs are ever wanted, that is its own decision with its own
erasure design.

**No new caching.** A child's photograph keeps `private, no-store`, so it is
never written to a shared family device's disk. It is not on
`MEDIA_MAY_REVALIDATE` and gets no ETag. A database test calls the real route
handler and asserts its response headers byte for byte against what they were
before this change.

### What did not change

`getAuthorizedMedia`'s decision logic, `catalogue_visibility`, the donor-page
cover exception, the storage posture (everything still PRIVATE in one private
Blob store, ADR-036), the rule that no stored object has a public or signed URL,
and the refusal to route covers through `next/image`.

## ADR-073 — Links do not prefetch

**Status:** accepted · **Date:** 2026-09-13 · **Follows:** ADR-072

Next's `<Link>` prefetches every link that comes into view. On static pages
that costs nothing. Here every page is dynamic, because the site and staff shells
read the session to draw the header, so each prefetch is a full server render:
a function invocation, an edge request and Active CPU, for a page nobody opened.

Measured on production after ADR-072:

- One view of `/rules` fired **15 prefetch requests to 8 routes**.
- Over twelve hours, every nav destination showed about **350 invocations,
  0% cached**. `/`, `/books`, `/rules`, `/faq`, `/donors` and `/how-to-join`
  matched `/desk`, `/desk/members` and `/desk/registrations` almost exactly.
  Vercel's bot classification found no bots. The traffic was the nav being
  prefetched on each page view, largely from a day of bulk cataloguing in the
  admin screens.
- A catalogue page of 24 book cards prefetches 24 book pages on top.

On the way back to Hobby, Edge Requests (1M a month across the whole team)
and Function Invocations are the limits this spends.

### The decision

`src/components/ui/app-link.tsx` wraps `next/link` with `prefetch` defaulting to
`false`, and every file imports `Link` from there. Nothing else in the JSX
changed. A link that is worth prefetching can still pass `prefetch`.
`tests/unit/app-link.test.ts` fails if any file imports `next/link` directly.

### The trade

A click now waits for its page to render instead of finding it ready. These
pages render in about 15 ms and reach first byte in about 300 ms, so a visitor
sees a short pause rather than an empty screen. One render per click instead of
sixteen per page view is the better bargain for a community library.

### Not done, and why

Serving public pages from the CDN would save more, but it needs two things this
change does not attempt. The header would have to stop reading the session
during the server render, so the "Sign in" and "My books" links would move to the
client. And the per-response CSP nonce would need a static-page alternative.
The second is a security change, and it would need its own ADR.

## ADR-074 — A review pass: close the doors that were ajar, and help a child choose

**Status:** accepted · **Date:** 2026-09-22 · **Follows:** ADR-073

The owner asked for the whole portal to be reviewed for security, speed and
usefulness. What was found and changed, in order of severity.

### Security

- **Next.js 16.3.1 → 16.3.6.** 16.3.1 carried a critical advisory: remote code
  execution through the image optimisation API with AVIF input (fixed in
  16.3.3). `eslint-config-next` follows it.
- **The image optimiser allowed every public Blob store on Vercel.**
  `images.remotePatterns` named `*.public.blob.vercel-storage.com`, which is not
  our store but anybody's. Verified on production before the change: a made-up
  store's URL was fetched (upstream 404) where `example.com` was refused (400).
  Anybody could have had this domain resize and serve their own picture, billed
  to us, under the library's name — and the advisory above ran through that
  door. Every stored image here is private and served by `/api/media`, so the
  list is now empty, `localPatterns` names only `/brand/**` and `/api/media/**`,
  and the page CSP's `img-src` lost the same wildcard. `tests/unit/image-hosts.test.ts`
  pins all three.
- **The sign-in `next=` check was an open redirect.** It accepted anything that
  started with one slash and not two. Browsers read a backslash as a slash and
  drop tabs and newlines, so `/\evil.example` and `/\t/evil.example` passed the
  check and left the site right after a password had been typed.
  `safeNextPath` in `src/lib/sign-in.ts` refuses backslashes and control
  characters, then resolves the value against a throwaway origin and keeps it
  only if it is still on that origin.
- **Nodemailer 9.0.5 → 9.1.1** (one high and three moderate advisories on
  address parsing), and `deepmerge-ts` is overridden to 8.x under the Prisma CLI.
  `npm audit --omit=dev` now reports **0 vulnerabilities**. sharp, a dev
  dependency only (ADR-072), moved to 0.35.4 for the libheif advisories.

### Speed

- **The display face went from 118 KB to 60 KB.** Google serves Fraunces with
  all four axes. These pages only ever use SOFT 40, WONK 1 and weights 400–700,
  so `src/app/fonts/fraunces-display.woff2` is the same Latin subset with SOFT
  and WONK fixed and weight cut to that range (fontTools' instancer; the font is
  OFL-1.1). `opsz` stays live. It was the largest single file on a first visit,
  and it is preloaded.
  One visible difference: display text outside h1–h4 used to render at SOFT 0,
  because only headings set the axis. It now has the same soft terminals as
  the headings.

### Helping a child choose

- **"Only books on the shelf right now"** on `/books` (`?here=1`). A book that
  is out cannot be asked for, so this is the question a child picking for this
  week's visit is actually asking. The reader's service maps it to AVAILABLE
  only; a reader's query still cannot name a status of its own, and a test
  proves that handing `status` to `browseCatalogue` does nothing.
- **"More by this author" and "More from this shelf"** on every book page
  (`listRelatedBooks`). One card per work, preferring a copy that is on the
  shelf; the same public card the catalogue shows, with no donor, borrower or
  date; gated by `requireCatalogueAccess` like the page itself. "Unknown",
  "Anonymous" and similar never match each other (`isNamedAuthor`). An
  "Everything by …" button searches the catalogue for the first named author.
- **Add to home screen.** `src/app/manifest.ts` plus 192 and 512 px icons made
  from the packaged mark. Name from branding. Revalidated daily rather than
  rendered per request, because browsers ask for it as pages load. No service
  worker: an offline copy of "is it on the shelf" would be a wrong answer kept
  on the phone.

### Not done here, and why

- **Two-step sign-in for staff** and **automatic encrypted backups** both need a
  production database change or an account secret. Those are the owner's
  decisions, so they are proposed, not shipped.

## ADR-075 — A guide with a picture of every screen, taken from a practice library

**Status:** accepted · **Date:** 2026-09-26 · **Follows:** ADR-074

The owner asked for a user manual for readers, public, reachable from the
front page, step by step with screenshots of every transaction — for children
and for the parents helping them.

### The decision

`/guide` ("How to use" in the menu, a link under the front page's sign-in
button and a button under "How our library works"). Eleven parts, 30 steps,
from joining to giving books: signing in, forgotten password, searching,
asking for a book, collecting, keeping longer, telling the library a book is
coming back, the notice board, readers of the month, AI suggestions, the AI
Librarian, stars and reviews, the card, details, password and signing out.

- **Content is data** (`src/lib/reader-guide.ts`), rendered by
  `src/app/guide/page.tsx`. Button names are quoted exactly as the screens
  print them, so a child can match the words.
- **No typed numbers or names.** The loan period, borrowing limit, room and
  card-number format come from settings, like /rules and /faq.
- **Public and data-free.** The page reads only the library's settings — no
  session, no reader, no book.

### Where the pictures come from

Not the live site. A signed-in screenshot of production would put a real
child's name, card and books on a public page. The 30 pictures in
`public/guide/` were taken from a local copy of this software running on a
fresh database (`library_guide`): the demo seed's nine books, eight more
well-known titles, and "Demo Reader". The flows in them were done for real
through the app — asked for, given out by a dev librarian, kept longer,
announced for return, rated — so every state shown is one the software
actually produces. The page says so at the top.

They are 780 px wide (a 390 px phone at 2×), WebP at quality 78, 1.2 MB in
total, every one `loading="lazy"`. Static files, so they cost no function time.

`tests/unit/reader-guide.test.ts` fails if a picture is missing, if its stored
size differs from what the page draws, if a file ships that the guide does not
use, if a number from settings is typed into the copy, if the page starts
asking for a session, or if it leaves the menu.

### Re-taking the pictures

When a screen changes enough that its picture misleads, re-take it the same
way: a local database seeded as above, the app driven through Chrome at
390 × 844, crop to the part the step is about, convert to WebP, update the
width and height in `reader-guide.ts`. The test will say which ones disagree.

---

## ADR-076 — The library writes as its own Gmail, and says more to families

**Date:** 28 October 2026. **Owner's request.**

### What changed

1. **Sender.** All mail — activation, password reset, reminders, everything —
   now goes out as `manajardinchildrenlibrary@gmail.com`, through Gmail's own
   SMTP servers (`EMAIL_PROVIDER=smtp`, `smtp.gmail.com:465`, a Google App
   Password). Replies go to the same address: `EMAIL_REPLY_TO` if set,
   otherwise `library_settings.contact_email`, which is set to it too.
   Brevo stays wired as a fallback; switching back is one variable.
   *Why not Brevo with a Gmail From:* a @gmail.com From sent by any other
   server is not signed by Google, so Gmail flags or junks it — the same
   alignment problem §5 of EMAIL.md describes. Sending through Gmail itself is
   the only way to be that address honestly. Limit ~500 messages a day.
2. **Welcome email.** `activation` is now the family's welcome: sign-in ID
   (card number) in a box, the set-up button first, then first sign-in,
   borrowing, keeping longer and returning, four screenshots, and links to
   the guide, catalogue, My books, card, rules and questions. Screenshots are
   JPEG copies of guide pictures in `public/email/` (WebP does not draw in
   every mail client), versioned and `immutable` for Gmail's image proxy.
3. **Borrowing thank-you** (`loan_issued`). Sent after a loan commits, from
   both paths — the desk's issue and approving a child's ask — through
   `notifyLoanIssued`, which never throws. Shows the cover, the return date,
   any other book already at home, and "Happy Reading!".
4. **Reminder schedule.** A week before the due date, the day before, then
   every 7th day after it (7, 14, 21 …) until the book comes back. The first
   two are `overdue_reminder_offsets` (default now `[-7, -1]`; migration
   `20261028120000` moves libraries still on the old default). The weekly part
   is code, `isReminderOccurrence`. Books for one child due the same day go in
   one message; each loan keeps its own claim. Overdue mail asks the family to
   contact the librarian about any problem — and still names no consequence.
5. **Covers in mail.** A cover is behind an authorization check, so an inbox
   cannot fetch it by URL. It travels inside the message as an inline (`cid:`)
   attachment, read by `readBookCoverForEmail` — BOOK_COVER only, thumbnail
   preferred, nothing over 300 KB. Only transports that declare
   `supportsInlineImages` (SMTP, capture) carry them; the others send the card
   without a picture rather than a broken one.

### What did not change

No password in any message; the only secret is a single-use link. Reminders
are still off until a Super Admin turns them on at `/admin/settings`. The
"nothing to pay" line in the old reminder was removed: it was a promise, and
the library publishes none (see the consequences policy).



## ADR-077 — Anonymous usage counts and the /report page

**Status:** accepted, 28 November 2026.

### Why

The library's traffic grew and the owner wanted to see which parts are used,
from where, and how many people a day, for the last 90 days. Vercel's own
analytics are not readable from here and say nothing about features, and a
third-party tracker is ruled out by the privacy notice and the CSP.

### What

1. **Counting.** A tiny client component (`UsageBeacon`) sends the path to
   `POST /api/usage/hit` on each page view. Only a name from `FEATURE_LABELS`
   is ever stored: `featureForPath` looks at the first path segment, so ids,
   card numbers and tokens in later segments never reach a table. Robots are
   dropped; browsers sending Do Not Track or Global Privacy Control are not
   counted.
2. **Place.** From the host's request headers (`x-vercel-ip-country`,
   `-country-region`, `-city`), never from the page. For India the region is the
   state code, mapped to a name when reported.
3. **Tables.** `usage_daily` (day, feature, place, hits) and `usage_visitor`
   (day, scrambled device, feature, place). The scrambled device is an HMAC of
   day + connection + browser keyed with `AUTH_SECRET`: it changes at midnight,
   cannot be followed across days and cannot be turned back into an address.
   No address, cookie, account or user agent is stored.
4. **Retention.** 90 days, pruned by the daily job (`pruneOldUsage`).
5. **/report.** One shared password in `REPORT_PASSWORD`. Unset means the page
   is closed to everyone. The cookie is a signed expiry bound to the password,
   so changing the password ends every session. Wrong guesses are throttled
   (5 per 15 minutes per address). Charts are plain SVG, each with a table view
   and CSV download. Not indexed, not linked.
6. **Disclosure.** The privacy notice no longer says "no analytics"; it says no
   third-party analytics and has an "Anonymous visit counts" section.

### Limits

Counting started when this shipped; earlier traffic cannot be recovered. City is
from the connection's address, so mobile users may show the provider's hub. A
user is one device on one day, not one person. Anyone can inflate a count by
calling the endpoint; it is a gauge, not an audit.

## ADR-078: Let the CDN keep the public information pages (2026-12-01)

**Context.** On the Hobby plan the dashboard showed the library using about 20 minutes of Fluid Active CPU in 30 days (about 9% of the team's 4 hours) with almost no real visitors. Every page renders per request, so each stray request, bot or visit wakes a cold function.

**Decision.** `src/proxy.ts` marks `/faq`, `/guide`, `/how-to-join`, `/rules`, `/terms`, `/privacy` and `/contact` with `Vercel-CDN-Cache-Control: public, s-maxage=3600, stale-while-revalidate=86400`, only for an anonymous GET. A response to a signed-in visitor is never marked cacheable.

**Consequences.** Repeat requests for these pages cost no function time. A signed-in visitor may see the signed-out header on these pages for up to an hour after a cached copy exists. Pages that show anything about a person (`/`, `/books`, `/my-books`, `/account`) are not cached.
