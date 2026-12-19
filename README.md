# Pluto Electronics

Welcome to the electronics repository for our quadruped robot **Pluto**. Here you can find all cable harnesses, wiring documentation, and PCBs.

## General Overview

The root directory contains a **Draw.io** diagram providing a high-level overview of the system components, power distribution, and how modules are interconnected.

## Cable Harnesses

Harness definitions are maintained as **WireViz** YAML files.

### Naming Convention

```text
<ID>_<origin>-to-<goal>_<connector>[_<type>]
```
- \<ID>: Sequential identifier (e.g., WH-001, WH-002) matching physical cable labels.

- \<origin> / \<goal>: Short module or joint names (e.g., PDB, FL-Hip, FL-Knee, using FL, FR, RL, RR for legs).

- \<connector>: Connector family and variant (e.g., XT30-2x2).
- \<type> (optional): Functional variant such as Y (splitter/y-bracket), EXT (extension), or PWR.

Example: WH-001_Hip-to-Shoulder-XT30-2x2_Y

### Building Diagrams
Run Wireviz against a harness YAMl file to generate its diagram and BOM:

```bash
wireviz ./harness.yaml
```

# PCBs
Custom boards (such as power distribution or splitter PCBs) live here with their schematics, layout files, and manufacturing exports.