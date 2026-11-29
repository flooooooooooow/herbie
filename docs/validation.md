# Numerical validation and engineering contracts

## Regression levels

**Level 1, implemented:** analytically checkable elementary stress, elastic extension, thermal expansion, fit clearances, RSS, Cpk, PID output bounds, linear-powertrain kinematics, and zero-input equilibrium. The undamped quarter car is integrated with fixed-step RK4 and checked for bounded energy drift over 10,000 steps. A 2D linear-elastic horizontal truss reference and two-/three-variable correlated variances are also tested. Tests live in `tests/` and CI runs them with a pinned Flow compiler revision.

**Level 2, partial:** `tests/ode_platform.flow` measures observed convergence order for forward Euler (~1) and RK4 (~4) on `y'=-y` via dt refinement, checks undamped harmonic energy and analytic phase, semi-implicit Euler bounded energy drift, zero-crossing event time against `π/(2ω)`, and multirate/trace bookkeeping. `tests/verification_matrix.flow` loads versioned scenario CSVs, exports absolute/relative/RMS error budgets and observed orders, and enforces readiness-label discipline (`experimental` / `validated_for_domain` / `realtime_qualified_for_target`; never `safety_assessed` from CI). Still open: stiff-system rejection, independent high-precision reference integrations, randomized/property tests, sensitivity/Jacobian comparisons, sustained million-step profiling, memory/stack auditing and target WCET.

**Level 3, not yet implemented:** validated vehicle/rig datasets, test-bench/HIL comparison, measurement uncertainty, traceable material data, fault injection, production-target WCET measurement and release qualification.

## Core equations

Quarter car uses positive upward displacement and measured-from-static-equilibrium coordinates:

```text
Fs = ks (zs - zu) + cs (vs - vu)
Ft = kt (zu - zr) + ct (vu - vr)
ms z̈s = -Fs
mu z̈u = Fs - Ft
E = ½ ms vs² + ½ mu vu² + ½ ks (zs - zu)² + ½ kt (zu - zr)²
```

For nonzero damping or a changing road, energy is not conserved. The energy test therefore disables damping and holds the road stationary.

Planar bicycle uses linear lateral tire forces:

```text
alpha_f = delta - (vy + lf r) / vx
alpha_r = -(vy - lr r) / vx
Fyf = Cf alpha_f
Fyr = Cr alpha_r
v̇y = (Fyf + Fyr) / m - vx r
ṙ = (lf Fyf - lr Fyr) / Iz
```

The equations are **not valid at vx = 0**, at large slip angles, or beyond tire-force saturation.

Worst-case dimension arithmetic treats each input dimension as an independent allowable interval. For `clearance = hole - shaft`, the minimum is `hole_min - shaft_max` and maximum is `hole_max - shaft_min`. RSS standard deviation presumes uncorrelated input variation; real manufacturing correlations invalidate that approximation. Cp and Cpk formulas presume a measured stable process; they do not certify it.

## Safety boundaries

Flow is not an ISO 26262-qualified toolchain merely because it emits native code. Herbie has no ASIL claim, FEA correlation evidence, metrology accreditation or production quality-system certification. Physical validation, uncertainty budgeting, calibration, diagnostics, monitoring, and independently assessed safety evidence are required for regulated use.

## Reproducibility

Run `flow run tests/engineering_smoke.flow` and `flow run tests/vehicle_energy.flow` from the package root. Record the exact Flow compiler revision, OS, hardware, compilation flags, numerical results and timing histograms for any future claimed benchmark. No throughput or WCET figures are claimed by this release.

## New reference tests

\`tests/truss_uncertainty.flow\` checks a 1 m horizontal bar with 200 GPa modulus and 100 mm² section, giving 20 MN/m axial stiffness, 20 kN force for 1 mm extension, and 10 J elastic strain energy. It checks the sign pattern of the row-major stiffness matrix and verifies that a degenerate zero-length bar is rejected. Correlated dimension variance is tested against uncorrelated and perfectly correlated analytical cases.

## Electromechanical and engine regression

`tests/electromechanics.flow` checks analytical single-time-constant RC/RL steps, ideal lossless series RLC energy conservation, undamped torsional-oscillator energy conservation, ideal gear power balance and an idealised electromechanical DC motor with matching SI torque and back-EMF constants. It deliberately tests energy preservation only for parameter sets without dissipative losses or external work. `tests/engine_battery.flow` checks exact bilinear mapping and clamped extrapolation, speed conversion, torque equilibrium, idealized fuel-energy arithmetic, battery coulomb count and exact first-order RC polarization. These tests do not validate engine combustion, battery electrochemistry, power electronics, component temperature or embedded real-time timing.

## Nodal analysis baseline

`tests/circuit_network.flow` builds a 2-node 1 kΩ resistor network with a 10 mA current source from ground. The analytically expected DC voltages are 6⅔ V and 3⅓ V. It confirms conductance assembly, sign conventions, KCL residual under 10^-12 A, balance of source power with resistor dissipation, unchanged inputs after solving, invalid stamp rejection and floating-network singularity detection. This does not constitute nonlinear circuit or stiff transient validation.

## Equation-first native Flow validation (7687fc936365 compiler)

`examples/equation_vehicle.flow` uses actual Flow `flow Name { ... }` declarations with coupled `evolves as` equations and `solver { dt 1 ms method rk4 }`. A four-second constant-force test checks speed = 4 m/s and distance = 8 m for a 1 m/s² analytic trajectory. A damped quarter-car model is independently integrated by the generated Flow RK4 and existing `herbie.vehicle.quarterCarStep` at the same 1 ms step; final state components must agree within 10⁻⁸ SI. An undamped reference checks relative mechanical energy drift below 0.001 after 5 seconds.

This establishes one model/solver/kernel agreement slice but **not** broad numerical convergence, numerical certification, hardware real-time qualification, DAE capability, exact Flow/JavaScript parity, or a full vehicle model. See [numerical platform issue #3](https://github.com/flooooooooooow/herbie/issues/3) and [verification issue #9](https://github.com/flooooooooooow/herbie/issues/9).

## Covariance-aware dimensional stack validation

`tests/linear_stackups.flow` verifies a 20.00 mm bore minus 19.90 mm shaft nominal and interval 0.030–0.170 mm. With σ = 30/20 μm, perfect positive correlation gives clearance σ = 10 μm, independence yields variance 1.3×10⁻⁹ m², and perfect negative correlation gives 50 μm. Asymmetric covariance, a non-positive-semidefinite matrix, and negative half-widths are rejected; a zero covariance matrix is admitted. The method uses a caller-owned Cholesky-like factor with semidefinite pivot treatment and a relative matrix tolerance; its treatment of nearly singular matrices depends on the supplied tolerance. All dimensions are in metres; a 3D datum hierarchy remains unimplemented.

## Block-graph scaffold (issue #8)

`tests/block_graph.flow` checks:

- Valid DAG schedules with continuous source before discrete sinks
- Algebraic loop (cycle) rejected with fault 2; discrete rate down-sampling only by integer multiples
- Canonical i32 serialize → deserialize preserves schedule order

`tests/graph_codegen.flow` checks block semantics and Flow code generation in `herbie.graphgen`:

- Block faults: wrong input count for the op, a sum mixing unit tags, a non-positive rational denominator, duplicated input/output ports, a block table that does not match the nodes, an algebraic loop that the scheduler rejects before emission, and writer overflow
- Drift gate: `src/generated/graph_demo_step.flow`, emitted from the shared demo graph in `herbie.graphgen_demo`, equals the generator output byte-for-byte (regenerate with `flow run scripts/regen_graph_codegen.flow`)
- Graph → code → graph: the generated header parses back to identical nodes, edges and blocks, and re-emitting the parsed graph reproduces the same bytes
- Native execution: the compiled generated module matches the reference interpreter bit-for-bit on 200 input pairs and matches the hand-derived u = 1.5(r − y) + r/4
- A truncated header line is rejected

Unit delays and feedback, continuous states and solver selection in generated code, a visual authoring UI, plotting/tuning, and native WASM execution remain open under [#8](https://github.com/flooooooooooow/herbie/issues/8).

## Calibration pipeline (issue #17)

`tests/calibration_pipeline.flow` checks:

- Explicit train/val split rejection when sizes exceed data; affine LS recovers exact plane
- Changing validation targets does not change coefficients (no leakage)
- MAD outlier gate removes planted spike; golden-section recovers slope=2
- CSV fixture `tests/scenarios/torque_surface.csv` recovers T=20+30x+80y after outlier reject

`tests/calibration_uncertainty.flow` checks ridge fitting and fit uncertainty in `herbie.calibrate`:

- Ridge with λ = 0 reproduces the OLS report; on a centred orthogonal design the slopes follow the closed form Sxz/(Sxx + λ) with an unpenalised intercept and shrink monotonically; a collinear x = y design is singular for OLS and solvable with λ > 0
- Student-t 95 % critical values match published quantiles (table for ν ≤ 30, Cornish-Fisher expansion above)
- A replicated 2² factorial with interaction-pattern residuals gives the exact σ̂² = 8d²/5, SE = σ̂/√8, zero cross-covariance, the ridge sandwich Var(b) = σ̂²·8/(8 + λ)², and closed-form confidence and prediction standard errors
- Validation rows do not change σ̂ or the covariance (no leakage); three training rows leave no residual degrees of freedom and are rejected
- 2000 seeded noisy fits: 95 % intervals for the slope and for a new observation each cover the truth in 95.25 % and 95.2 % of trials

DOE planners, multi-map fitting with regularization catalogs, physical-constraint fitting and interpolation error bounds remain open under [#17](https://github.com/flooooooooooow/herbie/issues/17).

## Thermo-fluid / cooling loop (issue #16)

`tests/thermo_fluid.flow` checks:

- Hagen–Poiseuille Δp, orifice √(2Δp/ρ) with sign, linear pump shutoff
- Analytic pump-pipe operating point (Q and Δp match)
- Hydraulic volume integration; balanced ε-NTU = NTU/(1+NTU); closed-loop T = Tamb + Q/UA
- Coolant node transient converges to the steady radiator balance

`tests/valve_cavitation.flow` checks valves and cavitation in `herbie.valves`:

- Piecewise-linear opening map interpolation, stroke saturation to [0, 1], a closed-seat leakage floor, and rejection of non-monotone or incomplete maps
- Equal-percentage characteristic: A(1) = Amax, A(0) = Amax/R, and equal stroke steps give equal area ratios R^Δx
- Actuator: exact first-order lag 1 − e^(−t/τ), slew limit (2 /s reaches half stroke in 0.25 s), command saturation
- IEC 60534-2-1 liquid envelope for 20 °C water with FL = 0.9: FF = 0.96 − 0.28·√(pv/pc), Δp_choked = FL²·(p1 − FF·pv); below choke the flow equals the herbie.fluids orifice law; σ below σ_i flags incipient cavitation; beyond choke the flow plateaus at Cd·A·√(2Δp_choked/ρ); an outlet below vapour pressure is flagged outside the liquid validity envelope
- A 0 to 300 kPa outlet sweep is monotone, bounded by the choked flow and has no jump at the choke point; reverse Δp gives plain reverse orifice flow

Compressible and gas valve flow, two-phase/flashing models, cavitation damage, hydraulic actuators and DAE fluid networks remain open under [#16](https://github.com/flooooooooooow/herbie/issues/16).

## Electric drives / FOC (issue #12)

`tests/electric_drive.flow` checks:

- Amplitude-invariant Clarke peak-A and Park round-trip
- PM and reluctance torque formulas; locked-rotor ohmic currents; steady vd/vq drop
- Averaged inverter |v_dq| clip at Vdc/√3; FOC tracks id/iq at matched rate and at 1 kHz / 10 kHz multirate

`tests/switching_pwm.flow` checks the switched two-level inverter in `herbie.pwm`:

- The eight switching states: zero vectors 000/111 and six active vectors of magnitude 2/3·Vdc, phase voltages summing to zero, and the lossless-bridge identity Vdc·i_dc = Σ v_x i_x
- Carrier SVPWM (min-max zero-sequence injection) stays linear on the whole Vdc/√3 circle and flags saturation 5% above it
- Volt-second balance: the switched phase voltage averaged over one centre-aligned carrier period equals the commanded αβ vector within the duty-quantisation bound (4/3)·Vdc/m
- Control/PWM/plant timebase gate: control must update on carrier boundaries (integer carrier/control ratio) and the plant must resolve the carrier with an integer m ≥ 20 steps per period
- Locked rotor driven through the switched bridge settles to the ohmic vd/R, vq/R currents within (4/3·Vdc/m)/R, with non-zero per-period ripple below 2/3·Vdc/(Lq·f_carrier)
- FOC at 10 kHz synchronised to a 10 kHz carrier with a 2 MHz plant and a spinning rotor: switched mean currents agree with the averaged-inverter run within 1 A

Dead time, device voltage drops, conduction/switching loss maps, DC-link ripple, BLDC six-step, induction machines, observers and thermal saturation remain open under [#12](https://github.com/flooooooooooow/herbie/issues/12).

## Battery pack / BMS / thermal (issue #14)

`tests/battery_pack.flow` checks:

- Ns×Np scaling of capacity, voltage and resistance; SOH multiplies capacity
- Strict OCV map mid-cell pack voltage; out-of-domain rejected
- Discharge current limit, ohmic heating raising temperature, over-temp contactor open
- Passive balance ΔSOC drains the higher-SOC cell; no invented ageing curves

`tests/precharge.flow` checks the HV pre-charge sequence in `herbie.precharge`:

- 50 Ω into 1 mF from 400 V closes the main contactor at τ·ln 20 ≈ 149.8 ms (within one step), with Vc on the exact exponential and first-step current Vp/R·e^{−dt/τ}
- Closed-form pre-charge resistor energy equals C(Vp·Vc − ½Vc²) and the source energy Vp·C·Vc balances resistor plus stored energy
- With a 2 kΩ bleed load, 10 ms and 10 μs steps agree on Vc and resistor energy to 10⁻⁹ (exact exponential, Thévenin τ = (R‖Rl)·C)
- Faults: bleed load holding Vth below 95 % times out; a missing capacitor completes faster than the 20 ms minimum; an under-rated resistor exceeds its pulse energy; a residual ΔV that would drive more than the main-contactor closing limit; invalid configuration; latched faults cannot restart

Pack/harness resistance during pre-charge, contactor bounce and weld detection, and coupling to `herbie.pack` limits remain open. Coolant network, Kalman SOC/SOH estimators, cycle degradation and chemistry identification remain open under [#14](https://github.com/flooooooooooow/herbie/issues/14).

## Mean-value mapped engine (issue #13)

`tests/meanvalue_engine.flow` checks:

- Strict bilinear rejects out-of-domain queries; in-domain mid-cell value 97.5 N·m
- Analytic throttle/engine air mass balance holds manifold pressure steady
- Grid-node replay of torque/fuel/VE/Texh maps; AFR = ṁ_air/ṁ_fuel; shaft work = TωΔt
- No emissions maps or invented emission factors

Turbo, crank-angle combustion and ECU faults remain open under [#13](https://github.com/flooooooooooow/herbie/issues/13).

## Inverter dead time and device drops (issue #12)

`tests/deadtime.flow` checks the two-level leg model in `herbie.deadtime`:

- The classic dead-time error td·f·Vdc: 400 V, 10 kHz and 2 μs give 192 V and 208 V average pole voltage at 50 % duty for positive and negative current, with no error at 0 % or 100 % duty
- Switch (V0 + r·|i|) and diode (Vf0 + rf·|i|) drops in the period average for both current signs
- The sub-step switched leg with gate blanking averages to the exact period-average model for both current signs, at zero current, and where one switch's pulse is shorter than the dead time
- Duty compensation inverts the average model exactly across 10 % to 90 % duty and ±20/±80 A, and clamps to [τ, 1 − τ]; uncompensated error always opposes the current
- Star-load phase voltages remove the common mode; dead time of half a period or more is rejected

Zero-current clamping, temperature-dependent device drops, switching losses and coupling to the switched SVPWM bridge remain open.

## Driveline kernels (issue #15)

`tests/driveline.flow` checks:

- Undamped pendulum energy drift < 1e-6 and small-angle quarter-period within 1% of `2π√(L/g)`
- Lossless two-inertia shaft energy conservation; static `T = k θ`
- Open differential equal side torques and `P_in = P_out` identity
- Coulomb clutch ±capacity·engagement and NaN on invalid engagement

Quaternions, 6-DOF joints, torque converters and full multibody coupling remain open under [#15](https://github.com/flooooooooooow/herbie/issues/15).

## Contactor bounce and weld detection (issue #14)

`tests/contactor.flow` checks `herbie.contactor`:

- Closing bounce as a geometric restitution series: with a 2 ms first flight, e = 0.5 and a 0.1 ms minimum flight there are five flights and the contact settles at 24.875 ms; a bounce cap of two settles at 23.4 ms; e ≥ 1 is rejected
- A 10 μs sampled auxiliary-contact monitor counts all five bounces, reports the final touch within one sample and only reports settled after the debounce time; 0.5 ms sampling undercounts, so the monitor rate must resolve the minimum flight
- Weld detection on opening with a 1 kΩ bleed and 500 μF link: a healthy contact passes the 60 V threshold at openDelay − τ·ln(1 − thr/Vp) within one sample; a 1 mΩ hard weld and a 100 Ω resistive weld latch a fault at the window
- The detection limit Rb·thr/(Vp − thr) = 176.5 Ω: welds below it are caught, a 300 Ω weld passes as open; the link discharge is the exact exponential (step-size independent)

Contact erosion and arcing energy, coil supply dropout, and coupling to the pre-charge sequence and pack limits remain open.

## Native seven-DOF full-car ride (issue #4)

`herbie.fullcar` ports the browser seven-configuration-coordinate ride plant to native Flow with identical hardpoints and default parameters. `tests/fullcar_ride.flow` checks:

- Flat-road rest over 2 s (state ≤ 1e-12) and positive static normal loads
- Undamped energy relative drift < 0.001 over 1 s; state matches recorded `site/fullcar.js` samples to 1e-9
- One-step FL 30 mm road bump wheel state matches JS to 1e-12; sustained bump excites roll and pitch
- Damped energy falls below 2% of the initial value in 4 s; nonpositive `dt` rejected

Nonlinear tires, brakes/ABS, driveline, kinematic hardpoint validation and rig calibration remain open under [#4](https://github.com/flooooooooooow/herbie/issues/4).

## Valve-controlled hydraulic cylinder (issue #16)

`tests/hydraulic_cylinder.flow` checks `herbie.hydraulics`:

- Four-way spool metering edges equal the `herbie.fluids` orifice law for both spool directions, close at u = 0 and saturate beyond full spool travel
- A through-rod cylinder at half spool against 2 kN settles to the analytic speed Cd·a·√(2Δp_edge/ρ)/A with Δp_edge = (p_S − p_T − F/A)/2 (0.06293 m/s, within 10⁻⁴ relative), p_A − p_B = F/A and equal edge drops
- With the valve closed the trapped oil rings at 2π·√(m/k), k = β(A_A²/V_A + A_B²/V_B) (10.61 ms, within 0.2 %), and a 1 kN load deflects it by −F/k within 1 %
- End stops hold the piston at the stroke limit with zero velocity while chamber A rises to supply and B drains to tank; an overrunning 40 kN load starves chamber A, which is clamped at vapour pressure and flagged

Two-phase cavitation, temperature-dependent bulk modulus and entrained air, seal friction (Stribeck), proportional-valve dynamics and pressure-relief valves remain open.

## Global 2D truss FEM (issue #5)

`tests/fem_truss.flow` assembles pin-jointed meshes from `herbie.truss` elements:

- Single bar: tip `u = FL/AE = 10^{-4}` m, axial force 1000 N, support reaction −1000 N, free residual ≤ 1e-8
- Two equal bars in series: mid/tip displacements 0.2 mm / 0.4 mm
- Symmetric V-truss under vertical load: `uy = −F/(EA√2)`, `ux=0`; dense GE vs CSR CG agree to 1e-10; each support carries 500 N
- Degenerate self-loop elements rejected

Beams, plates, solids, plasticity and mesh-convergence suites remain open under [#5](https://github.com/flooooooooooow/herbie/issues/5).

## BLDC six-step commutation (issue #12)

`tests/bldc_six_step.flow` checks `herbie.bldc`:

- Trapezoidal back-EMF shape (0 at 0°, 0.5 at 15°, flat 1 from 30° to 150°, −1 from 210° to 330°)
- Hall codes sweep 5, 4, 6, 2, 3, 1 as a Gray sequence with 000 and 111 rejected, and the conducting pair sits on opposite EMF flat tops throughout every sector
- Locked rotor at 50 % of 48 V: i = d·Vdc/(2R) = 120 A and T = 2·ke·i = 12 N·m
- No-load speed d·Vdc/(2ke) = 240 rad/s with forward sector order; a loaded, damped run matches the steady torque-speed line within 10⁻⁵ and the steady power balance d·Vdc·i = 2R·i² + T·ω; negative duty spins to −240 rad/s through the sectors in reverse

Commutation is ideal: the commutation current transient, freewheeling-diode conduction of the floating phase, the resulting torque ripple, sensorless back-EMF zero-crossing detection and switched (rather than PWM-averaged) phase voltages remain open.

## Seeded Monte Carlo and process indices (issue #6)

`tests/montecarlo_stack.flow` advances manufacturing tolerance acceptance with:

- Independent Gaussian MC clearance mean/σ matching analytic RSS (√1.3×10⁻⁹ m²) and empirical 2.5%/97.5% percentiles near ±1.96σ
- Correlated MC σ matching `stackEvaluate` for perfect positive correlation (10 μm)
- Uniform ±half-width samples staying inside the worst-case interval and replaying under a fixed seed
- Analytic Pp/Ppk for mean=10, σ=1, [7,13] and shifted mean=11
- X̄ chart 3σ limits for n=4 subgroups: UCL/LCL = 10 ± 1.5

This is **not** a GD&T datum solver, gauge R&R ANOVA package or certified SPC system. See [issue #6](https://github.com/flooooooooooow/herbie/issues/6).

## Inverter conduction and switching losses (issue #12)

`tests/inverter_losses.flow` checks the leg loss model in `herbie.losses` (one switch and the opposite diode; a three-phase bridge loses six times as much):

- Energy maps: exact at nodes, linear between them, symmetric in current sign, last segment extended, (Vdc/Vref)^kv voltage scaling (2^1.3 at twice the reference), and invalid maps rejected
- Conduction: the fundamental-period quadrature matches the closed-form sinusoidal-PWM losses P_T = V0·Ipk·(1/(2π) + m·cos φ/8) + r·Ipk²·(1/8 + m·cos φ/(3π)) and P_D with the signs flipped, within 1e-8 relative at 9 operating points (m 0 to 1, φ 0 to 2.5 rad)
- Switching: a linear map E = k·i gives f·k·Ipk/π for every modulation index, phase and modulation scheme within 1e-8; a quadratic map tabulated every 1 A stays within its interpolation bound of f·b·Ipk²/4; a lower DC link scales by (V/Vref)^kv
- Switched reference: 50 Hz, 10 kHz centre-aligned SVPWM with 200 sub-steps per carrier period, counting conducting sub-steps and every gate edge. Conduction, turn-on, turn-off and recovery energies agree with the averaged model within 1 % at m = 0.6 and m = 1.1 (largest deviation 0.6 %, diode conduction at m = 1.1)

Temperature-dependent loss maps, dead time in the loss average, carrier-ripple current and a device thermal network remain open.

## Modified nodal analysis validation (DC source stamping)

`tests/mna_voltage_sources.flow` independently verifies a 12 V source with two 1 kΩ resistors in series. Node voltage is 6 V at the divider, and the oriented voltage-source current is -6 mA. Two resistors dissipate 72 mW while the source delivers 72 mW (power equality tolerance 10⁻¹² W); the maximum KCL/KVL residual must stay below 10⁻¹² in the SI-form mixed rows. After a 1 mA current injection at the divider, its node rises to 6.5 V and the ideal source current becomes -5.5 mA. Invalid element stamps and floating networks are rejected. The solver is dense and cubic in unknown count, so it is not adequate for large sparse electrical networks, diode nonlinearities, AC admittance or index-1 transient DAE. Those remain in [issue #11](https://github.com/flooooooooooow/herbie/issues/11).

## Linear network transients

See [the transient contract and analytical gates](circuit-transients.md). `flow run tests/circuit_transient.flow` verifies fixed-step backward Euler using the shared Flow circuit backend. General DAE initialization, external SPICE comparison and real-time qualification remain open.

## Verification matrix (issue #9)

`herbie.verify` defines readiness labels and refuses to treat unit-test success as `safety_assessed`. Scenario files under `tests/scenarios/` are format-version-1 CSV with `#` metadata (id, model, compiler pin, SI provenance). `verifyParseCsvTable` loads numeric rows; `verifyErrorBudget` reports max absolute/relative and RMS errors against per-sample tolerances; `verifyObservedOrder` exports measured convergence order from two step sizes.

`tests/verification_matrix.flow` gates:

- Decay RK4 samples at t=0/0.5/1 s against analytic `e^{-t}` via `decay_rk4.csv`
- Euler (~1) and RK4 (~4) observed orders on the same plant
- 12 V MNA divider unknowns against `mna_divider.csv`
- Undamped quarter-car energy invariant within the published 0.001 relative drift
- Rejection of malformed CSV and of test-assigned `safety_assessed`

This does **not** claim WCET, stack audits, real vehicle datasets or ISO 26262. See [verification issue #9](https://github.com/flooooooooooow/herbie/issues/9).

## Shared ODE platform (issue #3)

`herbie.ode` is an explicit fixed-step integrator surface with validated configuration, caller-owned buffers and no hot-path allocation. `tests/ode_platform.flow` checks:

- Rejected nonpositive `dt` and zero dimension
- Forward Euler and RK4 accuracy on `y'=-y` against `e^{-t}`
- Observed orders ≈1 (Euler) and ≈4 (RK4) under dt halving
- Undamped harmonic oscillator RK4 vs closed form and relative energy drift < 10⁻⁸ over 5 s
- Semi-implicit Euler bounded energy oscillation for the same plant
- Linear zero-crossing time for `cos(ωt)` within one millisecond of `π/(2ω)`
- Multirate 4:1 slow ticks and reproducible step traces

This does **not** deliver implicit stiff DAE, adaptive steppers, general function-pointer plants, WCET measurement or unit-typed state vectors inside the integrator. See [numerical platform issue #3](https://github.com/flooooooooooow/herbie/issues/3).

## Relief valve (issue #16)

`tests/relief_valve.flow` checks the direct-acting relief valve in `herbie.relief` (6 mm spool, 100 bar cracking, 50 kN/m spring, 20 g, 3 mm lift, oil at 850 kg/m³):

- Cracking pressure F0/A + pT, natural frequency √(k/m) and damping ratio; no flow below cracking; at 110 bar the lift A·(p − pc)/k and flow Cd·w·x·√(2p/ρ) from the closed form within 1e-12; full lift beyond pc + k·xmax/A
- The inverse pressure-for-flow reproduces the characteristic within 1e-10 from 0.6 to 360 L/min, below and above full lift
- Spool step to a held 110 bar: the RK4 lift matches the closed-form damped oscillator (ζ = 0.2) within 1e-9 of the equilibrium lift over 20 ms, and the first peak matches 1 + e^(−ζπ/√(1−ζ²))
- Stops: a seated spool below cracking does not move; far above full-lift pressure it rests at 3 mm; it returns to the seat when the pressure falls
- A 30 L/min pump charging 1 L of oil (β = 1.5 GPa) from 0 bar: the pressure ramp Qp·t/C is exact until the valve cracks at C·pc/Qp = 13.3 ms (within two steps), the pressure then settles at the static characteristic pressure for 30 L/min within 1e-6 (ζ = 0.7), and C·Δp = Qp·t − V_relieved holds within 1e-12 throughout

Flow forces, seat leakage, friction hysteresis, pilot-operated valves and chatter maps remain open under [#16](https://github.com/flooooooooooow/herbie/issues/16).

## AC phasor MNA validation

`tests/ac_phasor_mna.flow` solves linear R/C/L networks in the frequency domain. A 12 V resistive divider at 1 krad/s reproduces the DC voltages and −6 mA source current with zero imaginary parts (1e-10 V / 1e-12 A) and 36 mW average source/load power balance. Series RC (`R=1 kΩ`, `C=1 µF`, `ω=1000`) matches `|H|=1/√2` and `∠H=−π/4` within 1e-10. Series RL (`R=100 Ω`, `L=0.1 H`) matches `|I|=1/(100√2)` and `∠I=−π/4`. Series RLC at `ω₀=1/√(LC)` yields source current `−1/R` and capacitor voltage magnitude `|I|/(ωC)` with phase `−π/2`. A nodal R‖C driven by 1 mA gives `V=0.5−j0.5` V. Floating networks and invalid stamps are rejected. See [ac-phasor-mna.md](ac-phasor-mna.md). Switches, diodes and SPICE comparisons were completed under [#11](https://github.com/flooooooooooow/herbie/issues/11).

## Sparse DC MNA assembly validation

`tests/sparse_mna.flow` stamps the 12 V / 1 kΩ / 1 kΩ divider into COO (7 triplets → CSR nnz 6 after merge), and recovers 12 V / 6 V / −6 mA with residual ≤ 1e-12. After a 1 mA injection the sparse solution and expanded matrix match `herbie.mna` within 1e-12 / 1e-15. Capacity overflow and floating networks are rejected. See [sparse-mna.md](sparse-mna.md). Factorisation remains dense after CSR expansion.

`tests/sparse_bench.flow` builds a 40-node ladder, checks sparse≡dense within 1e-9, and prints CPU-tick timings for rebuild+solve. Recorded host sample and interpretation: [sparse-runtime.md](sparse-runtime.md). Not a WCET claim.

## Nonlinear diode and switch validation

`tests/nl_devices.flow` checks Shockley currents for a voltage-pinned diode (relative ≤ 1e-9), series 1 kΩ+diode against independent bisection (≤ 1e-9 V), forward decade slope at 10 µA/100 µA within 1e-6 V of `n Vt ln 10`, open/closed resistive-switch dividers, explicit threshold events, ±5 V DC half-wave rectifier KVL/Shockley, and `maxIter=1` non-convergence. See [nl-devices.md](nl-devices.md).

## Versioned netlist validation

`tests/netlist.flow` parses format-version-1 decks, stamps them into `herbie.mna` / `herbie.ac` / `herbie.nl`, and round-trips through `netlistExport`. The 12 V divider recovers 6 V / −6 mA; series RC at `ω=1000` matches `0.5−j0.5` V; a diode+switch deck satisfies Shockley+KVL within 1e-9 A; engineering suffixes and skipped `.model` cards are checked; unsupported format versions are rejected. See [netlist.md](netlist.md).

## ngspice cross-validation

`tests/ngspice_crossval.flow` compares Herbie MNA/AC/NL (and netlist stamps) against stored ngspice-42 prints for a DC divider (1e-12), series RC AC at `ω=1000` (1e-9 V), and a 5 V diode OP (1e-3 V, fixed-`nVt` vs `TEMP=27`). Provenance and decks: `tests/ngspice_refs/`. See [ngspice-crossval.md](ngspice-crossval.md).

`tests/ngspice_fixtures.flow` adds an unbalanced resistive bridge (1e-6 V), a four-diode bridge rectifier (5e-3 V), and series RLC transient points at 1/2/5 ms (2e-2 V) against stored ngspice-42 refs. See [ngspice-fixtures.md](ngspice-fixtures.md).

## Index-1 DAE MNA transient validation

`tests/dae_mna.flow` exercises `herbie.dae` companion models: RC/RL/RLC analytic steps (BE), LC oscillator energy under trapezoidal UIC, floating-network rejection, `maxSteps` enforcement, and RC points vs stored ngspice-42 `rc_tran` measurements (5e-4 V). See [dae-mna.md](dae-mna.md).

## Zero-Ron ideal switch validation

`tests/ideal_switch.flow` checks closed-switch series dividers (exact 6 V, 6 mA branch current, zero voltage drop), open-switch isolation, threshold events with re-solve, source/load power balance, and floating-network rejection. See [ideal-switch.md](ideal-switch.md).

## Temperature-dependent device drops (issue #12)

`tests/device_temp.flow` checks `herbie.devices`. The drop is V(T, i) = V0(T) + r(T)·|i| with V0(T) = V0 + αV·(T − Tref) and r(T) = r0·(1 + αR·(T − Tref)). The junction RC is Cth·dTj/dt = P − (Tj − Tamb)/Rth, integrated exactly for constant power and for conduction at constant current (P affine in Tj). Coefficients are binary-exact so the self-heating numbers are exact rationals (V0 = 1 V, r0 = 1/128 Ω, αV = −1/512 V/K, αR = 1/128 1/K, Rth = 2 K/W, Cth = 1/2 J/K):

- At Tref, 64 A: drop 1.5 V and 96 W, both current signs. At Tref + 64 K: V0 = 0.875 V, r = 1.5/128 Ω, drop 1.625 V, 104 W. dP/dT = 0.125 W/K, independent of T and of the current sign. r(T) is zero at 172 K and rejected below that
- Constant-power RC (τ = 1 s): passive cooling and 50 W heating match Tamb + (T0 − Teq)·e^(−t/τ) within 1e-12 at t = τ and t = 2τ. The energy identity C·ΔT = ∫(P − (T − Tamb)/R) dt holds. One step of 2 s equals two steps of 1 s
- Self-heating at 64 A: Pref = 96 W, β = 0.125 W/K, Teq = 300 + 96·2/(1 − 0.125·2) = 556 K exactly, and P(Teq) = 128 W = (Teq − Tamb)/Rth. The transient from ambient matches Teq + (Tamb − Teq)·e^(−g t) with g = 0.75 s⁻¹. Thermal runaway is rejected at Rth ≥ 1/β = 8 K/W. A diode-like drop with αR = 0 and αV < 0 has Teq below the constant-power value Tamb + Pref·Rth, and still satisfies the power balance

Temperature-dependent switching energies, a two-node thermal network and coupling into the dead-time and loss-map models remain open under [#12](https://github.com/flooooooooooow/herbie/issues/12).
