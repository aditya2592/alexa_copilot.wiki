# Alexa Copilot
Alexa Copilot is a voice controlled copilot for [FlightGear](http://flightgear.org) flight simulator. The aim is to fully automate the tasks typically performed by copilot and reduce pilot's workload so that he/she can focus on flying. It is constructed by combining : 
* A [custom Alexa Skill Set](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/overviews/understanding-custom-skills) to handle voice commands and map them to intents
* A [flask-ask](https://github.com/johnwheeler/flask-ask/) based to app to handle Alexa requests
* A [Telnet based Copilot](http://wiki.flightgear.org/Telnet_usage) that issues commands to FlightGear based on Alexa requests
* A [HiveMQ](http://www.hivemq.com) based MQTT server for communication between flask-ask app and Telnet Copilot  

# Setup Instructions
This section contains step-by-step instructions on how to install Alexa Copilot, to test its features and also for development. The instructions for Mac OS X but all tools/libraries used are Linux compatible
## 1 - Installing FlightGear
1. 