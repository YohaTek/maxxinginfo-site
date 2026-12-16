# Maxxing Info – site

Static website for **Maxxing Info**, a publisher of researched, narrated sports
and creator stories, and for **roadtoMonetize**, the channel owner's private
publishing tool.

The site exists mainly so that platform developer programs (TikTok, YouTube,
Meta) have stable, public URLs for:

- the Terms of Service and Privacy Policy required for API access,
- TikTok developer site verification,
- the HTTPS OAuth redirect that hands a TikTok login result back to the
  publisher running on the owner's own computer.

Everything is plain HTML. There is no build step, framework, or dependency.

## Layout

| Path | Purpose |
| --- | --- |
| `index.html` | Landing page: what the channel is, what roadtoMonetize is, link to policies. |
| `terms.html` | Terms of Service for roadtoMonetize. |
| `privacy.html` | Privacy Policy for roadtoMonetize (what TikTok data is accessed and why). |
| `tiktok/callback/index.html` | OAuth relay. TikTok requires an `https` redirect; this page forwards the query string unchanged to `http://localhost:8787/oauth/tiktok/callback/` on the owner's machine. |
| `tiktokxP4waZvOuZm60RS32G7pe5FCnrCTW59l.txt` | TikTok developer site-verification file. |
| `icon.png`, `icon-1024.png` | App/site icons used when registering the integration with platform developer portals. |

### Do not rename the verification file

TikTok serves and checks the verification file at a fixed path derived from its
name (`tiktok<token>.txt`). Renaming or moving it breaks domain verification.
It must stay at the repository root with exactly its current name.

The two icon files are byte-identical; both names are kept because different
portals ask for a plain icon and for a 1024 px icon.

## Local preview

Any static file server works:

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```

The `tiktok/callback/` page intentionally redirects to `localhost:8787`, which
only responds while the roadtoMonetize publisher is running locally.

## Deployment

The site is published with GitHub Pages from the **`main`** branch, repository
root (`Settings → Pages`). Pushing to `main` is the deploy. There is no build
artifact to produce and nothing to clean up between deploys.

## Editing the policies

`terms.html` and `privacy.html` are hand-maintained. When the tool's data
handling or the APIs it uses change, update both pages and their
"Last updated" dates in the same pull request. Contact details live in both
pages; keep them consistent.

## License

No license is declared for this repository. The text and images are the
channel owner's content and are not offered for reuse.
