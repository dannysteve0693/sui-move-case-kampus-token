# Kampus Token Move Package

This Move package implements the `KAMPUS_COIN` token and related smart contract logic for a blockchain-based campus system. It includes modules for token creation, minting, burning, and integration with Sui primitives.

## Features

- **KAMPUS_COIN Token**
  - Custom token with symbol, name, description, and icon.
  - Mint and burn functions for campus administrators.
  - Uses Sui's `Coin` and `TreasuryCap` for supply management.

- **Token Initialization**
  - One-time witness for secure token initialization.
  - Metadata setup and treasury transfer to deployer.

- **Integration with Sui**
  - Leverages Sui primitives for coin management, transfer, and URL metadata.
  - Compatible with Sui's gas and transaction context.

- **Tests**
  - Unit tests for token logic in [`tests/kampus_token_tests.move`](tests/kampus_token_tests.move).

## Folder Structure

- `sources/` - Move source files (modules).
- `tests/` - Move unit tests.
- `build/` - Compiled bytecode, debug info, and dependencies.

## Getting Started

### Prerequisites

- [Sui CLI](https://docs.sui.io/build/install) installed
- Move toolchain

### Build the Package

```sh
sui move build
```

### Run Tests

```sh
sui move test
```

### Publish the Package (with custom gas budget)

To publish the package to Sui with a gas budget of `100000000`:

```sh
sui client publish --gas-budget 100000000
```

Or, if you are using the Move CLI directly:

```sh
sui move publish --gas-budget 100000000
```

### Notes

- Make sure your wallet has enough SUI to cover the gas budget.
- Update the `Move.toml` file for addresses and dependencies as needed.

##