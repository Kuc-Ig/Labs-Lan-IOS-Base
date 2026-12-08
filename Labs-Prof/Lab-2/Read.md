
# Настройка маршрутизации на основе политик (PBR)

## Разобрать правила образования политик маршрутизации, рассмотреть выбор маршрута на основе политики, научиться отслеживать падения каналов.

![](./1.png)


Суть выполнения данной лабораторной - связка трёх механизмов на R28 (Чокурдах):

Далее коротко опишу что у меня получилось после настройки, хотел это написать как небольшой вывод по работе, но решил описание в насчале сделать.

В ходе работы необход имо связать IP SLA + track, провыерку буду осуществлять путем — ICMP на обоих линках (R25 и R26).
PBR (route-map + ACL) на LAN-интерфейсе ( на роутере R28) трафик VPC30 будет уходить преимущественно через R25, VPC31 через R26, с автопереключением на второй линк.
Плавающие маршруты (track + разная AD) будут как резерв для остального трафика.

Для роутера R27 прописал обычный статический ip route 0.0.0.0 0.0.0.0 10.0.7.1 в сторону R25, плюс опциональный трак для наблюдения.


#Первое - настраиваю (два аплинка) + default route
# Чокурдах (два аплинка) + default route Лабытнанги

## Описание настройки
У R28  два провайдерских линка до AS520:
- e0/0 → R25, подсеть 10.0.8.0/29 (R25 = 10.0.8.1, R28 = 10.0.8.2)
- e0/1 → R26, подсеть 10.0.9.0/29 (R26 = 10.0.9.1, R28 = 10.0.9.2)

Такую задачу решать буду связкой связкой:
1. **IP SLA + track** - так буду отслеживать доступность каждого линка (ICMP echo до соседа).
2. **PBR (route-map + ACL)** на LAN-интерфейсе R28 — распределяет исходящий трафик офисных ПК
   между двумя линками часть трафика через R25, часть через R26, с автоматическим переключением
   на второй линк, если один провайдер не доступен провайдер недоступен.
3. **Плавающие маршруты по умолчанию** с track будет служить резервом для остального (нетранзитного/собственного) трафика на R28.
4. **Статический default route** на R27 (Лабытнанги) в сторону R25.

   

---

## Первое. IP SLA — отслеживание обоих линков

```
enable
configure terminal
!
ip sla 1
 icmp-echo 10.0.8.1 source-interface e0/0
 frequency 5
 timeout 1000
ip sla schedule 1 life forever start-time now
!
ip sla 2
 icmp-echo 10.0.9.1 source-interface e0/1
 frequency 5
 timeout 1000
ip sla schedule 2 life forever start-time now
!
track 1 ip sla 1 reachability
 delay down 4 up 8
!
track 2 ip sla 2 reachability
 delay down 4 up 8
!
end
write memory
```
`delay down/up` сглаживает "дребезг" — линк считается упавшим/восстановленным только после нескольких неудачных/удачных проверок подряд.

Проверка:
```
show ip sla configuration
show ip sla statistics
show track 1
show track 2
```

---

## Шаг 2. ACL — классификация трафика офиса для распределения

В сегменте Чокурдаха два хоста: VPC30 (192.168.3.10) и VPC31 (192.168.3.11).
Распределяем: VPC30 предпочитает линк на R25, VPC31 — линк на R26 (каждый со своим бэкапом).

```
configure terminal
!
ip access-list extended CHK_TO_R25
 permit ip host 192.168.3.10 any
!
ip access-list extended CHK_TO_R26
 permit ip host 192.168.3.11 any
!
end
```
(Если подсеть будет расти — вместо host-ACL используйте деление подсети пополам, например
`192.168.3.0 0.0.0.127` и `192.168.3.128 0.0.0.127`.)

---

## Шаг 3. Route-map (PBR) с проверкой доступности через track

```
configure terminal
!
route-map CHOKURDAH_PBR permit 10
 match ip address CHK_TO_R25
 set ip next-hop verify-availability 10.0.8.1 10 track 1
 set ip next-hop verify-availability 10.0.9.1 20 track 2
!
route-map CHOKURDAH_PBR permit 20
 match ip address CHK_TO_R26
 set ip next-hop verify-availability 10.0.9.1 10 track 2
 set ip next-hop verify-availability 10.0.8.1 20 track 1
!
end
```
Логика: для VPC30 первым проверяется track 1 (линк к R25) — если он "up", пакет уходит через R25;
если track 1 "down" — используется второй set (через R26, track 2). Для VPC31 — зеркально.

---

## Шаг 4. Применение PBR на LAN-интерфейсе R28

```
configure terminal
interface e0/2
 ip policy route-map CHOKURDAH_PBR
 no shutdown
end
write memory
```

---

## Шаг 5. Резервные default-маршруты (для трафика, не подпадающего под PBR, и трафика самого R28)

Плавающие статические маршруты: основной через R25 (AD по умолчанию = 1), резервный через R26
(увеличенная AD = 5), оба привязаны к track — если R25 недоступен, его маршрут убирается из
таблицы маршрутизации и автоматически начинает работать маршрут через R26.

```
configure terminal
ip route 0.0.0.0 0.0.0.0 10.0.8.1 track 1
ip route 0.0.0.0 0.0.0.0 10.0.9.1 5 track 2
end
write memory
```

---

## Шаг 6. Обратная маршрутизация на R25 / R26 (чтобы обе стороны знали дорогу к 192.168.3.0/24)

Т.к. пока нет динамического протокола маршрутизации, добавьте статические маршруты на обоих
маршрутизаторах Триады, ведущих к сети Чокурдаха (через оба линка — для симметрии с PBR):

```
! R25
configure terminal
ip route 192.168.3.0 255.255.255.0 10.0.8.2
end
write memory
```

```
! R26
configure terminal
ip route 192.168.3.0 255.255.255.0 10.0.9.2
end
write memory
```

---

## Шаг 7. Default route для Лабытнанги (R27)

У R27 единственный аплинк — на R25 (10.0.7.0/29, R25 = .1, R27 = .2). Простой статический default:

```
! R27
configure terminal
ip route 0.0.0.0 0.0.0.0 10.0.7.1
end
write memory
```

Если нужно отслеживать и этот единственный линк (по аналогии, хотя резервного пути у R27 нет
и переключаться не на что — track тут даёт только видимость состояния, не failover):

```
ip sla 3
 icmp-echo 10.0.7.1 source-interface e0/0
 frequency 5
ip sla schedule 3 life forever start-time now
!
track 3 ip sla 3 reachability
!
ip route 0.0.0.0 0.0.0.0 10.0.7.1 track 3
```

---

## Проверка результата

```
show ip route
show route-map CHOKURDAH_PBR
show ip policy
show track
show ip sla statistics
! с самих ПК (VPCS):
ping 8.8.8.8            ! или любой адрес за Триадой
trace 10.0.9.1           ! убедиться, каким линком реально ушёл пакет
```

Имитация отказа линка (для проверки failover) — на R25 временно:
```
interface e0/0
 shutdown
```
После этого трафик VPC30 должен переключиться на линк через R26 (track 1 перейдёт в down,
route-map начнёт использовать второй `set ip next-hop`).

