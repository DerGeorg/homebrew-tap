# homebrew-tap

Homebrew casks for Georg's macOS apps.

```sh
brew tap dergeorg/tap https://gitlab.dergeorg.at/mac/homebrew-tap.git
brew trust --cask dergeorg/tap/gamepadbridge
brew install --cask gamepadbridge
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
