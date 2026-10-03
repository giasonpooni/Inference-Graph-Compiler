# Notations State Inference Engine

**Estimate state from declared observations and models, retaining covariance, innovations and diagnostic limits.**

[Run](#install-and-run) · [Implemented scope](#implemented-scope) · [Research profile](#research-profile) · [Numerics](docs/NUMERICS.md)

## Organization

**Notation Systems Inc** is the parent organization: a scientific computing and systems engineering company developing computational instruments, software and interactive environments for understanding and building physical and virtual systems.

The company's development direction connects measurement, state estimation and sensor fusion, scientific modelling, simulation and execution, from materials and machines to interactive worlds.

| Division | Focus |
| --- | --- |
| **Notations Gaming** | Games, graphics, world building, interactive environments and gameplay simulation. |
| **Notations Manufacturing** | Design, machinery integration, process development, fabrication and production systems. |
| **Notations Laboratories** | Research and experimental validation in scientific computing, measurement, physics and chemistry modelling, materials and simulation. |

**Repository role:** Geometric State Inference contributes bounded linear Gaussian estimation and a scalar heading example to **Notations Laboratories**. It supports the company's wider state estimation and sensor fusion direction through candidate estimates with explicit covariance and diagnostics; physical applications require calibrated observations, repeatable validation and documented operating envelopes.

## Instrument role

**Notation Systems — Frontier Tooling and Instrumentation for Digital Futures.** We develop computational instruments and operational tooling connecting scientific methods, specialized computation and human expertise.

GSIE owns candidate state estimation and model-conditional uncertainty. [Notations Systems Terminal](https://github.com/atomtrapping/Notations-Systems-Terminal) composes supported investigations without absorbing this estimator. Calibration, reconciliation, diagnostics, verification and evidence admission remain separate responsibilities. Notations Gaming develops interactive worlds, simulation technology and digital IP with its own state and review. [Current organization](#organization).

The current repository is `Notations-State-Inference-Engine`. Historical Geometric State Inference Engine / GSIE and State-Inferential-Cortex names remain compatibility context. NET / `net` / `ciw`, existing packages, model/exchange contracts and source pins are unchanged.

## Estimation workflow

```mermaid
flowchart TD
    Prior["Prior state and covariance"] --> Predict["Predict"]
    Dynamics["Declared F and Q"] --> Predict
    Predict --> Predicted["Predicted state and covariance"]
    Predicted --> Update["Measurement update"]
    Observation["Observation and full R"] --> Update
    Model["Declared H and geometry"] --> Update
    Update --> Posterior["Posterior candidate"]
    Update --> Diagnostics["Innovation, residual and NIS"]
    Posterior -. "separate role" .-> Reconcile["Constraint reconciliation"]
```

Solid arrows show the local calculation; the dotted arrow names an external responsibility, not an executable CBSR handoff. Innovation compares an observation with the predicted state; the residual uses the posterior. Covariance and NIS are not physical-validity certificates.

## Implemented scope

| Capability | Status |
| --- | --- |
| Typed observations, priors and models | Strict real numeric types, exact declared covariance symmetry, time/frame/unit checks; at most 64 components |
| Linear Gaussian estimation | NumPy Kalman prediction/update; linear solve and guarded Joseph covariance; exact binary64-rational fallback for cancellation-prone covariance |
| Manifold example | Scalar SO(2) heading, wrapped innovation and local tangent covariance in radians squared |
| Diagnostics | Innovation, innovation covariance, posterior measurement residual and normalized innovation squared |
| Examples | Synthetic scalar trajectory and angle-boundary example; numerical reference tests |
| Exchange | Source-bound observation import, complete local numerical replay configuration and export through the pinned SET validator; read-only CIW inspection |
| Identity | Predecessor/transition records, occurrence-independent numerical digest, separate exchange artifact and execution reference |
| EKF/UKF, particle filters, factor graphs, SE(3), GNSS/IMU fusion | Not implemented |

The SO(2) example assumes a concentrated angle distribution and local Gaussian approximation. It is not an arbitrary-manifold estimator. No general constraint satisfaction, observability, stability, calibration traceability or real-time guarantee is claimed.

## Install and run

Use Python 3.11 or later from the repository root:

```sh
python -m pip install -e '.[dev]'
python examples/replay.py
python -m pytest -q
```

The examples are synthetic. See [numerical assumptions and refusal behavior](docs/NUMERICS.md) and [optional exchange setup](docs/EXCHANGE.md).

## Stack role

| Component | Boundary |
| --- | --- |
| Data Intake / PPDA | Retains source evidence; GSIE imports the shared observation format |
| GSIE | Estimates state and model-conditional uncertainty |
| [State Recompiler](https://github.com/atomtrapping/Notations-State-Recompiler) | Separate reconciliation against declared constraints; no executable handoff here |
| Estimator Bench / SET | Separate evaluation and pinned interchange checks |
| [State Ledger](https://github.com/atomtrapping/Notations-State-Ledger) | Governed evidence admission and history |
| [Compute Runtime](https://github.com/atomtrapping/Notations-Compute-Runtime) / NET | Execution orchestration and inspection; current connection is read-only exchange inspection |
| Geometry providers | Explicit future coordinate/geometry adapters, not automatic integration |
| [Globe](https://github.com/atomtrapping/Notations-Real-Time-Globe) | Read-only projection; no direct renderer adapter here |

GSIE does not preserve raw evidence, authorize calibration, issue stability certificates/warrants, commit canonical state or operate actuators. Evidence, specification, execution, result and verification identities remain separate.

## Research profile

**Question:** what estimation and uncertainty claims remain valid when models, observations and representations change? Linear and wrapped-angle specimens make that question testable before adding more estimator families.

Evaluate reference error, covariance behavior, missing or incompatible observations, numerical refusals and held-out model mismatch. Compare numerical agreement before measuring performance. A second binding to the same implementation is not independent validation, and a small posterior covariance is not evidence that the physical model is correct.

[Historical research protocol](https://github.com/atomtrapping/Notations-Systems-Terminal/blob/b41b84922d4963a9206202029afd1e78b9451f9c/RESEARCH_PROGRAMME.md). Python, Julia, Rust, C++ and CUDA can support separately qualified providers; this profile adds none and claims no minimum representation, quantum estimator or new test run.

## Documentation

- [Architecture and authority](docs/ARCHITECTURE.md)
- [Numerical contract and API](docs/NUMERICS.md)
- [Exchange and inspection](docs/EXCHANGE.md)
- [Naming and compatibility](docs/NAMING.md)

## License

Current source, documentation and synthetic examples are **MPL-2.0**, unless a file says otherwise. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md). Historical revisions retain their notices. This documentation changes no code, tests, dependencies, licence, permissions or release status.
