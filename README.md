# DYC — Design Your CNC

A web-based parametric configurator that generates complete, production-ready CAD designs for CNC machines based on user-specified requirements.

## Vision

Think "furniture configurator, but for industrial machines." Users input their requirements (work envelope, cutting forces, materials, spindle power, accuracy class, budget) and the system algorithmically selects components, validates the design, and outputs a full CAD assembly with BOM.

## Problem

- Open-source CNC designs are optimized for desktop/hobby use or wood — not heavy industrial machining.
- Industrial CNC buyers either pay premium prices to established OEMs or rely on local fabricators with no engineering validation.
- No tool exists today that generates a complete, validated CNC machine design from parametric inputs.
- India's growing manufacturing sector (Make in India, PLI schemes) has thousands of SMEs who need affordable, custom CNC solutions.

## Approach

### Core Engine

1. **Requirements Input** — Users specify parameters:
   - Work envelope (X/Y/Z travel)
   - Workpiece material and max cutting forces
   - Spindle power and speed range
   - Accuracy class (ISO 230)
   - Machine type (initially VMC)
   - Budget constraints

2. **Component Selection** — Algorithms and lookup tables select real parts from a curated database:
   - Linear guides (Hiwin, THK, etc.)
   - Ballscrews and bearing blocks
   - Servo/stepper motors and drives
   - Spindle assemblies
   - Structural members (cast iron, welded steel, epoxy granite)
   - Enclosures, coolant systems, chip management
   - Electronics, controllers, sensors

3. **Design Generation** — Parametric CAD engine generates:
   - Full 3D assembly (STEP/IGES export)
   - Manufacturing drawings
   - Bill of Materials with supplier links and pricing
   - Basic structural analysis report (deflection, modal frequencies)

4. **Validation** — Engineering checks:
   - Static deflection under max cutting loads
   - Modal/vibration analysis (chatter avoidance)
   - Thermal growth estimation
   - Safety compliance checklist (ISO 23125)

### Technology Stack (Planned)

- **Frontend**: Web-based configurator with 3D preview (React + Three.js)
- **Backend**: Python (Django/FastAPI)
- **CAD Engine**: CadQuery / FreeCAD Python API / Onshape API
- **FEA**: CalculiX / cloud solvers for structural/thermal/dynamic analysis
- **Database**: PostgreSQL for parts catalog; structured specs + 3D models
- **AI Integration**: LLMs for requirement parsing, generative design assistance, optimization

## Roadmap

### Phase 1 — Foundation (Target: 6 months)
- [ ] Build component decision matrix (spreadsheet-first)
- [ ] Curate initial parts database (~200 core components)
- [ ] Parametric geometry engine for VMC frame + axes
- [ ] Basic web UI for parameter input
- [ ] STEP file export for a single VMC configuration

### Phase 2 — Validation & MVP (Target: 6-12 months)
- [ ] Integrate FEA for structural validation
- [ ] Expand parts database to 500+ components with supplier data
- [ ] 3D preview in browser
- [ ] BOM generation with pricing
- [ ] Build and test 1-2 physical prototypes from generated designs

### Phase 3 — Production & Expansion (Target: 12-24 months)
- [ ] Full engineering report generation
- [ ] Multiple VMC size classes
- [ ] User accounts, saved configurations
- [ ] Supplier/affiliate integration for part ordering
- [ ] Additional machine types (HMC, lathe, router, plasma)

### Phase 4 — Platform (Target: 24+ months)
- [ ] Hybrid machine configurations
- [ ] Community-contributed component libraries
- [ ] White-label offering for machine builders
- [ ] Certification assistance workflows

## Business Model

- **Freemium SaaS**: Free for basic/hobby configurations; paid tiers for industrial designs with full engineering reports
- **Pay-per-design**: One-time purchase for complete design packages
- **Affiliate commissions**: Revenue from integrated parts suppliers
- **Enterprise licensing**: White-label for CNC manufacturers and training institutes

## Key Risks & Mitigations

| Risk | Mitigation |
|------|-----------|
| Engineering knowledge gap | Build own VMC first; hire experienced machine tool designers |
| Liability for generated designs | Start with "reference design" disclaimers; add professional review tiers |
| Parts database maintenance | Partner with distributors for live data feeds |
| AI hallucination in design | Every output validated by deterministic engineering checks |
| Combinatorial explosion | Constrain to validated parameter ranges; expand gradually |

## Design Philosophy

1. **Build the knowledge before the software** — Every algorithm must be backed by validated engineering data, not assumptions.
2. **Start narrow, go deep** — One excellent VMC configurator beats a mediocre multi-machine platform.
3. **Physical validation is non-negotiable** — Generated designs must be built and tested before the configurator goes live.
4. **AI assists, engineers decide** — AI accelerates development but never replaces engineering validation.

## Getting Started

This project is in the ideation and planning phase. The immediate next step is building the component decision matrix — a comprehensive spreadsheet mapping every VMC component to the parameters that determine its selection and the dependencies between choices.

## License

TBD

## Contributing

TBD — We'll open contribution guidelines once the core architecture is established.
