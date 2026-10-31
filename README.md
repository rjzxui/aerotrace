# AeroTrace

AeroTrace is a flight recorder and analysis dashboard for Microsoft Flight Simulator.

It records flight data and lets you review your route, altitude, speed, flight timeline and other telemetry after landing.

## Features

- Live flight tracking
- Interactive route map
- Altitude, airspeed and vertical speed charts
- Flight history
- Post-flight reports
- Flight replay
- SQLite storage
- Demo mode with sample flight data
- Optional SimConnect integration

## Requirements

- Node.js 20.9+
- Python 3.11+
- Windows 64-bit (for MSFS recording)
- Microsoft Flight Simulator (for real flight recording)

Demo mode does not require MSFS.

## Installation

Clone the repository:

```bash
git clone <repository-url>
cd AeroTrace
```

Install dependencies:

```bash
npm install
python -m venv .venv
```

Activate the Python environment:

```powershell
.venv\Scripts\Activate.ps1
```

Install Python dependencies:

```bash
pip install -r requirements.txt
```

Start the connector:

```bash
npm run connector
```

Open another terminal and start the dashboard:

```bash
npm run dev
```

Open http://127.0.0.1:3000.

## Recording a flight

**Demo mode**

1. Open the recorder.
2. Select DEMO.
3. Click Start Demo Flight.
4. Finish the flight to generate a report.

Demo flights use generated data. They are not connected to MSFS.

**Microsoft Flight Simulator**

Install the optional SimConnect dependency:

```bash
pip install -r requirements-msfs.txt
```

Then:

1. Start Microsoft Flight Simulator.
2. Run the AeroTrace connector.
3. Select MSFS in the dashboard.
4. Wait for the simulator connection.
5. Start recording.

AeroTrace saves recorded sessions locally using SQLite.

## Tech Stack

- Next.js
- TypeScript
- Python
- FastAPI
- MapLibre GL
- SQLite
- WebSockets
- SimConnect

## Development

```bash
npm run dev
npm run build
npm run lint
npm run test:frontend
npm run test:connector
```

## Notes

- Demo data and real simulator data are kept separate.
- Real flight recording currently requires Windows and Microsoft Flight Simulator.
- The SimConnect integration has not yet been verified against a live simulator.
- Flight data is stored locally.
