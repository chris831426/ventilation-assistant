# ventilation-assistant
 ESP32 ventilation assistant with DHT11 sensor monitors indoor humidity/temperature, offering adaptive window ventilation tips to prevent mold. Fetches outdoor data from Open-Meteo, learns from user feedback on condensation, and adjusts recommendations. Features web UI for stats/history/settings, ntfy.sh alerts - no extra hardware needed.

## Features
- Real-time monitoring of indoor temperature and humidity.
- Adaptive ventilation duration recommendations based on historical data and outdoor conditions.
- User feedback integration for window condensation status.
- Web dashboard with live data, ventilation history, and logs.
- Push notifications for high humidity alerts.
- Admin panel for configuration (password-protected).
- Outdoor weather integration via Open-Meteo API.
- No extra sensors required beyond DHT11.

## Hardware Requirements
- ESP32 microcontroller.
- DHT11 temperature and humidity sensor connected to pin 15.

## Software Requirements
- Arduino IDE with ESP32 board support.
- Libraries: DHT sensor library, WiFi, HTTPClient, Preferences.

## Installation
1. Clone this repository: `git clone https://github.com/yourusername/ventilation-assistant.git`.
2. Open the `.ino` file in Arduino IDE.
3. Install required libraries via Library Manager: DHT, WiFi, HTTPClient, Preferences.
4. Update WiFi credentials in the code (defaultSSID and defaultPassword).
5. Upload the sketch to your ESP32.
6. Connect to the ESP32's IP address (printed in Serial Monitor) in a web browser.

## Usage
- Access the web interface at `http://<ESP32-IP>/`.
- Start ventilation by clicking "Fenster öffnen" (Window open).
- End ventilation and provide feedback on window condensation.
- View history, logs, and real-time data.
- For settings: Navigate to /settings, login with default password "admin1234".
- Receive push notifications via ntfy.sh topic (configurable).

## Configuration
- Adjust settings like target humidity, intervals, and sensor offset in the admin panel.
- For factory reset: Use /factoryReset in the admin area.
- Change admin password in settings.

## Development Log
See https://flavortown.hackclub.com/projects/2845 for devlogs.

## License
MIT License - see [LICENSE](LICENSE) for details.

## Contributing
Pull requests welcome! For major changes, open an issue first.
