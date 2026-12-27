# Contributing

Please keep playback processing local, user-initiated, and free of telemetry. Document limitations accurately. Tests should use synthetic or authorized test inputs, never downloaded copyrighted audio. Run `npm test` before submitting changes. In bug reports, include Chrome version, OS, steps, expected behavior, and actual behavior. Do not attach private or copyrighted recordings.

## Manual integration checklist (not yet performed)

- [ ] Load the unpacked extension in Chrome 116+.
- [ ] Start with a user-owned or otherwise authorized test recording in a normal tab.
- [ ] Start filter; verify audible output and ON badge.
- [ ] Adjust strength and profiles; confirm no duplicate audio or obvious glitches.
- [ ] Close popup, switch tabs, and reopen popup; verify capture continues as indicated.
- [ ] Stop; verify unfiltered tab audio and no ON badge.
- [ ] Reopen, close captured tab; verify status returns inactive.
- [ ] Check Turkish, English and Arabic layout and right-to-left rendering.
- [ ] Repeat on multiple devices and record latency/CPU and subjective outcomes.
