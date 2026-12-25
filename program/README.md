## Код программы общая карта лога в SD (map_sd.cpp)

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

## Код программы общая карта лога в FLASH (map_flash.cpp)

<details>
<summary>Open</summary>

```text

#include <cstdio>
#include <cstring>
#include <cstdint>
#include <ctime>

// ANSI-цвета для терминала
#define C_RESET  "\033[0m"
#define C_RED    "\033[1;31m"
#define C_GREEN  "\033[1;32m"
#define C_YELLOW "\033[1;33m"
#define C_CYAN   "\033[1;36m"

#pragma pack(push, 1)
struct FlashEvent {
    uint32_t timestamp;
    uint32_t event_code;
};
#pragma pack(pop)

// 1. Чтение "шильды" (jtauthkeyMain)
void parse_passport(const char* path) {
    FILE* f = fopen(path, "rb");
    if (!f) { printf(C_RED "[!] Файл %s не найден\n" C_RESET, path); return; }

    unsigned char buf[512] = {0};
    size_t n = fread(buf, 1, sizeof(buf) - 1, f);
    fclose(f);

    printf(C_CYAN "=== 1. ПАСПОРТ УСТРОЙСТВА (%s) ===\n" C_RESET, path);
    char str[128];
    int len = 0;
    for (size_t i = 0; i < n; ++i) {
        if (buf[i] >= 32 && buf[i] <= 126) {
            if (len < 127) str[len++] = (char)buf[i];
        } else {
            if (len >= 5) {
                str[len] = '\0';
                printf("  -> " C_GREEN "%s" C_RESET "\n", str);
            }
            len = 0;
        }
    }
}

// 2. Разбор бинарного журнала питания (flashlog.db)
void parse_flashlog(const char* path) {
    FILE* f = fopen(path, "rb");
    if (!f) { printf(C_RED "[!] Файл %s не найден\n" C_RESET, path); return; }

    FlashEvent ev;
    int total = 0, cold_boots = 0;
    uint32_t min_ts = 0xFFFFFFFF, max_ts = 0;
    char first_date[32] = "-", last_date[32] = "-";
    char buf[32];

    while (fread(&ev, sizeof(FlashEvent), 1, f) == 1) {
        time_t t = (time_t)ev.timestamp;
        struct tm* ptm = gmtime(&t);
        if (!ptm) continue;

        int year = ptm->tm_year + 1900;
        strftime(buf, sizeof(buf), "%Y-%m-%d %H:%M:%S", ptm);

        if (year == 2008) {
            cold_boots++;
        } else if (year >= 2020 && year <= 2035) {
            if (ev.timestamp < min_ts) { min_ts = ev.timestamp; strcpy(first_date, buf); }
            if (ev.timestamp > max_ts) { max_ts = ev.timestamp; strcpy(last_date, buf); }
        }
        total++;
    }
    fclose(f);

    printf("\n" C_CYAN "=== 2. ЖУРНАЛ ПИТАНИЯ (%s) ===\n" C_RESET, path);
    printf("  Всего записей событий   : " C_GREEN "%d" C_RESET "\n", total);
    printf("  Холодных стартов (2008) : " C_YELLOW "%d" C_RESET " (полное обесточивание / сброс часов)\n", cold_boots);
    printf("  Первая актуальная дата  : " C_GREEN "%s UTC" C_RESET "\n", first_date);
    printf("  Последняя запись        : " C_GREEN "%s UTC" C_RESET "\n", last_date);
}

// 3. Разбор крэшей прошивки (AppExit.log)
void parse_appexit(const char* path) {
    FILE* f = fopen(path, "r");
    if (!f) { printf(C_RED "[!] Файл %s не найден\n" C_RESET, path); return; }

    char line[512];
    int sig11 = 0, sig7 = 0;
    char last_crash[64] = "нет";

    while (fgets(line, sizeof(line), f)) {
        if (strstr(line, "signal 11")) sig11++;
        if (strstr(line, "signal 7"))  sig7++;
        const char* d = strstr(line, "202");
        if (d && strlen(d) >= 19) {
            strncpy(last_crash, d, 19);
            last_crash[19] = '\0';
        }
    }
    fclose(f);

    printf("\n" C_CYAN "=== 3. КРЭШИ ПРОШИВКИ (%s) ===\n" C_RESET, path);
    printf("  Ошибки памяти (SIGSEGV / signal 11) : " C_RED "%d" C_RESET "\n", sig11);
    printf("  Ошибки шины   (SIGBUS  / signal 7)  : " C_YELLOW "%d" C_RESET "\n", sig7);
    printf("  Дата последнего падения             : " C_YELLOW "%s" C_RESET "\n", last_crash);
}

// 4. Разбор ошибок накопителя и размонтирования (StoDevErr.log + umount_fail1.txt)
void parse_storage(const char* err_path, const char* umount_path) {
    printf("\n" C_CYAN "=== 4. ЗДОРОВЬЕ НАКОПИТЕЛЕЙ (%s / %s) ===\n" C_RESET, err_path, umount_path);

    FILE* f = fopen(err_path, "r");
    if (f) {
        char line[512], last_err[64] = "нет";
        int io_err = 0;
        while (fgets(line, sizeof(line), f)) {
            if (strstr(line, "errno = 5")) io_err++;
            const char* d = strstr(line, "202");
            if (d && strlen(d) >= 19) {
                strncpy(last_err, d, 19);
                last_err[19] = '\0';
            }
        }
        fclose(f);
        printf("  Физические ошибки диска (errno = 5) : " C_RED "%d" C_RESET "\n", io_err);
        printf("  Дата последней ошибки SD-карты      : " C_YELLOW "%s" C_RESET "\n", last_err);
    }

    FILE* fu = fopen(umount_path, "r");
    if (fu) {
        char line[512];
        printf("  Блокировки размонтирования (%s):\n", umount_path);
        while (fgets(line, sizeof(line), fu)) {
            if (strstr(line, "/var/rec/")) {
                line[strcspn(line, "\r\n")] = '\0';
                printf("    -> " C_YELLOW "%s" C_RESET "\n", line);
            }
        }
        fclose(fu);
    }
}

int main() {
    parse_passport("jtauthkeyMain");
    parse_flashlog("flashlog.db");
    parse_appexit("AppExit.log");
    parse_storage("StoDevErr.log", "umount_fail1.txt");
    return 0;
}

``` 

### Пример работы 

<details>
<summary>Open</summary>

```text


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
  Ошибки па#include <cstdio>
#include <cstring>
#include <cstdint>
#include <ctime>

#pragma pack(push, 1)
struct FlashEvent {
    uint32_t timestamp;
    uint32_t event_code;
};
#pragma pack(pop)

// 1. Чтение "шильды" (jtauthkeyMain)
void parse_passport(const char* path) {
    FILE* f = fopen(path, "rb");
    if (!f) { printf("[!] Файл %s не найден\n", path); return; }

    unsigned char buf[512] = {0};
    size_t n = fread(buf, 1, sizeof(buf) - 1, f);
    fclose(f);

    // Ищем печатаемые ASCII-строки длиннее 5 символов
    printf("=== 1. ПАСПОРТ УСТРОЙСТВА (%s) ===\n", path);
    char str[128];
    int len = 0;
    for (size_t i = 0; i < n; ++i) {
        if (buf[i] >= 32 && buf[i] <= 126) {
            if (len < 127) str[len++] = (char)buf[i];
        } else {
            if (len >= 5) {
                str[len] = '\0';
                printf("  -> %s\n", str);
            }
            len = 0;
        }
    }
}

// 2. Разбор бинарного журнала питания (flashlog.db)
void parse_flashlog(const char* path) {
    FILE* f = fopen(path, "rb");
    if (!f) { printf("[!] Файл %s не найден\n", path); return; }

    FlashEvent ev;
    int total = 0, cold_boots = 0;
    char first_date[32] = "-", last_date[32] = "-";
    char buf[32];

    while (fread(&ev, sizeof(FlashEvent), 1, f) == 1) {
        time_t t = (time_t)ev.timestamp;мяти (SIGSEGV / signal 11) : 3
  Ошибки шины   (SIGBUS  / signal 7)  : 0
  Дата последнего падения             : 2023-05-22_15:23:47

=== 4. ЗДОРОВЬЕ НАКОПИТЕЛЕЙ (StoDevErr.log / umount_fail1.txt) ===
  Физические ошибки диска (errno = 5) : 6
  Дата последней ошибки SD-карты      : 2026-12-05_10:01:58
  Блокировки размонтирования (umount_fail1.txt):
    -> lr-x------    1 root     root            64 Mar  9 20:44 136 -> /var/rec/b1/fly00022.ifv

```

</details> 

## Код: парсим перед выгрузкой на локальный сервер баз данных (export_csv.cpp) 

```text

#include <cstdio>
#include <cstring>
#include <cstdint>
#include <ctime>

#pragma pack(push, 1)
struct FlashEvent {
    uint32_t timestamp;
    uint32_t event_code;
};
#pragma pack(pop)

// 1. Чтение "шильды" (jtauthkeyMain)
void parse_passport(const char* path) {
    FILE* f = fopen(path, "rb");
    if (!f) { printf("[!] Файл %s не найден\n", path); return; }

    unsigned char buf[512] = {0};
    size_t n = fread(buf, 1, sizeof(buf) - 1, f);
    fclose(f);

    // Ищем печатаемые ASCII-строки длиннее 5 символов
    printf("=== 1. ПАСПОРТ УСТРОЙСТВА (%s) ===\n", path);
    char str[128];
    int len = 0;
    for (size_t i = 0; i < n; ++i) {
        if (buf[i] >= 32 && buf[i] <= 126) {
            if (len < 127) str[len++] = (char)buf[i];
        } else {
            if (len >= 5) {
                str[len] = '\0';
                printf("  -> %s\n", str);
            }
            len = 0;
        }
    }
}

// 2. Разбор бинарного журнала питания (flashlog.db)
void parse_flashlog(const char* path) {
    FILE* f = fopen(path, "rb");
    if (!f) { printf("[!] Файл %s не найден\n", path); return; }

    FlashEvent ev;
    int total = 0, cold_boots = 0;
    char first_date[32] = "-", last_date[32] = "-";
    char buf[32];

    while (fread(&ev, sizeof(FlashEvent), 1, f) == 1) {
        time_t t = (time_t)ev.timestamp;

```
</details> 




















