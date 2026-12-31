# k0s Ops Lab

Status: **PLANNED / WORK IN PROGRESS**

## Planned Objective

This repository is intended to track and document a planned k0s operations lab focused on learning, testing, and documenting Kubernetes operational practices in a small, self-managed environment.

## Planned Scope

The planned lab is expected to cover operational topics around k0s and Kubernetes, including:

- cluster bootstrap and lifecycle workflows;
- node management and day-2 operations;
- workload deployment and service exposure patterns;
- upgrades, recovery drills, and basic troubleshooting;
- observability, maintenance, and operational documentation.

## Current Repository Status

This repository is documentation-only at this stage.

- There is currently **no implementation** in this repository.
- There is currently **no runtime evidence** for the planned lab.
- There is currently **no CI validation** for the planned work.
- There is currently **no production claim** associated with this repository.

## Future Roadmap

Each stage builds on the reviewed output of the previous stage. Planning can begin without a running cluster.

| Stage | Acceptance criteria | Evidence to retain |
| --- | --- | --- |
| 1. Scope | Map each planned topic to a goal. List constraints, exclusions and the documentation structure. | Reviewed scope document |
| 2. Topology | Describe node roles, connections and operating assumptions. Flag decisions still open. | Topology diagram and decision log |
| 3. Operations | For provisioning and cluster changes, specify prerequisites, expected outcomes, verification and recovery steps. | Reviewed workflow descriptions |
| 4. Runbooks | Cover upgrades, recovery and troubleshooting. Define success signals, failure signals and recovery steps for each scenario. | Reviewed runbook outlines |
| 5. Implementation | Resolve relevant design decisions first. Link each artifact to a scenario and a recorded test that meets its acceptance criteria. | Test records with environment, versions, expected and actual results |

Topology, sizing, operating system, provisioning, networking, exposure, storage, observability and version policy remain open.

Redact sensitive data from all evidence. Document review covers stages 1–4. Claims about lab behavior require separate runtime evidence.
