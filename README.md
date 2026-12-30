# Road Crash Hospitalisation Dashboard

An interactive data visualisation project created by Group 3 for **COS30045 – Data Visualisation** at Swinburne University of Technology. Explore Australian road crash hospitalisations from **2011 to 2021** through D3.js charts, shared filters, data tables and a glossary.

Repository: [COS30045-Data-Visualisation-Project](https://github.com/edwardisme1114/COS30045-Data-Visualisation-Project)

## Requirements

- **Node.js:** install an LTS version from [nodejs.org](https://nodejs.org/en/download).
- **A modern web browser:** Chrome, Edge, Firefox or Safari, with JavaScript enabled.
- **An internet connection:** the dashboard loads Australian state boundaries from `raw.githubusercontent.com` during startup. The CSV dataset and D3.js are included in the project, but the current dashboard still needs this external map file to finish loading.
- **Git**, if you choose to clone the repository. You can also download a ZIP without installing Git.

This project uses HTML, CSS and JavaScript with a small Node.js server. **No `npm install`, database setup, API key or build command is required.**

## Run locally

### 1. Download the project

**Option A: Clone with Git**

Open a terminal in the folder where you want to save the project and run:

```sh
git clone https://github.com/edwardisme1114/COS30045-Data-Visualisation-Project.git
cd COS30045-Data-Visualisation-Project
cd COS30045-Data-Visualisation-Project
```

The uploaded repository contains an inner project folder with the same name, so **both `cd` commands are intentional**. You should now be in the folder containing `server.mjs`, `package.json` and `index.html`.

**Option B: Download a ZIP**

1. Open the [GitHub repository](https://github.com/edwardisme1114/COS30045-Data-Visualisation-Project).
2. Select **Code → Download ZIP**.
3. Extract the ZIP completely.
4. Open the extracted folder, then open the inner `COS30045-Data-Visualisation-Project` folder containing `server.mjs`, `package.json` and `index.html`.
5. Open a terminal in that folder. In VS Code, open the folder and select **Terminal → New Terminal**.

If you already have the project locally, open a terminal in the folder containing `server.mjs` and continue with step 2.

### 2. Start the server

Check that Node.js is available:

```sh
node --version
```

Then start the application:

```sh
node server.mjs
```

The terminal should display:

```text
Local: http://127.0.0.1:8080
```

You can also use `npm start`, which runs the same server through `package.json`.

### 3. Open the dashboard

Visit **[http://127.0.0.1:8080](http://127.0.0.1:8080)** in your browser.

Keep the terminal running while using the dashboard. To stop the server, return to the terminal and press **Ctrl+C**. To start it again later, run `node server.mjs` from the project folder.

> Serve the project over HTTP. Opening `index.html` directly with a `file://` URL can prevent JavaScript modules and the CSV dataset from loading.

## Alternative: VS Code Live Server

If you already use the **Live Server** extension in VS Code:

1. Open the project folder containing `index.html` in VS Code.
2. Right-click `index.html` and select **Open with Live Server**.
3. Use the browser URL opened by the extension; its port may differ from `8080`.

Live Server provides its own HTTP server, so you do not need to run `node server.mjs` when using this option. Internet access is still required for the map data.

## If port 8080 is already in use

Choose another available port, such as `8082`.

**Windows PowerShell:**

```powershell
$env:PORT = '8082'
node server.mjs
```

**macOS / Linux:**

```sh
PORT=8082 node server.mjs
```

Then open **[http://127.0.0.1:8082](http://127.0.0.1:8082)**. The PowerShell setting remains active in that terminal session; use `Remove-Item Env:PORT` before the next launch to return to the default port.

## Using the dashboard

| Page | What you can explore |
| --- | --- |
| **Overview** | Annual hospitalisations, age groups, state/territory distribution and road-user distribution. |
| **Insights** | Road-user trends, age and road-user heatmap, counterparty treemap, hospital-burden scatterplot and First Nations status trends. |
| **Glossary** | Definitions and explanations of the measures, categories and data limitations. |
| **Expanded chart** | Use a chart's expand button to open a larger view. |

- Use the six filters for **year, remoteness, road user, sex, age group and counterparty**. Selections carry between dashboard pages.
- The default snapshot is **2021**. **Reset all** restores the default filters.
- Hover over chart marks, or focus them with the keyboard, to read details. Select interactive marks to explore linked groups.
- Use each chart's information button for an explanation and data table.
- Use the download button to export the national detail records matching the current filters.

Trend charts retain the full 2011–2021 period. The state/territory map uses annual state summaries and the selected year; demographic filters do not apply to it. The First Nations chart uses annual summaries across the full period and does not respond to demographic filters.

## Project structure

Paths below are relative to the **application folder** containing `server.mjs`.

| File or folder | Purpose |
| --- | --- |
| `index.html` | Overview page. |
| `insights.html` | Insights page. |
| `glossary.html` | Glossary page. |
| `chart.html` | Expanded chart page. |
| `css/styles.css` | Styling and responsive layouts. |
| `js/app.js` | Page setup, shared filters, data loading and downloads. |
| `js/charts.js` | D3 chart rendering and interactions. |
| `js/config.js` | Chart settings, categories and default filters. |
| `js/data.js` | CSV validation, filtering and aggregation. |
| `js/ui.js`, `js/glossary.js` | Shared interface components and glossary content. |
| `data/road_crash_master.csv` | Prepared hospitalisation dataset. |
| `vendor/d3.v7.9.0.min.js` | Bundled D3.js library. |
| `server.mjs` | Local HTTP server; defaults to port `8080`. |
| `package.json` | Project metadata and the `npm start` command. |

Keep these folders and files together when moving or downloading the application.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| `node` is not recognised or `command not found` | Install Node.js, reopen your terminal and check `node --version`. |
| `Cannot find module ... server.mjs` or npm cannot find `package.json` | Open the application folder. After cloning the current repository, enter both folders shown in step 1. |
| The browser cannot connect | Keep the server running and open the exact URL printed in the terminal. |
| `EADDRINUSE` | Follow the alternative-port instructions above. |
| The page says “The data could not be loaded” | Check your internet connection and access to `raw.githubusercontent.com`. Also confirm `data/road_crash_master.csv` is present, then reload. |
| Charts are blank after opening an HTML file | Use the Node.js server or Live Server and open an `http://` URL. |
| PowerShell blocks `npm.ps1` | Use `node server.mjs` directly; it does not require changing the PowerShell execution policy. |

## Data and acknowledgements

The dashboard uses hospitalisation data prepared in KNIME from [BITRE's hospitalised injury data](https://www.bitre.gov.au/resource/road-safety/hospitalised-injury), drawing on the AIHW National Hospital Morbidity Database. Australian state boundaries are loaded from [rowanhogan/australian-states](https://github.com/rowanhogan/australian-states).

National detail, state summaries and First Nations summaries represent different levels of aggregation and should not be added together. The dashboard reports counts, shares and bed-day ratios; population denominators are not included. See the glossary and chart information panels for interpretation notes.

The interface and charts use D3.js 7.9.0. OpenAI Codex assisted with implementation and checks, as acknowledged in the source code.
