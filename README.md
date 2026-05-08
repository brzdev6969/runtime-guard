# runtime-guard

A foundational layer for managing system runtime, authentication protocols, and data persistence.

`runtime-guard` provides a unified and secure framework designed to govern system operations by implementing robust rules enforcement, secure authentication protocols, and persistent data handling. It acts as the critical intermediate layer for ensuring system integrity and predictable behavior during runtime.

## Features

*   **Runtime Management:** Core capabilities for managing system state and enforcing runtime policies.
*   **Authentication Protocols:** Integrated mechanisms for handling and testing various authentication flows, including GraphQL-based authorization.
*   **Data Persistence:** Reliable data management through custom persistence maps and in-memory file system implementations.
*   **Configuration Driven:** Operates based on centralized configuration manifests, allowing dynamic rule changes and environment setup.
*   **System Integrity:** Provides utilities for version checking, baseline differences, and structured error handling.

## Setup

### Prerequisites

Ensure you have Go installed (as this project utilizes Go specific structuring).

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/brzdev6969/runtime-guard.git
    cd runtime-guard
    ```

2.  **Environment Configuration:**
    The system relies on configuration files defined in the root directory to operate. Ensure the following TOML files are configured according to your system's requirements:
    *   `module_config.toml`
    *   `zero_native.toml`
    *   `rules_manifest.toml`
    *   `supabase_config.toml`

## Usage

The core functionality resides in the `src` directory, which contains the foundational systems built on system principles and utility layers.

### Core Modules

*   **`src/core/bootstrap.go`**: Initializes the runtime environment and sets up core persistence mechanisms.
*   **`src/core/persistent_map.go`**: Manages key-value data, underpinning data persistence strategies.
*   **`src/core/in_memory_fs.go`**: Implements the in-memory file system layer for managing runtime context.
*   **`src/core/unix.go`**: Provides platform-specific interactions and low-level system access controls.
*   **`src/core/version_checker.go`**: Utility to verify and manage version states within the system.

### Utilities

Utility modules manage configuration ingestion, logging, error reporting, and command prompting:

*   **`src/utils/error_utils.go`**: Centralized framework for standardized error handling.
*   **`src/utils/log_handler.go`**: Implements structured logging for runtime events.
*   **`src/utils/env_cmd.go`**: Handles invocation of system commands within the runtime context.

The testing suite (`tests/`) verifies the correctness and security of the authentication and runtime protocols implemented throughout the layer.