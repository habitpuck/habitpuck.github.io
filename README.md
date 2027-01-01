# habitpuck.github.io

The website of HabitPuck. Static pages, no build step, no tracking, no requests to third parties.

| File | Page |
|---|---|
| `index.html` | placeholder, the only page that is public for now |
| `why.html` | why HabitPuck |
| `how.html` | the three ways to use it, and how a habit is set up |
| `hardware.html` | picking the right hardware |
| `contributing.html` | how to help |

- `pages.css`: the look of the four pages. `index.html` brings its own
- `pucks/`: real screens of the firmware, photographed in the virtual puck. Replace them when the screens change
- `logo.svg`: the mark, a copy of `design/brand/logo.svg` from the main repo
- `fonts/`: Unbounded and Familjen Grotesk, both under the SIL Open Font License

Preview it by opening a page in a browser. GitHub Pages publishes the `main` branch at https://habitpuck.github.io.

## Making the four pages public

They link to each other, but nothing links to them, and `noindex` keeps search engines away. Whoever knows the address can read them, and so can everyone who looks into this repo. Once they are ready:

1. Link them in `index.html`.
2. Delete the line `<meta name="robots" content="noindex">` in each of them.
3. Check that the links to the code and research repos work, both have to be public.

## What belongs here

The website explains, the repos document. So there is no roadmap here, no status of boards and no manual, only links to them. Claims about habits need support in the [evidence](https://github.com/habitpuck/research/blob/main/evidence.md).

## Custom domain

Do this in order. A domain that is set here before DNS works takes the page offline.

1. In the organization settings under **Pages**, verify `habitpuck.de`, so nobody else can claim it.
2. In this repo under **Settings → Pages**, enter `habitpuck.de` as custom domain. GitHub adds the `CNAME` file itself, so pull afterwards.
3. Right after that, create these DNS records:

   | Name | Type | Value |
   |---|---|---|
   | `@` | A | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
   | `@` | AAAA | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |
   | `www` | CNAME | `habitpuck.github.io.` |

4. Once GitHub has issued the certificate, tick **Enforce HTTPS**.

Source: [GitHub documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
