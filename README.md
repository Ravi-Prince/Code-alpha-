# Code-alpha-
// TASK 2: Simple Sensor-Based LED Control
// Hardware: Arduino Uno + TMP36 Sensor + 1 LED

const int sensorPin = A0;  // TMP36 connected to Analog A0
const int ledPin    = 13;  // LED connected to Digital 13

// Set the temperature limit to turn the LED on (in Celsius)
const float temperatureLimit = 40.0; 

void setup() {
  Serial.begin(9600);       // Starts the Serial Monitor
  pinMode(ledPin, OUTPUT);  // Configures the LED pin as an output
}

void loop() {
  // 1. Read raw data from sensor (0 to 1023)
  int rawReading = analogRead(sensorPin);
  
  // 2. Convert raw data to voltage
  float voltage = rawReading * (5.0 / 1023.0);
  
  // 3. Convert voltage to actual Celsius temperature
  float temperatureC = (voltage - 0.5) * 100.0;
  
  // 4. Print data to the screen so you can take a screenshot
  Serial.print("Current Temp: ");
  Serial.print(temperatureC);
  Serial.println(" C");
  
  // 5. Logic: Turn LED On or Off based on temperature
  if (temperatureC >= temperatureLimit) {
    digitalWrite(ledPin, HIGH);  // Turn the LED ON
    Serial.println(">> ALERT! LED IS ON <<");
  } 
  else {
    digitalWrite(ledPin, LOW);   // Turn the LED OFF
    Serial.println("Status: Normal (LED OFF)");
  }
  
  delay(1000); // Wait 1 second before checking again
}
