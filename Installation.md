## Required apps/packages

- Node.js
  - npm
  - grunt-cli
- Ruby / Gem
  - compass
- [Go 1.4+](#howtogo)

Maud needs to connect to a MongoDB server on startup; by default, it will try to connect to `localhost:27017`, but a different location can be specified with the `-dburl` flag.

## Installation

1. Clone the repo `git clone https://github.com/hamcha/maud`
2. Get inside `cd maud`
3. Install the deps `npm install` (requires npm and compass)
4. Change the stuff in `info.json`
5. `make` (requires grunt-cli and the deps)
6. You're there, just check the options `./maud -h`

## Extra

### Keeping it safe

Maud doesn't manage bans and doesn't even do HTTPS (which means basic auth is totally unencrypted and interceptable) so it's advisable you use a HTTPS reverse proxy (such as nginx) to mitigate this problems.

<a name="howtogo"></a>
### How to Go 1.4+

Step 1.

    git clone https://github.com/golang/go --branch release-branch.go1.4 --single-branch
    cd go/src
    bash all.bash

Step 2. Add go/bin to your `$PATH` (or `ln -s` the files somewhere)

Step 3. Remember to set `$GOPATH` to somewhere