# Status

Updated at the end of every session. Keep it to what the next session needs; history is in git.

- **Phase:** 9 (released). v1.1, 2026-12-22: v1.0 with the dump's header CRC (BA2D) kept, nothing else changed
  (tools/nds.py keep_crc; ROM SHA-1 73452d2a, rebuilt from source byte-identical). nds-bootstrap finds this game's
  anti-piracy fix (TFLJ-BA2D.ips) by game code + header CRC. Booted in DeSmuME; not tested on hardware, and not known
  to help issue #1 (YSMenu error 4). v1.0: 2026-10-15, CRC32 1F211647.
- **Done:** engine (VWF, overflow boxes), all 20,046 script strings translated + merged, names, misc files, arm9
  strings, graphics specs for every screen found (incl. staff roll, EventMain tutorial, NormalMain delusion banner),
  sampled review. English logo (MainTitle/logo_en.py) on title, episode logo, staff roll, options. Leftover-Japanese
  scan (code + script/data files): clean. Repo laid out from fan-translation-template (2026-10-24).
- **QA:** played to the start of Ep4; debug jumps cover Ep1-6, all side events, 7 endings + staff roll, Clear Data,
  all unlock screens. Fixed from QA: Trial pack block lengths (scenes stuck at 00:00), quote glyphs, Trial lines kept
  to 2 rows.
- **Known gaps:** 21 staff-name readings unverified (docs/re/graphics.md).
- **Next:** player reports.
- **Open bugs:** none filed (`gh issue list --label bug`).
- **Waiting on the user:** nothing.
