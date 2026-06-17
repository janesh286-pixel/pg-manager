# Snehitha Women's PG — Manager

A full-stack version of your PG management app. Data now lives in a real
Postgres database in the cloud (instead of your browser's local storage), so
it's the same from any device, doesn't disappear if you clear your browser,
and is protected by a password since it's on the internet.

## What's inside

```
public/index.html     The app itself (same look & features as before)
api/                   Backend — one serverless function per task
  data.js              Loads all rooms/members/payments/expenses for a branch
  rooms.js             Add / delete rooms
  members.js           Add / edit / remove members
  payments.js          Record payments, mark paid, revert, generate dues
  expenses.js          Add / delete expenses
  auth/                Login, logout, session check
lib/                   Shared backend code (database connection, schema, auth)
vercel.json            Tells Vercel how to serve the app
package.json           Lists the two small libraries the backend needs
```

Nothing about how you use the app day-to-day has changed — same tabs, same
buttons, same PDF/Excel export. The only visible difference is a login
screen the first time you open it on a device, and the fact that all 3
branches' data now comes from the cloud database instead of that browser's
storage.

## One-time setup (about 15 minutes)

### 1. Push this project to GitHub

If you already have a GitHub repo for this project, just replace its
contents with this folder. Otherwise, from inside this folder:

```bash
git init
git add .
git commit -m "Full-stack version with database and login"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
git push -u origin main
```

(Create the empty repo on GitHub first if it doesn't exist yet — green
"New" button on github.com, no need to add a README/license there.)

### 2. Import the project into Vercel

1. Go to [vercel.com/new](https://vercel.com/new) and choose **Import** next
   to the GitHub repo you just pushed.
2. Leave all the build settings as default (Vercel auto-detects this as a
   plain Node project — no framework preset needed).
3. Don't click Deploy just yet — first add the database in the next step,
   or deploy now and add it right after. Either order works.

### 3. Add the database (Neon Postgres, via Vercel)

1. In your new Vercel project, go to the **Storage** tab.
2. Click **Create Database** → choose **Neon** (Postgres) from the
   marketplace → follow the prompts (free tier is enough for this app).
3. Once created, Vercel automatically adds a `DATABASE_URL` environment
   variable to your project. You don't need to copy/paste anything.

### 4. Set your password

1. In your Vercel project, go to **Settings → Environment Variables**.
2. Add a variable named `APP_PASSWORD` — set the value to whatever password
   you want to use to log in to the app. Apply it to Production (and
   Preview/Development if you want).
3. Add a second variable named `JWT_SECRET` — set the value to any long
   random string (this just signs your login session so it can't be
   forged; it isn't something you need to remember). For example, you can
   generate one at [randomkeygen.com](https://randomkeygen.com) and paste
   a "CodeIgniter Encryption Key" style string in.

### 5. Deploy

Go to the **Deployments** tab and redeploy (or click Deploy if this is the
first time). Once it finishes, open the URL Vercel gives you — you should
see the login screen. Enter the password you set in step 4.

That's it — the app is live. Every device that opens the URL and enters the
password sees the same shared data.

## Using it day-to-day

- Open your Vercel URL (you can bookmark it, or set up a free custom domain
  in Vercel's Domains tab if you want something nicer than
  `yourproject.vercel.app`).
- Log in once per device — it stays logged in for 30 days.
- Everything else (adding members, recording payments, expenses, PDF/Excel
  export) works exactly like before.
- If you ever forget the password, change `APP_PASSWORD` in Vercel's
  Environment Variables and redeploy.

## Making changes later

Any time you want to tweak the app, edit the files and push to GitHub:

```bash
git add .
git commit -m "describe your change"
git push
```

Vercel automatically redeploys within about a minute of every push.

## Running it on your own computer first (optional)

If you want to test changes before pushing:

```bash
npm install -g vercel     # one-time, if you don't have it
npm install
vercel dev
```

Vercel will ask you to link the project to your Vercel account/project (so
it can pull the same `DATABASE_URL` and other settings) — say yes. Then open
the local URL it prints.

## A note on your old data

Your original app stored everything in that one browser's local storage,
which this new version doesn't read from (a live database needs real data
entry, it can't see what's sitting in your old browser). If you have
existing members/rooms/payments you'd like carried over, open the old HTML
file, use the **PDF Backup** or **Excel** export to get everything out, and
re-enter rooms and members in the new app (it's quick — rooms first, then
members, which auto-creates this month's payment row for each). Just let me
know if you'd like help writing a one-time import script instead of typing
it all in by hand.
