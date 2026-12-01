# OEO Simulation Scenario Datamodel

Every co-simulation framework describes its simulation scenarios in its own way — mosaik uses a
Python API, DaceDSX a JSON scenario file, VILLAS a set of configuration files. To standardize
scenario definition across frameworks, this repository collects both the **datamodel** that
describes these scenarios in terms of the Open Energy Ontology (OEO), and the
**per-framework documentation** that explains how each framework expresses the same concepts.

This README therefore serves two purposes: it tells you how to work with the LinkML datamodel and
where everything lives, and it presents the framework comparison and OEO alignment that drive the
ontology development.

## Use LinkML

The datamodel is written in [LinkML](https://linkml.io/). Execute the following commands in the
datamodel directory with installed [uv](https://docs.astral.sh/uv/getting-started/installation/).

Validate oeo_scenario: ``uv run linkml validate oeo_scenario.yaml``

Create UML diagram: ``uv run gen-plantuml -d export/UML -f svg oeo_scenario.yaml``

Generate many different formats from LinkML data model into directory ``export``:

``uv run linkml generate project oeo_scenario.yaml -d export``

Each co-simulation framework has its own subdirectory, which collects the framework-specific
schema extensions, documentation and examples.

## Co-Simulation Framework Comparison

To build a datamodel that covers all three frameworks, we first need a detailed look at how each
one expresses the same scenario concepts. The table below gives an overview of the frameworks; the
detailed per-framework descriptions follow in each framework's own subdirectory.

| Framework | Language  | Primary Use Case                                           | License |
|-----------|-----------|------------------------------------------------------------|---------|
| [mosaik](mosaik/README.md) | Python    | Time-stepped and event-based co-simulation for smart grids | LGPL-2.1 |
| [DaceDSX](dacedsx/README.md) | Java, C++, Python | Distributed, loosely-coupled simulation via Kafka          | MIT/Apache 2.0 |
| [VILLAS](villas/README.md) | C/C++     | Real-time HiL/GD-RTS for power systems                     | Apache 2.0/GPLv3 |

### Comparison Table

The following table summarizes the per-framework details in [`mosaik/README.md`](mosaik/README.md),
[`dacedsx/README.md`](dacedsx/README.md) and [`villas/README.md`](villas/README.md) by mapping
common scenario concepts across the three frameworks.

| # | Concept             | mosaik (Scenario API)                                                         | mosaik (Datamodel)                                                              | DaceDSX               | VILLAS |
|---|------------------------------|-------------------------------------------------------------------------------|---------------------------------------------------------------------------------|-----------------------|---|
| 1 | **Simulation Configuration** | Python file                                                                   | `Scenario` object aggregating `simulators`, `tesserae`, `connections`, `params` | JSON scenario file    | Set of config files (JSON or libconfig format) |
| 2 | **Simulation Component**     | `Simulator` via `world.start()`                                               | `Simulator` with `starter`, `init_params`, `plugin_name`                        | `buildingBlocks[]` array | `nodes{}` object with `type` field (e.g., "socket", "fpga") |
| 3 | **Simulation Model**         | `META.models` dict defined in simulator                                       | Referenced via the `model` field of a `Tessera` (models are part of the simulator implementation) | `type` field (wrapper name per building block) | - |
| 4 | **Model Component**          | `Entity` created via `Model.create(n)`                                        | `Tessera` grouping entities via `entity_sources` (`CreateSource` with `num`, `params`) | `responsibilities[]` array (list of model components like buses, streets) | - |
| 5 | **Connection Port (Input)**  | Attributes defined in `META` of simulator (implicit)                          | Not explicitly represented (implicit via `attr_pairs` of `Connection`)          | `observers[]` with consumer functionality, topics (implicit, publisher/subscriber) | `in{}` object defining input configuration |
| 6 | **Connection Port (Output)** | Attributes defined in `META` of simulator (implicit)                          | Not explicitly represented (implicit via `attr_pairs` of `Connection`)          | `observers[]` with publisher functionality, topics (implicit, publisher/subscriber) | `out{}` object defining output configuration |
| 7 | **Simulation Connection**    | `world.connect()` method                                                      | `Connection` with `source`, `dest`, `attr_pairs`, `relation`, `settings`        | Topics via Kafka pub/sub, `Translator` (same domain), `Projector` (different domains) | `paths[]` array defining routing between nodes (incl. direction of flow) |
| 8 | **Message Schema**           | Derived automatically from `world.connect()` calls (list of attribute tuples) | Not explicitly represented (derived from `attr_pairs` of `Connection`)          | Avro schema validated via a schema registry | `signals[]` array + `format` type (e.g., "villas.human", "json") |
| 9 | **Message Attribute**        | Each element of a `(src_attr, dest_attr)` tuple                               | Each element of a pair `(src_attr, dest_attr)` in `attr_pairs` list             | Fields in Avro schema records | Signal object with `name`, `type`, `unit`, `init` |
| 10 | **Message Modification**     | Transform functions via `world.connect(..., transform=transform_func)`        | Not yet explicitly represented in datamodel                                     | `Translator` and `Projector` components | `hooks[]` array (e.g., `limit_rate`, `scale`) |
| 11 | **Simulation Parameter**     | Parameter of `world.run(until=7200)`                                          | `params` object → `ScenarioParams` (`until`, `rt_mode`, `rt_factor`, `rt_strict`, `print_progress`, `lazy_stepping`) | Fields on top level of scenario config file | Global settings: `hugepages`, `affinity`, `priority`, `idle_stop`, `uuid`, `seed` |
| 12 | **Component Parameter**      | Parameter passed to `world.start()`                                           | `init_params` of the `Simulator`                                                | Building-block fields | Node-type specific parameters in node config |
| 13 | **Resources/Results**        | Input/output simulators (e.g., `CSVReader`, `CSVWriter`) | Not modeled separately  | `resources{}` dict (input files), `results{}` dict (output config) | File paths in `file` node-type |

## OEO Alignment

The comparison above shows that the three frameworks express overlapping but inconsistent scenario
concepts. The goal of this project is to lift these concepts into the shared Open Energy Ontology
(OEO), so that the scenarios defined in the different frameworks can be better aligned and compared.
This section analyzes how the concepts summarized in the [framework comparison](#co-simulation-framework-comparison)
align with the OEO, using the current state of the OEO discussions and the concepts implemented so far
(see the [meta-issue #2089](https://github.com/OpenEnergyPlatform/ontology/issues/2089), whose
sub-issues contribute the co-simulation scenario concepts to the OEO).

The table below shows which OEO terms the concepts of the framework comparison map to and their
implementation status. Input and output ports are combined into one row, and the overall simulation
scenario is added as an extra row.

| Framework concept | OEO term(s) | OEO ID(s) | Status |
|-------------------|-------------|-----------|--------|
| Simulation Scenario (goal/objective of the scenario) | `simulation plan specification`, `output creation objective`, `output data creation objective` | `OEO_00420000`, `OEO_00420002`, `OEO_00420003` | **implemented** ([#2125](https://github.com/OpenEnergyPlatform/ontology/pull/2125)) |
| Simulation Configuration | `simulation configuration` | `OEO_00420001` | **implemented** ([#2125](https://github.com/OpenEnergyPlatform/ontology/pull/2125)) |
| Simulation Component | `simulation component`, `hardware simulation component`, `device under test role` | `OEO_00420006`, `OEO_00420007`, `OEO_00420008` | **implemented** ([#2271](https://github.com/OpenEnergyPlatform/ontology/pull/2271)) |
| Simulation Model | `simulation component role` / existing `simulation model` | `OEO_00420005`, `OEO_00000371` | **implemented** ([#2271](https://github.com/OpenEnergyPlatform/ontology/pull/2271)) |
| Model Component | — | — | **not yet implemented** |
| Connection Port (Input/Output) | `simulation connection port` | — | **not yet implemented** ([#2111](https://github.com/OpenEnergyPlatform/ontology/issues/2111)) |
| Simulation Connection | `simulation connection` | — | **not yet implemented** ([#2111](https://github.com/OpenEnergyPlatform/ontology/issues/2111)) |
| Message Schema | `message schema` | — | **not yet implemented** ([#2111](https://github.com/OpenEnergyPlatform/ontology/issues/2111)) |
| Message Attribute | `message attribute` | — | **not yet implemented** ([#2111](https://github.com/OpenEnergyPlatform/ontology/issues/2111)) |
| Message Modification | `message modification` | — | **not yet implemented** ([#2111](https://github.com/OpenEnergyPlatform/ontology/issues/2111)) |
| Simulation Parameter | — | — | **gap** (not covered by any issue) |
| Component Parameter | — | — | **gap** (not covered by any issue) |
| Resources / Results | — | — | **gap** (open question) |

Related terms that are not directly mapped to a framework concept: `material artifact` (`ont00000995`,
imported from CCO in [#2267](https://github.com/OpenEnergyPlatform/ontology/pull/2267)), `electronic hardware` (`OEO_00000206`, renamed from
`hardware` in [#2267](https://github.com/OpenEnergyPlatform/ontology/pull/2267)) and the object property `controls hardware function of`
(`OEO_00420011`, [#2271](https://github.com/OpenEnergyPlatform/ontology/pull/2271)).

**Open / not yet started:**
- [#2111](https://github.com/OpenEnergyPlatform/ontology/issues/2111) — Add simulation connections
  (proposes `simulation connection port`, `simulation connection`, `message modification`,
  `message schema`, `message attribute`).
- [#2275](https://github.com/OpenEnergyPlatform/ontology/issues/2275) — add `electrical hardware`
  (as subclass of `material artifact`).
- [#2276](https://github.com/OpenEnergyPlatform/ontology/issues/2276) — move artificial objects to
  `material artifact`.
- [#2134](https://github.com/OpenEnergyPlatform/ontology/issues/2134) — software interface restructure.

### References

- OEO meta-issue: [#2089](https://github.com/OpenEnergyPlatform/ontology/issues/2089)
- Implemented: simulation scenario [#2071](https://github.com/OpenEnergyPlatform/ontology/issues/2071) / [#2125](https://github.com/OpenEnergyPlatform/ontology/pull/2125); hardware restructure [#2196](https://github.com/OpenEnergyPlatform/ontology/issues/2196) / [#2267](https://github.com/OpenEnergyPlatform/ontology/pull/2267); simulation component [#2072](https://github.com/OpenEnergyPlatform/ontology/issues/2072) / [#2271](https://github.com/OpenEnergyPlatform/ontology/pull/2271)
- Open: simulation connections [#2111](https://github.com/OpenEnergyPlatform/ontology/issues/2111), electrical hardware [#2275](https://github.com/OpenEnergyPlatform/ontology/issues/2275), artificial objects→material artifact [#2276](https://github.com/OpenEnergyPlatform/ontology/issues/2276), software interface [#2134](https://github.com/OpenEnergyPlatform/ontology/issues/2134)
