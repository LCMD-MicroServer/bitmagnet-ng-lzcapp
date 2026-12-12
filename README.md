# bitmagnet-ng LazyCat adapter

Builds the `bitmagnet-ng` `.lpk` package for LazyCat from `ghcr.io/harry2687/bitmagnet-ng`.

## Usage

- Run **Actions → Build bitmagnet-ng LPK → Run workflow**.
- The workflow also runs daily and on pushes to `main`.
- When a newer `ghcr.io/harry2687/bitmagnet-ng` tag appears, it builds the LPK, updates the package, and publishes a GitHub Release named `v<version>`.
- Download `community.lazycat.app.bitmagnet-v<version>.lpk` from the Release.
- No private or official store submission is performed.
