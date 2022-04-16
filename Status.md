## Supported Encoding Libraries

| Status             | Encoding   | Header            | Go Library used                                                                   | Notes |
|--------------------|------------|-------------------|-----------------------------------------------------------------------------------|-------|
| :white_check_mark: | `gzip`     | `gzip`            | [compress/gzip](https://pkg.go.dev/compress/gzip)                                 | |
| :x:                | `brotli`   | `br`              | [github.com/andybalholm/brotli](https://pkg.go.dev/github.com/andybalholm/brotli) | As of `v0.4.2` support for `brotli` has been removed. It appears `yaegi` [does not yet support brotli in runtime compilation](https://traefik.io/blog/traefik-hackaethon-is-a-wrap/) |
| :white_check_mark: | `zlib`     | `deflate`         | [compress/zlib](https://pkg.go.dev/compress/zlib)                                 | |
| :x:                | `lzw`      | `compress`        | [compress/lzw](https://pkg.go.dev/compress/lzw)                                   | This compression's use is limited and will likely not be implemented |
| :white_check_mark: | `identity` | `identity` or ` ` | `(not compressed)`                                                                | |
