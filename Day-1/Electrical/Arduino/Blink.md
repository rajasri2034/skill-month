// Assign a readable name to digital pin 8
const int ledPin = 8;

void setup() {
  // Configure digital pin 8 as an output
  pinMode(ledPin, OUTPUT);
}

void loop() {
  digitalWrite(ledPin, HIGH);  // Turn the LED ON (apply 5V)
  delay(1000);                 // Wait for 1000 milliseconds (1 second)
  digitalWrite(ledPin, LOW);   // Turn the LED OFF (apply 0V)
  delay(1000);                 // Wait for 1000 milliseconds (1 second)
}

//This is a arduino code 