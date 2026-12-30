# homebrew-tap

Homebrew casks for Georg's macOS apps.

```sh
brew tap dergeorg/tap
brew trust --cask dergeorg/tap/gamepadbridge
brew install --cask gamepadbridge
```

`brew tap` reads the copy on [GitHub](https://github.com/DerGeorg/homebrew-tap), which GitLab keeps up
to date. A tap added earlier from `gitlab.dergeorg.at` keeps working. To switch it over (Homebrew
asks for trust again when the address changes):

```sh
brew tap --custom-remote dergeorg/tap https://github.com/DerGeorg/homebrew-tap
brew trust --cask dergeorg/tap/gamepadbridge
```

The `brew trust` step is not boilerplate. A cask is executable Ruby, so
Homebrew refuses to load one from a third-party tap until you say you
trust it. Read the cask first — it is 50 lines.

| Cask | What |
|------|------|
| [`gamepadbridge`](Casks/gamepadbridge.rb) | Use Xbox wireless controllers on a Mac through the Xbox Wireless Adapter — [source](https://gitlab.dergeorg.at/mac/gamepadbridge) |

Each cask ships the signed, notarized build rather than building from
source: GamepadBridge's virtual HID entitlement is authorized by a
provisioning profile embedded at signing time, so a locally built copy
would not have it and would fail without saying why.
