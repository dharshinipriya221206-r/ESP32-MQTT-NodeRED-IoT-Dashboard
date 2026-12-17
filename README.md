# ESP32-MQTT-NodeRED-IoT-Dashboard
Real-time IoT sensor monitoring using ESP32, MQTT protocol, HiveMQ broker and Node-RED dashboard
# ESP32 MQTT Node-RED IoT Dashboard

## Project Overview
This project demonstrates real-time IoT sensor monitoring using ESP32, MQTT protocol, HiveMQ public broker, and Node-RED dashboard.

## Components Used
- ESP32
- Potentiometer
- Wokwi Simulator
- MQTT Protocol
- HiveMQ MQTT Broker
- Node-RED Dashboard

## Working Principle
1. ESP32 reads the potentiometer value.
2. ESP32 publishes sensor data through MQTT.
3. HiveMQ broker transfers the messages.
4. Node-RED subscribes to the MQTT topic.
5. Dashboard displays the sensor values in real time.

## MQTT Configuration
- Broker: broker.hivemq.com
- Port: 1883
- Topic: ece/esp32/sensor/readings

## Technologies
- Embedded C++
- ESP32
- MQTT
- Node-RED
- IoT

## Expected Output
Real-time potentiometer readings displayed on the Node-RED dashboard.

## Future Improvements
- Add temperature and humidity sensors.
- Store sensor readings in a database.
- Add alerts for threshold values.

## Author
Priyadharshini R.
