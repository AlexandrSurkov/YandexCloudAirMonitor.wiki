## Сборка

![](https://github.com/AlexandrSurkov/YandexCloudAirMonitor/blob/master/Images/SensorPhoto.jpeg)

Датчик будем собирать на базе готовых модулей:
 - ESP8266 Node MCU
 - Датчик давления, влажности и температуры BME280
 - Датчик CO2 MH-Z19

Обратите внимание, что нужна версия NodeMCU, которая на ножке Vin выдает 5В, при питании от USB. Например, для LoLin Node MCU v3, это не поддерживается.

Схема подключения следующая:
![](https://github.com/AlexandrSurkov/YandexCloudAirMonitor/blob/master/Images/Scheme.png)
![](https://github.com/AlexandrSurkov/YandexCloudAirMonitor/blob/master/Images/Scheme-2.png)

### Датчик CO2 MH-Z19
Данные с датчика C02  будем считывать по Serial port. Чтобы оставить Serial для отладочного вывода Arduino IDE, будем использовать программно-эмулированный Serial port на пинах D5(GPIO 14 - RX) и D6(GPIO 12 - TX). Для этого будем использовать библиотеку [SoftwareSerial](https://www.arduino.cc/en/Reference/softwareSerial).

Сам датчик подключаем в Node MCU следующими пинами:
MH-Z19     NodeMCU
   GND  -  GND
   Vin  -  Vin(5В)
   RX   -  D6(GPIO 12)
   TX   -  D5(GPIO 14)

### Датчик BME280
Данные с этого датчика будем считывать по SPI с помощью библиотеки [Adafruit_BME280](https://github.com/adafruit/Adafruit_BME280_Library). Будем использовать следующие пины:
BME280     NodeMCU
   VCC  -  3.3V
   GND  -  GND
   SCL  -  GPIO 4
   SDA  -  GPIO 5
   CSB  -  GMIO 2
   SDO  -  GPIO 0

### Подключение по Wifi к Yandex IoT Core
Для работы по MQTT c Yandex IoT Core используется библиотека [PubSubClient (by Nick O'Leary)](https://github.com/knolleary/pubsubclient). Подключение использует производится с использованием TLS, проверкой серверного сертификата и авторизацией по паре логин/пароль.


## Прошивка

Скетч для Arduino IDE находится [тут](https://github.com/AlexandrSurkov/YandexCloudAirMonitor/blob/master/ArduinoSketch/frimware.ino).

Для отладочного вывода используется **Serial**.

Перед прошивкой нужно установить значения следующих переменных
```
const char* ssid = "<WifiSSID>"; 
const char* password = "<WIFIPassword>"; 
const char* yandexIoTCoredeviceId = "<Yandex IoT Core Cloud Device ID>"; 
const char* mqttpassword = "<Yandex IoT Core Device pawssword>";
```
где
- ssid - название сети wifi
- password - пароль сети wifi
- yandexIoTCoredeviceId - ID устройства в Yandex IoT Core
- mqttpassword - пароль, который вы указали для устройства в Yandex IoT Core

Также следует обратить внимание на вызовы
```
client.setBufferSize(1024); 
client.setKeepAlive(15);
```
Первый устанавливает размер буфер для отправки и принятия payload сообщения. Второй указывает период отправки сообщений тарифицируемых PINGREQ. Чем больше период, тем позже ваше устройство обнаружит разрыв связи.
