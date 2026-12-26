# TARS CAN monitor

Watch CAN frames arrive, compare two captures by arbitration ID, and decode signals with a DBC file. Start with the included log to check the decoder without connecting an adapter.

[Sample data](templates/sample_candump.txt) · [Capture checklist](docs/PASSIVE_CAPTURE_CHECKLIST.md) · [TARS desktop](https://github.com/RobertSloan22/TARS-Automotive-Repair-Specialist) · [TARS on YouTube](https://www.youtube.com/@RobertSloan-kd6jo)

![CANsniffer Monitor shows 15 sample frames, the eight distinct CAN IDs and a count for each ID](docs/images/monitor.png)

*The monitor is displaying synthetic frames. The left pane lists the newest frames first. The right pane counts how often each ID appears.*

## Decode your first two frames

Use Python 3.11 or newer. Run these commands from the repository root in Windows PowerShell.

```powershell
.\scripts\install_python_tools.ps1
.\.venv\Scripts\python.exe scripts/decode_sample.py templates/minimal_example.dbc templates/sample_candump.txt
```

<details>
<summary>macOS and Linux</summary>

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python scripts/decode_sample.py templates/minimal_example.dbc templates/sample_candump.txt
```

</details>

Both frames have ID `0x123`. The [example DBC](templates/minimal_example.dbc) calls the first byte `AliveCounter`. It changes from `2A` to `2B`, so you should see `ExampleMsg.AliveCounter` go from **42 to 43**. Use a DBC that matches your vehicle when working with your own logs.

## Choose a capture method

| Equipment | Where to start |
| --- | --- |
| PEAK PCAN-USB on Windows | Install [PCAN-Basic](docs/RUN_ON_WINDOWS.md) and run the local monitor below. |
| Pibiger SavvyCAN-FD | Follow the [SavvyCAN setup guide](docs/SETUP_WINDOWS.md) and export a compatible text log for the Python scripts. |
| SocketCAN on Linux | Use the [Linux capture guide](docs/LINUX_SOCKETCAN_TOOLS.md) to record a candump log. |

### Run the PCAN monitor

Only capture on a vehicle or bench you have permission to use. Review the [passive capture checklist](docs/PASSIVE_CAPTURE_CHECKLIST.md) first. The live monitor requires a PEAK adapter and its driver.

```powershell
.\.venv\Scripts\python.exe -m flask --app web.app run --host 127.0.0.1 --port 8000
```

Open [the monitor](http://127.0.0.1:8000), select the channel and bitrate for your setup, and leave **Listen-only** checked. Choose **Start**, then **Stop** and **Save session to captures/**. Review saved text files for identifying data before sharing them.

## Compare two captures

Record equal time windows and change one condition between them. Note the conditions in the [capture matrix](templates/capture_matrix.csv). Run the following command in your Python environment with the two filenames you saved.

```sh
python scripts/compare_id_activity.py captures/baseline.txt captures/stimulus.txt
```

The script ranks IDs by the absolute change in frame count. An ID can carry different data at a constant rate, so compare payloads too. Treat a change as a lead until you can reproduce it. The [mapping workflow](docs/ECU_MAPPING_WORKFLOW.md) and [validation guide](docs/VALIDATION_AND_GUARDRAILS.md) explain how to document the evidence.
