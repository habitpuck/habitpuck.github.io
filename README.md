# habitpuck.github.io

Placeholder website for HabitPuck. One static page, no build step, no tracking, no requests to third parties.

- `index.html`: the whole page
- `logo.svg`: the mark, a copy of `design/brand/logo.svg` from the main repo
- `fonts/`: Unbounded and Familjen Grotesk, both under the SIL Open Font License

Preview it by opening `index.html` in a browser. GitHub Pages publishes the `main` branch at https://habitpuck.github.io.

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
