## Examples

### Choose a language

```rust
use rumenx_geolocation::LanguageMap;

let mut map = LanguageMap::new();
map.insert("CA", vec!["en".into(), "fr".into()]).unwrap();
let choice = map.choose("ca", &visitor.languages, &["fr"]);
```

The browser tag `fr-CA` matches `fr` when the site offers `fr`. If the browser does not match, the first country language that the site offers is used. An unknown country returns `None`. Calling `insert` again for the same country replaces the list.

### What the user agent becomes

| Token in the user agent | Result |
| --- | --- |
| `Edg/` | Edge |
| `Chrome/` or `Chromium/` | Chrome |
| `Firefox/` | Firefox |
| `Version/` together with `Safari/` | Safari |
| `iPad` or `tablet` | Tablet |
| `mobile`, `iphone`, or `android` | Mobile |

Edge is checked before Chrome because Edge user agents also contain `Chrome/`. A tablet is checked before a phone.

### Copy the headers in your server

This crate does not depend on Axum or Laravel Rust. Copy the header values in the handler and pass them in:

```rust
use rumenx_geolocation::{Headers, Visitor};

let visitor = Visitor::from_headers(Headers {
    country: country_header.as_deref(),
    connecting_ip: ip_header.as_deref(),
    accept_language: language_header.as_deref(),
    user_agent: user_agent.as_deref(),
    screen_width: width_header.as_deref(),
    screen_height: height_header.as_deref(),
    host: host.as_deref(),
});
```

Each `*_header` value is an `Option<String>` from your server. Pass the values Cloudflare set, not values a browser can invent on an origin that is not behind Cloudflare.
