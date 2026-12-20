# Лабораторна робота. DNS

| **Поле** | **Значення** |
|---|---|
| ПІБ | Магомедов Ельдар |
| Група | ІПЗ-2 |
| Ідентифікатор (`sNN`) | s20 |
| Дата виконання | 20.12.2026 |
| Середовище | GitHub Codespaces |
| Версія `dig` | DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu |

## Параметри варіанта

| **Параметр** | **Значення** |
|---|---|
| Зона | s20.lab |
| `$TTL`, с | 45 |
| TTL запису SOA, с | 45 |
| Поле `minimum` SOA, с | 40 |
| Псевдонім (CNAME на `www`) | app |
| Другий хост і його TTL, с | test, 50 |
| Пріоритет MX | 50 |
| Токен TXT | lab-token=5e85d9ca |
| Ім'я для завдання 5 | new-crrnr.s20.lab |
| Авторитативний сервер | 10.53.1.1 |
| Resolver-a | 10.53.0.53 |
| Resolver-b | 10.53.0.54 |

## Завдання 1. Складові URI

### 1.1. Розбір

URI мого варіанта:

1. `http://www.s20.lab/archive/search?limit=25&lang=x#summary`
2. `http://app.s20.lab:80/search/?limit=%D0%BA%D0%B8%D1%97%D0%B2`
3. `http://user:pass@test.s20.lab/archive#comments`
4. `https://www.s20.lab:4443/archive/../search`
5. `mailto:admin@s20.lab?subject=archive`

| № | scheme | userinfo | host | port | path | query | fragment |
|---|---|---|---|---|---|---|---|
| 1 | http | — | www.s20.lab | 80 | /archive/search | limit=25&lang=x | summary |
| 2 | http | — | app.s20.lab | 80 | /search/ | limit=%D0%BA%D0%B8%D1%97%D0%B2 | — |
| 3 | http | user:pass | test.s20.lab | 80 | /archive | — | comments |
| 4 | https | — | www.s20.lab | 4443 | /archive/../search | — | — |
| 5 | mailto | — | — | — | admin@s20.lab | subject=archive | — |

| № | Ім'я, що запитується в DNS | Заголовок `Host` | Ціль запиту (request target) |
|---|---|---|---|
| 1 | www.s20.lab | www.s20.lab | /archive/search?limit=25&lang=x |
| 2 | app.s20.lab | app.s20.lab | /search/?limit=%D0%BA%D0%B8%D1%97%D0%B2 |
| 3 | test.s20.lab | test.s20.lab | /archive |
| 4 | www.s20.lab | www.s20.lab:4443 | /search (після нормалізації) |
| 5 | — | — | — |

Для URI 4 заголовок Host та ціль запиту наведені теоретично, оскільки TCP-з'єднання не було встановлено.

**Декодоване значення параметра URI 2:**

`київ`

**Чому URI 5 не має складової host, хоча містить символ @?**

Тому що це поштова адреса, а символ `@` розділяє ім'я користувача та домен пошти.

### 1.2. Перевірка (після завдання 3)

**URI 1:**

```bash
curl -v 'http://www.s20.lab/archive/search?limit=25&lang=x#summary'
```

Вивід:

```text
* Host www.s20.lab:80 was resolved.
* IPv4: 10.53.0.80
* Connected to www.s20.lab (10.53.0.80) port 80
> GET /archive/search?limit=25&lang=x HTTP/1.1
> Host: www.s20.lab
> User-Agent: curl/8.5.0
> Accept: */*

< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Content-Type: text/plain
< Content-Length: 140

server: web-a
Host: www.s20.lab
request URI: /archive/search?limit=25&lang=x
path: /archive/search
query: limit=25&lang=x
client: 10.53.1.1
```

Фрагмент `#summary` не передається серверу.

**URI 2:**

```bash
curl -v 'http://app.s20.lab:80/search/?limit=%D0%BA%D0%B8%D1%97%D0%B2'
```

Вивід:

```text
* Host app.s20.lab:80 was resolved.
* IPv4: 10.53.0.80
* Connected to app.s20.lab (10.53.0.80) port 80
> GET /search/?limit=%D0%BA%D0%B8%D1%97%D0%B2 HTTP/1.1
> Host: app.s20.lab
> User-Agent: curl/8.5.0
> Accept: */*

< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Content-Type: text/plain
< Content-Length: 156

server: web-a
Host: app.s20.lab
request URI: /search/?limit=%D0%BA%D0%B8%D1%97%D0%B2
path: /search/
query: limit=%D0%BA%D0%B8%D1%97%D0%B2
client: 10.53.1.1
```

Параметр передається у закодованому вигляді. Порт 80 не вказується у заголовку Host, оскільки він стандартний для HTTP.

**URI 3:**

```bash
curl -v 'http://user:pass@test.s20.lab/archive#comments'
```

Вивід:

```text
* Host test.s20.lab:80 was resolved.
* IPv4: 10.53.0.81
* Connected to test.s20.lab (10.53.0.81) port 80
* Server auth using Basic with user 'user'
> GET /archive HTTP/1.1
> Host: test.s20.lab
> Authorization: Basic dXNlcjpwYXNz
> User-Agent: curl/8.5.0
> Accept: */*

< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Content-Type: text/plain
< Content-Length: 96

server: web-b
Host: test.s20.lab
request URI: /archive
path: /archive
query:
client: 10.53.1.1
```

Декодування заголовка Authorization:

```bash
echo 'dXNlcjpwYXNz' | base64 -d
```

Результат:

```text
user:pass
```

Логін та пароль передаються у заголовку Authorization у форматі Base64. Це кодування, а не шифрування.

**URI 4:**

```bash
curl -v 'https://www.s20.lab:4443/archive/../search'
```

Вивід:

```text
* Host www.s20.lab:4443 was resolved.
* IPv4: 10.53.0.80
* Trying 10.53.0.80:4443...
* connect to 10.53.0.80 port 4443 failed: Connection refused
* Failed to connect to www.s20.lab port 4443 after 0 ms
curl: (7) Failed to connect to www.s20.lab port 4443 after 0 ms: Couldn't connect to server
```

Помилка виникла на етапі TCP-з'єднання. DNS працює правильно, але порт 4443 недоступний.

**Перевірка нормалізації шляху:**

```bash
curl -s 'http://www.s20.lab/archive/../search'
```

```text
server: web-a
Host: www.s20.lab
request URI: /search
path: /search
query:
client: 10.53.1.1
```

```bash
curl -s --path-as-is 'http://www.s20.lab/archive/../search'
```

```text
server: web-a
Host: www.s20.lab
request URI: /archive/../search
path: /search
query:
client: 10.53.1.1
```

| Параметр | Звичайний запит | `--path-as-is` |
|---|---|---|
| request URI | /search | /archive/../search |
| path | /search | /search |

Без параметра `--path-as-is` curl сам нормалізує шлях. З цим параметром початковий шлях передається серверу.

## Завдання 2. Проходження ієрархії вручну

### Крок 1. Запит до кореневого сервера

```bash
dig @10.53.0.2 ns.s20.lab A +norec
```

Вивід:

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 37436
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; QUESTION SECTION:
;ns.s20.lab. IN A

;; AUTHORITY SECTION:
lab. 172800 IN NS ns1.nic.lab.

;; ADDITIONAL SECTION:
ns1.nic.lab. 172800 IN A 10.53.0.3

;; Query time: 79 msec
;; SERVER: 10.53.0.2#53(10.53.0.2) (UDP)
```

Кореневий сервер повернув адресу сервера зони `lab`.

### Крок 2. Запит до TLD-сервера

```bash
dig @10.53.0.3 ns.s20.lab A +norec
```

Вивід:

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 11791
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; QUESTION SECTION:
;ns.s20.lab. IN A

;; AUTHORITY SECTION:
s20.lab. 3600 IN NS ns.s20.lab.

;; ADDITIONAL SECTION:
ns.s20.lab. 3600 IN A 10.53.1.1

;; Query time: 80 msec
;; SERVER: 10.53.0.3#53(10.53.0.3) (UDP)
```

TLD-сервер повернув інформацію про авторитативний сервер моєї зони.

### Крок 3. Запит до авторитативного сервера

```bash
dig @10.53.1.1 ns.s20.lab A +norec
```

Вивід:

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 10755
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 1

;; QUESTION SECTION:
;ns.s20.lab. IN A

;; ANSWER SECTION:
ns.s20.lab. 45 IN A 10.53.1.1

;; AUTHORITY SECTION:
s20.lab. 45 IN NS ns.s20.lab.

;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
```

### Порівняння відповідей

| Сервер | Status | Flags | ANSWER | AUTHORITY | ADDITIONAL |
|---|---|---|---|---|---|
| Root | NOERROR | qr | 0 | 1 | 2 |
| TLD | NOERROR | qr | 0 | 1 | 2 |
| Авторитативний | NOERROR | qr aa | 1 | 1 | 1 |

### Перевірка за допомогою +trace

```bash
dig ns.s20.lab A +trace
```

Вивід:

```text
. 86291 IN NS a.root-servers.net.
;; Received 59 bytes from 10.53.0.53#53(10.53.0.53) in 0 ms

lab. 172800 IN NS ns1.nic.lab.
;; Received 111 bytes from 10.53.0.2#53(a.root-servers.net) in 81 ms

s20.lab. 3600 IN NS ns.s20.lab.
;; Received 97 bytes from 10.53.0.3#53(ns1.nic.lab) in 39 ms

ns.s20.lab. 45 IN A 10.53.1.1
s20.lab. 45 IN NS ns.s20.lab.
;; Received 97 bytes from 10.53.1.1#53(ns.s20.lab) in 0 ms
```

### Порівняння NS-записів

```bash
dig @10.53.0.3 s20.lab NS +norec
```

```text
;; status: NOERROR
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; AUTHORITY SECTION:
s20.lab. 3600 IN NS ns.s20.lab.

;; ADDITIONAL SECTION:
ns.s20.lab. 3600 IN A 10.53.1.1

;; Query time: 40 msec
```

```bash
dig @10.53.1.1 s20.lab NS +norec
```

```text
;; status: NOERROR
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 2

;; ANSWER SECTION:
s20.lab. 45 IN NS ns.s20.lab.

;; ADDITIONAL SECTION:
ns.s20.lab. 45 IN A 10.53.1.1

;; Query time: 0 msec
```

| Параметр | TLD-сервер | Авторитативний сервер |
|---|---|---|
| TTL запису NS | 3600 | 45 |
| Флаг aa | Ні | Так |
| Секція NS | AUTHORITY | ANSWER |

**Що означає прапорець aa?**

Він означає, що відповідь отримана від авторитативного сервера.

**Для чого потрібні glue-записи?**

Вони дозволяють отримати IP-адресу DNS-сервера без додаткового пошуку його імені.

**Чому TTL записів NS відрізняється?**

Записи у батьківській та дочірній зонах мають власні налаштування TTL.

## Завдання 3. Заповнення власної зони

Для редагування файлу зони використано команду:

```bash
zone-edit
```

Вміст файлу після додавання записів:

```dns
$TTL 45
@ 45 IN SOA ns.s20.lab. admin.s20.lab. (
    2026122002 ; serial
    3600       ; refresh
    600        ; retry
    86400      ; expire
    40         ; minimum
)

@ IN NS ns.s20.lab.
ns IN A 10.53.1.1

www IN A 10.53.0.80
app IN CNAME www
mail IN A 10.53.0.80
@ IN MX 50 mail
@ IN TXT "lab-token=5e85d9ca"
test 50 IN A 10.53.0.81
```

Перевірка та перезавантаження зони:

```bash
zone-check
zone-reload
```

Вивід:

```text
zone s20.lab/IN: loaded serial 2026122002
OK
zone s20.lab/IN: loaded serial 2026122002
OK
zone reload queued
```

### Перевірка записів

```bash
dig @10.53.1.1 www.s20.lab A +norec
dig @10.53.1.1 app.s20.lab CNAME +norec
dig @10.53.1.1 mail.s20.lab A +norec
dig @10.53.1.1 s20.lab MX +norec
dig @10.53.1.1 s20.lab TXT +norec
dig @10.53.1.1 test.s20.lab A +norec
```

Отримані записи:

| Ім'я | Тип | Значення | TTL |
|---|---|---|---|
| www.s20.lab | A | 10.53.0.80 | 45 |
| app.s20.lab | CNAME | www.s20.lab. | 45 |
| mail.s20.lab | A | 10.53.0.80 | 45 |
| s20.lab | MX | 50 mail.s20.lab. | 45 |
| s20.lab | TXT | lab-token=5e85d9ca | 45 |
| test.s20.lab | A | 10.53.0.81 | 50 |

### Перевірка CNAME

```bash
dig @10.53.1.1 app.s20.lab CNAME +norec
```

```text
;; status: NOERROR
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; ANSWER SECTION:
app.s20.lab. 45 IN CNAME www.s20.lab.

;; AUTHORITY SECTION:
s20.lab. 45 IN NS ns.s20.lab.

;; ADDITIONAL SECTION:
ns.s20.lab. 45 IN A 10.53.1.1

;; Query time: 0 msec
```

### Перевірка MX

```bash
dig @10.53.1.1 s20.lab MX +norec
```

```text
;; status: NOERROR
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 3

;; ANSWER SECTION:
s20.lab. 45 IN MX 50 mail.s20.lab.

;; AUTHORITY SECTION:
s20.lab. 45 IN NS ns.s20.lab.

;; ADDITIONAL SECTION:
mail.s20.lab. 45 IN A 10.53.0.80
ns.s20.lab. 45 IN A 10.53.1.1

;; Query time: 0 msec
```

### Перевірка TXT

```bash
dig @10.53.1.1 s20.lab TXT +norec
```

```text
;; status: NOERROR
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; ANSWER SECTION:
s20.lab. 45 IN TXT "lab-token=5e85d9ca"

;; Query time: 1 msec
```

### Перевірка другого хоста

```bash
dig @10.53.1.1 test.s20.lab A +norec
```

```text
;; status: NOERROR
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; ANSWER SECTION:
test.s20.lab. 50 IN A 10.53.0.81

;; Query time: 0 msec
```

### Порівняння відповідей резолвера та авторитативного сервера

```bash
dig app.s20.lab
```

```text
;; status: NOERROR
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; ANSWER SECTION:
app.s20.lab. 45 IN CNAME www.s20.lab.
www.s20.lab. 45 IN A 10.53.0.80

;; Query time: 40 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
```

```bash
dig @10.53.1.1 app.s20.lab +norec
```

```text
;; status: NOERROR
;; flags: qr aa; QUERY: 1, ANSWER: 2, AUTHORITY: 1, ADDITIONAL: 2

;; ANSWER SECTION:
app.s20.lab. 45 IN CNAME www.s20.lab.
www.s20.lab. 45 IN A 10.53.0.80

;; AUTHORITY SECTION:
s20.lab. 45 IN NS ns.s20.lab.

;; ADDITIONAL SECTION:
ns.s20.lab. 45 IN A 10.53.1.1

;; Query time: 0 msec
```

```bash
dig s20.lab MX
```

```text
;; status: NOERROR
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; ANSWER SECTION:
s20.lab. 45 IN MX 50 mail.s20.lab.

;; Query time: 0 msec
```

| Запит | Flags | ANSWER | AUTHORITY | ADDITIONAL | TTL |
|---|---|---|---|---|---|
| app через резолвер | qr rd ra | 2 | 0 | 1 | 45 |
| app через авторитативний сервер | qr aa | 2 | 1 | 2 | 45 |
| MX через резолвер | qr rd ra | 1 | 0 | 1 | 45 |
| MX через авторитативний сервер | qr aa | 1 | 1 | 3 | 45 |

### Перевірка CNAME у корені зони

```bash
cp s20.lab.zone /tmp/s20.lab.zone.backup
echo '@ IN CNAME www' >> s20.lab.zone
zone-check
```

Вивід:

```text
dns_master_load: /lab/zone/s20.lab.zone:23: s20.lab: CNAME and other data
zone s20.lab/IN: loading from master file /lab/zone/s20.lab.zone failed: CNAME and other data
zone s20.lab/IN: not loaded due to errors.
```

Відновлення файлу:

```bash
cp /tmp/s20.lab.zone.backup s20.lab.zone
zone-check
```

```text
zone s20.lab/IN: loaded serial 2026122002
OK
```

**Чому не можна створити CNAME у корені зони?**

Тому що корінь зони вже містить записи SOA, NS та інші записи. CNAME не може існувати разом з ними для одного імені.

**Для чого потрібен serial?**

Він показує версію DNS-зони. Після змін його потрібно збільшувати.

**Чому TTL запису test відрізняється від інших?**

Для нього явно задано TTL 50 секунд, а для інших використовується значення за замовчуванням — 45 секунд.

## Завдання 4. TTL і видимість змін

### Перевірка зменшення TTL

```bash
dig www.s20.lab +noall +answer
sleep 5
dig www.s20.lab +noall +answer
```

Вивід:

```text
www.s20.lab. 45 IN A 10.53.0.80
www.s20.lab. 40 IN A 10.53.0.80
```

За 5 секунд TTL зменшився з 45 до 40.

### Прогноз

Після зміни IP-адреси резолвер може повертати стару адресу до закінчення TTL. Очікувана затримка становить до 45 секунд для звичайного кешування.

### Зміна IP-адреси

```bash
sed -i '/^www[[:space:]]/s/10\.53\.0\.80/10.53.0.81/' s20.lab.zone
sed -i 's/2026122002/2026122003/' s20.lab.zone
```

Перевірка до перезавантаження:

```bash
dig @10.53.1.1 www.s20.lab +norec +short
```

```text
10.53.0.80
```

```bash
date +%T
dig www.s20.lab +noall +answer
```

```text
22:44:26
www.s20.lab. 45 IN A 10.53.0.80
```

Перезавантаження зони:

```bash
zone-reload
date +%T
sleep 1
dig @10.53.1.1 www.s20.lab +norec +short
```

Вивід:

```text
zone s20.lab/IN: loaded serial 2026122003
OK
zone reload queued
22:44:26
10.53.0.81
```

### Спостереження за зміною адреси

```bash
for i in $(seq 1 25); do
  echo "$(date +%T) $(dig www.s20.lab +short)"
  sleep 2
done
```

Вивід:

```text
22:44:27 10.53.0.80
22:44:29 10.53.0.80
22:44:31 10.53.0.80
22:44:33 10.53.0.80
22:44:35 10.53.0.80
22:44:37 10.53.0.80
22:44:39 10.53.0.80
22:44:41 10.53.0.80
22:44:43 10.53.0.80
22:44:45 10.53.0.80
22:44:47 10.53.0.80
22:44:49 10.53.0.80
22:44:51 10.53.0.80
22:44:53 10.53.0.80
22:44:55 10.53.0.80
22:44:57 10.53.0.80
22:44:59 10.53.0.80
22:45:01 10.53.0.80
22:45:03 10.53.0.80
22:45:05 10.53.0.80
22:45:07 10.53.0.80
22:45:09 10.53.0.80
22:45:11 10.53.0.80
22:45:13 10.53.0.81
22:45:15 10.53.0.81
```

### Результати вимірювання

| Параметр | Значення |
|---|---|
| Старий IP | 10.53.0.80 |
| Новий IP | 10.53.0.81 |
| TTL перед зміною | 45 с |
| Час перезавантаження | 22:44:26 |
| Прогнозований час зміни | 22:45:11 |
| Фактичний час виявлення зміни | 22:45:13 |
| Прогнозована затримка | 45 с |
| Виміряна затримка | 47 с |
| Різниця | 2 с |

### Перевірка HTTP

```bash
curl -s http://www.s20.lab/
```

```text
server: web-b
Host: www.s20.lab
request URI: /
path: /
query:
client: 10.53.1.1
```

**Чому авторитативний сервер одразу повернув нову адресу, а резолвер — стару?**

Авторитативний сервер отримав нові дані після перезавантаження зони. Резолвер продовжував використовувати старий запис з кешу.

**Чому фактична затримка відрізняється від прогнозованої?**

Запити виконувалися з інтервалом у 2 секунди, тому точний момент зміни міг бути між двома запитами.

## Завдання 5. Негативне кешування

### Прогноз

Формула за RFC 2308:

```text
TTL негативного кешування = min(SOA TTL, SOA minimum)
TTL = min(45, 40) = 40 с
```

Ім'я для експерименту: `new-crrnr.s20.lab`.

### Перевірка неіснуючого імені

```bash
dig @10.53.1.1 new-crrnr.s20.lab +norec
```

Вивід:

```text
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 4218
;; flags: qr aa; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; QUESTION SECTION:
;new-crrnr.s20.lab. IN A

;; AUTHORITY SECTION:
s20.lab. 40 IN SOA ns.s20.lab. admin.s20.lab. 2026122003 3600 600 86400 40

;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
```

### Запит через резолвер

```bash
date +%T
dig new-crrnr.s20.lab
```

Вивід:

```text
22:45:52

;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 55543
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; AUTHORITY SECTION:
s20.lab. 5 IN SOA ns.s20.lab. admin.s20.lab. 2026122003 3600 600 86400 40

;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
```

### Створення нового запису

```bash
echo 'new-crrnr IN A 10.53.0.80' >> s20.lab.zone
sed -i 's/2026122003/2026122004/' s20.lab.zone
zone-reload
date +%T
sleep 1
dig @10.53.1.1 new-crrnr.s20.lab +norec +short
```

Вивід:

```text
zone s20.lab/IN: loaded serial 2026122004
OK
zone reload queued
22:45:52
10.53.0.80
```

### Спостереження за статусом відповіді

```bash
for i in $(seq 1 25); do
  echo "$(date +%T) $(dig new-crrnr.s20.lab | grep -o 'status: [A-Z]*')"
  sleep 2
done
```

Вивід:

```text
22:45:53 status: NXDOMAIN
22:45:55 status: NXDOMAIN
22:45:57 status: NXDOMAIN
22:45:59 status: NOERROR
22:46:01 status: NOERROR
22:46:03 status: NOERROR
22:46:05 status: NOERROR
22:46:07 status: NOERROR
22:46:09 status: NOERROR
22:46:11 status: NOERROR
22:46:13 status: NOERROR
22:46:15 status: NOERROR
22:46:17 status: NOERROR
22:46:19 status: NOERROR
22:46:21 status: NOERROR
22:46:23 status: NOERROR
22:46:25 status: NOERROR
22:46:27 status: NOERROR
22:46:29 status: NOERROR
22:46:31 status: NOERROR
22:46:33 status: NOERROR
22:46:35 status: NOERROR
22:46:37 status: NOERROR
22:46:39 status: NOERROR
22:46:41 status: NOERROR
```

### Результати

| Параметр | Значення |
|---|---|
| Початковий статус | NXDOMAIN |
| TTL запису SOA | 45 с |
| SOA minimum | 40 с |
| Розрахований негативний TTL | 40 с |
| Залишок TTL у відповіді резолвера | 5 с |
| Час створення запису | 22:45:52 |
| Останній NXDOMAIN | 22:45:57 |
| Перший NOERROR | 22:45:59 |
| Виміряна затримка | 7 с |
| IP нового запису | 10.53.0.80 |

**Чому резолвер продовжував повертати NXDOMAIN після створення запису?**

Він зберігав у кеші попередню відповідь про те, що такого імені не існує.

**Чому виміряна затримка менша за розраховану?**

На момент початку експерименту TTL негативної відповіді у резолвера становив лише 5 секунд. Точну причину такого значення не встановлено.

**Для чого потрібне негативне кешування?**

Воно зменшує кількість повторних запитів до DNS-серверів для неіснуючих імен.

## Завдання 6. Затримка пошуку імені

### Вимірювання часу запитів

```bash
dig @10.53.0.53 test.s20.lab A +stats
dig @10.53.0.53 test.s20.lab A +stats
dig @10.53.0.53 test.s20.lab A +stats
dig @10.53.0.54 test.s20.lab A +stats
dig @10.53.0.54 test.s20.lab A +stats
dig @10.53.0.54 test.s20.lab A +stats
dig @10.53.1.1 test.s20.lab A +norec +stats
```

Приклад відповіді resolver-a:

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 13935
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; ANSWER SECTION:
test.s20.lab. 50 IN A 10.53.0.81

;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
```

Приклад відповіді resolver-b:

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 38609
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; ANSWER SECTION:
test.s20.lab. 50 IN A 10.53.0.81

;; Query time: 0 msec
;; SERVER: 10.53.0.54#53(10.53.0.54) (UDP)
```

Відповідь авторитативного сервера:

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 44988
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; ANSWER SECTION:
test.s20.lab. 50 IN A 10.53.0.81

;; AUTHORITY SECTION:
s20.lab. 45 IN NS ns.s20.lab.

;; ADDITIONAL SECTION:
ns.s20.lab. 45 IN A 10.53.1.1

;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
```

| Сервер | Перший запит | Другий запит | Третій запит |
|---|---|---|---|
| Resolver-a | 0 мс | 0 мс | 0 мс |
| Resolver-b | 0 мс | 0 мс | 0 мс |
| Авторитативний | 0 мс | — | — |

### Вимірювання проходження DNS-ієрархії

```bash
dig ns.s20.lab A +trace
```

Вивід:

```text
. 85624 IN NS a.root-servers.net.
;; Received 59 bytes from 10.53.0.53#53(10.53.0.53) in 0 ms

lab. 172800 IN NS ns1.nic.lab.
;; Received 111 bytes from 10.53.0.2#53(a.root-servers.net) in 80 ms

s20.lab. 3600 IN NS ns.s20.lab.
;; Received 97 bytes from 10.53.0.3#53(ns1.nic.lab) in 40 ms

ns.s20.lab. 45 IN A 10.53.1.1
s20.lab. 45 IN NS ns.s20.lab.
;; Received 97 bytes from 10.53.1.1#53(ns.s20.lab) in 1 ms
```

Повторні запити:

```bash
dig @10.53.0.53 ns.s20.lab A +noall +answer +stats
dig @10.53.0.53 ns.s20.lab A +noall +answer +stats
```

Вивід:

```text
ns.s20.lab. 45 IN A 10.53.1.1
;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)

ns.s20.lab. 45 IN A 10.53.1.1
;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
```

### Результати вимірювання

| Етап | Час |
|---|---|
| Початковий запит до резолвера | 0 мс |
| Кореневий сервер | 80 мс |
| TLD-сервер | 40 мс |
| Авторитативний сервер | 1 мс |
| Сума часу етапів | 121 мс |
| Повторний запит через резолвер | 0 мс |

**Чому повторні запити виконуються швидше?**

Резолвер зберігає отримані записи у кеші, тому йому не потрібно кожного разу проходити всю ієрархію DNS.

**Чому перші запити до resolver-a та resolver-b також показали 0 мс?**

Можливо, необхідні записи або інформація про делегування вже були у кеші. Повністю порожній кеш перед вимірюванням не перевірявся.

**Який сервер має найбільшу затримку?**

Кореневий сервер — 80 мс.

## Завдання 7. Зупинка власного сервера

### Заповнення кешу резолверів

```bash
dig @10.53.0.53 www.s20.lab +noall +answer
dig @10.53.0.54 www.s20.lab +noall +answer
```

Вивід:

```text
www.s20.lab. 45 IN A 10.53.0.81
www.s20.lab. 45 IN A 10.53.0.81
```

### Зупинка авторитативного сервера

```bash
named-stop
date +%T
```

```text
22:48:04
```

Перевірка доступності:

```bash
dig @10.53.1.1 www.s20.lab +time=2 +tries=1
```

```text
;; communications error to 10.53.1.1#53: connection refused
;; no servers could be reached
```

### Запити до резолверів після зупинки

```bash
dig @10.53.0.53 www.s20.lab
```

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 43033
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; ANSWER SECTION:
www.s20.lab. 45 IN A 10.53.0.81

;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
```

```bash
dig @10.53.0.54 www.s20.lab
```

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 107
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; ANSWER SECTION:
www.s20.lab. 45 IN A 10.53.0.81

;; Query time: 0 msec
;; SERVER: 10.53.0.54#53(10.53.0.54) (UDP)
```

### Перевірка після закінчення TTL

Очікувалося, що resolver-a поверне SERVFAIL або не зможе отримати відповідь, а resolver-b зможе повернути застарілий запис завдяки механізму serve-expired.

Для повторного експерименту використано команди:

```bash
dig @10.53.0.53 www.s20.lab +noall +answer
dig @10.53.0.54 www.s20.lab +noall +answer
named-stop
date +%T
sleep 55
date +%T
dig @10.53.0.53 www.s20.lab +time=10 +tries=1
dig @10.53.0.54 www.s20.lab +time=10 +tries=1
```

Вивід:

```text
www.s20.lab. 45 IN A 10.53.0.81
www.s20.lab. 45 IN A 10.53.0.81
22:55:02
22:55:57
```

Відповідь resolver-a:

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 14689
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; ANSWER SECTION:
www.s20.lab. 45 IN A 10.53.0.81

;; Query time: 1 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Sun Dec 20 22:55:57 UTC 2026
```

Відповідь resolver-b:

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 30284
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; ANSWER SECTION:
www.s20.lab. 45 IN A 10.53.0.81

;; Query time: 0 msec
;; SERVER: 10.53.0.54#53(10.53.0.54) (UDP)
;; WHEN: Sun Dec 20 22:55:57 UTC 2026
```

### Відновлення роботи сервера

```bash
named-start
sleep 3
dig @10.53.1.1 www.s20.lab +norec
```

Вивід:

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 45789
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; ANSWER SECTION:
www.s20.lab. 45 IN A 10.53.0.81

;; AUTHORITY SECTION:
s20.lab. 45 IN NS ns.s20.lab.

;; ADDITIONAL SECTION:
ns.s20.lab. 45 IN A 10.53.1.1

;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sun Dec 20 22:56:00 UTC 2026
```

### Результати експерименту

| Етап | Resolver-a | Resolver-b |
|---|---|---|
| До зупинки | NOERROR, TTL 45 | NOERROR, TTL 45 |
| Одразу після зупинки | NOERROR, TTL 45 | NOERROR, TTL 45 |
| Через 55 секунд у повторному експерименті | NOERROR, TTL 45 | NOERROR, TTL 45 |
| IP-адреса | 10.53.0.81 | 10.53.0.81 |

**Чому резолвери можуть відповідати після зупинки авторитативного сервера?**

Вони можуть використовувати записи, які раніше зберегли у кеші.

**Що таке serve-expired?**

Це механізм, який дозволяє резолверу за певних умов повертати застарілі записи, якщо отримати нові дані від авторитативного сервера неможливо.

**Чи підтвердився прогноз?**

Не повністю. Обидва резолвери через 55 секунд повернули NOERROR та TTL 45. Очікуваної різниці між ними не було.

У повторному експерименті доступність авторитативного сервера після очікування 55 секунд окремо не перевірялася. Тому не можна точно встановити причину такого результату або підтвердити роботу serve-expired.

## Остаточний вміст файлу зони

```bash
cat s20.lab.zone
```

```dns
; Zone s20.lab — starting version.
; After every change: increase the serial, then run zone-reload

$TTL 45
@     45 IN SOA ns.s20.lab. admin.s20.lab. (
            2026122004 ; serial
            3600       ; refresh
            600        ; retry
            86400      ; expire
            40         ; minimum
        )

@     IN NS ns.s20.lab.
ns    IN A 10.53.1.1

www       IN A      10.53.0.81
app       IN CNAME  www
mail      IN A      10.53.0.80
@         IN MX     50 mail
@         IN TXT    "lab-token=5e85d9ca"
test 50   IN A      10.53.0.81
new-crrnr IN A      10.53.0.80
```

## Висновок

Під час лабораторної роботи я ознайомився з роботою DNS, розібрав складові URI та перевірив проходження DNS-ієрархії. Створив власну DNS-зону та додав записи A, CNAME, MX і TXT.

Також перевірив роботу TTL, негативного кешування та виміряв час DNS-запитів. Переконався, що кешування дозволяє зменшити час отримання відповіді та певний час отримувати записи навіть після зупинки авторитативного сервера.

Під час останнього експерименту очікувана різниця між резолверами не підтвердилася.

## Використання штучного інтелекту

Під час виконання лабораторної роботи використовував ChatGPT для допомоги з командами, пояснення отриманих результатів, виправлення помилок та оформлення звіту 

