# Binyam Electronics website: connect, test and publish (phone-friendly)

Files in this folder
- `index.html`          the website (English, Amharic, Tigrinya, booking form, admin login and dashboard)
- `admin.html`          a shortcut page: opens the admin login directly (optional but handy to bookmark)
- `supabase-setup.sql`  database tables and security rules (you already ran this)
- `supabase-check.sql`  security check (you already ran this)
- `SETUP-GUIDE.md`      this guide

## Honest status
- Done by you in Supabase: the SQL ran, the security check passed, admin user created and added to `admins`.
- Tested by Claude: the website code, in a browser, against a SIMULATED Supabase that copies your rules
  (45 checks passed). This proves the website sends the right data and shows the right screens.
- NOT tested yet: the website against your REAL Supabase project. Claude cannot reach it.
  The website is NOT connected until it has its key AND you pass "Part 4. Test the real website" below.
- `index.html` already contains your project URL and your publishable key.

## How it is protected
- Customers can only SEND a request (one checked function). They cannot read anything.
- Only accounts in the `admins` table can read requests.
- Admins can change only status, estimated cost, final payment and notes. Not customer details.
- Nobody can delete through the website.
- The website only ever contains the project URL and the PUBLISHABLE key. Both are public by design.
  The website refuses to run if it is given a secret key (`sb_secret_...`) or a service_role key.
  Never put a secret key, database password or admin password in the website or in any chat.

## Where is the Admin login?
Three ways to reach it, all on the same website:
1. The small lock button at the top right of every page, next to the language buttons (on a wide screen it says "Admin").
2. The "Admin" button at the very bottom of the page.
3. Add `#admin` to the end of your website address, or open `admin.html` on your site
   (for example `https://YOUR-GITHUB-NAME.github.io/binyam-repair/admin.html`).

The Admin login only exists in the website you publish on GitHub Pages. The preview page inside Claude does
not have a login: it can only be opened by its owner.

If you do not see the lock button, you are looking at an old copy. Check that:
- you uploaded the NEW `index.html` (File name exactly `index.html`) to the GitHub repository, and committed it;
- you waited a few minutes after committing (GitHub can take up to 10);
- you refresh the page properly (close the browser tab and open the address again).

## Part 1. Your key (already added)
Your publishable key is already inside `index.html`. If you ever need to change it, open `index.html` in a
text editor, search for `const CONFIG=` and replace the value after `supabasePublishableKey:`.

## Part 2. Publish the website (GitHub Pages, works from a phone browser)
Netlify Drop does not work on phones. Use GitHub Pages:
1. Save `index.html` to your phone (Files / Downloads).
2. Go to github.com and create a free account. In your phone browser, if pages look cramped, open the
   browser menu and turn on "Desktop site".
3. New repository. Name it `binyam-repair` (any name works). Choose Public (needed for free GitHub Pages).
   Create it.
4. On the repository page: Add file, then Upload files. Pick `index.html`. The file must be called exactly
   `index.html`. Press Commit changes.
5. Settings tab, then Pages. Under "Build and deployment" set Source to "Deploy from a branch",
   Branch `main`, folder `/ (root)`, press Save.
6. Wait a few minutes (it can take up to 10). Your site is at
   `https://YOUR-GITHUB-NAME.github.io/binyam-repair/`
7. Upload `admin.html` the same way (Add file, Upload files) if you want the shortcut page.

Because the repository is public, anyone can read `index.html`. That is fine: it holds only the public URL
and publishable key, and your database rules do the protecting.

## Part 3. Switch off public sign-ups (do this before customers use the site)
Supabase, Authentication, Sign In / Providers: turn OFF "Allow new users to sign up".
Also turn on two-step login (2FA) for your own Supabase account.

## Part 4. Test the real website (every line must pass)
Use your own phone, on the published address.
1. Open the site. You must see the lock button at the top right. The booking form button must say
   "Submit repair request". If it says "Review booking" or the form says saving is not connected, the key
   is missing or wrong.
2. Fill the booking form with a test request (name "Test Customer") and send it.
   You must see "Request received" and a reference like BE-AB12CD.
3. Supabase, Table Editor, `repair_requests`: the test request is there.
4. Close the browser completely, open the site, tap the lock button, log in with your admin email and password
   (tick "Show password" to check what you typed). You must see "Storage: Supabase database" appear after login:
   that label only shows once the database has confirmed you are an admin.
   The test request must be in the list with name, phone, device, brand, model, problem, date and service type.
5. Open it. Set status to Accepted, enter an estimated cost and a note, press Save.
   You must see "Changes saved". Refresh the page and open it again: the values must still be there.
6. Try the three languages on both the booking form and the admin screen.
7. Log out. Open this in a browser tab (use your own project and publishable key):
   `https://rdrzywhnrklduconcaou.supabase.co/rest/v1/repair_requests?select=*&apikey=YOUR_PUBLISHABLE_KEY`
   You must see an empty list `[]` or a permission error. If you ever see customer names, take the site
   offline (set the repository to private or delete `index.html`) and ask Claude.
8. In Supabase, Authentication, Users, create a second test user that is NOT in `admins`. Log in with it on the
   Admin page. It must say it has no admin access and show no requests. Then delete that test user.
9. Delete your test requests in Table Editor.

## If something goes wrong
- "Online saving is not connected yet": the key is empty, wrong, or the Supabase library could not load.
  Check Part 1. Try another network.
- "Invalid API key" (shown by Supabase) or saving fails for every request: in Supabase, Project Settings,
  API Keys, "Legacy API keys", copy the `anon` key (starts with `eyJ`) and use it instead. It is also public.
  Never use the `service_role` key.
- "Could not save your request" with a WhatsApp button: the database refused or could not be reached. The
  customer can still send the details on WhatsApp. Check Supabase is not paused (free projects pause after
  a week without use; open the dashboard and restore it).
- Error mentioning `submit_repair_request` or "function" not found: the setup SQL did not finish. Run
  `supabase-setup.sql` again.
- Admin says "does not have admin access" for your own account: the admins row is missing. In Supabase SQL
  Editor run this with YOUR email:
  `insert into public.admins (user_id) select id from auth.users where email = 'YOUR_EMAIL_HERE';`
- Dashboard says "Could not save. Try again.": you may have been logged out, or the rules refused the change.
  Log out, log in again, retry.

## Later
- Spam: anyone can still send junk requests through the booking form. Ask Claude to add a spam check.
- Export `repair_requests` as CSV from Table Editor now and then. The free plan has no automatic backups.
- To change the website later: edit or re-upload `index.html` in the GitHub repository.
