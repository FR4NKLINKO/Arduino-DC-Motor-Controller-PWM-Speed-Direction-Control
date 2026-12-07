⚙️ Arduino DC Motor Controller

<p align="center">
<strong>Bidirectional DC Motor Control using Arduino UNO and L293D</strong>
</p>

<p align="center">
<img src="https://img.shields.io/badge/Platform-Arduino_UNO-blue?logo=arduino" />
<img src="https://img.shields.io/badge/Language-C%2B%2B-orange?logo=cplusplus" />
<img src="https://img.shields.io/badge/Driver-L293D-green" />
<img src="https://img.shields.io/badge/Control-PWM-red" />
<img src="https://img.shields.io/badge/Status-Completed-success" />
</p>

📌 About the Project

This project presents a simple bidirectional DC motor controller built using an Arduino UNO, an L293D motor driver and a potentiometer.

The system allows the user to control both the speed and direction of rotation of a DC motor using a single potentiometer.

By turning the potentiometer, the user can smoothly adjust the motor speed, stop the motor or reverse its direction.

The motor speed is controlled using PWM (Pulse Width Modulation), while the direction is determined by digital signals sent to the L293D driver.

🛠️ Components
Component	Description
Arduino UNO	Main microcontroller
L293D	Dual H-bridge motor driver
DC Motor	Controlled motor
Potentiometer	Speed and direction control
Jumper Wires	Electrical connections
USB Cable	Arduino programming and power
⚡ Features
🔄 Bidirectional motor rotation
🎚️ Speed control using a potentiometer
⚡ PWM-based motor speed regulation
⏹️ Automatic motor stop near the center position
🎯 Adjustable dead zone to prevent unwanted movement
📟 Serial Monitor displaying control percentage and PWM value
🔌 Pin Configuration
Arduino Pin	Connection
D9	L293D Enable (PWM)
D7	L293D Input 1
D8	L293D Input 2
A0	Potentiometer signal
5V	Potentiometer power
GND	Common ground
🧠 How It Works

The potentiometer provides an analog input ranging from 0 to 1023.

The Arduino converts this reading into a control value between -100% and 100%.

Depending on the potentiometer position:

Negative value: Motor rotates backwards.
Positive value: Motor rotates forwards.
Near zero: Motor stops.

A small dead zone around the center position prevents accidental motor activation.

The absolute control percentage is then converted into a PWM signal ranging from 0 to 255.

Control Logic
Control Value	Motor Behavior
-100%	Maximum speed backwards
-50%	Half speed backwards
0%	Stop
+50%	Half speed forwards
+100%	Maximum speed forwards
💻 Code

The Arduino program reads the potentiometer, calculates the motor direction and adjusts its speed using PWM.

cpp
int silnikPWM = 9;
int kierunek1 = 7;
int kierunek2 = 8;

void setup() {
  Serial.begin(9600);

  pinMode(silnikPWM, OUTPUT);
  pinMode(kierunek1, OUTPUT);
  pinMode(kierunek2, OUTPUT);
}

void loop() {
  int odczyt = analogRead(A0);

  // Map input to range -100 to 100
  int procent = map(odczyt, 0, 1023, -100, 100);

  // Center dead zone
  if (abs(procent) < 3) {
    procent = 0;
  }

  // Convert percentage to PWM (0-255)
  int pwm = map(abs(procent), 0, 100, 0, 255);

  if (procent < 0) {
    // Reverse direction
    digitalWrite(kierunek1, LOW);
    digitalWrite(kierunek2, HIGH);
  }
  else if (procent > 0) {
    // Forward direction
    digitalWrite(kierunek1, HIGH);
    digitalWrite(kierunek2, LOW);
  }
  else {
    // Stop motor
    digitalWrite(kierunek1, LOW);
    digitalWrite(kierunek2, LOW);
  }

  analogWrite(silnikPWM, pwm);

  Serial.print("Control: ");
  Serial.print(procent);
  Serial.print("% | PWM: ");
  Serial.println(pwm);

  delay(50);
}

📊 Serial Monitor

The Arduino continuously displays the current control percentage and PWM output.

Example output:

text
Control: 0% | PWM: 0
Control: 25% | PWM: 63
Control: 50% | PWM: 127
Control: 100% | PWM: 255
Control: -50% | PWM: 127
Control: -100% | PWM: 255

🚀 Getting Started
Connect the components according to the wiring diagram.
Connect Arduino UNO to your computer using USB.
Open Arduino IDE.
Upload the program to the board.
Open Serial Monitor and set baud rate to 9600.
Turn the potentiometer to control motor speed and direction.
🎯 Project Goals

The main goal of this project is to demonstrate practical applications of:

Arduino programming
PWM motor speed control
H-bridge motor drivers
Analog signal processing
Digital output control
Basic embedded systems
👨‍💻 Author

Created as an electronics and Arduino programming project.

<p align="center">
<strong>⚡ Built with Arduino | Powered by Curiosity ⚡</strong>
</p>
