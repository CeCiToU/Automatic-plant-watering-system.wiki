## About the project
Welcome to the Automatic-plant-watering-system wiki!

The system has a sensor, which consists of two electrodes, measuring the resistance of the electricity in the soil. The bigger the resistance, the lower the humidity. The sensor sends the data to the receiver, which then turns the digital signal into an analogue one. The analogue signal is then sent to the Arduino. The Arduino calculates the value and turns it into a percentage based on which the mechanism does or does not start. When the percentage of humidity is below 27%, the Arduino activates the relay, which connects the circuit between the battery and the pump. The pump then pumps water for four seconds before it stops. The humidity is measured every one hour. 

**This plant-watering system was created with an educational purpose and it not meant to water large spaces of land.**
