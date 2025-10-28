Banjo Arp Voicings V13 — Logic Scripter
=======================================

Description
-----------
This Logic Scripter MIDI FX emulates 5-string open-G banjo rolls and authentic banjo voicings.

Features
--------
- Realistic-ish Scruggs-style roll patterns (forward, backward, alternating, scruggs-ish, etc.)
- Voicings mapped to 5-string open-G tuning (gDGBD) with optional high-G drone
- Accent patterns and per-cycle omission (silent or ghosted) to create authentic banjo grooves
- Swing, timing jitter (ms), and velocity humanization
- Voicing inversion (raise lowest string(s) to create higher inversions)
- Options to use held notes, triads, or open-string style voicings

Author
------
Ryan Blihovde

Files
-----
- `Banjo Arp Voicings V13` — main Scripter JavaScript file (paste into Logic's Scripter plugin).
- `README.md` — this file.
- `LICENSE` — MIT license.

Installation / Use
------------------
1. Open Logic Pro and add a MIDI FX slot to the instrument track you want to arpeggiate.
2. Choose the `Scripter` plugin.
3. Paste the contents of `Banjo Arp Voicings V13` into the Scripter editor and save the script/preset.
4. Configure the controls in the plugin UI (Banjo Mode, Banjo Pattern, Voicing Mode, High Drone, Accent Pattern, etc.).

Key Parameters (summary)
------------------------
- Banjo Mode: Off/On — enable banjo roll behavior and voicings.
- Banjo Pattern: choose roll (Forward/Backward/Alternating/Forward-Backward/Scruggs).
- Voicing Mode: Open-String / Use Held Notes / Triad.
- High Drone: On/Off — include or omit the high G drone string.
- Accent Pattern: select common banjo groove accents.
- Omit Mode: Off / Fixed Index / Rotate Per Cycle — omit a pattern position.
- Omit Replacement: Silent / Ghost — replace omitted step with silence or a low-velocity ghost note.
- Ghost Velocity (%): how soft ghost notes are (default ~35%).
- Swing (%): apply simple swing feel to odd subdivisions.
- Timing Jitter (ms): random timing humanization in milliseconds.
- Velocity Jitter (%): random velocity variation.
- Voicing Inversion: Off / Up 1 / Up 2 — shift lowest voicing notes up by octaves to obtain higher inversions.

Tips
----
- Start with Banjo Mode = On, Banjo Pattern = Forward Roll, Accent Pattern = Standard, High Drone = On.
- To make the sound strictly chord tones, set High Drone = Off (this forces voicing notes to match chord tone pitch-classes).
- Use Omit Mode = Rotate Per Cycle for sick groove variations.

Publishing to GitHub
--------------------
Create a new repository on GitHub, then from your project folder run the following commands (replace `<repo-url>`):

```bash
git init
git add .
git commit -m "Initial commit — Banjo Arp Voicings V13"
git remote add origin <repo-url>
git branch -M main
git push -u origin main
```

If you prefer a GUI, use GitHub Desktop or your preferred Git client.

License
-------
This project includes an MIT license (see `LICENSE`).

Support / Contribute
--------------------
Feel free to open issues or pull requests with improvements (patterns, voicings, presets, or UX tweaks). See `CONTRIBUTING.md` for contribution guidelines.

Changelog
---------
See `CHANGELOG.md` for version history.
