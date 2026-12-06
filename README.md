# CADtoSIM
 
**Drive your car while it's still in CAD.**
 
CADtoSIM is a pipeline that turns a SolidWorks assembly of a race car into a vehicle model you can drive in a simulator (Assetto Corsa) or run your autonomous stack against (Formula Student Driverless simulators). It is built with Formula Student teams in mind.
 
> 🚧 **Status: early development.** The architecture is defined; the first extractor (suspension hardpoints and mass properties to Assetto Corsa) is in progress. See the [roadmap](#roadmap).
 
---
 
## Why
 
In Formula Student, the car is usually finished late, and drivers get little seat time before competition. Teams that do have a simulator model of their car often rebuild it by hand every year.
 
CADtoSIM automates the step from CAD to simulator so that:
 
- **Drivers train months before the car exists**: autocross and endurance layouts, braking points, lines.
- **Design choices become tangible**: change the wheelbase, CG height or suspension geometry, regenerate, and feel the difference in a design review.
- **Driverless controllers use the real car's parameters**: mass, yaw inertia, axle distances, generated straight from CAD instead of estimated by hand.
- **Each new car takes a rerun of the pipeline**, not a rebuild by hand.
 
## What it is, and what it isn't
 
CADtoSIM is a **driver-in-the-loop and software-in-the-loop tool**. It is **not** an engineering validation tool like Adams Car, IPG CarMaker or VI-grade.
 
The most reliable use is **comparing design variants**: with the same tyre model, "variant B understeers less than variant A" is meaningful even if the absolute balance is off. The absolute behaviour depends heavily on data CAD doesn't contain (see [Limitations](#limitations)).
 
## How it works
 
```
SolidWorks assembly
  └── extraction (SolidWorks API, Python)
        └── neutral vehicle model (YAML)  ◄── user config: tyres, engine, aero, dampers
              ├── Assetto Corsa exporter    → human driver
              ├── FSDS / Gazebo exporter    → driverless stack
              └── controller parameters     → MPC / bicycle model
```
 
The core of the project is the **neutral vehicle model**. Simulators are just output formats, so new targets can be added without touching the extraction.
 
### What comes from CAD
 
| Data | Source |
|---|---|
| Suspension hardpoints (double wishbone, pushrod/pullrod) | Named reference points in the assembly |
| Mass, centre of gravity, inertia tensor | SolidWorks mass properties |
| Wheelbase, track widths, ride height | Derived from hardpoints and wheel centres |
| Visual mesh | Exported from the assembly |
 
### What you provide
 
| Data | Typical source |
|---|---|
| Tyre model | TTC data (FSAE Tire Test Consortium), fitted |
| Engine / motor torque curve | Dyno or manufacturer data |
| Aero coefficients (Cl, Cd, balance) | CFD |
| Spring rates, damper curves, anti-roll bars | Suspension design sheet |
 
## Hardpoint naming convention
 
CADtoSIM reads reference points named with a fixed convention in the top-level assembly:
 
```
<corner>_<member>_<point>
 
corner : FL | FR | RL | RR
member : UPPER | LOWER | TIE | PUSH
point  : FRONT | REAR | OUTER | INNER
```
 
Examples: `FL_UPPER_FRONT`, `FL_UPPER_REAR`, `FL_UPPER_OUTER`, `RR_TIE_INNER`.
 
## Roadmap
 
- [ ] **v0.1: Assetto Corsa minimum viable model**
  - [ ] Read named hardpoints and mass properties through the SolidWorks API
  - [ ] Define the neutral vehicle model schema
  - [ ] Generate `suspensions.ini` and `car.ini`; everything else from a base car
- [ ] **v0.2: Full Assetto Corsa car**
  - [ ] Config file for tyres, engine, aero, dampers
  - [ ] Visual mesh export
- [ ] **v0.3: Driverless**
  - [ ] Export controller parameters (bicycle model / MPC)
  - [ ] FSDS or Gazebo (EUFS Sim) vehicle exporter
- [ ] **v0.4: Correlation**
  - [ ] Compare simulator telemetry with real car data using [SimTelemetryPro](https://github.com/leandrebtck/SimTelemetryPro)
 
## Limitations
 
- **Tyres dominate handling, and they are not in CAD.** A rough tyre model can make a good car feel bad. Use relative comparisons until the tyre model is fitted to real data.
- Compliance (bushings, chassis flex) is not modelled.
- Assetto Corsa is a game engine: good for feel and driver training, not for predicting lap times to the tenth.
 
## Related projects
 
- [IMT-Driverless-Stack](https://github.com/leandrebtck/IMT-Driverless-Stack): Formula Student Driverless software stack
- [SimTelemetryPro](https://github.com/leandrebtck/SimTelemetryPro): telemetry acquisition and lap analysis
 
## Contributing
 
Formula Student teams are very welcome. If you have a car you'd like to run through the pipeline, or a simulator you'd like as an export target, open an issue.
 
## License
 
MIT
 
