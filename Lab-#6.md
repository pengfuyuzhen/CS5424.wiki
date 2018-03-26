- Fuyuzhen Peng
- Partner: Yuxiang Zhu

## **Part A. Node Canvas**
### 1. Where in this code does the drawing occur?
```c++
ctx.lineCap = 'round';
ctx.lineJoin = 'round';
ctx.fillStyle = ctx.strokeStyle = COLOUR;
ctx.lineWidth = radius;
ctx.beginPath();  //begin a adrawing
ctx.moveTo( previousPosition[0], previousPosition[1] ); // from
ctx.lineTo( pos[0],  pos[1]); // to
ctx.stroke(); // and only draw a stroke
```
### 2. What are the inputs to the drawing function?

The drawing function needs a new position to land the stroke `newPosition`, a position of previous stroke `previousPosition`, and the radius of the stroke `radius`.

### 3. How can the screen be cleared?

It is done using the following snippet.
```c++
socket.on('reset', function() { // on a 'reset' message clean and reste firstMessage
  firstMessage=true;
  ctx.clear();
});
```
## **Part B. Etch a Sketch**
### a. Describe which sensors you are using as inputs and why.
- Accelerometer
  - It has x and y values as output, which fits x-y coordinates on the canvas.
- Button
  - A physical button to reset the canvas.
- FSR
  - Mimics user holding a pen/brush. When there’s force detected, we assume that the user wants to draw.
### b. In what format does the server expect the X & Y values from the Arduino?

The server expects a `String` with format `x,y`, as indicated by the following line of code.
```c++
var transmitData = [data.split(',')[0],data.split(',')[1]];
```
### c. What else does the Arduino need to do? The sensorCode folder has an almost working example.

The Arduino needs to read the data from the accelerometer, the FSR, and the button then writes these data to the serial port.

### d. What range of output X & Y values do you need? Is it better to map the values from the inputs to the outputs in the Arduino code, the Node code or Client code? Why?

The range depends on the size of the canvas. In our case, the canvas size is (1000, 1000), so we are mapping X and Y to such range.

It’s better to do the mapping in the client code because a different client might have a different usage of the Arduino data, thus each client can map the data based on its own desire. The job of Arduino, in this case, is to output raw sensor value in the format that the API understands.

### e. How often do you need to be sending data from the Arduino?

To provide a comfortable frame rate, we are creating a 10 ms delay between each loop.

### f. Include a copy of the Arduino code, and a copy of your Server and client-side code.
- [**Arduino code**](https://github.com/pengfuyuzhen/etch-a-sketch/blob/master/sensorCode/sensorCode.ino)
- [**Server code**](https://github.com/pengfuyuzhen/etch-a-sketch/blob/master/server.js#L38)
- [**Client code**](https://github.com/pengfuyuzhen/etch-a-sketch/blob/master/public/client.js)
## **Part C. Make it yours**

Features

- Random color after every reset
- FSR to control stroke width

[**Video**](https://drive.google.com/file/d/1I8U2rCxJvacfygdcBfwQ1BKzdsWPsXZ7/view?usp=sharing)