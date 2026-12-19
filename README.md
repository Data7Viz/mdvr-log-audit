# Аналитика: mdvr-log-audit 

**Цель проекта:** диагностика сбоев и поиск анамалий в работе бортовых видеорегистраторов. 

- Пример входного архива: `10024_20261216013821LOG.tar.gz` 
- Пример задачи (task): нет пинга и видео записи. 

### Среда разработки 

- **ОС** Linux / Termux
- **Инструменты** Глобальная и локальная нейросеть, grep, bash, awk, PostgreSQL .......

### Итак:

- Выгрузка журнала событий с видеорегистратора на USB-накопитель.
- Распаковка логов в рабочую среду Linux.

```text

20261214170000.txt  20261214180000.txt  20261214190000.txt  20261214200000.txt index.bin

```

### Смотрим что под капотом `less 20261214170000.txt`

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

### Все функции, которые оставили в логах хотя бы одну запись. Активность прошивок модулей и функций.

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






















