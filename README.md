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
## 🚀 VAG_Custom LAB — VW Group 7B Dashboard v2.2 (`1024×600`)

### 📋 Что нового в версии v2.2

| Модуль / Экран | Описание изменений |
| :--- | :--- |
| **Протокол и DPF** | Нативная поддержка **VAG TP 2.0** + телеметрия сажевого фильтра (группы `104`, `106`, `107`, `108`: расчетная и измеренная сажа, масляная зола, дифференциальное давление, температура ОГ EGT, статус прожига) |
| **DQ500 и ЭБУ** | Расчет износа сцепления **DQ500** в реальном времени (остаточная толщина фрикционов `K1` / `K2` в мм) и вывод **60 живых каналов** данных с двигателя и DSG |
| **2. Экран DPF** | Обновленный интерфейс с **6 карточками телеметрии** и шкалой заполнения сажей в реальном времени |
| **3. Диагностика DTC** | Переработанный экран ошибок с кастомными иконками блоков (**Двигатель, DSG, ABS/ESP, Airbag, Haldex**) |
| **4. МЕНЮ и система** | Компактная круглая кнопка справки `(i)`, плавный ползунок яркости, календарь (`2020–2050`), выпадающий выбор языка (`CZ` / `EN` / `UA` / `RU`) и **GitHub OTA-обновлятор** |

### **v2.1 (Обновление интерфейса и кастомизации — 20.12.2026)**
* **Свободная настройка сетки из 12 плиток (`EDIT TILES`):** долгое нажатие на любую плитку или центральный циферблат турбины открывает режим редактирования.
* **Перестановка и скрытие датчиков:** возможность менять любые две плитки местами и скрывать лишние параметры (кнопка `X` / `+` в углу плитки) с сохранением в энергонезависимую память.
* **Управление сеткой через веб-интерфейс (`192.168.4.1`):** выбор датчика или скрытие слота для каждой из 12 ячеек прямо со смартфона.
* **Улучшенный индикатор Wi-Fi на главном экране:** добавлен значок Wi-Fi и яркая зелёная строка с именем точки доступа, паролем и IP-адресом.
* ---
<img width="1044" height="662" alt="DASH OK CYBER" src="https://github.com/user-attachments/assets/51ab351c-d879-4444-b307-40a0f2dceb6f" />
<img width="1045" height="659" alt="DASH 2" src="https://github.com/user-attachments/assets/f313114d-c0cb-4528-a3d4-3dc43c9dab98" />
<img width="1031" height="665" alt="DASH 3" src="https://github.com/user-attachments/assets/318a9d30-8844-44e7-89a7-4e9e00de878f" />
<img width="1043" height="647" alt="DPF OK" src="https://github.com/user-attachments/assets/b52ee77c-046a-401a-8e92-2dc7f4b04db7" />
<img width="1036" height="658" alt="DPF REGENERACE" src="https://github.com/user-attachments/assets/22c5ca6f-dbbe-43d9-af67-cccdc21a0f05" />
<img width="1039" height="670" alt="DPF PASIT MODE" src="https://github.com/user-attachments/assets/37a68690-1ea9-41dd-a1eb-7e97c1b783f1" />
<img width="1041" height="664" alt="DTC" src="https://github.com/user-attachments/assets/5748c866-323c-40cf-a5be-8274a1bbd22b" />
<img width="1045" height="654" alt="MENU" src="https://github.com/user-attachments/assets/e3d4b5e2-2029-4009-acc0-51ced2727f9f" />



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
