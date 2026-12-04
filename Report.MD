# Report on Lab_7

## Завдання на лабороторну 7

### Завдання 1 

Спочатку перев виконанням завдання було додано до маниши файл apache_logs.txt і після чого було створено файл скрипту першого завдання

```
#!/bin/bash

# Функція 1: Виведення списку можливих ключів та їх опису
show_help() {
    echo "Використання: $0 [КЛЮЧ]"
    echo ""
    echo "Доступні ключі:"
    echo "  --all      Відобразити IP-адреси та символьні імена всіх хостів у поточній підмережі"
    echo "  --target   Відобразити список відкритих системних TCP-портів"
    echo ""
    echo "Запуск без параметрів виводить це повідомлення."
}

# Функція 2: Пошук хостів у поточній підмережі (IP та символьне ім'я)
scan_subnet() {
    echo "=== Сканування поточної підмережі (--all) ==="

    local iface subnet
    read -r iface subnet <<< "$(ip -o -f inet addr show | awk '/scope global/ {print $2, $4; exit}')"

    if [[ -z "$subnet" ]]; then
        echo "Помилка: не вдалося визначити активну підмережу."
        exit 1
    fi

    echo "Інтерфейс: $iface | Підмережа: $subnet"
    printf "%-18s %s\n" "IP-АДРЕСА" "СИМВОЛІЧНЕ ІМ'Я"
    echo "--------------------------------------------------"

    if command -v nmap &> /dev/null; then
        nmap -sn -R "$subnet" | awk '
            /Nmap scan report for/ {
                if (NF == 6) {
                    host = $5
                    ip = $6
                    gsub(/[()]/, "", ip)
                } else {
                    ip = $5
                    host = "невизначено"
                }
                printf "%-18s %s\n", ip, host
            }
        '
    else
        local base_ip local_ip
        base_ip=$(echo "$subnet" | cut -d'.' -f1-3)
        local_ip=$(echo "$subnet" | cut -d'/' -f1)

        for i in {1..254}; do
            ping -c 1 -W 1 "${base_ip}.${i}" &> /dev/null &
        done
        wait

        {
            echo "$local_ip"
            ip neigh show dev "$iface" | awk '$1 ~ /^[0-9]+\./ && $NF ~ /REACHABLE|STALE|DELAY|PROBE/ {print $1}'
        } | sort -u -t. -k1,1n -k2,2n -k3,3n -k4,4n | while read -r ip; do
            if [[ "$ip" == "$local_ip" ]]; then
                hostname=$(hostname)
            else
                hostname=$(getent hosts "$ip" | awk '{print $2; exit}')
            fi
            [[ -z "$hostname" ]] && hostname="невизначено"
            printf "%-18s %s\n", "$ip", "$hostname"
        done
    fi
}

# Функція 3: Відображення відкритих системних TCP-портів
show_open_ports() {
    echo "=== Відкриті системні TCP-порти (--target) ==="

    if command -v ss &> /dev/null; then
        ss -tlpn | awk '
            NR==1 {
                printf "%-8s %-24s %s\n", "СТАТУС", "ЛОКАЛЬНА АДРЕСА:ПОРТ", "ПРОЦЕС"

                }
                printf "%-18s %s\n", ip, host
            }
        '
    else
        local base_ip local_ip
        base_ip=$(echo "$subnet" | cut -d'.' -f1-3)
        local_ip=$(echo "$subnet" | cut -d'/' -f1)

        for i in {1..254}; do
            ping -c 1 -W 1 "${base_ip}.${i}" &> /dev/null &
        done
        wait

        {
            echo "$local_ip"
            ip neigh show dev "$iface" | awk '$1 ~ /^[0-9]+\./ && $NF ~ /REACHABLE|STALE|DELAY|PROBE/ {print $1}'
        } | sort -u -t. -k1,1n -k2,2n -k3,3n -k4,4n | while read -r ip; do
            if [[ "$ip" == "$local_ip" ]]; then
                hostname=$(hostname)
            else
                hostname=$(getent hosts "$ip" | awk '{print $2; exit}')
            fi
            [[ -z "$hostname" ]] && hostname="невизначено"
            printf "%-18s %s\n", "$ip", "$hostname"
        done
    fi
}

# Функція 3: Відображення відкритих системних TCP-портів
show_open_ports() {
    echo "=== Відкриті системні TCP-порти (--target) ==="

    if command -v ss &> /dev/null; then
        ss -tlpn | awk '
            NR==1 {
                printf "%-8s %-24s %s\n", "СТАТУС", "ЛОКАЛЬНА АДРЕСА:ПОРТ", "ПРОЦЕС"
                print "--------------------------------------------------"
                next
            }
            {
                proc = ""
                for (i=6; i<=NF; i++) proc = (proc == "" ? $i : proc " " $i)
                printf "%-8s %-24s %s\n", $1, $4, proc
            }
        '
    elif command -v netstat &> /dev/null; then
        printf "%-8s %-24s %s\n" "СТАТУС" "ЛОКАЛЬНА АДРЕСА:ПОРТ" "ПРОЦЕС"
        echo "--------------------------------------------------"
        netstat -tlpn 2>/dev/null | awk '
            /LISTEN/ {
                printf "%-8s %-24s %s\n", $6, $4, $7
            }
        '
    else
        echo "Помилка: не знайдено утиліт 'ss' або 'netstat'."
        exit 1
    fi
}

# --- Головна логіка обробки параметрів ---
if [[ $# -eq 0 ]]; then
    show_help
    exit 0
fi

case "$1" in
    --all)
        scan_subnet
        ;;
    --target)
        show_open_ports
        ;;
    *)
        echo "Помилка: невідомий параметр '$1'"
        echo ""

            }
            {
                proc = ""
                for (i=6; i<=NF; i++) proc = (proc == "" ? $i : proc " " $i)
                printf "%-8s %-24s %s\n", $1, $4, proc
            }
        '
    elif command -v netstat &> /dev/null; then
        printf "%-8s %-24s %s\n" "СТАТУС" "ЛОКАЛЬНА АДРЕСА:ПОРТ" "ПРОЦЕС"
        echo "--------------------------------------------------"
        netstat -tlpn 2>/dev/null | awk '
            /LISTEN/ {
                printf "%-8s %-24s %s\n", $6, $4, $7
            }
        '
    else
        echo "Помилка: не знайдено утиліт 'ss' або 'netstat'."
        exit 1
    fi
}

# --- Головна логіка обробки параметрів ---
if [[ $# -eq 0 ]]; then
    show_help
    exit 0
fi

case "$1" in
    --all)
        scan_subnet
        ;;
    --target)
        show_open_ports
        ;;
    *)
        echo "Помилка: невідомий параметр '$1'"
        echo ""
        show_help
        exit 1
        ;;
esac
```

після підготовки файлу за допомогою видання прав його було виконано у режимі ./task_1_lab7.sh --all та sudo ./task_1_lab7.sh --target

```
student@CsnKhai:~$ ./task_1_lab7.sh --all
=== Сканування поточної підмережі (--all) ===
Інтерфейс: eth0 | Підмережа: 192.168.0.185/24
IP-АДРЕСА    СИМВОЛІЧНЕ ІМ'Я
--------------------------------------------------
192.168.0.1,       невизначено
,192.168.0.129,     невизначено
,192.168.0.138,     невизначено
,192.168.0.168,     невизначено
,192.168.0.179,     невизначено
,192.168.0.185,     CsnKhai
,192.168.0.192,     невизначено
,student@CsnKhai:~$ sudo ./task_1_lab7.sh --target
[sudo] password for student:
=== Відкриті системні TCP-порти (--target) ===
СТАТУС ЛОКАЛЬНА АДРЕСА:ПОРТ ПРОЦЕС
--------------------------------------------------
LISTEN   127.0.0.1:6010           users:(("sshd",1011,10))
LISTEN   *:53                     users:(("dnsmasq",844,7))
LISTEN   *:22                     users:(("sshd",822,3))
LISTEN   ::1:6010                 users:(("sshd",1011,9))
LISTEN   :::53                    users:(("dnsmasq",844,9))
LISTEN   :::22                    users:(("sshd",822,4))
student@CsnKhai:~$
```

---

### Завдання 2

для другого завданнябуло створено інший скрипт для аналізу файлу apache_logs.txt

```
#!/bin/bash

LOG_FILE="${1:-apache_logs.txt}"

if [[ ! -f "$LOG_FILE" ]]; then
    echo "Помилка: файл '$LOG_FILE' не знайдено."
    echo "Використання: $0 [шлях_до_логу]"
    exit 1
fi

# 1. З якої IP-адреси було найбільше запитів?
top_ip() {
    echo "=== 1. IP-адреса з найбільшою кількістю запитів ==="
    awk '{print $1}' "$LOG_FILE" | sort | uniq -c | sort -rn | head -n 1 | \
        awk '{printf "IP: %-18s | Запитів: %s\n", $2, $1}'
    echo ""
}

# 2. Яка сторінка запитувалася найчастіше?
top_page() {
    echo "=== 2. Найпопулярніша сторінка ==="
    awk '{print $7}' "$LOG_FILE" | sort | uniq -c | sort -rn | head -n 1 | \
        awk '{printf "Сторінка: %-25s | Запитів: %s\n", $2, $1}'
    echo ""
}

# 3. Скільки запитів було з кожної IP-адреси?
requests_per_ip() {
    echo "=== 3. Кількість запитів з кожної IP-адреси ==="
    printf "%-18s %s\n" "IP-АДРЕСА" "ЗАПИТІВ"
    echo "----------------------------------"
    awk '{print $1}' "$LOG_FILE" | sort | uniq -c | sort -rn | \
        awk '{printf "%-18s %s\n", $2, $1}'
    echo ""
}

# 4. На які неіснуючі сторінки (код 404 або сторінка помилки) зверталися клієнти?
non_existent_pages() {
    echo "=== 4. Звернення до неіснуючих сторінок ==="
    # Перевіряємо як HTTP-статус 404 ($9 == 404), так і редіректи/звернення до /error404
    local result
    result=$(awk '$9 == 404 || $7 ~ /error404/ {print $7 " (код " $9 ")"}' "$LOG_FILE" | sort | uniq -c | sort -rn)
    
    if [[ -z "$result" ]]; then
        echo "Записів не знайдено."
    else
        echo "$result" | awk '{printf "Запитів: %-5s | Сторінка: %s %s\n", $1, $2, $3}'
    fi
    echo ""
}

# 5. О котрій годині сайт отримав найбільше запитів?
peak_time() {
    echo "=== 5. Час найбільшої активності на сайті ==="
    # Формат часу в логу: [30/Sep/2015:02:26:50 +0300] -> витягуємо годину
    awk -F'[:[]' '{print $3 ":00 - " $3 ":59"}' "$LOG_FILE" | sort | uniq -c | sort -rn | head -n 1 | \
        awk '{printf "Інтервал: %s %s %s | Запитів: %s\n", $2, $3, $4, $1}'
    echo ""
}

# 6. Які пошукові боти зверталися до сайту? (UA + IP)
search_bots() {
    echo "=== 6. Пошукові боти (IP + User-Agent) ==="
    printf "%-18s %s\n" "IP-АДРЕСА" "USER-AGENT"
    echo "--------------------------------------------------------------------------------"
    awk -F'"' '
        tolower($6) ~ /bot|crawler|spider|yandex|google|bing|mail\.ru/ {
            split($1, a, " ")
            ip = a[1]
            ua = $6
            if (!seen[ip, ua]++) {
                printf "%-18s %s\n", ip, ua
            }
        }
    ' "$LOG_FILE" | sort
    echo ""
}

# --- Головна функція ---
main() {
    top_ip
    top_page
    requests_per_ip
    non_existent_pages
    peak_time
    search_bots
}

main
```

після виконання був отриамний наступний результат

```
student@CsnKhai:~$ chmod +x task_2_lab7.sh
student@CsnKhai:~$ ./task_2_lab7.sh apache_logs.txt
=== 1. IP-адреса з найбільшою кількістю запитів ===
IP: 157.55.39.250      | Запитів: 62

=== 2. Найпопулярніша сторінка ===
Сторінка: /sitemap1.xml.gz          | Запитів: 8

=== 3. Кількість запитів з кожної IP-адреси ===
IP-АДРЕСА    ЗАПИТІВ
----------------------------------
157.55.39.250      62
46.29.2.62         61
207.46.13.48       34
178.76.227.154     10
176.59.119.104     7
157.55.39.174      4
37.140.141.30      3
66.249.78.58       2
217.69.134.29      2
157.55.39.182      2
95.108.158.190     1
93.158.178.129     1
66.249.78.72       1
66.249.78.65       1
66.249.69.39       1
5.255.253.74       1
5.255.253.45       1
217.69.134.39      1
217.69.134.15      1
217.69.134.13      1
217.69.134.12      1
217.69.134.11      1
213.87.151.38      1
185.53.44.186      1

=== 4. Звернення до неіснуючих сторінок ===
Запитів: 3     | Сторінка: /error404 (код

=== 5. Час найбільшої активності на сайті ===
Інтервал: 02:00 - 02:59 | Запитів: 129

=== 6. Пошукові боти (IP + User-Agent) ===
IP-АДРЕСА    USER-AGENT
--------------------------------------------------------------------------------
157.55.39.174      Mozilla/5.0 (compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm)
157.55.39.174      Mozilla/5.0 (iPhone; CPU iPhone OS 7_0 like Mac OS X) AppleWebKit/537.51.1 (KHTML, like Gecko) Version/7.0 Mobile/11A465 Safari/9537.53 (compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm)
157.55.39.182      Mozilla/5.0 (compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm)
157.55.39.182      Mozilla/5.0 (iPhone; CPU iPhone OS 7_0 like Mac OS X) AppleWebKit/537.51.1 (KHTML, like Gecko) Version/7.0 Mobile/11A465 Safari/9537.53 (compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm)
157.55.39.250      Mozilla/5.0 (compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm)
185.53.44.186      Mozilla/5.0 (compatible; XoviBot/2.0; +http://www.xovibot.net/)
207.46.13.48       Mozilla/5.0 (compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm)
207.46.13.48       Mozilla/5.0 (iPhone; CPU iPhone OS 7_0 like Mac OS X) AppleWebKit/537.51.1 (KHTML, like Gecko) Version/7.0 Mobile/11A465 Safari/9537.53 (compatible; bingbot/2.0;  http://www.bing.com/bingbot.htm)
217.69.134.11      Mozilla/5.0 (compatible; Linux x86_64; Mail.RU_Bot/Fast/2.0; +http://go.mail.ru/help/robots)
217.69.134.12      Mozilla/5.0 (compatible; Linux x86_64; Mail.RU_Bot/Fast/2.0; +http://go.mail.ru/help/robots)
217.69.134.13      Mozilla/5.0 (compatible; Linux x86_64; Mail.RU_Bot/Fast/2.0; +http://go.mail.ru/help/robots)
217.69.134.15      Mozilla/5.0 (compatible; Linux x86_64; Mail.RU_Bot/Fast/2.0; +http://go.mail.ru/help/robots)
217.69.134.29      Mozilla/5.0 (compatible; Linux x86_64; Mail.RU_Bot/Fast/2.0; +http://go.mail.ru/help/robots)
217.69.134.39      Mozilla/5.0 (compatible; Linux x86_64; Mail.RU_Bot/Fast/2.0; +http://go.mail.ru/help/robots)
37.140.141.30      Mozilla/5.0 (compatible; YandexBot/3.0; +http://yandex.com/bots)
5.255.253.45       Mozilla/5.0 (compatible; YandexBot/3.0; +http://yandex.com/bots)
5.255.253.74       Mozilla/5.0 (compatible; YandexBot/3.0; +http://yandex.com/bots)
66.249.69.39       Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)
66.249.78.58       Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)
66.249.78.58       Mozilla/5.0 (iPhone; U; CPU iPhone OS 4_1 like Mac OS X; en-us) AppleWebKit/532.9 (KHTML, like Gecko) Version/4.0.5 Mobile/8B117 Safari/6531.22.7 (compatible; Mediapartners-Google/2.1; +http://www.google.com/bot.html)
66.249.78.65       Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)
66.249.78.72       Mediapartners-Google
93.158.178.129     Mozilla/5.0 (compatible; YandexBot/3.0; +http://yandex.com/bots)
95.108.158.190     Mozilla/5.0 (compatible; YandexBot/3.0; +http://yandex.com/bots)
```

### Завдання 3

Для третього завдання було створено скрипт резервного копіювання task_3_lab7.sh, який приймає два параметри відстежує додавання, оновлення та видалення файлів, а також фіксує кожну операцію у файлі журналу backup_sync.log із зазначенням точного часу, типу дії та імені файлу

```
#!/bin/bash

# Перевірка кількості переданих параметрів
if [[ $# -lt 2 ]]; then
    echo "Використання: $0 <шлях_до_джерела> <шлях_до_бекапу> [шлях_до_логу]"
    exit 1
fi

LOG_FILE="${3:-$HOME/backup_sync.log}"

# Перевіряємо існування вихідної директорії
if [[ ! -d "$1" ]]; then
    echo "$(date '+%Y-%m-%d %H:%M:%S') | ERROR | Вихідна директорія '$1' не існує." >> "$LOG_FILE"
    exit 1
fi

# Створюємо цільову директорію, якщо її ще немає
mkdir -p "$2"

# Отримуємо абсолютні шляхи через стандартний readlink -f
SRC_DIR=$(readlink -f "$1")
DST_DIR=$(readlink -f "$2")

# 1. Перевіряємо нові та змінені файли у джерелі -> копіюємо в бекап
while IFS= read -r -d '' src_file; do
    rel_path="${src_file#$SRC_DIR/}"
    dst_file="$DST_DIR/$rel_path"
    timestamp=$(date '+%Y-%m-%d %H:%M:%S')

    if [[ ! -e "$dst_file" ]]; then
        mkdir -p "$(dirname "$dst_file")"
        cp -p "$src_file" "$dst_file"
        echo "$timestamp | ADDED   | $rel_path" >> "$LOG_FILE"
    elif [[ "$src_file" -nt "$dst_file" ]]; then
        cp -p "$src_file" "$dst_file"
        echo "$timestamp | UPDATED | $rel_path" >> "$LOG_FILE"
    fi
done < <(find "$SRC_DIR" -type f -print0)

# 2. Перевіряємо видалені файли (є в бекапі, але вже немає в джерелі) -> видаляємо з бекапу
while IFS= read -r -d '' dst_file; do
    rel_path="${dst_file#$DST_DIR/}"
    src_file="$SRC_DIR/$rel_path"
    timestamp=$(date '+%Y-%m-%d %H:%M:%S')

    if [[ ! -e "$src_file" ]]; then
        rm -f "$dst_file"
        echo "$timestamp | DELETED | $rel_path" >> "$LOG_FILE"
    fi
done < <(find "$DST_DIR" -type f -print0)

# 3. Видаляємо порожні підкаталоги в бекапі, якщо вони були видалені у джерелі
find "$DST_DIR" -mindepth 1 -type d -empty -delete
```

після виконання було отримано наступнйи результат

```
student@CsnKhai:~$ chmod +x ~/task_3_lab7.sh
student@CsnKhai:~$ ~/task_3_lab7.sh ~/source_dir ~/backup_dir && cat ~/backup_sync.log
2026-12-04 15:47:17 | ADDED   | test1.txt
student@CsnKhai:~$ > ~/backup_sync.log
student@CsnKhai:~$ rm ~/source_dir/test1.txt
student@CsnKhai:~$ ~/task_3_lab7.sh ~/source_dir ~/backup_dir && cat ~/backup_sync.log
2026-12-04 15:59:03 | DELETED | test1.txt
```