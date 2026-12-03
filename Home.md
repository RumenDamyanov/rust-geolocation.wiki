## rumenx-geolocation

`rumenx-geolocation` reads a visitor from headers. Country comes from Cloudflare. The crate does not geocode an IP address and does not serve HTTP.

This is beta `0.1.0-beta.1`.

Repository: [RumenDamyanov/rust-geolocation](https://github.com/RumenDamyanov/rust-geolocation)

### Start here

- [Installation](Installation)
- [Quick start](Quick-Start)
- [Examples](Examples)
- [Headers](Headers)
- [Development](Development)

### How this crate differs

- You pass strings. There is no request type and no middleware.
- `X-Forwarded-For` is ignored.
- The language list belongs to your site. [go-geolocation](https://github.com/RumenDamyanov/go-geolocation) ships a built-in country table.
- Browser detection is a short token list, not a full user-agent database.

The other geolocation packages are [php-geolocation](https://github.com/RumenDamyanov/php-geolocation) and [go-geolocation](https://github.com/RumenDamyanov/go-geolocation). The other Rust crates include [rust-chatbot](https://github.com/RumenDamyanov/rust-chatbot), [rust-sitemap](https://github.com/RumenDamyanov/rust-sitemap), and [rust-seo](https://github.com/RumenDamyanov/rust-seo). Each has its own API.
