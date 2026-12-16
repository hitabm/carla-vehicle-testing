# CARLA Vehicle Testing

Tools for testing autonomous vehicle control in [CARLA](https://carla.org/) with custom behavior profiles, weather, traffic, maps, collision tracking, and automated scenario generation.

The main entry point, `examples/control_vehicle.py`, starts an ego vehicle, assigns it a destination, and runs a CARLA navigation agent in synchronous or asynchronous mode. `ga_test.py` uses PyGAD to generate and run repeated speed, map, traffic, and weather scenarios.

## Features

- Custom vehicle control with cautious, normal, aggressive, and custom behavior profiles
- Built-in and OpenDRIVE map loading
- Five bundled racing maps in OSM and XODR formats
- Configurable traffic density, vehicle blueprint filters, weather, and vehicle lights
- Collision and lane-invasion sensor support
- Basic and behavior agents
- Synchronous simulation mode
- PyGAD-based scenario generation and CSV result logging
- VS Code launch configurations for the vehicle client and GA runner

## Repository layout

```text
carla/                  Local navigation-agent modules
examples/control_vehicle.py
                         Main vehicle-testing client
ga_test.py              PyGAD scenario runner
maps/                   Bundled OSM/XODR racing maps
scenario_runner/        CARLA Scenario Runner sources
util/                   Map, sensor, physics, and benchmark utilities
requirements.txt        Python dependencies
```

## Requirements

- CARLA Simulator **0.9.12**
- Python **3.7** (the original project and pinned dependencies target this version)
- PIP
- A machine that meets [CARLA's hardware requirements](https://carla.readthedocs.io/en/0.9.12/)
- Windows is required by `ga_test.py` as written because it uses Windows process APIs

The GA runner is not limited to Windows for the core vehicle client, but the included process-management code uses `CREATE_NEW_PROCESS_GROUP` and `CTRL_BREAK_EVENT`.

## Installation

1. Download and extract the [CARLA 0.9.12 release](https://github.com/carla-simulator/carla/releases/tag/0.9.12).

2. Clone this repository:

   ```bash
   git clone https://github.com/hitabm/carla-vehicle-testing.git
   cd carla-vehicle-testing
   ```

3. Create and activate a Python 3.7 virtual environment:

   ```bash
   python3.7 -m venv .venv
   ```

   Windows:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   Linux/macOS:

   ```bash
   source .venv/bin/activate
   ```

4. Install the Python dependencies:

   ```bash
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```

The `carla==0.9.12` package must match the running CARLA server. Do not mix client and server versions.

## Start the simulator

Start the CARLA server first. On Windows, this is normally:

```powershell
CarlaUE4.exe
```

Or use the packaged executable name for the CARLA 0.9.12 distribution you downloaded.

Before running a client, verify that the server is reachable:

```bash
python util/test_connection.py
```

To list available maps and weather presets:

```bash
python examples/control_vehicle.py --list --start 0,0,3,0 --end 0,0,3
```

## Run the vehicle client

Run a scenario from the repository root:

```bash
python examples/control_vehicle.py \
  --sync \
  --filter vehicle.tesla.model3 \
  --speed 120 \
  --behavior custom \
  --xodr-path maps/suzuka_circuit.xodr \
  --number-of-vehicles 30 \
  --weather ClearNight \
  --car-lights-on \
  --start "948.8,-993.8,3,-157.4" \
  --end "1016.4,-989,3"
```

The client continues until the agent reaches the destination. Use `Ctrl+C` to stop it, or close the Pygame window.

View all command-line options:

```bash
python examples/control_vehicle.py --help
```

### Common options

| Option | Description | Default |
|---|---|---|
| `--host H` | CARLA server IP address | `127.0.0.1` |
| `--port P` | CARLA RPC port | `2000` |
| `--sync` | Run CARLA and the client in synchronous mode | Disabled |
| `--filter PATTERN` | Ego vehicle blueprint filter | `vehicle.*` |
| `--agent {Behavior,Basic}` | Navigation agent implementation | `Behavior` |
| `--behavior {cautious,normal,aggressive,custom}` | Behavior agent profile | `normal` |
| `--speed S` | Requested speed for custom behavior, in km/h | `30` |
| `--map NAME` | Load a named CARLA map | None |
| `--xodr-path FILE` | Generate a world from an OpenDRIVE file | None |
| `--osm-path FILE` | Generate a world from an OpenStreetMap file | None |
| `--number-of-vehicles N` | Number of traffic vehicles | `30` |
| `--weather PRESET` | CARLA weather preset | None |
| `--car-lights-on` | Enable the ego vehicle's lights | Disabled |
| `--start x,y,z,yaw` | Ego vehicle spawn point | Required |
| `--end x,y,z` | Navigation destination | Required |
| `--filterv PATTERN` | Traffic vehicle blueprint filter | `vehicle.*` |
| `--generationv {1,2,All}` | Restrict traffic vehicle generations | `All` |

For a complete option list, use `--help`; for server-provided map and weather names, use `--list`.

## Bundled maps

The repository includes XODR and OSM versions of these racing maps:

- Bahrain International Circuit
- Indianapolis Motor Speedway
- Motorsport Arena Oschersleben
- Shanghai International Circuit
- Suzuka Circuit

Load a bundled OpenDRIVE map with `--xodr-path`:

```bash
python examples/control_vehicle.py \
  --sync \
  --xodr-path maps/bahrain_international_circuit.xodr \
  --start "669.7,-92.7,3,242" \
  --end "1044.9,-1741.3,3"
```

Coordinates in XODR worlds are map-specific. Update `--start` and `--end` when changing maps.

## Automated GA scenarios

The included `ga_test.py` runner evolves combinations of:

- Requested speed
- One of five bundled maps
- Number of traffic vehicles
- Weather preset

Run it from the repository root on Windows:

```powershell
python ga_test.py
```

The runner invokes `examples/control_vehicle.py` for each scenario and writes timestamped scenario results to `scenarios_YYYYMMDD_HHMMSS.csv`. Population and fitness data are appended to `populations.csv`.

Both CSV filenames are created relative to the repository root. CSV files are intentionally ignored by Git.

## VS Code

The `.vscode/launch.json` file provides launch configurations for:

- `Python: control_vehicle.py`, using the Suzuka example
- `Python: ga_test.py`

Open the repository in VS Code, select a configuration, and press `F5`.

## Troubleshooting

**`ModuleNotFoundError: No module named carla`**

Install the matching CARLA package and verify that the virtual environment is active:

```bash
python -m pip install carla==0.9.12
```

**The client cannot connect to the server**

- Start the CARLA server before the client.
- Confirm the default RPC port is `2000`.
- For a remote server, pass `--host SERVER_IP`.
- Check firewall rules for the host and port.

**The map file is not found**

Run commands from the repository root and use paths relative to that directory, for example `--xodr-path maps/suzuka_circuit.xodr`.

**Synchronous mode does not start cleanly**

Stop existing clients, restart the CARLA server, and rerun the scenario. Synchronous settings are reset in the client's cleanup path.

**The Pygame window cannot start**

Verify Pygame is installed and use a desktop session with display support. On Linux, the virtual environment and display must have access to Pygame/OpenGL dependencies.

**Dependency installation fails on a modern Python**

This repository targets Python 3.7 and includes pinned legacy packages such as NumPy 1.18.4 and OpenCV 4.2.0.32. Use Python 3.7 and a compatible 64-bit operating system rather than unconstrained newer versions.

## Contributing

Contributions are welcome. Keep changes focused, preserve the CARLA 0.9.12 API where possible, and document new command-line options or maps.

## License

This project is licensed under the [MIT License](LICENSE).
