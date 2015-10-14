const int  buttonPin = 6;    // the pin that the pushbutton is attached to
const int ledPin2 = 2;
const int ledPin3 = 3;
const int ledPin4 = 4;// the pin that the LED is attached to
const int ledPin5 = 5;
// Variables will change:
int buttonPushCounter = 0;   // counter for the number of button presses
int buttonState = 0;         // current state of the button
int lastButtonState = 0;     // previous state of the button

void setup() {
  // initialize the button pin as a input:
  pinMode(buttonPin, INPUT);
  // initialize the LED as an output:
  pinMode(ledPin2, OUTPUT);
  pinMode(ledPin3, OUTPUT);
  pinMode(ledPin4, OUTPUT);
  // initialize serial communication:
  Serial.begin(9600);
}


void loop() {
  // read the pushbutton input pin:
  buttonState = digitalRead(buttonPin);

  // compare the buttonState to its previous state
  if (buttonState != lastButtonState) {
    // if the state has changed, increment the counter
    if (buttonState == HIGH) {
      // if the current state is HIGH then the button
      // wend from off to on:
      buttonPushCounter++;
      Serial.println("on");
      Serial.print("number of button pushes:  ");
      Serial.println(buttonPushCounter);
    } else {
      // if the current state is LOW then the button
      // wend from on to off:
      Serial.println("off");
    }
    // Delay a little bit to avoid bouncing
    delay(50);
  }
  // save the current state as the last state,
  //for next time through the loop
  lastButtonState = buttonState;


  // turns on the LED every four button pushes by
  // checking the modulo of the button push counter.
  // the modulo function gives you the remainder of
  // the division of two numbers:
  if (buttonPushCounter == 1) {
    digitalWrite(ledPin4, HIGH);
   //Serial.println("turn led off");
  } else if
  (buttonPushCounter == 2){
    digitalWrite(ledPin3, HIGH);
  }else if
   (buttonPushCounter == 3){
    digitalWrite(ledPin2, HIGH);
   }else if
   (buttonPushCounter == 4) {
    digitalWrite(ledPin4, HIGH);
   }
  else if
  (buttonPushCounter == 5){
  digitalWrite(ledPin5, HIGH);
  }
}