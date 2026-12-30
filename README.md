# Haier H9 Washer-Dryer Stack — Hermes Agent Skill

A [Hermes Agent](https://github.com/NousResearch/hermes-agent) skill that drives a
Haier Didaemei H9 washer-dryer combo (`Y12BLD12U1`) end-to-end: Haier cloud
protocol (reverse-engineered, no Home Assistant dependency), full 192-field
attribute model, UniHome local control findings, and the ESP32+servo
physical power-button architecture behind scheduled wash runs.

Everything in here is documented from **live measurements** on a real unit —
each non-obvious behavior is tagged with the date and test that pinned it down.

## What's in the skill

| File | Contents |
|---|---|
| `SKILL.md` | Cloud protocol (endpoints, signing, WS write channel), `BatchCmdResult` success/failure semantics, standby-time / remote-wakeup window findings, local-control (uSS/UDP-7083/MuMu/frida) status, HA/UniHome scheduling architecture, pitfalls |
| `references/full-attr-model.md` | All 192 device-model fields (writable vs read-only, value ranges) |
| `references/program-enums.md` | 91 wash programs, 46 dry programs, 14 air-care modes, error codes |
| `references/ha-scheduling-architecture.md` | The 3-slot "scheduled wash" automation: helpers, script, HA long-lived-token flow, failure isolation |
| `references/unihome-local-props.md` | UniHome `miio_lan` local read/write path, siid:piid mapping, optimistic-write caveats |
| `references/mumu-frida-localkey.md` | MuMu/frida attempts to extract the local-control `localKey`, why it's architecturally blocked, what actually works |

## Install into Hermes

```bash
git clone https://github.com/netnec/haier-h9-washer-skill
mkdir -p ~/.hermes/skills/smart-home/haier-h9-washer && cp -r haier-h9-washer-skill/SKILL.md haier-h9-washer-skill/references ~/.hermes/skills/smart-home/haier-h9-washer/   # or your skills dir
```

The skill assumes a local `~/.haier/` asset tree:
`haier.py` (cloud read/write CLI), `haier_login.py` (interactive login),
`config/haier_token.json` (token cache). These are your own working copies —
the protocol details in `SKILL.md` are what you need to build or audit them.

## Disclaimer

- Reverse-engineered protocol; all credentials are yours, stored locally, never in this repo.
- Device ID / LAN IPs in the docs are placeholders (`<DEVICE_ID>`, `192.168.1.x`) — fill them with your own.
- No warranty; writes to your appliance are fire-and-forget cloud commands — verify with read-backs as documented.
