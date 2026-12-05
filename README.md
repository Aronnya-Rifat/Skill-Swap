# Nabil Paribahan Route Scraper

A Python scraper that turns public bus schedules into structured JSON. It discovers routes on the Nabil Paribahan website and collects available trips, coach numbers, fares, and boarding and dropping points.

## How it works

1. Requests and lxml collect route links from the operator's website.
2. Selenium loads each schedule in Chrome and reads the boarding and dropping points from the trip dialogs. If the current schedule has no trips, the script tries the next-day view.
3. The script saves an accumulating checkpoint after each processed route and writes a final JSON file when the run completes.

The pipeline is implemented in [main.py](main.py). It retries failed page loads and depends on the live website's markup and availability.

## Run locally

Install Python 3 and Google Chrome. Selenium uses Chrome WebDriver to load the schedules. If automatic driver setup fails, install a compatible ChromeDriver and add it to your `PATH`.

Clone this repository, open its root, and create a virtual environment.

```sh
python -m venv .venv
```

Activate it with `source .venv/bin/activate` on macOS or Linux, or `.\.venv\Scripts\Activate.ps1` in PowerShell. Install dependencies using the filename committed in this repository.

```sh
python -m pip install -r requirements.txt.txt
python main.py
```

Run the scraper only where you have permission to access and collect the source data.

## Output

The script writes two files in the directory where you run it.

| File | Contents |
| --- | --- |
| `nabil_trips.json` | The final list of trip records |
| `nabil_checkpoint.json` | The records collected through the most recently processed route |

The checkpoint is a partial export you can inspect if a run stops. A new run starts from the beginning and overwrites the output files it writes.

### Example output

This sample illustrates the shape of the data using fictional trip details.

```json
[
  {
    "URL": "https://example.com/routes/dhaka-panchagarh",
    "Operator": "Nabil Paribahan",
    "Bus Type": "AC",
    "Route": "Dhaka to Panchagarh",
    "Coach": "37",
    "Starting Point": "Gabtoli",
    "Ending Point": "Panchagarh",
    "Fare": "1200",
    "Boarding Points": ["Gabtoli", "Kallyanpur"],
    "Dropping Points": ["Panchagarh"]
  }
]
```

Missing fares can appear as `null`, and boarding or dropping point lists can be empty. Inspect the output before using it as a timetable or dataset.
