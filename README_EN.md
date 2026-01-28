# Light Brightness Sync to Covers and Fans

Home Assistant automation blueprint that automatically synchronizes cover positions and fan speeds when light state or brightness changes.

## Features

- **Automatic Sync Control**: When light brightness changes, covers and fans automatically adjust proportionally
- **Dual Action Modes**:
  - Light Off → Covers close + Fans turn off
  - Brightness Change → Cover position + Fan speed sync proportionally
- **Multi-Device Support**: Can select multiple lights, covers, and fans
- **Time Conditions**: Set execution time ranges and active weekdays
- **Global Conditions**: Support for additional global condition settings

## Requirements

- Home Assistant 2024.6.0 or newer
- Covers must support the `cover.set_cover_position` service
- Fans must support the `fan.set_percentage` service

## Installation

### Option 1: Direct Import

1. Go to **Settings** > **Automations & Scenes** > **Blueprints**
2. Click **Import Blueprint**
3. Enter the blueprint URL : https://github.com/WOOWTECH/HA_blueprint_light_sync_cover_and_fan/blob/main/light_sync_cover_and_fan.yaml

### Option 2: Manual Installation

1. Copy `light_sync_cover_and_fan.yaml` to your Home Assistant `/config/blueprints/automation/woowtech/` directory
2. Reload automations or restart Home Assistant

## Configuration

### Light Entities

| Setting | Description |
|---------|-------------|
| Light Entities | Select the light entities to monitor (multiple selection) |

### Proportional Control Devices

| Setting | Description |
|---------|-------------|
| Device List | Select cover or fan entities to sync control (multiple selection) |

### Execution Time (Optional)

| Setting | Description |
|---------|-------------|
| Start Time | Automation active start time (default 00:00:00) |
| End Time | Automation active end time (default 23:59:59) |
| Active Weekdays | Select which days of the week the automation is active (default: all) |

### Global Conditions (Optional)

| Setting | Description |
|---------|-------------|
| Additional Global Conditions | Set extra execution conditions; all conditions must be met for automation to execute |

## Examples

### Example 1: Living Room Light Syncs with Curtain

- Light Entity: `light.living_room_main`
- Proportional Control Device: `cover.living_room_curtain`
- Effect:
  - Light off → Curtain closes automatically
  - 50% brightness → Curtain opens to 50%
  - 100% brightness → Curtain fully opens

### Example 2: Bedroom Light Syncs with Fan

- Light Entity: `light.bedroom_ceiling`
- Proportional Control Device: `fan.bedroom_fan`
- Effect:
  - Light off → Fan turns off
  - 30% brightness → Fan speed 30%
  - 80% brightness → Fan speed 80%

### Example 3: Light Controls Both Curtain and Fan

- Light Entity: `light.study_room`
- Proportional Control Devices:
  - `cover.study_room_blind`
  - `fan.study_room_fan`
- Effect: When light changes, both curtain and fan adjust proportionally

### Example 4: Execute Only During Daytime

- Light Entity: `light.office`
- Proportional Control Device: `cover.office_curtain`
- Execution Time:
  - Start Time: `08:00:00`
  - End Time: `18:00:00`
  - Active Weekdays: Monday to Friday

## Technical Details

### Brightness Conversion Formula

Light brightness values (0-255) are converted to percentage (0-100):

```
Percentage = (Brightness / 255 × 100) rounded to integer
```

Examples:
- Brightness 255 → 100%
- Brightness 128 → 50%
- Brightness 64 → 25%

### Service Calls

This blueprint uses the following services:
- `cover.close_cover`: Close covers when light turns off
- `cover.set_cover_position`: Set cover position
- `fan.turn_off`: Turn off fans when light turns off
- `fan.set_percentage`: Set fan speed percentage

## Notes

1. **Device Compatibility**: Covers must support the `set_cover_position` service, and fans must support the `set_percentage` service. Devices that don't support position/percentage control will not respond correctly.

2. **Brightness Attribute**: If a light entity doesn't have a `brightness` attribute (e.g., on/off only lights), turning on will calculate as 0%.

3. **Single Execution Mode**: This blueprint uses `mode: single` to prevent issues from rapid repeated triggering. If a trigger occurs while already executing, the new trigger will be ignored.

4. **Empty List Handling**: If no covers or fans are selected, the corresponding service calls will be skipped without errors.

5. **Minimum Version Requirement**: Requires Home Assistant 2024.6.0 or newer.

## Author

WOOW TECH CO., LTD. - Matt

## License

MIT License
