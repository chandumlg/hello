# mitmproxy

mitmproxy is a programmable proxy that lets you see, modify, record, and replay the HTTP(S) traffic between a client and a server, without changing either one's code.

## Primary use cases

Logs show what a service says it sent. When an SDK, sidecar, or vendor library sits between your code and the wire, you often need to see what was really sent. Packet captures show only ciphertext for TLS. mitmproxy terminates TLS on both sides: it presents the client with a certificate signed by its own local CA, opens a separate TLS connection to the real server, and gives you the plaintext in between.

It comes as three programs that share one engine:

| Command | Interface | Use it for |
| --- | --- | --- |
| `mitmproxy` | terminal UI | interactive debugging over SSH |
| `mitmweb` | browser UI | browsing traffic, similar to browser dev tools |
| `mitmdump` | command line | scripts, CI, recording |

Typical adopters:

- **AI engineers**: seeing the exact prompt, tool schemas, and retries that an agent framework sends to a model API.
- **Platform and backend engineers**: debugging third-party SDKs, webhooks, and auth headers, or testing how a client handles 503s and slow responses.
- **Mobile and security engineers**: inspecting app traffic on devices and in applications they are authorized to test.

Adopt it as a development and test tool. It isn't a production gateway; use something like Envoy for that. For permanent, hand-written stubs in a test suite, WireMock is a better fit. For faults below HTTP, such as dropped TCP connections, use Toxiproxy.

## Basic usage

These commands were run with mitmproxy 12.3.2 on Linux against small local HTTP and HTTPS servers. The terminal and browser UIs were not exercised.

### 1. Capture traffic and look at it

```bash
pip install mitmproxy
mitmdump --listen-host 127.0.0.1 -p 8080 -w traffic.mitm
```

The first run creates a CA in `~/.mitmproxy`. In another shell, send a request through the proxy and trust that CA for this one command:

```bash
curl -x http://127.0.0.1:8080 \
     --cacert ~/.mitmproxy/mitmproxy-ca-cert.pem https://example.com/
```

For a program that you can't pass flags to, environment variables often work:

```bash
HTTPS_PROXY=http://127.0.0.1:8080 \
SSL_CERT_FILE=~/.mitmproxy/mitmproxy-ca-cert.pem python app.py
```

The CA variable depends on the client: Python's `requests` uses `REQUESTS_CA_BUNDLE`, and Node uses `NODE_EXTRA_CA_CERTS`.

Stop the proxy with Ctrl-C, then query the recording:

```bash
mitmdump -nr traffic.mitm "~u inventory"                 # filter by URL regex
mitmdump -nr traffic.mitm --flow-detail 3 "~u health"    # headers and full bodies
mitmdump -nr traffic.mitm --set hardump=traffic.har      # export for browser dev tools
```

`-n` means "don't start a proxy" and `-r` reads a file.

### 2. Inject faults with a Python addon

An addon is a Python class or module whose method names match events. Save this as `faults.py`:

```python
import asyncio

from mitmproxy import ctx, http


class Faults:
    def __init__(self):
        self.seen = 0

    def load(self, loader):
        loader.add_option("fail_every", int, 3, "Fail every Nth matching request")

    async def request(self, flow: http.HTTPFlow) -> None:
        if not flow.request.path.startswith("/inventory"):
            return
        self.seen += 1
        await asyncio.sleep(0.2)
        if self.seen % ctx.options.fail_every == 0:
            flow.response = http.Response.make(
                503, b'{"error":"injected"}',
                {"Content-Type": "application/json", "Retry-After": "1"},
            )


addons = [Faults()]
```

```bash
mitmdump -p 8081 --mode reverse:http://127.0.0.1:9000 -s faults.py --set fail_every=2
```

Reverse mode stands in front of one server, so you only change the client's base URL. There are no proxy settings, and no CA to trust when the client connects over plain HTTP. In my test, every request took about 200 ms and every second one returned 503. Setting `flow.response` in the `request` hook means the real server is never called.

### 3. Replay a recording with the server offline

```bash
mitmdump -p 8082 --mode reverse:http://127.0.0.1:9000 \
  --server-replay traffic.mitm \
  --set connection_strategy=lazy \
  --set server_replay_reuse=true \
  --set server_replay_extra=404
```

Recorded requests now get their recorded responses, and anything else gets a 404. All three settings matter:

- `connection_strategy=lazy`: by default the proxy contacts the server first. With the server down, my replay failed with an empty reply until I set this.
- `server_replay_reuse=true`: otherwise each recorded response is served only once.
- `server_replay_extra=404`: the default is `forward`, which silently sends unmatched requests to the real server.

## Common pitfalls

- **Recordings contain secrets.** Tokens, cookies, and bodies are saved in plaintext. Scrub headers in the `response` hook, not `request`: changes made in `request` reach the server and break authentication. Handle `error` too, because failed requests skip `response`; without it, my test token ended up in the file. Bodies need their own handling.

  ```python
  def scrub(flow):
      for name in ("authorization", "cookie", "x-api-key"):
          if name in flow.request.headers:
              flow.request.headers[name] = "REDACTED"
      if flow.response:
          flow.response.headers.pop("set-cookie", None)

  def response(flow): scrub(flow)
  def error(flow): scrub(flow)
  ```

- **Guard the CA key.** Anyone holding `~/.mitmproxy/mitmproxy-ca.pem` can impersonate any site to a machine that trusts the CA. Prefer per-command trust to installing it system-wide, never share one CA across a team, and remove it when you're done.
- **Streaming responses are buffered by default.** This makes token-by-token LLM output arrive all at once. A 1.5-second event stream delivered its first byte after 1.5 s through the default proxy, and after 4 ms once `flow.response.stream = True` was set in a `responseheaders` hook. Streamed bodies aren't recorded unless you also set `store_streamed_bodies=true`.
- **No traffic showing up usually means the client bypassed the proxy.** Some clients ignore proxy variables, and `NO_PROXY` often lists localhost. A lowercase `https_proxy` can also override the uppercase one, which happened in my Python test.
- **Certificate pinning defeats interception.** Pinned apps will reject the proxy's certificate. Use a debug build with pinning off, or pass those hosts through untouched with `--ignore-hosts`.
- **It listens on all interfaces by default.** Public source addresses are blocked, but others on your local network can use the proxy. Add `--listen-host 127.0.0.1` unless you're connecting a phone or another machine.
- **Don't fix upstream TLS errors with `--ssl-insecure`.** That turns off verification of the real server. For an internal CA, use `--set ssl_verify_upstream_trusted_ca=ca.pem`.
- **Only intercept traffic you're authorized to see.** On shared or production systems, that includes other people's credentials and personal data.
