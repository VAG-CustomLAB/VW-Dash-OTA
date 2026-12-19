# VAG_Custom LAB — Digital Dashboard OTA Server

Официальный сервер облачных обновлений прошивки (OTA) для цифровой приборной панели **Volkswagen Group** на базе **ESP32-S3 / Waveshare 7" (1024×600)**.

---

## Информация о проекте
* **Разработчик:** VAG_Custom LAB
* **Поддержка / Контакты:** andriy3777@gmail.com
* **Платформа:** Volkswagen Group (CCHA / DSG DQ500)
* **Дисплей:** Waveshare ESP32-S3-Touch-LCD-7B (1024×600)
* **Поддерживаемые языки:** Čeština / English / Українська / Русский

---

## История версий (Changelog)

### **v2.1 (Обновление интерфейса и кастомизации — 20.12.2026)**
* **Свободная настройка сетки из 12 плиток (`EDIT TILES`):** долгое нажатие на любую плитку или центральный циферблат турбины открывает режим редактирования.
* **Перестановка и скрытие датчиков:** возможность менять любые две плитки местами и скрывать лишние параметры (кнопка `X` / `+` в углу плитки) с сохранением в энергонезависимую память.
* **Управление сеткой через веб-интерфейс (`192.168.4.1`):** выбор датчика или скрытие слота для каждой из 12 ячеек прямо со смартфона.
* **Улучшенный индикатор Wi-Fi на главном экране:** добавлен значок Wi-Fi и яркая зелёная строка с именем точки доступа, паролем и IP-адресом.
* ---

## Внешний вид интерфейса (Скриншоты)

### 1. Главный экран телеметрии (Турбина + 12 параметров)
<img width="1045" height="650" alt="PAGA 1" src="https://github.com/user-attachments/assets/de18a267-9f35-4741-aeeb-37df289bb31f" />


### 2. Режим настройки сетки плиток (`EDIT TILES` — обновление v2.1)
<img width="1052" height="645" alt="PAGE1 1" src="https://github.com/user-attachments/assets/a4e9d124-78d3-4ebe-b420-c79fc41a3412" />
<img width="1054" height="657" alt="DSG TEMPERATUR" src="https://github.com/user-attachments/assets/9d14c534-9866-4e14-9916-bd535eaa1482" />
<img width="1046" height="649" alt="NEW TEMS" src="https://github.com/user-attachments/assets/e35acce0-b796-4121-8142-239297219256" />

### 3. Контроль сажевого фильтра (`DPF`)
<img width="1045" height="653" alt="DPF PAGE" src="https://github.com/user-attachments/assets/6eae3b40-9de6-4794-aa86-d0882ae4555b" />

### 4. Встроенная диагностика блоков (`DTC`)
<img width="1040" height="646" alt="DTC" src="https://github.com/user-attachments/assets/2b716cd0-a7b8-4510-a2a2-cb83ff3b7793" />

### 5. Настройки, темы оформления и облачное обновление (`MENU`)
<img width="1041" height="651" alt="MENU" src="https://github.com/user-attachments/assets/39c66ce0-667a-4bd6-a44d-1b4715cb02b2" />
<img width="1049" height="648" alt="update fw" src="https://github.com/user-attachments/assets/cea3f824-310c-46e1-9153-c5edcfe026b0" />
<img width="1051" height="650" alt="info" src="https://github.com/user-attachments/assets/d5497382-df38-4470-b44d-f98c7df73473" />






### **v2.0 (Базовый релиз — 19.12.2026)**
* Полная цифровая приборная панель с аналоговым и цифровым режимом турбонаддува (Boost + Peak).
* Мониторинг 12 ключевых параметров в реальном времени с настраиваемыми порогами тревоги и звуковой сигнализацией.
* Расширенный экран контроля сажевого фильтра **DPF** (расчётная/измеренная сажа, противодавление, зола, EGT 1/2, пробег после регенерации).
* Диагностика и сброс ошибок **UDS / CAN** по блокам (`ENGINE`, `DSG`, `ABS / ESP`, `AIRBAG`, `HALDEX`) с умным авто-оповещением о новых ошибках.
* Встроенный веб-интерфейс настройки через телефон (`192.168.4.1`) и синхронизация часов.
* Поддержка облачного обновления прошивки по Wi-Fi (**GitHub OTA**).

---

*Copyright © 2026 VAG_Custom LAB. All rights reserved.*
