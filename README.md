# Shields Up 🛡️

A security crash course where your code is the ship. No coding or security experience needed: every word gets explained the first time you meet it.

Planet 1 of 5 is built. It teaches cross-site scripting (XSS): what it is, how to spot it in code, how to fix it, how to test the fix and how to write the bug report.

## Try It

Open `index.html` in any browser. It's one page with no build step and no outside requests: the fonts live in `fonts/`, so the page works offline.

## Check It

```bash
node tests/quality-gate.mjs
```

The Quality Gate checks for placeholders, broken links, missing alt text, outside requests and sound that plays on its own. The same check runs on GitHub for every push and pull request.

## License

The code is MIT. The lesson content is © 2026 EdgeCaseWrangler. See `NOTICE.md` for what each covers.
