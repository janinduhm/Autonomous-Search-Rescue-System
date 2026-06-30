# Autonomous Search and Rescue System

A conceptual design study for a cost-effective, fully autonomous marine search
and rescue system targeting drowning victims — proposed as part of the Research
and Design Project module at the Department of Electrical and Electronics
Engineering, Faculty of Engineering, University of Sri Jayewardenepura
(Oct 2020 – Feb 2021).

---

## Motivation

Approximately 42 drowning deaths occur per hour worldwide. Sri Lanka has a
notably higher drowning rate than the global average. Conventional rescue
methods have three key weaknesses:

- A human rescue crew takes time to assemble before deploying — even a
  one-minute delay can be critical.
- In severe weather conditions, sending a crew puts additional lives at risk.
- Drowning detection requires a lifeguard with continuous, sensitive visual
  attention across a large area.

An autonomous system removes all three constraints: it can deploy the instant a
victim is detected, operate safely in rough conditions, and monitor
continuously using computer vision.

## System Overview

The proposed system combines two autonomous platforms that work together:

```
                    ┌─────────────────────────────────┐
                    │         UAV (Drone)              │
                    │  - Deep learning victim detection │
                    │  - GPS tracking                  │
                    │  - Deploys flotation device      │
                    │  - Guides rescue vessel via GPS  │
                    └────────────┬────────────────────┘
                                 │ GPS coordinates (XBee Pro)
                    ┌────────────▼────────────────────┐
                    │   Autonomous Surface Vehicle     │
                    │        (Rescue Vessel)           │
                    │  - GPS-guided navigation         │
                    │  - Navigates to victim           │
                    │  - Returns victim to shore       │
                    └─────────────────────────────────┘
```

**Why GPS over radio-based navigation:** sea waves create signal barriers that
make radio-based direction monitoring unreliable in open water. GPS is
unaffected by wave interference.

## Operation Flow

1. UAV patrols the designated water area.
2. On-board deep learning model detects the precise moment of drowning —
   accounting for the challenges of marine environments (partial human
   profile visible above water, moving reflections, wave motion).
3. UAV locks onto victim's GPS coordinates and deploys a flotation device
   (Type IV PFD).
4. UAV transmits victim coordinates to the Autonomous Surface Vehicle via
   XBee Pro wireless link.
5. Rescue vessel navigates autonomously to the victim using GPS waypoints,
   with the UAV providing aerial guidance to avoid obstacles.
6. Vessel retrieves the victim and returns to the coast.

## Proposed Hardware

### UAV

| Component | Model | Role |
|---|---|---|
| Flight controller | Pixhawk 2.4.8 | Autopilot and motor control |
| GPS module | u-blox 7020 (dual-mode) | UAV positioning and victim tracking |
| FPV camera | — | Live video feed for victim detection |
| Wireless link | XBee Pro | Communication with rescue vessel |

![Pixhawk 2.4.8](docs/pixhawk.png)

### Autonomous Surface Vehicle (ASV)

| Component | Model | Role |
|---|---|---|
| Hull | Inflatable rubber dinghy | Buoyant, lightweight rescue platform |
| Processing | NVIDIA Jetson Nano | Deep learning inference |
| Companion computer | Raspberry Pi 3 Model B+ | Navigation and control |
| Wireless link | XBee Pro | Receives GPS waypoints from UAV |

![Rescue vessel](docs/rescue_vessel.png)

![NVIDIA Jetson Nano](docs/jetson_nano.png)

![Raspberry Pi 3](docs/raspberry_pi.png)

![XBee Pro](docs/xbee_pro.png)

## Key Design Decisions

- **Deep learning for detection**: drowning detection in a marine environment
  is significantly harder than on land — only a partial human profile is
  visible above water, and the scene has continuous dynamic motion from waves
  and reflections. A neural network trained specifically for this environment
  was proposed over threshold-based or rule-based approaches.
- **Inflatable vessel**: remains buoyant even when loaded with control
  hardware; compact and deployable from shore or a vessel.
- **Watertight electronics enclosure**: all control circuitry on the rescue
  vessel was designed to be fully sealed.
- **UAV + vessel combination**: UAV provides aerial view to guide the vessel
  around obstacles that ground-level sensors might miss.

## Scope and Limitations

This was an academic systems design study, not a physical build. The
architecture, component selection, and methodology were validated through
literature review and feasibility analysis. The system scope was limited to
open-sea rescues (rather than all water environments) to make the problem
tractable and the research more credible.

Physical implementation, hardware integration, and field testing are
identified as the natural next steps.

## Related Work Reviewed

| System | Approach | Limitation addressed |
|---|---|---|
| EMILY | Hybrid flotation buoy-lifeboat | Cannot operate at long distances |
| AGaPaS | Autonomous + remote-controlled rescue vehicle | Requires partial human control |
| ICARUS | Coordinated UAV/UGV/USV with cognitive radio | Complex multi-vehicle coordination |
| Unsupervised Human Detection | Deep learning + UAV-deployed rescue apparatus | Closest prior art to proposed system |
