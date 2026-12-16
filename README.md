# jamallyons/tap

Homebrew formulas for [Ferros](https://github.com/JamalLyons/ferros), a standalone debugger for Rust programs on macOS on Apple Silicon.

```sh
brew install jamallyons/tap/ferros
```

The formula builds Ferros from source and signs it with the debugger entitlement macOS requires, so it can attach to processes without `sudo`. `brew install --HEAD jamallyons/tap/ferros` builds `trunk`.

## How do I install packages?

`brew install jamallyons/tap/<package>`

You can also run `brew tap jamallyons/tap` and then install by name.
If a formula and a cask share a name, use `brew install --cask` to select the cask.

Or, in a `brew bundle` `Brewfile`:

```ruby
tap "jamallyons/tap"
brew "<formula>"
cask "<cask>"
```

## Documentation

`brew help`, `man brew` or check [Homebrew's documentation](https://docs.brew.sh).
