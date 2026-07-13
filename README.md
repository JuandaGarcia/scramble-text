# scramble-text

A looping scramble/decode text animation in a single HTML file. Zero dependencies.

Characters cycle through random symbols and block glyphs, settling from the center
of the string outward; after a pause the text corrupts again from the center and
the loop repeats. Timing was calibrated by recording the runtime output of
[Motion's scrambleText example](https://examples.motion.dev/js/scramble-text-stagger-center)
(50ms ticks, center settles at 300ms, +100ms per step outward).

## Usage

Open `index.html`. Everything lives there:

- **Text**: edit the `<h1 class="scramble">` content.
- **Font**: Geist Mono 52px (Google Fonts).
- **Tuning knobs** (top of the script): `TICK`, `BASE`, `STEP`, `HOLD_DECODED`,
  `HOLD_SCRAMBLED`, `CHARS`.

Respects `prefers-reduced-motion` (shows the static text).

## License

MIT
