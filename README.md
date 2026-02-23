# Parking-Sensor
Chào bạn! Bắt đầu với Arduino Starter Kit là một lựa chọn cực kỳ sáng suốt. Thay vì chỉ làm đèn LED nhấp nháy (món "khai vị" kinh điển), mình sẽ hướng dẫn bạn làm một dự án **Hệ thống Cảnh báo Lùi xe (Parking Sensor)**.

Dự án này vừa thực tế, vừa giúp bạn hiểu cách kết hợp giữa **Cảm biến (Input)** và **Phát tín hiệu (Output)**.

---

# Linh kiện



* 1 Board Arduino Uno R3
* 1 Cảm biến siêu âm HC-SR04
* 1 Loa chip (Buzzer)
* 1 Đèn LED & 1 Điện trở 220 Ohm
* Dây cắm  và *readboard
---

# Sơ đồ đấu nối





1. Cảm biến HC-SR04:
* VCC -> 5V 
* GND -> GND 
* Trig -> Pin 9
* Echo -> Pin 10


2. Loa Buzzer: Chân dương vào Pin 8, chân âm vào GND.
3. Đèn LED: Chân dương nối qua điện trở 220 Ohm vào Pin 13, chân âm vào GND.

---

#(Code)



```cpp
const int trigPin = 9;
const int echoPin = 10;
const int buzzer = 8;
const int ledPin = 13;

long duration;
int distance;

void setup() {
  pinMode(trigPin, OUTPUT); 
  pinMode(echoPin, INPUT);
  pinMode(buzzer, OUTPUT);
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600); // Để xem khoảng cách trên máy tính
}

void loop() {
  // Phát sóng siêu âm
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // Nhận tín hiệu phản hồi
  duration = pulseIn(echoPin, HIGH);
  
  // Tính khoảng cách (cm)
  distance = duration * 0.034 / 2;

  Serial.print("Khoang cach: ");
  Serial.println(distance);

  // Logic cảnh báo
  if (distance <= 20) { // Nếu vật cản gần hơn 20cm
    digitalWrite(ledPin, HIGH);
    tone(buzzer, 1000); // Kêu ở tần số 1000Hz
  } else {
    digitalWrite(ledPin, LOW);
    noTone(buzzer);
  }
  delay(100);
}

```



