# habitpuck.github.io

The website of HabitPuck. Static pages, no build step, no tracking, no requests to third parties.

| File | Page |
|---|---|
| `index.html` | everything at a glance, with a puck that leads to the other pages |
| `get-started.html` | from nothing to the first tick: Docker, Synology, Unraid, first setup |
| `why.html` | why HabitPuck |
| `how.html` | the three ways to use it, and how a habit is set up |
| `hardware.html` | picking the right hardware |
| `contributing.html` | how to help |
| `about.html` | who is behind it, and how AI is used |

- `pages.css`: the look of all pages. What only one page needs is in its own `<style>`
- `pucks/`: real screens of the firmware, photographed in the virtual puck. Replace them when the screens change
- `first-setup.webp`: the first page of the web app, on **Get started**. Take a new one when that page changes
- `preview.png`: the picture that messengers and social networks show next to a link
- `logo.svg`: the mark, a copy of `design/brand/logo.svg` from the main repo
- `fonts/`: Unbounded and Familjen Grotesk, both under the SIL Open Font License. Unbounded only holds the letters we need, umlauts included

Preview it with `python3 -m http.server` in this folder. GitHub Pages publishes the `main` branch at https://www.habitpuck.de.

**One colour per page.** Each page has the colour of its field on the puck of the front page. Header and footer are the same everywhere, so a new page or a new name has to be changed in all files.

**The ticks on the front page** come from the browser, which knows what you have visited (`:visited` in CSS). We store nothing and see nothing. To start over, clear the history.

## Once the code is public

Until then, no link may point into the code repo, because it is empty. Afterwards:

1. `get-started.html` only works after the first release, when the image can be downloaded without logging in to GitHub. Try the three lines for Docker yourself, then delete the note at the top of the page.
2. `index.html`: remove "coming soon" from the button at the top and from the section `get`, and the sentences about waiting.
3. `contributing.html`: merge the two lists and link the test run, `locales/`, `library/`, `firmware/` and `CONTRIBUTING.md`.
4. `hardware.html`: link the list of supported hardware. `how.html`: link the user guide.

## What belongs here

The website explains, the repos document. So there is no roadmap here, no status of boards and no manual, only links to them. The one exception is `get-started.html`, because it has to work for somebody who has not seen the repo yet. Its commands use `compose.yaml` and `unraid/habitpuck.xml` from the code repo, so change them together. Claims about habits need support in the [evidence](https://github.com/habitpuck/research/blob/main/evidence.md).

What we say about AI has to stay true. If an agent joins, leaves or does something else, change `about.html`.

## Custom domain

Do this in order. A domain that is set here before DNS works takes the page offline.

1. In the organization settings under **Pages**, verify `habitpuck.de`, so nobody else can claim it.
2. In this repo under **Settings → Pages**, enter `www.habitpuck.de` as custom domain. `habitpuck.de` then leads there by itself. GitHub adds the `CNAME` file itself, so pull afterwards.
3. Right after that, create these DNS records:

   | Name | Type | Value |
   |---|---|---|
   | `@` | A | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
   | `@` | AAAA | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |
   | `www` | CNAME | `habitpuck.github.io.` |

4. Once GitHub has issued the certificate, tick **Enforce HTTPS**.

Source: [GitHub documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
