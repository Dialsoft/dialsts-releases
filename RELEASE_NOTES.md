# DIALSTS release notes

By Marc (Dialsoft) and Claude (Anthropic AI).

## v0.10.1 (2026-12-27) 24 lines, station numbers and automatic updates

> Runs the original DOS STS on Windows, with 24 Telnet lines and a station number of your own

- **24 Telnet lines**, A to X, all at 19200. An existing station gets lines I to X set up by itself at the next start.
- **Your own station number and name.** Register at dialsoft.com/dialsts to get a number that nobody else has. It comes in an activation code, and neither the settings nor an update can change it. The name is a setting. STS shows both everywhere, also to linked stations. Without a code a station works as number 0 and cannot link.
- **Updates itself.** DIALSTS looks for a new version every six hours. It installs one only when no caller is on, after a proper shutdown of STS, and then goes on by itself. This can be turned off; Help > Check for updates asks at once. What is sent to dialsoft.com: the activation code and the version, nothing else.
- **Command lists and help for callers.** /? and /I now have general texts. DIALSTS puts them only where your station has none, so your own stay.
- **Callers who vanish are signed off on terminal lines too**, so the next caller never lands in somebody else's session.
- **Installs without administrator rights**, for the Windows user who runs it. Setup removes 0.9.1 from Program Files; your station stays.
- The manual has all commands, also the hidden ones.
- Fixed: after STS was shut down and started again in the same window, lines could be taken for terminals.

## v0.9.1 (2026-12-27) First test version

> Runs the original DOS STS on Windows, with eight Telnet lines and no serial card

- **The original STS in a window.** DIALSTS is one Windows program. It has its own small PC inside, with an emulated copy of the eight-port serial card that STS was made for, so the original program runs unchanged. You supply your own `STS12UC.EXE`; it is not included.
- **Eight Telnet lines, round robin.** Callers all dial one port (50000) and each gets the next free line, A to H. STS sees a modem on every line: it rings, STS answers, and a caller who disappears is signed off. When all lines are taken, the caller is told so.
- **Sets itself up.** At the first start DIALSTS finds STS in your Downloads folder (also inside a ZIP file) or asks for it once, starts it, and fills in its port settings.
- **Goes on after a power cut.** STS writes most of its data only when it is shut down. DIALSTS saves the whole station every 5 minutes and goes on from there if the PC was cut off.
- **Clean shutdown.** Closing the window, or Windows itself, runs the proper shutdown of STS first.
- **A link port** on COM1 for a link program on the same PC, off by default.
- Tested with the original STS12UC.EXE and eight callers at once under Wine. It has not run on many real Windows PCs yet, which is why this is a test version.
