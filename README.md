# 🌦️ Weather MCP Server

This project implements a **Modular Chat Protocol (MCP)** server called `weather`, providing access to **live weather alerts** and **forecast data** from the [National Weather Service (NWS) API](https://www.weather.gov/documentation/services-web-api).

Built with **FastMCP** and **httpx**, this server offers two main tools:

- `get_alerts(state)` – Fetches active weather alerts for a given US state.
- `get_forecast(latitude, longitude)` – Retrieves a detailed short-term weather forecast for a specific location.

---

## 🚀 Features

- 🔔 **Active Weather Alerts**: Retrieve current alerts (like storms, floods, etc.) by state code (e.g. `CA`, `TX`, `NY`).
- 🌤️ **Detailed Forecasts**: Get temperature, wind, and forecast descriptions for any latitude/longitude.
- ⚙️ **Asynchronous HTTPX Requests**: Efficient and non-blocking I/O with timeout and error handling.
- 🧩 **MCP Tool Integration**: Easily integrates with MCP-compatible clients or systems.

---

## 📦 Requirements

Make sure you have **Python 3.10+** installed, then install dependencies:

```bash
pip install httpx fastmcp
```

---

## 🧠 How It Works

### 1. MCP Server Setup

The server is initialized with:

```python
mcp = FastMCP("weather")
```

This registers a weather-focused MCP service that exposes custom tools.

---

### 2. Tools

#### `get_alerts(state: str) -> str`

Fetches active weather alerts for a US state.

**Example:**

```python
await get_alerts("CA")
```

**Output Example:**

```
Event: Flood Watch
Area: Los Angeles County
Severity: Moderate
Description: Heavy rainfall expected...
Instructions: Stay away from flood-prone areas.
```

---

#### `get_forecast(latitude: float, longitude: float) -> str`

Fetches a 5-period forecast (e.g., today, tonight, tomorrow morning, etc.) for the given location.

**Example:**

```python
await get_forecast(34.05, -118.25)  # Los Angeles, CA
```

**Output Example:**

```
Today:
Temperature: 78°F
Wind: 10 mph SW
Forecast: Sunny with light winds...

---
Tonight:
Temperature: 62°F
Wind: 8 mph W
Forecast: Clear skies.
```

---

## 🧰 Code Structure

```
weather_mcp/
├── main.py               # Main MCP server implementation
├── requirements.txt      # Dependencies (optional)
└── README.md             # Documentation
```

### Key Functions

- `make_nws_request()` — Handles API requests with error handling.
- `format_alert()` — Formats alerts into readable text.
- `get_alerts()` — Fetches and returns weather alerts.
- `get_forecast()` — Fetches and formats forecast data.

---

## ▶️ Running the Server

Start the MCP server using standard I/O transport:

```bash
python main.py
```

This makes it discoverable by MCP-compatible clients (such as OpenAI models or other automation frameworks).

---

## 🌐 API Reference

- **NWS Alerts API:** `https://api.weather.gov/alerts/active/area/{state}`
- **NWS Points API:** `https://api.weather.gov/points/{lat},{lon}`
- **NWS Forecast API:** Obtained dynamically from the Points endpoint.

---

## ⚠️ Notes

- NWS API responses may occasionally return `None` if rate-limited or offline.
- Use valid **latitude/longitude** within the US for forecasts.
- Set a descriptive **User-Agent** when deploying (as required by NWS API).

---

## 📄 License

This project is provided under the **MIT License**.
You may freely use, modify, and distribute it with attribution.
