# Basic Hospital Simulation

An AnyLogic discrete-event simulation model of hospital operations, featuring patient flow management and resource allocation.

## Requirements

- AnyLogic 8.9.4 or later
- Process Modeling Library (included with AnyLogic)

## Project Structure

```
BasicHospitalSimulation/
├── BasicHospitalSimulation.alpx   # Main project file
├── _alp/
│   ├── Agents/
│   │   ├── Main/          # Primary simulation logic
│   │   ├── Doctor/        # Doctor agent type
│   │   ├── Patient/       # Patient agent type
│   │   ├── Room/          # Room agent type
│   │   └── Scope/         # Scope agent type
│   ├── Experiments.xml    # Simulation experiment configurations
│   └── ModelResources.xml # 3D model references
└── 3d/                    # 3D visualization assets
    ├── doctor.dae
    ├── person.dae
    ├── bed.dae
    ├── ecg.dae
    ├── gurney.dae
    └── ...
```

## Model Overview

The simulation models patient flow through a hospital with:

- **Doctor Resource Pool**: 6 doctors available as resources
- **Patient Agents**: Move through the hospital system
- **Rooms**: Treatment locations within the facility

### Simulation Parameters

- Time unit: Seconds
- Space: Continuous (500x500 meters)
- Default run duration: 100 seconds

## Running the Simulation

1. Open `BasicHospitalSimulation.alpx` in AnyLogic
2. Run the "Simulation" experiment
3. Use real-time or virtual time execution modes

## 3D Visualization

The model includes COLLADA (.dae) 3D assets for:

- Medical staff (doctors, office workers)
- Patients (person, woman, boy, girl)
- Equipment (beds, ECG machines, gurneys, trolleys)
- Facilities (vending machines)
