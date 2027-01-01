<img src="img/logplot_icon.png" width="96" alt="LogPlot icon">

# LogPlot

A fast desktop data-log viewer built for VW and Audi Simos platforms, with an optional MCP connector that allows AI assistants
(Claude Code, Gemini CLI, and other MCP clients) to analyze your logs and highlight findings directly on screen.

Free to use. Built by Ghostwerks.

[Website](https://notactuallyblue.github.io/logplot/) · [Capabilities](#capabilities) · [Analyze](#analyze) · [Pulls & Flags](#pulls-and-flags) · [Road Dyno](#road-dyno) · [Install](#install) · [MCP Connector](#mcp-connector-optional)

![LogPlot with a pull open](img/logplot_main.png)

## Capabilities

* **Fast multi-format CSV loading:** Opens logs from Simos.app, PhantomLOG, and Simos Tools—as well as legacy clock-time CSVs—in seconds.
* **Automatic unit conversion:** Reads metric and imperial logs (psi, °F, mph, lb-ft, kPa) into a unified internal model. Switch **Display ▸ Units** at any time without modifying your files.
* **Flexible plotting:** View all channels in **Single** view or grouped in **Split** view. Hover for live readouts, click to drop a reference marker and measure elapsed time, and press `Esc` to clear.
* **Automatic pull & flag detection:** Identifies full-throttle pulls and flags knock, lean conditions, under-boost, fuel pressure drops, misfires, wheel slip, and rich targets. Click any entry to jump directly to that interval.
* **Heatmap & Scatter views:** Map a value across two axes (such as ignition timing by rpm and load) in Heatmap view, or plot X vs. Y colored by a third channel in Scatter view.
* **Road dyno:** Estimates wheel and crank power and torque from vehicle speed, automatically excluding 1st/2nd gear runs and wheelspin events. Export clean charts with **Copy image** or **Save image**.
* **Live folder monitoring:** New log files appear automatically in the Logs sidebar; press `F5` to reload an updated file.
* **Compare & Align pulls:** Overlay a secondary log behind the active session, auto-align the strongest pull from each, and view both side by side in **Dyno** and **Analyze**.
* **Multi-pull Analyze table:** Displays every pull alongside whole-log summaries and highlights the strongest run.
* **Session notes:** Attach octane, tune revision, hardware, or weather notes (`✎ Add a note`) visible across the Logs list, Compare, and Analyze without altering your CSVs.
* **Custom math channels:** Define derived formulas (`ƒ Math…`) such as `AFR = [Lambda] * 14.7` or `Boost error = [PUT SP] - [PUT]`, plus built-in presets for Pressure Ratio and IAT Rise.
* **Raw data table:** Inspect individual samples directly in tabular format.

## Analyze

![Analyze](img/logplot_analyze.png)

Each column summarizes a single pull: road-dyno wheel and crank horsepower, ECU calculated power and torque, peak boost and turbo speed,
maximum rpm, intake air temperature, LPFP duty cycle, minimum ignition timing, peak knock retard and cylinder, worst lambda deviation from
target, direct-injection fuel pressure as a percentage of setpoint, pressure ratio, IAT rise over ambient, and 0–60, 40–80, and 60–100 mph
times (or 0–100, 60–120, and 100–200 km/h).

Boost and turbo speed report the peak of a 0.5 s rolling average (with raw peak beneath) so single-sample spikes do not skew results.
Timing, lambda, and fuel pressure calculations exclude shift transients and post-fuel-cut sensor recovery so multi-gear pulls do not
generate false spark-drop or lean alerts.

Acceleration intervals are measured from vehicle speed at ≥ 75 % pedal position, prioritizing rear wheel speeds when available so front
wheelspin cannot trigger the timer prematurely.

Export tables directly with **Copy** (formatted for Discord or forums), **Save CSV**, or **Save image**.

## Pulls and flags

Each detector evaluates transparent sample-by-sample rules. Intervals less than 0.3 s apart merge automatically, and most flags require a
minimum duration of 0.3 s to filter single-sample noise. Detectors skip gracefully when required channels are absent. Flags identify
intervals for review—they are not an automated tune verdict.

| Flag | What it catches | Detection rule |
|---|---|---|
| Pull | Full-throttle run | Pedal ≥ 90 % for 1.5 s, or ≥ 75 % for 1 s while climbing 1,000 rpm |
| Launch | Standing start | Speed < 3 km/h, pedal ≥ 90 %, rpm > 2,000, then past 20 km/h within 5 s |
| Knock | Timing retard on a cylinder | Any knock retard channel away from zero (small isolated events are common; repeated or large events warrant review) |
| Lean | Leaner than commanded | Lambda > 0.05 above target, rpm > 2,000, pedal ≥ 50 % (fuel cut > 1.3 ignored) |
| Boost under | Turbo below target | > 15 kPa below target, pedal ≥ 80 %, rpm > 3,000 (PUT/PUT SP or MAP/MAP SP) |
| Fuel pressure | Fuel system below setpoint | > 10 % below setpoint at pedal ≥ 50 % (direct and port injection evaluated separately) |
| Misfire | Cylinder misfire count | Misfire counter incrementing |
| Wheel slip | Front tire spin | Front wheels > 8 % faster than rear wheels, speed > 15 km/h, pedal ≥ 50 % |
| Rich target | Enriched lambda target | Lambda target < 0.78 under load (frequently used for component or heat protection) |

## Road dyno

LogPlot provides a speed-based wheel power estimate rather than a chassis dynamometer measurement. Output tracks closely with load-bearing
(Mustang) dynos, whereas Dynojet readouts typically read 10–15 % higher (for example, a stock Mk7 GTI reading ~220 whp on a Dynojet will
read ~200 whp here). Always compare runs against your own baseline on the same stretch of road.

Default parameters match a Mk7 GTI with DSG (1,540 kg including driver and fuel, 13 % drivetrain loss); adjust weight and drivetrain loss
in the **Dyno** view to match your vehicle. Road grade is the primary error source (~7 whp per 1 % grade at highway speed), so log on flat
pavement in 3rd gear from ~3,000 rpm toward redline.

## Install

Both downloads are on the [Releases](../../releases) page.

**Windows (64-bit, Windows 10 or 11):** download `LogPlot-windows-x64.zip`, unzip it anywhere and run `LogPlot.exe` from the `LogPlot`
folder. The app is not code-signed, so Windows may say it is from an unknown publisher: choose **More info**, then **Run anyway**.

**Linux (x86-64):** Ubuntu 22.04, Linux Mint 21, or newer. Download `LogPlot-x86_64.AppImage`, then run:

```bash
chmod +x LogPlot-x86_64.AppImage
./LogPlot-x86_64.AppImage            # or: ./LogPlot-x86_64.AppImage mylog.csv
```

The Logs tab monitors your active logs folder; click **Change** to select a different directory.

## MCP connector (optional)

The MCP connector runs a local stdio MCP server exposing log summaries, channel statistics, sample tables, pull/flag lists, heatmaps, and
road dyno calculations. Its `show_in_viewer` tool opens the target log directly in LogPlot at the referenced timestamp with supporting
channels enabled so every finding can be verified visually. Set `LOGPLOT_DIR` to override the logs folder.
On Windows the command is `logplot-mcp.exe`, next to `LogPlot.exe`; on Linux it is the AppImage itself.

Claude Code:

```bash
# Windows
claude mcp add logplot -- "C:\path\to\LogPlot\logplot-mcp.exe" --mcp
# Linux
claude mcp add logplot -- /path/to/LogPlot-x86_64.AppImage --mcp
```

Gemini CLI (`~/.gemini/settings.json`):

```json
{ "mcpServers": { "logplot": { "command": "/path/to/LogPlot-x86_64.AppImage", "args": ["--mcp"] } } }
```

On Windows, use `"command": "C:\\path\\to\\LogPlot\\logplot-mcp.exe"`.

## Disclaimers

* Volkswagen, Audi, Golf, GTI, and other names used here belong to their owners. LogPlot is not affiliated with or endorsed by them.
* Simos.app and Simos Tools are separate products by their own developers. LogPlot reads their log files; it is not made, sponsored,
  endorsed, or supported by their developers.
* Modifying a vehicle's emissions equipment or emissions-related software may be illegal for road use in your jurisdiction. LogPlot only
  displays data recorded in a log file.
* Never operate LogPlot while driving.

## License

LogPlot is free to use; all rights reserved (`LICENSE`). Third-party libraries and licenses are documented in
[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md), `LICENSES/`, and inside each download.
