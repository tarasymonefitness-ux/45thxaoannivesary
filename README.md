# Xi Alpha Omega — 45th Anniversary Event Page

A single-page website for the Xi Alpha Omega Chapter 45th Anniversary Celebration,
**'Tis the Season to Shine: Celebrating 45 Years of Pearls, Purpose, and Leadership.**

Sunday, December 6, 2026 · 2:00 PM · Royal Sonesta Galleria, Houston, TX

## What's in this repo

| File | Purpose |
|------|---------|
| `index.html` | The entire website — design, content, and countdown are all in this one file. Nothing else is required. |
| `.nojekyll` | Tells GitHub Pages to serve the file exactly as-is (skip Jekyll processing). Leave it in place. |
| `README.md` | This file. Not published; just notes for you. |

The page loads its fonts from Google Fonts over the internet, so there are no image
or asset files to manage. Deploying `index.html` is all you need.

## Live URL (after you deploy)

```
https://tarasymonefitness-ux.github.io/xao-45th-anniversary/
```

(That assumes a repo named `xao-45th-anniversary`. If you name it something else,
the last part of the URL changes to match.)

## Deploy with GitHub Pages (web browser, no command line)

1. Go to https://github.com/new and create a repository named **xao-45th-anniversary**.
   Set it to **Public** and do NOT add a README (we already have one). Click
   **Create repository**.
2. On the new empty repo page, click **uploading an existing file**.
3. Drag in `index.html`, `.nojekyll`, and `README.md`, then click **Commit changes**.
4. Go to **Settings → Pages**.
5. Under **Build and deployment → Source**, choose **Deploy from a branch**.
   Set **Branch** to `main` and folder to `/ (root)`. Click **Save**.
6. Wait ~1 minute, refresh the Pages settings, and the live URL will appear at the top.

## Updating the page later

Edit `index.html` in the repo (pencil icon → make changes → Commit), or re-upload a
new `index.html`. The change goes live within a minute or two.

## Embedding inside MemberClicks

MemberClicks strips JavaScript and `<style>` blocks from pasted pages, so do NOT paste
`index.html` into a MemberClicks page. Instead, embed the live GitHub Pages URL in an
iframe (the same approach as the attendance tracker):

```html
<iframe src="https://tarasymonefitness-ux.github.io/xao-45th-anniversary/?v=1"
        width="700"
        style="width:100%;max-width:100%;border:none;"
        height="4750"
        title="45th Anniversary Celebration"
        loading="lazy"></iframe>
```

Height guide (the layout switches from a single column to side-by-side cards at 760px wide):
- Narrow content column (~700px wide): use **height="4750"**
- Wide content column (~960px wide): use **height="4000"**

Adjust the number until there's no scrollbar inside the frame and no large blank gap
at the bottom.

**Cache-busting:** when you update the page, bump the `?v=1` to `?v=2`, `?v=3`, etc.
so members see the new version instead of a cached copy.

## Putting the link in the announcement email

Once the page is live, replace `[INSERT EVENT WEBSITE LINK]` in the announcement email
with the live URL above.

## Ticket & journal links used on the page

- General admission ($150): https://akasxaoc.memberclicks.net/45thanniversary-general
- Souvenir Journal ads: https://akasxaoc.memberclicks.net/45thxaoanniversarysouvenirjournal
