# OBD Live

Live ELM327 OBD-II dashboard that runs in Chrome on Android (or desktop Chrome). No app, no server.

Open the GitHub Pages link in Chrome, tap **Connect classic BT** and pick your paired `OBDII` adapter. BLE adapters use **Connect BLE**. **Demo** previews it with simulated data.

Reads: every supported Mode 01 PID (decoded, raw bytes for the rest), stored/pending/permanent DTCs, freeze frame, readiness monitors, Mode 06 test results (CAN), VIN, calibration IDs, CVN, ECU name, adapter voltage and protocol. Records to CSV, exports a full JSON snapshot, and shows every command and reply in the Raw tab. Read-only: it never clears codes.
