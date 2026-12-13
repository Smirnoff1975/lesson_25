ДЗ. Основы сбора и хранения логов

# Домашнее задание
Настраиваем центральный сервер для сбора логов

# Исполнитель
Павел Смирнов

# Цель
научится проектировать централизованный сбор логов;
рассмотреть особенности разных платформ для сбора логов.

Описание/Пошаговая инструкция выполнения домашнего задания:
🎯 Что нужно сделать?

Поднимаем две машины — web и log.
На web поднимаем nginx.
Настраиваем центральный лог-сервер на любой системе по выбору:
journald;
rsyslog;
elk.
Настраиваем аудит, который будет отслеживать изменения конфигураций nginx.
Все критичные логи с web должны собираться и локально и удаленно.
Все логи с nginx должны уходить на удаленный сервер (локально только критичные).
Логи аудита должны также уходить на удаленную систему.

# Среда выполнения
  VirtualBox 7.0.10, Vagrant 2.4.9, хост Windows-10, ВМ - Ubuntu 22.04,
  ВМ1 - web - 192.168.57.10, ВМ2 - log - 192.168.57.15,  ВМ3 - log2 - 192.168.57.20

# Протокол выполнения
Разворачиваем три ВМ - web, log, log2. Согласно методички на web установим веб-сервер nginx, log - будет принимать логи nginx, log2 будет принимать все логи web.

```
E:\Vagrant\logs>vagrant ssh web
Welcome to Ubuntu 22.04.2 LTS (GNU/Linux 5.15.0-71-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Mon Dec  7 12:02:46 UTC 2026

  System load:             0.09375
  Usage of /:              3.7% of 38.70GB
  Memory usage:            14%
  Swap usage:              0%
  Processes:               108
  Users logged in:         0
  IPv4 address for enp0s3: 10.0.2.15
  IPv6 address for enp0s3: fd17:625c:f037:2:44:a4ff:fe14:4581
  IPv4 address for enp0s8: 192.168.57.10

***

The list of available updates is more than a week old.
To check for new updates run: sudo apt update
New release '24.04.5 LTS' available.
Run 'do-release-upgrade' to upgrade to it.
```
Проверяем что дата/время на всех машинах одинаково и синхронизируется. Устанавливаем на web nginx, проверяем его работоспособность.
```

vagrant@web:~$ timedatectl
               Local time: Mon 2026-12-07 12:03:20 UTC
           Universal time: Mon 2026-12-07 12:03:20 UTC
                 RTC time: Mon 2026-12-07 12:01:10
                Time zone: Etc/UTC (UTC, +0000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
vagrant@web:~$ date
Mon Dec  7 12:04:17 UTC 2026
vagrant@web:~$ sudo -i
root@web:~# apt update && apt install -y nginx
Get:1 http://security.ubuntu.com/ubuntu jammy-security InRelease [129 kB]
Hit:2 http://archive.ubuntu.com/ubuntu jammy InRelease
Get:3 http://archive.ubuntu.com/ubuntu jammy-updates InRelease [128 kB]
Get:4 http://archive.ubuntu.com/ubuntu jammy-backports InRelease [127 kB]
Get:5 http://archive.ubuntu.com/ubuntu jammy/universe amd64 Packages [14.1 MB]
Get:6 http://security.ubuntu.com/ubuntu jammy-security/main amd64 Packages [3813 kB]
Get:7 http://security.ubuntu.com/ubuntu jammy-security/main Translation-en [528 kB]
Get:8 http://security.ubuntu.com/ubuntu jammy-security/main amd64 c-n-f Metadata [14.7 kB]

**********************

Setting up libnginx-mod-http-image-filter (1.18.0-6ubuntu14.24) ...
Setting up nginx-core (1.18.0-6ubuntu14.24) ...
 * Upgrading binary nginx                                                [ OK ]
Setting up nginx (1.18.0-6ubuntu14.24) ...
Processing triggers for ufw (0.36.1-4build1) ...
Processing triggers for man-db (2.10.2-1) ...
Processing triggers for libc-bin (2.35-0ubuntu3.1) ...
Scanning processes...
Scanning linux images...

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
```
<img width="1041" height="380" alt="image" src="https://github.com/user-attachments/assets/e21ca6f6-88a2-47fd-9a66-1bb2c21c7957" />

```
root@web:~# systemctl status nginx
? nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset:>
     Active: active (running) since Mon 2026-12-07 12:06:26 UTC; 31s ago
       Docs: man:nginx(8)
    Process: 2917 ExecStartPre=/usr/sbin/nginx -t -q -g daemon on; master_proce>
    Process: 2919 ExecStart=/usr/sbin/nginx -g daemon on; master_process on; (c>
   Main PID: 3033 (nginx)
      Tasks: 3 (limit: 1689)
     Memory: 5.4M
        CPU: 26ms
     CGroup: /system.slice/nginx.service
             +-3033 "nginx: master process /usr/sbin/nginx -g daemon on; master>
             +-3035 "nginx: worker process" "" "" "" "" "" "" "" "" "" "" "" "">
             L-3036 "nginx: worker process" "" "" "" "" "" "" "" "" "" "" "" "">

Dec 07 12:06:26 web systemd[1]: Starting A high performance web server and a re>
Dec 07 12:06:26 web systemd[1]: Started A high performance web server and a rev>
root@web:~#
root@web:~# ss -tuln | grep 80
tcp   LISTEN 0      511             0.0.0.0:80        0.0.0.0:*
tcp   LISTEN 0      511                [::]:80           [::]:*
root@web:~# nano /etc/rsyslog.
rsyslog.conf  rsyslog.d/
root@web:~# nano /etc/rsyslog.conf
```
по ошибке включил прием логов по сети на web, откатил
```
root@web:~# root@web:~# systemctl restart rsyslog
root@web:~# ss -tuln
Netid State  Recv-Q  Send-Q      Local Address:Port   Peer Address:Port Process
udp   UNCONN 0       0           127.0.0.53%lo:53          0.0.0.0:*
udp   UNCONN 0       0        10.0.2.15%enp0s3:68          0.0.0.0:*
udp   UNCONN 0       0                 0.0.0.0:514         0.0.0.0:*
udp   UNCONN 0       0                    [::]:514            [::]:*
tcp   LISTEN 0       511               0.0.0.0:80          0.0.0.0:*
tcp   LISTEN 0       4096        127.0.0.53%lo:53          0.0.0.0:*
tcp   LISTEN 0       128               0.0.0.0:22          0.0.0.0:*
tcp   LISTEN 0       25                0.0.0.0:514         0.0.0.0:*
tcp   LISTEN 0       511                  [::]:80             [::]:*
tcp   LISTEN 0       128                  [::]:22             [::]:*
tcp   LISTEN 0       25                   [::]:514            [::]:*
root@web:~# nano /etc/rsyslog.conf
root@web:~# systemctl restart rsyslog
root@web:~# ss -tuln
Netid State  Recv-Q  Send-Q      Local Address:Port   Peer Address:Port Process
udp   UNCONN 0       0           127.0.0.53%lo:53          0.0.0.0:*
udp   UNCONN 0       0        10.0.2.15%enp0s3:68          0.0.0.0:*
tcp   LISTEN 0       511               0.0.0.0:80          0.0.0.0:*
tcp   LISTEN 0       4096        127.0.0.53%lo:53          0.0.0.0:*
tcp   LISTEN 0       128               0.0.0.0:22          0.0.0.0:*
tcp   LISTEN 0       511                  [::]:80             [::]:*
tcp   LISTEN 0       128                  [::]:22             [::]:*
root@web:~#

```
подключаюсь к log, проверяю что rsyslog на месте и вношу настройку в /etc/rsyslog.conf: включение модулей imudp и imtcp, включение прослушки по порту 514,
так же настраиваю шаблон принимаемых сообщений (они будут складываться в /var/log/rsyslog/ согласно имени хоста и программы)
Не забываю его перезапустить службу, проверяю что порт 514 прослушивается

<img width="655" height="1003" alt="image" src="https://github.com/user-attachments/assets/9590699c-7fd5-4a29-8a4a-67c5cc1b8d09" />


```
E:\Vagrant\logs>vagrant ssh log
Welcome to Ubuntu 22.04.2 LTS (GNU/Linux 5.15.0-71-generic x86_64)

****

vagrant@log:~$ timedatectl
               Local time: Mon 2026-12-07 12:03:45 UTC
           Universal time: Mon 2026-12-07 12:03:45 UTC
                 RTC time: Mon 2026-12-07 12:01:49
                Time zone: Etc/UTC (UTC, +0000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
vagrant@log:~$ date
Mon Dec  7 12:04:21 UTC 2026
vagrant@log:~$ sudo -i
root@log:~# apt list rsyslog
Listing... Done
rsyslog/jammy-updates,jammy-security,now 8.2112.0-2ubuntu2.2 amd64 [installed,automatic]
N: There is 1 additional version. Please use the '-a' switch to see it
root@log:~# nano /etc/rsyslog.
rsyslog.conf  rsyslog.d/
root@log:~# nano /etc/rsyslog.conf
root@log:~# root@log:~# ss -tuln
Netid State  Recv-Q  Send-Q      Local Address:Port   Peer Address:Port Process
udp   UNCONN 0       0           127.0.0.53%lo:53          0.0.0.0:*
udp   UNCONN 0       0        10.0.2.15%enp0s3:68          0.0.0.0:*
tcp   LISTEN 0       4096        127.0.0.53%lo:53          0.0.0.0:*
tcp   LISTEN 0       128               0.0.0.0:22          0.0.0.0:*
tcp   LISTEN 0       128                  [::]:22             [::]:*
root@log:~# systemctl restart rsyslog
root@log:~# ss -tuln
Netid State  Recv-Q  Send-Q      Local Address:Port   Peer Address:Port Process
udp   UNCONN 0       0                 0.0.0.0:514         0.0.0.0:*
udp   UNCONN 0       0           127.0.0.53%lo:53          0.0.0.0:*
udp   UNCONN 0       0        10.0.2.15%enp0s3:68          0.0.0.0:*
udp   UNCONN 0       0                    [::]:514            [::]:*
tcp   LISTEN 0       4096        127.0.0.53%lo:53          0.0.0.0:*
tcp   LISTEN 0       128               0.0.0.0:22          0.0.0.0:*
tcp   LISTEN 0       25                0.0.0.0:514         0.0.0.0:*
tcp   LISTEN 0       128                  [::]:22             [::]:*
tcp   LISTEN 0       25                   [::]:514            [::]:*
root@log:~#

```
Теперь на web, в конфигурацию /etc/nginx/nginx.conf добавил строки для отправки логов на сервер log
error_log syslog:server=192.168.57.15:514,tag=nginx_error;
access_log syslog:server=192.168.57.15:514,tag=nginx_access,severity=info combined;

```

root@web:~#
root@web:~# nginx -v
nginx version: nginx/1.18.0 (Ubuntu)
root@web:~# nanp /etc/nginx/nginx.conf
Command 'nanp' not found, did you mean:
  command 'nant' from deb nant (0.92~rc1+dfsg-7)
  command 'nano' from deb nano (6.2-1ubuntu0.2)
Try: apt install <deb name>
```

<img width="876" height="818" alt="image" src="https://github.com/user-attachments/assets/f74a0643-1b15-44eb-9bc5-89ed8e2ab8fd" />

проверил конфигурацию на корректность и перезапустил веб-сервер.
Делаю несколько обращений к сайту, затем переношу базовую страницу чтобы сгенерить ошибку.
```
root@web:~# nano /etc/nginx/nginx.conf
root@web:~# root@web:~# nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
root@web:~# nano /etc/nginx/nginx.conf
root@web:~# root@web:~# systemctl restart nginx
root@web:~# systemctl status nginx
? nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
     Active: active (running) since Mon 2026-12-07 12:41:28 UTC; 10s ago
       Docs: man:nginx(8)
    Process: 3375 ExecStartPre=/usr/sbin/nginx -t -q -g daemon on; master_process on; (code=exited, status>
    Process: 3376 ExecStart=/usr/sbin/nginx -g daemon on; master_process on; (code=exited, status=0/SUCCES>
   Main PID: 3378 (nginx)
      Tasks: 3 (limit: 1689)
     Memory: 3.3M
        CPU: 23ms
     CGroup: /system.slice/nginx.service
             +-3378 "nginx: master process /usr/sbin/nginx -g daemon on; master_process on;"
             +-3379 "nginx: worker process" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "">
             L-3380 "nginx: worker process" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "">

Dec 07 12:41:28 web systemd[1]: Starting A high performance web server and a reverse proxy server...
Dec 07 12:41:28 web systemd[1]: Started A high performance web server and a reverse proxy server.
root@web:~# ls /var/www/html/
index.nginx-debian.html
root@web:~# mv /var/www/html/index.nginx-debian.html /var/www/
root@web:~#
```
Смотрю на log /var/log/rsyslog/web/nginx_access.log и nginx_error.log - сообщения прилетают

```
root@log:~# cat /var/log/rsyslog/web/nginx_access.log
Dec  7 12:42:03 web nginx_access: 192.168.57.1 - - [07/Dec/2026:12:42:03 +0000] "GET / HTTP/1.1" 304 0 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36"
Dec  7 12:42:06 web nginx_access: 192.168.57.1 - - [07/Dec/2026:12:42:06 +0000] "GET / HTTP/1.1" 304 0 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36"
Dec  7 12:42:08 web nginx_access: 192.168.57.1 - - [07/Dec/2026:12:42:08 +0000] "GET / HTTP/1.1" 304 0 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36"
root@log:~#
root@log:~#
root@log:~# cat /var/log/rsyslog/web/nginx_error.log
Dec  7 12:45:13 web nginx_error: 2026/12/07 12:45:13 [error] 3379#3379: *3 directory index of "/var/www/html/" is forbidden, client: 192.168.57.1, server: _, request: "GET / HTTP/1.1", host: "192.168.57.10"
Dec  7 12:45:14 web nginx_error: 2026/12/07 12:45:14 [error] 3379#3379: *3 directory index of "/var/www/html/" is forbidden, client: 192.168.57.1, server: _, request: "GET / HTTP/1.1", host: "192.168.57.10"
Dec  7 12:45:14 web nginx_error: 2026/12/07 12:45:14 [error] 3379#3379: *3 directory index of "/var/www/html/" is forbidden, client: 192.168.57.1, server: _, request: "GET / HTTP/1.1", host: "192.168.57.10"
Dec  7 12:45:14 web nginx_error: 2026/12/07 12:45:14 [error] 3379#3379: *3 directory index of "/var/www/html/" is forbidden, client: 192.168.57.1, server: _, request: "GET / HTTP/1.1", host: "192.168.57.10"
Dec  7 12:45:16 web nginx_error: 2026/12/07 12:45:16 [error] 3379#3379: *3 directory index of "/var/www/html/" is forbidden, client: 192.168.57.1, server: _, request: "GET / HTTP/1.1", host: "192.168.57.10"
Dec  7 12:45:17 web nginx_error: 2026/12/07 12:45:17 [error] 3379#3379: *3 directory index of "/var/www/html/" is forbidden, client: 192.168.57.1, server: _, request: "GET / HTTP/1.1", host: "192.168.57.10"
Dec  7 12:45:17 web nginx_error: 2026/12/07 12:45:17 [error] 3379#3379: *3 directory index of "/var/www/html/" is forbidden, client: 192.168.57.1, server: _, request: "GET / HTTP/1.1", host: "192.168.57.10"
root@log:~#
```
Теперь на web нужно включить аудит изменения конфига nginx и организовать переброс всех логов на сервер log2.
Устанавливаем службу auditd
```
vagrant@web:~$ sudo -i
root@web:~# apt install auditd
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  libaudit-common libaudit1 libauparse0
Suggested packages:
  audispd-plugins
The following NEW packages will be installed:
  auditd libauparse0
The following packages will be upgraded:
  libaudit-common libaudit1
2 upgraded, 2 newly installed, 0 to remove and 313 not upgraded.
Need to get 321 kB of archives.
After this operation, 876 kB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 libaudit-common all 1:3.0.7-1ubuntu0.1 [4720 B]
Get:2 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 libaudit1 amd64 1:3.0.7-1ubuntu0.1 [46.9 kB]
Get:3 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 libauparse0 amd64 1:3.0.7-1ubuntu0.1 [58.0 kB]
Get:4 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 auditd amd64 1:3.0.7-1ubuntu0.1 [212 kB]
Fetched 321 kB in 2s (211 kB/s)
(Reading database ... 64123 files and directories currently installed.)

***

Restarting services...
Service restarts being deferred:
Service restarts being deferred:
 systemctl restart cron.service
 /etc/needrestart/restart.d/dbus.service
 systemctl restart ssh.service
 systemctl restart systemd-journald.service
 systemctl restart systemd-logind.service
 /etc/needrestart/restart.d/systemd-manager
 systemctl restart systemd-networkd.service
 systemctl restart systemd-resolved.service
 systemctl restart systemd-timesyncd.service
 systemctl restart user@1000.service

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
root@web:~#

```
Добавляю правило на просмотр файла /etc/nginx/nginx.conf на доступ - чтение и изменения атрибутов. Меняю конфиг (в начало добавил #123), проверяю что сообщения создаются.

```
root@web:~#
root@web:~# auditctl -w /etc/nginx/nginx.conf -p wa
root@web:~# auditctl -w /etc/nginx/nginx.conf -p wa -k NGINX_LOG
root@web:~# auditctl -W /etc/nginx/nginx.conf
Error sending delete rule data request (No such file or directory)
root@web:~# auditctl -l
-w /etc/nginx/nginx.conf -p wa
-w /etc/nginx/nginx.conf -p wa -k NGINX_LOG
root@web:~# auditctl -l
-w /etc/nginx/nginx.conf -p wa -k NGINX_LOG
root@web:~# ausearch -k NGINX_LOG
----
time->Wed Dec  9 20:29:59 2026
type=PROCTITLE msg=audit(1796848199.220:58): proctitle=617564697463746C002D77002F6574632F6E67696E782F6E67696E782E636F6E66002D70007761002D6B004E47494E585F4C4F47
type=PATH msg=audit(1796848199.220:58): item=0 name="/etc/nginx/" inode=256306 dev=08:01 mode=040755 ouid=0 ogid=0 rdev=00:00 nametype=PARENT cap_fp=0 cap_fi=0 cap_fe=0 cap_fver=0 cap_frootid=0
type=CWD msg=audit(1796848199.220:58): cwd="/root"
type=SOCKADDR msg=audit(1796848199.220:58): saddr=100000000000000000000000
type=SYSCALL msg=audit(1796848199.220:58): arch=c000003e syscall=44 success=yes exit=1088 a0=4 a1=7ffce8c6d130 a2=440 a3=0 items=1 ppid=1574 pid=2260 auid=1000 uid=0 gid=0 euid=0 suid=0 fsuid=0 egid=0 sgid=0 fsgid=0 tty=pts1 ses=3 comm="auditctl" exe="/usr/sbin/auditctl" subj=unconfined key=(null)
type=CONFIG_CHANGE msg=audit(1796848199.220:58): auid=1000 ses=3 subj=unconfined op=add_rule key="NGINX_LOG" list=4 res=1
root@web:~# ausearch -k NGINX_LOG
----
time->Wed Dec  9 20:29:59 2026
type=PROCTITLE msg=audit(1796848199.220:58): proctitle=617564697463746C002D77002F6574632F6E67696E782F6E67696E782E636F6E66002D70007761002D6B004E47494E585F4C4F47
type=PATH msg=audit(1796848199.220:58): item=0 name="/etc/nginx/" inode=256306 dev=08:01 mode=040755 ouid=0 ogid=0 rdev=00:00 nametype=PARENT cap_fp=0 cap_fi=0 cap_fe=0 cap_fver=0 cap_frootid=0
type=CWD msg=audit(1796848199.220:58): cwd="/root"
type=SOCKADDR msg=audit(1796848199.220:58): saddr=100000000000000000000000
type=SYSCALL msg=audit(1796848199.220:58): arch=c000003e syscall=44 success=yes exit=1088 a0=4 a1=7ffce8c6d130 a2=440 a3=0 items=1 ppid=1574 pid=2260 auid=1000 uid=0 gid=0 euid=0 suid=0 fsuid=0 egid=0 sgid=0 fsgid=0 tty=pts1 ses=3 comm="auditctl" exe="/usr/sbin/auditctl" subj=unconfined key=(null)
type=CONFIG_CHANGE msg=audit(1796848199.220:58): auid=1000 ses=3 subj=unconfined op=add_rule key="NGINX_LOG" list=4 res=1
root@web:~# nano /etc/nginx/nginx.conf
root@web:~# ausearch -k NGINX_LOG
----
time->Wed Dec  9 20:29:59 2026
type=PROCTITLE msg=audit(1796848199.220:58): proctitle=617564697463746C002D77002F6574632F6E67696E782F6E67696E782E636F6E66002D70007761002D6B004E47494E585F4C4F47
type=PATH msg=audit(1796848199.220:58): item=0 name="/etc/nginx/" inode=256306 dev=08:01 mode=040755 ouid=0 ogid=0 rdev=00:00 nametype=PARENT cap_fp=0 cap_fi=0 cap_fe=0 cap_fver=0 cap_frootid=0
type=CWD msg=audit(1796848199.220:58): cwd="/root"
type=SOCKADDR msg=audit(1796848199.220:58): saddr=100000000000000000000000
type=SYSCALL msg=audit(1796848199.220:58): arch=c000003e syscall=44 success=yes exit=1088 a0=4 a1=7ffce8c6d130 a2=440 a3=0 items=1 ppid=1574 pid=2260 auid=1000 uid=0 gid=0 euid=0 suid=0 fsuid=0 egid=0 sgid=0 fsgid=0 tty=pts1 ses=3 comm="auditctl" exe="/usr/sbin/auditctl" subj=unconfined key=(null)
type=CONFIG_CHANGE msg=audit(1796848199.220:58): auid=1000 ses=3 subj=unconfined op=add_rule key="NGINX_LOG" list=4 res=1
----
time->Wed Dec  9 20:33:51 2026
type=PROCTITLE msg=audit(1796848431.577:61): proctitle=6E616E6F002F6574632F6E67696E782F6E67696E782E636F6E66
type=PATH msg=audit(1796848431.577:61): item=1 name="/etc/nginx/nginx.conf" inode=256315 dev=08:01 mode=0100644 ouid=0 ogid=0 rdev=00:00 nametype=NORMAL cap_fp=0 cap_fi=0 cap_fe=0 cap_fver=0 cap_frootid=0
type=PATH msg=audit(1796848431.577:61): item=0 name="/etc/nginx/" inode=256306 dev=08:01 mode=040755 ouid=0 ogid=0 rdev=00:00 nametype=PARENT cap_fp=0 cap_fi=0 cap_fe=0 cap_fver=0 cap_frootid=0
type=CWD msg=audit(1796848431.577:61): cwd="/root"
type=SYSCALL msg=audit(1796848431.577:61): arch=c000003e syscall=257 success=yes exit=3 a0=ffffff9c a1=561769348a20 a2=241 a3=1b6 items=2 ppid=1574 pid=2285 auid=1000 uid=0 gid=0 euid=0 suid=0 fsuid=0 egid=0 sgid=0 fsgid=0 tty=pts1 ses=3 comm="nano" exe="/usr/bin/nano" subj=unconfined key="NGINX_LOG"
root@web:~#
```
Единственно правило добавленное выше временное, после перезагрузки исчезнет. Добавим на постоянной основе, создав его в файле /etc/audit/rules.d/my.rules
и импортировав через augenrules --load
```
root@web:~#
root@web:~#cd /etc/audit
root@web:/etc/audit#auditctl -W /etc/nginx/nginx.conf -p wa -k NGINX_LOG
root@web:/etc/audit#cd rules.d
root@web:/etc/audit/rules.d#
root@web:/etc/audit/rules.d#
root@web:/etc/audit/rules.d#
root@web:/etc/audit/rules.d# ls
audit.rules  my.rules
root@web:/etc/audit/rules.d# cat my.rules
-w /etc/nginx/nginx.conf -p wa -k NGINX_LOG
root@web:/etc/audit/rules.d# augenrules --load
/usr/sbin/augenrules: No change
No rules
enabled 1
failure 1
pid 531
rate_limit 0
backlog_limit 8192
lost 0
backlog 4
backlog_wait_time 60000
backlog_wait_time_actual 0
enabled 1
failure 1
pid 531
rate_limit 0
backlog_limit 8192
lost 0
backlog 4
backlog_wait_time 60000
backlog_wait_time_actual 0
enabled 1
failure 1
pid 531
rate_limit 0
backlog_limit 8192
lost 0
backlog 8
backlog_wait_time 60000
backlog_wait_time_actual 0
root@web:/etc/audit/rules.d# auditctl -l
-w /etc/nginx/nginx.conf -p wa -k NGINX_LOG
root@web:/etc/audit/rules.d# cat /etc/audit/audit.rules
## This file is automatically generated from /etc/audit/rules.d
-D
-b 8192
-f 1
--backlog_wait_time 60000
-w /etc/nginx/nginx.conf -p wa -k NGINX_LOG

root@web:/etc/audit/rules.d#cd /var/log

```
для пересылки всех логов на log2 
1. - подключим логи journald через модуль imjournal
2. - перенаправим логи по сети на log2используя модуль omfwd
локально оставим с приоритетом crit

<img width="979" height="1001" alt="image" src="https://github.com/user-attachments/assets/032e237d-9b0a-44c0-982d-83149e7295ef" />


для nginx.conf так же внесу дополнительные записи пересылки на log2

<img width="978" height="1003" alt="image" src="https://github.com/user-attachments/assets/952819cc-4262-4361-a9bb-573f4484166f" />


```
root@web:/var/log# nano /etc/rsyslog.conf
root@web:/var/log# root@web:/var/log#
root@web:/var/log# systemctl restart rsyslog.service
root@web:/var/log# systemctl status rsyslog.service
? rsyslog.service - System Logging Service
     Loaded: loaded (/lib/systemd/system/rsyslog.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2026-12-13 12:06:59 UTC; 12s ago
TriggeredBy: ? syslog.socket
       Docs: man:rsyslogd(8)
             man:rsyslog.conf(5)
             https://www.rsyslog.com/doc/
   Main PID: 2377 (rsyslogd)
      Tasks: 6 (limit: 1673)
     Memory: 2.5M
        CPU: 1.023s
     CGroup: /system.slice/rsyslog.service
             L-2377 /usr/sbin/rsyslogd -n -iNONE

Dec 13 12:06:59 web systemd[1]: Starting System Logging Service...
Dec 13 12:06:59 web systemd[1]: Started System Logging Service.
Dec 13 12:06:59 web rsyslogd[2377]: imuxsock: Acquired UNIX socket '/run/systemd/journal/syslog' (fd 3) from systemd.  >
Dec 13 12:06:59 web rsyslogd[2377]: rsyslogd's groupid changed to 111
Dec 13 12:06:59 web rsyslogd[2377]: rsyslogd's userid changed to 104
Dec 13 12:06:59 web rsyslogd[2377]: [origin software="rsyslogd" swVersion="8.2112.0" x-pid="2377" x-info="https://www.r>
Dec 13 12:06:59 web rsyslogd[2377]: imjournal: journal files changed, reloading...  [v8.2112.0 try https://www.rsyslog.>
root@web:/var/log#
root@web:/var/log# nano /etc/nginx/nginx.conf
root@web:/var/log# nginx -s reload
root@web:/var/log#
```

на log2 подключаю модули imudp, imtcp и прослушку 514 порта. Логи буду попадать сюда /var/log/remote/%HOSTNAME%/%PROGRAMNAME%.log 

<img width="928" height="1001" alt="image" src="https://github.com/user-attachments/assets/53ab162b-bea9-4586-a3a0-ced407a73537" />

далее проверяю результат пересылки сообщений на log2
```

root@web:/var/log# mv /var/www/html/index.nginx-debian.html /var/www/
root@web:/var/log# mv /var/www/index.nginx-debian.html /var/www/html/
root@web:/var/log# logger -p info -t LOGGER_INFO "Test LOGGER_INFO!!!"
logger -p info -t LOGGER_INFO "Test LOGGER_INFOmv /var/www/index.nginx-debian.html /var/www/html/!"
root@web:/var/log#
root@web:/var/log#
root@web:/var/log# logger -p info -t LOGGER "Test LOGGER INFO!"
root@web:/var/log# logger -p crit -t LOGGER "Test LOGGER CRIT!"
root@web:/var/log# journalctl --flush
root@web:/var/log#
root@web:/var/log#
root@web:/var/log# ls -al
total 2440
drwxrwxr-x  11 root      syslog            4096 Dec 13 09:57 .
drwxr-xr-x  14 root      root              4096 Dec  7 12:06 ..
-rw-r--r--   1 root      root             10542 Dec 12 20:45 alternatives.log
drwxr-xr-x   2 root      root              4096 Dec 13 10:20 apt
drwxr-x---   2 root      adm               4096 Dec  9 20:15 audit
-rw-r-----   1 syslog    adm                  0 Dec 13 09:56 auth.log
-rw-r-----   1 syslog    adm              53158 Dec 12 20:00 auth.log.1
-rw-rw----   1 root      utmp                 0 May 10  2023 btmp
-rw-r-----   1 root      adm              32233 Dec 13 09:57 cloud-init-output.log
-rw-r-----   1 syslog    adm             701294 Dec 13 09:57 cloud-init.log
-rw-r-----   1 syslog    adm               1380 Dec 13 12:18 critical.log
drwxr-xr-x   2 root      root              4096 Feb 10  2023 dist-upgrade
-rw-r-----   1 root      adm              44348 Dec 13 09:57 dmesg
-rw-r-----   1 root      adm              45009 Dec 12 20:24 dmesg.0
-rw-r-----   1 root      adm              13686 Dec 12 19:32 dmesg.1.gz
-rw-r-----   1 root      adm              13489 Dec 11 19:53 dmesg.2.gz
-rw-r-----   1 root      adm              13863 Dec  9 19:57 dmesg.3.gz
-rw-r-----   1 root      adm              13821 Dec  9 18:43 dmesg.4.gz
-rw-r--r--   1 root      root            261290 Dec 13 10:20 dpkg.log
drwxr-sr-x+  3 root      systemd-journal   4096 Dec  6 20:20 journal
-rw-r-----   1 syslog    adm                  0 Dec 13 09:56 kern.log
-rw-r-----   1 syslog    adm             363641 Dec 12 19:32 kern.log.1
drwxr-xr-x   2 landscape landscape         4096 Dec  6 20:21 landscape
-rw-rw-r--   1 root      utmp            292584 Dec 13 11:39 lastlog
drwxr-xr-x   2 root      adm               4096 Dec 13 10:12 nginx
drwx------   2 root      root              4096 Dec  6 20:20 private
drwxr-xr-x   3 syslog    syslog            4096 Dec  7 12:28 rsyslog
-rw-r-----   1 syslog    adm                  0 Dec 13 09:56 syslog
-rw-r-----   1 syslog    adm             782038 Dec 12 20:12 syslog.1
-rw-r--r--   1 root      root               930 Dec 13 10:08 ubuntu-advantage-timer.log
-rw-r--r--   1 root      root             18846 Dec 12 20:49 ubuntu-advantage.log
drwxr-x---   2 root      adm               4096 Dec 11 20:30 unattended-upgrades
-rw-rw-r--   1 root      utmp             28800 Dec 13 11:39 wtmp
root@web:/var/log# cat  critical.log
Dec 12 21:18:46 web LOGGER: Test LOGGERman loggerlogger -p crit -t LOGGER Test LOGGERman logger!
Dec 12 21:18:46 web LOGGER[97693]: Test LOGGERman loggerlogger -p crit -t LOGGER Test LOGGERman logger!
Dec 12 21:19:26 web LOGGER: Test LOGGERman logger!
Dec 12 21:19:26 web LOGGER[97695]: Test LOGGERman logger!
Dec 12 21:18:46 web LOGGER[97693]: Test LOGGERman loggerlogger -p crit -t LOGGER Test LOGGERman logger!
Dec 12 21:19:26 web LOGGER[97695]: Test LOGGERman logger!
Dec 12 21:18:46 web LOGGER[97693]: Test LOGGERman loggerlogger -p crit -t LOGGER Test LOGGERman logger!
Dec 12 21:19:26 web LOGGER[97695]: Test LOGGERman logger!
Dec 12 21:18:46 web LOGGER[97693]: Test LOGGERman loggerlogger -p crit -t LOGGER Test LOGGERman logger!
Dec 12 21:19:26 web LOGGER[97695]: Test LOGGERman logger!
Dec 12 21:18:46 web LOGGER[97693]: Test LOGGERman loggerlogger -p crit -t LOGGER Test LOGGERman logger!
Dec 12 21:19:26 web LOGGER[97695]: Test LOGGERman logger!
Dec 12 21:18:46 web LOGGER[97693]: Test LOGGERman loggerlogger -p crit -t LOGGER Test LOGGERman logger!
Dec 12 21:19:26 web LOGGER[97695]: Test LOGGERman logger!
Dec 12 21:18:46 web LOGGER[97693]: Test LOGGERman loggerlogger -p crit -t LOGGER Test LOGGERman logger!
Dec 12 21:19:26 web LOGGER[97695]: Test LOGGERman logger!
Dec 13 12:18:01 web LOGGER: Test LOGGER CRIT!
Dec 13 12:18:01 web LOGGER[2420]: Test LOGGER CRIT!
root@web:/var/log#



root@log2:/var/log/remote/web# nano /etc/rsyslog.conf
root@log2:/var/log/remote/web# root@log2:/var/log/remote/web#
root@log2:/var/log/remote/web#
root@log2:/var/log/remote/web# systemctl restart rsyslog.service
root@log2:/var/log/remote/web# systemctl status rsyslog.service
? rsyslog.service - System Logging Service
     Loaded: loaded (/lib/systemd/system/rsyslog.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2026-12-13 12:28:55 UTC; 3s ago
TriggeredBy: ? syslog.socket
       Docs: man:rsyslogd(8)
             man:rsyslog.conf(5)
             https://www.rsyslog.com/doc/
   Main PID: 2019 (rsyslogd)
      Tasks: 10 (limit: 1689)
     Memory: 1.4M
        CPU: 4ms
     CGroup: /system.slice/rsyslog.service
             L-2019 /usr/sbin/rsyslogd -n -iNONE

Dec 13 12:28:55 log2 systemd[1]: Starting System Logging Service...
Dec 13 12:28:55 log2 rsyslogd[2019]: warning: ~ action is deprecated, consider using the 'stop' statement instead>
Dec 13 12:28:55 log2 rsyslogd[2019]: imuxsock: Acquired UNIX socket '/run/systemd/journal/syslog' (fd 3) from sys>
Dec 13 12:28:55 log2 systemd[1]: Started System Logging Service.
Dec 13 12:28:55 log2 rsyslogd[2019]: rsyslogd's groupid changed to 111
Dec 13 12:28:55 log2 rsyslogd[2019]: rsyslogd's userid changed to 104
Dec 13 12:28:55 log2 rsyslogd[2019]: [origin software="rsyslogd" swVersion="8.2112.0" x-pid="2019" x-info="https:>
root@log2:/var/log/remote/web#
root@log2:/var/log/remote/web#
root@log2:/var/log/remote/web# ls /var/log/remote/
log2  web
root@log2:/var/log/remote/web# pwd
/var/log/remote/web
root@log2:/var/log/remote/web# ls -al
total 8656
drwxr-xr-x 2 syslog syslog    4096 Dec 13 12:16 .
drwxr-xr-x 4 syslog syslog    4096 Dec 12 20:12 ..
-rw-r----- 1 syslog adm       4165 Dec 13 12:06 50-motd-news.log
-rw-r----- 1 syslog adm      17977 Dec 13 12:17 CRON.log
-rw-r----- 1 syslog adm        122 Dec 13 12:16 LOGGER-INFO.log
-rw-r----- 1 syslog adm       1531 Dec 13 12:18 LOGGER.log
-rw-r----- 1 syslog adm        430 Dec 13 12:14 LOGGER_INFO.log
-rw-r----- 1 syslog adm        171 Dec 13 12:06 LOGGER_INFO2.log
-rw-r----- 1 syslog adm       2041 Dec 13 12:06 PackageKit.log
-rw-r----- 1 syslog adm      12480 Dec 13 12:06 apparmor.systemd.log
-rw-r----- 1 syslog adm      14854 Dec 13 12:06 apport.log
-rw-r----- 1 syslog adm       3251 Dec 13 12:06 apt.systemd.daily.log
-rw-r----- 1 syslog adm    1875936 Dec 13 12:19 audit.log
-rw-r----- 1 syslog adm       6847 Dec 13 12:06 auditd.log
-rw-r----- 1 syslog adm      45428 Dec 13 12:06 augenrules.log
-rw-r----- 1 syslog adm       3108 Dec 13 12:06 blkdeactivate.log
-rw-r----- 1 syslog adm     312133 Dec 13 12:06 cloud-init.log
-rw-r----- 1 syslog adm       6552 Dec 13 12:06 cron.log
-rw-r----- 1 syslog adm      65853 Dec 13 12:06 dbus-daemon.log
-rw-r----- 1 syslog adm       1043 Dec 13 12:06 dbus-send.log
-rw-r----- 1 syslog adm       8781 Dec 13 12:06 finalrd.log
-rw-r----- 1 syslog adm    2299991 Dec 13 12:06 kernel.log
-rw-r----- 1 syslog adm      25386 Dec 13 12:06 lxd.activate.log
-rw-r----- 1 syslog adm      77841 Dec 13 12:06 multipath.log
-rw-r----- 1 syslog adm     202341 Dec 13 12:06 multipathd.log
-rw-r----- 1 syslog adm       7904 Dec 13 12:06 networkd-dispatcher.log
-rw-r----- 1 syslog adm       4286 Dec 13 12:12 nginx_access.log
-rw-r----- 1 syslog adm       1245 Dec 13 12:12 nginx_error.log
-rw-r----- 1 syslog adm        511 Dec 13 12:06 passwd.log
-rw-r----- 1 syslog adm       4760 Dec 13 12:06 polkitd.log
-rw-r----- 1 syslog adm      61502 Dec 13 12:06 pollinate.log
-rw-r----- 1 syslog adm      76784 Dec 13 12:06 rsyslogd.log
-rw-r----- 1 syslog adm      53069 Dec 13 12:06 snapd-apparmor.log
-rw-r----- 1 syslog adm     120265 Dec 13 12:06 snapd.log
-rw-r----- 1 syslog adm      90041 Dec 13 12:06 sshd.log
-rw-r----- 1 syslog adm     237277 Dec 13 12:19 sudo.log
-rw-r----- 1 syslog adm       5222 Dec 13 12:06 systemd-fsck.log
-rw-r----- 1 syslog adm        532 Dec 13 12:06 systemd-hostnamed.log
-rw-r----- 1 syslog adm      30667 Dec 13 12:06 systemd-journald.log
-rw-r----- 1 syslog adm      64307 Dec 13 12:06 systemd-logind.log
-rw-r----- 1 syslog adm      13230 Dec 13 12:06 systemd-networkd-wait-online.log
-rw-r----- 1 syslog adm     107783 Dec 13 12:06 systemd-networkd.log
-rw-r----- 1 syslog adm      51265 Dec 13 12:06 systemd-resolved.log
-rw-r----- 1 syslog adm       6173 Dec 13 12:06 systemd-shutdown.log
-rw-r----- 1 syslog adm      64322 Dec 13 12:06 systemd-timesyncd.log
-rw-r----- 1 syslog adm       5808 Dec 13 12:06 systemd-tmpfiles.log
-rw-r----- 1 syslog adm      40329 Dec 13 12:06 systemd-udevd.log
-rw-r----- 1 syslog adm    2615991 Dec 13 12:06 systemd.log
-rw-r----- 1 syslog adm      12635 Dec 13 12:06 useradd.log
root@log2:/var/log/remote/web# cat nginx_access.log
Dec 13 10:36:43 web nginx_access: 192.168.57.1 - - [13/Dec/2026:10:36:43 +0000] "GET /12345 HTTP/1.1" 404 197 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 10:36:43 web nginx_access: 192.168.57.1 - - [13/Dec/2026:10:36:43 +0000] "GET /12345 HTTP/1.1" 404 197 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 10:37:18 web nginx_access: 192.168.57.1 - - [13/Dec/2026:10:37:18 +0000] "GET / HTTP/1.1" 304 0 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 10:39:40 web nginx_access: 192.168.57.1 - - [13/Dec/2026:10:39:40 +0000] "GET / HTTP/1.1" 403 196 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 10:39:42 web nginx_access: 192.168.57.1 - - [13/Dec/2026:10:39:42 +0000] "GET / HTTP/1.1" 403 196 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 10:39:42 web nginx_access: 192.168.57.1 - - [13/Dec/2026:10:39:42 +0000] "GET / HTTP/1.1" 403 196 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 10:47:30 web nginx_access: 192.168.57.1 - - [13/Dec/2026:10:47:30 +0000] "GET / HTTP/1.1" 200 396 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 12:11:21 web nginx_access: 192.168.57.1 - - [13/Dec/2026:12:11:21 +0000] "GET / HTTP/1.1" 304 0 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 12:11:23 web nginx_access: 192.168.57.1 - - [13/Dec/2026:12:11:23 +0000] "GET / HTTP/1.1" 304 0 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 12:11:23 web nginx_access: 192.168.57.1 - - [13/Dec/2026:12:11:23 +0000] "GET / HTTP/1.1" 304 0 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 12:11:29 web nginx_access: 192.168.57.1 - - [13/Dec/2026:12:11:29 +0000] "GET /123 HTTP/1.1" 404 197 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 12:12:10 web nginx_access: 192.168.57.1 - - [13/Dec/2026:12:12:10 +0000] "GET /123 HTTP/1.1" 404 197 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 12:12:11 web nginx_access: 192.168.57.1 - - [13/Dec/2026:12:12:11 +0000] "GET /123 HTTP/1.1" 404 197 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 12:12:12 web nginx_access: 192.168.57.1 - - [13/Dec/2026:12:12:12 +0000] "GET /123 HTTP/1.1" 404 197 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 12:12:12 web nginx_access: message repeated 2 times: [ 192.168.57.1 - - [13/Dec/2026:12:12:12 +0000] "GET /123 HTTP/1.1" 404 197 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"]
Dec 13 12:12:15 web nginx_access: 192.168.57.1 - - [13/Dec/2026:12:12:15 +0000] "GET /123 HTTP/1.1" 404 197 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 12:12:22 web nginx_access: 192.168.57.1 - - [13/Dec/2026:12:12:22 +0000] "GET / HTTP/1.1" 403 196 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 12:12:22 web nginx_access: 192.168.57.1 - - [13/Dec/2026:12:12:22 +0000] "GET / HTTP/1.1" 403 196 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
Dec 13 12:12:22 web nginx_access: 192.168.57.1 - - [13/Dec/2026:12:12:22 +0000] "GET / HTTP/1.1" 403 196 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
root@log2:/var/log/remote/web# cat nginx_error.log
Dec 13 10:39:40 web nginx_error: 2026/12/13 10:39:40 [error] 1701#1701: *7 directory index of "/var/www/html/" is forbidden, client: 192.168.57.1, server: _, request: "GET / HTTP/1.1", host: "192.168.57.10"
Dec 13 10:39:42 web nginx_error: 2026/12/13 10:39:42 [error] 1701#1701: *7 directory index of "/var/www/html/" is forbidden, client: 192.168.57.1, server: _, request: "GET / HTTP/1.1", host: "192.168.57.10"
Dec 13 10:39:42 web nginx_error: 2026/12/13 10:39:42 [error] 1701#1701: *7 directory index of "/var/www/html/" is forbidden, client: 192.168.57.1, server: _, request: "GET / HTTP/1.1", host: "192.168.57.10"
Dec 13 12:12:22 web nginx_error: 2026/12/13 12:12:22 [error] 2391#2391: *11 directory index of "/var/www/html/" is forbidden, client: 192.168.57.1, server: _, request: "GET / HTTP/1.1", host: "192.168.57.10"
Dec 13 12:12:22 web nginx_error: 2026/12/13 12:12:22 [error] 2391#2391: *11 directory index of "/var/www/html/" is forbidden, client: 192.168.57.1, server: _, request: "GET / HTTP/1.1", host: "192.168.57.10"
Dec 13 12:12:22 web nginx_error: 2026/12/13 12:12:22 [error] 2391#2391: *11 directory index of "/var/www/html/" is forbidden, client: 192.168.57.1, server: _, request: "GET / HTTP/1.1", host: "192.168.57.10"
root@log2:/var/log/remote/web# cat LOGGER
LOGGER-INFO.log   LOGGER.log        LOGGER_INFO.log   LOGGER_INFO2.log
root@log2:/var/log/remote/web# cat LOGGER.log
Dec 12 21:18:46 web LOGGER: Test LOGGERman loggerlogger -p crit -t LOGGER Test LOGGERman logger!
Dec 12 21:18:46 web LOGGER[97693]: Test LOGGERman loggerlogger -p crit -t LOGGER Test LOGGERman logger!
Dec 12 21:19:26 web LOGGER: Test LOGGERman logger!
Dec 12 21:19:26 web LOGGER[97695]: Test LOGGERman logger!
Dec 12 21:38:59 web LOGGER: Test LOGGERman logger DEBUG!
Dec 12 21:38:59 web LOGGER[97724]: Test LOGGERman logger DEBUG!
Dec 12 21:18:46 web LOGGER[97693]: Test LOGGERman loggerlogger -p crit -t LOGGER Test LOGGERman logger!
Dec 12 21:19:26 web LOGGER[97695]: Test LOGGERman logger!
Dec 12 21:38:59 web LOGGER[97724]: Test LOGGERman logger DEBUG!
Dec 12 21:18:46 web LOGGER[97693]: Test LOGGERman loggerlogger -p crit -t LOGGER Test LOGGERman logger!
Dec 12 21:19:26 web LOGGER[97695]: Test LOGGERman logger!
Dec 12 21:38:59 web LOGGER[97724]: Test LOGGERman logger DEBUG!
Dec 12 21:18:46 web LOGGER[97693]: Test LOGGERman loggerlogger -p crit -t LOGGER Test LOGGERman logger!
Dec 12 21:19:26 web LOGGER[97695]: Test LOGGERman logger!
Dec 12 21:38:59 web LOGGER[97724]: Test LOGGERman logger DEBUG!
Dec 12 21:18:46 web LOGGER[97693]: Test LOGGERman loggerlogger -p crit -t LOGGER Test LOGGERman logger!
Dec 12 21:19:26 web LOGGER[97695]: Test LOGGERman logger!
Dec 12 21:38:59 web LOGGER[97724]: Test LOGGERman logger DEBUG!
Dec 13 12:17:39 web LOGGER: Test LOGGER INFO!
Dec 13 12:17:39 web LOGGER[2419]: Test LOGGER INFO!
Dec 13 12:18:01 web LOGGER: Test LOGGER CRIT!
Dec 13 12:18:01 web LOGGER[2420]: Test LOGGER CRIT!
root@log2:/var/log/remote/web#

```
