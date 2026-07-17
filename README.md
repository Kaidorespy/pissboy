# Piss Boy

> ⚠️ **Status: untested.** Built in a single automated pass and not yet tested or used by a human. Expect bugs. Bug reports and PRs welcome.

A privacy/leak checker, part of `toolbox` — a small pile of honest, non-bloated
alternatives to scummy commercial software.

Piss Boy is a single self-contained HTML file that shows you what a website
can trivially learn about you: your public IP, whether WebRTC leaks your real
IP around a VPN, your browser fingerprint surface, a best-effort DNS resolver
comparison, and a permissions snapshot for its own origin. No build step, no
backend, no analytics, no cookies, no external JS/CSS dependencies — it's one
`.html` file you can email to someone and they just double-click it.

## How to open it

- **Easiest:** double-click `index.html`, or open it in a browser via
  `File > Open`. All five checks work off `file://` in modern Chrome/Firefox
  because those browsers treat `file://` as a secure context.
- **Alternative:** serve it locally, e.g. `python3 -m http.server` in this
  directory, then visit `http://localhost:8000/`. Do this if your browser or
  an extension blocks `fetch()` from `file://` origins.
- Click "Run every check" at the top to run all five sections in sequence, or
  run each section's button individually.
- Requires internet access for sections 1, 2, and 4 (they talk to public
  IP/STUN/DoH services). Section 3 and 5 work fully offline.

## What each section does

1. **Public IP** — fetches `https://api.ipify.org?format=json` and shows it.
2. **WebRTC leak test** — opens an `RTCPeerConnection` against Google's public
   STUN server, gathers ICE candidates, and classifies them (local `host`,
   public `srflx`, or `relay`). If a public `srflx` IP shows up, that's a
   classic VPN-bypass leak — compare it against the IP in section 1.
3. **Fingerprint surface** — draws a small canvas scene, hashes it
   (SHA-256 via `crypto.subtle` when available, falling back to a simple
   non-cryptographic hash otherwise), and lists free-for-the-taking
   `navigator`/`screen` properties (UA, platform, languages, CPU cores,
   device memory, screen resolution, color depth, timezone, etc.) with a
   plain-language "why this matters" summary.
4. **DNS resolver check (best-effort)** — queries Cloudflare's and Google's
   DNS-over-HTTPS JSON endpoints directly from the browser and shows what
   each returns for `cloudflare.com`. The UI is explicit that this is **not**
   a real DNS leak test (see Known Limitations).
5. **Permissions snapshot** — uses `navigator.permissions.query()` for
   camera, microphone, geolocation, and notifications, scoped to this page's
   own origin only.

## Known limitations

- **DNS check is not a real leak test.** A genuine DNS leak test requires a
  backend server that mints a unique, unguessable subdomain and logs which
  resolver's IP shows up when it gets resolved — that's the only way to see
  what your OS/VPN actually uses for ordinary DNS. Browser JS can't do that;
  it can only make normal HTTPS requests to DoH endpoints, which bypasses the
  OS resolver entirely. This section says so directly in the UI instead of
  faking confidence.
- **Permissions snapshot is single-origin.** `navigator.permissions` is
  scoped per-origin by design, so this can only ever show permission state
  for Piss Boy itself, not a cross-site audit of everywhere you've granted
  camera/mic/location access.
- **WebRTC leak test depends on browser mitigations.** Modern Chrome/Firefox
  obfuscate local IPs behind random `.local` mDNS hostnames by default, which
  is good for you but means the "local IP" leak this technique was originally
  famous for is mostly closed now. The test still correctly reports if a
  public (`srflx`) address leaks, which is the scarier case.
- **Fingerprint "identifiability" summary is a plain-language heuristic**,
  not a rigorous entropy/uniqueness calculation (e.g. no comparison against a
  real-world distribution of fingerprints like Panopticlick/AmIUnique does).
- **No persistence or history.** Nothing is stored between runs; refreshing
  the page clears everything (this is intentional — no server, no cookies).
- Some checks (IP, WebRTC STUN, DoH queries) require outbound internet access
  to third-party services (ipify, Google STUN, Cloudflare/Google DoH) — this
  is unavoidable for a zero-backend static file, but worth being upfront
  about since it's not literally 100% "nothing leaves your machine."

## Ideas for the next iteration

1. **Real DNS leak test via a tiny backend.** Generate a random subdomain
   client-side, point it at a server you control with wildcard DNS, have the
   server log the source IP of every incoming resolution, then poll from the
   page. This is the only way to genuinely detect which resolver(s) your
   traffic actually uses.
2. **Browser extension for cross-site permission auditing.** A real fix for
   limitation #2 above — enumerate permissions granted across every origin
   in the browser profile, flag stale/forgotten grants (e.g. camera access
   from a video-call site you used once three years ago), and let the user
   revoke in bulk.
3. **Geolocation precision check.** Prompt for geolocation permission and,
   if granted, show the actual lat/long/accuracy radius returned — most
   people don't realize "approximate" location from Wi-Fi/IP can still be
   accurate to a city block.
4. **Header/TLS fingerprint via a companion backend endpoint.** Client JS
   can't see its own outgoing HTTP headers or TLS ClientHello, but a tiny
   backend could echo back exactly what the server saw (Accept-Language
   order, header casing, TLS/JA3 fingerprint) — another leak vector entirely
   invisible from pure client-side JS.
5. **Historical/comparison mode.** Let a user save a fingerprint snapshot
   locally (localStorage, still no server) and re-run later to see exactly
   which signals changed — useful for testing whether a privacy tool/browser
   setting actually changed anything.
