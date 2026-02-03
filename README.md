# NASA Rotor 37 – ANSYS CFX Post-Processing Report

This repository documents the post-processing and technical interpretation of an ANSYS CFX simulation for the NASA Rotor 37 transonic axial compressor benchmark.

## Scope
- Performance extraction (total pressure ratio, isentropic efficiency, power)
- Flow-field interpretation (shock structures, loss regions, spanwise trends)
- Mesh/solution quality notes and improvement recommendations

## Case setup (summary)
- Solver: ANSYS CFX
- Compressible turbulent flow, rotating reference frame for rotor
- Inlet specified with total conditions; outlet with static pressure

## Key results (from the report)
- Rotational speed: ~17,189 rpm
- Mass flow: ~20.661 kg/s
- Total pressure ratio: ~2.10
- Total-to-total isentropic efficiency: ~86%
- Power requirement: ~1.647 MW

## Technical highlights
- Transonic relative Mach and shock-related loss regions identified via entropy / total pressure contours
- Spanwise trends indicate stronger shock/loss behavior near the tip region
- Mesh resolution is documented; further mesh-independence studies recommended, especially around tip & shock regions

## Files
- `docs/rotor37-cfx-postprocessing.pdf` — Full report (PDF)

## Keywords
CFD, turbomachinery, transonic compressor, Rotor 37, ANSYS CFX, post-processing, performance analysis.
