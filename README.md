# LiveProfessor for Bitfocus Companion

Use the same four Stream Deck+ knobs to control different LiveProfessor parameters on different Companion pages. This fork adds **4–128 configurable rotary endpoints** per connection. An endpoint is a numbered mapping, not a physical knob.

**WD.5 is a test build.** Automated tests and a local UDP loopback check passed. Physical Stream Deck+ and LiveProfessor behavior still needs verification. Try it on a copy of your show before using it live.

## Set up eight assignments on four knobs

1. In LiveProfessor (2023.0.8 or newer), add a **Companion** controller under Hardware Controllers.
2. In the Companion connection for this fork, enter the LiveProfessor computer’s IPv4 address. Use `127.0.0.1` if both apps run on the same computer. Match the OSC ports in both apps: LiveProfessor receives commands on `8010` and sends feedback to Companion on `8011` by default.
3. Set **Rotary endpoints** to `8` and save. In **Presets → Rotaries**, place the numbered presets on your pages and the corresponding **Rotary Label** presets above them.
4. Assign each ID to a plugin parameter in LiveProfessor. Hold a knob while turning for fine adjustment.

| Example page     | Knob 1        | Knob 2        | Knob 3     | Knob 4      |
| ---------------- | ------------- | ------------- | ---------- | ----------- |
| Vocal compressor | 1 · Threshold | 2 · Ratio     | 3 · Attack | 4 · Release |
| Vocal reverb     | 5 · Decay     | 6 · Pre-delay | 7 · Tone   | 8 · Mix     |

Set the count to the **highest ID you use**. Reuse an ID on multiple pages to control the same parameter. The module does not create pages automatically.

New connections start at four. The upgrade script preserves saved counts and sets older connections without a count to 128 so high IDs remain available. Lowering the count disables higher IDs without deleting their placements.

## If a knob doesn't respond

After startup, a host change or re-enabling an endpoint, the module waits for a position from LiveProfessor before sending an adjustment. This avoids jumping to a guessed value. Check that `/Companion/RotaryN` arrives with a value from 0 to 1, where `N` is the endpoint number. Feedback must come from the configured IPv4 address. A dash means no display value has arrived; display text alone does not establish position.

Before a show, check the first turn after a page or host change, confirm the label matches the plugin, and test your highest assigned ID. See [module help](companion/HELP.md) for cues, snapshots, buttons and other controls.

## Build and test

Use Node.js 26.5 or later in the 26.x series and Yarn 4.13.0. From the repository root:

```sh
yarn install --immutable
yarn test
yarn package
```

The build produces a versioned `audiostrom-liveprofessor-*.tgz` package. Use a Companion build that supports the Node 26 module runtime.

[Original Bitfocus module](https://github.com/bitfocus/companion-module-audiostrom-liveprofessor) · [Upstream proposal #52](https://github.com/bitfocus/companion-module-audiostrom-liveprofessor/pull/52) · [License](LICENSE)
