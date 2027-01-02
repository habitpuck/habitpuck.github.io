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
- `looking-back.webp`: the page of a habit in the demo, on **How to use it**. Take a new one when that page changes
- `preview.png`: the picture that messengers and social networks show next to a link, 1200 × 630. It is the top of the front page, so take a new one when the headline or the fields change
- `logo.svg`: the mark, a copy of `design/brand/logo.svg` from the main repo
- `fonts/`: Unbounded and Familjen Grotesk, both under the SIL Open Font License. Unbounded only holds the letters we need, umlauts included

Preview it with `python3 -m http.server` in this folder. GitHub Pages publishes the `main` branch at https://www.habitpuck.de.

**One colour per page.** Each page has the colour of its field on the puck of the front page. Header and footer are the same everywhere, so a new page or a new name has to be changed in all files.

**The ticks on the front page** come from the browser, which knows what you have visited (`:visited` in CSS). We store nothing and see nothing. To start over, clear the history.

## Links into the code repo

The pages link to single files there: the user guide, the list of hardware, the contribution guide and some more. If a file moves, search for `habitpuck/habitpuck/blob/main/` here.

`get-started.html` only works as long as the image on `ghcr.io` can be downloaded without logging in. After changes there, try the three lines for Docker yourself.

## What belongs here

The website explains, the repos document. So there is no roadmap here, no status of boards and no manual, only links to them. The one exception is `get-started.html`, because it has to work for somebody who has not seen the repo yet. Its commands use `compose.yaml` and `unraid/habitpuck.xml` from the code repo, so change them together. Claims about habits need support in the [evidence](https://github.com/habitpuck/research/blob/main/evidence.md).

Rules for everybody who changes something here, people and agents alike: [AGENTS.md](AGENTS.md).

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
