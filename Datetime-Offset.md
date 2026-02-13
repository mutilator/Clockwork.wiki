# Datetime Offset

Applies a time offset to a datetime entity or helper.

## Overview

A datetime offset sensor calculates a new datetime by adding or subtracting a time duration from a source datetime.

## Configuration

1. Select "Datetime Offset"
2. Configure:
   - **Calculation Name**: A friendly name
   - **Datetime Entity**: The source datetime entity
   - **Time Offset**: Duration to add (e.g., "1 hour") or subtract (e.g., "-30 minutes")
   - **Icon**: Optional custom icon

![Add Datetime Offset](img/AddDateTimeOffset.png)

## Examples

### 1. Solar Peak Reminder - Get Ready for High Energy Usage
```json
{
  "type": "datetime_offset",
  "name": "Solar Peak Reminder",
  "datetime_entity": "sensor.estimated_solar_peak_time",
  "offset": "-1 hour"
}
```

Create a sensor that triggers 1 hour before your estimated daily solar peak time, reminding you to get ready to use high-energy devices like washing machines, dishwashers, or electric vehicles when solar power is at its strongest.

![Add Datetime Offset Solar Peak Reminder](img/AddDatetimeOffsetSolarPeakReminder.png)

### 2. Schedule Preparation Time
```json
{
  "type": "datetime_offset",
  "name": "Start Getting Ready",
  "datetime_entity": "input_datetime.work_start",
  "offset": "-1 hour"
}
```

### 3. Schedule Post-Event Cleanup
```json
{
  "type": "datetime_offset",
  "name": "Cleanup Start Time",
  "datetime_entity": "input_datetime.party_end",
  "offset": "15 minutes"
}
```

## Offset Format

- **Positive**: `"1 hour"` adds time
- **Negative**: `"-30 minutes"` subtracts time
- Units: second, minute, hour, day, week

## Automation Example

```yaml
automation:
  - alias: "Remind 30 min before meeting"
    trigger:
      platform: time
      at: sensor.meeting_reminder_time
    action:
      service: notify.mobile_app
      data:
        message: "Meeting starting in 30 minutes!"
```
