# Alexa Copilot
Alexa Copilot is a voice controlled copilot for FlightGear flight simulator. The aim is to fully automate the tasks typically performed by copilot and reduce pilot's workload so that he/she can focus on flying. It is constructed by combining : 
* A custom Alexa Skill Set to handle voice commands and map them to intents
* A flask-ask based to app to handle Alexa requests
* A Telnet based Copilot that issues commands to FlightGear based on Alexa requests
* A HiveMQ based MQTT server for communication between flask-ask app and Telnet Copilot  