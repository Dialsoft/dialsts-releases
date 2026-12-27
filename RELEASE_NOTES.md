# DIALSTS release notes

By Marc (Dialsoft) and Claude (Anthropic AI).

## v0.9.1 (2026-12-27) First test version

> Runs the original DOS STS on Windows, with eight Telnet lines and no serial card

- **The original STS in a window.** DIALSTS is one Windows program. It has its own small PC inside, with an emulated copy of the eight-port serial card that STS was made for, so the original program runs unchanged. You supply your own `STS12UC.EXE`; it is not included.
- **Eight Telnet lines, round robin.** Callers all dial one port (50000) and each gets the next free line, A to H. STS sees a modem on every line: it rings, STS answers, and a caller who disappears is signed off. When all lines are taken, the caller is told so.
- **Sets itself up.** At the first start DIALSTS finds STS in your Downloads folder (also inside a ZIP file) or asks for it once, starts it, and fills in its port settings.
- **Goes on after a power cut.** STS writes most of its data only when it is shut down. DIALSTS saves the whole station every 5 minutes and goes on from there if the PC was cut off.
- **Clean shutdown.** Closing the window, or Windows itself, runs the proper shutdown of STS first.
- **A link port** on COM1 for a link program on the same PC, off by default.
- Tested with the original STS12UC.EXE and eight callers at once under Wine. It has not run on many real Windows PCs yet, which is why this is a test version.
