# 🌈 CypherCX IVR Flow Lab

A free, open-source, single-page lab for learning how a contact-center **IVR (interactive voice response)** call flow works. Call in, press keys on the softphone keypad, and watch your caller 🙂 walk through the greeting, menus, self-service, queues, agents, callback and voicemail. The path you took lights up and is listed step by step.

**Live demo:** https://cyphermonkeylabs.github.io/ivr-flow-lab/

![CypherCX IVR Flow Lab screenshot](screenshot.png)

## What you can try

- **Start call**: dials the demo line and plays the welcome greeting, then lands on the main menu.
- **Keypad** (or your keyboard): only the keys that work at the current step are enabled.
  - Main menu: 1 balance · 2 billing · 3 support · 4 sales · 0 repeat
  - Support menu: 1 tech support · 2 hours & location · 9 main menu
  - In a queue: 1 book a callback · 2 leave a voicemail
  - With an agent or in self-service: * end call
- **Wait in queue**: first wait keeps you on hold, second wait connects you to an agent.
- **Click a node** on the map to take that branch.
- **Auto demo**: plays a full call: support → tech support queue → hold → tech agent → end.

## Learn the ideas

| Step | What it means in a contact center |
| --- | --- |
| Greeting / prompt | Plays audio to the caller |
| Menu | Collects DTMF digits and branches |
| Self-service | Gives information without an agent (balance, hours) |
| Queue | Holds the caller until an agent is free |
| Agent | A live person answers |
| Callback | Caller keeps their place and gets a call back |
| Voicemail | Caller leaves a message when nobody is available |

## Run it

No build step and no dependencies. Open index.html in any modern browser, or serve the folder:

    python3 -m http.server 8000

It is plain HTML, CSS and JavaScript, so it hosts on GitHub Pages as-is.

## Notes

- Everything is a **synthetic demo flow**. No real calls, phone numbers or customer data are used.
- Theme: light rainbow-pastel only.
- Built as a free learning lab and community contribution by [CypherMonkeyLabs](https://github.com/CypherMonkeyLabs). Not affiliated with any contact-center vendor.

## License

MIT. See [LICENSE](LICENSE).
