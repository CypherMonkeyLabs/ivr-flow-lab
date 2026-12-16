# CypherCX IVR Flow Lab

Built with GitHub Copilot Fusion in the GitHub Copilot app.

CypherCX IVR Flow Lab is a free, open-source learning lab for exploring a synthetic
contact-center call flow. It runs entirely in the browser as a static page and requires
no build step.

**Live lab:** https://cyphermonkeylabs.com/ivr-flow-lab/

Press keys on the pastel softphone (or use your keyboard) and watch a synthetic caller move
through the greeting, menus, self-service, queues, agents, callback and voicemail. A
simulated call clock and a live call-event log explain what a contact-center platform does
at each step.

## What you can try

- **Start call**: the call arrives, the greeting plays, a business-hours check runs, then the main menu.
- **Main menu**: 1 balance, 2 billing, 3 support, 4 sales, 0 repeat the menu, * end the call.
- **Support menu**: 1 tech support, 2 hours & location, 9 back to the main menu.
- **Balance lookup / hours & location**: 9 back, * end the call.
- **In a queue**: the prompt shows your position and an estimated wait. **Wait in queue** moves you up; when you are first, an agent answers. 1 books a callback, 2 leaves a voicemail.
- **Invalid keys stay live**: a key that is not offered is a *no-match*. If no key arrives within 8 s of call time, that is a *no-input*. Both replay the prompt, and after 3 tries the call follows the fallback (tech-support queue from a menu, otherwise disconnect).
- **No input (let it time out)** triggers a no-input straight away. **Hang up (abandon)** ends the call; hanging up in a queue counts as abandoned.
- **Type-ahead**: a key pressed during the greeting is kept and used when the menu starts.
- **Auto demo**: plays a call with an invalid entry, the support submenu, the queue and an agent.
- **Map boxes** are display only. Clicking one explains that step; it never skips the call ahead.

## Scenario controls

| Control | Options | What it teaches |
| --- | --- | --- |
| Business hours | Open, Closed, Holiday | Hours checks run before the menu; closed and holiday callers hear a message and can leave a voicemail |
| Queue load | Light (1 ahead), Normal (2), Busy (4) | Position in line and estimated wait time |
| Caller | Standard, VIP, Spanish line | Priority placement at the front of the queue; line-based language choice |
| Agents | Answer normally, Next agent misses the ring (RONA) | Ring-no-answer: the call returns to the front of the queue |
| Clock speed | 1x, 2x, 4x | Simulated call time, including the no-input countdown |
| Key tones | on / off | Optional DTMF tones generated in the browser |

## Session report

Each finished call adds a record (scenario, path, outcome, length, queue wait, service level).
The KPI strip shows calls, handled by agent, contained in self-service, abandoned in queue,
service level (answered within 20 s of queue time) and average speed of answer (ASA).
Records stay in your browser (localStorage) and can be downloaded as CSV.

## Missions

Ten missions set up a scenario and grade the call when it ends: **Pass**, **Partial** or **Fail**,
with a short debrief. Examples: contain a call in self-service, hit the retry limit and see the
fallback, handle a RONA, route a holiday call to voicemail, see an abandon.

## Design your own menu (flow JSON)

Edit the JSON to change the greeting, menu prompt, which key goes where, the balance message,
the number of tries and the fallback. The editor validates the JSON and explains errors.
Everything stays in your browser. Load and download JSON files to keep your designs.

## Learn the ideas

| Step | What it means in a contact center |
| --- | --- |
| Greeting / prompt | Plays audio to the caller |
| Hours check | Sends closed or holiday callers to a message instead of the menu |
| Menu | Collects DTMF digits and branches |
| No-match / no-input | Invalid key or no key before the timeout; retry, then fallback |
| Self-service | Gives information without an agent (balance, hours) |
| Queue | Holds the caller until an agent is free; position and estimated wait |
| Agent (ACD) | Automatic call distribution picks an available agent with the right skill |
| RONA | The chosen agent does not answer; the call is re-queued at the front |
| Callback | Caller keeps their place and gets a call back |
| Voicemail | Caller leaves a message |
| Abandon | Caller hangs up while waiting in a queue |
| Service level / ASA | How quickly queued calls are answered |

All timings and estimates are simple teaching values, not measurements from any platform.

## Run locally

Open `index.html` directly in a modern browser, or serve the folder with any static
file server, for example `python3 -m http.server 8000`.

## Build history

- **Hand-built first version**: static pastel softphone and call-flow map.
- **Copilot Fusion build**: rebuilt with GitHub Copilot Fusion (Standard) in the GitHub Copilot app, plus minimal bug fixes.
- **Follow-up edits by hand (after the Fusion build)**:
  - Fixed: menu option 1 now plays the balance lookup instead of the hours message; map boxes no longer skip steps; "Completed" replaced by "Handled", which counts only calls answered by an agent or finished in self-service.
  - Fixed: route lines that pointed at the wrong boxes; the caller marker covering box labels; Reset or Start call during the auto demo; quick double Start; no way to end a call from the keyboard; missing favicon; low-contrast labels and buttons; small map text on phones.
  - Restored from the first version: support submenu, 0 repeat, 9 back, * end call, balance lookup, queue position, and the "Learn the ideas" table.
  - Added: all 12 keys live, no-match and no-input retries with a fallback, no-input countdown, type-ahead, simulated call clock, live call-event log, call records with KPIs and CSV download, scenario controls, graded missions, glossary per step, flow JSON editor, optional key tones.
  - Proof screenshots: covered a local folder path and a local preview address; those two images are now SVG copies of the redacted screenshots.

## Remaining work (ideas, not built yet)

- A fuller queue and agent engine (agent states such as available, on call, wrap-up; overflow).
- Callback number capture and confirmation.
- Spoken prompts.

## Contribute

Community contributions are welcome. Please keep all names, locations, calls, and
queue activity synthetic and avoid adding real customer or operational data.

This project is licensed under the [MIT License](LICENSE).

## Proof of build

The lab was built with GitHub Copilot Fusion (Standard) in the GitHub Copilot app.
Session screenshots are in [docs/](docs/):

- [Fusion selected in the model picker](docs/fusion-01-enabled.png)
- [Fusion build session](docs/fusion-02-session.svg)
- [Build output folder](docs/fusion-03-done.svg)
