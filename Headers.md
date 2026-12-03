## Headers

| Field | Header | Meaning |
| --- | --- | --- |
| `country` | `CF-IPCountry` | Two letters, uppercased. `XX` and `T1` are dropped |
| `connecting_ip` | `CF-Connecting-IP` | Parsed as an IP address |
| `accept_language` | `Accept-Language` | Tags sorted by `q`, highest first. `*` is skipped |
| `user_agent` | `User-Agent` | Browser family, version, and device class |
| `screen_width`, `screen_height` | `X-Screen-Width`, `X-Screen-Height` | Optional pixels sent by your page |
| `host` | `Host` | Used only to notice `localhost` and `.local` |

A missing `q` means `1.0`. A `q` outside `0.0..=1.0`, or a `q` that is not a number, leaves that tag at `1.0`.

`X-Forwarded-For` is not read. If you terminate TLS yourself and still want an address, pass the address you already trust as `connecting_ip`.
