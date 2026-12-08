# Eight Sleep MCP

A Model Context Protocol (MCP) server for accessing Eight Sleep Pod data.

## Setup

### Prerequisites
- Node.js (v16+)
- Eight Sleep account

### Installation
1. Clone the repository
2. Run:
```bash
npm install
npm run build
```

### Configuration

#### Getting Your User ID
You should still capture your Eight Sleep user ID once and add it to your configuration, and set the Eight Sleep app's OAuth client ID and secret in the MCP's environment (`EIGHT_SLEEP_CLIENT_ID`, `EIGHT_SLEEP_CLIENT_SECRET`); this fork keeps no client values in its source.

Option 1: OAuth token endpoint (current)
1. ```bash
curl -X POST https://auth-api.8slp.net/v1/tokens \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "User-Agent: Home Assistant 1.0.18" \
  -d '{
    "client_id":"<known-or-captured-client-id>",
    "client_secret":"<known-or-captured-client-secret>",
    "grant_type":"password",
    "username":"your_email",
    "password":"your_password"
  }'
```

2. Add the user ID to your configuration as shown below.

Option 2: Using MCP Client
1. First set up your `.env` file without the user ID:
```env
EIGHT_SLEEP_EMAIL=your_email
EIGHT_SLEEP_PASSWORD=your_password
```

2. Run the MCP client once to get your user ID:
```bash
node build/index.js getUsers
```
The response will include your user ID. Save this value.

3. Add the user ID to your configuration as shown below.

#### Environment Variables
Create a `.env` file:

```env
# Eight Sleep Authentication
EIGHT_SLEEP_EMAIL=your_email
EIGHT_SLEEP_PASSWORD=your_password
EIGHT_SLEEP_USER_ID=your_user_id  # Required: Add the userId from one of the methods above
EIGHT_SLEEP_TIMEZONE=America/New_York
# Optional overrides if Eight Sleep rotates the app credentials:
EIGHT_SLEEP_CLIENT_ID=your_client_id
EIGHT_SLEEP_CLIENT_SECRET=your_client_secret
```

### Claude Desktop Integration
Add to Claude Desktop's config (Settings → Developer → Edit Config):

```json
{
    "mcpServers": {
        "eight_sleep": {
            "command": "node",
            "args": ["/absolute/path/to/eight-sleep-mcp/build/index.js"],
            "env": {
                "EIGHT_SLEEP_EMAIL": "your_email", // email and password not required once you have userid
                "EIGHT_SLEEP_PASSWORD": "your_password", // email and password not required once you have userid
                "EIGHT_SLEEP_USER_ID": "your_user_id",
                "EIGHT_SLEEP_TIMEZONE": "America/New_York"
            }
        }
    }
}
```

> **Important**: Adding your user ID is still recommended. `EIGHT_SLEEP_CLIENT_ID` and `EIGHT_SLEEP_CLIENT_SECRET` are required.

Restart Claude Desktop after saving.

## Available Functions

### User Information
- `getUsers` - Get user profile information

### Bed / Presence
- `getPresence` - Check if user is in bed

### Temperature Control
- `getTemperature` - Get current temperature settings
- `setTemperature` - Set immediate temperature (-100 to 100)
- `getTemperatureSchedules` - Get temperature schedules
- `setTemperatureSchedule` - Create temperature schedule
- `updateTemperatureSchedule` - Update temperature schedule
- `deleteTemperatureSchedule` - Delete temperature schedule

### Sleep Data
- `getSleepData` - Get detailed sleep data for date range
- `getSleepScore` - Get sleep score for a date
- `getSleepStages` - Get sleep stages (awake, light, deep, REM)
- `getHrv` - Get Heart Rate Variability data
- `getHeartRate` - Get heart rate summary for a date
- `getRespiratoryRate` - Get respiratory rate for a date
- `getSleepTiming` - Get bedtime, waketime, and duration for a date
- `getSleepFitnessTrends` - Get sleep fitness trend scores
- `getHeartRate` - Get heart rate data
- `getRespiratoryRate` - Get respiratory rate data
- `getSleepTiming` - Get bedtime and wake time
- `getSleepFitnessTrends` - Get sleep fitness trends

### Alarm Management
- `getAlarms` - Get all alarms
- `setAlarm` - Create new alarm
- `updateAlarm` - Update existing alarm
- `deleteAlarm` - Delete alarm

## Function Parameters

For date-based functions, use the format `YYYY-MM-DD`. For example:
```typescript
getSleepData({
  startDate: "2024-03-15",
  endDate: "2024-03-16"  // optional
})
```

For temperature settings:
```typescript
setTemperature({
  level: 50,  // -100 to 100
  duration: 3600  // seconds, optional
})
```

For alarms:
```typescript
setAlarm({
  time: "07:00",
  daysOfWeek: [1,2,3,4,5],  // Mon-Fri
  vibration: true,
  sound: "chime"  // optional
})
```

For temperature schedules:
```typescript
setTemperatureSchedule({
  startTime: "22:00",
  level: -20,
  daysOfWeek: [0,1,2,3,4,5,6]  // Every day
})
```
