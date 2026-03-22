---
tags: project
created: 2026-02-01
status: active
---
# Home Automation Project

## Purpose & Principles
**Why am I doing this?**
> I want a unified smart home setup that runs locally (no cloud dependency) and teaches me about IoT architecture along the way.

**Constraints/Principles:**
> Must be self-hosted. No vendor lock-in. Prefer open protocols (MQTT, Zigbee). Keep it simple — automate only what's genuinely useful.

## Desired Outcome
**What does "done" look like?**
> Home Assistant running on a Raspberry Pi with MQTT broker, controlling lights, thermostat, and door sensors. Dashboard accessible from phone.

## Next Actions
- [ ] Finish MQTT broker configuration → [[TO DO LIST]]
- [ ] Test Zigbee coordinator with first sensor
- [ ] Set up Home Assistant dashboard

## Waiting On Others
| Task | Delegated To | Date Handed Off | Due Date |
|------|--------------|-----------------|----------|
| Research MQTT best practices | Claude | 2026-03-18 | — |

## Brainstorm / Notes
- Consider using Mosquitto for MQTT — lightweight and well-documented
- Zigbee2MQTT vs ZHA integration? Need to compare
- Power outage resilience: UPS for the Pi?

## Support Materials
- Home Assistant docs: https://www.home-assistant.io/docs/
- Mosquitto MQTT: https://mosquitto.org/

## Related
- [[Thinking in Systems by Donella Meadows lit note]] — home automation is literally a system of feedback loops
- [[Feedback loops are the engine of system behavior]]
