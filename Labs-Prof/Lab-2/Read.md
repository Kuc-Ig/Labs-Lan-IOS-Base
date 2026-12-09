# Домашнее задание: PBR, IP SLA и маршрут по умолчанию

## Цель

Настроить политику маршрутизации (PBR) в офисе Чокурдах, распределить трафик между двумя линками к провайдеру, настроить отслеживание линков через IP SLA (только IPv4) и задать маршрут по умолчанию для офиса Лабытнанги.

Работа выполняется поверх базовой настройки из [Lab-1](../Lab-1/Read.md): адресация согласно плану, OSPF process 1, area 0 на всех маршрутизаторах и L3-коммутаторах.

![Топология](./1.png)

## Исходные данные

| Офис | Устройства | Клиентские сети |
|---|---|---|
| Чокурдах | R28, SW29 | 192.168.4.0/24 (VPC30), 192.168.5.0/24 (VPC31) |
| Лабытнанги | R27 | — |
| Провайдер «Триада» (AS 520) | R23, R24, R25, R26 | — |

Шлюзы клиентских сетей находятся на SW29 (`192.168.4.1` и `192.168.5.1`). Трафик из офиса попадает на R28 через линк `R28 e0/2 — SW29 e0/2` (`10.0.34.0/29`), поэтому политика вешается на `e0/2` R28.

## Изменения в адресном плане

Чокурдах подключён к провайдеру одним линком (R28 — R26). Для задания добавляется второй линк к R25.

| № | Линия | Адрес первого узла | Адрес второго узла |
|---:|---|---|---|
| 24 | R26 e0/1 — R28 e0/0 (линк 1, уже настроен) | 10.0.23.1/29 | 10.0.23.2/29 |
| 37 | R25 e0/1 — R28 e0/1 (линк 2, **новый**) | 10.0.36.1/29 | 10.0.36.2/29 |

## План работ

1. Поднять второй линк Чокурдах — Триада (R25 e0/1 — R28 e0/1) и убедиться, что он анонсируется в OSPF.
2. На R28 настроить IP SLA и track для обоих линков.
3. На R28 создать ACL для двух офисных сетей и route-map с PBR.
4. Применить route-map на интерфейсе R28 e0/2.
5. На R27 (Лабытнанги) настроить маршрут по умолчанию.
6. Проверить распределение трафика и поведение при отказе линка.

## Логика распределения трафика

| Сеть офиса | Основной линк | Резервный линк |
|---|---|---|
| 192.168.4.0/24 | Линк 1: через R26 (`10.0.23.1`) | Линк 2: через R25 (`10.0.36.1`) |
| 192.168.5.0/24 | Линк 2: через R25 (`10.0.36.1`) | Линк 1: через R26 (`10.0.23.1`) |

Доступность next-hop проверяется через IP SLA (icmp-echo каждые 5 секунд). Если track переходит в Down, `set ip next-hop verify-availability` пропускает недоступный next-hop и берёт следующий по порядку. Если недоступны оба, трафик идёт по обычной таблице маршрутизации (OSPF).

## Конфигурация

### R25 (новый линк к Чокурдаху)

```
configure terminal
interface e0/1
 description to-R28-e0/1
 ip address 10.0.36.1 255.255.255.248
 no shutdown
end
write memory
```

### R28 (Чокурдах)

```
configure terminal

! --- Второй линк к провайдеру ---
interface e0/1
 description to-R25-e0/1
 ip address 10.0.36.2 255.255.255.248
 no shutdown
 exit

! --- IP SLA: проверка доступности обоих next-hop ---
ip sla 1
 icmp-echo 10.0.23.1 source-interface Ethernet0/0
 frequency 5
ip sla schedule 1 life forever start-time now

ip sla 2
 icmp-echo 10.0.36.1 source-interface Ethernet0/1
 frequency 5
ip sla schedule 2 life forever start-time now

track 1 ip sla 1 reachability
track 2 ip sla 2 reachability

! --- ACL для клиентских сетей офиса ---
ip access-list standard CHO-NET-4
 permit 192.168.4.0 0.0.0.255
ip access-list standard CHO-NET-5
 permit 192.168.5.0 0.0.0.255

! --- Route-map: PBR с резервированием ---
route-map PBR-CHOKURDAH permit 10
 match ip address CHO-NET-4
 set ip next-hop verify-availability 10.0.23.1 10 track 1
 set ip next-hop verify-availability 10.0.36.1 20 track 2

route-map PBR-CHOKURDAH permit 20
 match ip address CHO-NET-5
 set ip next-hop verify-availability 10.0.36.1 10 track 2
 set ip next-hop verify-availability 10.0.23.1 20 track 1

! --- Применение на интерфейсе в сторону SW29 ---
interface e0/2
 ip policy route-map PBR-CHOKURDAH
end
write memory
```

### R27 (Лабытнанги): маршрут по умолчанию

```
configure terminal
ip route 0.0.0.0 0.0.0.0 10.0.22.1
end
write memory
```

Next-hop `10.0.22.1` — это R25 e0/3, единственный линк Лабытнанги к провайдеру.

## Проверка

### 1. Состояние IP SLA и track на R28

```
show ip sla statistics
show track
show route-map PBR-CHOKURDAH
show ip policy
```

Ожидается: обе SLA-операции в состоянии `OK`, оба track в состоянии `Up`, политика `PBR-CHOKURDAH` применена на `Ethernet0/2`.

![show track и show ip sla](./pbr-1.png)
![show track и show ip sla](./pbr-2.png)
![show track и show ip sla](./pbr-3.png)

### 2. Распределение трафика в штатном режиме

На клиентах (цель — PC1 в Москве, `192.168.0.10`):

```
VPC30> trace 192.168.0.10
VPC31> trace 192.168.0.10
```

![trace с VPC30 и VPC31](./pbr-4.png)

Мда...я был уверен что все правильно))) я ожидал VPC30 после R28 следующий хоп — `10.0.23.1` (R26) а  для VPC31 — `10.0.36.1` (R25).

Так, суда по предыдущим скриншотам по всей видимости на R25 интерфейс e0/1 поднялся (up/up), адрес 10.0.36.1/29 назначен.
на R28, route-map и policy обе последовательности на месте, ip policy применён на Ethernet0/2.
Track 1 (линк через R26) в апе.
Track 2 (линк через R25) в дауне  IP SLA 2 даёт Timeout, 30 неудач, 0 успехов =>  10.0.36.1 с R28 недоступен.
Счётчики PBR показывают 0 пакето, трафик клиентов вообще не доходит до R28.

Так...я еще раз посмсотрел на схему и понял что не правильно настроил, на R25 подключён по другому чем я думал. Давно конечно не возвращался к работе, забыл схему уже.

Поэтому надо немнгого все пределать, поправлю порты на роутере R25, адресную таблицу и конфиг.

На роутере R25 надо сначала назначить адрес из подсети и освободить e0/1:


```
configure terminal
interface e0/1
 no ip address
exit
interface e0/3
 description to-R28-e0/1
 ip address 10.0.36.1 255.255.255.248
 no shutdown
exit
interface e0/1
 description to-R27-e0/0
 ip address 10.0.22.1 255.255.255.248
 no shutdown
end
wr mem
```

Так...посмотрю еще раз что есть по узлам:
```
VPCS> trace 192.168.0.10
trace to 192.168.0.10, 8 hops max, press Ctrl+C to stop
host (192.168.0.10) not reachable

VPCS> show route map
Invalid arguments

VPCS> ping 192.168.4.1

192.168.4.1 icmp_seq=1 timeout
192.168.4.1 icmp_seq=2 timeout
192.168.4.1 icmp_seq=3 timeout
192.168.4.1 icmp_seq=4 timeout
192.168.4.1 icmp_seq=5 timeout

VPCS> 
R28#ping 10.0.36.1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.0.36.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/1 ms
R28#sh
R28#show tra
R28#show track
Track 1
  IP SLA 1 reachability
  Reachability is Up
    1 change, last change 10:53:55
  Latest operation return code: OK
  Latest RTT (millisecs) 1
  Tracked by:
    Route Map 0
Track 2
  IP SLA 2 reachability
  Reachability is Up
    2 changes, last change 00:14:13
  Latest operation return code: OK
  Latest RTT (millisecs) 1
  Tracked by:
    Route Map 0
R28#
R27#
R27#ping 10.0.22.1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.0.22.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/1 ms
R27#sh
R27#show ip ro
R27#show ip route 0.0.0.0
Routing entry for 0.0.0.0/0, supernet
  Known via "static", distance 1, metric 0, candidate default path
  Routing Descriptor Blocks:
  * 10.0.22.1
      Route metric is 0, traffic share count is 1
R27#
R28#show ip ospf neighbor 

Neighbor ID     Pri   State           Dead Time   Address         Interface
10.0.22.1         1   FULL/BDR        00:00:32    10.0.36.1       Ethernet0/1
192.168.5.1       1   FULL/DR         00:00:38    10.0.34.2       Ethernet0/2
10.0.25.1         1   FULL/BDR        00:00:34    10.0.23.1       Ethernet0/0
R28#
SW29#show ip ospf neighbor 

Neighbor ID     Pri   State           Dead Time   Address         Interface
10.0.34.1         1   FULL/BDR        00:00:33    10.0.34.1       Ethernet0/2
SW29#
```

Оба track на R28 теперь в состоянии Up, пинг до 10.0.36.1 проходит.
OSPF-соседи R28 (R25 по e0/1, R26 по e0/0 и SW29 по e0/2) все в FULL.
Пинг с R27 до 10.0.22.1 идёт, маршрут по умолчанию (0.0.0.0/0 via 10.0.22.1) на месте.

VPC не пингует шлюз. VPC не может достучаться до 192.168.4.1, то есть сбой происходит на участке VPC — SW29, до R28 и PBR трафик не доходит.

Надо бы посмотреть что на АРМ

```
VPCS> show ip

NAME        : VPCS[1]
IP/MASK     : 0.0.0.0/0
GATEWAY     : 0.0.0.0
DNS         : 
MAC         : 00:50:79:66:68:1e
LPORT       : 20000
RHOST:PORT  : 127.0.0.1:30000
MTU         : 1500
```
Мдааа))))) давно к лабе не возвращался)))

Далее назначаю ip и проверяю

```
VPCS> show ip                       

NAME        : VPCS[1]
IP/MASK     : 192.168.4.10/24
GATEWAY     : 192.168.4.1
DNS         : 
MAC         : 00:50:79:66:68:1e
LPORT       : 20000
RHOST:PORT  : 127.0.0.1:30000
MTU         : 1500

VPCS> ping 192.168.4.1              

84 bytes from 192.168.4.1 icmp_seq=1 ttl=255 time=0.252 ms
84 bytes from 192.168.4.1 icmp_seq=2 ttl=255 time=0.245 ms
84 bytes from 192.168.4.1 icmp_seq=3 ttl=255 time=0.392 ms
84 bytes from 192.168.4.1 icmp_seq=4 ttl=255 time=0.344 ms
84 bytes from 192.168.4.1 icmp_seq=5 ttl=255 time=0.236 ms

VPCS> trace 192.168.0.10
trace to 192.168.0.10, 8 hops max, press Ctrl+C to stop
 1   192.168.4.1   0.247 ms  0.034 ms  0.062 ms
 2   10.0.34.1   0.337 ms  0.138 ms  0.080 ms
 3   10.0.23.1   0.422 ms  0.297 ms  0.200 ms
 4   10.0.21.1   0.302 ms  0.338 ms  0.257 ms
 5   10.0.18.1   0.676 ms  0.449 ms  0.357 ms
 6   10.0.17.1   0.745 ms  0.610 ms  0.405 ms
 7   10.0.0.1   0.529 ms  0.697 ms  0.485 ms
 8   10.0.3.2   0.585 ms  0.747 ms  0.551 ms

VPCS> 
```
Тоже самое делаю на VPCS 31

```
VPCS> ip 192.168.5.10/24  192.168.5.1
Checking for duplicate address...
VPCS : 192.168.5.10 255.255.255.0 gateway 192.168.5.1

VPCS> trace 192.168.0.10
trace to 192.168.0.10, 8 hops max, press Ctrl+C to stop
 1   192.168.5.1   0.112 ms  0.118 ms  0.103 ms
 2   10.0.34.1   0.363 ms  0.226 ms  0.174 ms
 3   10.0.36.1   0.321 ms  0.331 ms  0.223 ms
 4   10.0.18.1   0.597 ms  0.570 ms  0.283 ms
 5   10.0.17.1   0.506 ms  0.579 ms  0.559 ms
 6   10.0.0.1   0.549 ms  0.444 ms  0.581 ms
 7   10.0.3.2   0.764 ms  0.538 ms  0.517 ms
 8   10.0.7.2   1.003 ms  0.547 ms  0.374 ms

VPCS> ping 192.168.5.1

84 bytes from 192.168.5.1 icmp_seq=1 ttl=255 time=0.379 ms
84 bytes from 192.168.5.1 icmp_seq=2 ttl=255 time=0.529 ms
84 bytes from 192.168.5.1 icmp_seq=3 ttl=255 time=0.306 ms
^C
VPCS> 
```

## Проверка

### 1. Состояние IP SLA и track на R28

```
R28#show ip sla statistics
IPSLAs Latest Operation Statistics

IPSLA operation id: 1
Latest RTT: 1 milliseconds
Latest operation start time: 09:32:52 UTC Wed Dec 9 2026
Latest operation return code: OK
Number of successes: 155
Number of failures: 0
Operation time to live: Forever



IPSLA operation id: 2
Latest RTT: 1 milliseconds
Latest operation start time: 09:32:52 UTC Wed Dec 9 2026
Latest operation return code: OK
Number of successes: 150
Number of failures: 0
Operation time to live: Forever


R28#show track
Track 1
  IP SLA 1 reachability
  Reachability is Up
    1 change, last change 11:12:28
  Latest operation return code: OK
  Latest RTT (millisecs) 1
  Tracked by:
    Route Map 0
Track 2
  IP SLA 2 reachability
  Reachability is Up
    2 changes, last change 00:32:46
  Latest operation return code: OK
  Latest RTT (millisecs) 1
  Tracked by:
    Route Map 0
R28#show route-map PBR-CHOKURDAH
route-map PBR-CHOKURDAH, permit, sequence 10
  Match clauses:
    ip address (access-lists): CHO-NET-4 
  Set clauses:
    ip next-hop verify-availability 10.0.23.1 10 track 1  [up]
    ip next-hop verify-availability 10.0.36.1 20 track 2  [up]
  Policy routing matches: 21 packets, 2226 bytes
route-map PBR-CHOKURDAH, permit, sequence 20
  Match clauses:
    ip address (access-lists): CHO-NET-5 
  Set clauses:
    ip next-hop verify-availability 10.0.36.1 10 track 2  [up]
    ip next-hop verify-availability 10.0.23.1 20 track 1  [up]
  Policy routing matches: 21 packets, 2226 bytes
R28#show ip policy
Interface      Route map
Ethernet0/2    PBR-CHOKURDAH
R28#
```
обе SLA-операции в состоянии `OK`, оба track в состоянии `Up`, политика `PBR-CHOKURDAH` применена на `Ethernet0/2`

### 2. Распределение трафика в штатном режиме

На клиентах (цель — PC1 в Москве, `192.168.0.10`):

VPSC31
```
VPCS> trace 192.168.0.10
trace to 192.168.0.10, 8 hops max, press Ctrl+C to stop
 1   192.168.5.1   0.183 ms  0.087 ms  0.137 ms
 2   10.0.34.1   0.315 ms  0.278 ms  0.245 ms
 3   10.0.36.1   0.498 ms  0.279 ms  0.330 ms
 4   10.0.18.1   0.521 ms  0.363 ms  0.346 ms
 5   10.0.17.1   0.503 ms  0.424 ms  0.406 ms
 6   10.0.0.1   0.759 ms  0.505 ms  0.464 ms
 7   10.0.3.2   0.827 ms  0.821 ms  0.752 ms
 8   10.0.7.2   1.436 ms  0.888 ms  0.491 ms

VPCS> 
```
VPSC30
```
VPCS> trace 192.168.0.10
trace to 192.168.0.10, 8 hops max, press Ctrl+C to stop
 1   192.168.4.1   0.138 ms  0.075 ms  0.106 ms
 2   10.0.34.1   0.366 ms  0.117 ms  0.199 ms
 3   10.0.23.1   0.457 ms  0.235 ms  0.218 ms
 4   10.0.21.1   0.294 ms  0.269 ms  0.234 ms
 5   10.0.18.1   0.269 ms  0.388 ms  0.254 ms
 6   10.0.17.1   0.588 ms  0.454 ms  0.252 ms
 7   10.0.0.1   0.709 ms  0.334 ms  0.337 ms
 8   10.0.3.2   0.558 ms  0.824 ms  0.517 ms

VPCS> 
```
Видно что для VPC30 после R28 следующий хоп — `10.0.23.1` (R26), для VPC31 — `10.0.36.1` (R25)

Далее проверка отказа

### 3. Отказ линка 1

На R28:

```
R28#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
R28(config)#interface e0/0
R28(config-if)# shutdown
R28(config-if)#end

R28#show track
Track 1
  IP SLA 1 reachability
  Reachability is Down
    2 changes, last change 00:01:23
  Latest operation return code: Timeout
  Tracked by:
    Route Map 0
Track 2
  IP SLA 2 reachability
  Reachability is Up
    2 changes, last change 00:41:09
  Latest operation return code: OK
  Latest RTT (millisecs) 1
  Tracked by:
    Route Map 0
```
Смотрю что происходит на клиентах

VPSC30
```
VPCS> trace 192.168.0.10
trace to 192.168.0.10, 8 hops max, press Ctrl+C to stop
 1   192.168.4.1   0.080 ms  0.070 ms  0.088 ms
 2   10.0.34.1   0.296 ms  0.136 ms  0.129 ms
 3   10.0.36.1   0.519 ms  0.284 ms  0.183 ms
 4   10.0.18.1   0.550 ms  0.419 ms  0.330 ms
 5   10.0.17.1   0.532 ms  0.504 ms  0.323 ms
 6   10.0.0.1   0.447 ms  0.592 ms  0.358 ms
 7   10.0.3.2   0.549 ms  0.521 ms  0.586 ms
 8   10.0.9.2   1.066 ms  0.984 ms  0.799 ms

VPCS> 
```
VPCS31
```
VPCS> trace 192.168.0.10
trace to 192.168.0.10, 8 hops max, press Ctrl+C to stop
 1   192.168.5.1   0.167 ms  0.068 ms  0.060 ms
 2   10.0.34.1   0.516 ms  0.254 ms  0.130 ms
 3   10.0.36.1   0.345 ms  0.218 ms  0.228 ms
 4   10.0.18.1   0.441 ms  0.325 ms  0.233 ms
 5   10.0.17.1   0.477 ms  0.473 ms  0.363 ms
 6   10.0.0.1   0.391 ms  0.434 ms  0.404 ms
 7   10.0.3.2   0.535 ms  0.491 ms  0.535 ms
 8   10.0.7.2   0.584 ms  0.527 ms  0.602 ms

VPCS>
```
`track 1` переходит в `Down`, а `trace 192.168.0.10` с VPC30 теперь идёт через `10.0.36.1` (R25). Трафик VPC31 не меняется.
Отлично.

Возвращаю обратно и смотрю что `track 1` снова `Up` и VPC30 вернулся на линк 1.

### 4. Маршрут по умолчанию на R27

```R28#show track
Track 1
  IP SLA 1 reachability
  Reachability is Up
    3 changes, last change 00:01:13
  Latest operation return code: OK
  Latest RTT (millisecs) 1
  Tracked by:
    Route Map 0
Track 2
  IP SLA 2 reachability
  Reachability is Up
    2 changes, last change 00:50:19
  Latest operation return code: OK
  Latest RTT (millisecs) 1
  Tracked by:
    Route Map 0
R28#
```
VPS30

```
VPCS> trace 192.168.0.10
trace to 192.168.0.10, 8 hops max, press Ctrl+C to stop
 1   192.168.4.1   0.086 ms  0.124 ms  0.125 ms
 2   10.0.34.1   0.264 ms  0.183 ms  0.157 ms
 3   10.0.36.1   0.379 ms  0.319 ms  0.202 ms
 4   10.0.21.1   0.400 ms  0.243 ms  0.278 ms
 5   10.0.18.1   0.408 ms  0.381 ms  0.326 ms
 6   10.0.17.1   0.586 ms  0.538 ms  0.451 ms
 7   10.0.0.1   0.593 ms  0.396 ms  0.488 ms
 8   10.0.3.2   0.785 ms  0.542 ms  0.481 ms

VPCS>
```

Маршрут поменялся обратно

