# caddy-anubis

> **Warning: Not Production Ready**
>
> This module has no unit or integration tests. Use at your own risk. Contributions and testing are welcome.

A [Caddy](https://caddyserver.com) module that integrates [Anubis](https://github.com/TecharoHQ/anubis) proof-of-work bot protection as middleware.

Anubis presents visitors with a lightweight SHA-256 proof-of-work challenge before granting access to your upstream service. Once solved, a JWT cookie is issued and subsequent requests pass through without interruption.

## Building

Requires [xcaddy](https://github.com/caddyserver/xcaddy):

```bash
xcaddy build \
  --with github.com/X-rays5/caddy-anubis \
  --replace 'github.com/TecharoHQ/anubis=github.com/X-rays5/anubis@v1.28.2-embed'
```

> The `--replace` flag is required because the upstream Anubis module does not ship its embedded static assets in the Go module distribution. The fork at `github.com/X-rays5/anubis` includes these assets. The replacement is needed because the fork keeps the upstream module path (`github.com/TecharoHQ/anubis`) so it stays rebasable onto upstream releases.

## Caddyfile Usage

```caddy
:443 {
    anubis {
        difficulty 4
    }

    reverse_proxy localhost:8080
}
```

### Minimal (all defaults)

```caddy
anubis
```

### All Options

> Directives marked as flags take **no value**; writing `cookie_partitioned true` is a config error.

```caddy
anubis {
    # PoW difficulty (number of leading hex zeros required). Default: 4
    difficulty 4

    # Path to a custom bot policy YAML file
    policy_file /etc/anubis/policy.yaml

    # Cookie settings
    cookie_secure true
    cookie_same_site lax
    cookie_expiration 168h
    cookie_prefix myapp
    # Set at most one of cookie_domain / cookie_dynamic_domain:
    cookie_domain example.com
    # cookie_dynamic_domain
    # cookie_partitioned  (requires cookie_secure=true and cookie_same_site=none)

    # JWT signing (mutually exclusive; omit both to auto-generate an ed25519 key)
    ed25519_private_key_hex <64-char-hex-seed>
    # hs512_secret <secret-string>

    # JWT restriction header (bind JWT to a header value, default: X-Real-IP)
    jwt_restriction_header X-Real-IP
    # Set to "" to disable restriction
    # jwt_restriction_header ""

    # Include difficulty in JWT claims (flag)
    difficulty_in_jwt

    # Open Graph tag passthrough for link previews
    og_passthrough
    og_cache_consider_host
    og_expiry_time 24h

    # Serve a robots.txt that disallows all bots (flag)
    serve_robots_txt

    # URL prefix for Anubis (for sub-path deployments)
    base_prefix /myapp
    strip_base_prefix

    # Webmaster email shown on reject pages
    webmaster_email admin@example.com

    # Allowed redirect domains after challenge completion
    redirect_domains example.com cdn.example.com

    # Public URL override
    public_url https://example.com

    # Deprecated, no effect: the simplified explanation is always used (flag)
    # use_simplified_explanation

    # Force a specific language
    forced_language en

    # Upstream target. Only used when Anubis itself proxies; in Caddy
    # middleware mode the next handler in the chain is the upstream.
    # target https://localhost:8080
    # target_host localhost
    # target_sni localhost
    # target_insecure_skip_verify  (flag)

    # Log level for Anubis internals
    log_level INFO
}
```

## Important Notes

### X-Real-Ip Header

The module automatically sets the `X-Real-Ip` header from the request's remote address. **Client-provided headers such as `X-Forwarded-For` or `X-Real-Ip` are ignored to prevent IP spoofing.**

If Caddy is behind a trusted proxy, configure `trusted_proxies` so Caddy validates the real client IP:

```caddy
:443 {
    trusted_proxies 10.0.0.0/8
    client_ip_headers X-Forwarded-For

    anubis {
        difficulty 4
    }

    reverse_proxy localhost:8080
}
```

Without `trusted_proxies`, the header will contain the proxy's IP address. This is safe but may affect IP-based rate limiting and JWT binding.

### Cookie Security over HTTP

When testing over plain HTTP (no TLS), disable secure cookies:

```caddy
anubis {
    cookie_secure false
    cookie_same_site lax
}
```

Browsers reject `Secure` cookies over HTTP, which will cause the challenge flow to fail.

### Directive Order

The module registers its own directive order (immediately after `templates`), so `anubis` runs before `reverse_proxy` and `file_server` without any global `order` option.

## JSON Config

The module is registered as `http.handlers.anubis`. All Caddyfile options map to JSON fields:

```json
{
    "handler": "anubis",
    "difficulty": 4,
    "cookie_secure": true,
    "cookie_same_site": "lax",
    "serve_robots_txt": true
}
```

## License

ISC
