# System Weaver

A comprehensive runtime system for managing entity logic, operational flow, and execution coordination across networked components.

System Weaver serves as the foundational layer for orchestrating complex, multi-component processes. It provides the necessary structures for defining entity behavior, coordinating state synchronization across network nodes, executing queued operations, and handling dynamic resource scheduling.

## Features

System Weaver provides a modular and highly coordinated framework, integrating several critical sub-systems:

### Core Entity Management
*   **Entity Logic Engine:** Core mechanism (`src/core/entity_logic.rs`) for defining and processing entity behaviors and state transitions.
*   **Workflow Coordination:** Systems capable of managing complex operational flows and supervising execution order (`src/core/mcp_supervisor.rs`, `src/core/wait_executor.rs`).
*   **State and Data Handling:** Robust storage and retrieval mechanisms, including key-value caching (`src/core/kv_cache.rs`), auditing logs (`src/core/audit_log.rs`), and relational database handling (`src/db/node_db_pg_handler.rs`).

### Network and Transport Layer
*   **Remote Communication:** Built-in transport mechanisms (`src/network/rlpx_transport.rs`) for reliable, cross-component communication.
*   **Cluster Coordination:** Utilities for distributed management, including cluster IP allocation (`src/network/cluster_ip_allocator.rs`).

### Execution and Processing
*   **Code Generation:** Ability to generate execution flow based on entity requirements (`src/code_generator.rs`).
*   **Metric and Penalties:** Tracking and management of operational metrics and state-dependent load penalties (`src/core/metric_value.rs`, `src/core/moe_load_penalty.rs`).
*   **Data Interception:** Functionality to intercept and manage state updates received from remote states (`src/fetch_intercept_state.rs`).

## Installation

System Weaver is built using Rust.

### Prerequisites
*   Rust toolchain (59 or later recommended)

### Setup
1. Clone the repository:
```bash
git clone https://github.com/jshu2918/system-weaver.git
cd system-weaver
```

2. Configure dependencies, typically within `Cargo.toml`.

3. Build the project:
```bash
cargo build
```

## Usage

The system is designed to be driven via configurable manifests and input arguments:

*   **Manifests:** Configuration is managed through manifest files (`rules_manifest.toml`, `config.toml`), defining initial rules, operational parameters, and runtime configurations.
*   **Execution:** The runtime begins by parsing configurations, loading entity logic, setting up network transport, and initiating guided execution flows based on the defined rules and execution waits.

Use utility modules (found in `src/utils/`) for handling command-line arguments and shell interactions to manage and observe the live system.