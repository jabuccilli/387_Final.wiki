Welcome to my 387_Final wiki!

In this project I used and Adruino Uno, HC-SR04 ultrasonic sensor (http://www.amazon.com/Arrela%C2%AE-Hc-sr04-Ultrasonic-Distance-Measuring/dp/B00KKKT7YK), and a Maisto Rock Crawler Rc car (http://www.amazon.com/Maisto-Crawler-Control-Vehicle-Colors/dp/B003ML36HI) to create an RC car with obstacle avoidance protocol.

How it works:
The ultrasonic sensor uses the trigger to send a signal (toggled from low to high back to low) the echo pin is used to calculate the duration of time is took to receive the trigger signal and uses that to calculate the distance form an obstacle. Once the RC car about within 20 centimeters of a large enough obstacle, the protocol will kick in. This causes the car to stop moving, then reverse, and finally turn off to the left. In the process the car avoids the obstacle and finds safe ground to move about. This could be used on many different applications in distance measuring and obstacle avoidance. A great example of a commercial use is the Roomba Vacuum cleaner.
