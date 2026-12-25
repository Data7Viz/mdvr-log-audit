## Код программы общая карта лога в SD

<details>
<summary>Open</summary>

```text

#iinclude <cstdio>
#include <cstring>
#include <cstdlib>

struct HourSummary {
    char display_time[32];
    long total_lines = 0;
    long gps_lines = 0;       // JT_Gps_Packet-1953 (3 строки = 1 сек)
    long modem_polls = 0;     // CheckNetStatus-4414 (пульс клиента)
    int  min_csq = 99;        // Вышка: минимальный сигнал за час (из +CSQ:)
    long client_alerts = 0;   // Клиент: сбои SIM, сброс связи, GPS-буфер
    long server_logins = 0;   // Сервер: входы на сервер (LoginThread-3568)
    long video_uploads = 0;   // Сервер: скачивание/выгрузка видеоархива
    long power_events = 0;    // Питание: переключения линий (PowerCtrl-42)
    long rec_stops = 0;       // Камеры: остановки записи + отвал IP-потока
};

// Превращает "20261219130000.txt" (или путь к файлу) в "2026.12.19 13:00:00"
void format_filename_date(const char* filepath, char* out, size_t out_size) {
    const char* base = strrchr(filepath, '/');
    base = base ? (base + 1) : filepath;

    if (strlen(base) >= 14 && base[0] >= '0' && base[0] <= '9') {
        snprintf(out, out_size, "%.4s.%.2s.%.2s %.2s:%.2s:%.2s",
                 base, base + 4, base + 6, base + 8, base + 10, base + 12);
    } else {
        snprintf(out, out_size, "%s", base);
    }
}

int main(int argc, char* argv[]) {
    if (argc < 2) {
        printf("Использование: %s *.txt\n", argv[0]);
        return 1;
    }

    long grand_total = 0, total_gps = 0, total_modem = 0;
    long total_cli_err = 0, total_srv = 0, total_vid_up = 0;
    long total_pwr = 0, total_cam = 0;
    int global_min_csq = 99;

    printf("Дата и время        | Строк  | GPS    | Модем | Вышка(CSQ) | Клиент(Сб) | Серв(Вход) | ВыгрВид | Питание | Камеры | Статус\n");
    printf("--------------------+--------+--------+-------+------------+------------+------------+---------+---------+--------+------------\n");

    char line[1024];

    for (int i = 1; i < argc; ++i) {
        FILE* f = fopen(argv[i], "r");
        if (!f) continue;

        HourSummary hs;
        format_filename_date(argv[i], hs.display_time, sizeof(hs.display_time));

        while (fgets(line, sizeof(line), f)) {
            hs.total_lines++;

            // 1. Навигация
            if (strstr(line, "JT_Gps_Packet-1953]")) {
                hs.gps_lines++;
            }
            // 2. Клиент (регулярный опрос модема)
            else if (strstr(line, "CheckNetStatus-4414]")) {
                hs.modem_polls++;
            }
            // 3. Вышка (ответ модема +CSQ: 31,46 на следующей строке)
            else if (strstr(line, "+CSQ:")) {
                const char* p = strstr(line, "+CSQ:");
                int csq = atoi(p + 5);
                if (csq >= 0 && csq <= 31 && csq < hs.min_csq) {
                    hs.min_csq = csq;
                }
            }
            // 4. Клиент (сбои: SIM, принудительный сброс сети, выгрузка буфера)
            else if (strstr(line, "SIMReady-873]") ||
                     strstr(line, "Wireless_StopConnect-2553]") ||
                     strstr(line, "CheckNetStatus-4072]") ||
                     strstr(line, "CheckNetStatus-4120]") ||
                     strstr(line, "CheckNetStatus-4306]") ||
                     strstr(line, "JT_UploadFromBufferFile-1344]")) {
                hs.client_alerts++;
            }
            // 5. Сервер (авторизация / переподключения)
            else if (strstr(line, "TLNetService_LoginThread-3568]")) {
                hs.server_logins++;
            }
            // 6. Сервер (скачивание видеозаписей по запросу)
            else if (strstr(line, "TLNet_DownloadShearRecThread")) {
                hs.video_uploads++;
            }
            // 7. Питание (управление линиями питания периферии)
            else if (strstr(line, "PowerCtrl-42]")) {
                hs.power_events++;
            }
            // 8. Камеры (пауза записи + отвал IP-камеры)
            else if (strstr(line, "EnableReasonToStopRec-6750]") ||
                     strstr(line, "StopIPCFrameRec-")) {
                hs.rec_stops++;
            }
        }
        fclose(f);

        const char* status = "НОРМА";
        if (hs.total_lines > 53000) status = "ВСПЛЕСК (!)";
        else if (hs.total_lines < 43000) status = "ПРОВАЛ (!)";
        else if (hs.client_alerts > 0 || hs.power_events > 0 || hs.rec_stops > 0 || hs.server_logins > 1) {
            status = "СОБЫТИЯ";
        }

        printf("%-19s | %6ld | %6ld | %5ld | %10d | %10ld | %10ld | %7ld | %7ld | %6ld | %s\n",
               hs.display_time, hs.total_lines, hs.gps_lines, hs.modem_polls,
               hs.min_csq, hs.client_alerts, hs.server_logins, hs.video_uploads,
               hs.power_events, hs.rec_stops, status);

        grand_total += hs.total_lines;
        total_gps += hs.gps_lines;
        total_modem += hs.modem_polls;
        total_cli_err += hs.client_alerts;
        total_srv += hs.server_logins;
        total_vid_up += hs.video_uploads;
        total_pwr += hs.power_events;
        total_cam += hs.rec_stops;
        if (hs.min_csq < global_min_csq) global_min_csq = hs.min_csq;
    }

    long gps_sec = total_gps / 3;
    printf("--------------------+--------+--------+-------+------------+------------+------------+---------+---------+--------+------------\n");
    printf("ИТОГО ПО СМЕНЕ      | %6ld | %6ld | %5ld | %10d | %10ld | %10ld | %7ld | %7ld | %6ld |\n",
           grand_total, total_gps, total_modem, global_min_csq,
           total_cli_err, total_srv, total_vid_up, total_pwr, total_cam);

    printf("\nЧистое время навигации в эфире: %ld ч %ld мин (%ld сек)\n",
           gps_sec / 3600, (gps_sec % 3600) / 60, gps_sec);
    printf("\nПояснения к столбцам:\n");
    printf("  Вышка(CSQ) - мин. уровень сигнала (0..31 норма, 99 нет сигнала)\n");
    printf("  Клиент(Сб) - сбои модема/SIM, сброс сети, сброс GPS-буфера\n");
    printf("  Серв(Вход) - входы на сервер (в норме 1 раз за смену)\n");
    printf("  ВыгрВид    - скачивание видео с регистратора на сервер\n");
    printf("  Питание    - переключения линий питания периферии (PowerCtrl)\n");
    printf("  Камеры     - остановки записи и отвалы IP-камер\n");

    return 0;

}

```

### Пример работы
<img width="1700" height="922" alt="Снимок экрана от 2026-12-24 19-53-41" src="https://github.com/user-attachments/assets/0ff3f560-5063-45ac-aed5-92146e621cc3" />

</details> 
