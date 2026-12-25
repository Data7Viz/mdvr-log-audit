# Аналитика: mdvr-log-audit 

- **Цель проекта:** диагностика сбоев и поиск анамалий в работе бортовых видеорегистраторов. 
- **1** Разведка в терминале.
- **2** Структурирование и загрузка в PostgreSQl
- **3** Анализ SQL

## Среда разработки 

- **ОС** Linux / Termux
- **Инструменты** Глобальная и локальная нейросеть, grep, bash, awk, PostgreSQL .......

## Запись от 19.12.26:

<details>
<summary>Распаковка архива</summary>

- Выгрузка журнала событий (логов) с видеорегистратора на USB-накопитель.
- Пример задачи (task): нет пинга и видео записи.
- Пример входного архива: `10024_20261216013821LOG.tar.gz` 
- Распаковка архива (логов) в рабочую среду Linux.
<img width="581" height="189" alt="Снимок экрана от 2026-12-23 14-33-04" src="https://github.com/user-attachments/assets/e0381ad2-4027-4925-bbf7-a1dc5e8c0f4e" />

Данные битые возможно извлёк флешку раньше времени. 

```text

20261214170000.txt  20261214180000.txt  20261214190000.txt  20261214200000.txt index.bin

```
</details>

<details>
<summary>Смотрим что под капотом</summary>
Для примера скопировал 5 строк. По факту там десятки тысяч строк. Поле данных обезличил.

```log

2026-12-14 20:00:14-DBG: ../source/jtgps.c:JT_Gps_Packet-1953] Total = 71, index = 0, data: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
[2026-12-14 20:00:14-DBG: ../source/jtgps.c:JT_Gps_Packet-1953] Total = 71, index = 1, data: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
[2026-12-14 20:00:14-DBG: ../source/jtgps.c:JT_Gps_Packet-1953] Total = 71, index = 2, data: 00 00 00 00 00 00 00
[2026-12-14 20:00:14-INF: ../source/jtprotocal.c:JT_InitSocket-2355] status: 0, index: 2, bLimit: 0
[2026-12-14 20:00:15-DBG: ../source/jtparse.c:JT_ParseCmd-381] param->frameid = 8001, idx = 0

```
В логах есть конфидециальная информация. Хакеру об этом напоминать не нужно. На первый взгляд тёмный лес. Но для линуксоида это нормальная рабочая среда. Любой фрейм состоит из двух частей **заголовок + поле данных**. 

- **2026-12-14 20:00:14-DBG:** время.
- **../source/jtgps.c:** источник файл на старом добром Си.
- **T_Gps_Packet-1953:** по идее какая-то функция.
- **Total = 71:** размер данных.
- **+**
- **data:** данные, поле данных.

</details> 


<details>
<summary>Все функции</summary>

**Все функции, которые оставили в логах хотя бы одну запись. Активность прошивок модулей и функций.**

```log

  35008 ../source/jtgps.c:JT_Gps_Packet-1953
  13749 ../source/g3.c:ReadDataFromModule-526
  11669 ../source/jtprotocal.c:JT_SendEx-908
  11602 ../source/jtparse.c:JT_ParseCmd-381
   6984 ../source/jtprotocal.c:JT_InitSocket-2355
   6897 ../source/g3.c:SendCmdToModule-332
   5800 ../source/AlarmUploadRecord.c:NewRecordUploadFxn-983
   5731 ../source/g3.c:CheckNetStatus-4414
    728 ../source/g3.c:ReadSMS-2730
    430 ../source/jtgps.c:JT_Gps_Packet-1586
    236 ../source/tlnetservice.c:FtpMgrSvr_LoginFxn-5192
    198 ../source/g3.c:IsRegister-1916
    195 ../source/g3.c:get_csq-1085
     45 ../source/3511gui.c:net_state_display_fxn-2353
     40 ../source/jtgps.c:JT_UploadFromBufferFile-1344
     38 ../source/3511gui.c:net_state_display_fxn-2583
     24 ../source/streamcollectmgr.c:RecMgr_RecFxn-5688
     23 ../source/tlnetservice.c:TLNetService_LoginThread-3536
     22 ../source/tlnetservice.c:TLNetService_LoginThread-3568
     16 ../source/streamcollectmgr.c:updateRecChnStatus-7061
     16 ../source/streamcollectmgr.c:updateRecChnStatus-7057
     16 ../source/streamcollectmgr.c:RecMgr_RecFxn-5592
      8 ../source/streamcollectmgr.c:RecMgr_RecFxn-5452
      6 ../source/middle_tier.c:PowerCtrl-42
      6 ../source/g3.c:Wireless_StopConnect-2553
      3 ../source/jtprotocal.c:JT_SendEx-910
      3 ../source/jtprotocal.c:JT_InitSocket-2510
      3 ../source/jtprotocal.c:JT_InitSocket-2476
      3 ../source/jtprotocal.c:JT_InitSocket-2387
      3 ../source/jtprotocal.c:JT_GetAuthkeySocket-1882
      3 ../source/jtprotocal.c:JT_Authkey-1720
      3 ../source/g3.c:SIMReady-873
      3 ../source/g3.c:GetSIMType-939
      3 ../source/g3.c:GetSIMType-926
      3 ../source/g3.c:CheckNetStatus-4306
      3 ../source/g3.c:CheckNetStatus-4072
      3 ../source/3511gui.c:net_state_display_fxn-2215
      3 ../source/3511gui.c:net_state_display_fxn-2202
      2 ../source/streamcollectmgr.c:StopIPCFrameRec-4911
      2 ../source/streamcollectmgr.c:StopIPCFrameRec-4902
      2 ../source/streamcollectmgr.c:EnableReasonToStopRec-6750
      2 ../source/streamcollectmgr.c:DisableStopReasonToRec-6809

```
Разберём самоый разговорчивый лог.

`35008 ../source/jtgps.c:JT_Gps_Packet-1953`

- **35008:** сколько раз вызывалась функция.
- **../source/jtgps.c:** источник модуля прошивки.
- **JT_Gps_Packet:** функция
- **-1953:** номер строки прошвки

</details>

<details>
<summary>Пять главных модулей</summary>

Функций множество. Из тех которые логировались все знать и не нужно. Для боротового оборудования есть свой сегмент **5 основных**. 

1. Связь (сетевой обмен с сервером)

- **jtprotocol.c** и парный ему **jtparse.c** — отвечает за протокол мониторинга JT/T 808: открытие сетевых сокетов, авторизацию на сервере, отправку пакетов и разбор входящих команд.
• (Дополнительно: **tlnetservice.c** — фоновые сетевые службы и выгрузка файлов по FTP).

2. Модем и SIM-карта

- **g3.c** — главный драйвер управления 3G/4G-модемом: проверяет готовность и тип SIM-карты, регистрацию в сети оператора, уровень сигнала (CSQ), отправляет AT-команды и перезапускает беспроводное соединение при обрывах.

3. Навигация (GPS / ГЛОНАСС)

- **jtgps.c** — модуль спутникового позиционирования: получает координаты от приемника, упаковывает их в телематические пакеты и сохраняет в буферный файл («чёрный ящик»), если пропадает интернет.

4. Видео (камеры и запись)

- **streamcollectmgr.c** — менеджер сбора и записи видеопотоков: управляет каналами камер, следит за их статусом, выполняет ежечасную нарезку файлов .ifv и останавливает запись по внешним событиям.

5. Питание и диски (накопители)

- **middle_tier.c** связующий системный модуль (из вашего списка), который отвечает за аппаратную часть, включая функцию контроля питания (PowerCtrl).
• Диски / SD-карты — в присланном фрагменте лога отдельный модуль дисков не «шумел» (так как сбоев записи не было), но в прошивках этой серии за работу с накопителями, форматирование и циклическую перезапись обычно отвечают модули diskmgr.c, hddmgr.c или storagemgr.c.

</details>

<details>
<summary>Разложим по полочкам</summary>

```log

       === МОБИЛЬНАЯ СВЯЗЬ И СЕТЬ ===
  13749 ../source/g3.c:ReadDataFromModule-526]
  11602 ../source/jtparse.c:JT_ParseCmd-381]
   6897 ../source/g3.c:SendCmdToModule-332]
   5731 ../source/g3.c:CheckNetStatus-4414]
    728 ../source/g3.c:ReadSMS-2730]
    236 ../source/tlnetservice.c:FtpMgrSvr_LoginFxn-5192]
    198 ../source/g3.c:IsRegister-1916]
    195 ../source/g3.c:get_csq-1085]
     23 ../source/tlnetservice.c:TLNetService_LoginThread-3536]
     22 ../source/tlnetservice.c:TLNetService_LoginThread-3568]
      6 ../source/g3.c:Wireless_StopConnect-2553]
      3 ../source/g3.c:SIMReady-873]
      3 ../source/g3.c:GetSIMType-939]
      3 ../source/g3.c:GetSIMType-926]
      3 ../source/g3.c:CheckNetStatus-4306]
      3 ../source/g3.c:CheckNetStatus-4072]

         === GPS / НАВИГАЦИЯ ===
  35008 ../source/jtgps.c:JT_Gps_Packet-1953]
    430 ../source/jtgps.c:JT_Gps_Packet-1586]
     40 ../source/jtgps.c:JT_UploadFromBufferFile-1344]

            === ВИДЕОЗАПИСЬ ===
     24 ../source/streamcollectmgr.c:RecMgr_RecFxn-5688]
     16 ../source/streamcollectmgr.c:updateRecChnStatus-7061]
     16 ../source/streamcollectmgr.c:updateRecChnStatus-7057]
     16 ../source/streamcollectmgr.c:RecMgr_RecFxn-5592]
      8 ../source/streamcollectmgr.c:RecMgr_RecFxn-5452]
      2 ../source/streamcollectmgr.c:StopIPCFrameRec-4911]
      2 ../source/streamcollectmgr.c:StopIPCFrameRec-4902]
      2 ../source/streamcollectmgr.c:EnableReasonToStopRec-6750]
      2 ../source/streamcollectmgr.c:DisableStopReasonToRec-6809]

       === ПИТАНИЕ, ТРЕВОГИ, ИНТЕРФЕЙС ===
  11669 ../source/jtprotocal.c:JT_SendEx-908]
   6984 ../source/jtprotocal.c:JT_InitSocket-2355]
   5800 ../source/AlarmUploadRecord.c:NewRecordUploadFxn-983]
     45 ../source/3511gui.c:net_state_display_fxn-2353]
     38 ../source/3511gui.c:net_state_display_fxn-2583]
      6 ../source/middle_tier.c:PowerCtrl-42]
      3 ../source/jtprotocal.c:JT_SendEx-910]
      3 ../source/jtprotocal.c:JT_InitSocket-2510]
      3 ../source/jtprotocal.c:JT_InitSocket-2476]
      3 ../source/jtprotocal.c:JT_InitSocket-2387]
      3 ../source/jtprotocal.c:JT_GetAuthkeySocket-1882]
      3 ../source/jtprotocal.c:JT_Authkey-1720]
      3 ../source/3511gui.c:net_state_display_fxn-2215]
      3 ../source/3511gui.c:net_state_display_fxn-2202]

```
</details>

<details>
<summary>Содержимое модуля видеозаписи</summary>

```log 

20261214170000.txt:[2026-12-14 17:00:03-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5592] chn = 2 close
20261214170000.txt:[2026-12-14 17:00:03-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5688] chn = 2, recfilename = rec/b1/fly00230.ifv----
20261214170000.txt:[2026-12-14 17:00:03-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5592] chn = 3 close
20261214170000.txt:[2026-12-14 17:00:04-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5688] chn = 3, recfilename = rec/b1/fly00229.ifv----
20261214170000.txt:[2026-12-14 17:00:06-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5592] chn = 1 close
20261214170000.txt:[2026-12-14 17:00:06-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5688] chn = 1, recfilename = rec/b1/fly00022.ifv----
20261214190000.txt:[2026-12-14 19:00:05-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5688] chn = 1, recfilename = rec/b1/fly00227.ifv----
20261214190000.txt:[2026-12-14 19:00:06-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5592] chn = 3 close
20261214190000.txt:[2026-12-14 19:00:06-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5688] chn = 3, recfilename = rec/b1/fly00012.ifv----
20261214190000.txt:[2026-12-14 19:37:07-INF: ../source/streamcollectmgr.c:EnableReasonToStopRec-6750] type = 3, reason = 0x80, bWait = 1
20261214190000.txt:[2026-12-14 19:37:07-INF: ../source/streamcollectmgr.c:StopIPCFrameRec-4911] ipcChn = 0
20261214190000.txt:[2026-12-14 19:37:07-INF: ../source/streamcollectmgr.c:StopIPCFrameRec-4902] ipcChn = 0
20261214190000.txt:[2026-12-14 19:37:07-INF: ../source/streamcollectmgr.c:updateRecChnStatus-7057] type = 0, chn = 2, pRecChn->recType = 8, recType = 0
20261214190000.txt:[2026-12-14 19:37:07-INF: ../source/streamcollectmgr.c:updateRecChnStatus-7061] type = 0, chn = 2, pRecChn->eLastState = 2, eState = 0
20261214190000.txt:[2026-12-14 19:37:07-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5452] chn3 stop,close file
20261214190000.txt:[2026-12-14 19:37:07-INF: ../source/streamcollectmgr.c:updateRecChnStatus-7057] type = 0, chn = 0, pRecChn->recType = 8, recType = 0
20261214190000.txt:[2026-12-14 19:37:07-INF: ../source/streamcollectmgr.c:updateRecChnStatus-7061] type = 0, chn = 0, pRecChn->eLastState = 2, eState = 0
20261214190000.txt:[2026-12-14 19:37:07-INF: ../source/streamcollectmgr.c:updateRecChnStatus-7057] type = 0, chn = 1, pRecChn->recType = 8, recType = 0
20261214190000.txt:[2026-12-14 19:37:07-INF: ../source/streamcollectmgr.c:updateRecChnStatus-7061] type = 0, chn = 1, pRecChn->eLastState = 2, eState = 0
20261214190000.txt:[2026-12-14 19:37:07-INF: ../source/streamcollectmgr.c:updateRecChnStatus-7057] type = 0, chn = 3, pRecChn->recType = 8, recType = 0

```
- **treamcollectmgr.c** выборка событий по данному модулю, отвечает за работу камер и запись видеоархива на накопитель. Здесь виден полный цикл работы подсистемы: от открытия видеофайлов `rec/b1/fly00230.ifv` до штатного закрытия `close` и принудительной остановкм виидеозаписи по тригеру `EnableReasonToStopRec-6750`. 

</details>

<details>
<summary>Содержимое функции одного модуля</summary>

```log

[2026-12-14 19:37:07-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5452] chn3 stop,close file
[2026-12-14 19:37:07-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5452] chn1 stop,close file
[2026-12-14 19:37:07-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5452] chn2 stop,close file
[2026-12-14 19:37:07-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5452] chn4 stop,close file
[2026-12-14 19:37:00-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5452] chn3 stop,close file
[2026-12-14 19:37:00-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5452] chn4 stop,close file
[2026-12-14 19:37:00-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5452] chn1 stop,close file
[2026-12-14 19:37:00-INF: ../source/streamcollectmgr.c:RecMgr_RecFxn-5452] chn2 stop,close file

```
- **chn** номер камеры.
- **stop,close file** регистратор остановил запись видеопотока с камеры и закрыл текущий видеофайл на накопителе.

</details>

<details>
<summary>Логирование</summary>

- **TRACE / VERB Трассировка / Подробно**
        • Суть: Максимально детальный пошаговый отчет каждый байт пакета, каждый шаг цикла.
        • На практике: В готовых прошивках почти всегда выключен, иначе флешка забьется текстом за пару минут.
- **DEBUG / DBG Отладка**
        • Суть: Технические подсказки для разработчиков: значения переменных, статусы функций, промежуточные расчеты.
        • На практике: Нужен только при поиске сложных скрытых багов.
- **INFO / INF Информация** 
        • Суть: Штатные события нормальной работы устройства «запись началась», «файл закрыт», «GPS-пакет отправлен», «модем ответил».
        • На практике: Показывает, что система жива и выполняет свои задачи по расписанию.
- **WARN / WRN Предупреждение**
        • Суть: Возникла нештатная ситуация, но устройство справилось само и продолжает работать «слабый сигнал сети», «повторная попытка отправки», «буфер заполнен на 80%».
        • На практике: Сигнал обратить внимание, так как предупреждения часто предшествуют сбоям.
- **ERROR / ERR Ошибка**
        • Суть: Конкретная операция провалилась «не удалось открыть сокет», «ошибка записи на SD-карту», «камера не отвечает».
        • На практике: Главный маркер при поиске неисправностей — программа не смогла выполнить зад
- **FATAL / CRIT Критическая ошибка / Авария**
        • Суть: Фатальный сбой, после которого программа или весь регистратор не может работать дальше и уходит в перезагрузку «нехватка памяти», «отказ флеш-памяти», «зависание ядра».

### В этих логах есть только 

```log

  64090 DBG: отладочное логирование.
  35468 INF: информационное логирование.

```
</details>

<details>
<summary>Аналитика</summary>

На первом этапе разбора заложен фундамент для дальнейшего анализа видеорегистратора.

### Модули
Вывели **5 ключевых подсистем** прошивки. 
- `jtprotocol.c` связь с сервером.
- `g3.c` модем.
- `jtgps` координаты.
- `streamcollectmgr` видеозапись.
- `middle_tier.c` управление питанием.
### Функции модуля
В одном модуле энное колличество функций. 
### Логирование 
В прошивке используется только два уровня записей . 
- **GDB** отладочное логирование.
- **INF** информационное логирование. 
- **Все** сбои и ошибки нужно искать по ключевым словам внутри отладочного потока `GDB`. 

</details> 

---
---

## Запись от: 23.12.26
Второй лог полноценный всплывающих сообщений об ошибке нет. Здесь открывается вся структура лога получается две директории **mnt/flash** и **b1/LOG**. Память **flash** / **SD** / **RAM**. 

<details>
<summary>Внутренняя флеш-память (mnt/flash) и RAM</summary>
<img width="1723" height="77" alt="Снимок экрана от 2026-12-23 15-02-28" src="https://github.com/user-attachments/assets/0c0aa224-c195-47bf-bd78-0f23937c1e95" />

Здесь хранятся системные файлы, конфигурации и критические ошибки самого регистратора:
- **AppExit.log (аварийный выход/завершения приложения)** — логи аварийного падения одной из функций в прошивке видеорегистратора -> открыл `less`.
- Самый свежий лог:

```log

thread 280 recv signal 11 at 2026-04-25_09:49:40
exit 139 at 2026-04-25_09:49:40

```
Програмный сбой. По идее выход за пределы выделенной памяти.

- **StoDevErr.log (ошибки SD накопителя)** - в этот файл записаны критические ошибки SD карты (критические ошибки при работе с SD картой) -> открыл `less`. 
- Самый свежий лог:

```log

2026-12-05_10:01:00  CheckFixMBR:810 errno = 5
2026-12-05_10:01:17  CheckFixMBR:810 errno = 5
2026-12-05_10:01:38  CheckFat32DBR:756 errno = 5
2026-12-05_10:01:47  CheckFixMBR:810 errno = 5
2026-12-05_10:01:58  CheckFixMBR:810 errno = 5

```
По логам зафиксирована проблема с SD картой. 

**Оперативная память**

- **umount_fail1.txt (ошибка размонтирования)** — в этот файл идёт запись с оперативной памяти в момент сбоя размонтирования накопителя -> открыл `vim`. Все ресурсы которые держала открытыми программа регистратора в момент сбоя. 
- Логи на 135 сторок для примера публикую часть: 

```log 

lrwx------    1 root     root            64 Mar  9 20:44 122 -> socket:[9524]
lrwx------    1 root     root            64 Mar  9 20:44 128 -> socket:[9529]
lrwx------    1 root     root            64 Mar  9 20:44 129 -> socket:[66566]
lrwx------    1 root     root            64 Mar  9 20:44 13 -> /dev/venc
lr-x------    1 root     root            64 Mar  9 20:44 130 -> pipe:[66680]
l-wx------    1 root     root            64 Mar  9 20:44 131 -> pipe:[66680]
lrwx------    1 root     root            64 Mar  9 20:44 132 -> socket:[66567]
lrwx------    1 root     root            64 Mar  9 20:44 134 -> /dev/venc
lr-x------    1 root     root            64 Mar  9 20:44 136 -> /var/rec/b1/fly00022.ifv

```
### Файлы не вызвали интереса
- **flashlog.db и system.db** -> открывал `hexdump` 
- **BusCfg.ini и UserCfg.ini** -> открывал `strings`.
- **pctstep.dat** -> открывал `hexdump`
- **jtauthkeyMain** -> открывал `hexdump`

</details>

<details>
<summary>Внешняя память SD-карта (b1/LOG)</summary>
<img width="1436" height="102" alt="Снимок экрана от 2026-12-23 15-02-11" src="https://github.com/user-attachments/assets/f72082f6-755a-4be6-a1dd-57753d26a033" />

Здесь находятся подробные операционные логи работы устройства:
- **20261219130000.txt** (и аналогичные) — текстовые логи, разбитые ровно по часам (формат имени: ГГГГММДДЧЧММСС.txt, например, 19 декабря 2026 года, 13:00:00).
Первичный разбор был пока оставлю.
- **index.bin, frameid, eLastState, recType** — служебные файлы индексации записей и текущего состояния видеофиксации.
frameid, eLastState, recType - файлы пустые.
- **index.bin** - на самом деле не совсем понятно. Кольцевой буфер записи видео.
Несколько строк сырых записей:
```log

00000000  2e 00 00 00 60 fe 26 6b  70 0c 27 6b 32 30 32 36  |....`.&kp.'k2026|
00000010  31 32 31 39 32 32 30 30  30 30 2e 74 78 74 00 00  |1219220000.txt..|
00000020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00000040  00 00 00 00 00 00 00 00  00 00 00 00 2f 00 00 00  |............/...|
00000050  70 0c 27 6b 80 1a 27 6b  32 30 32 36 31 32 31 39  |p.'k..'k20261219|
00000060  32 33 30 30 30 30 2e 74  78 74 00 00 00 00 00 00  |230000.txt......|
00000070  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*

```
Написал алиас фильтрую и визуализирую:

```log

neur@tecno:~/log-vr-paz/b1/LOG$ vridx index.bin
2026.12.19 22:00:00  (20261219220000.txt)
2026.12.19 23:00:00  (20261219230000.txt)
2026.12.20 00:00:00  (20261220000000.txt)
2026.12.20 01:00:00  (20261220010000.txt)
2026.12.20 03:00:00  (20261220030000.txt)
2026.12.19 13:00:00  (20261219130000.txt)
2026.12.19 14:00:00  (20261219140000.txt)
2026.12.19 15:00:00  (20261219150000.txt)
2026.12.19 16:00:00  (20261219160000.txt)
2026.12.19 17:00:00  (20261219170000.txt)
2026.12.19 18:00:00  (20261219180000.txt)
2026.12.19 19:00:00  (20261219190000.txt)
2026.12.19 20:00:00  (20261219200000.txt)
2026.12.19 21:00:00  (20261219210000.txt)
2026.12.20 02:00:00  (20261220020000.txt)

```

</details> 

---
---

## Запись от: 24.12.26
<details>
<summary>Память</summary>

### Память FLASH:

- **flash -** системные записи, физический уровень, состояние системы и железа `аварии системы`. (Это << долгий архив >> недели/месяцы). 
- **Файлы:**

```log 

neur@tecno:~/log-vr-paz/mnt/flash$ ls
ADMgr.db  AppExit.log  BusCfg.ini  flashlog.db  jtauthkeyMain  license.db  pctstep.dat  StoDevErr.log  system.db  umount_fail1.txt  UserCfg.ini

```
- **umount_fail1.txt** <- здесь логи с оперативной памяти. Как открыть -  `vim`. 
- **UserCfg.ini** <- пользовательские настройки. Как открыть - `strings`. 
- **BusCfg.ini** <- настройки автобуса. Как открыть - `strings`. 
- **flashlog.db** <- счётчик и журнал питания видеорегистратора. Запись включения, выключения, перезагрузка. Например когда улетело время к заводским настройкам. Как открыть `hexdump -C`. 
- **AppExit.log** <- журнал аварийного завершения главной программы регистратора. Как открыть `strings`. 
- **jtauthkeyMain** <- электронная шильда регистратора. Как открыть `hexdump` `strings`. 
- **StoDevErr.log** <- журнал ошибок накопителей (SD карты или жёсткого диска). Как открыть `strings`. 
- **ADMgr.db system.db license.db pctstep.dat** <- не нашёл ни чего интересного во всяком случае в этот день. hex несколько строк забит нулями. 

### Память SD:

- **SD -** прикладной уровень. Работа модулей. Взаимодействие с внешним миром. Интерфейс системы. (Это << оперативная память за последние сутки/смену >> глубина я так понимаю 15 часов).  
- **Файлы:**

```log

neur@tecno:~/log-vr-paz/b1/LOG$ ls
20261219130000.txt  20261219160000.txt  20261219190000.txt  20261219220000.txt  20261220010000.txt  eLastState  recType
20261219140000.txt  20261219170000.txt  20261219200000.txt  20261219230000.txt  20261220020000.txt  frameid
20261219150000.txt  20261219180000.txt  20261219210000.txt  20261220000000.txt  20261220030000.txt  index.bin

```
- **расширение .txt** <- полный дневник взаимодействия с внешним миром. Множество модулей. В каждом модуле набор функций. В итоге десятки тысячь строк. Но все и вся знать и не нужно. 
- **task** `нет пинга и записей` -> для анализа сегмент не большой. Мобильная связь, питание, камеры, координаты.
## Основные маркера работы видеорегистратора
### КЛИЕНТ (Состояние модема )
- **../source/g3.c:CheckNetStatus-4414]** - регулярный опрос состояние модема (сопостовляем колличество записей со временем работы).
### ВЫШКА (Катчество сигнала)
- **../source/g3.c:get_csq-1085]** - мощность сигнала.
### СЕРВЕР (Вход на сервер)
- **../source/tlnetservice.c:TLNetService_LoginThread-3568]** - успешный вход на сервер (рост количества записей показывает разрывы, переподключения). 
### Питание (24 v)
- **../source/middle_tier.c:PowerCtrl-42]** - основной маркер управления питанием на уровне железа (фиксирует включение, выключение, перезагрузки).
### Видеозапись (камеры)
- **../source/streamcollectmgr.c:EnableReasonToStopRec-6750]** - основной маркер принудительной остановки записи. 
### Навигация (GPS)
- **../source/jtgps.c:JT_Gps_Packet-1953]** - 3 записи = 1 секунда работы; по общему количеству записей оценивается чистое время работы модуля за смену. 
### Индекс 
**index.bin** <- кольцевой буфер для записи текстовых логов с объёмом на 15 часов. По сути логи за отработаную смену. На следующей смене пойдёт перезапись. 

</details> 
             
<details>
<summary>Аналитика логов в SD</summary>

- Здесь всегда хранится **не больше 15 последних часов работы** регистратора (меньше - бывает, больше - никогда, так как запись идёт по кругу с перезаписью старых файлов. 
- Основной сегмент **камеры**, **питание**, **мобильная сеть**, **координаты**, **количество строк за 1 час**.

### Общая карта событий за смену 
<img width="1700" height="922" alt="Снимок экрана от 2026-12-24 19-53-41" src="https://github.com/user-attachments/assets/17a098cd-6e9e-4121-8573-d734007fbc3d" />

</details>

<details>
<summary>Аналитика логов FLASH</summary>

В отличие от SD-карты (где хранятся последние 15 часов работы на линии), во внутренней Flash-памяти лежит **долгий архив «здоровья» самого регистратора**

### Общая карта событий архива 

```log 

neur@tecno:~/log-vr-paz/mnt/flash$ ./radar_flash
=== 1. ПАСПОРТ УСТРОЙСТВА (jtauthkeyMain) ===
  -> 0000000000000
  -> 000000.000000
  -> 000000 MD-00000
  -> 00000

=== 2. ЖУРНАЛ ПИТАНИЯ (flashlog.db) ===
  Всего записей событий   : 251
  Холодных стартов (2008) : 86 (полное обесточивание / сброс часов)
  Первая актуальная дата  : 2026-11-21 23:34:50 UTC
  Последняя запись        : 2031-03-29 05:32:18 UTC

=== 3. КРЭШИ ПРОШИВКИ (AppExit.log) ===
  Ошибки памяти (SIGSEGV / signal 11) : 3
  Ошибки шины   (SIGBUS  / signal 7)  : 0
  Дата последнего падения             : 2023-05-22_15:23:47

=== 4. ЗДОРОВЬЕ НАКОПИТЕЛЕЙ (StoDevErr.log / umount_fail1.txt) ===
  Физические ошибки диска (errno = 5) : 6
  Дата последней ошибки SD-карты      : 2026-12-05_10:01:58
  Блокировки размонтирования (umount_fail1.txt):
    -> lr-x------    1 root     root            64 Mar  9 20:44 136 -> /var/rec/b1/fly00022.ifv

```
### Итоги по внутренней Flash-памяти (`mnt/flash`): здоровье железа и системы

* **Питание и перезагрузки (`flashlog.db`):** зафиксировано **251 событие**, из них **86 холодных стартов** (со сбросом системных часов на заводской `2008` год при полном обесточивании блока).
* **Крэши прошивки (`AppExit.log`):** всего **3 падения** по ошибке памяти (`SIGSEGV / signal 11`), но все старые — в день исследуемой смены (19–20 декабря 2026) прошивка работала стабильно.
* **Ошибки SD-карты (`StoDevErr.log`):** зафиксировано **6 физических ошибок** чтения/записи (`errno = 5`), последняя — **5 декабря 2026**. К исследуемой смене 19–20 декабря накопитель работал без сбоев.
* **Сбои размонтирования (`umount_fail1.txt`):** пишется **только при аварийном сбое отключения диска** — зафиксировала блокировку раздела `b1` открытым видеофайлом `/var/rec/b1/fly00022.1fv` (запись старая, свежих сбоев нет).

**Главный вывод по Flash:** на уровне «железа» и операционной системы регистратор в смену 19–20 декабря был полностью исправен. Все локальные аномалии этой смены связаны исключительно с работой на линии и разбираются по логам SD-карты (`b1/LOG`).

</details> 

---
---

## Запись от: 25.12.26

<details>
<summary>Open</summary>

- Изначально база данных не извесна. Мы понятия не имеем о содержимом.

[Универсальная разведка неизвесной БАЗЫ ДАННЫХ / ЛОГА](./shpargalka) 

### Первоначальнно изучив данные: Собираем свою базу данных

На примере логов видеорегистратора берём свой сегмент.
- Мобильная связь, питание, видеокамеры, координаты и так далее.

### Пишем программу: Общая карта данных

[Общая карта логов в SD (map_sd.cpp)](./program) 

Первичная оценка.

<details>
<summary>Смотрим общую карту базы данных</summary>
<img width="1700" height="922" alt="Снимок экрана от 2026-12-24 19-53-41" src="https://github.com/user-attachments/assets/8b701290-4b00-43d1-8f1f-5ca8c1ac451e" />

</details>

### Все аномалии требуют дальнейшего анализа

- **Есть варианты**
- **1 -** разбор в терминале утилитами `grep` / `awk` / `bash` .........
- **2 -** пишем свои программы скрипты. 
- **3 -** парсим логи с расширение `csv` для выгрузки в локальный сервер баз данных. 
- **4 -** подымаем локальный сервер баз данных и локальную нейросеть для для глубокого анализа аномалий в PostgreSQL. 

[Локальный ИИ и SQL перейти в репо](https://github.com/Data7Viz/can-tachograph-audit)  

- **Это был краткий итог на 25.12.26**

## Дальнейшее моё развитие

- Создать отдельные директоории для глубокой аналитики
- Папка для анализа **сети**
- Папка для анализа **питания**
- Папка для анализа **видеокамер**
- Папка для анализа **координат**
- Папка для анализа в **PostgreSQL** 

В конечном итоге написать презентацию для руководителя.

### Среда разработки

- Linux / Termux
- Глобальная и локальная нейросеть. 


















