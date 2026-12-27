# DNS и поща: работен лист

Ученик: Деян Нъков, 12Г, №10

Фирма от курсовата работа: BioLab Research OOD

Домейн за част 2: Micar Innovation, `micar21.com`. От сектора на BioLab е, защото е софийска биотехнологична фирма, която прави научни изследвания за нови лекарства.

Доказателствата са в `pismo-A.txt`, `pismo-B.txt`, `domein-izhodi.txt` и `internet-nl.png`.

## Част 1. Истинско ли е това писмо?

### 1.1 Обобщението на Gmail

|  | Писмо A | Писмо B |
|---|---|---|
| Тема | You appeared in 5 searches | European Investment Bank |
| From: (име и адрес) | LinkedIn, notifications-noreply@linkedin.com | Ms Barbara Balke, Ms.Barbara.Balke@secretary.net |
| SPF | PASS, IP 108.174.6.205 | PASS, IP 74.208.4.201 |
| DKIM | PASS, linkedin.com | PASS, secretary.net |
| DMARC | PASS | PASS |

### 1.2 Веригата Received

|  | Писмо A | Писмо B |
|---|---|---|
| Изпращащ сървър | maile-de.linkedin.com [108.174.6.205] | mout.mail.com [74.208.4.201] |
| Колко Received реда има общо | 2 | 3 |
| Време между първия и последния ред | 0 секунди | 5 секунди |

При писмо B най-долният ред показва, че то е написано през уеб пощата на mail.com от адрес 102.64.152.228. Този ред не е от Google, затова му вярвам по-малко.

### 1.3 Authentication-Results, ред по ред

|  | Писмо A | Писмо B |
|---|---|---|
| spf= и за кой домейн | pass, bounce.linkedin.com | pass, secretary.net |
| dkim= и за кой домейн | pass, linkedin.com и maile.linkedin.com | pass, secretary.net |
| dmarc=, политиката и header.from= | pass, p=REJECT, linkedin.com | pass, p=QUARANTINE, secretary.net |
| Изравнен ли е SPF с From: | да, bounce.linkedin.com е поддомейн на linkedin.com | да, и двата са secretary.net |
| Изравнен ли е DKIM с From: | да, d=linkedin.com | да, d=secretary.net |

### 1.4 От подписа до ключа в DNS

|  | Писмо A | Писмо B |
|---|---|---|
| d= и s= | d=linkedin.com, s=d2048-202308-00 | d=secretary.net, s=s1089575 |
| Командата | `Resolve-DnsName d2048-202308-00._domainkey.linkedin.com -Type TXT` | `Resolve-DnsName s1089575._domainkey.secretary.net -Type TXT` |
| Има ли ключ (p=...)? | да, p=MIIBIjANBgkq... | да, p=MIIBIjANBgkq... |

### 1.5 Подателят

|  | Писмо A | Писмо B |
|---|---|---|
| SPF записът на домейна от плика | bounce.linkedin.com: `v=spf1 redirect=_spf.linkedin.com`, който завършва с `~all` | secretary.net: `v=spf1 redirect=_spf.mail.com`, който завършва с `~all` |
| DMARC записът на домейна в From: | `v=DMARC1; p=reject; rua=...` | `v=DMARC1; p=quarantine; rua=mailto:dmarcreport@mail.com` |
| Дата на регистрация (whois) | 02.11.2002 | 19.11.1996 |
| Прилича ли на позната марка? | Това е самата LinkedIn | Представя се за Европейската инвестиционна банка, но нейният домейн е eib.org, а не secretary.net |

Домейнът secretary.net е стар, но не е на банката. Пощата му е на mail.com (MX mx00.mail.com), където всеки може да си направи адрес. Затова възрастта на домейна тук не помага.

### 1.6 Присъдата

Писмо A: истинско е, защото SPF, DKIM и DMARC минават за linkedin.com, а това е домейнът в From: и истинският домейн на LinkedIn.

Писмо B: не е от Европейската инвестиционна банка, защото домейнът е secretary.net, а не eib.org, и трите проверки минават за secretary.net, не за банката.

## Част 2. Може ли някой да прати писмо от името на micar21.com?

### 2.1 Записите

| # | Какво | Резултат | Оценка |
|---|---|---|---|
| 1 | MX | `20 mail.micar21.com` | Един собствен сървър, няма резервен |
| 2 | SPF | `v=spf1 a ip4:45.136.17.50 ~all` | Има го, но `~all` е по-мекият вариант |
| 3 | DMARC | `v=DMARC1; p=quarantine; rua=mailto:info@micar21.com; ruf=mailto:info@micar21.com; fo=1` | Добре, има и отчети; най-строгото е p=reject |
| 4 | DNSSEC | няма DS запис (връща се само SOA) | Домейнът не е подписан |
| 5 | MTA-STS | няма `_mta-sts` запис | Липсва; без записа файлът с политиката не се използва |
| 6 | DANE | няма TLSA (internet.nl) | Липсва, а и не може без DNSSEC |
| 7 | internet.nl | 64% | Минават DMARC, DKIM, SPF и RPKI; не минават IPv6, DNSSEC и сигурната връзка (STARTTLS и DANE) |

### 2.2 Присъдата

Подправено писмо с From: от micar21.com: стига до Спам, защото политиката в DMARC е p=quarantine.

Какво остава дори при най-добрата политика: домейн-двойник (например micar2l.com с буква l вместо 1), подправено име с чужд адрес и пробита истинска кутия.

### 2.3 Препоръката към управителя

Ако днес някой прати писмо, което изглежда, че идва от вашата фирма, то най-често ще отиде в папка Спам. Там обаче партньор може да го намери, да му повярва и да плати на измамник или да изпрати поверителни данни. Препоръчвам първо да прегледате един месец отчетите кой праща поща от ваше име, а след това да включите по-строгата настройка, при която фалшивите писма изобщо не се доставят. Препоръчвам и да поискате от доставчика на домейна да го подпише цифрово, за да не може някой да подмени адреса на пощенския ви сървър. Това са няколко часа работа за администратора, без нов софтуер.

## Задача по желание: двойниците на домейна

Не е правена.
