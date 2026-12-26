# Start Menu Shutdown Timer

A [Windhawk](https://windhawk.net/) mod that adds shutdown scheduling to the native Power menu of the Windows 11 Start menu.

![Scheduling a shutdown from the Power menu](screenshots/demo.gif)

## Features

- **Shut down in:** 15 minutes, 30 minutes, 1 hour, 2 hours or a custom duration (up to 23:59). While a shutdown is scheduled, its local date and time are shown here.
- **Shut down at...** an exact date and time, up to the end of next year.
- **Cancel scheduled shutdown**, shown only while a shutdown is scheduled.

The added items match the native ones and use the Windows display language: English, Chinese (Simplified), Spanish, Russian, German, French or Portuguese (Brazil). English is used for other languages.

## Installation

1. Install [Windhawk](https://windhawk.net/).
2. In Windhawk, create a new mod and replace its code with the contents of [start-menu-shutdown-timer.wh.cpp](start-menu-shutdown-timer.wh.cpp).
3. Compile the mod with **Ctrl+B**, then open **Start > Power**.

## Good to know

- The mod uses the Windows `shutdown` command. When the time comes, **running apps are closed without asking to save**.
- Only one shutdown can be pending. Scheduling again replaces the previous one, including one created outside of this mod.
- Restarting or shutting down the PC manually discards the scheduled shutdown.
- Disabling the mod doesn't cancel a scheduled shutdown. Run `shutdown /a` to cancel it.
- Windows can't report a pending shutdown, so the menu doesn't reflect changes made outside of this mod. After a manual shutdown with Fast Startup, an outdated time may be shown until it passes or is canceled.

## Similar mods

[Crazy Time](https://windhawk.net/mods/crazy-time) schedules shutdown, sleep and hibernate from a tray panel, with multiple and weekly schedules and warnings. This mod only adds a single shutdown timer to the native Power menu. It has no tray icon or background process.

## License

[MIT](LICENSE)
