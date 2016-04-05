[HOME](https://github.com/sparedes9/MTEC2250/wiki)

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

               // wait for a second
               }//END COD

CODE: <b>LED & BUTTON PRESS</b>


                const int ledPin = 13;
                const int switchPin = 2;
                int switchRead = 0;

                void setup() {
                // put your setup code here, to run once:
                   pinMode(ledPin, OUTPUT);
                   pinMode(switchPin, INPUT);
                   Serial.begin(9600);
                }

                void loop() {
                // put your main code here, to run repeatedly:
                //digitalWrite(ledPin, HIGH);
                   switchRead = digitalRead(switchPin);
                   Serial.println(switchRead);

                   if (switchRead == 1) {
                   digitalWrite(ledPin, HIGH);

                   }
                   if (switchRead == 0) {
                   digitalWrite(ledPin, LOW);

                   }
                 }//END