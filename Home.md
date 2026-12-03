Start with the [repository README](https://github.com/alyx/fluxer-native#readme) to build and run the app.

## Linux desktop integration

After building, install the launcher and icon for your user with `python3 scripts/install_desktop_entry.py`. Use `--binary` to point at a build outside `target/debug/fluxer-desktop`.

The Desktop settings control the tray icon and whether closing the window hides it. Close-to-tray needs a working tray host. Use **Quit** in the tray menu to exit.

When sharing on Linux, **Include audio** shares app audio for a window or desktop audio for a display. If the Wayland portal cannot identify the app behind a selected window, Fluxer offers desktop audio as an opt-in. Use the share’s own mute control to silence it while the microphone stays live.

### Stream Deck and local call control

On Linux, point a button or shortcut at the absolute path to `scripts/fluxer-call` and pass an action such as `toggle-mute`. The script uses `gdbus` on the session bus and requires an already-running Fluxer Native client. Run `scripts/fluxer-call --help` for the action list.

Use `mute` and `unmute` for explicit state, `status` for a snapshot, and `watch` for change notifications. Use `EffectiveMuted` and `EffectiveDeafened` for indicators that include server policy.

The bus name is `app.fluxer.Native`, the object is `/app/fluxer/Native/Call`, and the versioned interface is `app.fluxer.Native.Call1`. [D-Bus implementation](https://github.com/alyx/fluxer-native/blob/main/crates/desktop/src/external_control.rs)

## Custom themes

Open **Settings → Appearance → Import theme…** and choose a JSON file. Select the imported theme in Appearance to apply it. For a new theme, copy an example, set a unique `id` and a display `name`, and use `schema_version` 1. Set `extends` to `dark` or `coal`. Colors use `#RRGGBB`, and omitted values inherit from the base theme. Reimporting the same `id` updates it. [Theme examples](https://github.com/alyx/fluxer-native/tree/gpui/textui/examples/themes)

## Test a local build

Run commands from the repository root. Use the offline fixtures to exercise the UI without a saved account or hardware capture.

```sh
cargo run -p fluxer-desktop -- --demo-gifs
cargo run -p fluxer-desktop -- --demo-media
cargo run -p fluxer-desktop -- --demo-stream
```

For transport checks, start a disposable loopback LiveKit server and run the test in another terminal. `--audio-lifecycle` exercises real desktop audio devices with muted joins. The default exchanges synthetic media.

```sh
livekit-server --dev --bind 127.0.0.1 --node-ip 127.0.0.1
python3 scripts/test_media_loopback.py
```

On Linux, `scripts/qa/headless_smoke.sh` runs an offline scenario in a private Umbriel Wayland session. It needs `dbus-run-session`, `grim`, `wtype`, `rg`, and Python 3. Pass a fresh directory for screenshots and logs.

```sh
scripts/qa/headless_smoke.sh /path/to/umbriel target/debug/fluxer-desktop target/qa/messages messages
```

`scripts/qa/private_audio_smoke.sh target/qa/audio --preflight` checks that the private PipeWire and WirePlumber session is isolated. With loopback LiveKit running, omit `--preflight` and use a fresh artifact directory to run the synthetic microphone, output, and sharing probes.

Use separate test accounts for real Fluxer calls and cross-client checks. Linux fixtures and loopback transport tests do not exercise a real Fluxer server or every OS permission path.
