# medicine-dispencer-box
#include <Servo.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

Servo myservo;
LiquidCrystal_I2C lcd(0x27, 16, 2);   // I2C LCD

#define BUZZER 6
#define BUTTON 7

void setup() {
  myservo.attach(9);
  myservo.write(0);

  pinMode(BUZZER, OUTPUT);
  pinMode(BUTTON, INPUT_PULLUP);

  lcd.init();
  lcd.backlight();
  lcd.clear();
}

void loop() {

  // WAIT 10 SECONDS BEFORE EACH CYCLE
  delay(10000);

  // Step 1 — Rotate servo to 180°
  myservo.write(180);
  delay(500);

  // Step 2 — Start buzzer
  tone(BUZZER, 1000);

  // Step 3 — Show LCD message during buzzer
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("  Med - Time  ");
  lcd.setCursor(0, 1);
  lcd.print(" Before Food ");

  // Step 4 — Wait for user to press button
  while (digitalRead(BUTTON) == HIGH) {
    // buzzer ON, LCD ON
  }

  // Step 5 — Button pressed → stop buzzer
  noTone(BUZZER);

  // Step 6 — LCD stays ON for +8 seconds after buzzer
  delay(8000);

  // Step 7 — Servo returns to 0° ONLY after total 15 seconds
  // We already waited 8 seconds, so wait remaining 7 seconds:
  delay(7000);   // 8 + 7 = 15 seconds after buzzer OFF

  myservo.write(0);
  delay(500);

  // Step 8 — Clear LCD
  lcd.clear();
}
