# IJCN 2026 — EV Charging Scheduling Benchmark Instances

This repository contains the benchmark problem instances used in:

> **A Novel Bi-Level Framework for Electric Vehicle Charging Scheduling Using Reinforcement Learning and Transfer Learning**
>
> *Submitted to IJCN 2026*

The source code will be added to this repository after the peer-review process is completed.

## Dataset Description

The experimental dataset was developed following the methodology described in [Zaidi et al. (2023)](#references). Instances are organized into **5 groups** of 10 random instances each, varying in the number of charging demands, charger configurations, and grid capacity.

### Demand Instances (`demands/`)

| Instances | Demands (*n*) |
|-----------|--------------|
| 1 – 10    | 10           |
| 11 – 20   | 20           |
| 21 – 30   | 40           |
| 31 – 40   | 50           |
| 41 – 50   | 100          |

Each CSV file contains one row per charging demand with the following columns:

| Column | Description |
|--------|-------------|
| `index` | Demand identifier |
| `arrival_time` | Vehicle arrival time *r_j* (hours) |
| `departure_time` | Vehicle departure deadline *d_j* (hours) |
| `required_energy` | Energy requirement *e_j* (kWh) |
| `compatible_1` | Compatibility with charger type 1 (11 kW) — 0 or 1 |
| `compatible_2` | Compatibility with charger type 2 (22 kW) — 0 or 1 |
| `compatible_3` | Compatibility with charger type 3 (43 kW) — 0 or 1 |

### Charger Configurations (`chargers/`)

| File | Grid Capacity *w_G* (kW) | Chargers (*m*) | Type 1 (11 kW) | Type 2 (22 kW) | Type 3 (43 kW) |
|------|--------------------------|----------------|-----------------|-----------------|-----------------|
| `case_1.csv` | 50  | 15 | 5  | 5  | 5  |
| `case_2.csv` | 65  | 18 | 6  | 6  | 6  |
| `case_3.csv` | 75  | 24 | 8  | 8  | 8  |
| `case_4.csv` | 100 | 27 | 9  | 9  | 9  |
| `case_5.csv` | 125 | 30 | 10 | 10 | 10 |

Each charger CSV has two columns: `output` (charger power in kW, or grid capacity on the first data row) and `index` (count of chargers of that type).

## Instance Generation

- Arrival times (*r_j*) are sampled uniformly over [0, 0.2*n*] hours.
- Energy requirements (*e_j*) are drawn from [5.5, 66] kWh.
- Charging times for type 1 chargers: *p_{1j} = e_j / 11*.
- Departure times: *d_j = r_j + (1 + α) · p_{1j}*, where α depends on *p_{1j}*:

| *p_{1j}* ∈ | [0.5, 1) | [1, 2) | [2, 3) | [3, 4) | [4, 5) | [5, 6] |
|-------------|----------|--------|--------|--------|--------|--------|
| *α* ∈       | [0.1, 1] | [0.1, 0.9] | [0.1, 0.8] | [0.1, 0.7] | [0.1, 0.6] | [0.1, 0.5] |

## References

Zaidi, I., Oulamara, A., Idoumghar, L., & Basset, M. (2023). Maximizing the Number of Satisfied Charging Demands in Electric Vehicle Charging Scheduling Problem. In P. Legrand et al. (Eds.), *Artificial Evolution. EA 2022*. Lecture Notes in Computer Science, vol 14091. Springer, Cham. [https://doi.org/10.1007/978-3-031-42616-2_7](https://doi.org/10.1007/978-3-031-42616-2_7)

## License

This dataset is provided for academic and research purposes. If you use this data, please cite the associated paper.
