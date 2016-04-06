[HOME](https://github.com/sparedes9/MTEC2250/wiki)

<b>LED Light On</b>
![LED Light On](https://github.com/sparedes9/MTEC2250/blob/master/LightOn.jpg)

CODE: <b>LED STOP LIGHT</b>

                int delayTime = 500;
                const int led0 = 13;
                #define led1  12
                const int led2 = 11;
                // the setup function runs once when you press reset or power the board
                void setup() {
                // initialize digital pin 13 as an output.
                   pinMode(led0, OUTPUT);
                   pinMode(led1, OUTPUT);
                   pinMode(led2, OUTPUT);
                }

                // the loop function runs over and over again forever
                void loop() {
                   digitalWrite(led0, HIGH);   // turn the LED on (HIGH is the voltage level)
                   digitalWrite(led1, LOW);    // turn the LED on (LOW is the voltage level)
                   digitalWrite(led2, LOW);    // turn the LED on (LOW is the voltage level)
                   delay(delayTime); 
                   digitalWrite(led0, LOW);   // turn the LED on (LOW is the voltage level)
                   digitalWrite(led1, HIGH);  // turn the LED on (HIGH is the voltage level)
                   digitalWrite(led2, LOW);   // turn the LED on (LOW is the voltage level)
                   delay(delayTime);
                   digitalWrite(led0, LOW);   // turn the LED on (LOW is the voltage level)
                   digitalWrite(led1, LOW);   // turn the LED on (LOW is the voltage level)
                   digitalWrite(led2, HIGH);  // turn the LED on (HIGH is the voltage level)
                   delay(delayTime);

               }//END CODE
RESULT:

![LED Light On](https://github.com/sparedes9/MTEC2250/blob/master/StopLightLED.jpg)
<b>______________________________________________________________________________</b>
CODE: <b>LED & BUTTON PRESS</b>


                const int ledPin = 13;
                const int switchPin = 2;
                int switchRead = 0;

                void setup() {
                // put your setup code here, to run once:
                   pinMode(ledPin, OUTPUT);
                   pinMode(switchPin, INPUT);
                   Serial.begin(9600);                    //Serial read will begin at 9600 BAUD
                }

                void loop() {
                // put your main code here, to run repeatedly:
                //digitalWrite(ledPin, HIGH);            //Begin with the LED ON automatically
                   switchRead = digitalRead(switchPin);  
                   Serial.println(switchRead);           //This prints on the results Serial Monitor

                   if (switchRead == 1) {
                   digitalWrite(ledPin, HIGH);           //LED will turn ON when button is pushed down

                   }//END 1st IF
                   if (switchRead == 0) {
                   digitalWrite(ledPin, LOW);           //LED will turn OFF when button is released

                   }//END 2nd IF
                 }//END CODE

RESULT:

![LED Light On](https://github.com/sparedes9/MTEC2250/blob/master/LED_Btn.jpg)
<b>______________________________________________________________________________</b>
CODE: <b>LED & BUTTON PRESS x2</b>

                const int ledPin = 13;
                const int ledPin2 = 12;
                const int switchPin = 2;
                int switchRead = 0;
                boolean pressing = false;
                int counter = 0;

                void setup() {
                // put your setup code here, to run once:
                   pinMode(ledPin, OUTPUT);
                   pinMode(switchPin, INPUT);
                   Serial.begin(9600);                    //Serial read will begin at 9600 BAUD
                }

                void loop() {
                //put your main code here, to run repeatedly:
                //digitalWrite(ledPin, HIGH);            //Begin with the LED ON automatically
                switchRead = digitalRead(switchPin);

                //Serial.println(switchRead);           //This prints on the results Serial Monitor

                if (switchRead == 1) {
                   pressing = true;
                }

                if (switchRead == 0 && pressing == true) {
                   pressing = false;
                   counter++;
                   Serial.println(counter);
                }

                if (counter == 1) {
                   digitalWrite(ledPin, HIGH);
                   digitalWrite(ledPin2, LOW);
                } else if (counter == 2) {
                   digitalWrite(ledPin, LOW);
                   digitalWrite(ledPin2, HIGH);
                } else {
                   counter = 0;
                   digitalWrite(ledPin, LOW);
                   digitalWrite(ledPin2, LOW);
                   }//END IF-ELSE
                }//END CODE