# lesson_27
ДЗ. Основы сбора и хранения логов

# Домашнее задание
Настраиваем бэкапы

# Исполнитель
Павел Смирнов

# Цель
Настроить бэкапы.
Настроить стенд Vagrant с двумя виртуальными машинами: backup и client.
Настроить удаленный бекап каталога /etc c сервера client при помощи borgbackup. Резервные копии должны соответствовать следующим критериям:
директория для резервных копий /var/backup. Это должна быть отдельная точка монтирования. В данном случае для демонстрации размер не принципиален, достаточно будет и 2GB;
репозиторий дле резервных копий должен быть зашифрован ключом или паролем - на ваше усмотрение;
имя бекапа должно содержать информацию о времени снятия бекапа;
глубина бекапа должна быть год, хранить можно по последней копии на конец месяца, кроме последних трех.
Последние три месяца должны содержать копии на каждый день. Т.е. должна быть правильно настроена политика удаления старых бэкапов;
резервная копия снимается каждые 5 минут. Такой частый запуск в целях демонстрации;
написан скрипт для снятия резервных копий. Скрипт запускается из соответствующей Cron джобы, либо systemd timer-а - на ваше усмотрение;
настроено логирование процесса бекапа. Для упрощения можно весь вывод перенаправлять в logger с соответствующим тегом. Если настроите не в syslog, то обязательна ротация логов.

Запустите стенд на 30 минут.

Убедитесь что резервные копии снимаются.
# Среда выполнения
  VirtualBox 7.0.10, Vagrant 2.4.9, хост Windows-10, ВМ - Ubuntu 22.04,
  ВМ1 - backup - 192.168.57.11, ВМ2 - client - 192.168.57.12

  Так как vargant запускает машины под Win10 настройка через ansible будет происходить с третьего сервера-absible (srv2 192.168.57.5, ansible 2.16.3)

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
Теперь настраиваем client

```

Microsoft Windows [Version 10.0.19045.6456]
(c) Корпорация Майкрософт (Microsoft Corporation). Все права защищены.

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


Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


The list of available updates is more than a week old.
To check for new updates run: sudo apt update
New release '24.04.5 LTS' available.
Run 'do-release-upgrade' to upgrade to it.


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


Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


The list of available updates is more than a week old.
To check for new updates run: sudo apt update
New release '24.04.5 LTS' available.
Run 'do-release-upgrade' to upgrade to it.


vagrant@client:~$ sudo -i
root@client:~# apt update
Get:1 http://security.ubuntu.com/ubuntu jammy-security InRelease [129 kB]
Hit:2 http://archive.ubuntu.com/ubuntu jammy InRelease
Get:3 http://archive.ubuntu.com/ubuntu jammy-updates InRelease [128 kB]
Get:4 http://archive.ubuntu.com/ubuntu jammy-backports InRelease [127 kB]
Get:5 http://archive.ubuntu.com/ubuntu jammy/universe amd64 Packages [14.1 MB]
Get:6 http://security.ubuntu.com/ubuntu jammy-security/main amd64 Packages [3831 kB]
Get:7 http://security.ubuntu.com/ubuntu jammy-security/main Translation-en [533 kB]
Get:8 http://security.ubuntu.com/ubuntu jammy-security/main amd64 c-n-f Metadata [14.7 kB]
Get:9 http://security.ubuntu.com/ubuntu jammy-security/restricted amd64 Packages [6800 kB]
Get:10 http://archive.ubuntu.com/ubuntu jammy/universe Translation-en [5652 kB]
Get:11 http://security.ubuntu.com/ubuntu jammy-security/restricted Translation-en [1303 kB]
Get:12 http://security.ubuntu.com/ubuntu jammy-security/restricted amd64 c-n-f Metadata [600 B]
Get:13 http://security.ubuntu.com/ubuntu jammy-security/universe amd64 Packages [1097 kB]
Get:14 http://security.ubuntu.com/ubuntu jammy-security/universe Translation-en [254 kB]
Get:15 http://archive.ubuntu.com/ubuntu jammy/universe amd64 c-n-f Metadata [286 kB]
Get:16 http://archive.ubuntu.com/ubuntu jammy/multiverse amd64 Packages [217 kB]
Get:17 http://security.ubuntu.com/ubuntu jammy-security/universe amd64 c-n-f Metadata [23.2 kB]
Get:18 http://archive.ubuntu.com/ubuntu jammy/multiverse Translation-en [112 kB]
Get:19 http://security.ubuntu.com/ubuntu jammy-security/multiverse amd64 Packages [88.5 kB]
Get:20 http://archive.ubuntu.com/ubuntu jammy/multiverse amd64 c-n-f Metadata [8372 B]
Get:21 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 Packages [4089 kB]
Get:22 http://security.ubuntu.com/ubuntu jammy-security/multiverse Translation-en [13.9 kB]
Get:23 http://security.ubuntu.com/ubuntu jammy-security/multiverse amd64 c-n-f Metadata [544 B]
Get:24 http://archive.ubuntu.com/ubuntu jammy-updates/main Translation-en [597 kB]
Get:25 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 c-n-f Metadata [20.1 kB]
Get:26 http://archive.ubuntu.com/ubuntu jammy-updates/restricted amd64 Packages [7045 kB]
Get:27 http://archive.ubuntu.com/ubuntu jammy-updates/restricted Translation-en [1349 kB]
Get:28 http://archive.ubuntu.com/ubuntu jammy-updates/restricted amd64 c-n-f Metadata [584 B]
Get:29 http://archive.ubuntu.com/ubuntu jammy-updates/universe amd64 Packages [1328 kB]
Get:30 http://archive.ubuntu.com/ubuntu jammy-updates/universe Translation-en [341 kB]
Get:31 http://archive.ubuntu.com/ubuntu jammy-updates/universe amd64 c-n-f Metadata [30.8 kB]
Get:32 http://archive.ubuntu.com/ubuntu jammy-updates/multiverse amd64 Packages [86.3 kB]
Get:33 http://archive.ubuntu.com/ubuntu jammy-updates/multiverse Translation-en [16.4 kB]
Get:34 http://archive.ubuntu.com/ubuntu jammy-updates/multiverse amd64 c-n-f Metadata [756 B]
Get:35 http://archive.ubuntu.com/ubuntu jammy-backports/main amd64 Packages [70.2 kB]
Get:36 http://archive.ubuntu.com/ubuntu jammy-backports/main Translation-en [11.4 kB]
Get:37 http://archive.ubuntu.com/ubuntu jammy-backports/main amd64 c-n-f Metadata [412 B]
Get:38 http://archive.ubuntu.com/ubuntu jammy-backports/restricted amd64 c-n-f Metadata [116 B]
Get:39 http://archive.ubuntu.com/ubuntu jammy-backports/universe amd64 Packages [30.8 kB]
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
0 upgraded, 11 newly installed, 0 to remove and 323 not upgraded.
Need to get 1743 kB of archives.
After this operation, 7208 kB of additional disk space will be used.
Do you want to continue? [Y/n] Y
Get:1 http://archive.ubuntu.com/ubuntu jammy/main amd64 python3-msgpack amd64 1.0.3-1build1 [67.8 kB]
Get:2 http://archive.ubuntu.com/ubuntu jammy/main amd64 python3-packaging all 21.3-1 [30.7 kB]
Get:3 http://archive.ubuntu.com/ubuntu jammy-updates/universe amd64 borgbackup amd64 1.2.0-1ubuntu1.22.04.1 [792 kB]
Get:4 http://archive.ubuntu.com/ubuntu jammy/universe amd64 libfuse2 amd64 2.9.9-5ubuntu3 [90.3 kB]
Get:5 http://archive.ubuntu.com/ubuntu jammy/universe amd64 python3-async-generator all 1.10-3 [17.5 kB]
Get:6 http://archive.ubuntu.com/ubuntu jammy/universe amd64 python3-llfuse amd64 1.3.8+dfsg-2build1 [291 kB]
Get:7 http://archive.ubuntu.com/ubuntu jammy/universe amd64 python3-outcome all 1.1.0-1 [5820 B]
Get:8 http://archive.ubuntu.com/ubuntu jammy/universe amd64 python3-sniffio all 1.2.0-1 [6438 B]
Get:9 http://archive.ubuntu.com/ubuntu jammy/main amd64 python3-sortedcontainers all 2.1.0-2 [27.3 kB]
Get:10 http://archive.ubuntu.com/ubuntu jammy/universe amd64 python3-trio all 0.19.0-1 [238 kB]
Get:11 http://archive.ubuntu.com/ubuntu jammy/universe amd64 python3-pyfuse3 amd64 3.2.0-3build1 [176 kB]
Fetched 1743 kB in 2s (972 kB/s)
Selecting previously unselected package python3-msgpack.
(Reading database ... 63881 files and directories currently installed.)
Preparing to unpack .../00-python3-msgpack_1.0.3-1build1_amd64.deb ...
Unpacking python3-msgpack (1.0.3-1build1) ...
Selecting previously unselected package python3-packaging.
Preparing to unpack .../01-python3-packaging_21.3-1_all.deb ...
Unpacking python3-packaging (21.3-1) ...
Selecting previously unselected package borgbackup.
Preparing to unpack .../02-borgbackup_1.2.0-1ubuntu1.22.04.1_amd64.deb ...
Unpacking borgbackup (1.2.0-1ubuntu1.22.04.1) ...
Selecting previously unselected package libfuse2:amd64.
Preparing to unpack .../03-libfuse2_2.9.9-5ubuntu3_amd64.deb ...
Unpacking libfuse2:amd64 (2.9.9-5ubuntu3) ...
Selecting previously unselected package python3-async-generator.
Preparing to unpack .../04-python3-async-generator_1.10-3_all.deb ...
Unpacking python3-async-generator (1.10-3) ...
Selecting previously unselected package python3-llfuse:amd64.
Preparing to unpack .../05-python3-llfuse_1.3.8+dfsg-2build1_amd64.deb ...
Unpacking python3-llfuse:amd64 (1.3.8+dfsg-2build1) ...
Selecting previously unselected package python3-outcome.
Preparing to unpack .../06-python3-outcome_1.1.0-1_all.deb ...
Unpacking python3-outcome (1.1.0-1) ...
Selecting previously unselected package python3-sniffio.
Preparing to unpack .../07-python3-sniffio_1.2.0-1_all.deb ...
Unpacking python3-sniffio (1.2.0-1) ...
Selecting previously unselected package python3-sortedcontainers.
Preparing to unpack .../08-python3-sortedcontainers_2.1.0-2_all.deb ...
Unpacking python3-sortedcontainers (2.1.0-2) ...
Selecting previously unselected package python3-trio.
Preparing to unpack .../09-python3-trio_0.19.0-1_all.deb ...
Unpacking python3-trio (0.19.0-1) ...
Selecting previously unselected package python3-pyfuse3.
Preparing to unpack .../10-python3-pyfuse3_3.2.0-3build1_amd64.deb ...
Unpacking python3-pyfuse3 (3.2.0-3build1) ...
Setting up python3-sniffio (1.2.0-1) ...
Setting up python3-outcome (1.1.0-1) ...
Setting up python3-async-generator (1.10-3) ...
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
root@client:~#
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
A /etc/dpkg/origins/debian
A /etc/dpkg/origins/ubuntu
s /etc/dpkg/origins/default
d /etc/dpkg/origins
A /etc/dpkg/dpkg.cfg
A /etc/dpkg/dpkg.cfg.d/needrestart
d /etc/dpkg/dpkg.cfg.d
d /etc/dpkg
A /etc/host.conf
A /etc/legal
A /etc/profile.d/01-locale-fix.sh
A /etc/profile.d/gawk.csh
A /etc/profile.d/gawk.sh
A /etc/profile.d/bash_completion.sh
A /etc/profile.d/Z97-byobu.sh
A /etc/profile.d/apps-bin-path.sh
A /etc/profile.d/Z99-cloud-locale-test.sh
A /etc/profile.d/Z99-cloudinit-warnings.sh
d /etc/profile.d
A /etc/skel/.bash_logout
A /etc/skel/.bashrc
A /etc/skel/.profile
d /etc/skel
A /etc/update-motd.d/00-header
A /etc/update-motd.d/10-help-text
A /etc/update-motd.d/50-motd-news
A /etc/update-motd.d/91-contract-ua-esm-status
A /etc/update-motd.d/91-release-upgrade
A /etc/update-motd.d/90-updates-available
A /etc/update-motd.d/95-hwe-eol
A /etc/update-motd.d/98-fsck-at-reboot
A /etc/update-motd.d/98-reboot-required
s /etc/update-motd.d/50-landscape-sysinfo
A /etc/update-motd.d/97-overlayroot
A /etc/update-motd.d/92-unattended-upgrades
d /etc/update-motd.d
A /etc/profile
A /etc/networks
d /etc/opt
A /etc/hosts
A /etc/bash.bashrc
A /etc/kernel-img.conf
A /etc/deluser.conf
A /etc/apt/sources.list
A /etc/apt/apt.conf.d/70debconf
A /etc/apt/apt.conf.d/01-vendor-ubuntu
A /etc/apt/apt.conf.d/01autoremove
A /etc/apt/apt.conf.d/20apt-esm-hook.conf
A /etc/apt/apt.conf.d/50unattended-upgrades
A /etc/apt/apt.conf.d/10periodic
A /etc/apt/apt.conf.d/15update-stamp
A /etc/apt/apt.conf.d/20archive
A /etc/apt/apt.conf.d/99update-notifier
A /etc/apt/apt.conf.d/50command-not-found
A /etc/apt/apt.conf.d/20auto-upgrades
A /etc/apt/apt.conf.d/99needrestart
A /etc/apt/apt.conf.d/20packagekit
A /etc/apt/apt.conf.d/20snapd.conf
d /etc/apt/apt.conf.d
d /etc/apt/auth.conf.d
d /etc/apt/keyrings
d /etc/apt/preferences.d
d /etc/apt/sources.list.d
A /etc/apt/trusted.gpg.d/ubuntu-keyring-2012-cdimage.gpg
A /etc/apt/trusted.gpg.d/ubuntu-keyring-2018-archive.gpg
d /etc/apt/trusted.gpg.d
d /etc/apt
A /etc/debconf.conf
A /etc/locale.gen
s /etc/alternatives/vi
A /etc/alternatives/README
s /etc/alternatives/view
s /etc/alternatives/view.1.gz
s /etc/alternatives/which
s /etc/alternatives/which.1.gz
s /etc/alternatives/which.de1.gz
s /etc/alternatives/which.es1.gz
s /etc/alternatives/which.fr1.gz
s /etc/alternatives/which.it1.gz
s /etc/alternatives/which.ja1.gz
s /etc/alternatives/which.pl1.gz
s /etc/alternatives/which.sl1.gz
s /etc/alternatives/builtins.7.gz
s /etc/alternatives/view.da.1.gz
s /etc/alternatives/rmt
s /etc/alternatives/rmt.8.gz
s /etc/alternatives/view.de.1.gz
s /etc/alternatives/view.fr.1.gz
s /etc/alternatives/view.it.1.gz
s /etc/alternatives/view.ja.1.gz
s /etc/alternatives/view.pl.1.gz
s /etc/alternatives/view.ru.1.gz
s /etc/alternatives/vi.1.gz
s /etc/alternatives/ex
s /etc/alternatives/mt
s /etc/alternatives/mt.1.gz
s /etc/alternatives/lzma
s /etc/alternatives/lzma.1.gz
s /etc/alternatives/unlzma
s /etc/alternatives/unlzma.1.gz
s /etc/alternatives/lzcat
s /etc/alternatives/lzcat.1.gz
s /etc/alternatives/lzmore
s /etc/alternatives/lzmore.1.gz
s /etc/alternatives/lzless
s /etc/alternatives/lzless.1.gz
s /etc/alternatives/lzdiff
s /etc/alternatives/lzdiff.1.gz
s /etc/alternatives/lzcmp
s /etc/alternatives/lzcmp.1.gz
s /etc/alternatives/lzgrep
s /etc/alternatives/lzgrep.1.gz
s /etc/alternatives/lzegrep
s /etc/alternatives/lzegrep.1.gz
s /etc/alternatives/lzfgrep
s /etc/alternatives/lzfgrep.1.gz
s /etc/alternatives/telnet
s /etc/alternatives/telnet.1.gz
s /etc/alternatives/write
s /etc/alternatives/write.1.gz
s /etc/alternatives/awk
s /etc/alternatives/awk.1.gz
s /etc/alternatives/nawk
s /etc/alternatives/nawk.1.gz
s /etc/alternatives/pinentry
s /etc/alternatives/pinentry.1.gz
s /etc/alternatives/editor
s /etc/alternatives/editor.1.gz
s /etc/alternatives/pico
s /etc/alternatives/pico.1.gz
s /etc/alternatives/rsh
s /etc/alternatives/vim
s /etc/alternatives/vimdiff
s /etc/alternatives/rvim
s /etc/alternatives/rview
s /etc/alternatives/vi.da.1.gz
s /etc/alternatives/vi.de.1.gz
s /etc/alternatives/vi.fr.1.gz
s /etc/alternatives/vi.it.1.gz
s /etc/alternatives/vi.ja.1.gz
s /etc/alternatives/vi.pl.1.gz
s /etc/alternatives/vi.ru.1.gz
s /etc/alternatives/ex.1.gz
s /etc/alternatives/ex.da.1.gz
s /etc/alternatives/ex.de.1.gz
s /etc/alternatives/ex.fr.1.gz
s /etc/alternatives/ex.it.1.gz
s /etc/alternatives/ex.ja.1.gz
s /etc/alternatives/ex.pl.1.gz
s /etc/alternatives/ex.ru.1.gz
s /etc/alternatives/ftp
s /etc/alternatives/ftp.1.gz
s /etc/alternatives/pybabel
s /etc/alternatives/rsh.1.gz
s /etc/alternatives/rlogin
s /etc/alternatives/rlogin.1.gz
s /etc/alternatives/rcp
s /etc/alternatives/rcp.1.gz
s /etc/alternatives/infobrowser
s /etc/alternatives/infobrowser.1.gz
s /etc/alternatives/jsondiff
s /etc/alternatives/pager
s /etc/alternatives/pager.1.gz
s /etc/alternatives/newt-palette
s /etc/alternatives/nc
s /etc/alternatives/netcat
s /etc/alternatives/nc.1.gz
s /etc/alternatives/netcat.1.gz
s /etc/alternatives/vtrgb
s /etc/alternatives/ip6tables
s /etc/alternatives/ip6tables-restore
s /etc/alternatives/ip6tables-save
s /etc/alternatives/arptables
s /etc/alternatives/arptables-restore
s /etc/alternatives/iptables
s /etc/alternatives/iptables-restore
s /etc/alternatives/iptables-save
s /etc/alternatives/arptables-save
s /etc/alternatives/ebtables
s /etc/alternatives/ebtables-restore
s /etc/alternatives/ebtables-save
s /etc/alternatives/text.plymouth
d /etc/alternatives
A /etc/cron.daily/dpkg
A /etc/cron.daily/apt-compat
A /etc/cron.daily/.placeholder
A /etc/cron.daily/logrotate
A /etc/cron.daily/man-db
A /etc/cron.daily/apport
d /etc/cron.daily
A /etc/logrotate.d/alternatives
A /etc/logrotate.d/dpkg
A /etc/logrotate.d/apt
A /etc/logrotate.d/btmp
A /etc/logrotate.d/wtmp
A /etc/logrotate.d/rsyslog
A /etc/logrotate.d/ubuntu-advantage-tools
A /etc/logrotate.d/bootlog
A /etc/logrotate.d/ufw
A /etc/logrotate.d/apport
A /etc/logrotate.d/unattended-upgrades
d /etc/logrotate.d
A /etc/cron.d/e2scrub_all
A /etc/cron.d/.placeholder
d /etc/cron.d
A /etc/e2scrub.conf
A /etc/mke2fs.conf
s /etc/rc0.d/K01open-vm-tools
s /etc/rc0.d/K01uuidd
s /etc/rc0.d/K01irqbalance
s /etc/rc0.d/K01cryptdisks
s /etc/rc0.d/K01cryptdisks-early
s /etc/rc0.d/K01iscsid
s /etc/rc0.d/K01open-iscsi
s /etc/rc0.d/K01udev
s /etc/rc0.d/K01plymouth
s /etc/rc0.d/K01unattended-upgrades
s /etc/rc0.d/K01multipath-tools
s /etc/rc0.d/K01lvm2-lvmpolld
d /etc/rc0.d
s /etc/rc1.d/K01open-vm-tools
s /etc/rc1.d/K01uuidd
s /etc/rc1.d/K01irqbalance
s /etc/rc1.d/K01iscsid
s /etc/rc1.d/K01open-iscsi
s /etc/rc1.d/K01ufw
s /etc/rc1.d/K01multipath-tools
s /etc/rc1.d/K01lvm2-lvmpolld
d /etc/rc1.d
s /etc/rc2.d/S01uuidd
s /etc/rc2.d/S01open-vm-tools
s /etc/rc2.d/S01ssh
s /etc/rc2.d/S01irqbalance
s /etc/rc2.d/S01rsync
s /etc/rc2.d/S01cron
s /etc/rc2.d/S01dbus
s /etc/rc2.d/S01console-setup.sh
s /etc/rc2.d/S01plymouth
s /etc/rc2.d/S01unattended-upgrades
s /etc/rc2.d/S01multipath-tools
s /etc/rc2.d/S01grub-common
s /etc/rc2.d/S01apport
s /etc/rc2.d/S01lvm2-lvmpolld
d /etc/rc2.d
s /etc/rc3.d/S01uuidd
s /etc/rc3.d/S01open-vm-tools
s /etc/rc3.d/S01ssh
s /etc/rc3.d/S01irqbalance
s /etc/rc3.d/S01rsync
s /etc/rc3.d/S01cron
s /etc/rc3.d/S01dbus
s /etc/rc3.d/S01console-setup.sh
s /etc/rc3.d/S01plymouth
s /etc/rc3.d/S01unattended-upgrades
s /etc/rc3.d/S01multipath-tools
s /etc/rc3.d/S01grub-common
s /etc/rc3.d/S01apport
s /etc/rc3.d/S01lvm2-lvmpolld
d /etc/rc3.d
s /etc/rc4.d/S01open-vm-tools
s /etc/rc4.d/S01uuidd
s /etc/rc4.d/S01irqbalance
s /etc/rc4.d/S01rsync
s /etc/rc4.d/S01cron
s /etc/rc4.d/S01ssh
s /etc/rc4.d/S01dbus
s /etc/rc4.d/S01console-setup.sh
s /etc/rc4.d/S01plymouth
s /etc/rc4.d/S01unattended-upgrades
s /etc/rc4.d/S01multipath-tools
s /etc/rc4.d/S01grub-common
s /etc/rc4.d/S01apport
s /etc/rc4.d/S01lvm2-lvmpolld
d /etc/rc4.d
s /etc/rc5.d/S01open-vm-tools
s /etc/rc5.d/S01uuidd
s /etc/rc5.d/S01irqbalance
s /etc/rc5.d/S01rsync
s /etc/rc5.d/S01cron
s /etc/rc5.d/S01ssh
s /etc/rc5.d/S01dbus
s /etc/rc5.d/S01console-setup.sh
s /etc/rc5.d/S01plymouth
s /etc/rc5.d/S01unattended-upgrades
s /etc/rc5.d/S01multipath-tools
s /etc/rc5.d/S01grub-common
s /etc/rc5.d/S01apport
s /etc/rc5.d/S01lvm2-lvmpolld
d /etc/rc5.d
s /etc/rc6.d/K01open-vm-tools
s /etc/rc6.d/K01uuidd
s /etc/rc6.d/K01irqbalance
s /etc/rc6.d/K01cryptdisks
s /etc/rc6.d/K01cryptdisks-early
s /etc/rc6.d/K01iscsid
s /etc/rc6.d/K01open-iscsi
s /etc/rc6.d/K01udev
s /etc/rc6.d/K01plymouth
s /etc/rc6.d/K01unattended-upgrades
s /etc/rc6.d/K01multipath-tools
s /etc/rc6.d/K01lvm2-lvmpolld
d /etc/rc6.d
s /etc/rcS.d/S01procps
s /etc/rcS.d/S01apparmor
s /etc/rcS.d/S01cryptdisks
s /etc/rcS.d/S01cryptdisks-early
s /etc/rcS.d/S01screen-cleanup
s /etc/rcS.d/K01iscsid
s /etc/rcS.d/K01open-iscsi
s /etc/rcS.d/S01kmod
s /etc/rcS.d/S01udev
s /etc/rcS.d/S01keyboard-setup.sh
s /etc/rcS.d/S01plymouth-log
s /etc/rcS.d/S01ufw
s /etc/rcS.d/S01lvm2
d /etc/rcS.d
A /etc/systemd/system/snap-snapd-19122.mount
A /etc/systemd/system/snap-core20-1879.mount
A /etc/systemd/system/snap-lxd-24322.mount
s /etc/systemd/system/multi-user.target.wants/snap-snapd-19122.mount
s /etc/systemd/system/multi-user.target.wants/snap-core20-1879.mount
s /etc/systemd/system/multi-user.target.wants/systemd-networkd.service
s /etc/systemd/system/multi-user.target.wants/e2scrub_reap.service
s /etc/systemd/system/multi-user.target.wants/snap-lxd-24322.mount
s /etc/systemd/system/multi-user.target.wants/remote-fs.target
s /etc/systemd/system/multi-user.target.wants/systemd-resolved.service
s /etc/systemd/system/multi-user.target.wants/ubuntu-advantage.service
s /etc/systemd/system/multi-user.target.wants/lxd-agent.service
s /etc/systemd/system/multi-user.target.wants/open-vm-tools.service
s /etc/systemd/system/multi-user.target.wants/irqbalance.service
s /etc/systemd/system/multi-user.target.wants/snapd.aa-prompt-listener.service
s /etc/systemd/system/multi-user.target.wants/snapd.apparmor.service
s /etc/systemd/system/multi-user.target.wants/snapd.autoimport.service
s /etc/systemd/system/multi-user.target.wants/snapd.core-fixup.service
s /etc/systemd/system/multi-user.target.wants/snapd.recovery-chooser-trigger.service
s /etc/systemd/system/multi-user.target.wants/snapd.seeded.service
s /etc/systemd/system/multi-user.target.wants/snapd.service
s /etc/systemd/system/multi-user.target.wants/secureboot-db.service
s /etc/systemd/system/multi-user.target.wants/cron.service
s /etc/systemd/system/multi-user.target.wants/pollinate.service
s /etc/systemd/system/multi-user.target.wants/dmesg.service
s /etc/systemd/system/multi-user.target.wants/rsyslog.service
s /etc/systemd/system/multi-user.target.wants/ua-reboot-cmds.service
s /etc/systemd/system/multi-user.target.wants/networkd-dispatcher.service
s /etc/systemd/system/multi-user.target.wants/console-setup.service
s /etc/systemd/system/multi-user.target.wants/ssh.service
s /etc/systemd/system/multi-user.target.wants/unattended-upgrades.service
s /etc/systemd/system/multi-user.target.wants/ufw.service
s /etc/systemd/system/multi-user.target.wants/grub-common.service
s /etc/systemd/system/multi-user.target.wants/grub-initrd-fallback.service
s /etc/systemd/system/multi-user.target.wants/snap.lxd.activate.service
d /etc/systemd/system/multi-user.target.wants
s /etc/systemd/system/sysinit.target.wants/systemd-pstore.service
s /etc/systemd/system/sysinit.target.wants/apparmor.service
s /etc/systemd/system/sysinit.target.wants/finalrd.service
s /etc/systemd/system/sysinit.target.wants/systemd-timesyncd.service
s /etc/systemd/system/sysinit.target.wants/open-iscsi.service
s /etc/systemd/system/sysinit.target.wants/keyboard-setup.service
s /etc/systemd/system/sysinit.target.wants/setvtrgb.service
s /etc/systemd/system/sysinit.target.wants/multipathd.service
s /etc/systemd/system/sysinit.target.wants/blk-availability.service
s /etc/systemd/system/sysinit.target.wants/lvm2-monitor.service
s /etc/systemd/system/sysinit.target.wants/lvm2-lvmpolld.socket
d /etc/systemd/system/sysinit.target.wants
A /etc/systemd/system/snap.lxd.activate.service
s /etc/systemd/system/timers.target.wants/fstrim.timer
s /etc/systemd/system/timers.target.wants/dpkg-db-backup.timer
s /etc/systemd/system/timers.target.wants/e2scrub_all.timer
s /etc/systemd/system/timers.target.wants/motd-news.timer
s /etc/systemd/system/timers.target.wants/update-notifier-download.timer
s /etc/systemd/system/timers.target.wants/update-notifier-motd.timer
s /etc/systemd/system/timers.target.wants/snapd.snap-repair.timer
s /etc/systemd/system/timers.target.wants/apt-daily-upgrade.timer
s /etc/systemd/system/timers.target.wants/logrotate.timer
s /etc/systemd/system/timers.target.wants/apt-daily.timer
s /etc/systemd/system/timers.target.wants/ua-timer.timer
s /etc/systemd/system/timers.target.wants/man-db.timer
s /etc/systemd/system/timers.target.wants/apport-autoreport.timer
d /etc/systemd/system/timers.target.wants
s /etc/systemd/system/getty.target.wants/getty@tty1.service
d /etc/systemd/system/getty.target.wants
s /etc/systemd/system/dbus-org.freedesktop.resolve1.service
A /etc/systemd/system/snap.lxd.daemon.service
s /etc/systemd/system/dbus-org.freedesktop.timesync1.service
A /etc/systemd/system/snap.lxd.daemon.unix.socket
A /etc/systemd/system/snap.lxd.user-daemon.service
A /etc/systemd/system/snap.lxd.user-daemon.unix.socket
s /etc/systemd/system/vmtoolsd.service
s /etc/systemd/system/sudo.service
s /etc/systemd/system/syslog.service
s /etc/systemd/system/iscsi.service
s /etc/systemd/system/sshd.service
s /etc/systemd/system/multipath-tools.service
s /etc/systemd/system/snapd.mounts.target.wants/snap-core20-1879.mount
s /etc/systemd/system/snapd.mounts.target.wants/snap-snapd-19122.mount
s /etc/systemd/system/snapd.mounts.target.wants/snap-lxd-24322.mount
d /etc/systemd/system/snapd.mounts.target.wants
A /etc/systemd/system/sshd-keygen@.service.d/disable-sshd-keygen-if-cloud-init-active.conf
d /etc/systemd/system/sshd-keygen@.service.d
s /etc/systemd/system/sockets.target.wants/uuidd.socket
s /etc/systemd/system/sockets.target.wants/iscsid.socket
s /etc/systemd/system/sockets.target.wants/snapd.socket
s /etc/systemd/system/sockets.target.wants/multipathd.socket
s /etc/systemd/system/sockets.target.wants/apport-forward.socket
s /etc/systemd/system/sockets.target.wants/systemd-networkd.socket
s /etc/systemd/system/sockets.target.wants/dm-event.socket
s /etc/systemd/system/sockets.target.wants/snap.lxd.user-daemon.unix.socket
s /etc/systemd/system/sockets.target.wants/snap.lxd.daemon.unix.socket
d /etc/systemd/system/sockets.target.wants
s /etc/systemd/system/mdmonitor.service.wants/mdcheck_continue.timer
s /etc/systemd/system/mdmonitor.service.wants/mdcheck_start.timer
s /etc/systemd/system/mdmonitor.service.wants/mdmonitor-oneshot.timer
d /etc/systemd/system/mdmonitor.service.wants
s /etc/systemd/system/open-vm-tools.service.requires/vgauth.service
d /etc/systemd/system/open-vm-tools.service.requires
s /etc/systemd/system/cloud-final.service.wants/snapd.seeded.service
d /etc/systemd/system/cloud-final.service.wants
s /etc/systemd/system/final.target.wants/snapd.system-shutdown.service
d /etc/systemd/system/final.target.wants
s /etc/systemd/system/sleep.target.wants/grub-common.service
s /etc/systemd/system/sleep.target.wants/grub-initrd-fallback.service
d /etc/systemd/system/sleep.target.wants
s /etc/systemd/system/rescue.target.wants/grub-initrd-fallback.service
d /etc/systemd/system/rescue.target.wants
s /etc/systemd/system/emergency.target.wants/grub-initrd-fallback.service
d /etc/systemd/system/emergency.target.wants
s /etc/systemd/system/cloud-init.target.wants/cloud-config.service
s /etc/systemd/system/cloud-init.target.wants/cloud-final.service
s /etc/systemd/system/cloud-init.target.wants/cloud-init-hotplugd.socket
s /etc/systemd/system/cloud-init.target.wants/cloud-init-local.service
s /etc/systemd/system/cloud-init.target.wants/cloud-init.service
d /etc/systemd/system/cloud-init.target.wants
s /etc/systemd/system/paths.target.wants/apport-autoreport.path
d /etc/systemd/system/paths.target.wants
s /etc/systemd/system/network-online.target.wants/systemd-networkd-wait-online.service
d /etc/systemd/system/network-online.target.wants
d /etc/systemd/system
s /etc/systemd/user/sockets.target.wants/gpg-agent-browser.socket
s /etc/systemd/user/sockets.target.wants/gpg-agent-extra.socket
s /etc/systemd/user/sockets.target.wants/gpg-agent-ssh.socket
s /etc/systemd/user/sockets.target.wants/gpg-agent.socket
s /etc/systemd/user/sockets.target.wants/dirmngr.socket
s /etc/systemd/user/sockets.target.wants/pk-debconf-helper.socket
d /etc/systemd/user/sockets.target.wants
d /etc/systemd/user
A /etc/systemd/journald.conf
A /etc/systemd/logind.conf
d /etc/systemd/network
A /etc/systemd/networkd.conf
A /etc/systemd/pstore.conf
A /etc/systemd/resolved.conf
A /etc/systemd/sleep.conf
A /etc/systemd/system.conf
A /etc/systemd/user.conf
A /etc/systemd/timesyncd.conf
d /etc/systemd
A /etc/xattr.conf
A /etc/libaudit.conf
A /etc/bindresvport.blacklist
A /etc/gai.conf
A /etc/ld.so.conf
A /etc/ld.so.conf.d/libc.conf
A /etc/ld.so.conf.d/x86_64-linux-gnu.conf
d /etc/ld.so.conf.d
A /etc/issue
A /etc/issue.net
A /etc/lsb-release
d /etc/gss/mech.d
d /etc/gss
A /etc/security/access.conf
A /etc/security/faillock.conf
A /etc/security/group.conf
A /etc/security/limits.conf
d /etc/security/limits.d
A /etc/security/namespace.conf
d /etc/security/namespace.d
A /etc/security/namespace.init
A /etc/security/pam_env.conf
A /etc/security/sepermit.conf
A /etc/security/time.conf
A /etc/security/opasswd
A /etc/security/capability.conf
d /etc/security
A /etc/pam.conf
A /etc/pam.d/common-account
A /etc/pam.d/common-password
A /etc/pam.d/common-session
A /etc/pam.d/common-session-noninteractive
A /etc/pam.d/other
A /etc/pam.d/login
A /etc/pam.d/chfn
A /etc/pam.d/chpasswd
A /etc/pam.d/chsh
A /etc/pam.d/newusers
A /etc/pam.d/passwd
A /etc/pam.d/runuser
A /etc/pam.d/runuser-l
A /etc/pam.d/su
A /etc/pam.d/su-l
A /etc/pam.d/cron
A /etc/pam.d/sudo
A /etc/pam.d/sudo-i
A /etc/pam.d/common-auth
A /etc/pam.d/sshd
A /etc/pam.d/vmtoolsd
A /etc/pam.d/polkit-1
d /etc/pam.d
A /etc/selinux/semanage.conf
d /etc/selinux
A /etc/netconfig
A /etc/login.defs
A /etc/environment
A /etc/terminfo/README
d /etc/terminfo
A /etc/ec2_version
A /etc/.pwd.lock
s /etc/os-release
A /etc/init.d/procps
A /etc/init.d/hwclock.sh
A /etc/init.d/console-setup.sh
A /etc/init.d/keyboard-setup.sh
A /etc/init.d/cron
A /etc/init.d/dbus
A /etc/init.d/kmod
A /etc/init.d/irqbalance
A /etc/init.d/rsync
A /etc/init.d/uuidd
A /etc/init.d/lvm2
A /etc/init.d/lvm2-lvmpolld
A /etc/init.d/udev
A /etc/init.d/iscsid
A /etc/init.d/open-iscsi
A /etc/init.d/ssh
A /etc/init.d/open-vm-tools
A /etc/init.d/apparmor
A /etc/init.d/plymouth
A /etc/init.d/plymouth-log
A /etc/init.d/ufw
A /etc/init.d/apport
A /etc/init.d/cryptdisks
A /etc/init.d/cryptdisks-early
A /etc/init.d/grub-common
A /etc/init.d/screen-cleanup
A /etc/init.d/multipath-tools
A /etc/init.d/unattended-upgrades
d /etc/init.d
A /etc/sysctl.conf
A /etc/sysctl.d/10-console-messages.conf
A /etc/sysctl.d/10-ipv6-privacy.conf
A /etc/sysctl.d/10-kernel-hardening.conf
A /etc/sysctl.d/10-magic-sysrq.conf
A /etc/sysctl.d/10-network-security.conf
A /etc/sysctl.d/10-ptrace.conf
A /etc/sysctl.d/10-zeropage.conf
A /etc/sysctl.d/README.sysctl
A /etc/sysctl.d/99-cloudimg-ipv6.conf
s /etc/sysctl.d/99-sysctl.conf
d /etc/sysctl.d
A /etc/subgid-
A /etc/python3.10/sitecustomize.py
d /etc/python3.10
d /etc/binfmt.d
d /etc/kernel/install.d
A /etc/kernel/postinst.d/xx-update-initrd-links
s /etc/kernel/postinst.d/update-notifier
A /etc/kernel/postinst.d/initramfs-tools
A /etc/kernel/postinst.d/zz-update-grub
A /etc/kernel/postinst.d/unattended-upgrades
d /etc/kernel/postinst.d
A /etc/kernel/postrm.d/initramfs-tools
A /etc/kernel/postrm.d/zz-update-grub
d /etc/kernel/postrm.d
d /etc/kernel
s /etc/modules-load.d/modules.conf
d /etc/modules-load.d
A /etc/tmpfiles.d/screen-cleanup.conf
d /etc/tmpfiles.d
s /etc/xdg/systemd/user
d /etc/xdg/systemd
A /etc/xdg/autostart/xdg-user-dirs.desktop
A /etc/xdg/autostart/snap-userd-autostart.desktop
d /etc/xdg/autostart
A /etc/xdg/user-dirs.conf
A /etc/xdg/user-dirs.defaults
d /etc/xdg
s /etc/rmt
A /etc/hostname
A /etc/overlayroot.local.conf
A /etc/fstab
A /etc/adduser.conf
s /etc/resolv.conf
A /etc/machine-id
s /etc/mtab
d /etc/ca-certificates/update.d
d /etc/ca-certificates
A /etc/ssl/openssl.cnf
A /etc/ssl/certs/ca-certificates.crt
s /etc/ssl/certs/ACCVRAIZ1.pem
s /etc/ssl/certs/AC_RAIZ_FNMT-RCM.pem
s /etc/ssl/certs/AC_RAIZ_FNMT-RCM_SERVIDORES_SEGUROS.pem
s /etc/ssl/certs/ANF_Secure_Server_Root_CA.pem
s /etc/ssl/certs/Actalis_Authentication_Root_CA.pem
s /etc/ssl/certs/AffirmTrust_Commercial.pem
s /etc/ssl/certs/AffirmTrust_Networking.pem
s /etc/ssl/certs/AffirmTrust_Premium.pem
s /etc/ssl/certs/AffirmTrust_Premium_ECC.pem
s /etc/ssl/certs/Amazon_Root_CA_1.pem
s /etc/ssl/certs/Amazon_Root_CA_2.pem
s /etc/ssl/certs/Amazon_Root_CA_3.pem
s /etc/ssl/certs/Amazon_Root_CA_4.pem
s /etc/ssl/certs/Atos_TrustedRoot_2011.pem
s /etc/ssl/certs/Autoridad_de_Certificacion_Firmaprofesional_CIF_A62634068.pem
s /etc/ssl/certs/Baltimore_CyberTrust_Root.pem
s /etc/ssl/certs/Buypass_Class_2_Root_CA.pem
s /etc/ssl/certs/Buypass_Class_3_Root_CA.pem
s /etc/ssl/certs/CA_Disig_Root_R2.pem
s /etc/ssl/certs/CFCA_EV_ROOT.pem
s /etc/ssl/certs/COMODO_Certification_Authority.pem
s /etc/ssl/certs/COMODO_ECC_Certification_Authority.pem
s /etc/ssl/certs/COMODO_RSA_Certification_Authority.pem
s /etc/ssl/certs/Certigna.pem
s /etc/ssl/certs/Certigna_Root_CA.pem
s /etc/ssl/certs/Certum_EC-384_CA.pem
s /etc/ssl/certs/Certum_Trusted_Network_CA.pem
s /etc/ssl/certs/Certum_Trusted_Network_CA_2.pem
s /etc/ssl/certs/Certum_Trusted_Root_CA.pem
s /etc/ssl/certs/Comodo_AAA_Services_root.pem
s /etc/ssl/certs/Cybertrust_Global_Root.pem
s /etc/ssl/certs/D-TRUST_Root_Class_3_CA_2_2009.pem
s /etc/ssl/certs/D-TRUST_Root_Class_3_CA_2_EV_2009.pem
s /etc/ssl/certs/DigiCert_Assured_ID_Root_CA.pem
s /etc/ssl/certs/DigiCert_Assured_ID_Root_G2.pem
s /etc/ssl/certs/DigiCert_Assured_ID_Root_G3.pem
s /etc/ssl/certs/DigiCert_Global_Root_CA.pem
s /etc/ssl/certs/DigiCert_Global_Root_G2.pem
s /etc/ssl/certs/DigiCert_Global_Root_G3.pem
s /etc/ssl/certs/DigiCert_High_Assurance_EV_Root_CA.pem
s /etc/ssl/certs/DigiCert_Trusted_Root_G4.pem
s /etc/ssl/certs/E-Tugra_Certification_Authority.pem
s /etc/ssl/certs/EC-ACC.pem
s /etc/ssl/certs/Entrust.net_Premium_2048_Secure_Server_CA.pem
s /etc/ssl/certs/Entrust_Root_Certification_Authority.pem
s /etc/ssl/certs/Entrust_Root_Certification_Authority_-_EC1.pem
s /etc/ssl/certs/Entrust_Root_Certification_Authority_-_G2.pem
s /etc/ssl/certs/Entrust_Root_Certification_Authority_-_G4.pem
s /etc/ssl/certs/GDCA_TrustAUTH_R5_ROOT.pem
s /etc/ssl/certs/GLOBALTRUST_2020.pem
s /etc/ssl/certs/GTS_Root_R1.pem
s /etc/ssl/certs/GTS_Root_R2.pem
s /etc/ssl/certs/GTS_Root_R3.pem
s /etc/ssl/certs/GTS_Root_R4.pem
s /etc/ssl/certs/GlobalSign_ECC_Root_CA_-_R4.pem
s /etc/ssl/certs/GlobalSign_ECC_Root_CA_-_R5.pem
s /etc/ssl/certs/GlobalSign_Root_CA.pem
s /etc/ssl/certs/GlobalSign_Root_CA_-_R2.pem
s /etc/ssl/certs/GlobalSign_Root_CA_-_R3.pem
s /etc/ssl/certs/GlobalSign_Root_CA_-_R6.pem
s /etc/ssl/certs/GlobalSign_Root_E46.pem
s /etc/ssl/certs/GlobalSign_Root_R46.pem
s /etc/ssl/certs/Go_Daddy_Class_2_CA.pem
s /etc/ssl/certs/Go_Daddy_Root_Certificate_Authority_-_G2.pem
s /etc/ssl/certs/Hellenic_Academic_and_Research_Institutions_ECC_RootCA_2015.pem
s /etc/ssl/certs/Hellenic_Academic_and_Research_Institutions_RootCA_2011.pem
s /etc/ssl/certs/Hellenic_Academic_and_Research_Institutions_RootCA_2015.pem
s /etc/ssl/certs/Hongkong_Post_Root_CA_1.pem
s /etc/ssl/certs/Hongkong_Post_Root_CA_3.pem
s /etc/ssl/certs/ISRG_Root_X1.pem
s /etc/ssl/certs/IdenTrust_Commercial_Root_CA_1.pem
s /etc/ssl/certs/IdenTrust_Public_Sector_Root_CA_1.pem
s /etc/ssl/certs/Izenpe.com.pem
s /etc/ssl/certs/Microsec_e-Szigno_Root_CA_2009.pem
s /etc/ssl/certs/Microsoft_ECC_Root_Certificate_Authority_2017.pem
s /etc/ssl/certs/Microsoft_RSA_Root_Certificate_Authority_2017.pem
s /etc/ssl/certs/NAVER_Global_Root_Certification_Authority.pem
s /etc/ssl/certs/NetLock_Arany_=Class_Gold=_Fotanusitvany.pem
s /etc/ssl/certs/Network_Solutions_Certificate_Authority.pem
s /etc/ssl/certs/OISTE_WISeKey_Global_Root_GB_CA.pem
s /etc/ssl/certs/OISTE_WISeKey_Global_Root_GC_CA.pem
s /etc/ssl/certs/QuoVadis_Root_CA_1_G3.pem
s /etc/ssl/certs/QuoVadis_Root_CA_2.pem
s /etc/ssl/certs/QuoVadis_Root_CA_2_G3.pem
s /etc/ssl/certs/QuoVadis_Root_CA_3.pem
s /etc/ssl/certs/QuoVadis_Root_CA_3_G3.pem
s /etc/ssl/certs/SSL.com_EV_Root_Certification_Authority_ECC.pem
s /etc/ssl/certs/SSL.com_EV_Root_Certification_Authority_RSA_R2.pem
s /etc/ssl/certs/SSL.com_Root_Certification_Authority_ECC.pem
s /etc/ssl/certs/SSL.com_Root_Certification_Authority_RSA.pem
s /etc/ssl/certs/SZAFIR_ROOT_CA2.pem
s /etc/ssl/certs/SecureSign_RootCA11.pem
s /etc/ssl/certs/SecureTrust_CA.pem
s /etc/ssl/certs/Secure_Global_CA.pem
s /etc/ssl/certs/Security_Communication_RootCA2.pem
s /etc/ssl/certs/Security_Communication_Root_CA.pem
s /etc/ssl/certs/Staat_der_Nederlanden_EV_Root_CA.pem
s /etc/ssl/certs/Starfield_Class_2_CA.pem
s /etc/ssl/certs/Starfield_Root_Certificate_Authority_-_G2.pem
s /etc/ssl/certs/Starfield_Services_Root_Certificate_Authority_-_G2.pem
s /etc/ssl/certs/SwissSign_Gold_CA_-_G2.pem
s /etc/ssl/certs/SwissSign_Silver_CA_-_G2.pem
s /etc/ssl/certs/T-TeleSec_GlobalRoot_Class_2.pem
s /etc/ssl/certs/T-TeleSec_GlobalRoot_Class_3.pem
s /etc/ssl/certs/TUBITAK_Kamu_SM_SSL_Kok_Sertifikasi_-_Surum_1.pem
s /etc/ssl/certs/TWCA_Global_Root_CA.pem
s /etc/ssl/certs/TWCA_Root_Certification_Authority.pem
s /etc/ssl/certs/TeliaSonera_Root_CA_v1.pem
s /etc/ssl/certs/Trustwave_Global_Certification_Authority.pem
s /etc/ssl/certs/Trustwave_Global_ECC_P256_Certification_Authority.pem
s /etc/ssl/certs/Trustwave_Global_ECC_P384_Certification_Authority.pem
s /etc/ssl/certs/UCA_Extended_Validation_Root.pem
s /etc/ssl/certs/UCA_Global_G2_Root.pem
s /etc/ssl/certs/USERTrust_ECC_Certification_Authority.pem
s /etc/ssl/certs/USERTrust_RSA_Certification_Authority.pem
s /etc/ssl/certs/XRamp_Global_CA_Root.pem
s /etc/ssl/certs/certSIGN_ROOT_CA.pem
s /etc/ssl/certs/certSIGN_Root_CA_G2.pem
s /etc/ssl/certs/e-Szigno_Root_CA_2017.pem
s /etc/ssl/certs/ePKI_Root_Certification_Authority.pem
s /etc/ssl/certs/emSign_ECC_Root_CA_-_C3.pem
s /etc/ssl/certs/emSign_ECC_Root_CA_-_G3.pem
s /etc/ssl/certs/emSign_Root_CA_-_C1.pem
s /etc/ssl/certs/emSign_Root_CA_-_G1.pem
s /etc/ssl/certs/d4dae3dd.0
s /etc/ssl/certs/5e98733a.0
s /etc/ssl/certs/b433981b.0
s /etc/ssl/certs/ce5e74ef.0
s /etc/ssl/certs/3bde41ac.0
s /etc/ssl/certs/40193066.0
s /etc/ssl/certs/7719f463.0
s /etc/ssl/certs/40547a79.0
s /etc/ssl/certs/cd8c0d63.0
s /etc/ssl/certs/b1159c4c.0
s /etc/ssl/certs/de6d66f3.0
s /etc/ssl/certs/54657681.0
s /etc/ssl/certs/e8de2f56.0
s /etc/ssl/certs/bf53fb88.0
s /etc/ssl/certs/1636090b.0
s /etc/ssl/certs/b0e59380.0
s /etc/ssl/certs/fa5da96b.0
s /etc/ssl/certs/1e09d511.0
s /etc/ssl/certs/32888f65.0
s /etc/ssl/certs/062cdee6.0
s /etc/ssl/certs/e18bfb83.0
s /etc/ssl/certs/ca6e4ad9.0
s /etc/ssl/certs/4b718d9b.0
s /etc/ssl/certs/4042bcee.0
s /etc/ssl/certs/09789157.0
s /etc/ssl/certs/5cd81ad7.0
s /etc/ssl/certs/fe8a2cd8.0
s /etc/ssl/certs/6d41d539.0
s /etc/ssl/certs/1001acf7.0
s /etc/ssl/certs/cbf06781.0
s /etc/ssl/certs/2923b3f9.0
s /etc/ssl/certs/feffd413.0
s /etc/ssl/certs/406c9bb1.0
s /etc/ssl/certs/eed8c118.0
s /etc/ssl/certs/9482e63a.0
s /etc/ssl/certs/0a775a30.0
s /etc/ssl/certs/f39fc864.0
s /etc/ssl/certs/8cb5ee0f.0
s /etc/ssl/certs/f081611a.0
s /etc/ssl/certs/4bfab552.0
s /etc/ssl/certs/76faf6c0.0
s /etc/ssl/certs/0f6fa695.0
s /etc/ssl/certs/aee5f10d.0
s /etc/ssl/certs/dd8e9d41.0
s /etc/ssl/certs/06dc52d5.0
s /etc/ssl/certs/76cb8f92.0
s /etc/ssl/certs/f0c70a8d.0
s /etc/ssl/certs/607986c7.0
s /etc/ssl/certs/1d3472b9.0
s /etc/ssl/certs/4a6481c9.0
s /etc/ssl/certs/5f618aec.0
s /etc/ssl/certs/b66938e9.0
s /etc/ssl/certs/e73d606e.0
s /etc/ssl/certs/d6325660.0
s /etc/ssl/certs/244b5494.0
s /etc/ssl/certs/fc5a8f99.0
s /etc/ssl/certs/0b1b94ef.0
s /etc/ssl/certs/773e07ad.0
s /etc/ssl/certs/106f3e4d.0
s /etc/ssl/certs/c28a8a30.0
s /etc/ssl/certs/4f316efb.0
s /etc/ssl/certs/002c0b4f.0
s /etc/ssl/certs/e36a6752.0
s /etc/ssl/certs/349f2832.0
s /etc/ssl/certs/b7a5b843.0
s /etc/ssl/certs/e113c810.0
s /etc/ssl/certs/3fb36b73.0
s /etc/ssl/certs/0f5dc4f3.0
s /etc/ssl/certs/7f3d5d1d.0
s /etc/ssl/certs/a94d09e5.0
s /etc/ssl/certs/988a38cb.0
s /etc/ssl/certs/930ac5d2.0
s /etc/ssl/certs/68dd7389.0
s /etc/ssl/certs/57bcb2da.0
s /etc/ssl/certs/749e9e03.0
s /etc/ssl/certs/dc4d6a89.0
s /etc/ssl/certs/8160b96c.0
s /etc/ssl/certs/75d1b2ed.0
s /etc/ssl/certs/0bf05006.0
s /etc/ssl/certs/2b349938.0
s /etc/ssl/certs/ef954a4e.0
s /etc/ssl/certs/5ad8a5d6.0
s /etc/ssl/certs/d7e8dc79.0
s /etc/ssl/certs/6fa5da56.0
s /etc/ssl/certs/cc450945.0
s /etc/ssl/certs/2ae6433e.0
s /etc/ssl/certs/f387163d.0
s /etc/ssl/certs/6b99d060.0
s /etc/ssl/certs/b81b93f0.0
s /etc/ssl/certs/f51bb24c.0
s /etc/ssl/certs/48bec511.0
s /etc/ssl/certs/5273a94c.0
s /etc/ssl/certs/d887a5bb.0
s /etc/ssl/certs/ff34af3f.0
s /etc/ssl/certs/18856ac4.0
s /etc/ssl/certs/3e45d192.0
s /etc/ssl/certs/9d04f354.0
s /etc/ssl/certs/9c8dfbd4.0
s /etc/ssl/certs/14bc7599.0
s /etc/ssl/certs/e868b802.0
s /etc/ssl/certs/3513523f.0
s /etc/ssl/certs/b727005e.0
s /etc/ssl/certs/8d89cda1.0
s /etc/ssl/certs/9b5697b0.0
s /etc/ssl/certs/cd58d51e.0
s /etc/ssl/certs/653b494a.0
s /etc/ssl/certs/03179a64.0
s /etc/ssl/certs/4304c5e5.0
s /etc/ssl/certs/f3377b1b.0
s /etc/ssl/certs/064e0aa9.0
s /etc/ssl/certs/a3418fda.0
s /etc/ssl/certs/5443e9e3.0
s /etc/ssl/certs/93bc0acc.0
s /etc/ssl/certs/706f604c.0
s /etc/ssl/certs/626dceaf.0
s /etc/ssl/certs/e35234b1.0
s /etc/ssl/certs/f30dd6ad.0
s /etc/ssl/certs/02265526.0
s /etc/ssl/certs/c01eb047.0
s /etc/ssl/certs/ee64a828.0
s /etc/ssl/certs/5f15c80c.0
s /etc/ssl/certs/1e08bfd1.0
s /etc/ssl/certs/f249de83.0
s /etc/ssl/certs/8d86cdd1.0
d /etc/ssl/certs
d /etc/ssl/private
d /etc/ssl
s /etc/localtime
A /etc/console-setup/compose.ARMSCII-8.inc
A /etc/console-setup/compose.CP1251.inc
A /etc/console-setup/compose.CP1255.inc
A /etc/console-setup/compose.CP1256.inc
A /etc/console-setup/compose.GEORGIAN-ACADEMY.inc
A /etc/console-setup/compose.GEORGIAN-PS.inc
A /etc/console-setup/compose.IBM1133.inc
A /etc/console-setup/compose.ISIRI-3342.inc
A /etc/console-setup/compose.ISO-8859-1.inc
A /etc/console-setup/compose.ISO-8859-10.inc
A /etc/console-setup/compose.ISO-8859-11.inc
A /etc/console-setup/compose.ISO-8859-13.inc
A /etc/console-setup/compose.ISO-8859-14.inc
A /etc/console-setup/compose.ISO-8859-15.inc
A /etc/console-setup/compose.ISO-8859-16.inc
A /etc/console-setup/compose.ISO-8859-2.inc
A /etc/console-setup/compose.ISO-8859-3.inc
A /etc/console-setup/compose.ISO-8859-4.inc
A /etc/console-setup/compose.ISO-8859-5.inc
A /etc/console-setup/compose.ISO-8859-6.inc
A /etc/console-setup/compose.ISO-8859-7.inc
A /etc/console-setup/compose.ISO-8859-8.inc
A /etc/console-setup/compose.ISO-8859-9.inc
A /etc/console-setup/compose.KOI8-R.inc
A /etc/console-setup/compose.KOI8-U.inc
A /etc/console-setup/compose.TIS-620.inc
A /etc/console-setup/compose.VISCII.inc
A /etc/console-setup/remap.inc
A /etc/console-setup/vtrgb
A /etc/console-setup/vtrgb.vga
A /etc/console-setup/ISO-8859-1.acm
A /etc/console-setup/cached_ISO-8859-1_del.kmap.gz
A /etc/console-setup/cached_ISO-8859-1.acm.gz
A /etc/console-setup/cached_setup_keyboard.sh
A /etc/console-setup/cached_setup_font.sh
A /etc/console-setup/cached_setup_terminal.sh
A /etc/console-setup/Uni2-Fixed16.psf.gz
A /etc/console-setup/cached_UTF-8_del.kmap.gz
A /etc/console-setup/cached_Uni2-Fixed16.psf.gz
d /etc/console-setup
A /etc/cron.hourly/.placeholder
d /etc/cron.hourly
A /etc/cron.monthly/.placeholder
d /etc/cron.monthly
A /etc/cron.weekly/.placeholder
A /etc/cron.weekly/man-db
d /etc/cron.weekly
A /etc/crontab
d /etc/dbus-1/session.d
A /etc/dbus-1/system.d/org.freedesktop.PackageKit.conf
A /etc/dbus-1/system.d/com.ubuntu.SoftwareProperties.conf
d /etc/dbus-1/system.d
d /etc/dbus-1
A /etc/sudo.conf
A /etc/sudo_logsrvd.conf
A /etc/sudoers
A /etc/sudoers.d/README
A /etc/sudoers.d/90-cloud-init-users
A /etc/sudoers.d/vagrant
d /etc/sudoers.d
A /etc/iproute2/bpf_pinning
A /etc/iproute2/ematch_map
A /etc/iproute2/group
A /etc/iproute2/nl_protos
A /etc/iproute2/rt_dsfield
A /etc/iproute2/rt_protos
A /etc/iproute2/rt_protos.d/README
d /etc/iproute2/rt_protos.d
A /etc/iproute2/rt_realms
A /etc/iproute2/rt_scopes
A /etc/iproute2/rt_tables
A /etc/iproute2/rt_tables.d/README
d /etc/iproute2/rt_tables.d
d /etc/iproute2
s /etc/apparmor/init/network-interface-security/sbin.dhclient
d /etc/apparmor/init/network-interface-security
d /etc/apparmor/init
A /etc/apparmor/parser.conf
d /etc/apparmor
A /etc/apparmor.d/sbin.dhclient
s /etc/apparmor.d/disable/usr.sbin.rsyslogd
d /etc/apparmor.d/disable
d /etc/apparmor.d/force-complain
A /etc/apparmor.d/local/usr.bin.tcpdump
A /etc/apparmor.d/local/lsb_release
A /etc/apparmor.d/local/nvidia_modprobe
A /etc/apparmor.d/local/usr.lib.snapd.snap-confine.real
A /etc/apparmor.d/local/usr.sbin.rsyslogd
A /etc/apparmor.d/local/sbin.dhclient
A /etc/apparmor.d/local/README
A /etc/apparmor.d/local/usr.bin.man
d /etc/apparmor.d/local
A /etc/apparmor.d/usr.sbin.rsyslogd
A /etc/apparmor.d/abi/3.0
A /etc/apparmor.d/abi/kernel-5.4-outoftree-network
A /etc/apparmor.d/abi/kernel-5.4-vanilla
d /etc/apparmor.d/abi
A /etc/apparmor.d/abstractions/X
A /etc/apparmor.d/abstractions/apache2-common
A /etc/apparmor.d/abstractions/apparmor_api/change_profile
A /etc/apparmor.d/abstractions/apparmor_api/examine
A /etc/apparmor.d/abstractions/apparmor_api/find_mountpoint
A /etc/apparmor.d/abstractions/apparmor_api/introspect
A /etc/apparmor.d/abstractions/apparmor_api/is_enabled
d /etc/apparmor.d/abstractions/apparmor_api
A /etc/apparmor.d/abstractions/aspell
A /etc/apparmor.d/abstractions/audio
A /etc/apparmor.d/abstractions/authentication
A /etc/apparmor.d/abstractions/base
A /etc/apparmor.d/abstractions/bash
A /etc/apparmor.d/abstractions/consoles
A /etc/apparmor.d/abstractions/crypto
A /etc/apparmor.d/abstractions/cups-client
A /etc/apparmor.d/abstractions/dbus
A /etc/apparmor.d/abstractions/dbus-accessibility
A /etc/apparmor.d/abstractions/dbus-accessibility-strict
A /etc/apparmor.d/abstractions/dbus-network-manager-strict
A /etc/apparmor.d/abstractions/dbus-session
A /etc/apparmor.d/abstractions/dbus-session-strict
A /etc/apparmor.d/abstractions/dbus-strict
A /etc/apparmor.d/abstractions/dconf
A /etc/apparmor.d/abstractions/dovecot-common
A /etc/apparmor.d/abstractions/dri-common
A /etc/apparmor.d/abstractions/dri-enumerate
A /etc/apparmor.d/abstractions/enchant
A /etc/apparmor.d/abstractions/exo-open
A /etc/apparmor.d/abstractions/fcitx
A /etc/apparmor.d/abstractions/fcitx-strict
A /etc/apparmor.d/abstractions/fonts
A /etc/apparmor.d/abstractions/freedesktop.org
A /etc/apparmor.d/abstractions/gio-open
A /etc/apparmor.d/abstractions/gnome
A /etc/apparmor.d/abstractions/gnupg
A /etc/apparmor.d/abstractions/gtk
A /etc/apparmor.d/abstractions/gvfs-open
A /etc/apparmor.d/abstractions/hosts_access
A /etc/apparmor.d/abstractions/ibus
A /etc/apparmor.d/abstractions/kde
A /etc/apparmor.d/abstractions/kde-globals-write
A /etc/apparmor.d/abstractions/kde-icon-cache-write
A /etc/apparmor.d/abstractions/kde-language-write
A /etc/apparmor.d/abstractions/kde-open5
A /etc/apparmor.d/abstractions/kerberosclient
A /etc/apparmor.d/abstractions/ldapclient
A /etc/apparmor.d/abstractions/libpam-systemd
A /etc/apparmor.d/abstractions/likewise
A /etc/apparmor.d/abstractions/mdns
A /etc/apparmor.d/abstractions/mesa
A /etc/apparmor.d/abstractions/mir
A /etc/apparmor.d/abstractions/mozc
A /etc/apparmor.d/abstractions/mysql
A /etc/apparmor.d/abstractions/nameservice
A /etc/apparmor.d/abstractions/nis
A /etc/apparmor.d/abstractions/nss-systemd
A /etc/apparmor.d/abstractions/nvidia
A /etc/apparmor.d/abstractions/opencl
A /etc/apparmor.d/abstractions/opencl-common
A /etc/apparmor.d/abstractions/opencl-intel
A /etc/apparmor.d/abstractions/opencl-mesa
A /etc/apparmor.d/abstractions/opencl-nvidia
A /etc/apparmor.d/abstractions/opencl-pocl
A /etc/apparmor.d/abstractions/openssl
A /etc/apparmor.d/abstractions/orbit2
A /etc/apparmor.d/abstractions/p11-kit
A /etc/apparmor.d/abstractions/perl
A /etc/apparmor.d/abstractions/php
A /etc/apparmor.d/abstractions/php-worker
A /etc/apparmor.d/abstractions/php5
A /etc/apparmor.d/abstractions/postfix-common
A /etc/apparmor.d/abstractions/private-files
A /etc/apparmor.d/abstractions/private-files-strict
A /etc/apparmor.d/abstractions/python
A /etc/apparmor.d/abstractions/qt5
A /etc/apparmor.d/abstractions/qt5-compose-cache-write
A /etc/apparmor.d/abstractions/qt5-settings-write
A /etc/apparmor.d/abstractions/recent-documents-write
A /etc/apparmor.d/abstractions/ruby
A /etc/apparmor.d/abstractions/samba
A /etc/apparmor.d/abstractions/smbpass
A /etc/apparmor.d/abstractions/ssl_certs
A /etc/apparmor.d/abstractions/ssl_keys
A /etc/apparmor.d/abstractions/svn-repositories
A /etc/apparmor.d/abstractions/ubuntu-bittorrent-clients
A /etc/apparmor.d/abstractions/ubuntu-browsers
A /etc/apparmor.d/abstractions/ubuntu-browsers.d/chromium-browser
A /etc/apparmor.d/abstractions/ubuntu-browsers.d/java
A /etc/apparmor.d/abstractions/ubuntu-browsers.d/kde
A /etc/apparmor.d/abstractions/ubuntu-browsers.d/mailto
A /etc/apparmor.d/abstractions/ubuntu-browsers.d/multimedia
A /etc/apparmor.d/abstractions/ubuntu-browsers.d/plugins-common
A /etc/apparmor.d/abstractions/ubuntu-browsers.d/productivity
A /etc/apparmor.d/abstractions/ubuntu-browsers.d/text-editors
A /etc/apparmor.d/abstractions/ubuntu-browsers.d/ubuntu-integration
A /etc/apparmor.d/abstractions/ubuntu-browsers.d/ubuntu-integration-xul
A /etc/apparmor.d/abstractions/ubuntu-browsers.d/user-files
d /etc/apparmor.d/abstractions/ubuntu-browsers.d
A /etc/apparmor.d/abstractions/ubuntu-console-browsers
A /etc/apparmor.d/abstractions/ubuntu-console-email
A /etc/apparmor.d/abstractions/ubuntu-email
A /etc/apparmor.d/abstractions/ubuntu-feed-readers
A /etc/apparmor.d/abstractions/ubuntu-gnome-terminal
A /etc/apparmor.d/abstractions/ubuntu-helpers
A /etc/apparmor.d/abstractions/ubuntu-konsole
A /etc/apparmor.d/abstractions/ubuntu-media-players
A /etc/apparmor.d/abstractions/ubuntu-unity7-base
A /etc/apparmor.d/abstractions/ubuntu-unity7-launcher
A /etc/apparmor.d/abstractions/ubuntu-unity7-messaging
A /etc/apparmor.d/abstractions/ubuntu-xterm
A /etc/apparmor.d/abstractions/user-download
A /etc/apparmor.d/abstractions/user-mail
A /etc/apparmor.d/abstractions/user-manpages
A /etc/apparmor.d/abstractions/user-tmp
A /etc/apparmor.d/abstractions/user-write
A /etc/apparmor.d/abstractions/video
A /etc/apparmor.d/abstractions/vulkan
A /etc/apparmor.d/abstractions/wayland
A /etc/apparmor.d/abstractions/web-data
A /etc/apparmor.d/abstractions/winbind
A /etc/apparmor.d/abstractions/wutmp
A /etc/apparmor.d/abstractions/xad
A /etc/apparmor.d/abstractions/xdg-desktop
A /etc/apparmor.d/abstractions/xdg-open
d /etc/apparmor.d/abstractions
A /etc/apparmor.d/lsb_release
A /etc/apparmor.d/nvidia_modprobe
A /etc/apparmor.d/tunables/alias
A /etc/apparmor.d/tunables/apparmorfs
A /etc/apparmor.d/tunables/dovecot
A /etc/apparmor.d/tunables/etc
A /etc/apparmor.d/tunables/global
A /etc/apparmor.d/tunables/home
A /etc/apparmor.d/tunables/home.d/ubuntu
A /etc/apparmor.d/tunables/home.d/site.local
d /etc/apparmor.d/tunables/home.d
A /etc/apparmor.d/tunables/kernelvars
A /etc/apparmor.d/tunables/multiarch
A /etc/apparmor.d/tunables/multiarch.d/site.local
d /etc/apparmor.d/tunables/multiarch.d
A /etc/apparmor.d/tunables/proc
A /etc/apparmor.d/tunables/run
A /etc/apparmor.d/tunables/securityfs
A /etc/apparmor.d/tunables/share
A /etc/apparmor.d/tunables/sys
A /etc/apparmor.d/tunables/xdg-user-dirs
A /etc/apparmor.d/tunables/xdg-user-dirs.d/site.local
d /etc/apparmor.d/tunables/xdg-user-dirs.d
d /etc/apparmor.d/tunables
A /etc/apparmor.d/usr.bin.man
A /etc/apparmor.d/usr.bin.tcpdump
A /etc/apparmor.d/usr.lib.snapd.snap-confine.real
d /etc/apparmor.d
A /etc/dhcp/debug
A /etc/dhcp/dhclient-enter-hooks.d/resolved-enter
s /etc/dhcp/dhclient-enter-hooks.d/debug
d /etc/dhcp/dhclient-enter-hooks.d
s /etc/dhcp/dhclient-exit-hooks.d/debug
A /etc/dhcp/dhclient-exit-hooks.d/resolved
A /etc/dhcp/dhclient-exit-hooks.d/rfc3442-classless-routes
A /etc/dhcp/dhclient-exit-hooks.d/timesyncd
A /etc/dhcp/dhclient-exit-hooks.d/hook-dhclient
d /etc/dhcp/dhclient-exit-hooks.d
A /etc/dhcp/dhclient.conf
d /etc/dhcp
A /etc/depmod.d/ubuntu.conf
d /etc/depmod.d
A /etc/modprobe.d/blacklist-ath_pci.conf
A /etc/modprobe.d/blacklist-firewire.conf
A /etc/modprobe.d/blacklist-framebuffer.conf
A /etc/modprobe.d/blacklist-rare-network.conf
A /etc/modprobe.d/blacklist.conf
A /etc/modprobe.d/iwlwifi.conf
A /etc/modprobe.d/mdadm.conf
d /etc/modprobe.d
A /etc/gshadow-
A /etc/newt/palette.original
A /etc/newt/palette.ubuntu
s /etc/newt/palette
d /etc/newt
A /etc/locale.alias
A /etc/logrotate.conf
A /etc/mime.types
A /etc/ethertypes
A /etc/protocols
A /etc/rpc
A /etc/services
A /etc/netplan/50-cloud-init.yaml
A /etc/netplan/50-vagrant.yaml
d /etc/netplan
d /etc/networkd-dispatcher/carrier.d
d /etc/networkd-dispatcher/degraded.d
d /etc/networkd-dispatcher/dormant.d
d /etc/networkd-dispatcher/no-carrier.d
d /etc/networkd-dispatcher/off.d
d /etc/networkd-dispatcher/routable.d
d /etc/networkd-dispatcher
A /etc/logcheck/ignore.d.server/rsyslog
A /etc/logcheck/ignore.d.server/gpg-agent
A /etc/logcheck/ignore.d.server/libsasl2-modules
A /etc/logcheck/ignore.d.server/mdadm
d /etc/logcheck/ignore.d.server
A /etc/logcheck/violations.d/mdadm
d /etc/logcheck/violations.d
d /etc/logcheck
A /etc/rsyslog.conf
A /etc/rsyslog.d/50-default.conf
A /etc/rsyslog.d/20-ufw.conf
A /etc/rsyslog.d/21-cloudinit.conf
d /etc/rsyslog.d
A /etc/ca-certificates.conf
A /etc/fuse.conf
A /etc/hosts.allow
A /etc/hosts.deny
A /etc/shells
A /etc/ubuntu-advantage/help_data.yaml
A /etc/ubuntu-advantage/uaclient.conf
d /etc/ubuntu-advantage
A /etc/update-manager/release-upgrades.d/ubuntu-advantage-upgrades.cfg
d /etc/update-manager/release-upgrades.d
A /etc/update-manager/meta-release
A /etc/update-manager/release-upgrades
d /etc/update-manager
A /etc/lvm/lvm.conf
A /etc/lvm/lvmlocal.conf
A /etc/lvm/profile/cache-mq.profile
A /etc/lvm/profile/cache-smq.profile
A /etc/lvm/profile/command_profile_template.profile
A /etc/lvm/profile/lvmdbusd.profile
A /etc/lvm/profile/metadata_profile_template.profile
A /etc/lvm/profile/thin-generic.profile
A /etc/lvm/profile/thin-performance.profile
A /etc/lvm/profile/vdo-small.profile
d /etc/lvm/profile
d /etc/lvm
A /etc/ucf.conf
d /etc/udev/hwdb.d
A /etc/udev/rules.d/70-snap.snapd.rules
d /etc/udev/rules.d
A /etc/udev/udev.conf
d /etc/udev
A /etc/vim/vimrc
A /etc/vim/vimrc.tiny
d /etc/vim
A /etc/iscsi/iscsid.conf
A /etc/iscsi/initiatorname.iscsi
d /etc/iscsi
d /etc/X11/xkb
A /etc/X11/Xsession.d/20dbus_xdg-runtime
A /etc/X11/Xsession.d/90gpg-agent
d /etc/X11/Xsession.d
d /etc/X11
A /etc/nsswitch.conf
A /etc/modules
A /etc/ca-certificates.conf.dpkg-old
A /etc/timezone
A /etc/inputrc
A /etc/ssh/sshd_config
A /etc/ssh/ssh_config
d /etc/ssh/ssh_config.d
A /etc/ssh/moduli
d /etc/ssh/sshd_config.d
A /etc/ssh/ssh_import_id
A /etc/ssh/ssh_host_rsa_key
A /etc/ssh/ssh_host_rsa_key.pub
A /etc/ssh/ssh_host_dsa_key
A /etc/ssh/ssh_host_dsa_key.pub
A /etc/ssh/ssh_host_ecdsa_key
A /etc/ssh/ssh_host_ecdsa_key.pub
A /etc/ssh/ssh_host_ed25519_key
A /etc/ssh/ssh_host_ed25519_key.pub
d /etc/ssh
A /etc/python3/debian_config
d /etc/python3
A /etc/ufw/applications.d/openssh-server
d /etc/ufw/applications.d
A /etc/ufw/sysctl.conf
A /etc/ufw/before.rules
A /etc/ufw/before6.rules
A /etc/ufw/after.rules
A /etc/ufw/after6.rules
A /etc/ufw/user.rules
A /etc/ufw/user6.rules
A /etc/ufw/before.init
A /etc/ufw/after.init
A /etc/ufw/ufw.conf
d /etc/ufw
s /etc/vtrgb
A /etc/perl/Net/libnet.cfg
d /etc/perl/Net
d /etc/perl
d /etc/update-notifier
A /etc/vmware-tools/poweroff-vm-default
A /etc/vmware-tools/poweron-vm-default
A /etc/vmware-tools/resume-vm-default
A /etc/vmware-tools/scripts/vmware/network
d /etc/vmware-tools/scripts/vmware
d /etc/vmware-tools/scripts
A /etc/vmware-tools/statechange.subr
A /etc/vmware-tools/suspend-vm-default
A /etc/vmware-tools/tools.conf
A /etc/vmware-tools/tools.conf.example
A /etc/vmware-tools/vgauth/schemas/XMLSchema-hasFacetAndProperty.xsd
A /etc/vmware-tools/vgauth/schemas/XMLSchema-instance.xsd
A /etc/vmware-tools/vgauth/schemas/XMLSchema.dtd
A /etc/vmware-tools/vgauth/schemas/XMLSchema.xsd
A /etc/vmware-tools/vgauth/schemas/catalog.xml
A /etc/vmware-tools/vgauth/schemas/datatypes.dtd
A /etc/vmware-tools/vgauth/schemas/saml-schema-assertion-2.0.xsd
A /etc/vmware-tools/vgauth/schemas/xenc-schema.xsd
A /etc/vmware-tools/vgauth/schemas/xml.xsd
A /etc/vmware-tools/vgauth/schemas/xmldsig-core-schema.xsd
d /etc/vmware-tools/vgauth/schemas
d /etc/vmware-tools/vgauth
A /etc/vmware-tools/vgauth.conf
d /etc/vmware-tools
A /etc/bash_completion
A /etc/zsh_command_not_found
A /etc/magic
A /etc/magic.mime
A /etc/groff/man.local
A /etc/groff/mdoc.local
d /etc/groff
A /etc/hdparm.conf
A /etc/manpath.config
A /etc/nanorc
A /etc/nftables.conf
A /etc/cryptsetup-initramfs/conf-hook
d /etc/cryptsetup-initramfs
A /etc/wgetrc
A /etc/apport/blacklist.d/README.blacklist
A /etc/apport/blacklist.d/apport
d /etc/apport/blacklist.d
A /etc/apport/crashdb.conf
d /etc/apport
A /etc/bash_completion.d/apport_completion
A /etc/bash_completion.d/git-prompt
d /etc/bash_completion.d
A /etc/byobu/backend
A /etc/byobu/socketdir
d /etc/byobu
A /etc/crypttab
A /etc/initramfs-tools/modules
A /etc/initramfs-tools/update-initramfs.conf
d /etc/initramfs-tools/conf.d
d /etc/initramfs-tools/hooks
A /etc/initramfs-tools/initramfs.conf
d /etc/initramfs-tools/scripts/init-bottom
d /etc/initramfs-tools/scripts/init-premount
d /etc/initramfs-tools/scripts/init-top
d /etc/initramfs-tools/scripts/local-bottom
d /etc/initramfs-tools/scripts/local-premount
d /etc/initramfs-tools/scripts/local-top
d /etc/initramfs-tools/scripts/nfs-bottom
d /etc/initramfs-tools/scripts/nfs-premount
d /etc/initramfs-tools/scripts/nfs-top
d /etc/initramfs-tools/scripts/panic
d /etc/initramfs-tools/scripts
d /etc/initramfs-tools
A /etc/network/if-pre-up.d/ethtool
d /etc/network/if-pre-up.d
A /etc/network/if-up.d/ethtool
d /etc/network/if-up.d
d /etc/network
A /etc/grub.d/00_header
A /etc/grub.d/05_debian_theme
A /etc/grub.d/10_linux
A /etc/grub.d/10_linux_zfs
A /etc/grub.d/20_linux_xen
A /etc/grub.d/30_os-prober
A /etc/grub.d/30_uefi-firmware
A /etc/grub.d/40_custom
A /etc/grub.d/41_custom
A /etc/grub.d/README
A /etc/grub.d/01_track_initrdless_boot_fallback
d /etc/grub.d
A /etc/pm/sleep.d/10_grub-common
A /etc/pm/sleep.d/10_unattended-upgrades-hibernate
d /etc/pm/sleep.d
d /etc/pm
A /etc/libnl-3/classid
A /etc/libnl-3/pktloc
d /etc/libnl-3
d /etc/landscape
A /etc/libblockdev/conf.d/00-default.cfg
d /etc/libblockdev/conf.d
d /etc/libblockdev
A /etc/screenrc
A /etc/ldap/ldap.conf
d /etc/ldap
A /etc/shadow-
A /etc/subuid-
A /etc/multipath.conf
A /etc/overlayroot.conf
A /etc/usb_modeswitch.conf
A /etc/mdadm/mdadm.conf
d /etc/mdadm
d /etc/polkit-1/localauthority/10-vendor.d
d /etc/polkit-1/localauthority/20-org.d
d /etc/polkit-1/localauthority/30-site.d
d /etc/polkit-1/localauthority/50-local.d
d /etc/polkit-1/localauthority/90-mandatory.d
d /etc/polkit-1/localauthority
A /etc/polkit-1/localauthority.conf.d/50-localauthority.conf
A /etc/polkit-1/localauthority.conf.d/51-ubuntu-admin.conf
d /etc/polkit-1/localauthority.conf.d
d /etc/polkit-1
A /etc/needrestart/conf.d/README.needrestart
d /etc/needrestart/conf.d
A /etc/needrestart/hook.d/10-dpkg
A /etc/needrestart/hook.d/20-rpm
A /etc/needrestart/hook.d/90-none
d /etc/needrestart/hook.d
A /etc/needrestart/iucode.sh
A /etc/needrestart/needrestart.conf
A /etc/needrestart/notify.conf
A /etc/needrestart/notify.d/200-write
A /etc/needrestart/notify.d/400-notify-send
A /etc/needrestart/notify.d/600-mail
A /etc/needrestart/notify.d/README.needrestart
d /etc/needrestart/notify.d
A /etc/needrestart/restart.d/README.needrestart
A /etc/needrestart/restart.d/dbus.service
A /etc/needrestart/restart.d/systemd-manager
A /etc/needrestart/restart.d/sysv-init
d /etc/needrestart/restart.d
d /etc/needrestart
A /etc/PackageKit/PackageKit.conf
A /etc/PackageKit/Vendor.conf
d /etc/PackageKit
A /etc/pollinate/entropy.ubuntu.com.pem
d /etc/pollinate
d /etc/sos/cleaner
d /etc/sos/extras.d
d /etc/sos/groups.d
d /etc/sos/presets.d
A /etc/sos/sos.conf
d /etc/sos
A /etc/NetworkManager/dispatcher.d/hook-network-manager
d /etc/NetworkManager/dispatcher.d
d /etc/NetworkManager
A /etc/cloud/build.info
A /etc/cloud/clean.d/README
d /etc/cloud/clean.d
A /etc/cloud/cloud.cfg
A /etc/cloud/cloud.cfg.d/05_logging.cfg
A /etc/cloud/cloud.cfg.d/README
A /etc/cloud/cloud.cfg.d/90_dpkg.cfg
d /etc/cloud/cloud.cfg.d
A /etc/cloud/templates/chef_client.rb.tmpl
A /etc/cloud/templates/chrony.conf.alpine.tmpl
A /etc/cloud/templates/chrony.conf.centos.tmpl
A /etc/cloud/templates/chrony.conf.cos.tmpl
A /etc/cloud/templates/chrony.conf.debian.tmpl
A /etc/cloud/templates/chrony.conf.fedora.tmpl
A /etc/cloud/templates/chrony.conf.freebsd.tmpl
A /etc/cloud/templates/chrony.conf.opensuse-leap.tmpl
A /etc/cloud/templates/chrony.conf.opensuse-microos.tmpl
A /etc/cloud/templates/chrony.conf.opensuse-tumbleweed.tmpl
A /etc/cloud/templates/chrony.conf.opensuse.tmpl
A /etc/cloud/templates/chrony.conf.photon.tmpl
A /etc/cloud/templates/chrony.conf.rhel.tmpl
A /etc/cloud/templates/chrony.conf.sle-micro.tmpl
A /etc/cloud/templates/chrony.conf.sle_hpc.tmpl
A /etc/cloud/templates/chrony.conf.sles.tmpl
A /etc/cloud/templates/chrony.conf.ubuntu.tmpl
A /etc/cloud/templates/host.mariner.tmpl
A /etc/cloud/templates/hosts.alpine.tmpl
A /etc/cloud/templates/hosts.arch.tmpl
A /etc/cloud/templates/hosts.debian.tmpl
A /etc/cloud/templates/hosts.freebsd.tmpl
A /etc/cloud/templates/hosts.gentoo.tmpl
A /etc/cloud/templates/hosts.photon.tmpl
A /etc/cloud/templates/hosts.redhat.tmpl
A /etc/cloud/templates/hosts.suse.tmpl
A /etc/cloud/templates/ntp.conf.alpine.tmpl
A /etc/cloud/templates/ntp.conf.debian.tmpl
A /etc/cloud/templates/ntp.conf.fedora.tmpl
A /etc/cloud/templates/ntp.conf.freebsd.tmpl
A /etc/cloud/templates/ntp.conf.opensuse.tmpl
A /etc/cloud/templates/ntp.conf.photon.tmpl
A /etc/cloud/templates/ntp.conf.rhel.tmpl
A /etc/cloud/templates/ntp.conf.sles.tmpl
A /etc/cloud/templates/ntp.conf.ubuntu.tmpl
A /etc/cloud/templates/ntpd.conf.openbsd.tmpl
A /etc/cloud/templates/resolv.conf.tmpl
A /etc/cloud/templates/sources.list.debian.tmpl
A /etc/cloud/templates/sources.list.ubuntu.tmpl
A /etc/cloud/templates/systemd.resolved.conf.tmpl
A /etc/cloud/templates/timesyncd.conf.tmpl
d /etc/cloud/templates
d /etc/cloud
d /etc/usb_modeswitch.d
A /etc/subuid
A /etc/group-
A /etc/gshadow
A /etc/group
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
root@client:~# borg extract borg@192.168.57.11:/var/backup/::etc-2026-12-14_12:00:15 etc/hostname
Enter passphrase for key ssh://borg@192.168.57.11/var/backup:
root@client:~# ls
BORG_KEY  etc  list_arh  snap
root@client:~# ls etc/
hostname
root@client:~#

```

