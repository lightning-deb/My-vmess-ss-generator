================================================================================
PM Suite - Windows Proxy Generator & Manager
================================================================================

A native Windows desktop app for finding, testing, and managing proxy configs
(Shadowsocks, Trojan, VMess). Verifies every node through a real Xray tunnel,
ranks them by speed/ping, and can run a local plan website for sharing.

Originally built for Linux, ported to Windows. Runs as a standalone .exe.

================================================================================
WHAT'S IN THE FOLDER
================================================================================

dist/PMSuite/
├── PMSuite.exe          # Main application - double-click to run
├── .tools/
│   └── xray.exe         # Xray-core proxy engine (required)
├── pool.txt             # Paste your proxy links here (one per line)
├── plans.db             # SQLite database for plan website
├── admin_password.txt   # Admin password for plan website
├── admin_users.txt      # Admin usernames
└── public_url.txt       # Public tunnel URL (if using tunnel)

Keep the WHOLE dist/PMSuite/ folder together. Do not move PMSuite.exe alone.

================================================================================
QUICK START
================================================================================

1. Double-click PMSuite.exe

2. Paste your proxy links into the "Proxy Links" box, one per line:
   ss://YWVzLTEyOC1nY206c2hhZG93c29ja3M=@141.98.101.179:443#MyNode
   trojan://password@host:443?sni=www.apple.com#MyTrojan
   vmess://base64json#MyVMess

3. Click "Save Links"

4. Click "Connect Proxy" (or "Connect to fastest node")
   - The app tests every link through Xray
   - Picks the fastest working one
   - Turns on Windows system proxy automatically
   - Firefox, Chrome, and other apps will route through it

5. Click "Disconnect" when you're done

================================================================================
BUTTONS (FULL MODE)
================================================================================

1. Generate FAST @PMenterprise configs
   Tests nodes through Xray, keeps the fastest, ranks by speed + ping.

2. Generate BIG batch (speed ranked)
   Generates large batches of configs sorted by speed.

3. Use newest config folder for plans
   Points both plans at the most recently generated config folder.

4. Start plan website (port 8099)
   Launches a local dashboard at http://127.0.0.1:8099

5. Print access info
   Shows public URL, admin password, and subscription URLs.

Connect Proxy
   Starts Xray with your first saved node + enables system proxy.

Disconnect
   Stops Xray + disables system proxy.

================================================================================
BUILDING FROM SOURCE
================================================================================

Prerequisites:
- Python 3.10+ for Windows (check "Add to PATH" during install)
- PyInstaller: pip install pyinstaller
- Xray for Windows: download Xray-windows-64.zip from GitHub (XTLS/Xray-core)
  Extract xray.exe into the .tools/ folder next to this file

Build:
1. Open Command Prompt in the project folder
2. Run: build_exe.bat
3. Output: dist/PMSuite/PMSuite.exe

================================================================================
SECURITY WARNING
================================================================================

Public proxy nodes are shared and untrusted. The operators can see your
metadata (destination IPs, SNIs, timing). Never use public nodes for:

- Banking
- Email
- Logging into important accounts

Always use HTTPS. For anything serious, run your own VPS with Xray.

================================================================================
TROUBLESHOOTING
================================================================================

"PMSuite.exe not found"
  -> Run build_exe.bat first, or make sure you have the full dist/PMSuite/ folder

"xray.exe not found"
  -> Make sure .tools/xray.exe exists inside dist/PMSuite/

"No working nodes found"
  -> Your links may be dead. Try different proxy links.
  -> Your network may be too unstable. Increase timeout in the code.

Google/Firefox still blocked after Connect
  -> Make sure you clicked Connect AND Xray started (check the log).
  -> System proxy is set to 127.0.0.1:10808.

PyInstaller install fails
  -> Your network may block PyPI. You need internet to pip install pyinstaller.

Port 10808 already in use
  -> Close v2rayN or other proxy apps before running PM Suite.

================================================================================
FILES
================================================================================

pmsuite_gui.py   Main GUI source code (tkinter, built-in to Python)
app.py           Original Linux menu - wrapped by the GUI
bulkgen.py       Bulk @PMenterprise config generator
fastproxy.py     Fast proxy finder - tests nodes, ranks by speed
planpanel.py     Local plan website dashboard
qrmini.py        QR code encoder (stdlib only)
reality.py       VLESS + REALITY keypair generator
build_exe.bat    Builds the standalone .exe with PyInstaller
run_PMSuite_GUI.bat One-click launcher for the Python script

================================================================================
END
================================================================================
