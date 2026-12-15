# Green Machine site

Public homepage and privacy policy for Green Machine, served by GitHub Pages from `main` at the repository root.

## Live pages

- Homepage: https://hsaab.github.io/green-machine-site/
- Privacy policy: https://hsaab.github.io/green-machine-site/privacy.html

## Logged-out checks (December 15, 2026)

```
curl -s -o /dev/null -w '%{http_code}' https://hsaab.github.io/green-machine-site/
200
curl -s -o /dev/null -w '%{http_code}' https://hsaab.github.io/green-machine-site/privacy.html
200
```

The homepage links to `privacy.html` and the privacy policy links back to `index.html`. Both links return 200.

## Contact

The contact on the privacy policy is the owner's contact address shown on that page.
