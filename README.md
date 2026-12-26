# WinTun — WINd TUNnel

An open, AI-assisted digital wind tunnel that runs entirely in the browser.
WinTun simulates two-dimensional airflow and water flow around aerofoils and
other test bodies in real time, visualising velocity, pressure and vorticity
fields, streamlines and smoke tracers, with live lift/drag coefficients.

**Author:** Darshit Shetty (final-year aerospace engineering student) —
physics, specification and validation.
**Implementation:** AI-assisted. The solver code was generated with AI
assistance under the author's direction and reviewed against the physics
checks listed below. This project is not presented as hand-written CFD code
or as engineering-grade simulation.

## Test bodies and configurations

- NACA aerofoils: 0009, 0012, 0015, 0018 (symmetric); 2412, 2415, 4412, 4415 (cambered)
- High-lift configurations: clean, slat only, flap only, slat + flap
  (rigging after Balaji et al. 2006 takeoff reference: slat 25°, gap 0.021c,
  overhang 0.01c; flap 20°, gap 0.028c, overhang 0)
- F1 rear wing with animated DRS (closed / open, leading-edge-lift kinematics)
- Cylinder (vortex shedding), flat plate (edge-on / face-on)
- Converging–diverging nozzle (internal flow, subsonic)
- Air mode 5–80 m/s; water (hydrofoil) mode 1–20 m/s, cavitation not modelled
- Angle of attack −10° to +20°, with preset buttons and sliders

## Method

- D2Q9 lattice-Boltzmann method, TRT collision, bounce-back walls
- Smagorinsky eddy viscosity (Cs = 0.10) and a disclosed Prandtl
  mixing-length boundary-layer model (κ = 0.20)
- Momentum-exchange force measurement; coefficients reported as settled
  mean ± standard deviation, provisional values labelled
- Physical speed mapped to a clamped lattice Reynolds number (900–2,000)
  at fixed lattice velocity for Mach/stability; physical and lattice
  Reynolds numbers both displayed
- Polar recording keyed by full test condition (body, configuration, fluid,
  speed): CL, CD and L/D versus α, with CSV and PNG export
- Measured flow-state classification from reverse-flow fraction and
  coefficient unsteadiness, not hard-coded angle thresholds

Numerical techniques (absorbing sponge boundaries, surface-faded
initialisation, neighbour refill of freed cells, display filtering) follow
the methods note of Srikaran (2026) for a comparable browser LBM tunnel,
implemented independently and cited in the application.

## Validation checks (settled, lattice Re ≈ 1.75 × 10³)

| Case | Result | Expectation |
|---|---|---|
| NACA 0012, α = 0° | CL = 0.000 | Symmetric section: zero lift |
| NACA 0012, α = 6° | CL = +0.46, CD = 0.15 | Positive lift, attached flow |
| NACA 4415 clean, α = 0° | CL = +0.15 | Cambered section: positive lift at zero incidence |
| NACA 4415 clean, α = −4° | CL = −0.16 | Zero-lift angle between −4° and 0° |
| NACA 2412 slat+flap, α = 12° | CL = 2.25, CD = 0.54 | High-lift increment from slat/flap |
| F1 wing, α = 0°, DRS closed → open | CL −0.98 → 0.00, CD 0.26 → 0.20 | DRS dumps downforce and drag |
| Cylinder | CL ± 0.80, CD ≈ 1.41, St ≈ 0.2–0.27 | Kármán vortex shedding |
| CD nozzle | U_throat/U_inlet = 1.63, area ratio 1.61 | Continuity through the throat |

## Limitations

- Coefficients are qualitative estimates at lattice Reynolds number of order
  10³, far below the physical Reynolds number displayed; drag is high and
  L/D is of order 1–4. Results are for education and trend comparison, not
  design.
- Two-dimensional flow: no tip vortices or spanwise relief.
- Separation occurs earlier than at flight Reynolds number; the
  mixing-length model mitigates but does not remove this.
- Test-section blockage and staircase bounce-back walls (first-order)
  affect forces, notably for bluff bodies.
- Weakly compressible formulation: acoustic artefacts are controlled, not
  eliminated. No cavitation, shocks or choking are modelled.

## Running

Open `index.html` in any modern browser. No build step, no dependencies,
no server required. GitHub Pages: Settings → Pages → deploy from branch
`main`, root folder.

## References

- Balaji, Bramkamp, Hesse & Ballmann, "Effect of Flap and Slat Riggings on
  2-D High-Lift Aerodynamics," *Journal of Aircraft* 43(5), 2006.
  DOI: 10.2514/1.19391.
- Srikaran, "AERO·TUNNEL: A Real-Time D2Q9 Lattice–Boltzmann Smoke Tunnel
  in the Browser," Numerical Methods Note, July 2026.
- Mishra et al., *Wind Energy Science* 9, 235–252, 2024 (validation
  practice: grid independence, coefficient statistics, Cp comparison).
- Watanabe et al., AIAA 2014-0982 (digital wind tunnel / EFD–CFD
  integration framing).

## Licence

MIT — see `LICENSE`.
