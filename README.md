# AI-EDA

Open-source analog IC design automation sandbox.

## Phase 1: ngspice smoke test

On Ubuntu, install `python3` and `ngspice` (e.g. `sudo apt-get update && sudo apt-get install -y python3 ngspice`). Run `python3 rc_smoke.py`. The script generates a netlist, runs ngspice batch mode, saves a log, and compares measured bandwidth and integrated resistor thermal noise with theory. No Python dependencies are required.

The initial circuit is an ideal 10 kΩ / 10 pF low-pass at 27 °C. This is not a transistor-level or oscillator phase-noise simulation.

Next stages: SKY130 model integration, oscillator transient noise, KLayout and physical verification. Do not put proprietary PDKs, papers, tokens or private circuit data in this public repository.
