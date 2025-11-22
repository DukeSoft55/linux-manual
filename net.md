Показать только сами IP-адреса без подробностей
ip -br addr show

Сменить IP адрес у машины
nmcli connection modify eth1 ipv4.method manual ipv4.addresses 192.168.101.100/24 ipv4.gateway 192.168.101.1


http://xgu.ru/wiki/%D0%9C%D0%B0%D1%80%D1%88%D1%80%D1%83%D1%82%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F_%D0%B2_Linux

Использование route

 Добавление маршрута через шлюз: route add -net 192.168.0.0/16 gw 10.0.0.1
 Добавление маршрута через интерфейс: route add -net 192.168.0.0/16 dev eth1
 Маршрут до отдельного хоста: route add -host 192.168.0.1 gw 172.16.0.1
 Удаление маршрута: route del ...

[править] Использование ip

Синтаксис ip по структуре напоминает синтаксис Cisco IOS. Любые опции могут быть сокращены до потери двусмысленности, например «ip ro ad» вместо «ip route add».

 Добавление маршрута через шлюз: ip route add 172.16.10.0/24 via 192.168.1.1
 Добавление маршрута через интерфейс: ip route add 172.16.10.0/24 dev eth0
 Маршрут с метрикой: ip route add 172.16.10.0/24 dev eth0 metric 100

Командой вида ip route add blackhole 10.56.50.0/27 можно добавить «зануленный» маршрут (аналог «ip route ... null0» в Cisco). Пакеты в сеть с таким маршрутом будут удалены с причиной «No route to host». Может быть полезно для подавление DoS-атаки с хоста или иных подобных случаев. 

Policy routing

 ip route add default via 10.0.1.2
 ip rule add from 192.168.1.1 lookup 3
 ip route add default via 10.0.3.4 table 3

Для хоста 192.168.1.1 используется особенная таблица маршрутизации (table 3), не такая как для всех остальных хостов. В ней указан единственный маршрут — маршрут по умолчанию.

Все будут ходить через шлюз 10.0.1.2, а 192.168.1.1 — через 10.0.3.4. 


https://www.cyberciti.biz/faq/ip-route-add-network-command-for-linux-explained/

ip route добавить примеры сетевых команд

Синтаксис довольно прост:
ip route add {NETWORK/MASK} via {GATEWAYIP}
ip route add {NETWORK/MASK} dev {DEVICE}
ip route add default {NETWORK/MASK} dev {DEVICE}
ip route add default {NETWORK/MASK} via {GATEWAYIP}

Как добавить постоянный статический маршрут с помощью команды ip в Linux

Отредактируйте файл конфигурации, например / etc / sysconfig / network-scripts / route-eth0, в CentOS / RHEL / Fedora Linux для интерфейса eth0 с помощью текстового редактора, такого как команда nano или команда vim:
# vim /etc/sysconfig/network-scripts/route-eth0

Добавьте следующий текст:
172.10.1.0/24 via 10.0.0.100 dev eth0

как настроить статический IP-адрес в CentOS 7 или RHEL (Red Hat Enterprise Linux) 7
nmtui


https://www.dmosk.ru/miniinstruktions.php?mini=route-centos

Также можно посмотреть, через какой шлюз пойдет маршрут до конкретного IP-адреса:

ip route get 192.168.15.77


https://losst.ru/nastrojka-seti-v-linux


https://losst.ru/kak-zadat-ip-adres-v-linux
Посмотреть текущий адрес шлюза можно командой:

ip route show match 0/0

https://losst.ru/upravlenie-networkmanager-iz-konsoli


https://www.golinuxcloud.com/nmcli-command-examples-cheatsheet-centos-rhel/

27 примеров команды nmcli (шпаргалка), сравните настройки nmcli с файлом if-cfg 

Изменить имя хоста
nmcli general hostname  centos2


7. Создайте новое соединение Ethernet и назначьте статический IP-адрес.

В этом примере nmcliстатически настраивает интерфейс eth2, используя IPv4-адрес и сетевой префикс 10.10.10.4/24и шлюз по умолчанию 10.10.10.1, но по-прежнему автоматически подключается к
запускается и сохраняет свою конфигурацию в /etc/sysconfig/network-scripts/ifcfg-eth2файл.

# nmcli con add con-name eth2 type ethernet ifname eth2 ipv4.method manual ipv4.address 10.10.10.4/24 ipv4.gateway 10.10.10.1
Connection 'eth2' (460b16aa-e755-403e-b0ec-5e1560dcc441) successfully added.

 
8. Создайте новое соединение Ethernet и назначьте IP-адрес DHCP.

Следующая команда добавит новое соединение для интерфейса eth2, который будет получать сетевую информацию IPv4 с помощью DHCP и будет автоматически подключаться при запуске. Конфигурация будет
сохранено в /etc/sysconfig/network-scripts/ifcfg-eth2поскольку con-nameэто eth2

# nmcli con add con-name eth2 type ethernet ifname eth2 ipv4.method auto
Connection 'eth2' (d75cb87f-cd15-40a2-9c33-138e69a06a1f) successfully added.


12. Перезагрузить соединение с помощью nmcli (перезапустить)

Перезагрузите все файлы подключения с диска. NetworkManager по умолчанию не отслеживает изменения файлов подключения. Таким образом, вам необходимо использовать эту команду, чтобы указать NetworkManager перечитать профили подключения с диска при внесении в них изменений. 
# nmcli con mod eth2 ipv4.method auto

https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/networking_guide/sec-configuring_static_routes_using_nmcli

Пример 4.1. Настройка статических маршрутов с помощью nmcli
Чтобы настроить статический маршрут для существующего соединения Ethernet с помощью командной строки:

~]# nmcli connection modify enp1s0 +ipv4.routes "192.168.122.0/24 10.10.10.1"

Это направит трафик на 192.168.122.0/24 подсети к шлюзу в 10.10.10.1

Пример 4.2. Настройка статических маршрутов с помощью редактора nmcli
Чтобы настроить статический маршрут для соединения Ethernet с помощью интерактивного редактора: 

~]$ nmcli con edit ens3
===| nmcli interactive connection editor |===

Editing existing '802-3-ethernet' connection: 'ens3'

Type 'help' or '?' for available commands.
Type 'describe [<setting>.<prop>]' for detailed property description.

You may edit the following settings: connection, 802-3-ethernet (ethernet), 802-1x, dcb, ipv4, ipv6, tc, proxy
nmcli> set ipv4.routes 192.168.122.0/24 10.10.10.1
nmcli> save persistent
Connection 'ens3' (23f8b65a-8f3d-41a0-a525-e3bc93be83b8) successfully updated.
nmcli> quit


https://itisgood.ru/2018/12/04/kak-dobavit-setevoj-shljuz-ili-staticheskij-marshrut-na-centos-rhel-6-7/

2. Чтобы добавить маршрут с помощью nmcli, измените свойство ipv4.routes соединения.

Например, чтобы добавить маршрут к сети 10.20.30.0/24 через 192.168.100.10 для соединения с именем «external»:

# nmcli connection modify external ipv4.routes "10.20.30.0/24 192.168.100.10"

3. Чтобы добавить дополнительные маршруты, используйте модификатор + (плюс) в свойстве ipv4.routes подключения:

# nmcli connection modify external +ipv4.routes "10.0.1.0/24 192.168.100.20"

 4. Несколько маршрутов могут быть добавлены сразу, разделенные запятой:

# nmcli connection modify external ipv4.routes "10.20.30.0/24 192.168.100.10, 10.0.1.0/24 192.168.100.20"


Удаление маршрутов с помощью nmcli

1. Чтобы удалить маршрут, используйте модификатор – (минус) в свойстве ipv4.routes подключения, указав маршрут, который нужно удалить:

# nmcli connection modify external -ipv4.routes "10.0.1.0/24 192.168.100.20"

 2. Чтобы удалить все маршруты, установите значение свойства ipv4.routes в значение “” (пусто):

# nmcli connection modify external ipv4.routes ""

3. После любых изменений, приведенных выше, подключите соединение, чтобы внести изменения.

Например, после изменения свойств соединения с именем «external»:

# nmcli connection up external

CentOS / RHEL 6,7 без NetworkManager

1. Чтобы добавить статические маршруты, создайте или измените файл route- [interface] в каталоге /etc/sysconfig/network-scripts/, где [interface] – это имя интерфейса, к которому относятся маршруты.

Каждый маршрут должен отображаться в одной строке и принимать базовую форму [network/prefixс] через [gateway], где [network/prefix – это адрес удаленной сети с префиксом, а [gateway] – это IP-адрес следующего перехода.

Например, чтобы добавить маршрут в сеть 10.20.30.0/24 через 192.168.100.10 и маршрут к сети 10.0.1.0/24 через 192.168.10.20, чтобы оба были активны, когда eth0 поднялся:

# cat /etc/sysconfig/network-scripts/route-eth0
10.20.30.0/24 via 192.168.100.10
10.0.1.0/24 via 192.168.10.20

2. Интерфейс должен быть поднят снова, чтобы изменения вступили в силу:

# ifup eth0

3. Все версии RHEL, не использующие NetworkManager, также распознают старый синтаксис файлов route- [interface]:

ADDRESS[N]=X.X.X.X
NETMASK[N]=Y.Y.Y.Y
GATEWAY[N]=Z.Z.Z.Z

Например:

ADDRESS0=10.10.10.0
NETMASK0=255.255.255.0
GATEWAY0=192.168.1.2
ADDRESS1=20.20.20.0
NETMASK1=255.255.255.0
GATEWAY1=192.168.1.2

Этот формат имеет три поля: GATEWAY, NETMASK и ADDRESS.

В каждом поле должен быть добавлен номер, указывающий, к какому маршруту он относится.

В приведенном выше примере Z.Z.Z.Z является IP-адресом шлюза.

Последующие записи должны быть последовательно пронумерованы (например, ADDRESS1 =, NETMASK1 =, GATEWAY1 =).

Обратите внимание, что несколько записей должны быть последовательно пронумерованы и не должны пропускать значение (за ним следует 1, а не число больше 1).



https://serveradmin.ru/nastroyka-seti-v-centos/#Ispolzovanie_setevyh_utilit_traceroute_dig_v_CentOS
Использование сетевых утилит traceroute, dig в CentOS

Для диагностики сетевых подключений в CentOS полезно использовать специальные утилиты. Но если вы использовали установку minimal, то их скорее всего в системе не будет. К примеру, популярная утилита traceroute при попытке ее запуска выдаст сообщение:

# traceroute ya.ru
bash: traceroute: command not found

Ее нужно установить отдельно из репозитория:

# yum install traceroute

То же самое с популярной программой dig для работы с dns серверами и записями:

# dig ya.ru
bash: dig: command not found

Чтобы эта сетевая утилита заработала, необходимо установить пакет bind-utils:

# yum install bind-utils


https://www.hungred.com/how-to/changing-ssh-port-fail-login-centos-route-host/

Changing SSH Port Fail To Login In Centos – No route to host

iptables -F

это очистит правила iptables и очистит его от правил по умолчанию centos. Теперь попробуйте подключиться к вашей машине по ssh и посмотреть, работает ли он? 


https://losst.ru/nastrojka-firewall-centos-7

Настройка Firewall CentOS 7

Необходимо на второй машине проверить работает ли служба firewall
 firewall-cmd --state
 
Если работает то можно отключить службу
systemctl stop firewalld
systemctl enable firewalld

любо включить в Firewall зону trusted (все разрешено)

[root@centos2 ~]# firewall-cmd --set-default-zone=trusted 
success
[root@centos2 ~]# firewall-cmd --reload 
success



================================
Создать 3 виртуальные машины с пользователем root без графического интерфейса:
centos1
		192.168.101.130/24 gw 192.168.101.1
			route 192.168.103.0/24 via 192.168.101.100
centos2
		192.168.101.100/24
		192.168.102.130/24 gw 192.168.102.1
		192.168.103.100/24
centos3
		192.168.103.130/24 gw 192.168.103.1
			route 192.168.101.0/24 via 192.168.103.100

назначим каждой машине например такие адреса: 192.168.101.130, 192.168.102.130, 192.168.103.130 и соответствующие маршруты и шлюзы (см выше) с помощью инструментов ip, nmcli, nmtui.
Дополнительно чтобы проходили пинги с centos1 на  centos 3 и  наоборот через машину centos3 необходимо на машине centos2 отключить firewall или разрешить необходимый доступ.

Необходимо на второй машине проверить работает ли служба firewall
	firewall-cmd --state

Если работает то можно отключить службу

	systemctl stop firewalld
	systemctl enable firewalld

любо включить в Firewall зону trusted (все разрешено)

	[root@centos2 ~]# firewall-cmd --set-default-zone=trusted 
	success
	[root@centos2 ~]# firewall-cmd --reload 
	success
