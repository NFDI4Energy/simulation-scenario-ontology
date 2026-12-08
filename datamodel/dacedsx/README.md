# DaceDSX Framework

- **Repository**: [https://github.com/cs7org/DaceDSX](https://github.com/cs7org/DaceDSX)
- **Documentation**: [https://zenodo.org/records/15064826](https://doi.org/10.5281/zenodo.15268434)
- **Language**: Java, C++, Python
- **License**: MIT / Apache 2.0

DaceDSX is a data-centric distributed simulation framework that enables loose coupling between simulation tools using Apache Kafka for all communication.

## Overview

DaceDSX focuses on data and loose couplings via a topic-based publish/subscribe paradigm on top of Apache Kafka. It supports multiple simulation domains (energy, traffic, etc.) and automatically handles data translation between different simulation layers and domains.

## Key Concepts

Each heading uses the ontology term, with the DaceDSX term in parentheses where it differs.

### Simulation Configuration

The simulation is defined as a JSON scenario file:

```json
{
  "scenarioID": "unique_scenario_id",
  "domainReferences": {},
  "simulationStart": 0,
  "simulationEnd": 3600,
  "execution": {
    "randomSeed": 42,
    "constraints": "",
    "priority": 1,
    "syncedParticipants": 2
  },
  "buildingBlocks": [...],
  "translators": [...],
  "projectors": [...]
}
```

### Simulation Component (Building Block)

Building blocks represent simulator instances.

```json
{
  "buildingBlocks": [
    {
      "instanceID": "unique_instance_id",
      "type": "pandapowerWrapper",
      "layer": "Bus",
      "domain": "Energy",
      "stepLength": 1000,
      "parameters": {"three_phase":"false"},
      "resources": {"some_topology_file.p": "Network"},
      "results": {"outputFormat": "csv"},
      "synchronized": true,
      "isExternal": false,
      "responsibilities": ["bus_1", "bus_2", "bus_3"],
      "observers": [
        {
          "task": "publish",
          "element": "Line",
          "filter": "line_1",
          "period": 1000,
          "type": "avro"
        }
      ]
    }
  ]
}
```

You can have **multiple building blocks with the same `type`** (i.e., running the same wrapper), but their `responsibilities` should be **distinct** so that each block is responsible for a different set of model components.

### Simulation Model

The simulation model corresponds to the `type` field of a building block, i.e., the wrapper name (e.g., `SumoWrapper`, `PyPSAWrapper`, `pandapowerWrapper`). Multiple building blocks can run the **same** model (`type`), but with **distinct** `responsibilities`.

```json
{
  "buildingBlocks": [
    {
      "instanceID": "pp_1",
      "type": "pandapowerWrapper",
      "layer": "Bus"
      ...
    },
    {
      "instanceID": "pp_2",
      "type": "pandapowerWrapper",
      "layer": "Bus"
      ...
    }
  ]
}
```

### Model Component

Model components handled by a building block are listed in the `responsibilities` array (e.g., buses, streets, loads):

```json
"responsibilities": ["bus_1", "bus_2", "street_a"]
```

Each building block is responsible for a distinct set of model components; `responsibilities` of different blocks with the same `type` should not overlap.

### Simulation Connection Ports

Connection ports map to the **publisher/subscriber** mechanism, which is **rather implicit** (topics are not mentioned explicitly in the scenario file). An **`observer`** can be regarded as such a port, since it is often used to publish information about specific model components. The `task` is either `publish` (output port) or `subscribe` (input port):

```json
"observers": [
  {
    "task": "publish",
    "element": "Bus",
    "filter": "bus_1",
    "period": 1000,
    "trigger": "time_step",
    "type": "avro"
  }
]
```

### Simulation Connection

Communication is via Kafka topics:
- **Same layer/domain**: Building blocks share topics directly
- **Different layers**: `Translators` handle data conversion
- **Different domains**: `Projectors` handle cross-domain translation

**Translator** (same domain, different layers). `layerA` and `layerB` can contain several layers as a comma-separated list (e.g., `"PV, Bus"`):
```json
{
  "translators": [{
    "translatorID": "translator_1",
    "type": "DistributionTransmissionTranslator",
    "domain": "energy",
    "layerA": "distribution",
    "responsibilitiesA": ["substation_1"],
    "layerB": "transmission",
    "responsibilitiesB": ["bus_1"],
    "resources": {},
    "parameters": {}
  }]
}
```

**Projector** (different domains):
```json
{
  "projectors": [{
    "projectorID": "projector_1",
    "type": "TrafficToPowerProjector",
    "domainA": "transportation",
    "domainB": "energy",
    "responsibilitiesA": ["street_1"],
    "responsibilitiesB": ["load_1"],
    "parameters": {}
  }]
}
```

### Message Schema (Avro)

DaceDSX uses Apache Avro for message serialization. The message schema is defined as an Avro schema and used with a schema registry to validate the messages before they are published on topics. Currently, the schemas are referenced explicitly only inside the wrappers.

Example (Battery):
```json
{
  "namespace": "eu.fau.cs7.daceDS.datamodel",
  "type": "record",
  "name": "Battery",
  "fields": [
    {"name": "power", "type": "float"},
    {"name": "current", "type": "float"},
    {"name": "voltage", "type": "float"},
    {"name": "soc", "type": "float"}
  ]
}
```

Other Avro schemas that exist in the repository:
- `PowerSystem.avsc` - Power system topology
- `bus.avsc` - Bus component data
- `SyncMsg.avsc` - Synchronization messages
- `SubMicro_flat.avsc` - Sub-micro grid data

### Message Attribute

A message attribute is a **field within the message schema**. For example, in the `Battery` schema above, the attributes are `power`, `current`, `voltage`, and `soc`, each with its own `name` and `type`.

### Message Modification

`Translators` and `Projectors` modify messages during runtime:
- Format conversion between Avro schemas
- Unit conversion
- Data aggregation/disaggregation

They modify the messages and publish them on a **different topic** (or between layers/domains) at runtime, so from an ontology perspective both map to the **Message Modification** concept.

### Simulation Parameters

- `scenarioID`: Unique identifier for the scenario
- `domainReferences`: References to the domains involved in the simulation (currently not regarded by the framework)
- `simulationStart`: Start time of the simulation (e.g., `0`)
- `simulationEnd`: End time of the simulation (e.g., `3600`)
- `execution.randomSeed`: Random seed for reproducibility
- `execution.constraints`: (rarely used) additional constraints
- `execution.priority`: Scheduling priority (when simulations run in parallel)
- `execution.syncedParticipants`: Number of blocks to synchronize

### Simulation Component Parameters

The component (building block) parameters are the fields of the building block object:

- `instanceID`: Unique identifier for this instance
- `type`: Name of the wrapper that will be run
- `layer`: Name of the layer in the domain model
- `domain`: Name of the domain (model)
- `stepLength`: Simulation step size
- `parameters`: Wrapper or model-specific configuration (e.g., `configFile`, `three_phase`)
- `resources`: Input files or data sources
- `results`: Output configuration
- `synchronized`: Whether this block is part of the synchronization
- `isExternal`: Whether running on another machine
- `responsibilities`: Model components handled by this block

### Resources / Results

Each building block lists its input files in `resources` and its output configuration in `results`. `resources` maps a file URI to the type of resource it provides:

```json
{
  "instanceID": "PW1",
  "type": "pandapowerWrapper",
  ...
  "resources": {
    "file:///../_data/resources/ieee_13.p": "Network"
  },
  "results": {"outputFormat": "csv"}
  ...
}
```

## Examples

The examples are work in progress.

- [`examples/sce_pv_bat_ieee13_more_pv.json`](examples/sce_pv_bat_ieee13_more_pv.json): DaceDSX scenario with PV systems and batteries in the IEEE 13-bus grid.
- [`examples/dacedsx_to_rdf.py`](examples/dacedsx_to_rdf.py): Converts a DaceDSX scenario into RDF (Turtle) using the OEO terms from the LinkML schema:
  `python dacedsx_to_rdf.py sce_pv_bat_ieee13_more_pv.json oeo_scenario.yaml -o scenario.ttl`
- [`examples/sce_pv_bat_ieee13.ttl`](examples/sce_pv_bat_ieee13.ttl): Example output of the conversion script.
