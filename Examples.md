# theme.park Support

### traefik.yml

Add the following to your static `traefik` config. 

```yaml
pilot:
  token = "xxxx" # Update to your pilot token

experimental:
  plugins:
    rewrite-body:
      modulename: "github.com/packruler/rewrite-body"
      version: "v0.5.1"
```

### (dynamic)/middleware.yml

```yaml
# We are able to utilize Go templates (https://pkg.go.dev/text/template) in here which can make defining these much easier

# You can add the following line (including the comment flag (`#`) so YAML processing doesn't freak out
# {{ $theme := "nord" }}

http:
  middlewares:
    sonarr-theme:
      plugin:
        rewrite-body:
          rewrites:
            - regex: </head>
              # Now we can reference that variable in our regex replacement for easy consistency
              replacement: <link rel="stylesheet" type="text/css" href="https://theme-park.dev/css/base/sonarr/{{ $theme }}.css"></head>
```

In the above example you can set the environment variable `THEME` to the name of the theme you want to use. Update `sonarr` to match the app base.

### (dynamic)/headers.yml (optional)

```yaml
http:
  middlewares:
    theme-headers:
      headers:
        customRequestHeaders:
          accept-encoding: gzip;1.0,deflate;0.5,identity;0.1
```

This is an example of how to set request headers to prioritize supported encoding. Brotli support is technically included but is not reliable yet.
