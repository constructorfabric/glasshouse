# Glasshouse: High-Level Design

Glasshouse is a vendor-hosted environment for governed, AI-assisted secure and private software development. It can run with different infrastructure providers; Virtuozzo is the primary option. Companies can work on enabled vendor repositories without receiving Git credentials or gaining access to the full vendor source code. This document provides the overall target architecture; it describes the intended system, not an implementation specification.

## Target Architecture

![Glasshouse architecture: clients, ingress, shared control plane, per-company zones, and external integrations](img/glasshouse-architecture.drawio.svg)

The [editable architecture diagram](img/glasshouse-architecture.drawio.svg) is the detailed view of component placement and connections.
