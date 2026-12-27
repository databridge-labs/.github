<div align="center">
  <img src="https://avatars.githubusercontent.com/u/361218886?v=4" alt="DataBridge Labs logo" width="144" />
  <h1>DataBridge Labs</h1>
  <p><strong>Open-source data integration, built in Python.</strong></p>
  <p>
    <a href="https://databridge.xanmoy.com/">Website</a> ·
    <a href="https://databridge.xanmoy.com/docs/">Documentation</a> ·
    <a href="https://github.com/databridge-labs/databridge">Engine</a> ·
    <a href="https://github.com/databridge-labs/docs/blob/main/project/roadmap.md">Roadmap</a>
  </p>
</div>

---

[DataBridge](https://github.com/databridge-labs/databridge) is a data integration engine that runs pipelines defined in YAML. It reads from a source in Apache Arrow batches, selects and renames columns, checks data quality, and publishes the output only after those checks pass. You can run it from the command line or from Python.

> [!NOTE]
> DataBridge is in early development and is not production-ready. There is no packaged release yet, so it runs from a source checkout, and its APIs may change.

## What works today

| Area | Available | Experimental | Planned |
| --- | --- | --- | --- |
| Sources | SQLite | PostgreSQL, ClickHouse | MySQL, files, cloud storage, REST APIs |
| Destinations | CSV, Parquet | | Databases, cloud storage |
| Transformations | Column selection and renaming | | Filtering, casting, joins, aggregation |
| Data quality | Schema consistency, required columns | | Broader validation rules |
| Operations | CLI, Python SDK | | Incremental loads, scheduling, console |

## Get started

The [quickstart](https://github.com/databridge-labs/databridge#getting-started) runs a complete SQLite-to-CSV pipeline on sample data. It needs Git, Python 3.12 and [uv](https://docs.astral.sh/uv/), but no database server or credentials.

## Repositories

| Repository | Contents |
| --- | --- |
| [databridge](https://github.com/databridge-labs/databridge) | Engine, connectors, CLI and Python SDK |
| [docs](https://github.com/databridge-labs/docs) | Documentation, architecture decisions and roadmap |
| [databridge-web](https://github.com/databridge-labs/databridge-web) | Project website |

## Contributing

Contributions are welcome. Start with the [contribution guidelines](https://github.com/databridge-labs/databridge/blob/main/CONTRIBUTING.md), or [open an issue](https://github.com/databridge-labs/databridge/issues) to report a bug or suggest a change. Please report vulnerabilities through the [security policy](https://github.com/databridge-labs/databridge/blob/main/SECURITY.md).

DataBridge is released under the [Apache License 2.0](https://github.com/databridge-labs/databridge/blob/main/LICENSE).
