# nmaton.com

Static personal coaching website deployed at [https://nmaton.com](https://nmaton.com).

## Files

- `index.html` - Single-page coaching site (Founder, Executive, and Fundraising coaching)
- `headshot.jpeg` - Profile photo
- `nathan-outdoors.jpg` - Nathan's outdoor photo, reused from the About page of [his previous site](https://github.com/NathanMaton/nathanmaton.github.io/blob/master/about.md)

## Deployment

- **Hosting:** Vercel project `nmaton-domain-test` (`prj_ThXzb6uJURLVkdgozQZCbLTvtD5b`) under `nathanmatons-projects`
- **DNS:** Managed at Squarespace Domains
  - `@` (A): `216.198.79.1`, `64.29.17.1`
  - `www` (CNAME): `0a7516b12dc2642e.vercel-dns-017.com` (308 redirect to `nmaton.com`)
  - `test` (CNAME): `0a7516b12dc2642e.vercel-dns-017.com`
- To enable automatic deploys on push to `main`, connect this repository under Vercel Project Settings -> Git.
