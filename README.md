# Your first website, in about 15 minutes

No installs. No terminal. No account anywhere, until the very last step, and even then only if you
want to keep what people send you.

By the end you will have a real page at `https://yourname.github.io/first-website`, with a contact
form that genuinely sends you the messages.

**[See what you are building →](https://bootform.github.io/first-website/)**

---

## Before you start

You need a free GitHub account. That is it. If you are reading this, you may already have one.

Everything below happens in your browser.

---

## Step 1: Make your own copy

Click the green **Use this template** button at the top of this page, then **Create a new
repository**.

Name it `first-website`. Leave everything else alone and click **Create repository**.

You now have your own copy. Nothing you do from here can break the original.

---

## Step 2: Put it on the internet

In *your* new repository:

1. Click **Settings** (the tab along the top).
2. Click **Pages** in the left sidebar.
3. Under **Source**, choose **Deploy from a branch**.
4. Set the branch to **main** and the folder to **/ (root)**. Click **Save**.

Wait about a minute, then reload that Settings page. A green box appears at the top with your
address, something like `https://yourname.github.io/first-website/`.

**Open it.** That is your website. It is live, on the real internet, and anyone can visit it.

It still says Sam Rivera. We will fix that next.

> **If you get a 404:** give it another minute or two. The first build is the slow one.

---

## Step 3: Make it yours

Back on your repository's main page, click **`index.html`**, then click the pencil icon (✏️) to
edit it.

Look for the lines marked `CHANGE ME`. There are two:

- **The title**, near the top. This is what shows in the browser tab.
- **Two colours**, just below it. `--color-ink` is the text, `--color-paper` is the background,
  `--color-accent` is the buttons and links.

Then change the actual words on the page: the name in the big heading, the paragraph under it, the
two things under "What I do".

When you are done, click **Commit changes...** at the top right, then **Commit changes** in the box
that appears.

Wait a minute, reload your site, and it is yours.

> **Picking colours is the hard part.** If you have no idea, try `--color-paper: #0f1115` and
> `--color-ink: #e8e6e1` for a dark version, and pick any accent you like.

**Optional: use your own photo.** The page starts with a demo photo so you can see how it looks.
To swap in your own:

1. On your repository's main page, click **Add file → Upload files**.
2. Drag in your photo and name it exactly `sample-profile-photo.jpg`. Uploading a file with the
   same name replaces the one that's there.
3. Commit the upload.
4. Edit `index.html`, find the `<img src="sample-profile-photo.jpg" ...>` line near the top, and
   change `alt="Sam Rivera"` to your own name.

Don't want a photo at all? Delete the `<img>` line (and the `CHANGE ME` comment above it) and the
page still works, just without one.

**Optional: add your links.** Just below your bio is a row of links marked `CHANGE ME: your links`.
Each one is a single line, for example:

```html
<a href="https://instagram.com/yourname" class="underline decoration-ink/25 underline-offset-4 hover:text-accent hover:decoration-accent">Instagram</a>
```

Change the address in `href` to your own, change the text between the tags to whatever you want it
to say, and delete any line you don't want. Copy a line and change both to add one that isn't there
already, like a Bluesky profile or your own site.

**Optional: check your link preview.** When you paste your site's address into WhatsApp, Slack or
LinkedIn, they show a small card with a name, a sentence and a picture. That card comes from the
lines starting `<meta property="og:` just under the title in `index.html`. Change the name and the
sentence to match your title and description. Then change the address in `og:image` to your own
site's address with `sample-profile-photo.jpg` on the end, for example
`https://yourname.github.io/your-repo/sample-profile-photo.jpg`. Commit, wait a minute, then paste
your site's address into [opengraph.xyz](https://www.opengraph.xyz/). You should see your name,
your sentence and your photo. LinkedIn remembers old cards for a while, so if it still shows the
old one, paste your address into its [Post Inspector](https://www.linkedin.com/post-inspector/).

---

## Step 4: Make the contact form actually work

Here is the bit most tutorials skip.

Your page is a *static* site. There is no program running behind it, so there is nowhere for a form
to send anything. That is why every "build a website" tutorial stops at a form that looks right and
does nothing.

You need somewhere for the message to go. We will use [BootForm](https://bootform.com), because you
can point a form at it and it works immediately, with no account.

**4a. Generate your form ID.**

It is just a random UUID, and it has to be yours alone. Pick any one of these:

- Open BootForm's own [UUID generator](https://bootform.com/uuidgenerator) and copy what it shows
  you. Nothing you generate there is sent anywhere; it runs entirely in your browser.
- Or paste this into your browser's address bar and press enter:
  `javascript:prompt("Your form ID", crypto.randomUUID())`
- Or, on any page, open the browser console (F12) and run `crypto.randomUUID()`.

You will get something like `11111111-1111-4111-8111-111111111111`, though a real one won't repeat
digits like that; a genuine random UUID looks far more scrambled.

> **Use your own.** Do not use the one printed above, and do not use a friend's. Whoever claims a
> form ID first owns it, and everything sent to it goes to them. Yours should be a fresh random one
> that nobody else has seen.

**4b. Paste it in.**

Edit `index.html` again. Find this line:

```html
<form action="https://f.bootform.com/__YOUR_FORM_ID__" method="POST" class="flex flex-col gap-5">
```

Replace `__YOUR_FORM_ID__` with your ID, so it reads:

```html
<form action="https://f.bootform.com/11111111-1111-4111-8111-111111111111" method="POST" class="flex flex-col gap-5">
```

Commit the change. Wait a minute.

**4c. Try it.**

Go to your live site, fill in the form, and send it.

You will land on a page that says the message is being held, and asks you to claim the form. That is
the point: it accepted your message before you had an account anywhere.

**4d. Claim it, right now.**

Create a free account on that page. The message you just sent is waiting in your dashboard.

If BootForm emails you a link to confirm your address, click it. From then on, anything anyone sends
through your site arrives in your inbox.

> **Claim before you share your site.** Your form ID is visible in your page's code, and whoever
> claims it first owns the form. So send your test and claim it in the same sitting, before you
> give anyone the address. Held messages are also deleted after 48 hours.

---

## That's it

You have a live website with a working contact form, and you did it without installing anything.

### Where to go next

| | |
|---|---|
| **A proper domain** | `yourname.com` instead of `github.io`. [one-page-site's Step 5](https://github.com/BootForm/one-page-site#step-5-put-it-on-your-own-domain) walks through it: a `CNAME` file, DNS records, Enforce HTTPS. |
| **More pages** | Copy `index.html` to `about.html` and link to it. That is genuinely all it takes. |
| **A real company page** | [one-page-site](https://github.com/BootForm/one-page-site) for a hero banner, services, pricing and a testimonial, still no installs. |
| **A bigger site with a blog** | [vitepress-marketing](https://github.com/BootForm/vitepress-marketing). This one needs a terminal and Node.js: [setting up your computer](https://bootform.com/docs/computer-setup) walks through installing them. |
| **More form options** | File uploads, autoresponders, Discord and Slack: [bootform.com/docs](https://bootform.com/docs/). |

### Stuck?

Open an [issue](https://github.com/BootForm/first-website/issues) and say what happened. There is no
such thing as a question that is too basic here. That is what this repo is for.

---

## Frequently hit problems

**My site shows a 404.** The first build takes a few minutes. If it has been longer, check Settings
→ Pages still says branch `main` and folder `/ (root)`.

**My changes aren't showing.** Each commit triggers a rebuild that takes about a minute. If it still
looks old after that, hard-reload the page: `Ctrl+Shift+R`, or `Cmd+Shift+R` on a Mac.

**After sending, people land on a plain "Thanks" page.** That is BootForm's own page. You can send
visitors to a thank-you page on your site after they submit your claimed form.

1. In your copy of the repository, choose **Add file → Create new file**. Name the file `thanks.html`
   and put it next to `index.html`. Paste this example, then commit the new file.

   ```html
   <!doctype html>
   <html lang="en">
     <head>
       <meta charset="utf-8">
       <meta name="viewport" content="width=device-width, initial-scale=1">
       <title>Thank you</title>
     </head>
     <body>
       <main>
         <h1>Thank you for your message!</h1>
         <p><a href="./">Back to my website</a></p>
       </main>
     </body>
   </html>
   ```

2. Open `index.html`. Add this hidden field inside the `<form>` and replace `yourname` with your
   GitHub username. If you picked a different repository name, replace `first-website` as well.

   ```html
   <input type="hidden" name="_redirect" value="https://yourname.github.io/first-website/thanks.html">
   ```

3. Commit the change and wait for GitHub Pages to publish it. Open the full thank-you address in a
   private window and check that **Back to my website** opens your homepage. Then send a test
   message from your claimed form. You should see your own thank-you page after sending.

The address has to be on the same site as the form. If you later put the site on your own domain,
update the hidden field to the full thank-you address on that domain.

**"This form has reached its limit of 10 held submissions."** You tested it more than ten times
before claiming. Claim the form and the limit goes away.

## Like it?

If this saved you some time, a star on this repo helps other people find it. Everything else
BootForm publishes is at [github.com/BootForm](https://github.com/BootForm): more templates, form
styles and page sections, all free to copy.

## Licence

MIT. Do whatever you like with it, including using it for a real business.
