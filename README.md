# GreenShift: Carbon-Aware Cloud Energy Scheduler

GreenShift is a demonstration prototype for carbon-aware scheduling of delay-tolerant batch work. It compares a grid-carbon signal with a configurable threshold, holds queued work when the signal is high, and makes eligible jobs available for simulated or Kubernetes dispatch. The local dashboard can use Electricity Maps data and PowerJoular host-power readings.

## Project description

GreenShift is a carbon-aware scheduler demo queuing delay-tolerant jobs whenever grid intensity exceeds its set threshold. It uses Electricity Maps data, PowerJoular host readings, a dashboard, and Kubernetes Job dispatch. A simulated green-shift scenario shows lower-carbon scheduling; per-job energy is modeled, and running workloads are not migrated.

## Features

- Carbon threshold policy for queued, delay-tolerant batch jobs.
- A critical service represented as already running and bypassing the modeled batch gate.
- Deterministic simulated grid and renewable profiles for a repeatable green-shift demonstration.
- Optional live grid carbon-intensity and renewable-share data for the configured Electricity Maps zone.
- Optional PowerJoular readings for total power on the local host.
- Dashboard showing grid signal, queue state, policy decisions, estimated energy/emissions, and Kubernetes status.
- Optional dispatch of a fixed allowlist of short BusyBox Jobs to a connected Kubernetes cluster.
- Kubernetes job-state polling and a view for container output.
- A printable architecture poster in `poster.html`.

## Important boundaries

GreenShift is a local demonstration, not a production scheduler. It does not forecast future grid conditions, optimize an entire schedule, or migrate running work between nodes or regions. The green-shift solar/wind ramp is simulated. PowerJoular measures whole-host power; per-job kW values are modeled and are not container measurements. Avoided-emissions totals compare against a fixed reference factor and are educational estimates, not audited reductions.

**Kubernetes mode creates real Jobs** in the connected cluster, in the `greenshift` namespace by default. The backend uses a fixed list of demo job IDs and a fixed BusyBox image/command set. Completed jobs are not deleted by the dashboard's Reset demo action; the Kubernetes Job manifest sets a one-hour TTL after completion. Use the simulation mode when you do not want to create cluster workloads.

## Requirements

- Python 3.10 or newer recommended. The server uses the Python standard library; no Python package installation is required.
- Windows is the documented/demo environment.
- Optional live grid data: Electricity Maps API key and internet access.
- Optional power telemetry: PowerJoular for Windows, with supported host sensors and permissions.
- Optional real Kubernetes execution: Docker Desktop Kubernetes or another reachable cluster, `kubectl` available on PATH or in a standard Docker Desktop location, at least one Ready node, and permission to create/read Jobs and namespaces.

The server binds to `127.0.0.1` on port `8766` by default. It is intended for local use.

## Start the dashboard

Extract the project ZIP to a folder, open PowerShell there, and start the server:

```powershell
cd C:\path\to\greenshift-carbon-aware-scheduler
py -3 .\server.py
```

If `py` is unavailable, use:

```powershell
python .\server.py
```

If no Electricity Maps key is configured through the environment, the server prompts for one with hidden input. The key is held in server memory and is not written to disk. To start without live data, press Enter at the prompt; simulation remains available.

Open the dashboard at:

```text
http://127.0.0.1:8766
```

To print or save the poster, open `poster.html` directly in a browser and print in landscape.

### Optional environment variables

Set these before starting the server if you need to override defaults:

| Variable | Default | Purpose |
|---|---|---|
| `GREENSHIFT_PORT` | `8766` | Local HTTP server port |
| `ELECTRICITY_MAPS_ZONE` | `IN` | Electricity Maps zone |
| `ELECTRICITY_MAPS_API_KEY` | Prompted if unset | API key; avoid putting secrets in shell history |
| `POWERJOULAR_EXE` | Auto-detected | Full path to `powerjoular.exe` |
| `POWERJOULAR_OUTPUT` | Auto-selected | PowerJoular CSV output path |
| `POWERJOULAR_FILE` | None | Alternate existing PowerJoular CSV path |
| `GREENSHIFT_NAMESPACE` | `greenshift` | Kubernetes namespace used for demo Jobs |

For example:

```powershell
$env:POWERJOULAR_EXE = 'C:\Tools\PowerJoular\powerjoular.exe'
$env:POWERJOULAR_OUTPUT = "$env:TEMP\greenshift-power.csv"
$env:GREENSHIFT_NAMESPACE = 'greenshift'
py -3 .\server.py
```

## Run a demonstration

1. Start the server and open the dashboard.
2. Choose the simulation mode to show the repeatable grid profile. Set a batch threshold (the default is 250 gCO₂e/kWh).
3. Click **Trigger green shift** to start the simulated renewable increase and lower-carbon window. Observe queued jobs become eligible as the simulated signal crosses the threshold.
4. To show live regional data, switch to live IN data. The server fetches the configured zone's current signal; the dashboard refreshes it about once per minute. Live data is a current regional value, not a forecast.
5. Optionally connect Kubernetes. Once connected, eligible demo jobs are submitted to the configured namespace and their states are polled. Use **View output** to inspect job logs.

The live grid mode and the simulated green-shift scenario are separate: the scenario is synthetic and exists for a repeatable demonstration. The simulated avoided-emissions calculation uses a fixed 650 gCO₂e/kWh reference.

## PowerJoular telemetry

The server attempts to start PowerJoular if it finds the executable through `POWERJOULAR_EXE`, PATH, or known Windows locations. It writes readings to the configured output file and reads the latest sample. When telemetry is not configured or a sample is missing/stale, the dashboard labels this state instead of treating it as a current measurement.

To verify the local server's reading, use another PowerShell terminal:

```powershell
Invoke-RestMethod http://127.0.0.1:8766/api/power | Format-List
```

A valid response should include a numeric `watts`, a recent `measuredAt`, and `source: PowerJoular host total`. This is total power for the host and does not isolate Kubernetes containers or remote cloud machines.

## Kubernetes integration

The dashboard connects to the current `kubectl` context and checks for Ready nodes. It creates a namespace if needed, then dispatches only known demo job IDs as Kubernetes Jobs using `busybox:1.36.1`. The jobs have bounded runtime, no automatic retries, modest resource requests/limits, and a one-hour TTL after completion.

Check the active context and nodes before enabling Kubernetes mode:

```powershell
kubectl config current-context
kubectl get nodes
```

The namespace is `greenshift` by default. Set `GREENSHIFT_NAMESPACE` before launching the server to use a different namespace. The cluster must be reachable and have permission to create namespaces and Jobs, list Jobs, and read the demo Job logs. Registry access may be needed to pull BusyBox if it is not already cached.

## API endpoints

| Method and path | Purpose |
|---|---|
| `GET /` | Dashboard page |
| `GET /api/live` | Current Electricity Maps signal for the configured zone |
| `GET /api/power` | Latest PowerJoular reading/status |
| `GET /api/kubernetes/status` | Current context, node readiness, and namespace Jobs |
| `GET /api/kubernetes/logs?name=...` | Logs for an allowlisted GreenShift Job name |
| `POST /api/kubernetes/dispatch` | Submit an allowlisted demo job by ID |

## Project files

| File | Purpose |
|---|---|
| `server.py` | Local HTTP server, Electricity Maps adapter, PowerJoular process/CSV reader, and Kubernetes adapter. |
| `carbon_scheduler.html` | Dashboard UI and deterministic scheduler simulation. |
| `poster.html` | Print-ready architecture and evaluation poster. |
| `README.md` | Project setup and demonstration notes. |

## Troubleshooting

**Dashboard does not load**

- Confirm the server terminal is still running and shows the dashboard URL.
- Open `http://127.0.0.1:8766` on the same computer.
- If the port is occupied, stop the older server or set `GREENSHIFT_PORT` before starting this one.

**Electricity Maps data is unavailable**

- Check the API key and configured zone.
- Check internet access and the server/dashboard error status.
- Simulation mode remains available when the live API cannot be reached. The live signal may include provider-estimated values and does not represent a forward forecast.

**Power readings are missing or stale**

- Confirm the executable path and CSV path are valid and writable.
- Check hardware/backend support and permissions.
- Use `/api/power` to inspect the latest status. The dashboard labels missing or stale input rather than claiming it is measured.

**Kubernetes cannot connect or dispatch**

- Confirm the intended context is current and the cluster is running.
- Check `kubectl get nodes` and ensure at least one node is Ready.
- Confirm permissions for namespace and Job operations, and check registry access for the BusyBox image.

**A job remains queued**

- In simulation, check the displayed carbon intensity against the configured threshold.
- In Kubernetes mode, inspect the event stream and Kubernetes status for dispatch errors.
- The prototype has no deadline or maximum-wait policy, so a batch job can remain queued indefinitely if the threshold is never reached.

## References

- [Electricity Maps carbon-intensity API](https://app.electricitymaps.com/docs/reference/carbon-intensity/latest)
- [PowerJoular project](https://github.com/joular/powerjoular)
