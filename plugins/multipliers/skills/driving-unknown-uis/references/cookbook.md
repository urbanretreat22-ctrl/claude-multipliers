# Cookbook: driving an unknown UI

Generic, copy-paste starting points. Adapt paths, ports, and endpoints to your environment. Paths shown for macOS + Chrome; adjust for your OS and browser.

## 1. Launch a controllable, persistent browser

```bash
# A control port AND a persistent profile. Log in by hand once in this window;
# cookies persist to the profile, so future automation is already authenticated.
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/.automation-profile"
```

## 2. Confirm the control channel is live

```bash
curl -s http://localhost:9222/json/version   # returns CDP metadata = it is up
curl -s http://localhost:9222/json           # lists attachable targets (tabs)
```

If this fails, it is almost always (a) the profile is locked by an already-running
browser, or (b) another CDP client already holds the port. One driver per port.

## 3. Attach from code (do not launch your own browser)

```python
# Playwright (Python) — attach to the warm, logged-in browser
from playwright.sync_api import sync_playwright
p = sync_playwright().start()
browser = p.chromium.connect_over_cdp("http://localhost:9222")
page = browser.contexts[0].pages[0]
```

```javascript
// Puppeteer (Node) — same idea
const browser = await puppeteer.connect({ browserURL: "http://localhost:9222" });
const [page] = await browser.pages();
```

## 4. Recon: watch what the UI actually calls

```javascript
// Run in the page (or via page.evaluate). Log every fetch/XHR to see the real API.
const origFetch = window.fetch;
window.fetch = (...args) => { console.log("FETCH", args[0], args[1]?.method || "GET"); return origFetch(...args); };
```

In DevTools: open Network, filter to Fetch/XHR, trigger one interaction, then
right-click a request → "Copy as cURL" to get the exact shape including auth headers.

## 5. Harvest auth + replay the internal API (rung 1)

```bash
# Replay a captured request with the session's own auth
curl 'https://app.example.com/api/v2/records?page=1' \
  -H 'authorization: Bearer <token-from-recon>' \
  -H 'content-type: application/json'
```

```python
# Same request, driven from code so you can loop, parse, and resume
import requests
auth = {"authorization": "Bearer <token>", "content-type": "application/json"}
for n in range(1, last_page + 1):
    r = requests.get(url, headers=auth, params={"page": n})
    if r.status_code == 401:
        raise SystemExit("token expired — re-harvest from a live session")  # never treat 401 as 'no data'
    rows = r.json()["data"]
```

## 6. Extract structured records from the live DOM (rung 2/3)

```javascript
// Return an array of objects, not a screenshot
[...document.querySelectorAll('[data-row]')].map(el => ({
  name:  el.querySelector('.name')?.innerText.trim(),
  value: el.querySelector('.value')?.innerText.trim(),
}))
```

```python
rows = page.evaluate("""() =>
  [...document.querySelectorAll('[data-row]')].map(el => ({
    name: el.querySelector('.name')?.innerText.trim(),
    value: el.querySelector('.value')?.innerText.trim(),
  }))
""")
```

## 7. Verify an action landed (do not trust "success")

```python
page.click("button[type=submit]")
page.wait_for_selector(".confirmation", timeout=30000)   # evidence the state changed
assert page.query_selector(".confirmation"), "submit did not land — do not report success"
```

## 8. Surface traps: iframes, overlays, downloads

```python
# Iframe: the element is one document down. Switch into the frame first.
frame = page.frame_locator("iframe#payment")
frame.locator("#card-number").fill("...")

# Shadow DOM: Playwright pierces open shadow roots automatically with CSS/text;
# for manual reach, go through the host in JS:
page.evaluate("() => document.querySelector('my-widget').shadowRoot.querySelector('button').click()")

# Blocking overlay: dismiss it BEFORE any real click, or your click hits the overlay.
page.locator("button:has-text('Accept')").click()  # or remove it:
page.evaluate("() => document.querySelector('.cookie-modal')?.remove()")

# Upload: drive the file chooser, not a selector.
with page.expect_file_chooser() as fc:
    page.click("text=Upload")
fc.value.set_files("/path/to/file.pdf")

# Download: set an explicit behavior and capture the saved file.
with page.expect_download() as dl:
    page.click("text=Export")
dl.value.save_as("/path/to/out.csv")
```

## 9. Print any page to a clean, shareable PDF

```bash
chrome --headless=new --no-pdf-header-footer \
  --print-to-pdf=out.pdf "file://$PWD/page.html"
# For visual QA of the result:
pdftoppm -png -r 110 out.pdf pg   # then look at every page
```

## Failure library (the traps that cost real hours)

- **The silent 401** — harvested token expired, endpoint returns empty, you read it as "no data". Detect the 401 explicitly and re-harvest.
- **Port already in use** — "cannot connect to 9222" is a locked profile or a second client, not a broken tool.
- **Trusting "success"** — the call was sent, the state never changed. Always confirm the result.
- **Calling it broken too early** — judged a slow-painting UI dead at 12s, or measured desktop when users are mobile.
- **The unconfigured log** — logging calls that go nowhere because logging was never set up; the job "runs" and tells you nothing.
- **Screenshotting to read** — burning vision tokens to read text a markdown pull would have handed you for a fraction of the cost.
