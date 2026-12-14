# Mini Web Tools · 网页小工具箱

A small collection of everyday web tools in a single HTML file. No build step, no dependencies, no tracking — everything runs locally in your browser.

**Live demo:** https://acebaoge.github.io/mini-web-tools/

## Tools

- **Calculator** — expression calculator with parentheses and keyboard support (safe parser, no `eval`)
- **Unit Converter** — length, weight and temperature
- **Percentage** — percent-of and percentage change
- **Date Difference** — days between dates, add/subtract days
- **Password Generator** — cryptographically secure random passwords
- **JSON Formatter** — format, minify and validate JSON
- **Timestamp Converter** — Unix timestamp ⇄ date/time
- **BMI Calculator** — body mass index with reference ranges

## Run locally

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Privacy

All tools run client-side. Nothing you type is sent anywhere.

## License

MIT
