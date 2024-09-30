# Server
## Netdata
## Kuma
## Technitium
## Adguard
## Fan Control and Monitoring Script
### Script
[Script](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/scripts/manage_monitor_rpm_temp_with_pwm.sh)

### Overview

This Bash script is designed to manage and monitor fan RPM, temperature, and power usage on a server using IPMI tools. It provides two main functionalities:

1. **Monitoring**: Logs RPM, temperature, and power usage every 30 seconds for a period of 3 minutes.
2. **Fan Management**: Controls fan speeds based on temperature thresholds, with an option to set fan modes to either **Manual** or **Automatic**.

Additionally, the script integrates with an external API for logging temperature data and can be scheduled to run periodically using cron jobs.

### Features

- **Configurable Fan and Temperature Management**: You can specify temperature thresholds and preferred fan modes via a configuration file.
- **API Integration**: The script can trigger API calls to send temperature and fan speed data to an external endpoint.
- **Automatic or Manual Fan Control**: Fans can be set to automatic mode or manually adjusted based on CPU temperature.
- **Logging**: Detailed logs are created to track RPM, temperature, power usage, and actions taken by the script.

### Configuration

A configuration file (`config.cfg`) is used to store settings like fan mode, temperature thresholds, and operation modes. The script checks if this file exists and loads its settings; otherwise, default values are used.

#### Default Values

- **Fan Mode**: Automatic
- **Temperature Threshold**: 70°C
- **Preferred Temperature**: 55°C
- **Operation Mode**: Manage
- **API Calls**: Enabled by default

### Usage

#### Interactive Mode

When executed interactively, the script offers two modes of operation:

1. **Monitor RPM and Temperature**: Logs RPM and temperature values every 30 seconds for 3 minutes.
2. **Manage Fan Speeds**: Adjusts fan speeds based on the current CPU temperature. You can choose between manual and automatic fan control.

#### Cron Mode

When executed via cron, the script runs in non-interactive mode. It uses the settings from the configuration file to manage fan speeds and log temperature data. API calls are automatically enabled during cron execution.

#### API Endpoint

The script can send data to an external API:
https://automate.zelissen.nl/webhook/pve-temp

Data sent includes:

- Server hostname
- Current and last temperature readings
- Fan speed and mode
- Instantaneous power reading

### Functions

- **`get_rpm_info`**: Retrieves the lowest and highest fan RPMs and their corresponding fan names.
- **`get_temp`**: Fetches the Inlet and CPU temperatures using IPMI.
- **`get_power_usage`**: Retrieves the current power usage in watts.
- **`set_fan_speed_manual`**: Sets fan speed to a specific PWM value (between 4% and 96%).
- **`reset_fan_to_auto`**: Resets fans to automatic control mode.
- **`manage_fan_speed`**: Manages fan speed based on current CPU temperature.
- **`monitor_rpm_temp_power`**: Logs RPM, temperature, and power data every 30 seconds for 3 minutes.
- **`trigger_api_call`**: Sends data to the API when certain conditions are met (e.g., temperature exceeds the threshold).

### Cron Jobs

The script can be used in cron jobs for periodic monitoring and management. It offers functions to enable and disable cron jobs from within the script itself.

- **Enable Cron Job**: Restores the cron job from a backup.
- **Disable Cron Job**: Comments out the cron job to temporarily disable it.

### Logs

The script logs all actions, including RPM, temperature, fan speed adjustments, and API calls to two log files:

- **`combined-rpm-temp-log.txt`**: Contains detailed logs of RPM, temperature, and power readings.
- **`cron-log.txt`**: Logs cron job-related actions such as enabling and disabling jobs.

### Example Usage

```bash
# Run the script interactively
./manage_monitor_rpm_temp_with_pwm.sh

# Example cron job running every 5 minutes
*/5 * * * * /var/scripts/manage_monitor_rpm_temp_with_pwm.sh

