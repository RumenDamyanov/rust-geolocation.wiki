## Quick start

```rust
use rumenx_geolocation::{Headers, Visitor};

let visitor = Visitor::from_headers(Headers {
    country: Some("BG"),
    connecting_ip: Some("203.0.113.8"),
    accept_language: Some("bg,en;q=0.8"),
    user_agent: Some("Mozilla/5.0 Chrome/122.0.0.0"),
    screen_width: Some("1280"),
    screen_height: Some("800"),
    host: Some("example.com"),
});

assert_eq!(visitor.country.as_deref(), Some("BG"));
assert_eq!(visitor.preferred_language(), Some("bg"));
```

`XX` and `T1` become no country. A connecting IP that is not an IP address is ignored. Both width and height must be positive integers before a screen size is set.

`local_development` is true when the country is missing, the host contains `localhost` or `.local`, or the address is loopback or private.
