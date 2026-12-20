# Лабораторна робота 2. TLS та сертифікати

| Поле | Значення |
| --- | --- |
| ПІБ | Магомедов Ельдар |
| Група | ІПЗ 2 |
| Ідентифікатор | `s20` |
| Дата виконання | 20.12.2026 |
| Середовище | GitHub Codespaces, Docker, Ubuntu 24.04 |
| Версія OpenSSL | `OpenSSL 3.0.13 30 Jan 2024 (Library: OpenSSL 3.0.13 30 Jan 2024)` |

## Параметри варіанта

| Параметр | Значення |
| --- | --- |
| Віддалений сервер | `edge.s20.lab` |
| Імена для сертифіката | `www.s20.lab`, `shop.s20.lab` |
| Ваш сервер (IP) | `10.53.1.1` |

## Завдання 1. HTTP і HTTPS у дампі трафіку

**Вивід кроку 1.1**

```text
[1] 37
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
server: web
Host: edge.s20.lab
SNI:
protocol: HTTP/1.1
client: 10.53.1.1
10 packets captured
10 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 8 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 80' > t1-http.txt
22:04:13.618219 IP 10.53.1.1.41674 > 10.53.0.80.80: Flags [P.], seq 1:76, ack 1, win 502, options [nop,nop,TS val 3587030507 ecr 1270320012], length 75: HTTP: GET / HTTP/1.1
....K...GET / HTTP/1.1
Host: edge.s20.lab
server: web
Host: edge.s20.lab
```

**Вивід кроку 1.2**

```text
[1] 50
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
server: web
Host: edge.s20.lab
SNI: edge.s20.lab
protocol: HTTP/2.0 TLSv1.3
client: 10.53.1.1
22 packets captured
22 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 8 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t1-https.txt
0
1
```

| Що шукали в дампі | HTTP | HTTPS |
| --- | --- | --- |
| Рядок запиту `GET /` | Видно | Не видно |
| Заголовок `Host` | Видно | Не видно |
| Тіло відповіді (`server: web`) | Видно | Не видно |
| Ім’я віддаленого сервера (кількість входжень) | 2 | 1 |

У дампі HTTP ім’я є в заголовку запиту та в тілі відповіді. Для HTTPS я бачу відповідь у терміналі, бо `curl` уже розшифрував її. У самому дампі пошук `GET /` і `server: web` дав `0`.

**У якому повідомленні й полі передається ім’я сервера, яке видно в дампі HTTPS?**

Клієнт передав `edge.s20.lab` у полі `host_name` розширення `server_name` (SNI) повідомлення `ClientHello`.

**Чому рядок `SNI:` порожній для HTTP і заповнений для HTTPS?**

Для звичайного HTTP немає рукостискання TLS. Сервер отримав ім’я із заголовка `Host`, тому поле SNI залишилося порожнім. Для HTTPS клієнт передав ім’я ще під час рукостискання.

**Що визначило версію HTTP у другому випадку, якщо обидва запити виконано через `curl`?**

Під час рукостискання TLS клієнт запропонував протоколи через ALPN, а сервер вибрав `h2`. Тому у відповіді HTTPS видно `HTTP/2.0 TLSv1.3`. Для запиту на порт 80 `curl` використав HTTP/1.1.

## Завдання 2. Рукостискання по записах

**Вивід кроку 2.1 (TLS 1.3)**

```text
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=323
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=118
Received Record
  Content Type = ChangeCipherSpec (20)
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    EncryptedExtensions, Length=15
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Certificate, Length=972
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    CertificateVerify, Length=74
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ChangeCipherSpec (20)
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Alert (21)
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
ALPN protocol: h2
Verify return code: 0 (ok)
```

**Вивід кроку 2.2 (TLS 1.2)**

```text
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=218
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=74
Received Record
  Content Type = Handshake (22)
    Certificate, Length=967
Received Record
  Content Type = Handshake (22)
    ServerKeyExchange, Length=111
Received Record
  Content Type = Handshake (22)
    ServerHelloDone, Length=0
Sent Record
  Content Type = Handshake (22)
    ClientKeyExchange, Length=33
Sent Record
  Content Type = ChangeCipherSpec (20)
Sent Record
  Content Type = Handshake (22)
    Finished, Length=12
Received Record
  Content Type = Handshake (22)
    NewSessionTicket, Length=214
Received Record
  Content Type = ChangeCipherSpec (20)
Received Record
  Content Type = Handshake (22)
    Finished, Length=12
Sent Record
  Content Type = ApplicationData (23)
Sent Record
  Content Type = Alert (21)
New, TLSv1.2, Cipher is ECDHE-ECDSA-AES256-GCM-SHA384
ALPN protocol: h2
    Verify return code: 0 (ok)
```

**Записи TLS 1.3**

| № | Напрям | `Content Type` | `Inner Content Type` | Повідомлення | `Length` |
| --- | --- | --- | --- | --- | --- |
| 1 | Клієнт → сервер | Handshake (22) | — | ClientHello | 323 |
| 2 | Сервер → клієнт | Handshake (22) | — | ServerHello | 118 |
| 3 | Сервер → клієнт | ChangeCipherSpec (20) | — | ChangeCipherSpec | — |
| 4 | Сервер → клієнт | ApplicationData (23) | Handshake (22) | EncryptedExtensions | 15 |
| 5 | Сервер → клієнт | ApplicationData (23) | Handshake (22) | Certificate | 972 |
| 6 | Сервер → клієнт | ApplicationData (23) | Handshake (22) | CertificateVerify | 74 |
| 7 | Сервер → клієнт | ApplicationData (23) | Handshake (22) | Finished | 48 |
| 8 | Клієнт → сервер | ChangeCipherSpec (20) | — | ChangeCipherSpec | — |
| 9 | Клієнт → сервер | ApplicationData (23) | Handshake (22) | Finished | 48 |
| 10 | Клієнт → сервер | ApplicationData (23) | Alert (21) | Alert | — |

**Записи TLS 1.2**

| № | Напрям | `Content Type` | `Inner Content Type` | Повідомлення | `Length` |
| --- | --- | --- | --- | --- | --- |
| 1 | Клієнт → сервер | Handshake (22) | — | ClientHello | 218 |
| 2 | Сервер → клієнт | Handshake (22) | — | ServerHello | 74 |
| 3 | Сервер → клієнт | Handshake (22) | — | Certificate | 967 |
| 4 | Сервер → клієнт | Handshake (22) | — | ServerKeyExchange | 111 |
| 5 | Сервер → клієнт | Handshake (22) | — | ServerHelloDone | 0 |
| 6 | Клієнт → сервер | Handshake (22) | — | ClientKeyExchange | 33 |
| 7 | Клієнт → сервер | ChangeCipherSpec (20) | — | ChangeCipherSpec | — |
| 8 | Клієнт → сервер | Handshake (22) | — | Finished | 12 |
| 9 | Сервер → клієнт | Handshake (22) | — | NewSessionTicket | 214 |
| 10 | Сервер → клієнт | ChangeCipherSpec (20) | — | ChangeCipherSpec | — |
| 11 | Сервер → клієнт | Handshake (22) | — | Finished | 12 |
| 12 | Клієнт → сервер | ApplicationData (23) | — | ApplicationData | — |
| 13 | Клієнт → сервер | Alert (21) | — | Alert | — |

У стовпці `Length` записав довжину повідомлення рукостискання у байтах. Позначка «—» означає, що такого поля немає у відфільтрованому виводі. Для `ServerHelloDone` довжина справді дорівнює нулю.

**Вивід кроку 2.3**

```text
        extension_type=server_name(0), length=17
          0000 - 00 0f 00 00 0c 65 64 67-65 2e 73 32 30 2e 6c   .....edge.s20.l
          000f - 61 62                                          ab
        extension_type=ec_point_formats(11), length=4
```

**Вивід кроку 2.4**

```text
[1] 66
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
23 packets captured
23 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 6 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t2-dump-$v.txt
TLS 1.3: 0
[1] 72
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
21 packets captured
21 packets received by filter
0 packets dropped by kernel
[1]+  Exit 124                timeout 6 tcpdump -ni eth0 -A -s0 -l 'host 10.53.0.80 and tcp port 443' > t2-dump-$v.txt
TLS 1.2: 2
```

| Показник | TLS 1.3 | TLS 1.2 |
| --- | --- | --- |
| Довжина ClientHello, байт | 323 | 218 |
| Номер першого запису, тип якого спостерігач не бачить | № 4 | Зовнішній тип видно в усіх записах. З № 8 приховано вміст повідомлення клієнта |
| Кількість RTT від ClientHello до першого HTTP-запиту | 1 | 2 |
| Чи видно сертифікат у дампі (крок 2.4) | Ні, 0 збігів | Так, 2 збіги |
| Обраний протокол ALPN | `h2` | `h2` |

**За якими рядками визначено початок шифрування? Що бачить спостерігач?**

У записі № 4 видно `Content Type = ApplicationData (23)`, а нижче — `Inner Content Type = Handshake (22)` і `EncryptedExtensions, Length=15`. OpenSSL на стороні клієнта розшифрував запис. Спостерігач бачить лише зовнішній тип `ApplicationData` і довжину зашифрованого запису. Запис `ChangeCipherSpec` № 8 передається відкрито.

**Чому ClientHello у TLS 1.3 довший? Яке розширення скорочує рукостискання на один RTT?**

У моєму вимірюванні різниця становить 105 байт. У TLS 1.3 клієнт одразу надсилає відкриту частину тимчасового ключа в `key_share`. Сервер може відповісти своєю частиною в `ServerHello`, тому окремий обмін ключами, як у TLS 1.2, тут не потрібен.

**З чого складаються 17 байт розширення `server_name`?**

У `edge.s20.lab` 12 символів ASCII. Перші два байти `00 0f` задають довжину списку імен, `00` — тип імені, а `00 0c` — довжину самого імені. Разом виходить `2 + 1 + 2 + 12 = 17` байт.

**Навіщо в TLS 1.3 передається ChangeCipherSpec?**

Він потрібен для сумісності зі старими мережевими пристроями, які очікують такий запис. У TLS 1.3 цей запис не перемикає шифрування.

## Завдання 3. Сертифікат для власного сервера

**Вивід кроку 3.1**

```text
збережено /lab/tls/acme-root.crt
subject=CN = Pebble Root CA 2459b4
notBefore=Dec 20 22:01:41 2026 GMT
notAfter=Dec 20 22:01:41 2056 GMT
```

**Вивід кроку 3.2**

```text
curl: (60) SSL certificate problem: self-signed certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
```

**Вивід кроку 3.3 (останні рядки `lego` і журнал nginx)**

Перший запуск `lego` я перервав під час перевірки `www.s20.lab`. Коли запустив команду ще раз, авторизація цього імені вже була чинною.

```text
…
2026/12/20 22:13:50 [INFO] [shop.s20.lab] acme: use http-01 solver
2026/12/20 22:13:50 [INFO] [www.s20.lab] acme: authorization already valid; skipping challenge
2026/12/20 22:13:50 [INFO] [shop.s20.lab] acme: Trying to solve HTTP-01
2026/12/20 22:13:54 [INFO] [shop.s20.lab] The server validated our request
2026/12/20 22:13:54 [INFO] [www.s20.lab, shop.s20.lab] acme: Validations succeeded; requesting certificates
2026/12/20 22:13:54 [INFO] Wait for certificate [timeout: 30s, interval: 500ms]
2026/12/20 22:13:54 [INFO] [www.s20.lab] Server responded with a certificate.
10.53.0.10 - - [20/Dec/2026:22:13:01 +0000] "GET /.well-known/acme-challenge/N9F72hXqBnJ4V-hahUz7xLFv-Vo6pIUSq6bChWrgGIg HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [20/Dec/2026:22:13:01 +0000] "GET /.well-known/acme-challenge/N9F72hXqBnJ4V-hahUz7xLFv-Vo6pIUSq6bChWrgGIg HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [20/Dec/2026:22:13:01 +0000] "GET /.well-known/acme-challenge/N9F72hXqBnJ4V-hahUz7xLFv-Vo6pIUSq6bChWrgGIg HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [20/Dec/2026:22:13:07 +0000] "GET /.well-known/acme-challenge/uHNWB0NbDTOHEllXtWqItsm0ywr0sSsHxYbo0oEyjFA HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [20/Dec/2026:22:13:07 +0000] "GET /.well-known/acme-challenge/uHNWB0NbDTOHEllXtWqItsm0ywr0sSsHxYbo0oEyjFA HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [20/Dec/2026:22:13:07 +0000] "GET /.well-known/acme-challenge/uHNWB0NbDTOHEllXtWqItsm0ywr0sSsHxYbo0oEyjFA HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [20/Dec/2026:22:13:50 +0000] "GET /.well-known/acme-challenge/L6Dc0xIbKmW1JxlKxaDqp4z5E1Uey8tHmcR1jXVGtcc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [20/Dec/2026:22:13:50 +0000] "GET /.well-known/acme-challenge/L6Dc0xIbKmW1JxlKxaDqp4z5E1Uey8tHmcR1jXVGtcc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [20/Dec/2026:22:13:50 +0000] "GET /.well-known/acme-challenge/L6Dc0xIbKmW1JxlKxaDqp4z5E1Uey8tHmcR1jXVGtcc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
```

**Вивід кроку 3.4**

```text
subject=CN = www.s20.lab
issuer=CN = Pebble Intermediate CA 321973
notBefore=Dec 20 22:13:54 2026 GMT
notAfter=Dec 20 22:13:53 2031 GMT
serial=129749E87BF565A8
X509v3 Subject Alternative Name:
    DNS:www.s20.lab, DNS:shop.s20.lab
subject=CN = Pebble Intermediate CA 321973
issuer=CN = Pebble Root CA 2459b4
```

**Вивід кроку 3.5**

```text
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful
2026/12/20 22:14:52 [notice] 100#100: signal process started
curl: (60) SSL certificate problem: unable to get local issuer certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
Certificate chain
 0 s:CN = www.s20.lab
   i:CN = Pebble Intermediate CA 321973
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec 20 22:13:54 2026 GMT; NotAfter: Dec 20 22:13:53 2031 GMT
---
Verify return code: 21 (unable to verify the first certificate)
```

**Вивід кроку 3.6**

```text
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful
2026/12/20 22:15:18 [notice] 108#108: signal process started
curl: (60) SSL certificate problem: unable to get local issuer certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
Certificate chain
 0 s:CN = www.s20.lab
   i:CN = Pebble Intermediate CA 321973
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec 20 22:13:54 2026 GMT; NotAfter: Dec 20 22:13:53 2031 GMT
 1 s:CN = Pebble Intermediate CA 321973
   i:CN = Pebble Root CA 2459b4
   a:PKEY: rsaEncryption, 2048 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec 20 22:01:41 2026 GMT; NotAfter: Dec 20 22:01:41 2056 GMT
---
Verify return code: 0 (ok)
server: s20 (https)
Host: shop.s20.lab
SNI: shop.s20.lab
protocol: TLSv1.3
```

Повторний запит `curl -sS --cacert /lab/tls/acme-root.crt https://www.s20.lab/`

```text
server: s20 (https)
Host: www.s20.lab
SNI: www.s20.lab
protocol: TLSv1.3
```

| Параметр | Значення |
| --- | --- |
| Видавець сертифіката сервера | Pebble Intermediate CA 321973 |
| Видавець сертифіката видавця | Pebble Root CA 2459b4 |
| Імена в SAN | `www.s20.lab`, `shop.s20.lab` |
| Строк дії (від – до) | 20.12.2026 22:13:54 – 20.12.2031 22:13:53 GMT |
| Тип ключа сервера і алгоритм підпису | `id-ecPublicKey`, 256 біт, підпис `RSA-SHA256` |
| Кількість сертифікатів, які надсилає сервер | Крок 3.5 — один, крок 3.6 — два |

**Хто і як перевірив, що я контролюю обидва імена?**

Центр сертифікації Pebble перевірив імена через HTTP-01. Клієнт `lego` розмістив файли перевірки на сервері. У журналі nginx видно запити від `10.53.0.10` до `/.well-known/acme-challenge/` з кодом `200`. Для `www.s20.lab` є рядок `authorization already valid`, для `shop.s20.lab` — `The server validated our request`. Результат для обох імен підтверджує `Validations succeeded`.

**Чому в кроці 3.5 перевірка не пройшла, хоча корінь вказано в `--cacert`?**

Сервер надіслав лише свій сертифікат. Клієнту бракувало проміжного сертифіката, щоб побудувати ланцюжок до довіреного кореня. Після додавання сертифіката видавця у списку з’явився запис № 1, а код перевірки змінився з `21` на `0`.

**Що означають `id-ecPublicKey` і `RSA-SHA256` та чому вони не суперечать одне одному?**

`id-ecPublicKey` описує відкритий ключ сервера на еліптичній кривій. `RSA-SHA256` показує, як видавець підписав сертифікат своїм ключем RSA. Це два різні ключі.

**Що станеться після перезапуску стенда? Який є аналог у реальній інфраструктурі?**

Pebble створить нові кореневий і проміжний ключі. Старий сертифікат не пройде перевірку з новим коренем. Потрібно знову зберегти корінь, отримати сертифікат і встановити повний ланцюжок (кроки 3.1, 3.3 і 3.6). Схожа ситуація виникає під час заміни кореневого центру сертифікації, коли старий корінь вилучають зі сховища довіри.

## Завдання 4. Діагностика несправностей

**Вивід кроку 4.1**

```text
=== f1.s20.lab
curl: (60) SSL certificate problem: unable to get local issuer certificate
Certificate chain
 0 s:CN = f1.s20.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec 20 22:01:40 2026 GMT; NotAfter: Mar 20 22:01:40 2027 GMT
---
Verify return code: 21 (unable to verify the first certificate)
=== f2.s20.lab
curl: (60) SSL certificate problem: unable to get local issuer certificate
Certificate chain
 0 s:CN = f2.s20.lab
   i:O = Foreign Org, CN = Foreign Intermediate CA
   v:NotBefore: Dec 20 22:01:40 2026 GMT; NotAfter: Mar 20 22:01:40 2027 GMT
 1 s:O = Foreign Org, CN = Foreign Intermediate CA
   i:O = Foreign Org, CN = Foreign Root CA
   v:NotBefore: Dec 20 22:01:40 2026 GMT; NotAfter: Dec 19 22:01:40 2031 GMT
---
Verify return code: 20 (unable to get local issuer certificate)
=== f3.s20.lab
curl: (60) SSL certificate problem: self-signed certificate
Certificate chain
 0 s:CN = f3.s20.lab
   i:CN = f3.s20.lab
   v:NotBefore: Dec 20 22:01:40 2026 GMT; NotAfter: Mar 20 22:01:40 2027 GMT
---
Verify return code: 18 (self-signed certificate)
=== f4.s20.lab
server: web, f4
Certificate chain
 0 s:CN = f4.s20.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec 20 22:01:40 2026 GMT; NotAfter: Mar 20 22:01:40 2027 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec 20 22:01:39 2026 GMT; NotAfter: Dec 19 22:01:39 2031 GMT
---
Verify return code: 0 (ok)
=== f5.s20.lab
curl: (60) SSL: no alternative certificate subject name matches target host name 'f5.s20.lab'
Certificate chain
 0 s:CN = old.s20.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec 20 22:01:40 2026 GMT; NotAfter: Mar 20 22:01:40 2027 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec 20 22:01:39 2026 GMT; NotAfter: Dec 19 22:01:39 2031 GMT
---
Verify return code: 0 (ok)
```

| Сервер | Помилка `curl` | `Verify return code` | Яка перевірка не пройшла | Рядок виводу, що це доводить | Що має змінити власник сервера |
| --- | --- | --- | --- | --- | --- |
| f1 | (60) unable to get local issuer certificate | 21 | Бракує проміжного сертифіката | `i:O = OPISM Lab, CN = OPISM Stand Intermediate CA`, запису № 1 немає | Додати до ланцюжка проміжний сертифікат OPISM |
| f2 | (60) unable to get local issuer certificate | 20 | Немає довіри до кореня видавця | `i:O = Foreign Org, CN = Foreign Root CA` | Отримати сертифікат від довіреного центру й установити його з проміжним |
| f3 | (60) self-signed certificate | 18 | Сертифікат самопідписаний і не має довіри | `Verify return code: 18 (self-signed certificate)` | Замінити його сертифікатом від довіреного центру |
| f4 | Помилки немає | 0 | Усі перевірки пройшли | `server: web, f4` і `Verify return code: 0 (ok)` | Змін не потрібно |
| f5 | (60) no alternative certificate subject name matches target host name | 0 | Ім’я сервера відсутнє в SAN | `0 s:CN = old.s20.lab`, а `curl` перевіряв `f5.s20.lab` | Установити сертифікат із `f5.s20.lab` у SAN |

**Як відрізнити відсутній проміжний сертифікат від недовіреного центру за помилки `unable to get local issuer certificate`?**

У `f1` є лише запис № 0. Сертифікат видав проміжний центр OPISM, але його сертифіката в ланцюжку немає. У `f2` видно і № 0, і № 1. Ланцюжок веде до `Foreign Root CA`, якого немає серед довірених коренів стенда. Самого повідомлення `curl` для розрізнення цих випадків недостатньо.

**Чому для `f5` OpenSSL повернув `0 (ok)`, а `curl` повідомив про помилку?**

Ключ `-servername` задав SNI. У наведеній команді `s_client` перевірив ланцюжок без перевірки імені. `curl` також порівняв ім’я з URL із SAN. Для такої перевірки в OpenSSL потрібно додати `-verify_hostname f5.s20.lab`.

**Які сервери відповіли б на `curl -k` і що при цьому втрачається?**

На цьому стенді очікую відповідь від усіх п’яти серверів. Шифрування залишається, але `-k` вимикає перевірку сертифіката й імені сервера. Тому клієнт не може підтвердити, з ким саме встановив з’єднання.

## Завдання 5. Ціна нового з’єднання

**Прогноз до вимірювання (крок 5.1)**

Час рахую від початку запиту. Для нового з’єднання закладаю 1 RTT на запит до DNS-резолвера та 1 RTT на TCP.

| Етап | TLS 1.3, нове з’єднання | TLS 1.2, нове з’єднання | Повторне використання з’єднання |
| --- | ---: | ---: | ---: |
| `time_connect` | 2 RTT | 2 RTT | 0 RTT |
| `time_appconnect` | 3 RTT | 4 RTT | 0 RTT |
| `time_starttransfer` | 4 RTT | 5 RTT | 1 RTT |

**Вивід кроку 5.2**

```text
0.050843 0.075953 0.104558 0.129823 0.129877 2 1
0.025425 0.050600 0.079389 0.104706 0.104770 2 1
0.025435 0.050547 0.079090 0.104452 0.104501 2 1
0.025391 0.050498 0.104248 0.129587 0.129637 2 1
0.025467 0.050588 0.104265 0.129590 0.129640 2 1
0.025401 0.050535 0.106277 0.131742 0.131795 2 1
```

**Вивід кроку 5.3**

```text
0.025471 0.050653 0.079227 0.104560 0.104606 2 1
0.000013 0.000000 0.000000 0.025282 0.025346 2 0
0.000017 0.000000 0.000000 0.025304 0.025373 2 0
```

Перші п’ять стовпців виводу показують час у секундах. Далі йдуть версія HTTP і кількість нових з’єднань. У кроці 5.2 перші три запити виконано через TLS 1.3, наступні три — через TLS 1.2.

| Запит | `namelookup` | `connect` | `appconnect` | `starttransfer` | `total` | `num_connects` |
| --- | --- | --- | --- | --- | --- | --- |
| TLS 1.3, нове № 1 | 0.050843 | 0.075953 | 0.104558 | 0.129823 | 0.129877 | 1 |
| TLS 1.3, нове № 2 | 0.025425 | 0.050600 | 0.079389 | 0.104706 | 0.104770 | 1 |
| TLS 1.3, нове № 3 | 0.025435 | 0.050547 | 0.079090 | 0.104452 | 0.104501 | 1 |
| TLS 1.2, нове № 1 | 0.025391 | 0.050498 | 0.104248 | 0.129587 | 0.129637 | 1 |
| TLS 1.2, нове № 2 | 0.025467 | 0.050588 | 0.104265 | 0.129590 | 0.129640 | 1 |
| TLS 1.2, нове № 3 | 0.025401 | 0.050535 | 0.106277 | 0.131742 | 0.131795 | 1 |
| 5.3, перший | 0.025471 | 0.050653 | 0.079227 | 0.104560 | 0.104606 | 1 |
| 5.3, другий | 0.000013 | 0.000000 | 0.000000 | 0.025282 | 0.025346 | 0 |
| 5.3, третій | 0.000017 | 0.000000 | 0.000000 | 0.025304 | 0.025373 | 0 |

**RTT, визначений вимірюванням, і з якого значення його визначено**

Для кожного нового з’єднання відняв `time_namelookup` від `time_connect`. Так отримав час встановлення TCP. Медіана семи різниць дорівнює **25,121 мс**. Наприклад, у другому запиті TLS 1.2 це `0,050588 − 0,025467 = 0,025121 с`. Повторні запити через те саме з’єднання також зайняли близько 25 мс.

**Виміряні значення в RTT**

Кожен час поділив на `0,025121 с`.

| Запит | `namelookup` | `connect` | `appconnect` | `starttransfer` | `total` |
| --- | --- | --- | --- | --- | --- |
| TLS 1.3, нове № 1 | 2,02 | 3,02 | 4,16 | 5,17 | 5,17 |
| TLS 1.3, нове № 2 | 1,01 | 2,01 | 3,16 | 4,17 | 4,17 |
| TLS 1.3, нове № 3 | 1,01 | 2,01 | 3,15 | 4,16 | 4,16 |
| TLS 1.2, нове № 1 | 1,01 | 2,01 | 4,15 | 5,16 | 5,16 |
| TLS 1.2, нове № 2 | 1,01 | 2,01 | 4,15 | 5,16 | 5,16 |
| TLS 1.2, нове № 3 | 1,01 | 2,01 | 4,23 | 5,24 | 5,25 |
| 5.3, перший | 1,01 | 2,02 | 3,15 | 4,16 | 4,16 |
| 5.3, другий | 0,0005 | 0,00 | 0,00 | 1,01 | 1,01 |
| 5.3, третій | 0,0007 | 0,00 | 0,00 | 1,01 | 1,01 |

**Де вимірювання відрізняються від цілого числа RTT і чому?**

Перший запит TLS 1.3 зайняв до першого байта близько 5,17 RTT замість 4. Майже весь додатковий RTT припав на DNS. У наступних двох запитах цей етап скоротився приблизно з 51 до 25 мс. Менші відхилення після `appconnect` пов’язані з обробкою TLS, роботою сервера та плануванням процесів. Для другого й третього запитів кроку 5.3 `num_connects = 0`, тому витрат на нові TCP і TLS немає.

**Чому `time_namelookup` не близький до нуля, хоча резолвер має ім’я в кеші? Коли час був би приблизно вдвічі більшим?**

Кеш резолвера розташований на іншому вузлі, `10.53.0.53`. Клієнт усе одно надсилає йому запит і чекає відповіді. Якби для пошуку знадобилися два послідовні обміни з такою самою затримкою, час зріс би приблизно до 50 мс. У кроці 5.3 сам `curl` уже мав відкрите з’єднання, тому пошук зайняв лише 13 і 17 мкс.

**Скільки часу займе очікування мережі для 200 послідовних запитів?**

Беру 1 RTT на DNS для кожного нового з’єднання, як у прогнозі. Для одного спільного з’єднання TLS 1.3 пошук імені, TCP і TLS виконуються лише раз. Час обробки та передавання великого тіла відповіді не враховую.

| Варіант | Розрахунок | Мережевий час за RTT 25,121 мс |
| --- | --- | ---: |
| Нове TLS 1.3 для кожного запиту | 200 × (1 DNS + 1 TCP + 1 TLS + 1 HTTP) = 800 RTT | 20,10 с |
| Нове TLS 1.2 для кожного запиту | 200 × (1 DNS + 1 TCP + 2 TLS + 1 HTTP) = 1000 RTT | 25,12 с |
| Одне з’єднання TLS 1.3 | 4 + 199 × 1 = 203 RTT | 5,10 с |

## Висновки

**Що виявилося несподіваним.** Я очікував, що після встановлення повного ланцюжка обидва запити одразу пройдуть. У кроці 3.6 перший `curl` ще показав `unable to get local issuer certificate`, хоча наступна перевірка OpenSSL уже дала `Verify return code: 0 (ok)`. Повторний запит до того самого імені без зміни файлів повернув `Host: www.s20.lab`.

**Яке питання залишилося без відповіді.** Чому перший пошук `edge.s20.lab` у кроці 5.2 зайняв `0.050843` с? Порівняв його з наступними значеннями `0.025425` і `0.025435` с. Час встановлення TCP в усіх трьох випадках майже однаковий. Без дампа DNS за цей момент не вдалося встановити, чи був додатковий запит, чи довше надходила одна відповідь.

## Декларація використання ШІ

**Використовувалися інструменти ШІ** — так, ChatGPT.

Команди виконував самостійно в контейнері `s20`. ChatGPT допоміг підставити параметри варіанта в команди, розібрати помилки запуску, перевірити вивід за знімками екрана, пояснити результати, розрахувати RTT та оформити відповіді й таблиці в Markdown.
