# Rencord FakeDeafen - porting notes

## Status

The current `index.tsx` and `settings.ts` are the original Vencord implementation. They are kept unchanged as the behavioral reference.

A working external Rencord WebAssembly plugin cannot be produced with the currently documented WASM API. That API only exposes outgoing message text through `before_send` and `before_edit`. It does not expose voice state, voice gateway events, account data, UI actions, or host actions.

For that reason, this repository does not include a placeholder `plugin.wasm` or a manifest that would suggest the feature is installable when it is not.

## Expected FakeDeafen behavior

The Rencord port should preserve the original plugin's behavior:

- Toggle fake mute and fake deafen independently.
- Keep the local microphone and audio playback behavior unchanged.
- Make the outgoing voice state report the selected mute/deafen flags.
- Provide an optional button in the voice controls.
- Provide the `Ctrl+Shift+Q` keyboard shortcut.
- Restore normal behavior when the feature is disabled or the plugin stops.
- Keep the original settings: `fakeMute`, `fakeDeafen`, `showButton`, and `enableKeybind`.

## Rencord integration required

A native implementation needs support from RustCord/Rencord itself. The current documented `rencord::Plugin` hooks cover messages, typing, reply mentions, message actions, start and stop. They do not provide a voice hook.

The host would need to expose a supported voice-plugin interface with, at minimum:

1. A way to read the current voice connection and local voice state.
2. A safe way to override the mute/deafen flags sent to Discord without muting the local microphone or stopping local audio playback.
3. A voice-state or outgoing voice-payload hook.
4. A UI integration point for an optional button beside the native mute/deafen controls.
5. A keyboard shortcut registration and cleanup mechanism.
6. Lifecycle cleanup so the normal voice state is restored when the plugin is disabled, stopped, or the voice connection changes.

These capabilities must be provided by the RustCord host. An external WASM module cannot add them by itself.

## Planned implementation

Once the host exposes the required voice and UI APIs:

- Port the behavior from `index.tsx` to a native RustCord plugin.
- Map the four existing settings to Rencord settings.
- Implement the voice-state override without changing local capture or playback.
- Add the optional button and keyboard shortcut using supported host APIs.
- Test joining, leaving, reconnecting, toggling each setting, and disabling the plugin.
- Only publish `manifest.json` and a compiled `plugin.wasm` if Rencord later exposes the required capabilities to external WASM plugins.

## Current installability

This repository is not currently an installable Rencord plugin. The original Vencord source is retained for reference, and this document records the work needed for a real port.
