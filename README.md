<img src="img/logplot_icon.png" width="96" alt="LogPlot icon">

# LogPlot

A fast desktop viewer for car data logs, made for tuned VW and Audi cars on Simos ECUs. It also has an optional connector that lets an AI assistant (Claude Code, Gemini CLI and others that speak MCP) read your logs and point at what it found on your screen.

Free to use. Made by Ghostwerks.

![LogPlot with a pull open](img/logplot_main.png)

## What it does

* Opens CSV logs from Simos.app, PhantomLOG and Simos Tools, and older CSVs with a clock-time column. Big logs open in a second or two.
* Reads logs in any units (psi, °F, mph, lb-ft, kPa fuel pressure) into one set, so everything below works the same on all of them. Display ▸ Units picks metric or imperial for what you see.
* Single view puts every channel on one graph; Split gives each channel group its own. Hover for a readout, click to mark a spot and see the time between the mark and the cursor, Esc to clear.
* Finds full-throttle pulls and flags knock, lean, boost under target, low fuel pressure, misfires, wheel slip and rich targets. Click one to zoom there.
* Heatmap bins a value by two channels like a map table (ignition by rpm and load, say). Click a cell to see when the car was there.
* Scatter plots one channel against another, colored by a third.
* Dyno estimates wheel and crank power and torque from a pull, using the car's speed. Pulls in 1st or 2nd or with wheelspin read low, so they're left out.
* The Dyno's Copy image and Save image give you the chart with its numbers, to post. With imperial units the car's weight is in pounds.
* New logs show up in the Logs list by themselves. F5 reloads the open log if its file changed.
* Compare draws a second log faint behind the first. "Align pulls" lines up the strongest pull of each, and the Dyno and Analyze show its best pull beside yours.
* Analyze puts every pull side by side, plus the whole log, and stars the strongest one. More on that below.
* Notes ("✎ Add a note") for octane, tune revision, mods or weather. They show in the logs list, Compare and Analyze. Your log files are never changed.
* Math channels (ƒ Math… in the Channels tab), like `AFR = [Lambda] * 14.7` or `Boost error = [PUT SP] - [PUT]`. Presets add Pressure Ratio and IAT Rise.
* Raw shows the samples as a table.

## Analyze

![Analyze](img/logplot_analyze.png)

One column per pull. Each one shows wheel and crank power from the road dyno, the ECU's own calculated power and torque (the ones to watch for limits), boost and turbo speed, top rpm, intake temp, LPFP duty, lowest timing, worst knock and its cylinder, lambda furthest from target, direct-injection pressure as a percentage of setpoint, pressure ratio, IAT rise over ambient, and 0–60, 40–80 and 60–100 mph times (or 0–100, 60–120 and 100–200 km/h).

Boost and turbo speed are the peak of a half-second average, so one spiky sample doesn't set them; the raw peak is under it. Timing, lambda and fuel pressure skip the moment of each gear change and the sensor's recovery after a fuel cut, so a pull through three gears doesn't show a false spark drop or lean spike.

Times run from the car's speed with the pedal at 75 % or more. They use the rear wheels when the log has them, so front wheelspin can't start the clock early.

Copy pastes the table into Discord or a forum. Save CSV and Save image are there too.

## What the pulls and flags look for

Each one is a simple rule checked sample by sample. Spans less than 0.3 s apart are joined, and most flags have to last 0.3 s, so one noisy sample doesn't count. If a log doesn't have a channel, the flag that needs it is skipped. Flags point at moments to review. They aren't a verdict on the tune.

| In the list | What it catches | The rule |
|---|---|---|
| Pull | A full-throttle run | Pedal at 90 % or more for 1.5 s, or 75 % or more for 1 s while the engine climbs 1000 rpm |
| Launch | A standing start | Under 3 km/h, pedal at 90 % or more, engine over 2000 rpm, then past 20 km/h within 5 s |
| Knock | The ECU pulling timing on a cylinder | Any knock retard channel away from zero. Small single events are common; repeated or large ones are worth a look |
| Lean | Leaner than the ECU asked for | Lambda more than 0.05 over target, over 2000 rpm, pedal at 50 % or more. Readings over 1.3 are fuel cut and ignored |
| Boost under | The turbo missing its target | More than 15 kPa under target, pedal at 80 % or more, over 3000 rpm. PUT and PUT SP, or MAP and MAP SP |
| Fuel pressure | A fuel pump falling behind | More than 10 % under setpoint with the pedal at 50 % or more, direct and port injection checked separately |
| Misfire | The ECU counting a misfire | The misfire counter going up |
| Wheel slip | The front tires spinning | Fronts more than 8 % faster than the rears, over 15 km/h, pedal at 50 % or more |
| Rich target | A very rich target, often heat protection | Lambda target under 0.78 under load. Many tunes ask for about 0.75 up top on purpose |

## About the road dyno

It's an estimate of power at the wheels, not a chassis dyno. It reads close to a Mustang (load) dyno. A Dynojet usually reads 10–15 % higher: a stock Mk7 GTI that shows about 220 whp on a Dynojet would show about 200 here. Compare your car with itself, or with cars measured on the same kind of dyno.

The defaults are a Mk7 GTI with DSG (1540 kg with driver and fuel, 13 % drivetrain loss). Set your car's weight and loss in the Dyno view. Road slope is the biggest error, about 7 whp per 1 % of grade at highway speed, so use a flat road, pull in 3rd from about 3000 rpm to near the limiter, and compare pulls on the same stretch.

## Install

Linux (x86-64) only for now: Ubuntu 22.04, Mint 21 or anything newer. Download `LogPlot-x86_64.AppImage` from [Releases](../../releases), then:

```
chmod +x LogPlot-x86_64.AppImage
./LogPlot-x86_64.AppImage            # or: ./LogPlot-x86_64.AppImage mylog.csv
```

The Logs tab lists the CSVs in your logs folder. Pick the folder with Change.

## The AI connector (optional)

`LogPlot --mcp` runs an MCP server (stdio) that can list and summarize your logs and pull out channel stats, samples, pulls, flags, heatmaps and the road dyno. Its `show_in_viewer` tool opens the log in LogPlot at the moment it's talking about, with the channels that back it up, so you can check every claim on the plot. It reads the same logs folder as the viewer; set `LOGPLOT_DIR` to change it.

Claude Code:

```
claude mcp add logplot -- /path/to/LogPlot-x86_64.AppImage --mcp
```

Gemini CLI (`~/.gemini/settings.json`):

```json
{ "mcpServers": { "logplot": { "command": "/path/to/LogPlot-x86_64.AppImage", "args": ["--mcp"] } } }
```

## Disclaimers

* Volkswagen, Audi, Golf, GTI and other names used here belong to their owners. LogPlot isn't affiliated with or endorsed by them.
* Simos.app and Simos Tools are separate products by their own developers. LogPlot reads their log files; it is not made, sponsored, endorsed or supported by their developers.
* Modifying a vehicle's emissions equipment or emissions-related software can be illegal for road use where you live. LogPlot only shows what's in a log.
* Never use LogPlot (or anything else) while driving.

## License

LogPlot is free to use; all rights reserved (`LICENSE`). Third-party libraries and their licenses are in `THIRD_PARTY_LICENSES.md` and `LICENSES/`, and inside the AppImage.
