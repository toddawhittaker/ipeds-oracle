# Changelog

Notable changes per release. The same text is published as the body of each
[GitHub Release](https://github.com/toddawhittaker/ipeds-oracle/releases) —
that's what the in-app "update available" banner links to.

Written **at tag time**, not per PR: seed it from
`git log --oneline <previous-tag>..HEAD` and curate. Per-PR upkeep would be one
more hand-maintained list to drift, and the commit history already holds the
detail.

---

## v0.6.6

A maintenance release. It changes no application code: it updates the
libraries the image ships with and the tools that build and test it. One of
those updates clears a batch of published vulnerabilities, but none of them
can be reached from outside a running deployment, so upgrade at your next
convenient window; nothing here is urgent.

### Why this release

- **filelock 4.7.0** (from 4.2.4) clears 30 published advisories, all rated
  low. filelock is in the image only because `huggingface-hub` uses it to lock
  the embedding-model download cache. Every advisory needs another local user
  who can plant or remove lock files in a shared directory, which a
  single-user container does not have, and none of them can be triggered over
  the network.
- **es-toolkit 1.54.0** (from 1.49.0) fixes a high-rated advisory
  (GHSA-mc5p-3gj7-h877) in its `template` function. es-toolkit ships in the
  web frontend because the charts library, recharts, uses it, but recharts
  never calls `template`, so the flawed code was never in the browser bundle.

### Read this before upgrading

- **No schema change.** `app.db` stays at migration 39, so this upgrades and
  rolls back cleanly to v0.6.5.
- **Tagging wipes the answer cache once.** `APP_VERSION` is the cache's version
  key, so the first boot answers repeat questions fresh instead of instantly.
  Expected, one time, no action.

### What else changed

- **Server libraries, routine:** joserfc 1.8.0, mcp 2.4.0 and pydantic 2.14.4
  (with pydantic-core 2.50.5). None of them fixes a published vulnerability.
- **Web frontend, routine:** react-router 8.5.5 and sql-formatter 15.10.1, and
  rebuilt with Vite 8.4.4.
- **One advisory is waiting on an upstream fix.** pillow 13.0.0, which
  arrives through the embedding library, has a moderate advisory
  (GHSA-rr9w-vmjp-9cg9, a crash in `ImageMath` division) published on
  2026-12-22 with no fixed release yet. The app never imports pillow, so the
  dependency audit ignores that one advisory until pillow ships a fix.
- **Build-time tooling only, not in the published image:** semver 6.3.2
  (fixes a moderate advisory under the code linter), Playwright 1.66.1 with
  its matching CI container, TypeScript 7.1.2, ESLint 10.17.0, jsdom 31.3.0,
  ruff 0.17.7, coverage 7.18.0 and CodeQL action 4.39.7.

## v0.6.5

An accessibility and maintenance release. Its one change you can notice is for
people who use speech-input software or a screen reader: four controls now
have spoken names that match the text drawn on screen. Everything else is
routine library updates. Upgrade at your next convenient window; nothing here
is urgent.

### Why this release

- **Voice control could not reliably name four controls.** Speech-input users
  activate a control by saying what they see on it (WCAG 2.5.3, Label in
  Name). On four controls, what was drawn did not match the control's
  accessible name, so saying it could fail:
  - The table pager's **Previous** button showed "Prev". It now shows
    "‹ Previous".
  - The **IPEDS Oracle** brand link was read as "IPEDSOracle". It now has
    real spaces.
  - The **Admin tabs** with a count badge were read as "Users3" or
    "Skills99+". Their names now repeat the badge, for example
    "Skills, 99+ awaiting attention".
  - The **account menu** button showed your initials but its name didn't
    start with them. It now does ("JD, account menu, …"), and the count
    badge beside it still opens the menu when clicked.
- **Our accessibility test gate is current again.** v0.6.4 had to hold the
  axe-core checker at 4.13 because 4.14 turned on the rule that found the
  problems above. With them fixed, the checker is on 4.14, so later releases
  are tested against it.

### Read this before upgrading

- **No schema change.** `app.db` stays at migration 39, so this upgrades and
  rolls back cleanly to v0.6.4.
- **Tagging wipes the answer cache once.** `APP_VERSION` is the cache's version
  key, so the first boot answers repeat questions fresh instead of instantly.
  Expected, one time, no action.

### What else changed

- **Server libraries, routine:** email-validator 2.4.0, numpy 2.5.5,
  python-multipart 0.0.34 and resend 2.56.3. None of them fixes a published
  vulnerability.
- **Web frontend, routine:** rebuilt with Vite 8.4 and react-router 8.5.3 and
  recharts 3.11.3.
- **Build-time tooling only:** cross-spawn 7.1.2 and minimatch 11.0.10 fix one
  critical, two high and one low advisory (Dependabot alerts #28–#31). They
  come in only through the code linter and are not in the published image;
  the critical and high ones affect Windows only. You'll see them closed on
  the repository's Security tab, but they never reached a running
  deployment.

## v0.6.4

A security release. It changes no application code: it updates libraries the
image ships with that had published vulnerabilities. Upgrade when you can.

### Read this before upgrading

- **No schema change.** `app.db` stays at migration 39, so this upgrades and
  rolls back cleanly to v0.6.3.
- **Tagging wipes the answer cache once.** `APP_VERSION` is the cache's version
  key, so the first boot answers repeat questions fresh instead of instantly.
  Expected, one time, no action.

### What was patched

- **joserfc 1.7.7** (from 1.7.5), which checks single sign-on (OIDC) tokens.
  One advisory: an oversized token was copied into memory in full before the
  size check rejected it.
- **pyasn1 0.6.5** (from 0.6.4). Four advisories, each a way for crafted input
  to use excessive CPU while decoding. It arrives with the LDAP library, so the
  input it decodes comes from your directory server.
- **opentelemetry-api 1.45.2** (from 1.45.1). One advisory: a crafted
  `traceparent` header value could make its parser use excessive CPU. The app
  does not call it itself; it arrives with the MCP library.
- **dnspython 2.9.2** (from 2.9.0). One advisory, in its zone-file parser,
  which this app does not use; it arrives with the email-address validator.
- **Routine updates** since v0.6.3: cryptography 50.0.2, numpy 2.5.4 and
  resend 2.50.1 on the server, and react 19.3.1, react-router 8.5.2,
  recharts 3.11 and sql-formatter 15.10 in the web frontend, which was rebuilt
  with Vite 8.3.8.

## v0.6.3

A security release. It changes no application code: it updates the libraries
the image ships with, because several of them had published vulnerabilities.
Upgrade when you can.

### Read this before upgrading

- **No schema change.** `app.db` stays at migration 39, so this upgrades and
  rolls back cleanly to v0.6.2.
- **Tagging wipes the answer cache once.** `APP_VERSION` is the cache's version
  key, so the first boot answers repeat questions fresh instead of instantly.
  Expected, one time, no action.
- **Saved skills and lessons keep working.** The embedding library moved from
  fastembed 0.8.0 to 0.9.1, and it produces identical vectors for the model
  this app uses, so nothing needs re-embedding.

### What was patched

- **authlib 1.9.1** (from 1.8.0), which handles single sign-on (OIDC). Six
  advisories.
- **PyJWT 2.15.1** (from 2.13.0). One advisory is rated high: a token signed
  with an empty key could be accepted as valid. The app does not call PyJWT
  itself; it arrives with the MCP library.
- **Pillow 13.0.0** (from 12.3.0). The app does not use it for any user input;
  it arrives with the embedding library, which is why fastembed moved to 0.9.1.
- **urllib3 2.8.0, certifi 2026.10.23, dnspython 2.9.0, filelock 4.2.4 and
  opentelemetry-api 1.45.1**, each for a published advisory.
- **The web frontend** was rebuilt with patched build tools (Vite 8.3.5). It
  also picks up the earlier routine updates since v0.6.2, among them
  react-router 8.4, uvicorn 0.54.0 and resend 2.48.0.

### About the Brotli vulnerability

CVE-2026-111497, a heap overflow in the Brotli decompressor, does not affect
this app. Nothing in it decompresses Brotli data from users or the network.
Pillow still bundles an affected copy (no fixed Pillow has been released), but
Pillow uses it only to read WOFF2 fonts, which this app never does. Your host's
own Brotli library is your operating system's to patch.

---

## v0.6.2

One fix, for administrators who run the Imports tab behind an outbound proxy.
A live integrate failed because an egress proxy closed the NCES download after
the connection opened, and the job report blamed NCES, saying the year "may
have been moved or withdrawn". It had not been. The wording sent the wrong team
looking, and the catalog kept listing the year as available because its
lightweight probes passed through the same proxy.

### Read this before upgrading

- **No schema change.** `app.db` stays at migration 39, so this upgrades and
  rolls back cleanly to v0.6.1.
- **Tagging wipes the answer cache once.** `APP_VERSION` is the cache's version
  key, so the first boot answers repeat questions fresh instead of instantly.
  Expected, one time, no action.
- **The catalog now makes one small outbound request to NCES on every load.**
  It fetches a single byte of a fixed zip file to prove downloads work. If your
  proxy logs egress, that is the new entry.

### The job report says what actually failed

A failed fetch is now classified before it is reported. Only a genuine missing
release, an HTTP 404 from NCES, gets the "moved or withdrawn" wording. A
network failure of any kind, including a proxy error or a connection closed
with no response, tells you to check the outbound proxy or firewall. Other
HTTP errors and unexpected failures are named as such. The exception text
itself stays in the server log, not the report.

### Downloads are checked before a job starts

Loading the Imports tab now performs a real ranged download of one byte from
NCES, uncached, with its own ten-second timeout, and requires a non-empty body.
If that fails, the tab shows an alert above the catalog before any job can be
started, and blames the network only when the failure is network-shaped. The
HEAD probes that populate the catalog were not enough: a proxy that accepts a
connection and then drops the body passes them.

`docs/ADMIN.md` describes the classification and the probe; `docs/ADMIN_GUIDE.md`
has the administrator's view.

---

## v0.6.1

A small release with one fix that matters if your model reasons. A deployment
on a gpt-5-class model behind a LiteLLM proxy was refusing every question with
`temperature=0.0 while reasoning is active. Only temperature=1 is supported`;
that is gone. The rest is sign-in logging, a password field convenience, and
the dependency queue.

### Read this before upgrading

- **`LLM_TEMPERATURE` is now blank by default, and blank sends no temperature
  at all.** That is what reasoning models require, and it is the fix above.
  If you run a plain, non-reasoning model and relied on the old default of `0`
  for deterministic SQL, set `LLM_TEMPERATURE=0` in `.env` explicitly. The
  README's Self-hosting table has the row.
- **Tagging wipes the answer cache once.** `APP_VERSION` is the cache's version
  key, so the first boot answers repeat questions fresh instead of instantly.
  Expected, one time, no action.
- **No schema change.** `app.db` stays at migration 39, so this upgrades and
  rolls back cleanly to v0.6.0. (v0.6.0's own no-rollback note still applies
  below it.)

### The temperature the model would not accept

The app sent `temperature` on every request: the agent loop from the setting,
and four short probe calls from a hard-coded `0.0`, so an environment override
alone could not have fixed it. All six call sites now read the one setting, and
when it is unset the key is left out of the request body entirely. Absent, not
null: those models treat a JSON null as still set.

### Who tried to sign in, and from where

Every OpenID Connect and LDAP refusal in the server log now names the client IP
beside the reason, so an operator grepping for a password-guessing or replayed
callback source finds it in one line. The address comes from the same
proxy-aware helper the rate limiter uses, so it honours `TRUSTED_PROXY_COUNT`.
The reasons were already there; the address was not.

### The eye on the password box

The LDAP sign-in form has a show/hide toggle at the end of the password field.
It flips the field in place, so what you typed survives, it never submits the
form, and a screen reader hears one control changing state rather than two
trading places.

### Dependencies

react 19.3, vite 8.3, vitest 5 (no test changes needed), numpy 2.5.3,
cryptography 50.0.1, resend 2.44, ruff 0.16.7, codeql-action 4.38. Both
dependency lockfiles were regenerated in the same PRs that moved the floors;
`npm audit` and `pip-audit` are clean.

---

## v0.6.0

Sign-in is no longer only a magic link. A deployment can now hand authentication
to an **OpenID Connect provider** or an **LDAP directory**, so people use the
credentials they already have and offboarding happens where your institution
already does it.

### Read this before upgrading

- **Nothing changes unless you ask for it.** `AUTH_METHOD` defaults to
  `magic_link`, and an existing deployment that sets nothing behaves exactly as
  it did. The magic-link door is untouched.
- **⚠ This release cannot be rolled back.** Migrations 38 and 39 move `app.db`
  past what v0.5.2 understands, and migrations are forward-only — an older image
  refuses to start rather than write damage into your irreplaceable state. The
  app snapshots `app.db` before migrating (`app.db.pre-v37`); restoring that
  snapshot alongside the older image is the way back.
- **Tagging wipes the answer cache once.** `APP_VERSION` is the cache's version
  key, so the first boot answers repeat questions fresh instead of instantly.
  Expected, one time, no action.
- **Upgrading from before v0.4.0?** That release's one-time
  `sudo chown -R 10001:10001 ./srv-data` still applies.

### Choosing a sign-in method

`AUTH_METHOD` picks exactly one door — `magic_link`, `oidc` or `ldap` — and only
that one works. Under an identity provider the magic-link endpoints answer 404,
because otherwise anyone the provider had deactivated could still ask for an
email link and walk past your group policy and MFA.

If the method you asked for is not usable — an unknown value, a blank issuer, a
directory with no bind settings — the app **still starts**, serves the
magic-link door, and logs a CRITICAL naming the exact settings that are missing.
A typo in `.env` should not lock you out of the console you would fix it from.

The README's **Self-hosting → Sign-in method** section has a minimal `.env` for
each, and the redirect URI to register with your provider.

### ⚠ Both new methods auto-provision, and you should fence them

Anyone your provider or directory can authenticate gets an account here on their
first sign-in — the manual allowlist stops being the gate. On a tenant or a
campus directory that also holds students, alumni or contractors, that is
everyone. `OIDC_ALLOWED_DOMAINS` / `OIDC_REQUIRED_GROUP` and
`LDAP_ALLOWED_DOMAINS` / `LDAP_REQUIRED_GROUP_DN` are the fences. With none set
the app starts and logs a CRITICAL saying so on every boot.

Two things change for administrators under an identity provider:

- **Admin → Users becomes a record of who has signed in**, not a gate on who
  may. Adding somebody by hand grants nothing new.
- **Remove also blocks them.** Without that, removing someone would do nothing:
  their next sign-in would simply re-create the account. The **Blocked users**
  tab's unblock control is the undo.

Set `ADMIN_EMAILS` before the first boot. On an existing deployment switching to
an identity provider, promote your first SSO admin from an account that is
already an admin.

### If your provider is Entra ID

Set `OIDC_REQUIRED_GROUP` if the app is reachable by guest or personal accounts.
Entra lets those set their own `email` claim and sends no `email_verified`, so a
domain fence alone does not stop somebody claiming a colleague's address. The app
binds each account to the provider identity that first signed into it, which
stops that after the first sign-in; the group is what stops it before.

### The one where the password crosses the wire

LDAP is the only method that carries a password, and it is treated that way:
plain `ldap://` is refused unless you turn on StartTLS or set an explicit
opt-out that shouts on every boot, the directory's certificate is always
verified, referrals are never followed (the library default sends your service
account's password to whatever host a referral names), and every rejection —
wrong password, unknown user, missing group, blocked here, directory
unreachable — returns one identical message so the form cannot be used to
enumerate who exists.

### Notes for the curious

Three of the bugs fixed before release were found by standing a real provider up
rather than by any test: a strict endpoint check that rejected Google Workspace
outright, a float timeout that `ldap3` refuses so no directory bind could ever
have succeeded, and a local provider the app would not talk to. `compose.test.yaml`
now stands up a Keycloak and an OpenLDAP so the next person can check the same
things. `docs/AUTH_AND_SECURITY.md` has the full reasoning.

---

## v0.5.2

A hotfix. One live bug is gone — the answer that streamed to completion and
then wasn't there — and the one admin table that still forced the whole page
to scroll sideways on a narrow window now scrolls in place like the others.

### Read this before upgrading

- **Tagging wipes the answer cache once.** `APP_VERSION` is the cache's version
  key, so the first boot on a new release clears it and repeat questions are
  answered fresh instead of returning instantly. Expected, one time, no action.
- **No schema change.** `app.db` stays at migration 37, so this upgrades and
  rolls back cleanly.
- **Upgrading from before v0.4.0?** That release's one-time
  `sudo chown -R 10001:10001 ./srv-data` still applies.

### The answer that vanished

Ask a question in a brand-new chat and, under the right history, the spinner
stopped on a blank thread — the answer was saved, and clicking away and back
proved it, but the screen you were watching never showed it. The window opened
whenever you had once left a conversation while its question was still running:
that left a reload counter stale, so the jump from `/` to the new chat's URL
triggered a refetch *while the answer was still streaming*. Nothing is saved
until a stream finishes, so the refetch returned an empty list and quietly
wiped the very turn being written to the screen.

Two guards close it, each pinned by its own end-to-end test: the counter is
synced when a new chat gets its id, and the loader now keeps any still-live
turn a refetch didn't return, whatever the timing. The same wipe was the root
cause of a "completion order matters" oddity patched around in July; both are
gone at the source. One accepted trade, noted in the code: in a narrow race a
just-finished turn can show twice until the next load — a transient duplicate
beats any path that loses your answer.

### Recent jobs scrolls in place

v0.5.0 gave every admin table its own horizontal scroll region on narrow
windows — except Admin → Imports' **Recent jobs**, which had been measured as
fitting. It was measured empty. With any real row in it (an IPEDS zip filename
is one unbreakable token), reaching the Status column dragged the page heading
and section nav off-screen with it. It now scrolls inside its own region,
keyboard-reachable, and the test that guards it is required to see actual rows
— the empty-table blind spot that hid this is what the test now forbids
([WCAG 1.4.10](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html)).

### Also

- Routine dependency updates: `numpy`, `uvicorn`, and `resend` floors moved in
  the backend, `ruff` and the frontend dev-dependency group bumped, and the
  CodeQL action updated. The frontend audits at zero before and after.

### For developers

- The table scroll-region wrapper is now one component, `src/TableScroll.jsx`,
  instead of three hand-rolled copies — copying it is how a keyboard-unreachable
  region shipped once already. `focusable` is an explicit prop a caller must
  answer; `DataTable` derives it as before, byte-identical output.
- `midstream-nav.spec.js` widens a 100ms timing margin to 600ms. It paces a
  mock's fixed delay, not a real race; CI's retries were hiding the flake from
  everyone except the local pre-push hook.

---

## v0.5.1

A tidy-up release. Nothing here changes how you ask a question — it makes three
things that were already there easier to read: search results now say *why* they
matched, Admin → Usage can tell the two doors onto the assistant apart, and every
form control has a border you can actually see.

### Read this before upgrading

- **Tagging wipes the answer cache once.** `APP_VERSION` is the cache's version
  key, so the first boot on a new release clears it and repeat questions are
  answered fresh instead of returning instantly. Expected, one time, no action.
- **No schema change.** `app.db` stays at migration 37, so this upgrades and
  rolls back cleanly.
- **Upgrading from before v0.4.0?** That release's one-time
  `sudo chown -R 10001:10001 ./srv-data` still applies.

### Search results explain themselves

The sidebar search reads message text, not just conversation names — which meant
a chat could appear in the results with nothing on screen saying why, and the
only way to find out was to open it. Each result now carries a line of the text
that matched, underneath the name. A chat that matched on its name alone has
nothing extra to show and doesn't get one.

The snippet puts the matched words near the front rather than in the middle,
which sounds like a detail and is the whole feature: a sidebar row shows about
forty characters, so a match centred in the quote lands past the ellipsis and
the word you searched for is the one thing you cannot see.

### Admin → Usage separates web traffic from MCP

`usage_log.source` has recorded which door a turn arrived by since v0.5.0, and
nothing read it — so the tab showed one blended total and a runaway script on the
MCP endpoint looked exactly like people using the app.

A **Source** filter (All / Web chat / MCP) now narrows the totals, the chart and
Top users together. If spend jumps, you can see which door it came through, and
if it was a key, Top users names whose it was so you can revoke it from
Admin → Keys without touching that person's web access.

Web chat means everything the MCP endpoint did not do, which includes all
activity from before the endpoint existed. Nothing lands in an "unknown" bucket,
so the two halves always add up to All.

### Controls you can see

Inputs, selects and outline buttons drew their border from the same near-invisible
hairline as table rules and panel edges — 1.33:1 against a panel in the light
theme, and as little as 1.14:1 in dark, against the 3:1 that
[WCAG 1.4.11](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)
asks for. On an empty text field that border is the only thing saying a control
is there at all.

Interactive controls now use their own colour, verified at 3:1 or better against
every surface they sit on in both themes. The soft hairlines stay soft: the rules
and edges around them identify nothing, and darkening those would have been a
redesign rather than a fix.

### Also

- The `nanoid` dependency moves off a HIGH advisory. It was dev-only and nothing
  in the app called it, but the frontend audits at zero and that is only a useful
  signal if it stays there.

### For developers

- **ESLint 9 → 10.** `eslint-plugin-react` has not published since April 2025 and
  its peer range is honest, not stale — ESLint 10 removes an API its React
  version detection calls. Two documented workarounds cover it (a pinned
  `settings.react.version` and one `overrides` entry), both marked to come out
  when the plugin ships a release that peers at ESLint 10.
- **Prettier is gone.** Nothing ever ran it: no CI job, no gate step, and
  `format:check` had never passed — it disagreed with 144 of the 169 files in its
  own globs, because the codebase is written compactly by hand. Removing it also
  re-enables `no-unexpected-multiline`, a real ASI check that
  `eslint-config-prettier` had been switching off for a formatter that never ran.
- **`e2e/contrast.js` gains `borderContrast()`**, measuring resolved pixels like
  its two neighbours. axe has no rule for 1.4.11, so control-boundary contrast is
  otherwise unchecked at any threshold.

---

## v0.5.0

The release that lets something other than a browser ask. IPEDS Oracle now
serves a **Model Context Protocol** endpoint, so Claude Code — or any MCP client
— can reach the same data, the same agent, and the same checked numbers the web
chat does, using a per-user API key instead of a session cookie. The web app
gains the two things that implies: a page to mint and manage your keys, and an
admin tab that shows every key in the deployment.

The other half of the release is smaller and more likely to be used daily: the
chat sidebar can now **search your history** — inside the conversations, not
just their names.

### Read this before upgrading

- **Tagging wipes the answer cache once.** `APP_VERSION` is the cache's version
  key, so the first boot on a new release clears it and repeat questions are
  answered fresh instead of returning instantly. Expected, one time, no action.
- **`app.db` moves to migration 37** (the `api_keys` table). As always, rolling
  *back* across a schema bump refuses to start — the `app.db.pre-vN` snapshot
  the upgrade writes is the escape hatch.
- **Upgrading from before v0.4.0?** That release's one-time
  `sudo chown -R 10001:10001 ./srv-data` still applies; the container runs as a
  non-root uid and Docker never chowns a bind mount.
- **Behind a reverse proxy, three things need attention** if you want MCP:
  forward `/mcp` (a proxy that forwards the whole site already does); give that
  path a **long read timeout**, because a single `ask` can run longer than
  nginx's 60-second default and would otherwise 504; and — new for everyone,
  MCP or not — **keep query strings out of your access log**, because the
  sidebar search sends its terms in the URL. The app scrubs its own log; a proxy
  writes to a file the app never touches. The README's HTTPS section has the
  nginx and Caddy specifics.
- **MCP needs a certificate the client trusts.** A browser can be told to accept
  a self-signed certificate; an MCP client library generally cannot.

### Ask from another tool

`POST /mcp` speaks Streamable HTTP and exposes the dataset tools directly, plus
an **`ask`** tool that runs the whole agent loop — question in, checked answer
out, with the chart returned as a declared field rather than JSON smuggled
through the prose.

A few things are deliberate, and are written up with their reasoning in
[docs/MCP.md](docs/MCP.md) because they are what a reader asks first:

- **Static bearer keys, not OAuth.** For a private deployment with a known user
  list, an authorization server is machinery without a job.
- **A key carries its owner's access in full**, with no per-key scopes. The way
  to take one back is to revoke it.
- **`ask` is stateless** — it writes no conversation and no messages. Spend is
  still recorded and still counts against that person's usual per-question
  limit, so one user's cost is capped whichever door they come through.
- **`ask` records no lesson.** The chat agent learns from its own mistakes via
  the critic; letting a key holder feed that queue would let them steer what an
  administrator is asked to review.

Every request is capped per key (`MCP_RATE_MAX_PER_KEY`, 60 per 60s), tool calls
are bounded to eight at a time so MCP traffic cannot starve the web app of
worker threads, and a call that cannot get a slot within thirty seconds is
**refused with a retry message** rather than queued indefinitely.

### API keys

Mint them from the account menu → **API keys**. Give a key a label, copy the
value **once** — nothing stores it and no later request can return it — and give
it to your client.

- **Ten live keys** per person. Revoked ones don't count.
- **Rename** a key in place if you typed the label in a hurry.
- **Revoking** stops any client using it immediately and can't be undone. The
  key then leaves your list; your administrator still sees it, which is what
  lets them answer later what a withdrawn key had access to.
- **Only the SHA-256 hash is stored**, so a dump of `app.db` mints nothing, and
  a key's owner leaving the allowlist kills their keys in the same transaction
  that ends their sessions.

Administrators get a **Keys** tab: every key with its owner and status, minting
on someone's behalf, and revoking one — or a whole selection at once, using the
same row-selection the Users tables have.

### Search your conversations

The box above the sidebar list searches your own history — your questions, the
assistant's answers, and the conversation titles. Every word has to appear
somewhere in the same chat, so `nursing 2023` finds the one where you asked
about nursing and 2023 came up two answers later; quote a phrase to keep it
together, and everything is matched literally, so `50%` looks for `50%`.

It searches your whole history and returns the hundred most recently updated
matches — not "search within the most recent hundred", which is the difference
between finding an old chat and not.

### Fixed

- The one-shot key reveal is **about copying**, not dismissing: it opens focused
  on a filled Copy button, holds "Copied" until you close it, and puts the value
  in a read-only field so a keyboard user can select it if the clipboard is
  refused.
- Admin → Logs got the same in-field search-clear control every other table has.
- Sorting the Keys table by "Last used" was a **no-op on every fresh
  deployment** — comparing two nulls yields NaN, which short-circuited the
  tiebreak.

### Security

- **`pragma_*` table-valued functions passed the SQL sandbox's keyword filter.**
  `_` is a word character, so the pattern that blocks `PRAGMA` never matched
  `pragma_database_list` — which returns the server's absolute path to the
  database — or `pragma_quick_check`, which reads the entire file. Read-only and
  no escape, but disclosure and I/O amplification, and it had been recorded as
  harmless on the narrower question of whether it could *write*.
- Search terms are **redacted from the application's access log**.
- The MCP endpoint is POST-only, its CSRF exemption is an exact path, and an
  unauthenticated request can never reach a tool handler.

### For developers

- **`CLAUDE.md` is now a 149-line process file with a stated ceiling**, and
  everything it used to explain about how subsystems work moved into `docs/`,
  one file per kind.
- **CI audits the shipped lockfile with `pip-audit`.** GitHub's dependency graph
  reads `requirements.txt` (floors, no versions) and does not recognise a
  `.lock` extension, so everything the image actually installs was
  transitive-only from its point of view and would never have raised an alert.
- **The local gate fails fast when `.venv` disagrees with the lockfile**, which
  is the difference between a confusing test failure and a one-line fix.
- The documentation screenshots are regenerated by one committed command, and
  now include the two new screens. One of them publishes the MCP endpoint the
  app prints for itself — which first came out as the capture harness's own dev
  port, so the run serves the page under a deployment-shaped hostname.

---

## v0.4.0

The hardening release. Nothing here changes what the app is for — it is seventy
commits of closing holes, most of them found by reading the code rather than by
anything going wrong in production. The container no longer runs as root, four
importer paths that could report the wrong outcome now report the right one, a
single SQL query can no longer exhaust the container's memory, and the two
"grounded" figures on Admin → Usage stopped crediting numbers they could not
actually verify.

The last stretch came from the other direction: sitting down and asking the app
twenty-nine real questions. **Its answers were right — every hero figure and
table cell checked against the database matched, on twenty-one of twenty-two
data answers.** The exception was the one that mattered most, because the
schema guide the app hands the model on every question stated a rule about IPEDS
award levels that is false, so the model wrote exactly the query it was told was
safe, double-counted, and shipped a wrong total wearing the ✓ verified mark. The
same pass turned up four cases where the verifier withheld its tick from a
number that was perfectly correct.

### Read this before upgrading

- **Run `sudo chown -R 10001:10001 ./srv-data` before you pull.** The container
  now runs as the numeric uid/gid **10001**, and Docker never chowns a bind
  mount for you. Skip this and the app **exits on first boot** rather than
  starting — printing the exact command and the uid it is running as. That is a
  startup check doing its job, not a broken release. If your host files must
  keep another owner, set `IPEDS_UID`/`IPEDS_GID` in `.env` instead.
- **`BIND_ADDR` now defaults to loopback.** `compose.yaml` publishes :8000 on
  `127.0.0.1` instead of `0.0.0.0`, because Docker inserts published ports into
  its own iptables chain that a host `ufw`/`firewalld` policy does **not**
  filter — so the old default was reachable from the network however the host
  firewall was set. If you reach the app directly by LAN address rather than
  through a proxy or tunnel, set `BIND_ADDR=0.0.0.0` explicitly.
- **Rolling back to v0.3.0 refuses to start.** `app.db` goes from schema 33 to
  36 in this release. To actually go back, restore the `app.db.pre-v33` snapshot
  the upgrade takes automatically, alongside the older image.
- **The first boot after upgrading clears the cached answers**, and logs how
  many it dropped. The app reuses a stored answer when someone asks a
  near-identical question again — but a cached answer is prose an *older* build
  wrote under an older schema guide, which this release proves can be wrong: the
  award-level fix below would otherwise never have reached anyone who had
  already asked. Nothing to do; the only effect is that the first person to ask
  each question after an upgrade waits for a full answer instead of an instant
  one.
- **Running the backup script inside the container needs `BACKUP_DIR`.** Its
  `--out-dir` defaults to a relative `backups/`, which uid 10001 cannot create.
  Set `BACKUP_DIR=/data/backups`. Running it on the host against the bind mount
  is unaffected. Likewise, if you override `EMBED_MODEL`, set
  `FASTEMBED_CACHE_PATH=/data/models` — the baked model cache is read-only.

### Numbers on Admin → Usage will move

Both of these are the meter getting more honest, not a regression.

- **Spend goes up, and may now show a `~`.** Every LLM call a turn causes is
  billed, not just the agent's — the topical guard (which runs on *every*
  question, including one the answer cache serves), the title call, and the
  feedback distiller were all invisible before. Pulling the other way,
  cached-prompt tokens are now priced at their own much lower rate, which took a
  measured estimate from 5.0× over the provider's real bill to about 1.5×. A
  tile whose window contains any estimated row is marked `~` and says how many.
- **Grounded figures and Grounded cells move in BOTH directions**, so a number
  either side of this upgrade is not comparable with the one before it. Down:
  a total computed over a truncated page can no longer ground itself against
  those same partial rows — the kernel was corroborating the exact error it
  exists to catch. Up: three separate fixes stopped the verifier withholding its
  tick from correct numbers (see *Answers* below), and a figure the app forced,
  could not verify, and then **withheld** no longer counts as a figure it got
  wrong — those turns showed nobody a number, so scoring them as misses was
  simply the wrong question. On the development database that correction alone
  moved the real rate from 88.2% to 92.2%, and the ten historical rows are
  relabelled by a migration so the past reads correctly too. Where suppressions
  occur, the tile now says so: `· N suppressed`.

### Security

- **The container runs as a non-root user** (uid/gid 10001) with
  `no-new-privileges` and all Linux capabilities dropped.
- **A startup preflight explains itself.** An unwritable data directory used to
  surface as a `sqlite3.OperationalError` traceback from inside uvicorn's app
  import, mentioning neither ownership, nor the uid, nor the fix. It now exits
  with a plain instruction naming every failing path.
- **HSTS**, sent only from a deployment whose `APP_PUBLIC_URL` is actually
  https, with no `includeSubDomains` and no `preload` — a blanket policy would
  force https on anything else the host serves.
- **CSV exports can't smuggle a formula.** A cell (or a column header, which
  comes from SQL aliases the model wrote) beginning `=`, `+`, `-`, `@`, tab or
  carriage return is prefixed so Excel treats it as text.
- **One SQL query can no longer exhaust the container.** Three bounds, each
  added after the previous was defeated: one value, one row, and the whole
  result. Measured worst case went from 5,046 MB to 35 MB, with an ordinary
  100k-row export unchanged at 0.18s.
- **A restart no longer re-grants a removed admin.** An address in
  `ADMIN_EMAILS` was re-promoted on every boot, so demoting someone lasted until
  the next restart.

### Data safety

- **Four importer paths reported the wrong outcome.** A failure *after* the
  atomic swap wrote `status='failed'` over a dataset that was already live, and
  the tab toasted "the live database was not changed" — the opposite of the
  truth. The NCES integrate path and year-removal had the same bug.
- **Staging records what it is about to change, before it changes it.** A
  disk-full mid-batch could strand a previous year's file as `<name>.accdb.bak`,
  which the year-drop guard then refused to see — blocking every later import.
- **A manual import stops leaving 1–3 GB of Access files on disk forever**, and
  "is this the same file?" is now decided by device+inode identity rather than
  by comparing path strings, which also catches a hard link.
- **Migrations are atomic**, so a part-way failure no longer bricks every later
  boot on "duplicate column name".

### Answers

- **"All award levels" was double-counting short certificates.** The schema
  guide the app gives the model on every question said IPEDS award-level codes
  1–8 and 17–21 are mutually exclusive. They are not: 20 and 21 are
  *subdivisions* of 1. So the model wrote precisely the query it was told was
  safe and returned 10,592 Ohio nursing awards where the truth is 10,574 —
  nationally the same mistake overstates an all-levels total by 12.8%. It then
  noticed the discrepancy against IPEDS's own rollup and explained it away, and
  the verifier marked the answer ✓ because the number *was* faithfully copied
  out of the query result. Grounding attests that a number came from the data,
  never that the question put to the data was right, which is why a false
  statement in the guide sits upstream of every check the app has. The guide is
  corrected, and the pre-flight SQL linter now catches both nestings — strictly,
  because these are exact arithmetic identities rather than heuristics.
- **Three fixes stop the verifier doubting correct numbers.** A percentage under
  1.0 was held to a tolerance tighter than its own rounding, so a correct
  "+0.4%" was marked unverified and a correct table raised the ⚠ "check these
  values" line. A repeated value in one table row could push a legitimate entity
  out of the row it belonged to, so its correct number could not be matched.
  And the cross-query route that reproduces "all others" totals switched itself
  off entirely on any answer built from more than eight columns of results —
  about a fifth of them.
- **The app stops inventing numbers in sentences.** Two answers stated a total
  the app never queried — one an estimated national denominator, one an
  approximate sum of the answer's own table. Everything in a table or a hero
  figure is checked; a number in a sentence was checked by nothing. The model is
  now told that a prose number must be a value a query returned or exact
  arithmetic over rows it is showing, and to run one more query rather than
  estimate.
- **Answers stop leaking their own drafting.** One shipped a mid-sentence
  self-correction ("…wait, no — it's actually 23.9% there"), and a long list of
  states came back as a newspaper-style grid that quietly broke column sorting,
  CSV export and compare mode. Also: the app no longer offers a "full list"
  download that returns exactly the rows already on screen.
- **A question about student loans is no longer refused as off-topic.** The
  topical gate's subject list omitted student financial aid, so asking about
  loan burden was turned away while the refusal itself claimed institutional
  finances were in scope. IPEDS has no cohort default rate — that is a Federal
  Student Aid measure — but saying so is an answer, not a refusal.
- **A truncated result may not supply the total the model claimed.** See above.
- **The reviewer's findings are gated before they become lessons.** Only the
  five data-modeling categories can be learned; the prompt no longer reveals
  which, so relabeling cannot route around the gate. The revision round still
  fires for every category.
- **A rejected lesson is remembered.** Rejecting used to delete the only
  evidence that would have suppressed the next identical proposal, so the same
  lesson came back forever. Admin → Skills gains a category pill, a
  **Reject & mute** action, and collapsed **Rejected (N)** / **Muted
  categories (N)** sections with **Allow again** and **Unmute**. (Allow again,
  not Undo: it stops the suggestion being suppressed, it does not bring the
  lesson back.)
- **A provider's non-JSON 200 no longer kills the stream** and loses the turn.
- **Tool calls run off the event loop.** One 25-second query used to stall every
  other user's stream, the admin console, and `/api/health`.

### Chat and admin

- **A stopped turn's note is true now.** It said "reopen it in a moment to
  check" and nothing in the app could do that. It now says whether the answer is
  still being written or has been saved, and offers a **Check now** that works.
- **Edit, Rerun and a suggestion chip scroll your new question into view**, the
  way Send always has.
- **A copy that failed says so** instead of looking like it worked.
- **A failed admin refresh says so** instead of leaving stale rows looking
  current, and an empty table no longer means "nobody can sign in" when the
  truth is the list could not be fetched.
- **Integrate confirms first** and says what the rebuild will actually do; a
  rebuild started by another session locks the tab and says who started it.
- **The row cap in a truncated-table caption comes from the server**, not a
  hardcoded 200.
- **A crash leaves a way out.** A throw in one route no longer takes the account
  menu with it, and the offered "Reload" no longer recommends the one action
  that discards an answer still being written.

### Accessibility

- **Every admin table scrolls inside its own region** (WCAG 1.4.10) instead of
  making the whole page scroll in two directions.
- **A touch tap opens the help popover** instead of opening and immediately
  closing it — while the Usage tab was telling admins to "hover or tap the ⓘ".
- **The axe gate scans below the fold**, in a tall viewport. It only
  contrast-checks text inside the viewport, so a third of `/admin/logs` was
  going unmeasured; widening it found four real fixes.
- Two AA contrast fixes, and the help popover is keyboard-reachable.

### For developers

- The persisted-answer field list, the `done` event's fields, and the browser
  side of both are all **derived** now rather than hand-maintained in ten
  places — a miss used to render correctly after a refresh and wrongly only on
  the turn that produced it.
- CI: every job has a timeout; `ci_env.sh` pins the two settings that bleed from
  a developer's `.env`; the CodeQL action is pinned to an exact patch.
- Dependencies swept, including three advisories `npm audit` was never run to
  find.
- **The accessibility gate was scanning a 404 page.** Admin → Usage had no
  fixture, so both of its scans measured a load-failure screen and reported
  clean — twelve stat tiles, the chart and the Top-users region were never
  checked. Admin → Skills had the same gap for two of its three endpoints. The
  scan loop now asserts something that only exists once the page's data
  rendered, because the existing crash check cannot see a panel that catches its
  own failure instead of throwing.
- **A denial-of-service in the new SQL linter, caught in review before release.**
  One regex could be made to spend 26 seconds of CPU on a query the sandbox
  happily accepts, in the one window where neither the query watchdog nor the
  export timeout applies. Now 0.4 milliseconds.
- Two prose measurements are recorded in the code as decisions *not* to build:
  a checker for numbers in sentences, and a verification route for
  period-over-period figures. Both were measured, both would have done more harm
  than good, and both are the kind of idea that looks obviously right until
  someone tries it.

---

## v0.3.0

A small release with one consequential change: **the app no longer ships a
default model.** It has always run against any OpenAI-compatible provider, but
it read as a DeepSeek app and quietly sent your questions there unless you said
otherwise. That default is gone. Alongside it: shipped lessons that were never
reaching existing deployments now do, Admin → Users answers a more useful
question, and the dependencies are swept.

### Read this before upgrading

- **`MODEL_DEFAULT` is now required — set it before you pull.** Earlier releases
  fell back to `deepseek/deepseek-v4-flash` when the setting was blank, so a
  deployment that never set it was using DeepSeek without choosing to. Nothing
  is chosen for you now: if a provider key is configured with no model, the app
  logs a **CRITICAL at startup** naming the problem, and every question fails
  upstream. Set `MODEL_DEFAULT` in your `.env` to a model your `LLM_BASE_URL`
  actually serves. `MODEL_ESCALATION` stays optional — blank means never
  escalate.
- **Nothing else to do.** There are no migrations in this release — `app.db`
  stays at schema 33, exactly where v0.2.0 left it — so rolling back to v0.2.0
  is safe and needs no snapshot. (Rolling back to v0.1.0 still refuses to start,
  as described under v0.2.0 below.)

### Fixed

- **Seed lessons now reach existing deployments.** New shipped exemplars only
  ever arrived on *fresh* installs: the seeder skipped its work whenever the
  `skills` table held any row at all, which is true of every deployment that has
  ever run. Found in the wild on v0.2.0, where an upgraded install sat on its
  original 3 lessons while the image shipped 8. Seeding is now tracked
  per-lesson, so each one arrives exactly once — including on databases that
  predate the change. Deleting a seed from Admin → Skills is still respected as
  a decision; it will not come back on the next restart.

### Added

- **Admin → Users shows "Last active" instead of "Last login".** The old column
  reported the last magic-link sign-in, so a colleague who signed in months ago
  and has asked questions every day since read as stale. It now shows the latest
  of the sign-in, their most recent conversation, and their most recent
  question, with the time as well as the date. It reads retroactively over
  history you already have. It is deliberately not a "last page hit" — a
  sign-in-and-browse session shows only the sign-in.

### Changed

- **The app presents as provider-neutral.** DeepSeek is no longer named in the
  docs, `.env.example`, or the configuration as though it were the product's
  choice of model. The one protection that is genuinely vendor-specific — a
  scrubber for tool-call markup that one model family leaks into its prose — is
  kept, because it is inert for every other provider and costs nothing.

### For developers

- `requirements.lock` is now checked against `requirements.txt` in CI. Nothing
  installs `requirements.txt` — CI and the Dockerfile both install the lock — so
  a raised floor with a stale lock was invisible drift that left every check
  green while the suites exercised the version that had not changed.
- Dependency sweep: FastAPI 0.140.7, Resend 2.35.0, React 19.2.8, Recharts
  3.10.1, Playwright 1.62.0, TypeScript 7, jsdom 30, ruff 0.16. The Playwright
  container image and `@playwright/test` must be bumped together or every e2e
  spec fails at browser launch.

---

## v0.2.0

The first release with real users in mind. The headline is **answer integrity**:
the app now checks its own numbers against the rows its queries returned and
tells you what it found. Around that, a security pass, an accessibility pass,
and the operational plumbing a self-hoster needs.

### Read this before upgrading

- **Rolling back to v0.1.0 will refuse to start.** Migrations are forward-only
  (this release takes `app.db` from schema 17 to 33), and rather than run against
  a schema it doesn't understand and silently corrupt your only irreplaceable
  file, an older build now logs a CRITICAL naming both versions and exits. To
  actually go back, restore the `app.db.pre-v<N>` snapshot the upgrade took
  alongside the older image.
- **Cached answers are no longer shared between users.** The semantic cache had
  no user predicate, so a colleague asking a similar question could be served
  your stored answer prose verbatim. It is now scoped to the person who asked.
  Expect the **Answer cache** count on Admin → Usage to fall — a popular question
  is now answered once per person rather than once per deployment. Rows written
  before the upgrade are reachable by nobody and get swept.
- **Editing or re-running an earlier question now asks first.** It always
  discarded every later exchange in the thread; now it says how many. Re-running
  your most recent question is unchanged and still modal-free.
- **Sign-in links changed shape** — the token now rides in the URL fragment.
  Links already sitting in inboxes keep working; there is nothing to do.

### Answer integrity

- Every answer's **hero figure** and **results-table cells** are checked against
  the rows the queries actually returned — verbatim, at the displayed rounding,
  or via a declared derivation (total, mean, share, % change, row total,
  cross-result share). Pure arithmetic, no second model.
- Readers see the verdict: a **✓ verified** figure and a per-answer line counting
  the values that reproduced. Where some didn't, the line asks you to **check them
  against the SQL or CSV** — phrased as an instruction, not a verdict, because
  every time it fired on real data it was a gap in the checker, not a model error.
- Admins get the rates on **Admin → Usage**: Grounded figures, Grounded cells,
  Answer leaks, and Exhausted.
- The checker itself was measured in both directions, repeatedly: table-row
  anchoring cut fabricated grounds from 24.0% to 0.63% with real cells unmoved,
  and pivot-row grouping later took recall from 83.3% to 98.0% with the
  fabrication rate unchanged.

### Trustworthy tables

- A truncated result **says so** ("First 200 rows · the full result is larger"),
  and sorting one warns that the sort covers only that page.
- The CSV button names what it gives you: **Download full result (CSV)**
  (re-run server-side) vs **Download these N rows (CSV)**.
- Numeric columns right-align; a failed query in the log no longer breaks the
  export.

### Chat

- **A running question survives navigation.** Leave and come back and you'll see
  it in progress, then the answer. Refreshing still cancels it — the browser now
  warns you first.
- **"Did you mean"** — a question that could be read two ways gets a short
  clarifying question with one-click answers instead of a guess.
- A stopped turn keeps its message ids, so **Rerun replaces it** rather than
  silently appending a duplicate.
- The composer highlights Markdown as you type; conversations rename inline.

### Admin

- **Attention badges** wherever work is waiting — pending requests, unverified
  lessons, new log problems, an available update — on the avatar and per section.
- **Users** is a three-tab section (current / pending / blocked) with bulk
  actions on every table.
- **About** shows the running version and whether a newer release exists; admins
  also get a non-dismissible banner until they're current.
- Imports no longer leaves a full spare copy of the dataset on disk after a swap.

### Security

- The magic-link token never appears in a server-visible URL: it rides in the
  fragment, `verify-info` takes it in a POST body, and `uvicorn.access` is
  scrubbed. Previously a `?token=` link was written to the access log on page
  load, before any API call — readable by anyone with `docker logs`.
- Request bodies are capped **before** authentication runs, so an unauthenticated
  POST can no longer spool megabytes to disk on its way to a 401.
- A single SQL result value is bounded, closing a path where one query allocated
  1.2 GB in under a second — faster than the timeout watchdog could fire.
- uvicorn no longer interprets `X-Forwarded-For` itself, which had defeated
  `TRUSTED_PROXY_COUNT=0` behind any loopback ingress.
- Per-user chat throttle (`CHAT_RATE_MAX_PER_USER`, default 30/60s).
- Magic links now last **30 minutes** rather than 15.

### Accessibility

The automated gate now fails on `serious` as well as `critical`, and scans the
app as it actually renders — a full answer, a mid-stream answer, and every admin
page, in both themes. Widening it found and fixed real defects: keyboard-
unreachable scroll regions, focus stranded on `<body>`, an invisible switch
thumb, unreadable WARNING text, and a chart toolbar hidden from assistive tech
while visible on screen.

### For developers

Backend suites run from one glob; the axe gate scans the real app; e2e runs
against a prebuilt bundle (3.4× faster locally); prop contracts are derived from
JSDoc and committed; screenshots regenerate with one command. Full detail in
[CONTRIBUTING.md](CONTRIBUTING.md).

---

## v0.1.0

First public release.
