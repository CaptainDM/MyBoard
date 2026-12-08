# Little Board

A small, calm Kanban board that syncs across your devices. Four columns (**Inbox · Next · Doing · Done**), quick capture, drag to reorder, and nothing else: no due dates, tags, tracking or subscriptions.

**Try it:** open the deployed site with `?demo` at the end of the address (for example `https://your-site.pages.dev/?demo`), or click **Try the demo without an account** on the sign-in screen. The demo starts with sample notes and saves only in your browser.

<p>
  <img src="docs/screenshot-dark.webp" alt="Little Board in dark mode with four columns of notes" width="640">
  <img src="docs/screenshot-mobile.webp" alt="Little Board on a phone, showing column tabs" width="180">
</p>

## Highlights

- **Instant capture.** Type a thought and press Add; it lands in Inbox. Edit, move, rename columns, and clear Done.
- **Your columns.** Add, rename, reorder and delete columns (up to 12). Deleting a column lets you move its notes elsewhere first.
- **Four themes.** Slate (a soft near-black, the default) and Forest for night; Daylight and Mist for day. Each column gets its own colour accent.
- **Works on phones.** Focus view shows one column at a time and swipes between them; Wide view shows two narrower columns side by side for an overview. Turning the phone sideways shows three or more. Tap a note's handle to move it, or drag it.
- **Syncs across devices.** Sign in with the same account anywhere; changes appear on other open devices almost immediately.
- **Survives bad connections.** Edits are applied locally first, queued while offline, and sent when the network returns. A status indicator shows whether changes have reached the cloud.
- **No silent overwrites.** Every save carries a revision number. If another device saved first, the app pulls the newer board and replays your unsent edits on top of it.
- **Your data stays private.** Database row-level security lets each signed-in user read and write only their own board. Rows cannot be deleted from the browser at all.
- **Portable.** Export the board as JSON at any time and import it again later.

## How it's built

| Layer | Choice |
| --- | --- |
| Front end | Plain HTML, CSS and JavaScript (no framework, no build step) |
| Auth and storage | Supabase Auth and Postgres (one JSON board per user) |
| Live updates | Supabase Realtime, plus refresh on tab focus and a 30-second fallback poll |
| Security | Row-level security policies; only a publishable key in the browser |
| Hosting | Cloudflare Pages (static upload) |

The whole app is three files: `index.html` (interface and styles), `app.js` (board logic, sync queue, conflict handling, auth) and `config.js` (public project URL and key). `setup.sql` creates the single table and its policies.

## Run your own copy

1. **In Supabase**, open an existing project (including the one powering another app), or create a project. Open **SQL Editor**, paste all of `setup.sql`, and run it. It creates **only one new table** called `little_board_state` and configures row-level security and Realtime. It will not change your existing app's tables or policies.
2. In **Supabase → Project Settings → API Keys** (wording may vary), copy the **project URL** and its **publishable key**, or the legacy **anon** key. Open `config.js` with a text editor and replace its two example values. **Never** put a `service_role`, `secret`, or `sb_secret_...` key in a web app.
3. **Deploy to Cloudflare Pages**: create a new Pages project using Direct Upload and upload the `index.html`, `app.js`, and edited `config.js` together in the site's top-level directory. If uploading a ZIP, it should contain these files at its root. (The SQL and README can be included; they aren't needed by the running site.) This app is plain static HTML and JavaScript; there's no build command.
4. **In Supabase → Authentication → URL Configuration**, set **Site URL** to your Cloudflare Pages website's URL, and add it as an allowed **Redirect URL** (for confirmation emails). Open your published website, click **Create an account**, then sign in. If email confirmation is enabled, confirm the account using the email link first. Use the **same email/password** on each device.

When using an existing Supabase account from the same project, you can just sign in; you don't need another account.

### Sync and safety details

- Card updates typically appear on other open devices immediately via Supabase Realtime. The board also refreshes on returning to the tab and periodically if a Realtime message was missed.
- Edits are cached locally if the network fails and queued until it returns. A status at the top shows whether changes have reached the cloud.
- The database keeps one board per authenticated account and uses revision checks, so simultaneous changes aren't silently overwritten by stale copies. When revisions conflict, pending edits are reapplied to the latest cloud version. **If the exact same note is edited simultaneously on two devices, the last successful edit to that note wins.**
- Sign in to the **same account** everywhere to see the same board. A separate email account gets a separate private board.
- The older browser-only version's notes can be merged with the new cloud board using **Bring in local notes** when you first open the new version in that browser. **Export backup / Import** also supports the old JSON format. Import **replaces** the synced board, so back up first if you're unsure.
- Your board is stored in your own Supabase project. Always keep occasional JSON exports of important notes.

### Files

- `index.html`: interface and styling
- `app.js`: board interactions, authentication, synchronization, and local queue
- `config.js`: your project URL and **public** key — edit this once before publishing
- `setup.sql`: database table, RLS, and Realtime settings — run once in Supabase

If the website says **One-time setup needed**, check `config.js`. If the website loads but can't open the board, make sure `setup.sql` was run and your project allows the Data API for the `public` schema. The browser also needs to be online on the first sign-in.

This app uses the Supabase JavaScript v2 library from a public CDN, so a network connection is needed to load the library on a fresh browser session.

---

Built by [Northwest Methods](https://northwestmethods.com).
