# Mine-water cooling simulation

This Python CLI estimates how much a stream of coolant warms while carrying heat away from a compute load. It illustrates the steady-state energy balance for a proposed mine-water heat exchange system.

`outlet temperature = inlet temperature + heat load / (mass flow × specific heat)`

The model uses a water density of 0.997 kg/L and a specific heat of 4.186 kJ/(kg·°C). It assumes the entire stated heat load enters the modeled stream at constant flow. It excludes pump electricity, heat exchanger losses, water chemistry, and mine thermal recovery.

## Thermal and compute architecture

```mermaid
flowchart LR
    A[Compute heat load] --> B[Steady-state water energy balance]
    C[Inlet temperature and flow] --> B
    B --> D[Modeled outlet temperature]
    E[Jobs and deadlines] --> F[Cooling-aware dispatch experiment]
    G[Available cooling by slot] --> F
    F --> H[IT energy]
    F --> I[Backup chiller energy]
    H --> J[Energy per completed job]
    I --> J
```

### Engineering interpretation

At fixed flow, the temperature rise scales linearly with heat load; at fixed heat load, it scales inversely with flow. The scheduling experiment is a separate synthetic model, not a coupled hydraulic or mine-reservoir simulation.

| Design question | Additional evidence needed |
| --- | --- |
| Sustainable extraction | Seasonal flow and reservoir thermal recovery |
| Heat transfer | Exchanger approach temperature, fouling and water chemistry |
| Net electrical savings | Pump head, efficiency, auxiliary loads and chiller performance |
| Operational resilience | Backup capacity, redundancy and workload deadline sensitivity |
| Environmental feasibility | Site-specific discharge limits and permitting |

The model is suitable for illustrating first-order trade-offs, not sizing or approving a real facility.

## Run the example

Use Python 3.10 or later. Install the pinned dependency from the repository root.

```bash
python -m pip install -r requirements.txt
python simulation.py --inlet-temp 12 --flow-rate 100 --heat-load 500
```

Expected output is `Outlet temperature: 13.20 °C`. At 50 L/s the same modeled load produces about twice the temperature rise. These are illustrative inputs and outputs. Site feasibility would require field measurements and engineering validation.

See [simulation.py](simulation.py) for the CLI and energy balance.

## Compute scheduling experiment · v0.1.0 local build

After installing the dependency above, compare FIFO with cooling-aware dispatch over five synthetic one-hour slots on
one worker. The latter defers jobs that exceed available water-side cooling
until a cooler slot or the job's deadline. Both use backup cooling when a
running workload exceeds water-side capacity.

```bash
python -m unittest -q
python scheduler.py
```

At a backup chiller coefficient of performance of 3, both policies complete all five jobs. Cooling-aware dispatch reduces deadline misses from three to zero and modeled energy from 243.96 to 216.00 kWh per completed job in this scenario.

[The example results](scheduler-results-v1.json) include per-slot dispatch,
deadline misses, and modeled kWh per completed job for backup chiller
coefficients of performance of 2, 3, and 5. The energy total includes IT
energy and backup chiller electricity. Pumping, idle consumption, thermal
storage, and backup capacity limits are outside this model. The scenario
illustrates scheduling trade-offs and uses no measured mine or facility data.

## Deployment verification

Build the reviewer container from the repository root.

```sh
docker build -t reviewer-smoke .
docker run --rm reviewer-smoke
```

The container runs the synthetic scheduling job and exits. Its output is modeled and matches the checked-in scenario.

## Reproduce the CI dependency set

Use Python 3.12 on Linux. GitHub Actions and the Docker build apply `requirements.lock` as pip constraints. The file pins resolved runtime and test dependencies. For a local install, add `-c requirements.lock` to the install command above. Verify the installed packages with `python -m pip check`.

When updating dependencies, resolve the runtime and test requirements together in a clean Python 3.12 environment and rerun CI, including the container smoke test.
