Подробная документация сервиса Yandex IoT Core находится [тут](https://cloud.yandex.ru/docs/iot-core/).

Для данного проекта нам потребуется создать [реестр](https://cloud.yandex.ru/docs/iot-core/concepts/#registry) и два [устройства](https://cloud.yandex.ru/docs/iot-core/concepts/#device): одно для настоящего датчика параметров воздуха, другое для эмулятора.

### Создание реестра

Инструкция по созданию реестра с помощью CLI или Terraform провайдера находится [тут](https://cloud.yandex.ru/docs/iot-core/operations/registry/registry-create). Также вы можете воспользоваться консолью:

![](https://github.com/AlexandrSurkov/YandexCloudAirMonitor/blob/master/Images/Registry1.png)

Установите имя реестра и задайте пароль. Сертификат в данном примере не используется.

![](https://github.com/AlexandrSurkov/YandexCloudAirMonitor/blob/master/Images/Registry2.png)

### Создание реестра
