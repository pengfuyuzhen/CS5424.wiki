**Team Members**

Fuyuzhen Peng (fp73)<br/>
Yuhui Dai (yd229)<br/>
Yuxiang Zhu (yz2329)<br/>

## **Design point of view (what are you designing the interactive device for)**

We are designing a simple piano that will teach users how to play the piano through a LED matrix interface that indicates when to press what key to produce sounds. Learning how to play piano traditionally is expensive, one could hire a teacher, or purchase a keyboard and learn how to play it online. Our goal is to provide a cheap and fun way to learn how to play some simple tunes on a piano through a cardboard keyboard and a LED gaming interface.

To produce sound, we use direct files we downloaded from online to produce each node. For the LED display, we purchased a LED matrix and followed the online tutorial to adjust our design. Arduino connects to the physical keys, and the board is laser-cut cardboard.

## **Verplank diagram**
<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_05DB41344DA09C88DD6B367D2C2688985B7B6B2CAAEEE0DCEC311CDE609EA4CF_1525889889642_diagram.jpg" width="550">

## **Photos of paper prototype**
<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_05DB41344DA09C88DD6B367D2C2688985B7B6B2CAAEEE0DCEC311CDE609EA4CF_1525889846660_paper.jpg" width="360">

## **Illustrator file of the piano design**
<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_05DB41344DA09C88DD6B367D2C2688985B7B6B2CAAEEE0DCEC311CDE609EA4CF_1525890227450_v1.png" width=300>
<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_05DB41344DA09C88DD6B367D2C2688985B7B6B2CAAEEE0DCEC311CDE609EA4CF_1525890230623_v2.png" width=300>

Left: v1, Right: v2 (more compact, shorter key travel)

## **Arduino prototype**
<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_05DB41344DA09C88DD6B367D2C2688985B7B6B2CAAEEE0DCEC311CDE609EA4CF_1525890370107_IMG_5359.JPG" width=400>

## **The final product**
<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_05DB41344DA09C88DD6B367D2C2688985B7B6B2CAAEEE0DCEC311CDE609EA4CF_1525890436497_final.jpg" width=400>

**[Video demo #1](https://youtu.be/2c9gF6KT3w8)**<br/>
**[Video demo #2](https://youtu.be/6voOkVceP9g)**

## **State diagram**
<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_05DB41344DA09C88DD6B367D2C2688985B7B6B2CAAEEE0DCEC311CDE609EA4CF_1525890517651_diagram.jpg" width=550>

We used 2 raspberry pi to power our design. One connects the Arduino (which connects to the physical keyboard) to the speaker, thus producing better sound. Another Pi powers the LED display to create gaming effect, which indicates to users which key to press.

## **Project code**
**sensor code**
```c
const int doPin = 8;
const int rePin = 9;
const int miPin = 10;
const int faPin = 4;
const int soPin = 5;
const int laPin = 6;
const int tiPin = 7;
const int b1Pin = 2;
const int b2Pin = 3;
const int b3Pin = 11;
const int b4Pin = 12;
const int b5Pin = 13;

int ready_for_next_note = true;

String notes[12] = { "DO", "B1", "RE", "B2", "MI", "FA", "B3", "SO", "B4", "LA", "B5", "TI"};

void setup() {
  Serial.begin(115200);
}

void play_note(int note, bool ready_for_next_note){
  if (digitalRead(note) == HIGH && ready_for_next_note){
    ready_for_next_note = false;
    Serial.println(notes[note-2]);
  }
}

void check_ready(){
  ready_for_next_note = true;
  for(int i = 2; i<= 13; i++){
    if (digitalRead(i) == HIGH){
      ready_for_next_note = false;    
    }
  }
}

void loop() {
  for(int i = 2; i<= 13; i++){
    play_note(i, ready_for_next_note);
  }
  check_ready();
  delay(30);
}
```
----------
**python code**
```python
import pygame
import pygame.midi
import pygame.mixer
from time import sleep
import RPi.GPIO as GPIO
from sys import exit
import serial
from playsound import playsound


port = serial.Serial("/dev/ttyUSB0", baudrate=115200)
pygame.mixer.init(48000, -16, 1, 1024)

print "Songs Ready."

while True:

   try:
      rcv = port.readline()[:2]
      print rcv
      if (rcv == "DO"):
         pygame.mixer.music.load("newsounds/Do.mp3")
         pygame.mixer.music.play()
      if (rcv == "RE"):
         pygame.mixer.music.load("newsounds/Re.mp3")
         pygame.mixer.music.play()
      if (rcv == "MI"):
         pygame.mixer.music.load("newsounds/Mi.mp3")
         pygame.mixer.music.play()
      if (rcv == "FA"):
         pygame.mixer.music.load("newsounds/Fa.mp3")
         pygame.mixer.music.play()
      if (rcv == "SO"):
         pygame.mixer.music.load("newsounds/So.mp3")
         pygame.mixer.music.play()
      if (rcv == "LA"):
         pygame.mixer.music.load("newsounds/La.mp3")
         pygame.mixer.music.play()
      if (rcv == "TI"):
         pygame.mixer.music.load("newsounds/Ti.mp3")
         pygame.mixer.music.play()
      if (rcv == "B1"):
         pygame.mixer.music.load("newsounds/B1.mp3")
         pygame.mixer.music.play()
      if (rcv == "B2"):
         pygame.mixer.music.load("newsounds/B2.mp3")
         pygame.mixer.music.play()
      if (rcv == "B3"):
         pygame.mixer.music.load("newsounds/B3.mp3")
         pygame.mixer.music.play()
      if (rcv == "B4"):
         pygame.mixer.music.load("newsounds/B4.mp3")
         pygame.mixer.music.play()
      if (rcv == "B5"):
         pygame.mixer.music.load("newsounds/B5.mp3")
         pygame.mixer.music.play()
   except KeyboardInterrupt:
      exit()
```