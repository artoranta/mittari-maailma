# Mittari maailma

Mittari maailma is a Nuxt 3-based web application for browsing water consumption data from Apator meters. It provides a lightweight setup for small-scale deployments, enabling efficient data retrieval and visualization for a limited number of meters.

![Home](assets/images/home.png)

## Features

- **User Authentication**: Login credentials are used as the encryption key (password).
- **Encrypted Data Storage**: Water consumption data is securely encrypted in the Firebase database.
- **Time-Range Queries**: Measurements include a plaintext timestamp field for efficient range-based queries.
- **Lightweight Setup**: Designed for small-scale deployments, leveraging Raspberry Pi and ioBroker to collect data from Apator water consumption meters.

## Public billing from CSV

Open `/billing?public=1` (or `/billing/?public=1`) to use the billing calculator without signing in. Upload the raw InfluxDB CSV export; no column renaming or preprocessing is needed. The file must contain `_time`, `_value`, `_field`, and `_measurement` columns. Electricity prices are read from rows where `_measurement` is `electricity_price` and `_field` is `price`. Counter readings are read from `_field=value` rows whose `_measurement` ends with `WB_InputN_Counter.value_0`.

The public calculator converts counter values at 1,000 pulses per kWh, maps counters 1/4 to apartment A, 2/5 to B, and 3/6 to C, and ignores counters 7/8. Imported data stays in the browser and is not uploaded to the application or Firebase.

Use **Add month** to include months covered by the CSV prices even when there are no individual meter readings for that month. Enter the monthly billed consumption in the sales table, including common loads such as the heating controller; unmetered consumption is split equally between the three apartments. Optional opening readings can be entered for each meter and month; they default to true meter readings in kWh, or can be switched to raw pulse-counter readings. The collapsed meter calibration section calculates offsets from the configured real readings and the latest CSV counter readings at or before 7 October 2026, 18:00 Finnish time, when available. Each month also has an adjustable spot-price margin (default 0.59 c/kWh); the calculated rate is the signed 15-minute spot price plus this margin, so negative prices can result in energy credits. Common unmetered consumption is assumed steady across 15-minute intervals; its calculated spot cost and any sales-energy invoice adjustment are split equally. Sales and transfer monthly fees are split equally, while transfer and tax usage charges are allocated by consumption share. After calculation, the 15-minute chart shows each counter's consumption delta alongside this net rate.

![Reports](assets/images/reports.png)

## Technical Details

### Data Pipeline
1. **Meters**: Apator Powogaz JS90 2,5-02 SMART+ (DN15-20) meters equipped with Apator AT-WMBUS-16-2 adaptors.
2. **Data Collection**:
    - Raspberry Pi running ioBroker with an iM871A-USB dongle that collects WMBus messages.
    - Wireless M-BUS ioBroker adapter handles message retrieval via the dongle.
    - A custom JS-script processes raw data from the adapter and sends it to a Google Firebase database.
3. **Database Structure**:
    - **Users Collection**: Contains user credentials (password matches the encryption key used during login).
    - **Latest Collection**: Contains the latest measurement for each meter ID, JSON-data stored as an encrypted string in the `encryptedData` field.
    - **Measurements Collection**: Stores encrypted meter consumption values and plaintext timestamps.

### Application
- Built with Nuxt 3 for a seamless user experience.
- Decrypts and displays consumption data using user-provided credentials.

![Charts](assets/images/charts.png)

## Setup

### Prerequisites
1. **Hardware**:
    - Apator Powogaz JS90 meters with AT-WMBUS-16-2 adaptors.
    - Raspberry Pi with ioBroker installed.
    - IMST iM871A-USB dongle.
2. **Software**:
    - Node.js (v20 recommended).
    - npm (Node Package Manager).
    - Firebase database.

### Installation
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd mittari-maailma
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run the application locally:
   ```bash
   npm run dev
   ```

4. For production, generate the hostable code:
   ```bash
   npm run generate
   ```
   Copy the output files from the `.output/public` folder to your production server.

### Firebase Configuration
- Add your Firebase database URL and authentication details to ioBroker script to send data.
- Ensure the database follows the expected structure:
    - **Users** collection with users.
    - **Latest** collection with the latest encrypted data for each meter ID.
    - **Measurements** collection with `encryptedData` and `timestamp` fields.

## Limitations
- Not designed for large-scale deployments.
- Lightweight setup may require manual scaling adjustments for additional meters.

## Acknowledgments
- **Apator Powogaz** for their water meters.
- **IMST** for the iM871A-USB dongle.
- **Firebase** for lightweight database solutions.
- **Nuxt.js** for the modern web development framework.
- **ioBroker** for amazing automation software.
- **Wireless M-Bus Adapter** for handling message retrieval via the dongle.
