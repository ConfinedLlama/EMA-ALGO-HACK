# EMA-ALGO-HACK

Bidding algorithm for the Energy Market Authority (EMA) BESS Bidding Algorithm Hackathon.

The hackathon gives each participant a hypothetical 100 MW / 100 MWh battery.
The algorithm decides the prices and quantities at which that battery offers energy, regulation, primary reserve and contingency reserve.

## Setup

The project uses [uv](https://docs.astral.sh/uv/) to manage Python and its dependencies.

```bash
uv sync
```

## Checks

```bash
uv run pytest
```

```bash
uv run ruff check
```

```bash
uv run ruff format --check
```

## Data

EMA's datasets and bid template fall under the hackathon's confidentiality terms.
They are not part of this repository, and `.gitignore` keeps them out.
