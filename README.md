# arduino-car-project
#include <SoftwareSerial.h>

SoftwareSerial BT(2, 3); // RX, TX
char cmd;

// 左馬達
const byte LEFT1 = 8;
const byte LEFT2 = 9;
const byte LEFT_PWM = 10;

// 右馬達
const byte RIGHT1 = 7;
const byte RIGHT2 = 6;
const byte RIGHT_PWM = 5;

// 左右輪速度
byte leftSpeed = 340;
byte rightSpeed = 361;

void forward() {
  digitalWrite(LEFT1, HIGH);
  digitalWrite(LEFT2, LOW);
  analogWrite(LEFT_PWM, leftSpeed);

  digitalWrite(RIGHT1, LOW);
  digitalWrite(RIGHT2, HIGH);
  analogWrite(RIGHT_PWM, rightSpeed);
}

void backward() {
  digitalWrite(LEFT1, LOW);
  digitalWrite(LEFT2, HIGH);
  analogWrite(LEFT_PWM, leftSpeed);

  digitalWrite(RIGHT1, HIGH);
  digitalWrite(RIGHT2, LOW);
  analogWrite(RIGHT_PWM, rightSpeed);
}

void turnLeft() {
  analogWrite(LEFT_PWM, 0);

  digitalWrite(RIGHT1, LOW);
  digitalWrite(RIGHT2, HIGH);
  analogWrite(RIGHT_PWM, rightSpeed);
}

void turnRight() {
  digitalWrite(LEFT1, HIGH);
  digitalWrite(LEFT2, LOW);
  analogWrite(LEFT_PWM, leftSpeed);

  analogWrite(RIGHT_PWM, 0);
}

void stopMotor() {
  analogWrite(LEFT_PWM, 0);
  analogWrite(RIGHT_PWM, 0);
}

void setup() {
  Serial.begin(9600);
  BT.begin(9600);   // HC-05 常見設定

  pinMode(LEFT1, OUTPUT);
  pinMode(LEFT2, OUTPUT);
  pinMode(LEFT_PWM, OUTPUT);

  pinMode(RIGHT1, OUTPUT);
  pinMode(RIGHT2, OUTPUT);
  pinMode(RIGHT_PWM, OUTPUT);
}

void loop() {
  if (BT.available()) {
    cmd = BT.read();

    switch (cmd) {
      case 'w': forward(); break;   // 前進
      case 'x': backward(); break;  // 後退
      case 'a': turnLeft(); break;  // 左轉
      case 'd': turnRight(); break; // 右轉
      case 's': stopMotor(); break; // 停止
    }
  }
}
