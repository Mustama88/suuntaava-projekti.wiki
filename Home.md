Welcome to the suuntaava-projekti wiki! Mustafa Mahmood

# Suuntaava Projekti - Sensor Data Collection Application

## Project Overview
This is a cloud client application designed to collect sensor data using MQTT and store it in a MongoDB database.

## Technical Specifications
- **Programming Language**: Node.js
- **Main Technologies**:
  - MQTT for data reception
  - MongoDB for data storage
  - Express.js for potential web server functionality

## Installation

### Prerequisites
- Node.js (version 23.9.0)
- MongoDB Atlas account
- MQTT Broker access

### Setup Steps
1. Clone the repository
2. Install dependencies
```bash
npm install
```

## Configuration
- MQTT Broker: test.mosquitto.org
- Database: MongoDB Atlas
- Collection: sensordata2

### Environment Variables
- MQTT Broker credentials (if required)
- MongoDB connection URI

## Application Functionality
The application does the following:
1. Connects to an MQTT broker
2. Subscribes to the 'automaatio/#' topic
3. Receives JSON-formatted sensor data
4. Stores received data in MongoDB

## Data Schema
Incoming data is expected to have the following structure:
```json
{
  "Time": "timestamp",
  "T": "temperature",
  "H": "humidity",
  "DP": "dew point",
  "pCount": "particle count"
}
```

## Deployment
- Supports deployment on Heroku
- Node.js version specified in package.json

## Continuous Integration/Continuous Deployment (CI/CD)
- GitHub Actions can be configured for automated testing and deployment
- Current repository linked to GitHub

## Potential Improvements
- Add error handling
- Implement data validation
- Create configuration file for environment-specific settings

## Troubleshooting
- Ensure MongoDB connection URI is correct
- Check MQTT broker connection
- Verify network permissions

## License
MIT License