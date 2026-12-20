# lesson_27
ДЗ. Основы сбора и хранения логов

# Домашнее задание
Настраиваем бэкапы

# Исполнитель
Павел Смирнов

# Цель
1. Настроить бэкапы.
2. Настроить стенд Vagrant с двумя виртуальными машинами: backup и client.
3. Настроить удаленный бекап каталога /etc c сервера client при помощи borgbackup. Резервные копии должны соответствовать следующим критериям:
 - директория для резервных копий /var/backup. Это должна быть отдельная точка монтирования. В данном случае для демонстрации размер не принципиален, достаточно будет и 2GB;
 - репозиторий дле резервных копий должен быть зашифрован ключом или паролем - на ваше усмотрение;
 - имя бекапа должно содержать информацию о времени снятия бекапа;

Глубина бекапа - должна быть год, хранить можно по последней копии на конец месяца, кроме последних трех.
Последние три месяца должны содержать копии на каждый день. Т.е. должна быть правильно настроена политика удаления старых бэкапов;
резервная копия снимается каждые 5 минут. Такой частый запуск в целях демонстрации;
написан скрипт для снятия резервных копий. Скрипт запускается из соответствующей Cron джобы, либо systemd timer-а - на ваше усмотрение;
настроено логирование процесса бекапа. Для упрощения можно весь вывод перенаправлять в logger с соответствующим тегом. Если настроите не в syslog, то обязательна ротация логов.

Запустите стенд на 30 минут.

Убедитесь что резервные копии снимаются.
# Среда выполнения
  VirtualBox 7.0.10, Vagrant 2.4.9, хост Windows-10, ВМ - Ubuntu 22.04,
  ВМ1 - backup - 192.168.57.11, ВМ2 - client - 192.168.57.12

  Так как vargant запускает машины под Win10 настройка через ansible будет происходить с третьего сервера-absible (srv2 192.168.57.5, ansible 2.16.3). Плейбук прилагаю.
Для выполнения ssh подключений будут использоваться отдельно сгенерированная ключевая пара ansible_key, ansible_key.pub. Она должна находится, как радом с vagrantfile при создании вм, так и при настройки ansible, радом с плейбуком.

# Протокол выполнения
Запускаем из под vagrant backup и client, на вм backup подключается отдельный диск размером 2Гб и монтируется в /var/backup. Подключаемся к backup, устанавливаем borgbackup.

```
E:\Vagrant\backup>vagrant ssh backup
Welcome to Ubuntu 22.04.2 LTS (GNU/Linux 5.15.0-71-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Mon Dec 14 11:26:01 UTC 2026

  System load:             0.1318359375
  Usage of /:              3.7% of 38.70GB
  Memory usage:            14%
  Swap usage:              0%
  Processes:               107
  Users logged in:         0
  IPv4 address for enp0s3: 10.0.2.15
  IPv6 address for enp0s3: fd17:625c:f037:2:44:a4ff:fe14:4581
  IPv4 address for enp0s8: 192.168.57.11

***

vagrant@backup:~$ sudo -i
root@backup:~# apt update
Get:1 http://security.ubuntu.com/ubuntu jammy-security InRelease [129 kB]
Hit:2 http://archive.ubuntu.com/ubuntu jammy InRelease
Get:3 http://archive.ubuntu.com/ubuntu jammy-updates InRelease [128 kB]
Get:4 http://security.ubuntu.com/ubuntu jammy-security/main amd64 Packages [3831 kB]

***

Get:40 http://archive.ubuntu.com/ubuntu jammy-backports/universe Translation-en [16.9 kB]
Get:41 http://archive.ubuntu.com/ubuntu jammy-backports/universe amd64 c-n-f Metadata [676 B]
Get:42 http://archive.ubuntu.com/ubuntu jammy-backports/multiverse amd64 c-n-f Metadata [116 B]
Fetched 49.7 MB in 21s (2358 kB/s)
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
323 packages can be upgraded. Run 'apt list --upgradable' to see them.
root@backup:~# apt install borg
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
E: Unable to locate package borg
root@backup:~# apt install borgbackup
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  libfuse2 python3-async-generator python3-llfuse python3-msgpack python3-outcome python3-packaging
  python3-pyfuse3 python3-sniffio python3-sortedcontainers python3-trio
Suggested packages:

***

Setting up python3-sortedcontainers (2.1.0-2) ...
Setting up libfuse2:amd64 (2.9.9-5ubuntu3) ...
Setting up python3-packaging (21.3-1) ...
Setting up python3-llfuse:amd64 (1.3.8+dfsg-2build1) ...
Setting up python3-trio (0.19.0-1) ...
Setting up python3-msgpack (1.0.3-1build1) ...
Setting up python3-pyfuse3 (3.2.0-3build1) ...
Setting up borgbackup (1.2.0-1ubuntu1.22.04.1) ...
Processing triggers for man-db (2.10.2-1) ...
Processing triggers for libc-bin (2.35-0ubuntu3.1) ...
Scanning processes...
Scanning linux images...

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
root@backup:~#
root@backup:~# lsblk
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
loop0    7:0    0  63.3M  1 loop /snap/core20/1879
loop1    7:1    0 111.9M  1 loop /snap/lxd/24322
loop2    7:2    0  53.2M  1 loop /snap/snapd/19122
sda      8:0    0    40G  0 disk
L-sda1   8:1    0    40G  0 part /
sdb      8:16   0    10M  0 disk
sdc      8:32   0     2G  0 disk /var/backup
root@backup:~#
root@backup:~# ls /var/backup
lost+found
root@backup:~# rm -r /var/backup/lost+found
```

Далее создаю пользователя borg под которым будет создано хранилище и выполняться резервное копирование, а так же структура папок, файлов для подключения ssh.
Открытая часть ключа сгенерирована на машине client чуть ниже.
```
root@backup:~# useradd -m borg
root@backup:~# chown borg:borg /var/backup
root@backup:~# ls -ld /var/backup
drwxr-xr-x 2 borg borg 4096 Dec 14 11:38 /var/backup
root@backup:~# su - borg
$ pwd
/home/borg
$ mkdir .ssh
$ touch .ssh/authorized_keys
$ chmod 700 .ssh
$ chmod 600 .ssh/authorized_keys
$ nano .ssh/authorized_keys
$ cat .ssh/authorized_keys
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIKThBaH+JuR5dldDqA17RjsQRZC4b/G4lDlsen9vj1Qk borg
$
```
Теперь подключаемся к client и так же устанавливаем borgbackup.

```

E:\Vagrant\backup>vagrant ssh client
Welcome to Ubuntu 22.04.2 LTS (GNU/Linux 5.15.0-71-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Mon Dec 14 11:26:13 UTC 2026

  System load:             0.43603515625
  Usage of /:              3.7% of 38.70GB
  Memory usage:            15%
  Swap usage:              0%
  Processes:               106
  Users logged in:         0
  IPv4 address for enp0s3: 10.0.2.15
  IPv6 address for enp0s3: fd17:625c:f037:2:44:a4ff:fe14:4581
  IPv4 address for enp0s8: 192.168.57.12


***

vagrant@client:~$ sudo -i
root@client:~# apt update
Get:1 http://security.ubuntu.com/ubuntu jammy-security InRelease [129 kB]
Hit:2 http://archive.ubuntu.com/ubuntu jammy InRelease
Get:3 http://archive.ubuntu.com/ubuntu jammy-updates InRelease [128 kB]
Get:4 http://archive.ubuntu.com/ubuntu jammy-backports InRelease [127 kB]
Get:5 http://archive.ubuntu.com/ubuntu jammy/universe amd64 Packages [14.1 MB]
Get:6 http://security.ubuntu.com/ubuntu jammy-security/main amd64 Packages [3831 kB]

***

Get:40 http://archive.ubuntu.com/ubuntu jammy-backports/universe Translation-en [16.9 kB]
Get:41 http://archive.ubuntu.com/ubuntu jammy-backports/universe amd64 c-n-f Metadata [676 B]
Get:42 http://archive.ubuntu.com/ubuntu jammy-backports/multiverse amd64 c-n-f Metadata [116 B]
Fetched 49.7 MB in 20s (2514 kB/s)
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
323 packages can be upgraded. Run 'apt list --upgradable' to see them.
root@client:~# apt install borgbackup
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  libfuse2 python3-async-generator python3-llfuse python3-msgpack python3-outcome python3-packaging
  python3-pyfuse3 python3-sniffio python3-sortedcontainers python3-trio
Suggested packages:
  borgbackup-doc python-llfuse-doc python-sortedcontainers-doc
The following NEW packages will be installed:
  borgbackup libfuse2 python3-async-generator python3-llfuse python3-msgpack python3-outcome
  python3-packaging python3-pyfuse3 python3-sniffio python3-sortedcontainers python3-trio

***

Setting up borgbackup (1.2.0-1ubuntu1.22.04.1) ...
Processing triggers for man-db (2.10.2-1) ...
Processing triggers for libc-bin (2.35-0ubuntu3.1) ...
Scanning processes...
Scanning linux images...

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
root@client:~#
```
Создаю ключевую пару для подключения к хранилищу на сервере backup, открытую часть ключа указываем в настройке ssh пользователя borg на сервере backup/

```
root@client:~# ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N '' -C "borg"
Generating public/private ed25519 key pair.
Your identification has been saved in /root/.ssh/id_ed25519
Your public key has been saved in /root/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:CFx1ULHcuNKPQKv6vkMvP3JizpebblfavOXk7HhhSSY borg
The key's randomart image is:
+--[ED25519 256]--+
|      ..oo+.     |
|   . .   o +     |
|    o   . + .    |
|     . o o .E o  |
|      . S o  + . |
|      .. o o. +  |
|     ... ..=..o. |
|     o* B.o oB.  |
|    .=*%=+  o+=  |
+----[SHA256]-----+
root@client:~# ls ~/.ssh
authorized_keys  id_ed25519  id_ed25519.pub
root@client:~# cat ~/.ssh/id_ed25519.pub
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIKThBaH+JuR5dldDqA17RjsQRZC4b/G4lDlsen9vj1Qk borg
root@client:~#

```
Создаем само хранилище, на всякий случай сохраняем ключ от него.
```
root@client:~# borg init --encryption=repokey borg@192.168.57.11:/var/backup/
Enter new passphrase:
Enter same passphrase again:
Do you want your passphrase to be displayed for verification? [yN]: y
Your passphrase (between double-quotes): "borg"
Make sure the passphrase displayed above is exactly what you wanted.

By default repositories initialized with this version will produce security
errors if written to with an older version (up to and including Borg 1.0.8).

If you want to use these older versions, you can disable the check by running:
borg upgrade --disable-tam ssh://borg@192.168.57.11/var/backup

See https://borgbackup.readthedocs.io/en/stable/changes.html#pre-1-0-9-manifest-spoofing-vulnerability for details about the security implications.

IMPORTANT: you will need both KEY AND PASSPHRASE to access this repo!
If you used a repokey mode, the key is stored in the repo, but you should back it up separately.
Use "borg key export" to export the key, optionally in printable format.
Write down the passphrase. Store both at safe place(s).

root@client:~# borg key export borg@192.168.57.11:/var/backup/ > ~/BORG_KEY
root@client:~# cat ~/BORG_KEY
BORG_KEY cc5ea20e203585c239207118864508e9e9d98ab53c186fb8483d92155d87b856
hqlhbGdvcml0aG2mc2hhMjU2pGRhdGHaAN4MhTeEMOVObnShKBFmSowTWHcfIjtvyx25uZ
evWTI/VsSN8nYs+mNUhp2aYyjygPxpsx6EmGEtRuOFmzTOWFj/568QzHppui8SJkhIzqjE
zXr/SGnhMEFfBmRU/z2p12uaE+owgBgAZQrU3TPxPkgWAUN05zUysWteJZ9EgKXpr/lqA6
HlqDpPFNi2sGjK/52kG0+Q/rTpFysfGQj4DRkShIosBpOpH6CY/mYQkX4WN6vTQLz7S2U1
XeC6veWKNLHNvoch37BjTmlxsTPxZNbdA8CF9cXJXIM0USPQzeKkaGFzaNoAIIFaVFLEqE
dlOM8eWQ9QyvLLxSMRpuZuvCcDFIGBsyrbqml0ZXJhdGlvbnPOAAGGoKRzYWx02gAgN50M
uB3qi3p4TEWe+V3+Mt8FRi7NK9A+AfxWChohlbCndmVyc2lvbgE=
root@client:~#

```
 Теперь создаю первую копию папки /etc
```

root@client:~#borg create --stats --list borg@192.168.57.11:/var/backup/::"etc-{now:%Y-%m-%d_%H:%M:%S}" /etc
Enter passphrase for key ssh://borg@192.168.57.11/var/backup:
A /etc/debian_version
A /etc/default/open-iscsi
A /etc/default/useradd
A /etc/default/grub
A /etc/default/cron
A /etc/default/dbus
A /etc/default/console-setup
A /etc/default/networkd-dispatcher
A /etc/default/irqbalance
A /etc/default/rsync
A /etc/default/mdadm
A /etc/default/locale
A /etc/default/keyboard
A /etc/default/ssh
A /etc/default/ufw
A /etc/default/apport
A /etc/default/cryptdisks
A /etc/default/grub.d/50-cloudimg-settings.cfg
A /etc/default/grub.d/init-select.cfg
d /etc/default/grub.d
A /etc/default/motd-news
A /etc/default/pollinate
d /etc/default

***

A /etc/passwd-
A /etc/subgid
A /etc/shadow
A /etc/mailname
A /etc/passwd
A /etc/ld.so.cache
A /etc/multipath/bindings
d /etc/multipath
d /etc
------------------------------------------------------------------------------
Repository: ssh://borg@192.168.57.11/var/backup
Archive name: etc-2026-12-14_12:00:15
Archive fingerprint: bd04914b43865fec117e280edd0bd5af56a6c8efeb6a0ac488f8dbaa97cc6974
Time (start): Mon, 2026-12-14 12:01:08
Time (end):   Mon, 2026-12-14 12:01:12
Duration: 3.94 seconds
Number of files: 689
Utilization of max. archive size: 0%
------------------------------------------------------------------------------
                       Original size      Compressed size    Deduplicated size
This archive:                2.09 MB            920.21 kB            897.22 kB
All archives:                2.09 MB            919.59 kB            963.40 kB

                       Unique chunks         Total chunks
Chunk index:                     660                  682
------------------------------------------------------------------------------
root@client:~#
root@client:~#
root@client:~# borg list borg@192.168.57.11:/var/backup/
Enter passphrase for key ssh://borg@192.168.57.11/var/backup:
etc-2026-12-14_12:00:15              Mon, 2026-12-14 12:01:08 [bd04914b43865fec117e280edd0bd5af56a6c8efeb6a0ac488f8dbaa97cc6974]
root@client:~#
root@client:~# pwd
/root
root@client:~# borg list borg@192.168.57.11:/var/backup/::etc-2026-12-14_12:00:15 > list_arh
Enter passphrase for key ssh://borg@192.168.57.11/var/backup:
root@client:~# head -n 10 list_arh
drwxr-xr-x root   root          0 Mon, 2026-12-14 11:28:47 etc
-rw-r--r-- root   root         13 Sun, 2021-08-22 17:00:00 etc/debian_version
drwxr-xr-x root   root          0 Wed, 2023-05-10 02:28:27 etc/default
-rw-r--r-- root   root       2691 Wed, 2022-01-19 11:38:12 etc/default/open-iscsi
-rw-r--r-- root   root       1118 Thu, 2021-11-11 15:42:38 etc/default/useradd
-rw-r--r-- root   root       1209 Wed, 2023-05-10 02:28:27 etc/default/grub
-rw-r--r-- root   root        150 Wed, 2021-03-17 23:14:10 etc/default/cron
-rw-r--r-- root   root        297 Mon, 2021-06-28 12:15:25 etc/default/dbus
-rw-r--r-- root   root        284 Wed, 2023-05-10 02:28:22 etc/default/console-setup
-rw-r--r-- root   root        152 Mon, 2021-07-12 10:56:03 etc/default/networkd-dispatcher
root@client:~#
root@client:~#

```
Проверим архив, восстановив /etc/hostname. Восстановление происходит относительно текущего расположения.
После проверки восстановления создаю сервис borg-backup который будет копировать папку /etc, проверять архив, а так же чистить хранилище согласно глубины бэкапа
(глубина должна быть год, хранить можно по последней копии на конец месяца, кроме последних трех.)
```

root@client:~# borg extract borg@192.168.57.11:/var/backup/::etc-2026-12-14_12:00:15 etc/hostname
Enter passphrase for key ssh://borg@192.168.57.11/var/backup:
root@client:~# ls
BORG_KEY  etc  list_arh  snap
root@client:~# ls etc/
hostname
root@client:~#
root@client:~#
root@client:~#
root@client:~#
root@client:~# nano /etc/systemd/system/borg-backup.service
root@client:~# 
root@client:~#
root@client:~# nano /etc/systemd/system/borg-backup.timer
root@client:~#
root@client:~# systemctl enable borg-backup.timer
root@client:~#
root@client:~# systemctl start borg-backup.timer
root@client:~#
```
<img width="891" height="432" alt="image" src="https://github.com/user-attachments/assets/2b8fba4e-710c-4d28-b3c4-479bc12dd7e7" />
<img width="892" height="263" alt="image" src="https://github.com/user-attachments/assets/66cdb287-000d-4884-8e80-fca2c7585143" />

Хотел проверит глубину хранения очистил хранилище, отключил синхронизацию времени и меняя дату запускал копирование,
но, как выяснилось, что для keep работает логический оператор ИЛИ и чтобы увидеть работу всех условий нужно набрать 90+ копий за разные дни.
```
root@client:~/.ssh# borg delete --prefix 'etc' borg@192.168.57.11:/var/backup
Enter passphrase for key ssh://borg@192.168.57.11/var/backup:
root@client:~# timedatectl set-ntp no
root@client:~# date -s '20260531'
Sun May 31 00:00:00 UTC 2026
root@client:~# systemctl start borg-backup.service
root@client:~# borg list borg@192.168.57.11:/var/backup
Enter passphrase for key ssh://borg@192.168.57.11/var/backup:
etc-2026-05-20_00:10:38              Wed, 2026-05-20 00:10:39 [399d56d8f07eb5de716cf985885941896ed35d2b3d8725a4e14419a1ed24133d]
etc-2026-05-31_00:00:04              Sun, 2026-05-31 00:00:05 [8e97aa456f93b466097fdad080ea74df8f57f9ea6cf8a935f9d7c18c4162c9d0]
root@client:~# date -s '20260611'
Thu Jun 11 00:00:00 UTC 2026
root@client:~# systemctl start borg-backup.service
root@client:~# date -s '20260630'
Tue Jun 30 00:00:00 UTC 2026
root@client:~# systemctl start borg-backup.service
root@client:~# borg list borg@192.168.57.11:/var/backup
Enter passphrase for key ssh://borg@192.168.57.11/var/backup:
etc-2026-05-20_00:10:38              Wed, 2026-05-20 00:10:39 [399d56d8f07eb5de716cf985885941896ed35d2b3d8725a4e14419a1ed24133d]
etc-2026-05-31_00:00:04              Sun, 2026-05-31 00:00:05 [8e97aa456f93b466097fdad080ea74df8f57f9ea6cf8a935f9d7c18c4162c9d0]
etc-2026-06-11_00:00:04              Thu, 2026-06-11 00:00:05 [2cf5f7e78f11f6539eb6f2c28083937c8df8b5ac98803027eec1c0a35216dbec]
etc-2026-06-30_00:00:02              Tue, 2026-06-30 00:00:03 [804fb84bae21fbd5acbed799d26fa5819a23fb7e582a91182268bac0491ce253]
root@client:~# date -s '20260731'
Fri Jul 31 00:00:00 UTC 2026
root@client:~# systemctl start borg-backup.service
root@client:~# date -s '20260830'
Sun Aug 30 00:00:00 UTC 2026
root@client:~# systemctl start borg-backup.service
root@client:~# date -s '20260831'
Mon Aug 31 00:00:00 UTC 2026
root@client:~# systemctl start borg-backup.service
root@client:~# date -s '20260930'
Wed Sep 30 00:00:00 UTC 2026
root@client:~# systemctl start borg-backup.service
root@client:~# date -s '20261031'
Sat Oct 31 00:00:00 UTC 2026
root@client:~# systemctl start borg-backup.service
root@client:~# date -s '20261130'
Mon Nov 30 00:00:00 UTC 2026
root@client:~# systemctl start borg-backup.service
root@client:~# date -s '20261210'
Thu Dec 10 00:00:00 UTC 2026
root@client:~# systemctl start borg-backup.service
root@client:~# date -s '20261211'
Fri Dec 11 00:00:00 UTC 2026
root@client:~# systemctl start borg-backup.service
root@client:~# date -s '20261215'
Tue Dec 15 00:00:00 UTC 2026
root@client:~# systemctl start borg-backup.service
root@client:~# borg list borg@192.168.57.11:/var/backup
Enter passphrase for key ssh://borg@192.168.57.11/var/backup:
etc-2026-05-20_00:10:38              Wed, 2026-05-20 00:10:39 [399d56d8f07eb5de716cf985885941896ed35d2b3d8725a4e14419a1ed24133d]
etc-2026-05-31_00:00:04              Sun, 2026-05-31 00:00:05 [8e97aa456f93b466097fdad080ea74df8f57f9ea6cf8a935f9d7c18c4162c9d0]
etc-2026-06-11_00:00:04              Thu, 2026-06-11 00:00:05 [2cf5f7e78f11f6539eb6f2c28083937c8df8b5ac98803027eec1c0a35216dbec]
etc-2026-06-30_00:00:02              Tue, 2026-06-30 00:00:03 [804fb84bae21fbd5acbed799d26fa5819a23fb7e582a91182268bac0491ce253]
etc-2026-07-31_00:00:02              Fri, 2026-07-31 00:00:03 [b1c954e9d9d09f24a7f76816b15620e515256337deddda039b270cd54564072f]
etc-2026-08-30_00:00:10              Sun, 2026-08-30 00:00:10 [296b2743ea619a1bae576dc3b09b1b05f5bab54d18005f8c0a2d8f96aa68d4b4]
etc-2026-08-31_00:00:02              Mon, 2026-08-31 00:00:03 [1a05e76edc8c27ebe2843a4ffc920ea1e3754bf68d1b69b8a3d32d9ca27475f7]
etc-2026-09-30_00:00:02              Wed, 2026-09-30 00:00:03 [92330a6d1940f943e0a9555ab158875ac8050a1887bdc879ac0226d645296942]
etc-2026-10-31_00:00:01              Sat, 2026-10-31 00:00:02 [ceca32b0bfbbdde0629b0155beec766d51668d6acee08c377cb165662eb49027]
etc-2026-11-30_00:00:01              Mon, 2026-11-30 00:00:02 [ec707b978f7243a9aba629f45d5ec6f99c4d6dfae9337e78ff71e2d4ec4b0eec]
etc-2026-12-10_00:00:02              Thu, 2026-12-10 00:00:02 [02157f31a189dd784363a6c75cf67cdddec19417106e29ab1ac93c8bdce5f282]
etc-2026-12-11_00:00:01              Fri, 2026-12-11 00:00:02 [d0fc989ff2931013e8da972489948de7c7b2108d6f5db916aecc6be8522ae379]
etc-2026-12-15_00:00:01              Tue, 2026-12-15 00:00:03 [7ec93eac9b2b5539806022a94dd6cfe70252fc7be377a509f7ef1aa3ed3aa422]
root@client:~# date
Tue Dec 15 00:01:01 UTC 2026
root@client:~# borg list borg@192.168.57.11:/var/backup
Enter passphrase for key ssh://borg@192.168.57.11/var/backup:
etc-2026-05-20_00:10:38              Wed, 2026-05-20 00:10:39 [399d56d8f07eb5de716cf985885941896ed35d2b3d8725a4e14419a1ed24133d]
etc-2026-05-31_00:00:04              Sun, 2026-05-31 00:00:05 [8e97aa456f93b466097fdad080ea74df8f57f9ea6cf8a935f9d7c18c4162c9d0]
etc-2026-06-11_00:00:04              Thu, 2026-06-11 00:00:05 [2cf5f7e78f11f6539eb6f2c28083937c8df8b5ac98803027eec1c0a35216dbec]
etc-2026-06-30_00:00:02              Tue, 2026-06-30 00:00:03 [804fb84bae21fbd5acbed799d26fa5819a23fb7e582a91182268bac0491ce253]
etc-2026-07-31_00:00:02              Fri, 2026-07-31 00:00:03 [b1c954e9d9d09f24a7f76816b15620e515256337deddda039b270cd54564072f]
etc-2026-08-30_00:00:10              Sun, 2026-08-30 00:00:10 [296b2743ea619a1bae576dc3b09b1b05f5bab54d18005f8c0a2d8f96aa68d4b4]
etc-2026-08-31_00:00:02              Mon, 2026-08-31 00:00:03 [1a05e76edc8c27ebe2843a4ffc920ea1e3754bf68d1b69b8a3d32d9ca27475f7]
etc-2026-09-30_00:00:02              Wed, 2026-09-30 00:00:03 [92330a6d1940f943e0a9555ab158875ac8050a1887bdc879ac0226d645296942]
etc-2026-10-31_00:00:01              Sat, 2026-10-31 00:00:02 [ceca32b0bfbbdde0629b0155beec766d51668d6acee08c377cb165662eb49027]
etc-2026-11-30_00:00:01              Mon, 2026-11-30 00:00:02 [ec707b978f7243a9aba629f45d5ec6f99c4d6dfae9337e78ff71e2d4ec4b0eec]
etc-2026-12-10_00:00:02              Thu, 2026-12-10 00:00:02 [02157f31a189dd784363a6c75cf67cdddec19417106e29ab1ac93c8bdce5f282]
etc-2026-12-11_00:00:01              Fri, 2026-12-11 00:00:02 [d0fc989ff2931013e8da972489948de7c7b2108d6f5db916aecc6be8522ae379]
etc-2026-12-15_00:00:01              Tue, 2026-12-15 00:00:03 [7ec93eac9b2b5539806022a94dd6cfe70252fc7be377a509f7ef1aa3ed3aa422]
root@client:~# borg list borg@192.168.57.11:/var/backup
Enter passphrase for key ssh://borg@192.168.57.11/var/backup:
etc-2026-05-20_00:10:38              Wed, 2026-05-20 00:10:39 [399d56d8f07eb5de716cf985885941896ed35d2b3d8725a4e14419a1ed24133d]
etc-2026-05-31_00:00:04              Sun, 2026-05-31 00:00:05 [8e97aa456f93b466097fdad080ea74df8f57f9ea6cf8a935f9d7c18c4162c9d0]
etc-2026-06-11_00:00:04              Thu, 2026-06-11 00:00:05 [2cf5f7e78f11f6539eb6f2c28083937c8df8b5ac98803027eec1c0a35216dbec]
etc-2026-06-30_00:00:02              Tue, 2026-06-30 00:00:03 [804fb84bae21fbd5acbed799d26fa5819a23fb7e582a91182268bac0491ce253]
etc-2026-07-31_00:00:02              Fri, 2026-07-31 00:00:03 [b1c954e9d9d09f24a7f76816b15620e515256337deddda039b270cd54564072f]
etc-2026-08-30_00:00:10              Sun, 2026-08-30 00:00:10 [296b2743ea619a1bae576dc3b09b1b05f5bab54d18005f8c0a2d8f96aa68d4b4]
etc-2026-08-31_00:00:02              Mon, 2026-08-31 00:00:03 [1a05e76edc8c27ebe2843a4ffc920ea1e3754bf68d1b69b8a3d32d9ca27475f7]
etc-2026-09-30_00:00:02              Wed, 2026-09-30 00:00:03 [92330a6d1940f943e0a9555ab158875ac8050a1887bdc879ac0226d645296942]
etc-2026-10-31_00:00:01              Sat, 2026-10-31 00:00:02 [ceca32b0bfbbdde0629b0155beec766d51668d6acee08c377cb165662eb49027]
etc-2026-11-30_00:00:01              Mon, 2026-11-30 00:00:02 [ec707b978f7243a9aba629f45d5ec6f99c4d6dfae9337e78ff71e2d4ec4b0eec]
etc-2026-12-10_00:00:02              Thu, 2026-12-10 00:00:02 [02157f31a189dd784363a6c75cf67cdddec19417106e29ab1ac93c8bdce5f282]
etc-2026-12-11_00:00:01              Fri, 2026-12-11 00:00:02 [d0fc989ff2931013e8da972489948de7c7b2108d6f5db916aecc6be8522ae379]
etc-2026-12-15_00:00:01              Tue, 2026-12-15 00:00:03 [7ec93eac9b2b5539806022a94dd6cfe70252fc7be377a509f7ef1aa3ed3aa422]
root@client:~# borg list borg@192.168.57.11:/var/backup
Enter passphrase for key ssh://borg@192.168.57.11/var/backup:
etc-2026-05-20_00:10:38              Wed, 2026-05-20 00:10:39 [399d56d8f07eb5de716cf985885941896ed35d2b3d8725a4e14419a1ed24133d]
etc-2026-05-31_00:00:04              Sun, 2026-05-31 00:00:05 [8e97aa456f93b466097fdad080ea74df8f57f9ea6cf8a935f9d7c18c4162c9d0]
etc-2026-06-11_00:00:04              Thu, 2026-06-11 00:00:05 [2cf5f7e78f11f6539eb6f2c28083937c8df8b5ac98803027eec1c0a35216dbec]
etc-2026-06-30_00:00:02              Tue, 2026-06-30 00:00:03 [804fb84bae21fbd5acbed799d26fa5819a23fb7e582a91182268bac0491ce253]
etc-2026-07-31_00:00:02              Fri, 2026-07-31 00:00:03 [b1c954e9d9d09f24a7f76816b15620e515256337deddda039b270cd54564072f]
etc-2026-08-30_00:00:10              Sun, 2026-08-30 00:00:10 [296b2743ea619a1bae576dc3b09b1b05f5bab54d18005f8c0a2d8f96aa68d4b4]
etc-2026-08-31_00:00:02              Mon, 2026-08-31 00:00:03 [1a05e76edc8c27ebe2843a4ffc920ea1e3754bf68d1b69b8a3d32d9ca27475f7]
etc-2026-09-30_00:00:02              Wed, 2026-09-30 00:00:03 [92330a6d1940f943e0a9555ab158875ac8050a1887bdc879ac0226d645296942]
etc-2026-10-31_00:00:01              Sat, 2026-10-31 00:00:02 [ceca32b0bfbbdde0629b0155beec766d51668d6acee08c377cb165662eb49027]
etc-2026-11-30_00:00:01              Mon, 2026-11-30 00:00:02 [ec707b978f7243a9aba629f45d5ec6f99c4d6dfae9337e78ff71e2d4ec4b0eec]
etc-2026-12-10_00:00:02              Thu, 2026-12-10 00:00:02 [02157f31a189dd784363a6c75cf67cdddec19417106e29ab1ac93c8bdce5f282]
etc-2026-12-11_00:00:01              Fri, 2026-12-11 00:00:02 [d0fc989ff2931013e8da972489948de7c7b2108d6f5db916aecc6be8522ae379]
etc-2026-12-15_00:00:01              Tue, 2026-12-15 00:00:03 [7ec93eac9b2b5539806022a94dd6cfe70252fc7be377a509f7ef1aa3ed3aa422]
root@client:~#
root@client:~#
root@client:~# borg prune --list --dry-run borg@192.168.57.11:/var/backup/ --keep-daily 90 --keep-monthly 12

Enter passphrase for key ssh://borg@192.168.57.11/var/backup:
Keeping archive (rule: daily #1):        etc-2026-12-15_00:00:01              Tue, 2026-12-15 00:00:03 [7ec93eac9b2b5539806022a94dd6cfe70252fc7be377a509f7ef1aa3ed3aa422]
Keeping archive (rule: daily #2):        etc-2026-12-11_00:00:01              Fri, 2026-12-11 00:00:02 [d0fc989ff2931013e8da972489948de7c7b2108d6f5db916aecc6be8522ae379]
Keeping archive (rule: daily #3):        etc-2026-12-10_00:00:02              Thu, 2026-12-10 00:00:02 [02157f31a189dd784363a6c75cf67cdddec19417106e29ab1ac93c8bdce5f282]
Keeping archive (rule: daily #4):        etc-2026-11-30_00:00:01              Mon, 2026-11-30 00:00:02 [ec707b978f7243a9aba629f45d5ec6f99c4d6dfae9337e78ff71e2d4ec4b0eec]
Keeping archive (rule: daily #5):        etc-2026-10-31_00:00:01              Sat, 2026-10-31 00:00:02 [ceca32b0bfbbdde0629b0155beec766d51668d6acee08c377cb165662eb49027]
Keeping archive (rule: daily #6):        etc-2026-09-30_00:00:02              Wed, 2026-09-30 00:00:03 [92330a6d1940f943e0a9555ab158875ac8050a1887bdc879ac0226d645296942]
Keeping archive (rule: daily #7):        etc-2026-08-31_00:00:02              Mon, 2026-08-31 00:00:03 [1a05e76edc8c27ebe2843a4ffc920ea1e3754bf68d1b69b8a3d32d9ca27475f7]
Keeping archive (rule: daily #8):        etc-2026-08-30_00:00:10              Sun, 2026-08-30 00:00:10 [296b2743ea619a1bae576dc3b09b1b05f5bab54d18005f8c0a2d8f96aa68d4b4]
Keeping archive (rule: daily #9):        etc-2026-07-31_00:00:02              Fri, 2026-07-31 00:00:03 [b1c954e9d9d09f24a7f76816b15620e515256337deddda039b270cd54564072f]
Keeping archive (rule: daily #10):       etc-2026-06-30_00:00:02              Tue, 2026-06-30 00:00:03 [804fb84bae21fbd5acbed799d26fa5819a23fb7e582a91182268bac0491ce253]
Keeping archive (rule: daily #11):       etc-2026-06-11_00:00:04              Thu, 2026-06-11 00:00:05 [2cf5f7e78f11f6539eb6f2c28083937c8df8b5ac98803027eec1c0a35216dbec]
Keeping archive (rule: daily #12):       etc-2026-05-31_00:00:04              Sun, 2026-05-31 00:00:05 [8e97aa456f93b466097fdad080ea74df8f57f9ea6cf8a935f9d7c18c4162c9d0]
Keeping archive (rule: daily #13):       etc-2026-05-20_00:10:38              Wed, 2026-05-20 00:10:39 [399d56d8f07eb5de716cf985885941896ed35d2b3d8725a4e14419a1ed24133d]
root@client:~#
root@client:~# date
Tue Dec 15 00:14:47 UTC 2026
root@client:~# borg prune --list --dry-run borg@192.168.57.11:/var/backup/ --keep-daily 90 --keep-monthly 12 --keep-yearly 1
Enter passphrase for key ssh://borg@192.168.57.11/var/backup:
Keeping archive (rule: daily #1):        etc-2026-12-15_00:00:01              Tue, 2026-12-15 00:00:03 [7ec93eac9b2b5539806022a94dd6cfe70252fc7be377a509f7ef1aa3ed3aa422]
Keeping archive (rule: daily #2):        etc-2026-12-11_00:00:01              Fri, 2026-12-11 00:00:02 [d0fc989ff2931013e8da972489948de7c7b2108d6f5db916aecc6be8522ae379]
Keeping archive (rule: daily #3):        etc-2026-12-10_00:00:02              Thu, 2026-12-10 00:00:02 [02157f31a189dd784363a6c75cf67cdddec19417106e29ab1ac93c8bdce5f282]
Keeping archive (rule: daily #4):        etc-2026-11-30_00:00:01              Mon, 2026-11-30 00:00:02 [ec707b978f7243a9aba629f45d5ec6f99c4d6dfae9337e78ff71e2d4ec4b0eec]
Keeping archive (rule: daily #5):        etc-2026-10-31_00:00:01              Sat, 2026-10-31 00:00:02 [ceca32b0bfbbdde0629b0155beec766d51668d6acee08c377cb165662eb49027]
Keeping archive (rule: daily #6):        etc-2026-09-30_00:00:02              Wed, 2026-09-30 00:00:03 [92330a6d1940f943e0a9555ab158875ac8050a1887bdc879ac0226d645296942]
Keeping archive (rule: daily #7):        etc-2026-08-31_00:00:02              Mon, 2026-08-31 00:00:03 [1a05e76edc8c27ebe2843a4ffc920ea1e3754bf68d1b69b8a3d32d9ca27475f7]
Keeping archive (rule: daily #8):        etc-2026-08-30_00:00:10              Sun, 2026-08-30 00:00:10 [296b2743ea619a1bae576dc3b09b1b05f5bab54d18005f8c0a2d8f96aa68d4b4]
Keeping archive (rule: daily #9):        etc-2026-07-31_00:00:02              Fri, 2026-07-31 00:00:03 [b1c954e9d9d09f24a7f76816b15620e515256337deddda039b270cd54564072f]
Keeping archive (rule: daily #10):       etc-2026-06-30_00:00:02              Tue, 2026-06-30 00:00:03 [804fb84bae21fbd5acbed799d26fa5819a23fb7e582a91182268bac0491ce253]
Keeping archive (rule: daily #11):       etc-2026-06-11_00:00:04              Thu, 2026-06-11 00:00:05 [2cf5f7e78f11f6539eb6f2c28083937c8df8b5ac98803027eec1c0a35216dbec]
Keeping archive (rule: daily #12):       etc-2026-05-31_00:00:04              Sun, 2026-05-31 00:00:05 [8e97aa456f93b466097fdad080ea74df8f57f9ea6cf8a935f9d7c18c4162c9d0]
Keeping archive (rule: daily #13):       etc-2026-05-20_00:10:38              Wed, 2026-05-20 00:10:39 [399d56d8f07eb5de716cf985885941896ed35d2b3d8725a4e14419a1ed24133d]
root@client:~#
root@client:~#
root@client:~# borg prune --list --dry-run borg@192.168.57.11:/var/backup/ --keep-monthly 12 --keep-yearly 1
Enter passphrase for key ssh://borg@192.168.57.11/var/backup:
Keeping archive (rule: monthly #1):      etc-2026-12-15_00:00:01              Tue, 2026-12-15 00:00:03 [7ec93eac9b2b5539806022a94dd6cfe70252fc7be377a509f7ef1aa3ed3aa422]
Would prune:                             etc-2026-12-11_00:00:01              Fri, 2026-12-11 00:00:02 [d0fc989ff2931013e8da972489948de7c7b2108d6f5db916aecc6be8522ae379]
Would prune:                             etc-2026-12-10_00:00:02              Thu, 2026-12-10 00:00:02 [02157f31a189dd784363a6c75cf67cdddec19417106e29ab1ac93c8bdce5f282]
Keeping archive (rule: monthly #2):      etc-2026-11-30_00:00:01              Mon, 2026-11-30 00:00:02 [ec707b978f7243a9aba629f45d5ec6f99c4d6dfae9337e78ff71e2d4ec4b0eec]
Keeping archive (rule: monthly #3):      etc-2026-10-31_00:00:01              Sat, 2026-10-31 00:00:02 [ceca32b0bfbbdde0629b0155beec766d51668d6acee08c377cb165662eb49027]
Keeping archive (rule: monthly #4):      etc-2026-09-30_00:00:02              Wed, 2026-09-30 00:00:03 [92330a6d1940f943e0a9555ab158875ac8050a1887bdc879ac0226d645296942]
Keeping archive (rule: monthly #5):      etc-2026-08-31_00:00:02              Mon, 2026-08-31 00:00:03 [1a05e76edc8c27ebe2843a4ffc920ea1e3754bf68d1b69b8a3d32d9ca27475f7]
Would prune:                             etc-2026-08-30_00:00:10              Sun, 2026-08-30 00:00:10 [296b2743ea619a1bae576dc3b09b1b05f5bab54d18005f8c0a2d8f96aa68d4b4]
Keeping archive (rule: monthly #6):      etc-2026-07-31_00:00:02              Fri, 2026-07-31 00:00:03 [b1c954e9d9d09f24a7f76816b15620e515256337deddda039b270cd54564072f]
Keeping archive (rule: monthly #7):      etc-2026-06-30_00:00:02              Tue, 2026-06-30 00:00:03 [804fb84bae21fbd5acbed799d26fa5819a23fb7e582a91182268bac0491ce253]
Would prune:                             etc-2026-06-11_00:00:04              Thu, 2026-06-11 00:00:05 [2cf5f7e78f11f6539eb6f2c28083937c8df8b5ac98803027eec1c0a35216dbec]
Keeping archive (rule: monthly #8):      etc-2026-05-31_00:00:04              Sun, 2026-05-31 00:00:05 [8e97aa456f93b466097fdad080ea74df8f57f9ea6cf8a935f9d7c18c4162c9d0]
Keeping archive (rule: monthly[oldest] #9): etc-2026-05-20_00:10:38              Wed, 2026-05-20 00:10:39 [399d56d8f07eb5de716cf985885941896ed35d2b3d8725a4e14419a1ed24133d]root@client:~#
root@client:~# timedatectl set-ntp yes
root@client:~# date
Tue Dec 15 18:41:45 UTC 2026
root@client:~#
```
