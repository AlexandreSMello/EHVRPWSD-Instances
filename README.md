EHVRPWSD Benchmark Instances

Overview

This repository provides the benchmark instances used in the computational experiments of the paper:

An Exact Formulation and a Heuristic for the Electric Heterogeneous Vehicle Routing Problem with Split Deliveries.

The instances address the Electric Heterogeneous Vehicle Routing Problem with Split Deliveries (EHVRPWSD), which integrates electric vehicles, a heterogeneous fleet, and split deliveries.

Repository Structure

The instances are organized according to their respective categories and characteristics.

EHVRPWSD-Instances/
├── exact/
├── heuristic/

Instance Format

Each instance is provided in its original input format.

The files contain the information required to describe the problem, including the characteristics of the customers, vehicle fleet, demands, distances, and battery-related parameters, as applicable.

Please refer to the instance format documentation below for a detailed description of the input structure.
## Instance File Format

The benchmark instances are provided in a text-based format, where each parameter is defined by a keyword followed by its corresponding value. The file follows a structured organization, with information about the instance, network characteristics, vehicle fleet, customer demands, depot, and charging stations.

The parameters must appear in the following order:

| Parameter | Description |
|---|---|
| `NAME` | Instance identifier. It specifies the name used to identify the instance. |
| `COMMENT` | Optional descriptive information about the instance, including its origin, modifications, and author. |
| `TYPE` | Problem type. For the instances provided, `HVRP` indicates the Heterogeneous Vehicle Routing Problem. |
| `DIMENSION` | Total number of nodes in the instance, including the depot and customers. |
| `STATIONS` | Number of charging stations available in the instance. |
| `EDGE_WEIGHT_TYPE` | Method used to calculate distances between nodes. `EUC_2D` indicates the two-dimensional Euclidean distance. |
| `CAPACITY` | General capacity parameter associated with the instance. |
| `VEHICLES` | Number of available vehicles in the fleet. |
| `VEHICLE_KINDS` | Number of distinct vehicle types available in the heterogeneous fleet. |

### Network Information

**`NODE_COORD_SECTION`**

Contains the coordinates of all nodes in the instance. Each line follows the format:

`node_id x_coordinate y_coordinate`

The node identifier is followed by its Cartesian coordinates (X and Y).

**`DEMAND_SECTION`**

Specifies the demand associated with each node. Each line follows the format:

`node_id demand`

The depot must have zero demand, while customer nodes have their respective demand values.

**`DEPOT_SECTION`**

Identifies the depot node. The section contains the depot identifier, followed by `-1` to indicate the end of the section.

### Heterogeneous Fleet Information

**`CAPACITIES`**

Specifies the load capacity of each vehicle type. The values are listed in the same order as the vehicle types, from the first to the last.

**`FIXED_COSTS`**

Specifies the fixed operating cost associated with each vehicle type. The values follow the same ordering used in the `CAPACITIES` section.

### Charging Station Information

**`STATIONS_COORD_SECTION`**

Lists the node identifiers corresponding to charging stations. These nodes must already be defined in NODE_COORD_SECTION and may also represent customer locations. The number of entries in this section must match the value specified in STATIONS.

**`ENERGY_CAPACITY`**

Specifies the battery capacity associated with each vehicle type. The values follow the same ordering used in the `CAPACITIES` and `FIXED_COSTS` sections.

### End of File

`EOF` indicates the end of the instance file.

### Additional Notes

- The depot, customers, and charging stations share the same node identification system.
- A customer node may also function as a charging station, meaning that both roles can be assigned to the same node.
- The values in `CAPACITIES`, `FIXED_COSTS`, and `ENERGY_CAPACITY` must maintain the same ordering of vehicle types.
- The number of entries in each of these three sections must correspond to the value specified in `VEHICLE_KINDS`.

Reproducibility

These instances were used in the computational experiments reported in the associated research paper. They are made publicly available to support reproducibility and facilitate comparisons with future approaches to the EHVRPWSD.

Citation

If you use these benchmark instances in your research, please cite the following dataset:

Mello, A. S. (2026). EHVRPWSD Benchmark Instances (Version 1.0.0). Zenodo. https://doi.org/10.5281/zenodo.25386790

Please also cite the associated research paper when referring to the problem formulation or the computational results.

DOI: https://doi.org/10.5281/zenodo.25386790

Please also cite the original research paper when referring to the problem formulation or the computational results.

Contact

For questions regarding the instances, please contact the corresponding author of the associated research paper.
