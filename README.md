# Route Optimization Agent (n8n)

A powerful n8n workflow designed to automate route calculation and distance optimization using Google Sheets and the OpenRouteService API. This project takes source and destination addresses from a spreadsheet, calculates the geocoordinates, distance, and travel time, and updates the results back into the sheet.

## 🚀 Overview

This workflow is ideal for logistics, delivery tracking, or any scenario where you need to calculate route metrics for multiple location pairs at scale.

### Key Features
- **Automated Geocoding**: Converts text addresses into latitude/longitude coordinates.
- **Route Calculation**: Fetches accurate driving distance (km) and duration (min) using OpenRouteService.
- **Google Sheets Integration**: Seamlessly reads input data and writes back results.
- **Batch Processing**: Handles multiple rows efficiently using a loop mechanism.

## 🛠️ Project Structure

```text
.
├── workflow/
│   └── Route Calculation.json    # The core n8n workflow file
├── images/
│   ├── workflow.png              # Screenshot of the n8n workflow 
│   ├── input.png                 # Example of input data structure
│   └── output.png                # Example of processed output
└── README.md
```

## 📸 Workflow Preview

![Workflow](images/workflow.png)

## 📋 Prerequisites

To use this workflow, you will need:
1.  **n8n instance**: A running n8n installation (Desktop or Cloud).
2.  **OpenRouteService API Key**: Sign up at [openrouteservice.org](https://openrouteservice.org/) to get a free API key.
3.  **Google Cloud Project**: With Google Sheets API enabled and OAuth2 credentials configured in n8n.
4.  **Google Sheet**: A spreadsheet with the following headers:
    - `id` (Unique identifier)
    - `start` (Starting address)
    - `end` (Destination address)
    - `start_lat`, `start_lng`, `end_lat`, `end_lng`, `distance_km`, `duration_min` (Empty columns for the workflow to fill).

## 📥 Installation

1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/Yeluri-Nakshatra/route-optimization-agent-n8n.git
    ```
2.  **Import to n8n**:
    - Open your n8n dashboard.
    - Go to **Workflows** > **Add Workflow** > **Import from File**.
    - Select `workflow/Route Calculation.json`.
3.  **Configure Credentials**:
    - **Google Sheets**: Update the Google Sheets node with your own credentials and select your spreadsheet.
    - **OpenRouteService API**: In the HTTP Request nodes (`start location`, `end location`, `dist and time`), replace the `api_key` or `Authorization` header with your OpenRouteService API key.

## 🚀 Usage

1.  Add your addresses to the `start` and `end` columns in your Google Sheet.
2.  In n8n, click **Execute Workflow**.
3.  The agent will process each row, calculate the route, and update your spreadsheet in real-time.

### Example Input
![Input](images/input.png)

### Example Output
![Output](images/output.png)

## 🔧 Technical Details

The workflow follows this logic:
1.  **Trigger**: Manual execution.
2.  **Fetch Data**: Reads rows from Sheet1.
3.  **Loop**: Processes each row individually.
4.  **Geocode**: Uses OpenRouteService Geocoding API for both start and end addresses.
5.  **Directions**: Calls OpenRouteService Directions API (`driving-car` profile).
6.  **JS Processing**: A Code node formats the distance and time output.
7.  **Update**: Writes all metrics back to the corresponding row in Google Sheets.
8.  **Wait**: Includes a short delay to manage API rate limits.

---
Built with ❤️ by [Nakshatra Neha](https://github.com/Yeluri-Nakshatra)
