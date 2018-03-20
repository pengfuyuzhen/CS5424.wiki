# Lab #5
Fuyuzhen Peng
Partner: Yuxiang Zhu

# **Part A. Writing to the Serial Monitor**
## a. Based on the readings from the serial monitor, what is the range of the analog values being read?

From 0 to 1023.

## b. How many bits of resolution does the analog to digital converter (ADC) on the Arduino have(hint: where might you look to find this sort of thing)? How many are you using with the range of values you're seeing?

ADC has a 10-bit resolution.
We’re using 10 bits.

# **Part B. Voltage Varying Sensors**
## **1. IR Distance Sensor**
## a. Describe the voltage change over the sensing range of the sensor. A sketch of voltage vs. distance would work also. Does it match up with what you expect from the datasheet?
![](https://d2mxuefqeaa7sj.cloudfront.net/s_71F09F3ED4CBF15E4E41C930C07DF8B877C62FC00B8DAFF082C53D6B25FE84B8_1521138849794_Scannable+Document+2+on+Mar+15+2018+at+2_30_35+PM.jpg)


It does match up well with the data sheet.

## **2. Accelerometer**
## a. Include your accelerometer read-out code in your write-up.
![](https://d2mxuefqeaa7sj.cloudfront.net/s_71F09F3ED4CBF15E4E41C930C07DF8B877C62FC00B8DAFF082C53D6B25FE84B8_1521501402136_Screen+Shot+2018-03-19+at+7.14.59+PM.png)

----------
```c++
#include <LiquidCrystal.h>

const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

// these constants describe the pins. They won't change:
const int xpin = A1;                  // x-axis of the accelerometer
const int ypin = A2;                  // y-axis
const int zpin = A3;                  // z-axis (only on 3-axis models)

void setup() {
  Serial.begin(9600);
  lcd.begin(16, 2);
}

void loop() {
  printToSerialMonitor();
  lcd.setCursor(0, 0);
  lcd.print("x:");
  lcd.setCursor(2, 0);
  lcd.print(analogRead(xpin));
  lcd.setCursor(8, 0);
  lcd.print(" y:");
  lcd.setCursor(10, 0);
  lcd.print(analogRead(ypin));
  lcd.setCursor(0, 1);
  lcd.print(" z:");
  lcd.print(analogRead(zpin));
}

void printToSerialMonitor() {
  Serial.print("x: ");
  Serial.print(analogRead(xpin));
  Serial.print("\t");
  Serial.print("y: ");
  Serial.print(analogRead(ypin));
  Serial.print("\t");
  Serial.print("z: ");
  Serial.print(analogRead(zpin));
  Serial.println();
}
```
# **Part C. Count/Time-Based Sensors**
## **1. Rotary Encoder**
----------
![Circuit](https://d2mxuefqeaa7sj.cloudfront.net/s_71F09F3ED4CBF15E4E41C930C07DF8B877C62FC00B8DAFF082C53D6B25FE84B8_1521140015636_IMG_5330.jpg)
![Output](https://d2mxuefqeaa7sj.cloudfront.net/s_71F09F3ED4CBF15E4E41C930C07DF8B877C62FC00B8DAFF082C53D6B25FE84B8_1521140026323_Screen+Shot+2018-03-15+at+2.52.14+PM.png)

# **Part D. Logging values to the EEPROM and reading them back**
## **1. Design your logger**
## a. Turn in a copy of your final state diagram.
![](https://d2mxuefqeaa7sj.cloudfront.net/s_71F09F3ED4CBF15E4E41C930C07DF8B877C62FC00B8DAFF082C53D6B25FE84B8_1521523028896_WechatIMG136.jpeg)

## **2. Reading and writing values to the Arduino EEPROM**
## a. How many byte-sized data samples can you store on the Atmega328?

1024.

## b. How would you get your analog data from the ADC to be byte-sized?

Since the analog data is between 0-1023, I can divide the data by 4. 

## **4. Create your data logger!**
## a. Use the lab camera or your own camera/cell phone to record and upload a short demo video of your logger in action.

We implemented a simplified version of a digital piano with 7 notes, and it also has playback ability. Here’s the circuit we’ve built.

----------
![](https://d2mxuefqeaa7sj.cloudfront.net/s_71F09F3ED4CBF15E4E41C930C07DF8B877C62FC00B8DAFF082C53D6B25FE84B8_1521522964316_IMG_5359.JPG)

- [**LINK TO DEMO VIDEO**](https://drive.google.com/file/d/13jkuhC9q3ww2qvKpOJH0a8v9csyR3AVy/view?usp=sharing)
----------
```c++
#include <LiquidCrystal.h>
#include <EEPROM.h>

// LCD
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

// Pins
const int doPin = A5;
const int rePin = A4;
const int miPin = A3;
const int faPin = A2;
const int soPin = A1;
const int laPin = A0;
const int tiPin = 9;
const int playbackPin = 6;
const int audioPin = 8;

// Durations
const int noteDuration = 500;

// Notes {do, re, mi fa, so, la, ti}
int notes[7] = {262, 294, 330, 349, 392, 440, 494};

const int DO = 0;
const int RE = 1;
const int MI = 2;
const int FA = 3;
const int SO = 4;
const int LA = 5;
const int TI = 6;

int addr = 0;

void setup() {
  lcd.begin(16, 2);
  Serial.begin(9600);
}

void loop() {
  lcd.setCursor(0, 0);
  lcd.print("Now playing:");
  lcd.setCursor(0, 1);

  if (analogRead(doPin) == 0) {
    playAndSaveNote(DO);
  } else if (analogRead(rePin) == 0) {
    playAndSaveNote(RE);
  } else if (analogRead(miPin) == 0) {
    playAndSaveNote(MI);
  } else if (analogRead(faPin) == 0) {
    playAndSaveNote(FA);
  } else if (analogRead(soPin) == 0) {
    playAndSaveNote(SO);
  } else if (analogRead(laPin) == 0) {
    playAndSaveNote(LA);
  } else if (digitalRead(tiPin) == 0) {
    playAndSaveNote(TI);
  } else {
    lcd.print("-");
    noTone(audioPin);
  }

  if (digitalRead(playbackPin) == 0) {
    lcd.setCursor(0, 0);
    lcd.print("Replaying...");
    for (int i = 0; i < addr; i++) {
      tone(audioPin, notes[EEPROM.read(i)], noteDuration * 0.5);
      delay(noteDuration * 0.5);
    }
  }
}

void playAndSaveNote(int note) {
  lcd.print(note);
  tone(audioPin, notes[note], noteDuration);
  EEPROM.write(addr++, note);
  delay(noteDuration);
}
```
