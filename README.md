# Vagrant-стенд c LDAP на базе FreeIPA

# Цель проекта
Научиться настраивать LDAP-сервер и подключать к нему LDAP-клиентов

# Введение

**LDAP** (**Lightweight Directory Access Protocol** — легковесный протокол доступа к каталогам) —  это протокол для хранения и получения данных из каталога с иерархической структурой.

LDAP не является протоколом аутентификации или авторизации 

С увеличением числа серверов затрудняется управление пользователями на этих сервере. LDAP решает задачу централизованного управления доступом. 

С помощью LDAP можно синхронизировать:
- UID пользователей
- Группы (GID)
- Домашние каталоги
- Общие настройки для хостов 
- И т. д. 

LDAP работает на следующих портах: 
- 389/TCP — без TLS/SSL
- 636/TCP — с TLS/SSL

**Основные компоненты LDAP**

![[Pasted image 20261201100437.png]]

- **Атрибуты** — пара «ключ-значение». Пример атрибута: mail: admin@example.com
- **Записи (entry)** — набор атрибутов под именем, используемый для описания чего-либо

Пример записи:
```
dn: sn=Ivanov, ou=people, dc=digitalocean,dc=com
objectclass: person
sn: Ivanov
cn: Ivan Ivanov
```

- **Data Information Tree (DIT)** — организационная структура, где каждая запись имеет ровно одну родительскую запись и под ней может находиться любое количество дочерних записей. Запись верхнего уровня — исключение

На основе LDAP построено много решений, например: Microsoft Active Directory, OpenLDAP, FreeIPA и т. д.

В данной лабораторной работе будет рассмотрена установка и настройка FreeIPA. FreeIPA — это готовое решение, включающее в себе:
- Сервер LDAP на базе Novell 389 DS c предустановленными схемами
- Сервер Kerberos
- Предустановленный BIND с хранилищем зон в LDAP
- Web-консоль управления

# Практическая часть

## Создаем vagrantfile

Создадим Vagrantfile, в котором будут указаны параметры наших ВМ:
```ruby
    # Указываем ОС, версию, количество ядер и ОЗУ
    config.vm.box = "almalinux/8"
#    config.vm.box_version = "20210210.0"
 
    config.vm.provider :virtualbox do |v|
      v.memory = 2048
      v.cpus = 2
    end
  
    # Указываем имена хостов и их IP-адреса
    boxes = [
      { :name => "ipa.otus.lan",
        :ip => "192.168.57.10",
      },
      { :name => "client1.otus.lan",
        :ip => "192.168.57.11",
      },
      { :name => "client2.otus.lan",
        :ip => "192.168.57.12",
      }
    ]
    # Цикл запуска виртуальных машин
    boxes.each do |opts|
      config.vm.define opts[:name] do |config|
        config.vm.hostname = opts[:name]
        config.vm.network "private_network", ip: opts[:ip]
      end
    end
  end

```

После создания vagrantfile, запустим виртуальные машины командой:
```bash
vagrant up
```

```ad-info
Будут созданы 3 виртуальных машины с ОС `almalinux/8`. Каждая ВМ будет иметь по 2ГБ ОЗУ и по два ядра CPU. 
```

## Установка FreeIPA сервера

Для начала нам необходимо настроить FreeIPA-сервер. Подключимся к нему по SSH с помощью команды: `vagrant ssh ipa.otus.lan` и перейдём в root-пользователя: `sudo -i`
```bash
vagrant ssh ipa.otus.lan
```

```bash
sudo -i
```

### Начнем настройку FreeIPA-сервера:

- **Установим часовой пояс:**
```bash
timedatectl set-timezone Europe/Moscow
```

- **Установим утилиту chrony:**
```bash
dnf install -y chrony
```

- **Запустим chrony и добавим его в автозагрузку:**
```bash
systemctl enable chronyd —now
```

- **Если требуется, поменяем имя нашего сервера:**
```bash
hostnamectl set-hostname <имя сервера>
```

```ad-note
В нашм случае данного действия не требуется, так как уже указаны корректные имена в Vagrantfile
```

- **Выключим Firewall:**
```bash
systemctl stop firewalld
```

- **Отключаем автозапуск Firewalld:**
```
systemctl disable firewalld
```

- **Остановим Selinux:**
```bash
setenforce 0
```

- **Поменяем в файле `/etc/selinux/config`, параметр Selinux на `disabled`**
```bash
nano /etc/selinux/config
```

```
# This file controls the state of SELinux on the system.
# SELINUX= can take one of these three values:
#     enforcing - SELinux security policy is enforced.
#     permissive - SELinux prints warnings instead of enforcing.
#     disabled - No SELinux policy is loaded.
SELINUX=disabled
# SELINUXTYPE= can take one of these three values:
#     targeted - Targeted processes are protected,
#     minimum - Modification of targeted policy. Only selected processes are protected. 
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted
```

- **Добавим запись в файл `/etc/hosts`.**  Для дальнейшей настройки FreeIPA нам потребуется, чтобы DNS-сервер хранил запись о нашем LDAP-сервере. В нашем случае мы не будем настраивать отдельный DNS-сервер и просто добавим запись в файл `/etc/hosts`
```bash
nano /etc/hosts
```

```
127.0.0.1   localhost localhost.localdomain 
127.0.1.1 ipa.otus.lan ipa
192.168.57.10 ipa.otus.lan ipa
```

- **Установим модуль DL1:**
```bash
dnf install -y @idm:DL1
```

- **Установим FreeIPA-сервер:**
```bash
dnf install -y ipa-server
```

- **Запустим скрипт установки:**
```bash
ipa-server-install
```

*Далее, нам потребуется указать параметры нашего LDAP-сервера, после ввода каждого параметра нажимаем Enter, если нас устраивает параметр, указанный в квадратных скобках, то можно сразу нажимать Enter:*

```
Do you want to configure integrated DNS (BIND)? [no]: no
Server host name [ipa.otus.lan]: <Нажимаем Enter>
Please confirm the domain name [otus.lan]: <Нажимем Enter>
Please provide a realm name [OTUS.LAN]: <Нажимаем Enter>
Directory Manager password: <Указываем пароль минимум 8 символов>
Password (confirm): <Дублируем указанный пароль>
IPA admin password: <Указываем пароль минимум 8 символов>
Password (confirm): <Дублируем указанный пароль>
NetBIOS domain name [OTUS]: <Нажимаем Enter>
Do you want to configure chrony with NTP server or pool address? [no]: no
The IPA Master Server will be configured with:
Hostname:       ipa.otus.lan
IP address(es): 192.168.57.10
Domain name:    otus.lan
Realm name:     OTUS.LAN

The CA will be configured with:
Subject DN:   CN=Certificate Authority,O=OTUS.LAN
Subject base: O=OTUS.LAN
Chaining:     self-signed
Проверяем параметры, если всё устраивает, то нажимаем yes
Continue to configure the system with these values? [no]: yes
```

*Далее начнется процесс установки. Процесс установки занимает примерно 10-15 минут (иногда время может быть другим). Если мастер успешно выполнит настройку FreeIPA то в конце мы получим сообщение: 
The ipa-server-install command was successful*

При вводе параметров установки мы вводили 2 пароля:
- Directory Manager password — это пароль администратора сервера каталогов, У этого пользователя есть полный доступ к каталогу.
- IPA admin password — пароль от пользователя FreeIPA admin

После успешной установки FreeIPA, проверим, что сервер Kerberos может выдать нам билет:

```bash
[root@ipa ~]# kinit admin
Password for admin@OTUS.LAN: #Указываем Directory Manager password
[root@ipa ~]# klist          #Запросим список билетов Kerberos
Ticket cache: KCM:0
Default principal: admin@OTUS.LAN

Valid starting       Expires              Service principal
12/08/2026 21:00:41  12/09/2026 20:56:30  krbtgt/OTUS.LAN@OTUS.LAN
[root@ipa ~]# 
```

```ad-info
Для удаление полученного билета воспользуемся командой: `kdestroy`
```

Мы можем зайти в Web-интерфейс нашего FreeIPA-сервера, для этого на нашей хостой машине нужно прописать следующую строку в файле Hosts:
```
192.168.57.10 ipa.otus.lan
```

```ad-info
В Unix-based системах файл хост находится по адресу `/etc/hosts`, в Windows — `c:\Windows\System32\Drivers\etc\hosts`. Для добавления строки потребуются права администратора.
```

После добавления DNS-записи откроем c нашей хост-машины веб-страницу:
```
https://ipa.otus.lan/
```

![[Pasted image 20261208210449.png]]

Откроется окно управления FreeIPA-сервером. В имени пользователя укажем admin, в пароле укажем наш IPA admin password и нажмём войти.

![[Pasted image 20261208210849.png]]

Откроется веб-консоль управления FreeIPA. Данные во FreeIPA можно вносить как через веб-консоль, так и средствами командной строки.

На этом установка и настройка FreeIPA-сервера завершена.

## Ansible playbook для конфигурации клиента

Настройка клиента похожа на настройку сервера. На хосте также нужно:
- Настроить синхронизацию времени и часовой пояс
- Настроить (или отключить) firewall
- Настроить (или отключить) SElinux
- В файле hosts должна быть указана запись с FreeIPA-сервером и хостом

Хостов, которые требуется добавить к серверу может быть много, для упрощения нашей работы выполним настройки с помощью Ansible:
```bash
mkdir ansible
```

В каталоге ansible создадим файл `hosts` со следующими параметрами:
```bash
[clients]
client1.otus.lan ansible_host=192.168.57.11 ansible_user=vagrant ansible_ssh_private_key_file=./.vagrant/machines/client1.otus.lan/virtualbox/private_key
client2.otus.lan ansible_host=192.168.57.12 ansible_user=vagrant ansible_ssh_private_key_file=./.vagrant/machines/client2.otus.lan/virtualbox/private_key
```

Файл содержит группу clients в которой прописаны 2 хоста: 
- client1.otus.lan
- client2.otus.lan
Также указаны и ip-адреса, имя пользователя от которого будет логин и ssh-ключ.

Далее создадим файл **provision.yml** в котором непосредственно будет выполняться настройка клиентов:
```ruby
- name: Base set up
  hosts: all
  #Выполнять действия от root-пользователя
  become: yes
  tasks:
  #Установка текстового редактора Vim и chrony
  - name: install softs on CentOS
    dnf:
      name:
        - vim
        - chrony
      state: present
      update_cache: true
  
  #Отключение firewalld и удаление его из автозагрузки
  - name: disable firewalld
    service:
      name: firewalld
      state: stopped
      enabled: false
  
  #Отключение SElinux из автозагрузки
  #Будет применено после перезагрузки
  - name: disable SElinux
    selinux:
      state: disabled
  
  #Отключение SElinux до перезагрузки
  - name: disable SElinux now
    shell: setenforce 0

  #Установка временной зоны Европа/Москва    
  - name: Set up timezone
    timezone:
      name: "Europe/Moscow"
  
  #Запуск службы Chrony, добавление её в автозагрузку
  - name: enable chrony
    service:
      name: chronyd
      state: restarted
      enabled: true
  
  - name: change /etc/hosts
    template:
      src: hosts.j2
      dest: /etc/hosts
      owner: root
      group: root
      mode: 0644

- name: Configure IPA clients
  hosts: clients
  become: yes
  tasks:

    - name: install module ipa-client
      dnf:
        name:
          - freeipa-client
        state: present
        update_cache: true

    - name: add host to ipa-server
      shell: echo -e "yes\nyes" | ipa-client-install --mkhomedir --domain=OTUS.LAN --server=ipa.otus.lan --no-ntp -p admin -w otus2022
```

**Template файла `/etc/hosts` выглядит следующим образом:**
```bash
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
192.168.57.10 ipa.otus.lan ipa
```

Почти все модули нам уже знакомы, давайте подробнее остановимся на последней команде
```bash
echo -e "yes\nyes" | ipa-client-install --mkhomedir --domain=OTUS.LAN --server=ipa.otus.lan --no-ntp -p admin -w otus2022
```

При добавлении хоста к домену мы можем просто ввести команду:
```bash
ipa-client-install
```

и следовать мастеру подключения к FreeIPA-серверу (как было ранее).

Однако команда позволяет нам сразу задать требуемые нам параметры:
--domain — имя домена
--server — имя FreeIPA-сервера
--no-ntp — не настраивать дополнительно ntp (мы уже настроили chrony)
-p — имя админа домена
-w — пароль администратора домена (IPA password)
--mkhomedir — создать директории пользователей при их первом логине

Если мы сразу укажем все параметры, то можем добавить эту команду в Ansible и автоматизировать процесс добавления хостов в домен. 

Альтернативным вариантом мы можем найти на GitHub отдельные модули по подключениею хостов к FreeIPA-сервер. 

После подключения хостов к FreeIPA-сервер нужно проверить, что мы можем получить билет от Kerberos сервера: 
```bash
kinit admin
```
Если подключение выполнено правильно, то мы сможем получить билет, после ввода пароля.


Давайте проверим работу LDAP, для этого на сервере FreeIPA создадим пользователя и попробуем залогиниться к клиенту:
- Авторизируемся на сервере:
```bash
kinit admin
```

- Создадим пользователя otus-user
```
[root@ipa ~]# kinit admin
Password for admin@OTUS.LAN: 
[root@ipa ~]# 
[root@ipa ~]# ipa user-add otus-user --first=Otus --last=User --password
Password: 
Enter Password again to verify: 
----------------------
Added user "otus-user"
----------------------
  User login: otus-user
  First name: Otus
  Last name: User
  Full name: Otus User
  Display name: Otus User
  Initials: OU
  Home directory: /home/otus-user 
  GECOS: Otus User
  Login shell: /bin/sh
  Principal name: otus-user@OTUS.LAN
  Principal alias: otus-user@OTUS.LAN
  User password expiration: 20261208182036Z
  Email address: otus-user@otus.lan
  UID: 1493800003
  GID: 1493800003
  Password: True
  Member of groups: ipausers
  Kerberos keys available: True
[root@ipa ~]# 
```

## Настроим client

- **Установим `freeipa-client`**
```bash
dnf install freeipa-client
```

- Добавим хост к серверу
```bash
ipa-client-install
```

```bash
[root@client1 ~]# ipa-client-install
This program will set up IPA client.
Version 4.9.13

DNS discovery failed to determine your DNS domain
Provide the domain name of your IPA server (ex: example.com): OTUS.LAN
Provide your IPA server name (ex: ipa.example.com): ipa.otus.lan
The failure to use DNS to find your IPA server indicates that your resolv.conf file is not properly configured.
Autodiscovery of servers for failover cannot work with this configuration.
If you proceed with the installation, services will be configured to always access the discovered server for all operations and will not fail over
 to other servers in case of failure.
Proceed with fixed values and no DNS discovery? [no]: yes
Do you want to configure chrony with NTP server or pool address? [no]: no
Client hostname: client1.otus.lan
Realm: OTUS.LAN
DNS Domain: OTUS.LAN
IPA Server: ipa.otus.lan
BaseDN: dc=otus,dc=lan

Continue to configure the system with these values? [no]: yes
Synchronizing time
No SRV records of NTP servers found and no NTP server or pool address was provided.
Using default chrony configuration.
Attempting to sync time with chronyc.
Time synchronization was successful.
User authorized to enroll computers: admin
Password for admin@OTUS.LAN:
Successfully retrieved CA cert
    Subject:     CN=Certificate Authority,O=OTUS.LAN
    Issuer:      CN=Certificate Authority,O=OTUS.LAN
    Valid From:  2026-12-09 08:39:28
    Valid Until: 2046-12-09 08:39:28

Enrolled in IPA realm OTUS.LAN
Created /etc/ipa/default.conf
Configured /etc/sssd/sssd.conf
Systemwide CA database updated.
Hostname (client1.otus.lan) does not have A/AAAA record.
Failed to update DNS records.
Missing A/AAAA record(s) for host client1.otus.lan: 192.168.57.11.
Missing reverse record(s) for address(es): 192.168.57.11.
Adding SSH public key from /etc/ssh/ssh_host_rsa_key.pub
Adding SSH public key from /etc/ssh/ssh_host_ecdsa_key.pub
Adding SSH public key from /etc/ssh/ssh_host_ed25519_key.pub
Could not update DNS SSHFP records.
SSSD enabled
Configured /etc/openldap/ldap.conf
Configured /etc/ssh/ssh_config
Configured /etc/ssh/sshd_config
Configuring OTUS.LAN as NIS domain.
Configured /etc/krb5.conf for IPA realm OTUS.LAN
Client configuration complete.
The ipa-client-install command was successful
```


На хосте client1 или client2 выполним команду:
```bash
kinit otus-user
```

```bash
[root@client1 ~]# kinit otus-user
Password for otus-user@OTUS.LAN:
Password expired.  You must change it now.
Enter new password:
Enter it again:
[root@client1 ~]#
```

![[Screenshot 2026-12-09 at 17-57-44 Identity Management.png]]

Система запросит у нас пароль и попросит ввести новый пароль. 

На этом процесс добавления хостов к FreeIPA-серверу завершен.

# Готово
