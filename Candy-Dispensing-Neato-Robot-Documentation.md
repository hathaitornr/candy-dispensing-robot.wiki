**By: Hathaitorn Rojnirun (hr346) and Daren Liu (drl232)**

## Finished Product

### Final Design

<img src="https://github.com/darenl/node-neato/blob/master/images/final-dispenser.jpg" width=300 height=400/>
<img src="https://github.com/darenl/candy-dispensing-robot/blob/master/images/final.png" width=140 height=400/><br>

### Video

Candy Dispensing Robot: [Link](https://drive.google.com/file/d/1j0abdHWvuZ-SIGjCflswKtyhdRG3Yqzm/view?usp=sharing)

Inside Mechanism: [Link](https://drive.google.com/file/d/12Op1PEqZlEchBvU71jgIjS7_G3bK80Bs/view?usp=sharing)

## Background

Our final project is, simply put, a robot that dispenses different candies. The Neato robot and initial code is provided to us by Nik while the candy dispenser was designed and built by us.

### Design Point of View

#### Here is our initial sketch:

<img src="https://github.com/darenl/node-neato/blob/master/images/candy-dispenser-design.png" width=490 height=300 /><br>

#### Neato Idea:

<img src="https://github.com/darenl/node-neato/blob/master/images/neato-diagram.png" width=488 height=250 /><br>

The Neato robot is controlled via commands sent to it by a Raspberry Pi, connected via micro USB. After sshing into the Pi, the user can run the Node.js code and provide keyboard inputs (WASD) to control the robot. This code was provided to us by Nik. In addition, the Node.js application contains a web interface that can be accessed via laptop or mobile device to allow the user to control the robot.

#### Candy Dispenser Idea:

<img src="https://github.com/darenl/node-neato/blob/master/images/dispenser-diagram.png" width=600 height=295 /><br>

The candy dispenser is operated by the Arduino and uses button inputs that, when pushed, will cause a servo to rotate, releasing candy into an open space. There are 3 separate compartments for 3 different types of candies, each one having a button input and servo.

### Verplank Diagram
<img src="https://github.com/darenl/candy-dispensing-robot/blob/master/images/Verplank_Diagram.jpg" width=700 height=534/>

### State Diagram
<img src="https://github.com/darenl/candy-dispensing-robot/blob/master/images/State_Diagram.png" width=700 height=334/>

## Neato Robot

### Final Design

#### Front and back of the stand
<img src="https://github.com/darenl/node-neato/blob/master/images/front.jpg" width=300 height=400/>
<img src="https://github.com/darenl/node-neato/blob/master/images/back.jpg" width=300 height=400/><br>

The stand was made from cardboard and for the purposes of making the robot taller so that the dispenser would be closer to eye level with users.

#### Neato w/ and w/o stand
<img src="https://github.com/darenl/node-neato/blob/master/images/neato.jpg" width=300 height=400/>
<img src="https://github.com/darenl/node-neato/blob/master/images/neato-w-stand.jpg" width=300 height=400/><br>

The dirt tray bin area in the Neato robot is removable and provides enough space to fit the Raspberry Pi and an external power station. The bottom of the stand also contains an opening so that the Pi and power stations are easily accessible.

### Neato Code

#### Server-side code (Connection to Neato robot)
##### (Provided by Nik)
```
var SerialPort = require("serialport");
var keypress = require('keypress');
var express = require('express');
var app = express();
var http = require('http').Server(app); // connects http library to server
var io = require('socket.io')(http);
var serverPort = 8000;

app.use(express.static('public')); // find pages in public directory

// start the server and say what port it is on
http.listen(serverPort, function() {
  console.log('listening on *:%s', serverPort);
});

// Socket server
io.on('connection', function(socket){
  console.log("Connected");
  
  socket.on('info', function(data){
    console.log("info:", data);
    drive(10,10,100);
  });

  //drive messages
  socket.on('drive', function(data){
    console.log("drive:", data);
    drive(data.LWheelDist, data.RWheelDist, data.Speed);
  });

  socket.on('move', function(direction){
    console.log(direction);
    driveKey({'name': direction});
  });

  socket.on('disconnect', function(){});
});


// make `process.stdin` begin emitting "keypress" events
keypress(process.stdin);

// listen for the "keypress" event
process.stdin.on('keypress', function (ch, key) {
  console.log('got "keypress"', key);
  driveKey(key);
  if (key && key.ctrl && key.name == 'c') {
    process.stdin.exit();
  }
});

process.stdin.setRawMode(true);
process.stdin.resume();

// Setup the connection to the Neato
var port = new SerialPort("/dev/ttyACM0", {
  baudRate: 115200
});

// Open the port and put the robot into testmode ON so we can drive
port.on('open', function() {
  port.write('testmode on' + '\n', function(err) {
    if (err) {
      return console.log('Error on write: ', err.message);
    }
    console.log('Neato Ready!');
  });

  //testPath();
});

// open errors will be emitted as an error event
port.on('error', function(err) {
  console.log('Error: ', err.message);
})

// drive the robot on a sample path
function testPath() {
  port.write('SetMotor LWheelDist 500 RWheelDist 500 Speed 50' + '\n');
}

// drive the robot from messsages
function drive(LWheelDist, RWheelDist, Speed) {
  console.log('SetMotor LWheelDist ' + LWheelDist + 
             ' RWheelDist ' + RWheelDist + ' Speed ' + Speed + '\n')
  port.write('SetMotor LWheelDist ' + LWheelDist + 
             ' RWheelDist ' + RWheelDist + ' Speed ' + Speed + '\n');
}


//drive the robot with keypresses
function driveKey(key) {
  var dist = 20;
  switch (key.name) {
    case 'w': //fwd
      port.write('SetMotor LWheelDist 20 RWheelDist 20 Speed 100' + '\n');
      break;
    case 'a': //left
      port.write('SetMotor LWheelDist -20 RWheelDist 20 Speed 100' + '\n');
      break;
    case 's': //back
      port.write('SetMotor LWheelDist -20 RWheelDist -20 Speed 100' + '\n');
      break;
    case 'd': //right
      port.write('SetMotor LWheelDist 20 RWheelDist -20 Speed 100' + '\n');
      break;
    case 'q': //slight - left
      port.write('SetMotor LWheelDist 10 RWheelDist 20 Speed 100' + '\n');
      break;
    case 'e': //slight - right
      port.write('SetMotor LWheelDist 20 RWheelDist 10 Speed 100' + '\n');
      break;
    //default:

  }
}
```
#### Client-Side (Controller Interface)

##### Client.js
```
// WebSocket connection setup
var socket = io();

// send out LedOn message over socket
function move(direction){
  socket.emit('move', direction);
}
```

##### Index.html
```
<!doctype html>
<html>
    <head>
        <meta charset="utf8"/>
        <title>Neato Pilot</title>
        <script src="/socket.io/socket.io.js"></script>
        <link rel="stylesheet" type="text/css" href="base.css" />
    </head>
    <body>
        <body>
        <div style="margin: 0 auto; text-align: center;">
           <button onclick="move('w')">&uarr;</button><br><br>
	         <button onclick="move('a')">&larr;</button>
           <button onclick="move('d')">&rarr;</button><br><br>
           <button onclick="move('s')">&darr;</button>
           <br>
           <script src="client.js"></script>
        </div>
    </body>
</html>
```

##### Base.css
```
button{
	text-align: center;
	color: white;
	background-color: #008CBA;
	border: none;
	font-size: 48px;
	padding: 50px 56px;
	border-radius: 20px;
	vertical-align: middle;
	margin-left: 120px;
	margin-right: 120px;
	font-weight: bold;
	transition-duration: 0.4s;
}

button:hover {
    background-color: white; /* Green */
    color: #008CBA;
    border: 1px solid black;
}
```
## Candy Dispenser

### Final Design

#### Dispenser
<img src="https://github.com/darenl/node-neato/blob/master/images/dispenser.jpg" width=300 height=400/><br>

Following our original design, the dispenser is divided into 3 separate compartments, each with a small breadboard connected to a button, and servo & rotater. There is also a small opening underneath each compartment from which the candy will drop when the rotater lines up with it.

#### Rotater
<img src="https://github.com/darenl/node-neato/blob/master/images/rotater.jpg" width=300 height=400/>
<img src="https://github.com/darenl/node-neato/blob/master/images/rotater-within.jpg" width=300 height=400/><br>

Circular rotaters were cut out via laser cutter and attached to the servos. When the button is pressed the servo would rotate and candy would be collected in the open spot of the rotater and dropped down through the opening in the compartment.

#### Wall
<img src="https://github.com/darenl/node-neato/blob/master/images/wall.jpg" width=300 height=400/><br>

In order to separate the rotater and the opening from the candy, we also cut out dividers or walls that would keep these parts separate.

### Arduino
<img src="https://github.com/darenl/candy-dispensing-robot/blob/master/images/circuit.jpg" width=300 height=400/><br>

### Dispenser Code
```
#include <Servo.h>
// constants won't change
const int buttonPin1 = 3;
const int buttonPin2 = 4;
const int buttonPin3 = 2;

// variables will change:
int buttonState1 = 0; 
int buttonState2 = 0; 
int buttonState3 = 0; 
Servo servo1;
Servo servo2;
Servo servo3;

int pos1 = 0;
int pos2 = 0;
int pos3 = 0;
void setup() {
  // put your setup code here, to run once:

  // open the serial port at 9600 bps:
  Serial.begin(9600); 
  servo1.attach(10);
  servo2.attach(8);
  servo3.attach(9);
  
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin1, INPUT);
  pinMode(buttonPin2, INPUT);
  pinMode(buttonPin3, INPUT);     
}

void loop() {
  delay(200);  
  
  // put your main code here, to run repeatedly:
  // read the state of the pushbutton value:
  buttonState1 = digitalRead(buttonPin1);
  buttonState2 = digitalRead(buttonPin2);
  buttonState3 = digitalRead(buttonPin3);
    
  if (buttonState1 == HIGH && buttonState2 == LOW && buttonState3 == LOW) {
    Serial.print("botton 1 \n");
    turn(pos1, servo1);
  } else if (buttonState2 == HIGH && buttonState1 == LOW && buttonState3 == LOW) {
    Serial.print("botton 2 \n");
    turn(pos2, servo2);
  } else if (buttonState3 == HIGH && buttonState1 == LOW && buttonState2 == LOW) {
    Serial.print("botton 3 \n");
    turn(pos3, servo3);
  } else {
    //Serial.print("botton not pushed \n");
  }
}

void turn(int pos, Servo myservo){
  for (pos = 1; pos <= 180; pos += 1) { // goes from 0 degrees to 180 degrees
      // in steps of 1 degree
      myservo.write(pos);              // tell servo to go to position in variable 'pos'
      delay(15);                       // waits 15ms for the servo to reach the position
  }
  for (pos = 180; pos >= 0; pos -= 1) { // goes from 180 degrees to 0 degrees
      myservo.write(pos);              // tell servo to go to position in variable 'pos'
      delay(15);                       // waits 15ms for the servo to reach the position
  }
}
```

