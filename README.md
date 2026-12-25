# Team Availability Tracker

A responsive team dashboard for viewing eight fictional team members and changing their availability. Updates are saved to a local SQLite database, and the page only displays a change after the server confirms it.

## Built with
- Python and Flask
- SQLite
- HTML, CSS and JavaScript Fetch API

## Run it on your computer

Python 3.10 or newer is recommended.

### Windows (PowerShell)
```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python app.py
```

### macOS / Linux
```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python app.py
```

Open http://127.0.0.1:5000 in your browser. Keep the server terminal running.

## Run the API checker

Open a second terminal in this project folder and run:
```bash
python check_members.py
```
The checker toggles one member, confirms the saved value, checks invalid request bodies and a missing member, then restores the original value.

## API
| Method | Path | Purpose |
|---|---|---|
| GET | `/members` | Returns all team members |
| PATCH | `/members/<id>` | Saves `{"available": true}` or `{"available": false}` |

Invalid bodies return 400. Unknown member IDs return 404. The full contract is in [api_contract.md](api_contract.md).

## Test a failed save

PowerShell:
```powershell
$env:FAIL_PATCH = "1"
python app.py
```
Click an availability switch. The save should fail, the switch should return to its previous saved state, and an error should appear. To return to normal mode:
```powershell
Remove-Item Env:FAIL_PATCH
```
See [failure_testing.md](failure_testing.md) for offline and slow-network testing.

## Mobile testing
Use browser DevTools (F12) and enable the device toolbar. Test at 360 × 800 and 390 × 844, then check a tablet width. Follow [mobile_checklist.md](mobile_checklist.md).

## Project structure
```text
team-availability-tracker/
├── app.py
├── members.json
├── requirements.txt
├── check_members.py
├── api_contract.md
├── failure_testing.md
├── mobile_checklist.md
└── static/
    ├── index.html
    ├── app.js
    └── style.css
```

## What I learned
- Creating Flask GET and PATCH API routes.
- Validating JSON request bodies and returning suitable HTTP status codes.
- Saving data in SQLite and returning real JSON booleans.
- Using Fetch API to update the page without reloading.
- Restoring the last confirmed UI state when a save fails.
- Building a responsive card grid and accessible toggle controls.

## Screenshots
Add your own screenshots after running the app:
- `screenshots/desktop.png`
- `screenshots/phone.png`

## Credits
Starter materials and fictional sample team data: VirtualWorks Task 5. No external images or icons are used.
