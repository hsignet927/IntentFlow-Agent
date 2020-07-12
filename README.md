# IntentFlow-Agent

A robust framework designed for managing complex agent interactions, ensuring strict schema validation, seamless API integrations, and real-time data synchronization in an agent-driven workflow.

IntentFlow-Agent provides the necessary infrastructure to build sophisticated agents that can perform multi-step tasks, interact with external services, and manage application state effectively.

## ✨ Features

*   **Complex Agent Interaction Management:** Structures the workflow for complex agent calls, ensuring logical progression and outcome tracking.
*   **Schema Validation:** Enforces strict schema validation across all data inputs and API interactions, ensuring data integrity.
*   **API Integration Layer:** Provides specialized modules for various external API integrations, including connectivity for tools (e.g., Gemini actions) and data synchronization (e.g., Neon Sync).
*   **Real-Time Data Sync:** Facilitates real-time flow and synchronization of data, connected through dedicated network and channel data handlers.
*   **Reference Resolution:** Implements logic for resolving references and managing context flow within the agent pipeline.
*   **File and Document Management:** Handles strategies for uploading, managing, and structuring relevant documents and files within the agent execution.
*   **Custom API Handling:** Dedicated functions for interacting with custom field APIs.

## 🚀 Getting Started

### Prerequisites

*   Node.js environment (for TypeScript execution).
*   npm or yarn.

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/hsignet927/IntentFlow-Agent.git
    cd IntentFlow-Agent
    ```

2.  Install dependencies:
    ```bash
    npm install
    ```

### Setup

The framework is designed for usage by developers integrating specific agent logic, schema definitions, and external service connectors. Ensure all necessary environment variables are configured to define API keys (e.g., Gemini, Supabase) and network endpoints.

Setup instructions specific to environments (such as configuring network providers like Discord or connecting to backend services) are defined within the dedicated module files.

## 🛠 Architecture Overview

The agent framework is designed around several core modules coordinating interaction, validation, and integration:

*   **`src/core/`**: Contains the backbone for agent logic, including tool inference (`tool_inference.ts`), prompt verification (`prompt_verification.ts`), command intent resolution (`command_intent.ts`), validation routines (`validate_schema.ts`), and pipeline referencing (`pipeline_reference.ts`).
*   **`src/network/`**: Handles external communication, integrating services via structured HTTP clients (`http_client_service.ts`), Discord interactions (`discord_provider.ts`), real-time synchronization mechanisms (`neon_sync.ts`), and data fetching (`channel_data_fetcher.ts`).
*   **`src/api/`**: Manages specific integration endpoints, such as connecting to services like Gemini (`connect_gemini_action.ts`) and handling custom field requests (`custom_field_api.ts`).
*   **`src/utils/`**: Provides shared utility functions for managing file operations (`file_upload.tsx`), path resolution, package dependency calculation, and general utility hooks.

## 🧪 Testing

Unit and integration tests are included to ensure the integrity of the agent flow, schema validation, and external API interactions:

*   **Schema Validation Testing:** Checks logic for schema adherence via `tests/test_msw.ts`.
*   **Network Integration Testing:** Tests services connected through network layers, including data providers (`tests/supabase_client_test.ts`) and hook aggregators (`src/network/hook_aggregator_test.ts`).
*   **Core Logic Verification:** Tests agent core functionalities such as prompt processing (`tests/promise_tests.ts`) and tool execution logic (`tests/vc_service_test.ts`).