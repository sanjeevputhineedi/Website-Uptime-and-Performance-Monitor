# Website Uptime and Performance Monitor

## Run
Requires Python 3.10 or newer. No third-party packages are needed.
Extract the ZIP, open this folder in VS Code, and run:

    python app.py

On macOS/Linux, use `python3` if needed. Open[ http://127.0.0.1:8766](https://website-uptime-and-performance-monitor-zucr.onrender.com/) in a browser. On Windows you can also double-click start.bat. Stop with Ctrl+C.

The application automatically creates monitor.sqlite3 beside the source file. Keep the backend running to collect live data. Monitoring starts collecting genuine measurements when the server runs. External websites may restrict requests or be unreachable from your network.

## Files
- app.py: HTTP backend, scheduler, analytics and SQLite database logic.
- frontend/index.html: dashboard markup.
- frontend/styles.css: responsive design and themes.
- frontend/app.js: UI logic, charts and API calls.
- start.bat / start.sh: convenience launchers.
- requirements.txt: no external dependencies.
- TEST_RESULTS.txt: automated self-test output.

## Demonstration
[Open Website status, run a check, explore analytics and incidents, compare websites, and export reports. PDF reports use browser print-to-PDF.](https://website-uptime-and-performance-monitor-zucr.onrender.com/)

## Testing
Run `python app.py --test`. These tests do not verify external connectivity or all browser interactions. This is a local educational application, not a hardened public deployment. Seven days of actual monitoring cannot be generated instantly.

https://website-uptime-and-performance-monitor-zucr.onrender.com/
