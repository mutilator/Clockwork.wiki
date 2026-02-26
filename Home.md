
<img src="img/icon.png"
     alt="Clockwork icon"
     width="35%"
     align="right"
     style="float: right; margin: 10px 0px 20px 20px;" />

# Clockwork Integration Documentation

Welcome to the Clockwork integration for Home Assistant! This comprehensive guide will walk you through all the features and calculations available.

## Table of Contents

1. [Timespan Calculation](Timespan-Calculation)
2. [Offset Calculation](Offset-Calculation)
3. [Datetime Offset](Datetime-Offset)
4. [Date Range Duration](Date-Range-Duration)
5. [Attribute Monitor](Attribute-Monitor)
6. [Season Detection](Season-Detection)
7. [Month Detection](Month-Detection)
8. [Holiday Countdown](Holiday-Countdown)
9. [Between Dates Check](Between-Dates-Check)
10. [Outside Dates Check](Outside-Dates-Check)
11. [Custom Holidays](Custom-Holidays)
12. [Custom Automation Conditions](Custom-Automation-Conditions)
13. [Scan Automations Service](Scan-Automations)
14. [Calendar Services](Calendar-Services)

## Getting Started

### Installation

1. Install Clockwork via HACS
2. Go to Settings > Devices & Services > Create Automation
3. Choose "Clockwork" from the list
4. Follow the UI to add your first calculation

### Configuration

Each calculation type has its own configuration options available through the UI. No YAML editing is required!

## User Interface

Clockwork provides an intuitive interface for managing all your calculations:

### Main Menu
The main configuration menu shows all available options:

![Clockwork Main Menu](img/ClockworkFlowMainMenu.png)

### Modifying Calculations
Select existing calculations to edit their settings:

![Modify Calculation Selection](img/ModifyCalculationSelection.png)

### Deleting Calculations
Remove calculations you no longer need:

![Delete Calculation Selection](img/DeleteCalculationSelection.png)

## What Sensors Does Clockwork Create?

Clockwork creates different types of sensors depending on the calculation:

- **Numeric Sensors**: Timespan, Date Range Duration, Holiday Countdown
- **Binary Sensors**: Offset, Season, Month, Between Dates, Outside Dates
- **Timestamp Sensors**: Datetime Offset

![Example Sensors](img/ExampleSensors.png)

## Custom Automation Conditions

In addition to creating sensors, Clockwork also provides custom automation conditions that allow you to use time-based logic directly in your automations:

- **[Timespan Condition](Custom-Automation-Conditions)**: Check how long since an entity last changed state without needing a separate sensor
- Conditions can be combined with triggers to create powerful automations
- Available in both visual editor and YAML automations

## Key Features

- **No YAML Required**: All configuration through user-friendly UI
- **Dynamic Updates**: Real-time updates for time-based calculations
- **Flexible Triggering**: Control which state changes trigger offset calculations
- **Custom Holidays**: Define your own holidays for countdown calculations
- **Timezone Aware**: Automatic timezone handling for datetime comparisons
- **Auto-create Sensors**: Optional automatic creation of countdown sensors for all built-in US holidays (configurable)
- **Calendar Services**: Manage calendar events programmatically through services

## Common Use Cases

- **Automation Delays**: Use offset calculations to trigger automations after a delay
- **Time-Based Automation**: Use timespan to measure how long something has been in a state
- **Business Hours**: Use between dates to check if current time is within business hours
- **Seasonal Logic**: Use season detection for seasonal automations
- **Countdown**: Use holiday countdown to create countdown automations
- **Duration-Based Conditions**: Use timespan condition in automations to check duration without creating a sensor
- **Calendar Management**: Use calendar services to query, update, or delete events based on automation triggers

---

**Next**: [Get started with Timespan Calculation →](Timespan-Calculation)
