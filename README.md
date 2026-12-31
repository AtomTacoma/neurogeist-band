# neurogeist.band — temporary site

Single-page holding site for Neurogeist while the full site waits on neurogeist.com.
One self-contained file: logo, wordmark and the DISPLAYED font are embedded, so
`index.html` works on its own with no other assets.

- `index.html` — the whole page
- `CNAME` — custom domain for GitHub Pages (neurogeist.band)
- `.nojekyll` — tells Pages to serve the files as-is

## Changing it
Everything you'd normally want to change is near the bottom of `index.html`:

    const BANDCAMP_URL  = 'https://neurogeist.bandcamp.com';
    const CONTACT_EMAIL = 'info@neurogeist.com';

The album headline is in the `.notice` block in the body.

## Publishing a change
    git add -A
    git commit -m "what changed"
    git push

This repo is separate from `AtomTacoma/neurogeist` (the full site) on purpose:
GitHub Pages allows one custom domain per repo.
