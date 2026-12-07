---
slug: "can-llms-design-pcbs-synth"
title: "Can LLMs Design PCBs? What a Compiler Adds to GPT-6 Astra, Claude and Every Model After Them"
description: "Frontier models can now drive KiCad and pass schematic benchmarks. What we saw running five qualification boards through Synth: where models fail, what a circuit compiler catches, and what neither proves."
date: "2026-12-07"
author:
  name: "Rodney Osodo"
  picture: "https://avatars.githubusercontent.com/u/28790446?v=4"
coverImage: "/img/blogs/can-llms-design-pcbs-synth/cover.webp"
ogImage:
  url: "/img/blogs/can-llms-design-pcbs-synth/cover.webp"
tags:
  - synth
  - synth-ee
  - hardware
  - electronics
  - pcb
  - ai
category: blog
---

In September, OpenAI's GPT-6 Astra launch included a short clip of the model placing and routing a board in KiCad. Within days it was on [Hackaday](https://hackaday.com/2026/09/05/can-ai-now-design-pcbs-that-just-work/), in a long [KiCad forum thread](https://forum.kicad.info/t/open-ai-claims-gpt-6-astra-can-make-pcb-boards/71487), and in a run of follow-up tests from [JLCPCB](https://jlcpcb.com/blog/gpt-6-astra-pcb-design-in-kicad), [NextPCB](https://www.nextpcb.com/blog/gpt-6-astra-kicad-pcb-routing-test) and [Quilter](https://www.quilter.ai/blog/llm-pcb-layout-gpt-6-astra).

The question everyone asked was the right one: **can a large language model design a PCB?**

We build [Synth](https://github.com/absmach/synth), an open-source compiler for circuit boards, and Synth Enterprise, which runs an AI agent on top of it. So we have a stake in the answer, and we should say up front where we stand: **we do not think the model is the design tool. We think the model is the designer's fastest junior, and it needs a compiler.**

This post is about what that means in practice. It is based on our own runs, including the failures, and it says plainly what our evidence does and does not prove.

## What the Astra demo and the benchmarks actually show

Two things are worth separating.

**Operating an ECAD tool is not the same as solving layout.** NextPCB's reproduction of the KiCad demo found the routing ran through the usual path: export a DSN file, route it with Freerouting, import the session back into KiCad. Their conclusion was that Astra [did not calculate the routing itself](https://www.nextpcb.com/blog/gpt-6-astra-kicad-pcb-routing-test). That is not a criticism. It is what a competent engineer does with an autorouter. But it means the demo shows a model _driving_ tools, not a model that has learned layout.

**The headline benchmark does not measure layout.** The 69.3% figure that circulated with the launch comes from [EEBench](https://eebench.org/blog/can-ai-design-circuit-boards-yet/), atopile's electrical-engineering benchmark. EEBench is a good benchmark: it grades designs by simulation, build checks and BOM constraints rather than by asking another model. But its own authors say it does not yet cover layout, manufacturing or bring-up. Layout-focused benchmarks such as [OmniLayout](https://arxiv.org/html/2607.03261) report that current multimodal models still do poorly on placement. (EEBench is also built by a company with a product in this space. So are we, and so is Quilter. Weigh all of us accordingly.)

And a clean result is not a finished board. JLCPCB's own write-up has a section titled, accurately, [_Why a Clean KiCad DRC Is Not a Manufacturability Check_](https://jlcpcb.com/blog/gpt-6-astra-pcb-design-in-kicad).

So the honest summary in late 2026 is: models are good at schematic-level reasoning, competent at operating tools, and unproven at the physical problem.

## Three ways to put a model to work on a board

|                         | A model alone                        | A model driving an ECAD tool                                                                     | A model writing source for a compiler (Synth)                                                                             |
| ----------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| What the model produces | Prose, a netlist, maybe a KiCad file | Edits to the schematic and board, one object at a time, through clicks, scripts or an MCP server | Board source code: parts, connections, groups, placement hints                                                            |
| How parts are grounded  | Whatever the model remembers         | The tool's open libraries                                                                        | A versioned registry; an unknown part or pin is a compile error                                                           |
| What checks it          | Nothing                              | The tool's ERC and DRC, when the agent or a person runs them                                     | The compiler on every candidate: parse, electrical rules, power budget, interface rules                                   |
| Feedback to the model   | None                                 | Check reports, tool results and screenshots                                                      | Structured diagnostics with locations and suggested fixes                                                                 |
| Placement and routing   | None                                 | The tool's autorouter, often Freerouting                                                         | Deterministic placement; routing through an external router (Freerouting, KiCadRoutingTools or FastRoute), then KiCad DRC |
| Reproducible            | No                                   | No: the design is whatever the last edit left                                                    | Same source, same output; every artifact tied to a revision hash                                                          |
| Reviewable as a diff    | No                                   | No                                                                                               | Yes                                                                                                                       |

The right-hand column is not a better router. It is a better _loop_: the model proposes in a language a machine can check, the compiler says exactly what is wrong, and the model or a deterministic fix repairs it.

The middle column is a real option, and a capable one: a coding agent with a KiCad MCP server can run ERC and DRC itself and ship a clean board. We put it head to head with Synth on one brief in [a follow-up post](/blog/bare-agent-vs-synth/), and the bare agent finished first.

![The walkthrough board's Synth source in Synth Enterprise: functional groups, parts from the registry and placement hints](/img/blogs/can-llms-design-pcbs-synth/reviewable-source.webp)

_What the model actually produces in Synth: 208 lines of board source a person can read, grouped by function, with every part drawn from the registry._

## What we saw when models designed real boards

We took the five boards from Synth's public [qualification set](https://github.com/absmach/synth/tree/main/qualification): an I2C sensor node and a protected 12 V power hub (Class A), and a 24 V buck converter, a USB-C dual UART and RS-485 adapter, and a four-layer PT100 RTD front end with a 24-bit ADC and an RP2350 (Class B). Each went from a written brief through Synth Enterprise's agent to an accepted revision: a routed KiCad board that Synth Enterprise accepted only once its gates passed on that exact revision. The source compiles with zero ERC errors, every net is routed, KiCad's DRC is clean against the JLCPCB rules, and the exported files are tied to the revision by content hash.

Accepted is not qualified. These are qualification boards, but none of them has completed qualification, and every one is still marked experimental in the [qualification matrix](https://github.com/absmach/synth/blob/main/qualification/matrix.toml). The I2C sensor node's package, for example, records `qualified: false`: independent ERC review, disposition of the DRC warnings, fabrication and DFM review, sourcing review and bench bring-up are all still open. When this post says a board passed, it means Synth's checks passed, not that the board has been built and proven.

The model in the loop was not the bottleneck. Its mistakes were. These are failure modes we logged, each caught by the compiler or the agent's gate rather than by a person:

- **Invented parts and pins.** Drafts referenced part IDs that do not exist, or put a resistor in the capacitor slot. In Synth the registry is the source of truth, so these are compile errors, not silent substitutions.
- **Dropped connections.** A repair that rewrote the whole design left an EEPROM with every pin floating. The diagnostics named it, and the repair loop now restores connections the model was not asked to touch.
- **Plausible but wrong wiring.** USB-C CC pins wired to the USB data lines. A regulator enable left floating. A sensor's second ground pin left unconnected. Each has a diagnostic, and several now have deterministic fixes, applied before any model is called.
- **Wrong use of a part.** SPI lines put on pins the microcontroller cannot use for SPI. The registry knows which pins can, so the fix is mechanical.

Here is what that looks like. Both figures are unedited Synth output on the walkthrough board, with one model-style mistake introduced each time.

![Synth refuses an invented part ID, bme688_lga8, with error E-SYNTH-COMP-001 and suggests bme680_lga8](/img/blogs/can-llms-design-pcbs-synth/compiler-unknown-part.webp)

_One wrong digit in a part ID. The registry rejects it and suggests the part the model meant; the corrected source compiles with zero errors._

![Synth reports E-SYNTH-CONNECT-001: the BME680's required second ground pin U3.gnd2 is floating](/img/blogs/can-llms-design-pcbs-synth/compiler-floating-ground.webp)

The second one is not hypothetical: it is the exact error that stopped one of our runs, and the agent now fixes it without calling a model.

None of this needed a larger model. A small, fast model plus the compiler got all five boards to clean electrical checks and a clean KiCad DRC against the JLCPCB rules. A larger model makes these mistakes less often. It does not make them impossible, and without a compiler you would not know which board has them.

## What the compiler missed, and what caught it

It would be easy to stop there. We should not, because the most useful catch of the day did not come from a check.

On the I2C sensor node, every check passed: compiler ERC, KiCad DRC, routing complete. Then we asked the model to _summarize_ the design. It read the source against the design's own notes and found that the 10 kΩ reset pull-up was pulling a header pin instead of the reset line, and that two GPIO series resistors were connected at one end only.

![Synth's design summary flags misrouted J4 pins, floating resistors R10 and R11, and a missing external NRST pull-up, next to the routed board](/img/blogs/can-llms-design-pcbs-synth/review-summary.webp)

The person asked for exactly that fix. Because the board is source, the change is a diff anyone can review, and each request ran the same checks and routing again:

![The fix as a seven-line diff: R1 removed, R10 and R11 connected to J4, and R2 moved onto U2's NRST](/img/blogs/can-llms-design-pcbs-synth/review-diff.webp)

That is a model doing what models are genuinely good at: reading and cross-checking. It is also a gap in our checks, which we have since closed for the general case. A two-terminal part connected at one end now blocks the gate. A pull-up on the wrong net still needs a reviewer.

Two lessons. First, models are better reviewers than layout engines. Second, **"all checks passed" is a statement about the checks, not about the board.** Which brings us to the boundary.

## What Synth's evidence proves, and what it does not

On the four-layer RTD front end, the evidence in Synth shows:

- the source compiles and the electrical-rule check has zero errors;
- every net is routed (zero unrouted);
- KiCad's DRC passes the JLCPCB clearance and width rules on that exact board, and we re-checked the stored board independently;
- the exported KiCad files belong to one accepted revision, by content hash.

![Checks and diagnostics for the four-layer RTD front end: compiler ERC clean, physical DRC clean and renderer-attested, routed with zero unrouted, release blocked](/img/blogs/can-llms-design-pcbs-synth/evidence-checks.webp)

_Every tile is evidence for this exact revision, including the one that is not green._

![Versions for the RTD front end: the accepted revision with its parent and content hash, and its source](/img/blogs/can-llms-design-pcbs-synth/evidence-versions.webp)

It does **not** show:

- signal, power or RF integrity, or USB impedance: DRC is geometry, not physics;
- the analog accuracy or noise of a 24-bit front end, which needs analysis and a bench;
- that the board matches every line of the brief: this one came out 65 × 65 mm against a requested 40 × 44 mm, and no check said so;
- that it is ready to order: procurement and cost evidence were still open, so Synth kept the release blocked.

![Delivery and manufacturing for the RTD front end: ERC and DRC clean and manufacturing artifacts attested, but release blocked because procurement is not frozen and the cost report is incomplete](/img/blogs/can-llms-design-pcbs-synth/evidence-release-blocked.webp)

We think this list matters more than any benchmark score. A tool that shows you the boundary of its evidence is more useful than one that shows a green tick.

## Where models belong in hardware design

Our view, after running these boards:

1. **Turning intent into topology.** A model is the fastest way from "a protected 5 V input, an STM32 and a BME680" to a first circuit. Give it a registry to choose from, not its memory.
2. **Writing source, not editing boards object by object.** Text a compiler can check is a better interface for a model than a run of clicks or tool calls. It is also something a person can review in a diff.
3. **Repairing against diagnostics.** Structured errors with locations turn a model's guess into a targeted fix. Many fixes do not need a model at all.
4. **Reviewing.** Summaries, cross-checks against requirements and datasheet reading are where models already earn their keep.
5. **Not as the authority.** Acceptance, release and fabrication stay with a person, and with evidence they can inspect.

What a model does not replace: a verified part library, deterministic checks, real placement and routing, KiCad's DRC, and an engineer who knows what DRC does not cover.

## It is also slower, on purpose

A model alone answers in seconds. Our first draft of a board took about 40 minutes to reach review, because placing, routing and running DRC on every candidate takes time. We are cutting that: most of it is repeated work we can skip. But some of it is the price of a result you can check, and we think that price is worth paying.

## Frequently asked questions

### Can an LLM design a PCB on its own?

It can produce a schematic-level design that is often close, and it can operate KiCad or EasyEDA. Without a compiler and checks you cannot tell which of its outputs are right. Public benchmarks measure schematic-level work, not layout or manufacturability.

### Does Synth use an LLM?

Synth core does not. It is a compiler: it parses board source, checks it against a part registry and 189 documented diagnostics, places, routes and exports KiCad files. Synth Enterprise runs an AI agent that writes and repairs that source, and you can use any model you like with Synth's MCP server.

### Does Synth's router beat Freerouting?

That is not our claim. Synth routes through an external router (Freerouting, KiCadRoutingTools or FastRoute) and validates the result with KiCad's DRC. Synth's value is in what happens before and after routing: a design that compiles against real parts, diagnostics a model can act on, and evidence tied to one revision.

### Does a clean DRC mean the board is ready to manufacture?

No. DRC checks geometry against the fab's rules. It does not check signal or power integrity, analog performance, thermal behaviour or whether the board meets its requirements. Synth keeps a release blocked until procurement and cost evidence exist, and a person approves it.

### Is a bigger model enough?

A bigger model makes fewer mistakes. It does not tell you which ones it made. That is the job of the compiler, the checks and the reviewer.

## Try it

Synth core is open source under Apache-2.0: [github.com/absmach/synth](https://github.com/absmach/synth). The qualification boards in this post, with their prompts, tool calls, hashes and KiCad reports, are in the [qualification folder](https://github.com/absmach/synth/tree/main/qualification).

Synth Enterprise is in private beta. [Request access](https://synth.absmach.eu), give it a brief of your own, and read the evidence before you trust the board.
