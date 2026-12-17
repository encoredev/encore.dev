<div align="center">
  <a href="https://encore.dev"><img width="189px" src="https://encore.dev/assets/img/logo.svg" alt="Encore"></a>
</div>

# Encore v1 Go runtime API

<div align="center">

[![Go Reference](https://pkg.go.dev/badge/encore.dev.svg)](https://pkg.go.dev/encore.dev) [![MPL-2 License](https://img.shields.io/github/license/encoredev/encore.dev?style=flat-square)](LICENSE)

</div>

The `encore.dev` Go module defines the public API for the [Encore v1 framework](https://encore.dev/docs/v1/go).
V1 apps use an `encore.app` manifest and declare endpoints with `//encore:api`.

For new projects or apps with `encore.app.json`, use the
[Cloud SDK for Go](https://encore.dev/docs/go) ([`sdk.encore.dev/v2`](https://pkg.go.dev/sdk.encore.dev/v2)).
To move an existing v1 app, see the [migration guide](https://encore.dev/docs/migrate-from-v1).

## Using the v1 module

To add the API contract to a v1 app, run this in the app's Go module.

```bash
go get encore.dev
```

The Encore compiler supplies the [v1 runtime implementation](https://github.com/encoredev/encore/tree/v1/runtimes/go)
when it builds your app. Use `encore run` and `encore test` to run and test the app.
