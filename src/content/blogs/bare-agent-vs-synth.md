---
slug: "bare-agent-vs-synth"
title: "Why Not Just Give Your Agent KiCad? One Brief, One Model, Two Toolchains"
description: "A coding agent with a KiCad MCP server can already design a board. We gave the same brief to the same model twice, once driving KiCad directly and once writing Synth source, and compared what came out: where the bare agent wins, where a compiler earns its place, and what it costs."
date: "2026-12-14"
author:
  name: "Rodney Osodo"
  picture: "https://avatars.githubusercontent.com/u/28790446?v=4"
coverImage: "/img/blogs/bare-agent-vs-synth/cover.webp"
ogImage:
  url: "/img/blogs/bare-agent-vs-synth/cover.webp"
tags:
  - synth
  - hardware
  - electronics
  - pcb
  - ai
  - kicad
category: blog
---

Here is a question we get, and should get, about [Synth](https://github.com/absmach/synth):

> Claude Code and Codex can already drive KiCad through an MCP server. Why would I learn a new design language and add a compiler, when I can just point my agent at KiCad?

It is a fair question, and the honest answer is not "always use Synth". In [our last post](/blog/can-llms-design-pcbs-synth/) we argued that a model designing boards needs a compiler. This time we tested that claim against the obvious alternative instead of arguing it. This post is what we saw, including the parts that do not flatter us.

## What "a bare agent" means here

By a bare agent we mean a general coding agent with KiCad tools and nothing in between: no design language and no part registry of its own. The agent edits the schematic and the board directly. The checks are KiCad's own ERC and DRC, plus whatever review tools the MCP server offers. Those are opt-in: the agent decides whether to run them.

This is a real option today, and there are several KiCad MCP servers. We used Konnect 0.12.1, built from source at commit `116a207`. It is a KiCad 10 plugin and MCP server that writes schematics through its own S-expression writer and edits the PCB live through KiCad's IPC API, and it is the successor to the widely used [KiCAD-MCP-Server](https://github.com/mixelpixx/KiCAD-MCP-Server). Konnect also ships review tools: a manufacturing check and a design review (`run_design_review`) that runs decoupling, connection, power-rail and DFM audits alongside DRC, and reports INCOMPLETE rather than approval when DRC evidence is missing.

Konnect was open source (AGPL-3.0) when we ran this. Its [GitHub repository](https://github.com/mixelpixx/konnect) has since been archived, and development moved to Konnect-EDA from Orchis.ai, which is closed source: free until 1.0, then paid for businesses. We kept it as the example because it was a capable KiCad MCP server, and the comparison is about the approach, not one product. Open-source alternatives include [kicad-mcp-pro](https://pypi.org/project/kicad-mcp-pro/) and [mcp-server-kicad](https://pypi.org/project/mcp-server-kicad/), and some people simply let the agent script `pcbnew` in Python.

The Synth side is the same agent, given Synth's MCP server instead. It writes `.synth` source, the compiler checks it against a versioned part registry, and Synth places, routes through an external router and exports a KiCad project. This is open-source Synth driven by Claude Code, not the Synth Enterprise agent from our last post, so the timings here are not comparable with the ones there.

## The experiment

One brief, given word for word to both:

> Design a two-layer I2C sensor node for JLCPCB, about 84 x 50 mm. Power it from a 5 V JST XH input through a 0.5 A resettable fuse, a reverse-polarity Schottky diode and a TVS, then regulate 3.3 V with an AMS1117-3.3 for a 100 mA load. Use an STM32G030F6P6, a BME680 temperature/humidity/pressure/gas sensor and a 24LC256 EEPROM on one I2C bus. Add an SWD programming header, a 4-pin UART breakout, and a 12-pin GPIO header with a 330 ohm series resistor and a 3.3 V zener clamp on every line. Include a power LED and two M2.5 mounting holes. Group the schematic by function and keep the design notes explicit about protection and load assumptions.

Both runs used the same model (Claude Opus 5.5 in Claude Code) on the same machine, and they started within a few seconds of each other. The only difference was the first two words of the prompt: "Using konnect mcp" or "Using synth mcp".

This is one board and one run each. Treat it as a field report, not a benchmark.

## The results

|                                               | Bare agent (Claude Code + Konnect)                                                             | Claude Code + Synth                                                                                                                         |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Schematic passing checks                      | ~9 min (KiCad ERC: 0 errors, 1 expected warning)                                               | ~3 min (Synth compile: 0 errors; KiCad ERC: 0 errors, 1 expected warning)                                                                   |
| First routed board                            | ~28 min, routed with Freerouting, after a manual import into KiCad                             | ~16 min, every net routed with KiCadRoutingTools                                                                                            |
| DRC-clean board with fab files, first session | **Yes, at ~30 min**                                                                            | **No.** Synth's routing gate rejected the routed board, so the exported `.kicad_pcb` was the unrouted placement                             |
| Final board                                   | 84 × 50 mm, 381 segments, 48 vias, GND pour on the bottom layer                                | 87.1 × 53.1 mm, 377 segments, 89 vias (second pass, routed with the third-party [FastRoute](https://github.com/parisxmas/fastroute) router) |
| KiCad DRC on the final board                  | 0 errors, 0 unconnected                                                                        | 0 violations, 0 unconnected                                                                                                                 |
| Agent tool calls                              | 264                                                                                            | 41                                                                                                                                          |
| Model cost (Opus 5.5, API list price)         | **$9.70**                                                                                      | **$2.95** for the first session; the second routing pass was not logged                                                                     |
| Steps a person had to do in the KiCad GUI     | 3 (start KiCad with IPC on, open the board, import the routing session) plus one for 3D models | 0                                                                                                                                           |
| What you keep                                 | KiCad files                                                                                    | 272 lines of `.synth` source + two layout sidecars; KiCad files are build output                                                            |
| Sourcing                                      | LCSC numbers on every SMD part                                                                 | 2 lines needed a sourcing decision (one TVS with no LCSC listing, one header substitution)                                                  |

Read that table twice, because the headline is uncomfortable for us: **the bare agent shipped a clean board first.** Synth got there later, after a second pass.

![The bare agent's board: 84 × 50 mm, routed with Freerouting, GND pour on the bottom layer](/img/blogs/bare-agent-vs-synth/konnect-board.webp)

_The bare agent's board. DRC-clean, on the requested outline. Look at the edges, though: several silkscreen labels run off the board._

![Synth's board: 87.1 × 53.1 mm, routed with FastRoute](/img/blogs/bare-agent-vs-synth/synth-board.webp)

_Synth's board after the second pass. Also DRC-clean, about 3 mm larger in each direction than the brief asked for, with nearly twice the vias._

## What it cost

Both runs used Claude Opus 5.5. Claude Code records the tokens of every model call in its session transcript, so we priced each run at Anthropic's API list price: $4 per million input tokens, $20 per million output tokens, $8 per million written to the one-hour prompt cache and $0.20 per million read from it.

|                   | Bare agent (Konnect) | Synth (first session) |
| ----------------- | -------------------- | --------------------- |
| Model calls       | 120                  | 32                    |
| Output tokens     | 84,473               | 27,828                |
| Cache writes      | 329,239 ($2.63)      | 192,827 ($1.54)       |
| Cached input read | 26.9 M ($5.38)       | 4.2 M ($0.85)         |
| **Total**         | **$9.70**            | **$2.95**             |

The biggest line is not the model's writing but its reading. Each model call re-reads the whole conversation so far, and the bare agent's conversation grew with every symbol, wire, label and track it placed: 120 calls carrying 264 tool calls, about 27 million tokens of cached context read in total. Synth's agent wrote the design as source once and let the compiler do the rest, so its conversation stayed short.

Two caveats. Synth's second routing pass is not in the transcript, so its real total is somewhat above $2.95. And the bare agent's cost leaves out the person who clicked through KiCad three times. At these sizes neither bill matters next to an engineer's hour; it starts to matter when an agent designs many boards, or redesigns one on every change in CI.

## Where the bare agent was better

**It finished.** Thirty minutes from prompt to a DRC-clean board with Gerbers, BOM and pick-and-place files. For a board this size, that is a genuinely useful result.

**It met the outline.** The brief said about 84 × 50 mm, and the board is exactly that. Synth's placement came out 87.1 × 53.1 mm, and nothing in Synth flagged the difference as a problem. Synth can hold a board to a declared `outline`, but the agent wrote the size into a design note instead, so the compiler never saw it as a requirement.

**It used the whole KiCad library.** Every symbol and footprint came from KiCad's stock libraries, with LCSC numbers. Synth's registry has a few hundred curated parts. It had everything this brief needed, but that is luck you cannot count on for every board.

**It used the GUI where the tools fell short.** When Konnect's Specctra exporter refused the board's rounded-rectangle pads, the agent exported the DSN through KiCad's Python module instead. When Konnect could not import a session it had not exported, it asked the person to do it from KiCad's menu. That cost a human three interruptions, but it kept moving.

**The output is plain KiCad.** Anyone on the team can open it, and any fab understands it. There is no new language to learn, no toolchain to pin, and no build step.

If your job is "one small board, on the outline I asked for, today, and I am happy to click a few things in KiCad", the bare agent was the better tool in this run.

## Where Synth was better

**The design was checkable in minutes.** Synth had a schematic that compiled with zero errors in three minutes, after 10 registry searches and one write. The bare agent spent 264 tool calls building its result one symbol, wire, label and trace at a time. Many of them were fixing up what earlier calls had done: rotating an LED, deleting and re-adding 11 labels, moving a header off the title block.

**No human in the loop.** The Synth run never asked anyone to click anything. Synth exports a KiCad project; it does not need a running KiCad with its IPC socket open. That matters most when the agent runs in CI, on a server, or unattended.

**It refused to call a board finished when its own gate said no.** This is the one to think about. On the first route, with KiCadRoutingTools, every net was connected. Synth's routing gate rejected the board anyway: its return-path check wants a ground via beside every signal via, and on two layers around a 0.65 mm-pitch TSSOP it could not fit them. Because the route failed validation, Synth exported the unrouted placement and kept the routed attempt in a separate file, rather than hand over a board it could not vouch for. The agent reported, in so many words, "the board is not fabrication-ready yet", and listed why. (This is Synth's routing gate. It is separate from the procurement and cost checks that held back a release in our last post.)

To be fair to the bare agent, that rejection was arguably too strict for this board. Everything on it is slow: I2C at 400 kHz, a UART, GPIO behind 330 Ω resistors. A ground via beside every signal via is a fast-edge rule. The agent said so and marked the nets slow-edge. But the default matters. The bare agent's last checks were DRC at error severity and Konnect's manufacturing check, which answered READY with 60 design-rule warnings still open; Konnect's design review was available but never run. Synth's gate runs whether or not the agent asks, and answers "these checks passed, this one did not, here is the evidence". We would rather fix an over-strict gate than explain an over-confident one.

**What you keep is source.** The Synth design is 272 lines of text, grouped by function. It goes in git, and the next change is a diff a reviewer can read. The bare agent's design _is_ its KiCad files. To change it, an agent or a person has to edit the board again, and to review the change you diff two binary-ish S-expression files or compare screenshots.

**It is repeatable.** Same source, same registry, same output. The agent may write different source on a second run, as any agent would, but once the source is fixed, the board is too. The bare agent's board is whatever its last edit left, and there is nothing to rebuild it from.

## Where both fell short, in the same way

**Both bent the brief, and no tool caught it.** A 12-pin GPIO header with 12 protected lines does not fit an STM32G030F6P6 in its 20-pin package once I2C, UART and SWD have their pins. Both agents noticed, and both chose differently:

- The bare agent put 12 lines on the header by sharing two of them with the UART and using the package's bond-option pins, and documented that.
- The Synth agent put 8 protected lines on the header, filled the remaining pins with 3.3 V and ground, and documented that.

Both are defensible. But neither KiCad's ERC nor Synth's compiler knew the brief existed, so the person had to find the deviation in the design notes. That is the job of a reviewer, and it is also the next thing for tools to check.

**"Clean" is a claim about the checks, not the board.** The bare agent reported that nothing overlapped on its schematic. The render shows labels colliding in the power section. Its board has silkscreen running off the edge, and here the check did not miss it: KiCad's DRC reported silkscreen overlap and clearance, but as warnings. The agent's final DRC filtered for errors, Konnect's manufacturing check passed with the warnings open, and the agent never loaded Konnect's design review. Synth's schematic has two blocks of notes printed on top of each other, and its export logged 186 non-blocking DFM findings, mostly thin silkscreen. Neither set of checks covers signal integrity, analog performance or thermal behaviour. We made the same point in [our last post](/blog/can-llms-design-pcbs-synth/): a green tick tells you what was checked, nothing more.

**Neither checked where the clamps went.** The brief asked for a 330 Ω resistor and a 3.3 V zener on every GPIO line. The bare agent put each zener on the header pin, 3 mm from it, with the resistor between the zener and the MCU. Synth's agent put each zener on the MCU side of its resistor, so the resistor limits a fault current, but the zeners landed 23 to 68 mm from the header pins they protect. A clamp that far from the connector leaves a long trace exposed to whatever arrives on the pin. Neither KiCad's checks, Konnect's tools as run, nor Synth's gate looks at clamp-to-connector distance.

![The bare agent's schematic, grouped by function with design notes](/img/blogs/bare-agent-vs-synth/konnect-schematic.webp)

![Synth's generated schematic, grouped by function with design notes](/img/blogs/bare-agent-vs-synth/synth-schematic.webp)

_Both schematics are grouped by function and carry their design notes. Both have text collisions that neither tool's checks report._

## A third approach: let the agent build the router

While we were writing this up, EmbeddedCI published [pcb-router](https://github.com/embeddedci-com/pcb-router) (Apache-2.0, alpha). Instead of asking a model to route a board in one shot, its author had Claude build an autorouter and then drive it in a loop: route, run KiCad's DRC, read why each net is still open, change the config or the board, and route again. The router underneath is PathFinder, the negotiated-congestion algorithm FPGA tools use for their own fabric, running A\* searches on a 0.05 mm multilayer grid. It is aimed at the hard end of the problem: BGA escapes, a wide bus between two BGAs on inner layers, and FPGA pin swaps to untangle that bus. Its author used it on an 8-layer M.2 SDR card with two BGAs.

It works at a different layer from both runs above. It does not draw a schematic or place parts; it starts from a placed board, so it competes with the routers, not with the toolchains. We gave it two placements with all copper removed and ran its defaults: `pcb-router plan` for the config, 0.6/0.3 mm vias to match the boards, and `pcb-router run` with 8 jobs. No agent was in the loop and nothing was tuned between runs.

The first is the bare agent's placement, routed in its run by Freerouting.

|                           | Freerouting (the bare agent's run) | pcb-router |
| ------------------------- | ---------------------------------- | ---------- |
| Unconnected after routing | 0                                  | **0**      |
| Segments, vias            | 381, 48                            | 686, 119   |
| KiCad DRC errors          | 0                                  | 0          |

The second is Synth's placement from a December rerun of the Synth side: the same brief and model, on the current Synth. Synth's routers take Synth source, so on this placement we could also run every router Synth supports, each from the same placement and with Synth's own validation. Every board was then checked the same way, by KiCad's DRC with the project's design rules and zones refilled.

| Router                               | Unconnected | DRC errors | Segments | Vias | Track length | Time   |
| ------------------------------------ | ----------- | ---------- | -------- | ---- | ------------ | ------ |
| KiCadRoutingTools (Synth's default)  | 0           | 0          | 493      | 74   | 1,403 mm     | 59 s   |
| Freerouting                          | 0           | 0          | 263      | 75   | 1,037 mm     | 36 s   |
| FastRoute                            | 0           | 0          | 286      | 65   | 1,007 mm     | 32 s   |
| Oxitrace                             | 0           | 0          | 240      | 71   | 995 mm       | 31 s   |
| Trouting                             | rejected    | -          | 603      | 90   | -            | 100 s  |
| pcb-router (defaults, no agent loop) | **8**       | 0          | 347      | 52   | 1,027 mm     | 10 min |

Trouting connected every net, but put 42 vias inside pads, which this fabrication profile does not allow, so Synth's validation rejected the board and delivered nothing. The times include each tool's own checks.

![The bare agent's placement routed by pcb-router: every net connected, 119 vias](/img/blogs/bare-agent-vs-synth/pcb-router-konnect-board.webp)

![Synth's December placement routed by pcb-router: 8 connections left open, 52 vias](/img/blogs/bare-agent-vs-synth/pcb-router-synth-board.webp)

_The two placements routed by pcb-router with its defaults._

So, is it better? Not on this board. On Synth's placement, four of Synth's five routers connected every net in under a minute; pcb-router left 8 connections open after ten, and on the bare agent's placement, which it finished, it used more than twice Freerouting's vias. It did use the fewest vias on Synth's placement, and every board it wrote was DRC-clean, but an open connection is a board you cannot order. Two caveats keep this from being a verdict on pcb-router. A two-layer board with no BGA and no inner planes is the opposite of what it is for: it expects power and ground to reach planes through vias, and with no plane to reach its finish rounds have to route power pads as plain tracks. And we ran it without the agent loop it is designed around. Its own README is modest even on its home ground: a dense eight-layer board with two BGAs still ends with 13 to 24 open connections after an hour or more. Whether it beats these routers on that kind of board is a test we have not run yet.

The table also says something about Synth: its default router laid the most copper of the four that finished, about 40 % more track than Oxitrace or FastRoute. A default should be the one that does best on boards like this.

What we do take from it is how it reports. It treats its own output as a draft. It never writes the input board, and it lists every part move and pin swap it makes. For each net it could not route, it gives the reason and what to change. It also ran a check neither of our runs had: decoupling caps against the power pins they serve. Against a 3 mm limit, it flagged C10 at 4.8 mm and C11 at 7.5 mm from their pins on the bare agent's board, and C6 at 3.9 mm on Synth's. That is the same kind of check as the clamp-to-connector distance above: a placement relationship, not a connection, and none of our checks covered it.

It also changes the shape of the question this post asks. "Bare agent or compiler" assumes the agent works with tools someone else built. Here the agent built a narrow, deterministic tool for the hard part and then used it. The router is repeatable; the agent writes its config and reads its reports. That is close to the split Synth makes between source the agent writes and a compiler that checks it, applied to routing instead of the whole design.

## So when should you use which?

**Use a bare agent on KiCad when:**

- you already have a KiCad project. Synth goes one way, source to KiCad. It does not import an existing board into source yet;
- the board needs parts Synth's registry does not have, and you do not want to author them;
- it is a one-off, and you will review and finish it in KiCad yourself;
- you want hand-level control of placement and routing, and only want help with the tedious parts;
- you or your team will not adopt a new language for one board.

**Use Synth when:**

- the design will change many times, and you want each change to be a reviewable diff;
- the agent runs unattended: in CI, on a server, or across many boards. Then you need a gate that says no, not a person ready to click through KiCad dialogs;
- you need the same output from the same input, for audit or for release;
- you want errors the agent can act on: a location in the source, a diagnostic code and a suggested fix, rather than a screenshot;
- you care that parts and pins come from a reviewed registry, so an invented part number is a compile error and not a footprint that looks almost right.

The two are not exclusive, either. Synth's output is a KiCad project, so a sensible workflow is to start in Synth, keep the source as the record, and finish the details in KiCad, with or without an agent.

## What this run tells us to fix

We would not be doing our job if we only listed the bare agent's weaknesses. Synth lost the first round here, and the reasons are specific:

1. **Routing.** The first router, KiCadRoutingTools, put 212 vias on the board fanning out the MCU, and the return-path gate could not be satisfied on two layers. Switching to FastRoute cut that to 89, but the default should have worked first time.
2. **The gate's defaults.** A fast-edge return-path rule should not apply to a board whose fastest signal is 400 kHz I2C without the designer saying so.
3. **The brief.** Board size and header pin counts are in the prompt. Synth should hold the design to them, and say so when it cannot. We named the board-size gap in our last post, and it is still open: an `outline` the agent does not declare is a size Synth does not check.
4. **Coming from KiCad.** Most engineers have a KiCad project already. Until Synth can import one, the bare agent wins by default for them.
5. **Registry breadth.** A few hundred curated parts covered this board. They will not cover yours.
6. **Protection placement.** Synth put the GPIO clamps 23 to 68 mm from the header they protect, and nothing flagged it. A clamp belongs at the connector, and the gate should say so.

## Frequently asked questions

### Can a bare agent with a KiCad MCP server design a working board?

In our run, yes: a DRC-clean, 84 × 50 mm two-layer board with fab files in about 30 minutes, with three manual steps in KiCad. Whether it _works_ is a question for a design review and a bench, for either toolchain.

### Is Synth slower?

Synth was faster to a compiling, checkable schematic (3 minutes against about 9) and to a first routed board, but slower to a board it would release, because its routing gate rejected the first one. How long that takes depends mostly on the router.

### How much did each run cost?

At Opus 5.5 list prices, $9.70 for the bare agent and $2.95 for Synth's first session, from the token counts in each run's transcript. Most of the difference is the bare agent re-reading its long, object-by-object conversation on every call.

### Why did Synth's agent make so many fewer tool calls?

Because it writes the whole design as source and lets the compiler do the placement of symbols, wiring and export. A bare agent builds the schematic and board object by object, so a 50-part board takes hundreds of calls.

### Is Konnect a competitor?

Not really. It was a good tool for driving KiCad from an agent, and Synth outputs KiCad projects. We used the open-source Konnect 0.12.1 (AGPL-3.0) as released. The project has since moved to Konnect-EDA, which is closed source, so what you can download today may behave differently.

### What about an agent driving a router it built, like pcb-router?

It solves a different part of the problem: routing a placed board, especially one with BGAs and inner planes. Not on a board like ours. With its defaults it routed the bare agent's placement completely, with more than twice Freerouting's vias, and left 8 connections open on Synth's placement, where four of the five routers Synth supports left none. It was built for multilayer BGA boards, which we have not tested it on, and it could sit behind either toolchain in this post.

### Does this prove Synth is better?

No. It is one board, one run each, one model. It shows where each approach is strong, and it shows us what to fix.

## Try it

Synth is open source under Apache-2.0: [github.com/absmach/synth](https://github.com/absmach/synth). Run `synth mcp --stdio`, point your own agent at it, give it a brief you have already built by hand, and compare. If it loses, tell us why. That is how this post started.
