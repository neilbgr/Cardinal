# Changelog

Changes in Cardinal (neilbgr edition), a fork of [DISTRHO Cardinal](https://github.com/DISTRHO/Cardinal).
Versions are `<upstream YY.MM>-nbX`: the upstream Cardinal release this build is based on, plus this fork's build number.
For the changes inside each pack, see its own changelog:
[AmbientModules](https://github.com/neilbgr/AmbientModules/blob/main/CHANGELOG.md),
[Aluminium](https://github.com/neilbgr/Aluminium/blob/main/CHANGELOG.md).

## 26.02-nb9 (2026-12-11)
- New pack: Atomic 2.0.9 (SEQ, CLK, QNT, CV, ATN, TRG, POLY, MIX, CRV, RIG, GAP): modules that bond when pushed edge to edge. Rig files are opened and saved through Cardinal's file browser, which has no folder picker: pick any file in the folder.
- New pack: Wireworks 2.0.0 (Cable-Tie, Pegs).
- New pack: Tessera 2.1.1 (Roll, Track Out, Drum Out, Auto Out). MIDI input and audio go through Cardinal's host; MIDI clip controllers are disabled; global settings are not saved.

## 26.02-nb8 (2026-11-13)
- AmbientModules 2.5.3, Aluminium 2.3.2.

## 26.02-nb7 (2026-11-05)
- AmbientModules 2.5.2.
- macOS: MindMeldModular and Surge XT build with Xcode 16.

## 26.02-nb6 (2026-11-03)
- AmbientModules 2.5.1.

## 26.02-nb5 (2026-11-02)
- AmbientModules 2.5.0.
- CI: macOS built on macos-15.

## 26.02-nb4 (2026-10-27)
- Aluminium 2.3.1.
- README aligned with this fork's releases, Mini variants and license policy.

## 26.02-nb3 (2026-10-23)
- Aluminium 2.3.0 (new Fader, Faders2, Faders4 modules), AmbientModules 2.4.1.
- CI: riscv64 and MOD builds dropped; Windows, aarch64 and armhf build fixes.

## 26.02-nb2 (2026-10-14)
- AmbientModules 2.4.0, Aluminium 2.2.0.
- Windows installer with its own identity and install paths.
- Version scheme changed to `<upstream YY.MM>-nbX`.

## 26.10-nb1 (2026-10-09)
First release of the fork.
- New packs: AmbientModules and Aluminium.
- More third-party packs added (ProducerPack, VCVRackPlugins, SignalFunctionSet, HetrickCV and others). Count Modula removed because of its artwork license.
- CardinalMiniFX and CardinalMiniSynth VST2 variants. More modules in the CardinalMini favorites.
- All variants renamed "neilbgr edition", with their own plugin names and IDs, so they install next to an official Cardinal.
- Patched third-party plugins come from neilbgr forks.
- Default save name `patch.cardinal.vcv`.
- Fix: unsafe image/font reload on GL context switch.
