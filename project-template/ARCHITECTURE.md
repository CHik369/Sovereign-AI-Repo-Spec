# System Architecture (HDS Protocol)

## Layers
- **Gateway**: Node.js/TypeScript (WSS/RPC/IPC)
- **Brain**: Python (MoE, Policy Tensor, Scorer)
- **Infra**: Shared utilities, toolchain, and gateway bridge.
- **Vault**: Persistence layer for weights, logs, and assets.

## Principles
- **Modular Design**: Isolation of core trading logic from IO.
- **Separation of Concerns**: HDS Trinity governance at all levels.
- **Deterministic Behavior**: Decimal numerics and 1.5ms RTT invariants.
