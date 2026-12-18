# PID-LAND Client

**A Python command-line client for discovering, retrieving and working with seismological waveform data identified through Persistent Identifiers (PIDs).**

PID-LAND Client provides a simple interface to retrieve waveform datasets identified by DOI or Handle PIDs and exposed through PID-LAND resolvers.

It supports asynchronous downloads, temporal sub-slicing, RO-Crate manifest handling, and optional conversion from miniSEED to SAC format.

## Features

- **PID-based data retrieval** — download waveform datasets identified by DOI or Handle.
- **Asynchronous downloads** — retrieve multiple waveform files concurrently.
- **miniSEED support** — download waveform data in miniSEED format.
- **SDS organization** — store downloaded files following the SeisComP Data Structure.
- **SAC conversion** — optionally convert miniSEED files into SAC format.
- **Temporal sub-slicing** — retrieve waveform data for specific time windows.
- **RO-Crate support** — retrieve and reuse dataset manifests independently of the download process.
- **Waveform visualization** — plot miniSEED and SAC files.

## Installation

### From PyPI

```bash
python -m pip install pidland-client
```

### From GitHub

To install the latest development version directly from the repository:

```bash
git clone https://github.com/INGV/pid-land-client.git
cd pid-land-client
python -m pip install .
```

### Requirements

- Python >= 3.9
- pip

The required Python dependencies are installed automatically.

## Command-line tools

PID-LAND Client provides two command-line utilities:

| Command | Description |
|---|---|
| `pidland-fetch` | Retrieve waveform datasets and manage RO-Crate manifests |
| `pidland-plot` | Visualize miniSEED and SAC waveform files |

To display the available options:

```bash
pidland-fetch --help
pidland-plot --help
```

## Downloading waveform data

### Basic download (miniSEED)

Retrieve a dataset using its DOI or Handle URL:

```bash
pidland-fetch "<DOI or Handle URL>"
```

Downloaded files are stored in the local SDS directory.

### Download with SAC conversion

To download waveform data and convert the resulting miniSEED files into SAC format:

```bash
pidland-fetch "<DOI or Handle URL>" --sac
```

By default, SAC files are merged into continuous daily traces.

### Download with raw SAC conversion

To generate one SAC file for each original trace segment, without merging:

```bash
pidland-fetch "<DOI or Handle URL>" --sac --raw
```

## Exa## Example

The following examples show how PID-LAND Client retrieves a PID-defined dataset through the PID-LAND resolver.

PID-LAND supports Persistent Identifiers (PIDs) based on the Handle System, including both native Handle identifiers and DOIs.

The two identifier forms are interchangeable: the same dataset can be accessed using either its Handle URL or its DOI URL.

### Using a Handle

```bash
pidland-fetch "https://hdl.handle.net/11099/wf-select?urlappend=?q=/net/IV/sta/AC??/loc//cha/H??/start/2024-04-08/end/2024-04-10/asof/2025-01-01" --sac
```

### Using a DOI

```bash
pidland-fetch "https://doi.org/<DOI-prefix>/<DOI-suffix>?urlappend=?q=..." --sac
```

Both URLs resolve to the same PID-defined dataset and provide access to the corresponding RO-Crate manifest and waveform data.
## Temporal sub-slicing

PID-LAND supports server-side temporal sub-slicing.

When a query includes time information, the resolver automatically applies a daily slicing strategy.

For example, consider the following time interval:

```text
start=2024-04-09T10:00:00
end=2024-04-11T10:10:00
```

The requested interval is interpreted as:

```text
2024-04-09 → 10:00–10:10
2024-04-10 → 10:00–10:10
2024-04-11 → 10:00–10:10
```

Each day is sliced independently, and only waveform data matching the requested time window are returned.

### Example

```bash
pidland-fetch "https://hdl.handle.net/11099/wf-select?urlappend=?q=/net/IV/sta/AC??/loc//cha/H??/start/2024-04-09T10:00:00/end/2024-04-11T10:10:00/asof/2025-01-01"
```

### Slicing behavior

- Slicing is performed **server-side** by the PID-LAND resolver.
- Only data overlapping the requested time window are returned.
- The client retrieves the already sliced miniSEED files.
- No additional temporal post-processing is required on the client side.

### Notes

- If only dates are provided, without time information, full-day data are returned.
- If time information is provided, slicing is applied independently for each day.
- Output files contain only the data corresponding to the requested time window.

## RO-Crate manifest handling

PID-LAND Client supports workflows that separate dataset discovery from waveform data retrieval.

The client can retrieve and save the RO-Crate manifest associated with a PID-defined dataset, allowing the download to be performed later or on another machine.

### Available options

| Option | Description |
|---|---|
| `--manifest-only` | Retrieve and save the RO-Crate manifest without downloading waveform data. |
| `--manifest-out <file>` | Specify the output filename for the manifest. Default: `manifest.json`. |
| `--from-manifest <file>` | Load a previously saved manifest and download the corresponding data without querying the resolver again. |

### Example workflow

**Step 1 — Retrieve the manifest**

```bash
pidland-fetch "<DOI or Handle URL>" --manifest-only --manifest-out myquery.json
```

**Step 2 — Download the waveform data**

```bash
pidland-fetch --from-manifest myquery.json
```

The second step can be executed later, on another machine, or as part of an automated workflow.

### Batch processing

Previously saved manifests can also be processed in batch:

```bash
for m in manifests/*.json; do
    pidland-fetch --from-manifest "$m"
done
```

### Why use manifests?

This approach provides several benefits:

- **Reproducibility** — the same manifest can be reused to retrieve the corresponding dataset.
- **Batch processing** — multiple manifests can be processed automatically.
- **Separation of concerns** — dataset discovery and data retrieval can take place at different times.
- **Offline preparation** — manifests can be collected in advance and used later without repeating the discovery request.

This workflow supports FAIR-oriented data access by making dataset identification and retrieval more transparent and reusable.

## Output structure

Downloaded waveform files are organized following the SDS (SeisComP Data Structure).

The default output directory is `./SDS`.

Example:

```text
SDS/
└── YEAR/
    └── NET/
        └── STA/
            └── CHA.D/
                ├── IV.STA..CHA.D.YEAR.DAY    (miniSEED)
                └── NET.STA.CHA.YEAR.DAY.SAC  (optional)
```

## Waveform visualization

PID-LAND Client includes a dedicated utility to visualize waveform files.

### Usage

```bash
pidland-plot waveform.mseed
```

The command supports both miniSEED and SAC files.

Waveform plotting is performed using ObsPy.

## Download options

The `pidland-fetch` command supports the following options:

| Option | Description |
|---|---|
| `--sac` | Enable SAC conversion. |
| `--raw` | Generate one SAC file per trace, without merging. |
| `--concurrent <N>` | Set the maximum number of concurrent downloads. Default: 5. |
| `--manifest-only` | Retrieve only the RO-Crate manifest. |
| `--from-manifest <file>` | Download data using a previously saved manifest. |
| `--manifest-out <file>` | Specify the output filename for the manifest. |
| `--info` | Display package information. |
| `--help` | Display command-line help. |

## WF-Select query syntax

The `wf-select` PID-defined dataset supports wildcard queries using the `?` character.

### Supported wildcards

The `?` character matches a single character and can be used in:

- Station codes (`sta`)
- Channel codes (`cha`)

### Examples

**Exact match**

```text
/net/IV/sta/ACER/cha/HNE/
```

**Station wildcard**

```text
/net/IV/sta/AC??/cha/HNE/
```

**Channel wildcard**

```text
/net/IV/sta/ACER/cha/H??/
```

### Performance considerations

Wildcard queries can significantly affect query performance.

Recommended practices:

- Keep wildcards at the end of the string whenever possible.
- Use as few wildcards as possible.
- Avoid leading wildcards.

For example:

**Recommended**

```text
sta=AC??
```

**Avoid**

```text
sta=?G??
```

### Best practices

- Always specify the network (`net`).
- Use precise station codes whenever possible.
- Limit time ranges using `start` and `end`.
- Avoid unnecessarily broad wildcard queries.

### Full query example

```text
https://hdl.handle.net/11099/wf-select?urlappend=?q=/net/IV/sta/AC??/loc//cha/H??/start/2024-04-08/end/2024-04-10/asof/2025-01-01
```

## SAC conversion notes

- SAC conversion is performed using ObsPy.
- By default, SAC files are merged into continuous daily traces.
- The `--raw` option produces one SAC file for each original trace segment.
- SAC output quality depends on the availability and quality of the associated metadata.
- Merging uses `fill_value='interpolate'`.

## Dependencies

The following dependencies are installed automatically:

- [aiohttp](https://docs.aiohttp.org/)
- [aiofiles](https://github.com/Tinche/aiofiles)
- [ObsPy](https://github.com/obspy/obspy)

## Updating

To upgrade to the latest published version:

```bash
python -m pip install --upgrade pidland-client
```

## Troubleshooting

If an installation problem occurs, first make sure pip is up to date:

```bash
python -m pip install --upgrade pip
```

If necessary, reinstall the package:

```bash
python -m pip uninstall pidland-client
python -m pip install --no-cache-dir pidland-client
```

## Source code and issue tracking

- **Source code:** https://github.com/INGV/pid-land-client
- **Issue tracking:** https://github.com/INGV/pid-land-client/issues
- **Documentation:** https://eida.ingv.it/en/get-data/pidland-cli

## Authors

- Massimo Fares — INGV
- ONT-INGV-EIDA Team

## License

PID-LAND Client is distributed under the **GNU General Public License v3.0 or later (GPL-3.0-or-later)**.

See the [LICENSE](LICENSE) file for the complete license text.