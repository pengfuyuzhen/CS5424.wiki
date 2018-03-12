# Lab #4
Fuyuzhen Peng

# **Part A. Revisiting Blink**
# 1. Blinking LEDs with Arduino
## a. What line(s) of code do you need to change to make the LED blink (like, at all)?
```c++ 
    digitalWrite(LED_BUILTIN, HIGH);
    digitalWrite(LED_BUILTIN, LOW);
```
## b. What line(s) of code do you need to change to change the rate of blinking?
```c++ 
    delay(1000);
```
## c. What circuit element would you want to add to protect the board and external LED?

I’d want to add a resistor to protect other elements.

# 2. Digitally toggle LEDs on and off using the Arduino
## a. Which lines do you need to modify to correspond with your button and LED pins?
```c++
    const int buttonPin = 2;
    const int ledPin =  9;
```
## b. Modify the code or the circuit so that the LED lights only while the button is depressed. Include your code in your lab write-up.

![Circuit Diagram](https://d2mxuefqeaa7sj.cloudfront.net/s_56F1DCBDAF5B1B2E45C806A712F82D1253425ED299AF38F93612A28C8F37A213_1520480758241_LEDandButton_schem.png)
```c++
    // constants won't change. They're used here to set pin numbers:
    const int buttonPin = 2;     // the number of the pushbutton pin
    const int ledPin =  9;      // the number of the LED pin
    
    // variables will change:
    int buttonState = 0;         // variable for reading the pushbutton status
    
    void setup() {
      // initialize the LED pin as an output:
      pinMode(ledPin, OUTPUT);
      // initialize the pushbutton pin as an input:
      pinMode(buttonPin, INPUT);
    }
    
    void loop() {
      // read the state of the pushbutton value:
      buttonState = digitalRead(buttonPin);
    
      if (buttonState == HIGH) {
        digitalWrite(ledPin, LOW);
      } else {
        digitalWrite(ledPin, HIGH);
      }
    }
```
# 3. Fading LEDs on and off using Arduino
## a. Which line(s) of code do you need to modify to correspond with your LED pin?
```c++   
 int led = 9;           // the PWM pin the LED is attached to
```
## b. How would you change the rate of fading?

There are 2 places in the code where I can make changes to adjust the rate of fading, they are the `fadeAmount` as well as `delay`.

```c++ 
    int fadeAmount = 5; // how many points to fade the LED by
    // and
    delay(30); // wait for 30 milliseconds to see the dimming effect
```
# **Part B. Advanced Inputs**
# 1. Potentiometer
## a. Post a copy of your new code in your lab write-up.
```c++ 
    int sensorPin = A0;    // select the input pin for the potentiometer
    int ledPin = 9;      // select the pin for the LED
    int sensorValue = 0;  // variable to store the value coming from the sensor
    float sensorValueMax = 1023.0; // sensor's max value
    int brightness = 0; // bridgtness of the LED
    
    void setup() {
      // declare the ledPin as an OUTPUT:
      pinMode(ledPin, OUTPUT);
    }
    
    void loop() {
      // read the value from the sensor:
      sensorValue = analogRead(sensorPin);
      brightness = sensorValue / sensorValueMax * 255;
      analogWrite(ledPin, brightness);
    }
```
# 2. Force Sensitive Sensor
## a. What resistance values do you see from your force sensor?

When no force is applied, the LED had 0 brightness, and the sensor value read 0, indicating the resistance is infinity; when enough force is applied, sensor value read ~1000.

## b. What kind of relationship does the resistance have as a function of the force applied?

It’s not linear. $$$$**Δ**resistance is sensitive to **Δ**force small amount of force is applied, but it's not very sensitive to **Δ**force when force is strong.

![](https://d2mxuefqeaa7sj.cloudfront.net/s_56F1DCBDAF5B1B2E45C806A712F82D1253425ED299AF38F93612A28C8F37A213_1520567567519_graph.png)

## c. Can you change the LED fading code values so that you get the full range of output voltages from using your FSR?

Yes. I noticed that when I try to apply a large amount of force, sensor value reaches ~1000. So by adjusting how brightness is calculated, I’m able to get the full range of voltages using the FSR.

```c++ 
    int sensorPin = A0;    // select the input pin for the potentiometer
    int ledPin = 9;      // select the pin for the LED
    int sensorValue = 0;  // variable to store the value coming from the sensor
    float sensorValueMax = 1023.0; // sensor's max value
    float sensorValueThreshold = 1000.0;
    int brightness = 0; // bridgtness of the LED
    
    void setup() {
      // declare the ledPin as an OUTPUT:
      pinMode(ledPin, OUTPUT);
    }
    
    void loop() {
      // read the value from the sensor:
      sensorValue = analogRead(sensorPin);
      if (sensorValue >= sensorValueThreshold) {
        sensorValue = sensorValueMax;
      }
    
      brightness = sensorValue / sensorValueMax * 255;
      analogWrite(ledPin, brightness);
    }
```
# **Part C. Writing to the LCD**
## a. What voltage level do you need to power your display? 

Voltage for powering the display - 5.0V

## a2. What voltage level do you need to power the display backlight?

Voltage for powering the backlight - 3.3V

## b. What was one mistake you made when wiring up the display? How did you fix it?

At first at started wiring up the LCD one pin after another without looking at the whole schematic, so it ended up leaving very no room for wiring up the last few pins. Then I re-do the whole wiring so that everything laid out nicely.

## c. What line of code do you need to change to make it flash your name instead of "Hello World"?
```c++ 
    lcd.print("Tom Peng");
```
## d. Include a copy of your Lowly Multimeter code in your lab write-up.
```c++ 
    #include <LiquidCrystal.h>
    
    // initialize the library by associating any needed LCD interface pin
    // with the arduino pin number it is connected to
    const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
    LiquidCrystal lcd(rs, en, d4, d5, d6, d7);
    int sensorPin = A0;    // select the input pin for the potentiometer
    int sensorValue = 0;
    
    void setup() {
      // set up the LCD's number of columns and rows:
      lcd.begin(16, 2);
    }
    
    void loop() {
      int value = analogRead(sensorPin);
      if (value != sensorValue) {
        lcd.clear();
        lcd.print(value);
        sensorValue = value;
      }
    }
```
## e. Include a copy of your FSR thumb wrestling code in your lab write-up.
```c++ 
    #include <LiquidCrystal.h>
    
    const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
    LiquidCrystal lcd(rs, en, d4, d5, d6, d7);
    int fsrPin1 = A1;
    int fsrPin2 = A2;
    
    void setup() {
      lcd.begin(16, 2);
    }
    
    void loop() {
      lcd.setCursor(0, 0);
      lcd.print("p1-");
      lcd.setCursor(3, 0);
      lcd.print(analogRead(fsrPin1));
      lcd.setCursor(0, 1);
      lcd.print("p2-");
      lcd.setCursor(3, 1);
      lcd.print(analogRead(fsrPin2));
    }
```
# **Part D. Timer**
## a. Make a short video showing how your timer works, and what happens when time is up!

I used the FSR as an input device to set the countdown value, depending on the amount of force applied. When time’s up, a LED will light up.

[**Watch video**](https://drive.google.com/file/d/149nmLcx8klh9K-03rjHTbGKdj1ETNSvV/view?usp=sharing)
```c++ 

    #include <LiquidCrystal.h>
    
    const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
    LiquidCrystal lcd(rs, en, d4, d5, d6, d7);
    int ledPin = A1;
    int sensorPin = A2;
    int forceValue = 0;
    int timeValue = -1;
    
    void setup() {
      pinMode(ledPin, OUTPUT);
      lcd.begin(16, 2);
      lcd.print("Press!");
    }
    
    void loop() {
      // Time's up already
      if (digitalRead(ledPin) > 0) {
        return;
      }
      
      // Start count down if timer is set
      if (timeValue > 0) {
        return countDown();
      } else if (timeValue == 0) {
        // Alert when time's up
        digitalWrite(ledPin, HIGH);
        lcd.clear();
        lcd.setCursor(0, 0);
        lcd.print("Time's up!");
      }
     
      int currentValue = analogRead(sensorPin) * 0.012;
      if (currentValue == forceValue) {
        return;
      }
    
      // Display the amount of force applied
      if (currentValue > forceValue) {
        displayForceValue(currentValue);
        forceValue = currentValue;
      } else {
        // User has likely let go of the FSR, set timer value
        timeValue = forceValue;
      }
    }
    
    void displayForceValue(int forceValue) {
      lcd.clear();
      lcd.setCursor(0, 0);
      lcd.print("Press!");
      lcd.setCursor(0, 1);
      lcd.print(forceValue);
    }
    
    void countDown() {
      delay(1000);
      lcd.clear();
      lcd.setCursor(0, 0);
      lcd.print("Count down!");
      lcd.setCursor(0, 1);
      lcd.print(--timeValue);
    }
```