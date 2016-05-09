First I assign the pins of the inputs and outputs, being the echo and trigger as well as the forward, backward, left, and right pins.

        // Pin Assignments

	const int trigPin = 13;
	const int echoPin = 12;
	// const int rightPin = 5;
	const int leftPin = 6;
	const int backwardPin = 7;
	const int forwardPin = 8;

Set distance that triggers the obstacle avoidance manuevering.

	const int stopDistance = 20; // anything less than this and the car either turns left or stops
	int mode = 0;

Setting pin values.

	void setup() {
 	 // Setting input and output pins
	  Serial.begin(9600);
	  pinMode(trigPin, OUTPUT);
	  pinMode(echoPin, INPUT);
	  // pinMode(rightPin, OUTPUT); 
	  pinMode(leftPin, OUTPUT); 
	  pinMode(backwardPin, OUTPUT); 
	  pinMode(forwardPin, OUTPUT); 
	}

	void loop() {
	 
	  // Ultasonic sensor Logic
	  
	  long duration, distance;
	  digitalWrite(trigPin, LOW);   //testing distance by toggling the trigger pin and using the echo pin to find how long it took for the signal to bounce back
 	 delayMicroseconds(2);
 	 digitalWrite(trigPin, HIGH);
  	delayMicroseconds(5);
 	 digitalWrite(trigPin, LOW);
 	 duration = pulseIn(echoPin, HIGH);
	 distance = (duration/2) / 29.1; // convert to cm
  	

Once the distance that sensor transmits to the Arduino gets below the set stop distance the obstacle avoidance protocol kicks in. This protocol was limited without the use of the right turn pin, which is why the right pin logic is comment ed out instead of being removed. The protocol tells the car to stop, reverse, and turn left to avoid the impending obstacle.

 	 //Obstacle Avoidance Protocal
  	if (distance < stopDistance) {
   	 mode = 2;   // Car stops
  	  
   	 mode = 3;   // Reverses to ensure it has room to turn around
    
  	  mode = 1;   // Turns around by going left
  	}
 	 switch(mode) {
	case 0:   // Moves the RC Car Foward
		digitalWrite(backwardPin, LOW);
		digitalWrite(forwardPin, HIGH);
		//digitalWrite(rightPin, LOW);
		digitalWrite(leftPin, LOW);
		break;
	case 1:   // Turns the RC car to the left
		digitalWrite(backwardPin, LOW);
		digitalWrite(forwardPin, HIGH);
		//digitalWrite(rightPin, LOW);
		digitalWrite(leftPin, HIGH);
		delay(1000);
		break;
	case 2:   //Stops RC Car
		digitalWrite(backwardPin, LOW);
		digitalWrite(forwardPin, LOW);
		//digitalWrite(rightPin, LOW);
		digitalWrite(leftPin, LOW);
		delay(500);
		break;
		case 3:   // Reverses RC Car
		digitalWrite(backwardPin, HIGH);
		digitalWrite(forwardPin, LOW);
		//digitalWrite(rightPin, LOW);
		digitalWrite(leftPin, LOW);
		delay(200);
		break;
		default:
		break;
	}
	}

Added Value:

I completely overhauled the reference code I used for a similar project because the code would not work for my ultrasonic sensor. The code that I have under "Ultrasonic sensor logic" is what I found most effective in reading the proper distance before the RC car hits the obstacle. The obstacle avoidance maneuvering was loosely based on my midterm case statement that I used to create Morse code with an H-bridge, as it is still controls with an H-bridge and the motors act very similarly. Most of this was done via trial and error to find the right amount to delay time with the motors on to properly avoid the obstacle. 