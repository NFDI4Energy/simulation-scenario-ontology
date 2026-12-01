# mosaik Framework

- **Website**: https://mosaik.offis.de/
- **Documentation**: https://mosaik.readthedocs.io/
- **Repository**: https://gitlab.com/mosaik
- **Language**: Python
- **License**: LGPL-2.1

mosaik is a flexible smart-grid co-simulation framework developed by OFFIS that allows combining existing simulation models into large-scale scenarios with thousands of entities.

mosaik 3 uses a Python API for scenario definition.
mosaik 4 is currently in development and will also provide a declarative JSON-LD format for serialization (referred to as datamodel below).

## Key Concepts

The following sections show how the Python scenario API and the new datamodel express each concept.
Each heading uses the ontology term, with the mosaik term in parentheses.
All examples are based on the same pandapower/PV scenario.

### Simulation Configuration (Scenario)

#### Scenario API

The whole Python scenario script, which contains all parts described below. It starts with the simulator configuration and the creation of the `World`:

```python
SIM_CONFIG = {
    "pandapower": {"python": "mosaik_components.pandapower:Simulator"},
    "PV": {"python": "examples.mosaik_simple_pv:Simulator"},
}
world = mosaik.World(SIM_CONFIG)
```

#### Datamodel

The whole scenario is a `Scenario` object that aggregates the simulators, tesserae, connections and parameters:

```json
{
  "$type": "Scenario",
  "simulators": {…},
  "tesserae": {…},
  "connections": {…},
  "params": {…}
}
```

The snippets in this document use mosaik's native `$type` discriminator. The OEO export in [`examples/scenario.oeo.json`](examples/scenario.oeo.json) (work in progress) uses `declaration_type` instead.

### Simulation Component (Simulator)

#### Scenario API

Simulators are started via `world.start()`:

```python
pp_sim = world.start("pandapower", step_size=900)
pv_sim = world.start("PV", step_size=900, start_date="2014-03-17 13:00:00")
```

#### Datamodel

A `Simulator` is configured by its starter, init parameters and a plugin name:

```json
"simulators": {
  "pandapower": {
    "$type": "Simulator",
    "starter": "mosaik_components.pandapower:Simulator",
    "init_params": {
      "step_size": 900
    },
    "plugin_name": "pandapower"
  }
}
```

### Simulation Model

#### Scenario API

Each simulator declares the models it can provide in its `META` (`META.models`). A single simulator can provide different models (e.g., pandapower provides `Grid`, `Bus` and `Line`), and multiple instances of a model can be created:

```python
META = {
    "type": "time-based",
    "models": {
        "Grid": {...},
        "Bus": {...},
        "Line": {...},
    },
}
```

#### Datamodel

Models are part of the simulator implementation and are not defined in the datamodel itself. They are referenced via the `model` field of a `Tessera` (see below), e.g., `"model": "Grid"`.

### Model Component (Entity)

#### Scenario API

Entities are created from the simulator's models:

```python
grid = pp_sim.Grid(simbench="1-LV-rural1--0-no_sw")
buses = [e for e in grid.children if e.type == "Bus"]
pvs = pv_sim.PV.create(len(buses), efficiency=0.23, area=100)
```

#### Datamodel

Entities are grouped into a **Tessera**, a group of entities of the same model created by one or more entity sources. A Tessera can also contain just one entity (`num: 1`):

```json
"tesserae": {
  "grid": {
    "$type": "Tessera",
    "simulator": "pandapower",
    "model": "Grid",
    "entity_sources": {
      "grid-source": {
        "$type": "CreateSource",
        "num": 1,
        "params": {"simbench": "1-LV-rural1--0-no_sw"}
      }
    }
  }
}
```

### Simulation Connection Port

#### Scenario API

Connection ports are **implicit** in mosaik. They are defined by the `META` of each simulator, which lists the potential inputs and outputs of its models (classified as `non-trigger`, `trigger`, `persistent` and `non-persistent` attributes). The META is part of the simulator implementation, not of the scenario definition; the scenario only refers to the attribute names.

The META is **created dynamically** for some simulators (e.g., mosaik-csv builds it based on the columns of the CSV file):

```python
META = {
    "type": "hybrid",
    "models": {
        "PV": {
            "public": True,
            "params": ["efficiency", "area"],
            "non-trigger": ["DNI[W/m2]"],
            "trigger": ["max_power[MW]"],
            "persistent": ["P[MW]"],
            "non-persistent": [],
        },
    },
}
```

#### Datamodel

Connection ports are **not explicitly represented** in the datamodel. As in the scenario API, they are implicit, being defined by the simulator's `META` and referenced indirectly through the `attr_pairs` of a `Connection`.

### Simulation Connection

#### Scenario API

Connections are established between entities:

```python
for pv, bus in zip(pvs, buses):
    world.connect(pv, bus, ("P[MW]", "P_gen[MW]"))
```

#### Datamodel

A `Connection` is defined by its source and destination tesserae, the attribute pairs, a relation type and settings:

```json
{
  "connections": {
    "conn_pv": {
      "$type": "Connection",
      "source": "pvs",
      "dest": "buses",
      "attr_pairs": [["P[MW]", "P_gen[MW]"]],
      "relation": {"$type": "OneToOneRelation"},
      "settings": {"time_shifted": false}
    }
  }
}
```

### Message Schema

#### Scenario API

The message schema itself is **not directly defined** in the scenario, but is automatically derived by mosaik based on the connections defined via `world.connect()` calls.

#### Datamodel

Message schemas are **not explicitly represented** in the datamodel. They are automatically derived by mosaik from the `attr_pairs` of the defined `Connection` objects.

### Message Attribute

#### Scenario API

An attribute tuple `(src_attr, dest_attr)` in a `world.connect()` call maps one attribute of the source entity to one attribute of the destination entity. Each element of the tuple (e.g., `P[MW]`) is a message attribute.

#### Datamodel

Each element of an attribute pair `(src_attr, dest_attr)` in the `attr_pairs` list of a `Connection` is a message attribute.

### Message Modification

#### Scenario API

Transform functions can modify data during transfer:

```python
world.connect(pv, bus, ("P[MW]", "P_gen[MW]"), transform=my_transform_func)
```

#### Datamodel

Message modifications are not yet explicitly represented in the datamodel.

### Simulation Parameters

#### Scenario API

Runtime parameters such as the simulation end time are passed to `world.run()`:

```python
world.run(until=7200)
```

#### Datamodel

The scenario parameters are stored in the `params` object of the `Scenario`:

```json
{
  "$type": "Scenario",
  "params": {
    "$type": "ScenarioParams",
    "until": 7200,
    "rt_mode": false,
    "rt_factor": 1.0,
    "rt_strict": false,
    "print_progress": true,
    "lazy_stepping": true
  }
}
```

### Simulation Component Parameters

#### Scenario API

Component parameters are passed via `world.start()`:

```python
pv_sim = world.start("PV", step_size=900, start_date="2014-03-17 13:00:00")
```

#### Datamodel

They are stored as the `init_params` of the respective `Simulator`:

```json
{
  "$type": "Scenario",
  "simulators": {
    "PV": {
      "$type": "Simulator",
      "init_params": {
        "step_size": 900,
        "start_date": "2014-03-17 13:00:00"
      }
    }
  }
}
```

### Resources / Results

#### Scenario API

Input data and results are handled by ordinary simulators, e.g., `CSVReader` (mosaik-csv) to read input files and `CSVWriter` to write results. The file paths are passed as simulator parameters:

```python
SIM_CONFIG = {
    ...
    "CSVReader": {"python": "mosaik_csv:CSV"},
    "CSVWriter": {"python": "mosaik_csv_writer:CSVWriter"},
}

weather_sim = world.start(
    "CSVReader",
    sim_start="2014-03-17 13:00:00",
    date_format="%Y-%m-%d %H:%M:%S",
    datafile="examples/data/data.csv",
)
csv_sim = world.start(
    "CSVWriter",
    start_date="2014-03-17 13:00:00",
    date_format="%Y-%m-%d %H:%M:%S",
    output_file="results.csv",
)
```

#### Datamodel

Resources and results are not modeled separately. They are `Simulator` objects whose `init_params` contain the file paths:

```json
"simulators": {
  "CSVWriter": {
    "$type": "Simulator",
    "starter": "mosaik_csv_writer:CSVWriter",
    "init_params": {
      "start_date": "2014-03-17 13:00:00",
      "date_format": "%Y-%m-%d %H:%M:%S",
      "output_file": "results.csv"
    },
    "plugin_name": "csv_writer"
  }
}
```

## Examples

The examples are work in progress.

- [`examples/scenario.oeo.json`](examples/scenario.oeo.json): pandapower/PV scenario with PV controller, weather data and CSV output, serialized with OEO terms.
