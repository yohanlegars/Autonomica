<p align="center">
  <img src="assets/logo.svg" width="140" alt="Autonomica">
</p>

<h1 align="center">Autonomica</h1>

<p align="center">
  An open-source workbench for autonomy engineering.
</p>

## Motivation

Developing autonomous vehicles for harsh and unstructured environments, such as maritime and subsea operations, mining, underground exploration, forestry and planetary exploration, presents particular challenges for autonomy engineers.

In these environments, annotated datasets are often scarce, environmental conditions are difficult to characterize, and existing algorithms may not generalize well. Developing reliable autonomy solutions frequently requires a combination of mathematical reasoning, scientific research and empirical investigation.

For a **3D perception engineer**, this may involve:

- Understanding sensor measurement characteristics and physical limitations.
- Distinguishing relevant objects from environmental clutter and noise.
- Identifying discriminative geometric, spatial and statistical features.
- Developing detection, segmentation and tracking algorithms.
- Modeling measurement uncertainty and evaluating algorithms with limited ground truth.

For a **motion planning engineer**, this may involve:

- Modeling vehicle dynamics and kinematic constraints.
- Representing complex, uncertain and dynamic environments.
- Formulating mathematical optimization problems.
- Developing feasible trajectories under operational constraints.
- Investigating algorithmic behavior through simulation and field experiments.

## The engineering workflow

Autonomy engineers rely on a rich ecosystem of specialized software tools throughout this process.

| Tool | Purpose |
| --- | --- |
| IDE | Software development and debugging |
| Foxglove | Robotics data visualization and spatial analysis |
| PlotJuggler | Time-series analysis and signal visualization |
| Python / Jupyter | Scientific computing and algorithm prototyping |
| ROS bags / MCAP | Recorded sensor and system measurements |
| Draw.io | System architecture and algorithm diagrams |
| Simulators | Scenario-based experimentation and validation |
| Mission Control | Mission execution and vehicle monitoring |        
| Research papers | Scientific literature and algorithmic foundations |
| Digital whiteboards | Mathematical reasoning and geometric exploration |

Each of these tools serves a specific purpose. However, the engineering context surrounding their use is often distributed across repositories, notebooks, diagrams, recordings, simulation configurations, documents and conversations.

Connecting a mathematical derivation to an algorithm implementation, a particular software revision, a recorded observation and its experimental results can require considerable manual effort.

Preserving the reasoning and knowledge acquired throughout an investigation can be equally challenging.

### Engineering context management

With the growing adoption of agent-assisted development, project instruction files, structured documentation and knowledge repositories are becoming part of the engineering workflow.

In the context of autonomous vehicles, useful project knowledge may include:

- Sensor specifications, measurement characteristics and calibration.
- Coordinate frames, transformations and timing conventions.
- Vehicle dynamics and operational constraints.
- Environmental conditions and assumptions.
- Mathematical models and algorithmic assumptions.
- Previous investigations, experimental results and engineering decisions.

This information is often scattered across source code repositories, scientific notebooks, research papers, diagrams, recorded datasets, simulation configurations and conversations.

Keeping this knowledge organized, up to date and accessible to both engineers and AI agents can be challenging, particularly as a project evolves.

One of the motivations behind Autonomica is to explore practical ways of organizing this context alongside existing engineering tools and workflows.

## About Autonomica

Autonomica is an open-source, local-first project exploring how these scientific and software engineering workflows can be connected within a unified workbench for autonomy engineering.

Rather than replacing existing robotics tools, Autonomica aims to integrate them around a shared engineering context.

The intended capabilities include:

- **Engineering context:** Organize knowledge about vehicle architecture, sensors, calibration, coordinate frames, dynamics and operational constraints.
- **Scientific canvas:** Explore mathematical models, sketch geometric representations, derive equations and annotate observations using a desktop or tablet.
- **Research workspace:** Organize scientific literature, hypotheses, assumptions and engineering investigations.
- **Scientific laboratory:** Execute Python experiments, analyze measurements, visualize results and compare algorithmic approaches.
- **Recording management:** Organize ROS bags and MCAP recordings, annotate observations and reference relevant time intervals.
- **Tool orchestration:** Launch existing development, visualization, scientific and simulation tools within the appropriate engineering context.
- **Centralized playback:** Coordinate recording playback and temporal context across compatible robotics visualization tools.
- **Scenario management:** Organize operational scenarios, launch simulations and preserve experimental results.
- **Git integration:** Associate investigations and experiments with specific software branches, commits and configurations.
- **AI-assisted research:** Support mathematical reasoning, literature exploration, hypothesis evaluation and experimental design.

## Philosophy

Autonomica is guided by a few principles:

- Understand the physical system and its operating environment.
- Encourage scientific curiosity and first-principles reasoning.
- Connect theoretical reasoning with experimental evidence.
- Preserve engineering knowledge alongside source code.
- Make experiments and engineering decisions reproducible.
- Integrate existing tools rather than replace them.
- Use AI as a research collaborator while keeping the engineer in control.
- Keep engineering data and knowledge local, accessible and portable.

The ambition is not only to improve the autonomy development workflow, but also to create an environment that encourages engineers to continuously deepen their understanding of the systems they develop.

From there, autonomy engineers would be able to access their production repositories, engineering context, research, scientific investigations, recorded datasets, simulation scenarios and preferred development tools.

## Project status

Autonomica is currently in the early stages of design and development.
