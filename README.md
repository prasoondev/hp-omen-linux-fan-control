# HP Omen Fan Control CLI for Linux

A simple, lightweight command-line tool to control the fan speed on HP Omen laptops running Linux. This script interacts with the hp-wmi kernel driver to easily switch between automatic fan control and maximum fan speed.

## Features
- Toggle between Auto and Max fan modes
- No external Python dependencies required
- Automatically detects the correct hwmon path for the hp-wmi device

## Requirements
- Linux-based operating system
- Python 3
- Root privileges (sudo) to modify system files

## Installation
- Clone the repository:
    ```bash
    git clone https://github.com/prasoondev/hp-omen-linux-fan-control.git
    cd hp-omen-linux-fan-control
    ```
- (Optional) Make the script executable:
    ```bash
    chmod +x hp_fan_cli.py
    ```

## Usage
- Run the script with sudo (required for hardware access):
    ```bash
    sudo ./hp_fan_cli.py
    ```
- Alternatively, run directly with Python 3:
    ```bash
    sudo python3 hp_fan_cli.py
    ```
- Running the script will automatically toggle the fan mode:
    - If the current mode is Auto, it will switch to Max
    - If the current mode is Max, it will switch to Auto

## Fan Modes Explained
- **Auto Mode:**
    - Default mode
    - Laptop's embedded controller and firmware manage fan speed automatically based on system temperatures
- **Max Mode:**
    - Forces fans to run at 100% speed

## How It Works
- The script writes a value to the `pwm1_enable` file in the hp-wmi device's hwmon directory (typically `/sys/devices/platform/hp-wmi/hwmon/hwmonX/`):
    - Writing `2` sets fan mode to Auto
    - Writing `0` sets fan mode to Max
- The script automatically finds the correct hwmon directory and toggles the value

## Future Work
- Add support for custom fan curves
    - Users can define fan speed responses to different temperature thresholds

## Disclaimer
- This script modifies system-level files that control your computer's hardware
- Use at your own risk
- The author is not responsible for any potential damage to your hardware
