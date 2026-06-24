# 🗺️ Undergraduate Materials Science Study Roadmap

## Suggested semester map

| Semester | Core focus | Support |
|---|---|---|
| Sem 1 | Intro to Materials Science, Chemistry | Math, Physics |
| Sem 2 | Crystallography & Structure | Thermodynamics |
| Sem 3 | Phase Transformations, Mechanical Behavior | Solid State Physics |
| Sem 4 | Characterization Techniques (XRD/SEM) | Lab work |
| Sem 5 | Polymers & Composites, Thin Films | Electronics |
| Sem 6 | Nanoscience, Battery/Energy, Computational | Python |

## Dependency flow

```mermaid
flowchart LR
  Intro[Intro MSE] --> Struct[Crystallography]
  Struct --> Phase[Phase Transformations]
  Phase --> Char[Characterization]
  Struct --> Char
  Char --> Thin[Thin Films]
  Char --> Poly[Polymers & Composites]
  Phase --> Battery[Battery / Energy]
  Nano[Nanoscience] --> Battery
  Comp[Computational] -.supports.-> Battery
```

## Tips
- Tie every concept to a **characterization technique** (how do we measure it?).
- Build **Python** skills early for computational materials — see [tools](tools/software-and-simulation.md).
