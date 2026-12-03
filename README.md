# easy-ansible: настройка Debian-подобных дистрибутивов

Ansible-плейбук, который за один запуск приводит свежий **Debian-подобный
дистрибутив (Debian 13+, Ubuntu 24.04+)** к безопасному и удобному состоянию:
обновления, защита SSH от перебора (fail2ban), Docker, сетевая и ядерная
оптимизация. Подходит и для домашнего компьютера, и для сервера (VPS);
запускается на самой машине или удалённо.

- [Что делает](#что-делает)
- [Как это устроено](#как-это-устроено)
- [Перед запуском](#перед-запуском)
- [Запуск](#запуск)
- [Запуск на домашнем компьютере](#запуск-на-домашнем-компьютере-или-домашнем-сервере)
- [Запуск на сервере (VPS)](#запуск-на-сервере-vps)
- [Повторный запуск и изменение настроек](#повторный-запуск-и-изменение-настроек)
- [Переменные](#переменные)
- [Что именно настраивается](#что-именно-настраивается)
- [SSH](#ssh)
- [Дополнительная защита](#дополнительная-защита-всё-выключено-по-умолчанию)
- [Предполётные проверки](#предполётные-проверки-preflight)
- [Теги](#теги)
- [Проверка результата](#проверка-результата)
- [Откат изменений](#откат-изменений)
- [Если что-то пошло не так](#если-что-то-пошло-не-так)
- [Безопасность и ограничения](#безопасность-и-ограничения)
- [Структура проекта](#структура-проекта)

## Что делает

1. Проверяет ОС и до любых изменений прогоняет предполётные проверки.
2. Обновляет все пакеты (`apt dist-upgrade`) и ставит нужное: `sudo`, `curl`,
   `wget`, `git`, `mtr`, `chrony`, `zram-tools`, `fail2ban`, `needrestart` и
   официальный Docker CE. Включает автообновления.
3. Проверяет, что `admin_user` состоит в группе `sudo`. Если пользователя нет,
   создаёт его (с паролем и/или SSH-ключами, если они заданы).
4. Включает fail2ban для SSH (jail `sshd`): адрес, с которого несколько раз
   подряд не удалось войти, банится на время. Свои адреса можно внести в
   исключения.
5. Включает BBR, защитные сетевые sysctl, zram-swap и лимит журнала
   `journald`. IPv6 по умолчанию отключается (можно оставить).
6. Firewall (UFW) по умолчанию **выключен**: плейбук его не трогает. Чтобы
   включить, задайте `firewall_enabled: true` в `vars.yml`: входящие закроются,
   откроются SSH и порты из `firewall_allowed_ports`.
7. Конфигурацию sshd по умолчанию **не меняет**. Закрыть вход по паролю,
   сменить порт и т. п. можно настройками `ssh_*` в `vars.yml`.
8. По желанию включает дополнительную защиту (sudo, политика паролей, auditd,
   AppArmor и др.; по умолчанию всё выключено).
9. Сообщает, нужна ли перезагрузка, и сохраняет итоги в
   `/etc/ansible-setup-summary.json`; `verify.yml` сверяет систему с ними.

Повторный запуск безопасен: плейбук идемпотентен и при неизменных настройках
ничего не меняет (кроме установки новых обновлений пакетов).

## Как это устроено

`site.yml` выполняется на всех хостах из inventory с правами root (`become`),
значения берутся из `vars.yml`. Любая ошибка сразу останавливает весь запуск.

1. **Предварительные задачи:** проверка ОС, `admin_user`, формата
   `firewall_allowed_ports`, затем роль `preflight` (см.
   «[Предполётные проверки](#предполётные-проверки-preflight)»). С
   `-e preflight_only=true` на этом всё заканчивается.
2. **Роли по порядку:**

   | Роль | Что делает |
   |---|---|
   | `base` | отключает LLMNR/mDNS, лимит `journald`, обновление и пакеты, needrestart, unattended-upgrades, chrony |
   | `admin_user` | группа sudo, создание пользователя, ключи, беспарольный sudo |
   | `hardening` | дополнительная защита (всё выключено по умолчанию) |
   | `ssh` | drop-in для sshd, порт; по умолчанию ничего не делает |
   | `firewall` | UFW; только при `firewall_enabled: true` |
   | `kernel` | BBR, IPv6, sysctl hardening, GRUB, zram |
   | `fail2ban` | jail `sshd` |
   | `docker` | Docker CE, `daemon.json`, группа `docker`, очистка |

3. **Завершение:** применяются отложенные handlers (перезагрузка служб), при
   смене порта SSH проверяется, что sshd слушает новый порт (и по желанию
   закрывается старое правило), записывается `/etc/ansible-setup-summary.json`,
   печатается сводка и предупреждение о перезагрузке, если она нужна.

Настройки лежат в трёх местах, по возрастанию приоритета: `roles/*/defaults`
(значения роли), `group_vars/all.yml` (общее для нескольких ролей) и `vars.yml`
(ваши значения). Всё, что задано в `vars.yml`, перебивает значения из
`group_vars` и inventory. Ключ `-e` перебивает всё.

## Перед запуском

1. **Доступ к консоли.** Для сервера это панель VPS или IPMI, для домашней
   машины монитор или второй терминал. Если включить роль `firewall`, ошибка в
   портах может закрыть доступ по сети.
2. **Первый запуск долгий:** обновляются все пакеты, ставится Docker. Не
   прерывайте его; после завершения при необходимости перезагрузитесь.
3. **Настройки.** Откройте `vars.yml` и раскомментируйте нужное. Файл
   подключается к плейбуку автоматически, ключи `-e` не нужны. Без правок
   работают значения по умолчанию; `admin_user` по умолчанию совпадает с
   пользователем, под которым вы запускаете плейбук. Не храните секреты (хэш
   пароля) в публичном репозитории.
4. **Ansible.** Нужен пакет `ansible` (в нём уже есть коллекции `ansible.posix`
   и `community.general`):

   ```bash
   sudo apt-get update && sudo apt-get install -y ansible git
   ```

   Если у вас только `ansible-core`, поставьте коллекции:
   `ansible-galaxy collection install -r requirements.yml`.

## Запуск

```bash
git clone https://github.com/FlexEbat/easy-ansible.git
cd easy-ansible
# при необходимости отредактируйте vars.yml
ansible-playbook site.yml
```

Больше ничего указывать не нужно: список машин берётся из `inventory.ini`
(см. `ansible.cfg`), настройки из `vars.yml`, а пароль `sudo` плейбук спросит
сам (`BECOME password:`; для root или `NOPASSWD` просто нажмите Enter).

| Команда | Что делает |
|---|---|
| `ansible-playbook site.yml` | обычный запуск с настройками из `vars.yml` |
| `ansible-playbook site.yml -e preflight_only=true` | только предполётные проверки, ничего не меняется |
| `ansible-playbook site.yml --tags fail2ban,kernel` | только часть плейбука (см. «[Теги](#теги)») |
| `ansible-playbook site.yml --check` | пробный прогон без изменений |
| `ansible-playbook verify.yml` | проверить результат |
| `ansible-playbook rollback.yml -e rollback_confirm=yes --tags fail2ban` | откатить часть настроек (см. «[Откат изменений](#откат-изменений)») |

## Запуск на домашнем компьютере или домашнем сервере

Подходит для ноутбука, десктопа или мини-ПК с Debian/Ubuntu. Плейбук
запускается **прямо на этой машине** под вашим пользователем с `sudo`: шаги те
же, что в разделе «Запуск», плюс `ansible-playbook verify.yml` в конце.

Для дома разумно задать в `vars.yml`:

| Что | Переменная |
|---|---|
| ваша домашняя сеть, чтобы fail2ban её не банил | `fail2ban_ignore_ips: [192.168.1.0/24]` |
| порты, к которым подключаются из дома (например, Samba); нужен `firewall_enabled: true` | `firewall_allowed_ports: [{port: 445, proto: tcp, from: 192.168.1.0/24}]` |
| оставить IPv6, если он нужен сети | `disable_ipv6: false` |
| порты Docker только на localhost | `docker_default_bind_ip: 127.0.0.1` |

Что учесть:

- **Firewall закроет входящие подключения из локальной сети** (Samba, Plex,
  Syncthing, KDE Connect и т. п.). Откройте нужное в `firewall_allowed_ports`;
  для ограничения источника есть поле `from`.
- **mDNS и LLMNR в `systemd-resolved` отключаются.** Обнаружение `*.local`
  через resolved перестанет работать (Avahi это не затрагивает).
- **Docker обходит firewall** (подробнее в «[Безопасность и
  ограничения](#безопасность-и-ограничения)»).
- **Перезагрузитесь после первого запуска**, если в итогах
  `Reboot required: True`: новое ядро и отключение IPv6 вступают в силу только
  после этого.
- **`verify.yml` на десктопе может показать FAIL «unexpected external TCP
  listeners».** Это значит, что какая-то служба слушает на всех интерфейсах
  (`sudo ss -ltnp` покажет, какая). Закройте её или откройте порт осознанно.

## Запуск на сервере (VPS)

Рекомендуемый порядок для нового сервера: **сначала настроить и зайти по
ключу, потом закрыть пароли**. Так вы не потеряете доступ.

### Вариант А. Прямо на сервере (через консоль или SSH под root)

```bash
# 1. Ansible и git
apt-get update && apt-get install -y ansible git

# 2. код
git clone https://github.com/FlexEbat/easy-ansible.git
cd easy-ansible

# 3. настройки: отредактируйте vars.yml (admin_user, ключ, порты), затем запуск
ansible-playbook site.yml

# 4. проверка
ansible-playbook verify.yml
```

Под root пароль `sudo` вводить не нужно (просто Enter), а `admin_user` задайте в
`vars.yml`. Пример для сервера:

```yaml
admin_user: admin                     # создастся, если его нет
admin_user_authorized_keys:
  - ssh-ed25519 AAAA... me@laptop     # ваш публичный ключ
admin_user_sudo_nopasswd: true        # пользователь входит по ключу, пароля у него нет
fail2ban_ignore_ips: [203.0.113.10]   # ваш адрес для управления
firewall_enabled: true                # firewall выключен по умолчанию
firewall_allowed_ports:
  - {port: 80}
  - {port: 443}
docker_default_bind_ip: 127.0.0.1
```

Если вы дали ключ новому пользователю, включите ему `sudo` без пароля
(`admin_user_sudo_nopasswd: true`): у учётки, которая входит по ключу, пароля
нет. Без ключа задайте хэш пароля (`admin_user_password_hash`). Если не задать
ни ключ, ни пароль, предполётная проверка остановит запуск, а при
`preflight_allow_locked_admin: true` пользователь создаётся **заблокированным**.

**Закройте вход по паролю** вторым запуском. Сначала проверьте вход по ключу в
**новой** терминальной сессии, текущую не закрывайте:

```bash
ssh admin@203.0.113.10        # должно пустить по ключу, без пароля
```

Затем задайте в `vars.yml`

```yaml
ssh_harden: true
ssh_password_auth: false
ssh_permit_root_login: "no"
```

и запустите `ansible-playbook site.yml` ещё раз. Плейбук откажется отключать
пароли, если у `admin_user` нет ключей в `authorized_keys`. Настройка
применяется через `reload`, текущие сессии не разрываются. Подробности в
разделе «[SSH](#ssh)».

### Вариант Б. Удалённо, с ноутбука

На ноутбуке нужен Ansible (`pip install ansible` или пакет дистрибутива) и
SSH-доступ к серверу с `sudo`.

```bash
git clone https://github.com/FlexEbat/easy-ansible.git
cd easy-ansible
ansible-galaxy collection install -r requirements.yml

# отредактируйте vars.yml

# собственный inventory
cat > prod.ini <<'EOF'
[servers]
prod-01 ansible_host=203.0.113.10 ansible_user=admin
EOF

ansible-playbook -i prod.ini site.yml

# проверка
ansible-playbook -i prod.ini verify.yml
```

- **Используйте свой `prod.ini`, а не `inventory.ini`.** В `inventory.ini` есть
  группа `[local]`, а в плейбуке `hosts: all`: запуск с ним настроил бы заодно и
  ваш ноутбук.
- Пароль `sudo` для `ansible_user` плейбук спросит сам (при `NOPASSWD` нажмите
  Enter).
- Закрывать вход по паролю нужно так же, как в варианте А: настройки `ssh_*` в
  `vars.yml`.
- Дополнительно откройте порты в firewall **у хостера** (облачные security
  groups): иначе трафик не дойдёт, как бы ни был настроен UFW.

## Повторный запуск и изменение настроек

Отредактируйте `vars.yml` и запустите плейбук ещё раз: применятся только
различия. Примеры:

| Что нужно | Как |
|---|---|
| открыть порт (нужен `firewall_enabled: true`) | добавить запись в `firewall_allowed_ports` |
| не банить свой адрес | добавить его в `fail2ban_ignore_ips` |
| оставить IPv6 | `disable_ipv6: false` (конфиги удалятся, IPv6 вернётся после перезагрузки) |
| выключить автообновления | `auto_updates_enabled: false` |
| вернуть вход по паролю | `ssh_harden: false` (drop-in удаляется) |
| не ставить `chrony` | `base_time_sync: false` |
| посмотреть, что получилось | `ansible-playbook verify.yml` и `cat /etc/ansible-setup-summary.json` |

### Тест в LXC-контейнере

Для отладки плейбука (не для реальной защиты):

```bash
tar -C "$HOME" -czf - easy-ansible | lxc exec linux-lab -- bash -lc 'tar -xzf - -C /root'
lxc exec linux-lab -- bash -lc 'cd /root/easy-ansible && apt-get install -y ansible && ansible-playbook site.yml'
lxc exec linux-lab -- bash -lc 'cd /root/easy-ansible && ansible-playbook verify.yml'
```

В контейнере kernel-настройки (BBR, sysctl, zram, параметры загрузки) только
записываются, но не применяются: ядром управляет хост.

## Переменные

Свои значения хранятся в `vars.yml`, там же есть комментарии к каждой.
Общие переменные (`admin_user*`, `firewall_*`, основные `ssh_*`, определение
ОС) лежат в `group_vars/all.yml`, всё, что относится к одной роли, в
`roles/<роль>/defaults/main.yml`. Любую переменную можно переопределить в
`vars.yml` или через `-e`.

### Пользователь и SSH

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `admin_user` | `ansible_user` | пользователь, которого проверяем/создаём и добавляем в группу sudo |
| `admin_user_password_hash` | `""` | хэш пароля для **нового** пользователя (`mkpasswd --method=sha-512`); пароль существующего не меняется |
| `admin_user_authorized_keys` | `[]` | публичные SSH-ключи пользователя |
| `admin_user_sudo_nopasswd` | `false` | беспарольный sudo (включайте только для аккаунта с входом по ключу) |
| `ssh_port` | `22` | порт SSH |
| `ssh_harden` | `false` | включить drop-in `00-ansible-hardening.conf` для sshd |
| `ssh_password_auth` | `true` | вход по паролю (при `ssh_harden`); `false` = только ключи |
| `ssh_permit_root_login` | `prohibit-password` | `no` / `prohibit-password` / `yes` |
| `ssh_harden_extra` | `false` | таймауты и ограничения сессий (см. «[SSH](#ssh)») |
| `ssh_modern_crypto` | `false` | убрать слабые алгоритмы из списков по умолчанию |
| `ssh_allow_users` / `ssh_allow_groups` | `[]` / `[]` | кому разрешён вход (пусто = всем) |
| `ssh_login_grace_time`, `ssh_client_alive_interval`, `ssh_client_alive_count_max`, `ssh_max_sessions`, `ssh_allow_tcp_forwarding`, `ssh_allow_agent_forwarding` | `30`, `300`, `2`, `10`, `true`, `false` | значения для `ssh_harden_extra` |

### Firewall и fail2ban

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `firewall_enabled` | `false` | включить роль `firewall` (UFW) |
| `firewall_allowed_ports` | `[]` | дополнительные порты (`port`, `proto`, `from`) |
| `firewall_ssh_rate_limit` | `true` | `limit` вместо `allow` для порта SSH в UFW |
| `firewall_close_old_ssh_port` | `false` | после смены порта убрать правило для 22 (после проверки нового) |
| `fail2ban_ignore_ips` | `[]` | IP и подсети, которые fail2ban никогда не заблокирует (loopback игнорируется всегда) |
| `fail2ban_maxretry` / `fail2ban_findtime` / `fail2ban_bantime` | `5` / `10m` / `1h` | бан после стольких неудачных входов за указанное время, на указанный срок |
| `fail2ban_sshd_mode` | `aggressive` | `normal`: только неудачные входы; `aggressive`: ещё и сканеры, плохие баннеры, повторные обрывы до входа |
| `fail2ban_bantime_increment` / `fail2ban_bantime_maxtime` | `true` / `4w` | каждый следующий бан того же адреса вдвое дольше (1 ч, 2 ч, 4 ч...) до максимума |
| `fail2ban_dbpurgeage` | `5w` | сколько хранится история банов (не меньше `fail2ban_bantime_maxtime`, иначе счётчик сбрасывается) |

### Система, ядро и обновления

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `base_upgrade_packages` | `true` | обновлять все пакеты при каждом запуске; для повторяемых тестов отключают |
| `auto_updates_enabled` | `true` | unattended-upgrades |
| `auto_reboot` / `auto_reboot_time` | `false` / `04:00` | автоперезагрузка после обновлений |
| `needrestart_enabled` / `needrestart_mode` | `true` / `a` | перезапуск служб после обновлений: `a` автоматически, `l` только показать, `i` спросить |
| `needrestart_skip_services` | `[docker, containerd]` | службы, которые не перезапускаются автоматически (перезапуск Docker может остановить контейнеры) |
| `base_time_sync` | `true` | установить и включить `chrony` (не в контейнерах) |
| `base_journald_max_use` | `500M` | `SystemMaxUse` для journald; пустая строка: не трогать |
| `disable_ipv6` | `true` | отключить IPv6; `false` убирает конфиги (эффект после перезагрузки) |
| `kernel_rp_filter` | `2` | `rp_filter`: 2 loose (безопасно с VPN/Docker), 1 strict, 0 off |
| `kernel_log_martians` | `0` | логировать martian-пакеты |
| `zram_percent` / `zram_algorithm` / `zram_priority` | `50` / `zstd` / `100` | параметры zram |

### Docker

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `docker_service_enabled` | `true` | включает/выключает службу Docker |
| `docker_add_admin_to_group` | `true` | добавить `admin_user` в группу `docker` (равносильно root, обходит лог sudo и правила auditd; при `false` используйте `sudo docker`) |
| `docker_default_bind_ip` | `""` | адрес по умолчанию для опубликованных портов; `127.0.0.1` закрывает их от интернета |
| `docker_no_new_privileges` | `false` | `no-new-privileges` по умолчанию для всех контейнеров |
| `docker_log_max_size` / `docker_log_max_file` | `10m` / `3` | ротация логов Docker |
| `docker_live_restore` | `true` | не останавливать контейнеры при перезапуске daemon |
| `docker_prune_enabled` | `false` | регулярная очистка Docker (см. «[Дополнительная защита](#дополнительная-защита-всё-выключено-по-умолчанию)») |
| `docker_prune_until`, `docker_prune_schedule`, `docker_prune_all_images`, `docker_prune_volumes` | `168h`, `weekly`, `false`, `false` | параметры очистки |

### Предполётные проверки и дополнительная защита

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `preflight_min_disk_mb` / `preflight_min_memory_mb` | `1024` / `400` | пороги предполётной проверки |
| `preflight_check_network` | `true` | проверять доступность репозитория Docker |
| `preflight_allow_locked_admin` | `false` | разрешить создать администратора без ключа и пароля (войти нельзя) |
| `harden_pwquality_minlen` / `_minclass` / `_maxrepeat` | `12` / `3` / `3` | политика паролей |
| `harden_sudo_logfile`, `harden_sudo_timestamp_timeout` | `/var/log/sudo.log`, `5` | параметры sudo-защиты |
| `harden_blacklist_modules`, `harden_blacklist_modules_extra` | список / `[]` | модули ядра для запрета |
| `harden_cron_allow_users` | `[]` | кому ещё разрешены cron и at |
| `logrotate_extra_logs`, `logrotate_rotate` | `[]`, `8` | дополнительные логи и число ротаций |

Пример дополнительных портов (в `vars.yml`, нужен `firewall_enabled: true`):

```yaml
firewall_allowed_ports:
  - {port: 80, proto: tcp}
  - {port: 443, proto: tcp}
  - {port: 443, proto: udp}
  - {port: 445, proto: tcp, from: 192.168.1.0/24}
```

## Что именно настраивается

### Пакеты и автообновления

- Обновляются все пакеты; используется `force-confdef,force-confold`, чтобы не
  ломать существующие конфиги.
- Настраивается `unattended-upgrades` (включается и выключается через
  `auto_updates_enabled`). Автоперезагрузка выключена (`auto_reboot: false`);
  `auto_reboot: true` включает `Automatic-Reboot` в unattended-upgrades.
- `chrony` (синхронизация времени; не в контейнерах) и лимит `journald`
  (`/etc/systemd/journald.conf.d/99-ansible.conf`).
- В конце проверяется `/var/run/reboot-required`; результат попадает в итоги, и
  выводится предупреждение.

### Sudo и администратор

- Проверяется членство в группе `sudo`; для `admin_user=root` оно не нужно.
- Если пользователя нет, он создаётся с домашней директорией и `/bin/bash`.
  Без `admin_user_password_hash` и `admin_user_authorized_keys` такая учётка
  заблокирована, и плейбук выводит предупреждение. Ключи ставятся через
  `authorized_key`, хэш пароля применяется только при создании.
- При `admin_user_sudo_nopasswd=true` создаётся `/etc/sudoers.d/90-<user>` с
  `NOPASSWD:ALL`; файл проверяется `visudo -cf`. При `false` (по умолчанию)
  этот файл удаляется.

### Firewall

Роль срабатывает только при `firewall_enabled: true`.

- UFW: входящие `deny`, исходящие `allow`, маршрутизация `deny`. Порт SSH
  (`ssh_port`, по умолчанию `22/tcp`) разрешён явно, с `limit`: не более 6 новых
  подключений за 30 секунд с одного адреса (отключается
  `firewall_ssh_rate_limit: false`).
- `firewall_allowed_ports` добавляет произвольные порты; поле `from` ограничивает
  источник.
- Правила для опубликованных портов Docker UFW не получает: Docker обходит UFW
  (см. «[Безопасность и ограничения](#безопасность-и-ограничения)»).

### fail2ban

- Роль ставит `fail2ban` и `python3-systemd` и настраивает один jail, `sshd`:
  он читает журнал systemd, поэтому `rsyslog` и `/var/log/auth.log` не нужны.
  SSH защищён всегда, независимо от роли `ssh`.
- Конфигурация лежит в `/etc/fail2ban/jail.d/zz-ansible.local` (`.local` читается
  после всех `.conf`, поэтому перекрывает значения дистрибутива): `maxretry`,
  `findtime`, `bantime`, `ignoreip`, порт SSH и режим фильтра. Срок хранения
  истории банов задан в `/etc/fail2ban/fail2ban.d/zz-ansible.local`.
- Адрес банится на `fail2ban_bantime` (1 час) после `fail2ban_maxretry` (5)
  неудачных входов за `fail2ban_findtime` (10 минут). Бан делает стандартное
  действие дистрибутива (nftables/iptables), рядом с правилами UFW.
- **Растущие баны:** каждый следующий бан того же адреса вдвое дольше
  предыдущего (1 ч, 2 ч, 4 ч, ... до `fail2ban_bantime_maxtime`, по умолчанию
  4 недели). Для этого история банов хранится `fail2ban_dbpurgeage` (5 недель).
- **Режим `aggressive`** ловит не только неудачные входы, но и сканеры, которые
  подключаются и обрываются, не дойдя до входа, и плохие баннеры. Если он даёт
  ложные срабатывания (например, мониторинг, который просто проверяет порт),
  добавьте адрес в `fail2ban_ignore_ips` или поставьте `normal`.
- В исключения (`ignoreip`) всегда входит loopback; свои адреса и подсети
  добавляйте в `fail2ban_ignore_ips`, чтобы опечатка в пароле не привела к бану.
- Плейбук ждёт, пока jail `sshd` станет активным (`fail2ban-client status sshd`).

### needrestart

- Пакет `needrestart` (ставится ролью `base`) после обновлений находит службы,
  которые всё ещё используют старые версии библиотек, и перезапускает их, чтобы
  исправленные уязвимости не оставались в памяти до перезагрузки.
- Конфигурация `/etc/needrestart/conf.d/zz-ansible.conf`: режим
  `needrestart_mode` и `needrestart_skip_services`. Docker и containerd по
  умолчанию не перезапускаются автоматически: это может остановить контейнеры.
- Новое ядро и обновление `libc` по-прежнему требуют перезагрузки: needrestart её
  не делает, а плейбук сообщает об этом в итогах.

### BBR, IPv6 и sysctl hardening

- Файлы `/etc/sysctl.d/*.conf` ведутся модулем `ansible.posix.sysctl`; значения
  применяет handler `sysctl -p`, только при изменении файла и не внутри
  контейнеров.
- BBR: `/etc/sysctl.d/99-bbr.conf` с `fq` и `bbr`; на реальном хосте загружаются
  модули `tcp_bbr` и `sch_fq`.
- IPv6 (`disable_ipv6`, по умолчанию `true`): `/etc/sysctl.d/99-disable-ipv6.conf`
  и `ipv6.disable=1` в командной строке ядра (drop-in
  `/etc/default/grub.d/99-disable-ipv6.cfg` + `update-grub`). При `false` файлы и
  параметр удаляются.
- Сетевые sysctl (`/etc/sysctl.d/99-hardening.conf`): `rp_filter` (по умолчанию
  loose, `kernel_rp_filter`), SYN cookies, защита от source routing и ICMP
  redirects, `icmp_echo_ignore_broadcasts`, `kernel.dmesg_restrict`,
  `fs.suid_dumpable`. `log_martians` по умолчанию выключен. `tcp_syn_retries`
  больше не задаётся (из старых конфигов удаляется). `net.ipv4.ip_forward`
  намеренно **не** отключается: он нужен Docker.
- Контейнером считается только гость (`virtualization_role == guest` и тип
  `lxc`/`docker`/`podman`/`containerd`/`systemd-nspawn`): на голом сервере с
  Docker kernel-настройки применяются. В контейнерах конфиги пишутся, но
  применение пропускается, потому что ядром управляет хост (IPv6 применяется:
  это параметр сетевого namespace).

### zram

- `/etc/default/zramswap` (пакет `zram-tools`): `ALGO=zstd`, `PERCENT=50`,
  `PRIORITY=100`; служба включается, если доступен модуль или устройство zram.
- В контейнерах zram не запускается, даже если модуль виден.

### Docker (официальный Docker CE, не `docker.io`)

- GPG-ключ Docker в `/etc/apt/keyrings/docker.asc`, репозиторий с
  `VERSION_CODENAME` и `dpkg --print-architecture`.
- Удаляются конфликтующие пакеты дистрибутива (`docker.io`, `podman`, `runc` и
  т. п.), ставятся `docker-ce`, `docker-ce-cli`, `containerd.io`,
  `docker-buildx-plugin`, `docker-compose-plugin`.
- `/etc/docker/daemon.json`: ротация логов (`max-size`, `max-file`),
  `live-restore`; опционально `"ip"` (`docker_default_bind_ip`) и
  `"no-new-privileges"` (`docker_no_new_privileges`).
- `admin_user` добавляется в группу `docker` при `docker_add_admin_to_group=true`
  (нужен новый логин).

## SSH

Роль `ssh` по умолчанию ничего не меняет: порт 22, вход по логину и паролю
включён. Роль `base` гарантирует, что `openssh-server` установлен. Всё описанное
ниже применяется только если соответствующие `ssh_*` заданы в `vars.yml`. SSH
при этом защищён fail2ban независимо от роли `ssh`.

При `ssh_harden: true` роль пишет drop-in
`/etc/ssh/sshd_config.d/00-ansible-hardening.conf` (читается первым, поэтому
перекрывает, например, файлы cloud-init): `PermitRootLogin`,
`PubkeyAuthentication`, `PasswordAuthentication`, `MaxAuthTries`,
`X11Forwarding`. Конфигурация проверяется `sshd -t` и применяется через `reload`,
текущие сессии не разрываются. `ssh_harden: false` удаляет drop-in. Для отключения
паролей:

```yaml
ssh_harden: true
ssh_password_auth: false
admin_user_authorized_keys:
  - ssh-ed25519 AAAA... me@laptop
```

| Переменная | Что делает |
|---|---|
| `ssh_port` | порт SSH. Правило firewall для него создаётся автоматически (UFW `limit`/`allow`), на Ubuntu 24.04 порт переопределяется в `ssh.socket`, jail fail2ban тоже следует за портом. Правило для порта 22 остаётся, пока не включён `firewall_close_old_ssh_port: true`; тогда плейбук сначала проверяет, что sshd слушает новый порт |
| `ssh_harden` + `ssh_password_auth: false` | запрет входа по паролю (и root-входа при `ssh_permit_root_login: "no"`) |
| `ssh_harden_extra` | `LoginGraceTime 30`, `ClientAliveInterval 300`, `ClientAliveCountMax 2`, `MaxSessions 10`, запрет agent forwarding. **TCP-forwarding остаётся разрешённым**, поэтому `ssh -L/-D`, `ProxyJump` и SSH-туннели работают |
| `ssh_allow_users`, `ssh_allow_groups` | кто может входить |
| `ssh_modern_crypto` | убирает слабое из списков по умолчанию (DH на конечных полях, CBC, SHA-1/MD5 MAC); пост-квантовый обмен ключами остаётся |
| `harden_banner` | баннер до входа |

Защита от потери доступа:

- плейбук откажется отключать пароли, если у `admin_user` нет непустого
  `authorized_keys`;
- `ssh_allow_users` обязан содержать администратора;
- `ssh_allow_groups` предполётной проверкой не проверяется (членство
  администратора в группе заранее неизвестно): убедитесь, что он в нужной группе.

Перед сменой порта откройте его и в firewall хостера и не закрывайте текущую
сессию, пока не войдёте по новому порту.

## Дополнительная защита (всё выключено по умолчанию)

Включается по пунктам в `vars.yml` и отключается обратно: выставьте `false` и
запустите плейбук снова.

- **`harden_sysctl`** — `kernel.kptr_restrict=2`, `kernel.yama.ptrace_scope=1`,
  `kernel.unprivileged_bpf_disabled=1`, `net.core.bpf_jit_harden=2`,
  `fs.protected_*`, `tcp_rfc1337`. Не трогает `ip_forward` и `rp_filter`
  (нужны VPN, прокси и Docker). Побочный эффект: `ptrace_scope=1` не даёт
  обычному пользователю подключаться отладчиком к чужим процессам.
- **`harden_sudo`** — файл `/etc/sudoers.d/91-ansible-hardening`:
  - `use_pty`: команда выполняется в собственном псевдотерминале, поэтому
    фоновый процесс не может после завершения `sudo` писать в ваш терминал или
    подсовывать в него нажатия клавиш;
  - `logfile="/var/log/sudo.log"` (+ `log_host, log_year`): каждая команда
    пишется в отдельный файл, помимо журнала системы; ротация настраивается
    автоматически;
  - `timestamp_timeout=5`: после ввода пароля `sudo` не спрашивает его ещё
    5 минут (в дистрибутивах по умолчанию 15). Файл проверяется `visudo -cf`.
- **`harden_password_policy`** — `libpwquality`: минимум 12 символов, минимум
  3 класса (строчные, прописные, цифры, спецсимволы), не более 3 одинаковых
  подряд, проверка по словарю и на совпадение с логином. Действует только при
  смене пароля (`passwd`) и не затрагивает вход по ключу и уже заданные
  пароли; root политикой не ограничен. Значения: `harden_pwquality_*`.
- **`harden_coredumps`** — `* hard core 0` в `limits.d`, `Storage=none` для
  systemd-coredump, `kernel.core_pattern=|/bin/false`, `fs.suid_dumpable=0`.
- **`harden_kernel_modules`** — `install <модуль> /bin/false` для `dccp`, `sctp`,
  `rds`, `tipc`, `cramfs`, `freevxfs`, `hfs`, `hfsplus`, `jffs2`. В списке нет
  ничего, что используют WireGuard/OpenVPN/прокси (`tun`, `wireguard`) или Docker
  (`overlay`, `veth`, `br_netfilter`); `verify.yml` проверяет наличие файла. Уберите `sctp`,
  если пользуетесь SCTP; `usb-storage` добавляется через
  `harden_blacklist_modules_extra`. Уже загруженные модули остаются до перезагрузки.
- **`harden_banner`** — текст `harden_banner_text` до входа по SSH и в `/etc/motd`
  (копия прежнего motd сохраняется как `/etc/motd.<дата>~`).
- **`harden_cron_at`** — `/etc/cron.allow` и `/etc/at.allow`: root, администратор
  и `harden_cron_allow_users`. Системные задания в `/etc/cron.d` не затрагиваются,
  а `crontab -e` у остальных пользователей перестанет работать.
- **`harden_mac`** — AppArmor: пакеты обновляются до последних, параметры
  `apparmor=1 security=apparmor` добавляются в GRUB, служба включена, профили в
  режиме complain выводятся предупреждением. В контейнерах пропускается.
- **`harden_auditd`** — пакет, служба и правила: `passwd`/`group`/`shadow`/sudoers/
  sshd_config и команды, выполненные от root вошедшим пользователем. В контейнерах
  пропускается. Правила неизменяемыми (`-e 2`) не делаются.
- **`logrotate_enabled`** (включён) — пакет и таймер logrotate, ротация
  `/var/log/sudo.log` и файлов из `logrotate_extra_logs`. Docker, fail2ban, UFW,
  auditd и journald ротируют свои логи сами.
- **`docker_prune_enabled`** — таймер systemd раз в неделю выполняет
  `docker system prune --force --filter until=168h`: удаляет остановленные
  контейнеры, неиспользуемые сети, образы без тегов и кэш сборки старше недели.
  Тома не трогаются (только при `docker_prune_volumes: true`; это удаляет данные).
  `docker compose stop` старше недели тоже будет вычищен — тома при этом сохранятся.

## Предполётные проверки (preflight)

Перед любыми изменениями роль `preflight` проверяет всё, что может оставить вас
без доступа или оборвать запуск на полпути. Любая неудача **сразу останавливает
весь запуск**, система остаётся нетронутой:

- версия ansible-core (2.15+), корректность `ssh_port`;
- новый администратор может войти (ключ или пароль) и пользоваться `sudo`
  (ключ без пароля требует `admin_user_sudo_nopasswd: true`);
- отключение паролей SSH возможно только при наличии ключа у администратора;
  `ssh_allow_users` содержит администратора;
- новый порт SSH не занят другой службой;
- свободное место (`preflight_min_disk_mb`, 1024 МБ) и память
  (`preflight_min_memory_mb`, 400 МБ);
- доступен репозиторий Docker по HTTPS (`preflight_check_network: false`
  отключает проверку).

Только проверки, без изменений: добавьте `-e preflight_only=true`.

## Теги

Запуск части плейбука: `ansible-playbook site.yml --tags ssh,firewall`.
Предполётные проверки, учётка администратора и итоговая сводка выполняются
всегда.

| Тег | Что выполняется |
|---|---|
| `base`, `ssh`, `firewall`, `fail2ban`, `kernel`, `docker` | одноимённые роли (`ssh` и `firewall` по умолчанию ничего не меняют) |
| `docker_prune` | очистка Docker |
| `hardening` | вся дополнительная защита |
| `sysctl`, `sudo`, `pwquality`, `coredump`, `modules`, `banner`, `cron`, `mac`, `auditd`, `logrotate` | отдельные пункты защиты |

## Проверка результата

Проверка выполняется в CI (`.github/workflows/idempotency.yml`): плейбук
запускается дважды на чистом раннере Ubuntu 24.04 и в контейнерах Debian 13 и
Ubuntu 24.04, второй запуск не должен ничего менять, затем `verify.yml` сверяет
результат. Кроме того, в CI есть линтеры (`yamllint`, `ansible-lint`), негативный
тест (специально ломаются fail2ban и UFW, `verify.yml` обязан это заметить) и
еженедельный запуск по расписанию.

### Итоги запуска

После запуска на сервере есть файл `/etc/ansible-setup-summary.json`:

```json
{
  "admin_home": "/home/labadmin",
  "admin_user": "labadmin",
  "auto_updates_enabled": true,
  "fail2ban_bantime": "1h",
  "distribution": "Debian",
  "distribution_version": "13.7",
  "docker_add_admin_to_group": true,
  "firewall_allowed_ports": ["80/tcp", "443/tcp"],
  "os_family": "Debian",
  "reboot_required": false,
  "ssh_harden": false,
  "sudo_group": "sudo"
}
```

(показана часть полей). Порты записываются как `порт/протокол`. Плейбук
также печатает основные значения в задаче `Show setup summary`. `verify.yml`
сверяет систему именно с этим файлом.

### Плейбук verify.yml

`verify.yml` только читает систему (ничего не настраивает) и проверяет:

- установленные пакеты;
- SSH: `sshd` слушает порт `ssh_port` (по умолчанию 22); при `ssh_harden=true`
  проверяются `PasswordAuthentication` и `PermitRootLogin` из настроек
  плейбука; при `ssh_harden_extra` и `ssh_modern_crypto` — их значения в
  `sshd -T`;
- firewall (только если UFW установлен, то есть включён `firewall_enabled`): UFW active, политика по умолчанию, порт SSH разрешён (`LIMIT` при
  `firewall_ssh_rate_limit`), `firewall_allowed_ports` вместе с протоколом;
- fail2ban: служба запущена, jail `sshd` активен, конфигурация на месте;
- автообновления, `chrony`, лимит `journald`;
- конфиги BBR, IPv6 и sysctl hardening (runtime-значения — на не-контейнере),
  конфиг zram и активная служба (на не-контейнере);
- Docker CE: служба, ответ daemon, `daemon.json`, членство в группе `docker`;
- членство в группе `sudo`; наличие или отсутствие файла sudoers в
  соответствии с `admin_user_sudo_nopasswd`;
- отсутствие неожиданных внешних TCP-listener'ов: разрешены только порт SSH,
  loopback и `firewall_allowed_ports`;
- файлы включённых пунктов дополнительной защиты;
- необходимость перезагрузки.

Запуск:

```bash
ansible-playbook verify.yml
```

Каждая проверка печатается как `[PASS]` или `[FAIL]`; если есть хотя бы один
`[FAIL]`, плейбук завершается с ошибкой.

## Откат изменений

### Плейбук rollback.yml

Откатывает отдельные части настроек по тегам:

```bash
ansible-playbook rollback.yml -e rollback_confirm=yes --tags fail2ban,zram
```

Без `-e rollback_confirm=yes` и хотя бы одного тега плейбук ничего не делает;
отката «всего сразу» нет.

| Тег | Что делает |
|---|---|
| `ufw` | удаляет все правила UFW и выключает firewall |
| `fail2ban` | останавливает и отключает fail2ban, удаляет его конфигурацию из плейбука |
| `needrestart` | удаляет конфигурацию needrestart из плейбука |
| `sysctl` | удаляет файлы BBR, сетевого и расширенного hardening, отключения IPv6 и параметр загрузки ядра, обновляет GRUB, перечитывает sysctl |
| `zram` | останавливает и отключает zram-swap |
| `docker` | удаляет таймер очистки и `daemon.json` |

Дополнительные ключи:

- `-e rollback_purge_packages=true`: ещё и удалить пакеты (`fail2ban`,
  `needrestart`, `zram-tools`, Docker CE с репозиторием и ключом).
- `-e rollback_stop_docker=true`: остановить и отключить Docker (без ключа
  работающий Docker и его контейнеры не трогаются; `daemon.json` перестанет
  действовать после следующего перезапуска Docker).

Данные Docker (`/var/lib/docker`) плейбук не удаляет никогда. Значения ядра,
которые уже применены (BBR, sysctl, отключённый IPv6), возвращаются к
умолчаниям дистрибутива после перезагрузки. CI проверяет `rollback.yml`: после
отката файлы плейбука должны исчезнуть, а с `rollback_purge_packages=true`
пакеты должны быть удалены.

### Остальные настройки

Основной способ для всего, что не покрыто `rollback.yml`: **вернуть переменную
в `false` (или удалить) и запустить плейбук снова**, созданные файлы будут
удалены. Часть эффектов видна только после перезагрузки.

| Что откатить | Как |
|---|---|
| Любой пункт защиты | `harden_<имя>: false`, запуск с `--tags <тег>` |
| Порт SSH | `ssh_port: 22`, запуск; удалите лишнее правило: `sudo ufw delete allow 2222/tcp` |
| SSH целиком | `sudo rm /etc/ssh/sshd_config.d/00-ansible-hardening.conf && sudo systemctl reload ssh`; копии изменённых файлов: `/etc/ssh/*.<дата>~` |
| ssh.socket (Ubuntu 24.04) | `sudo rm /etc/systemd/system/ssh.socket.d/ansible-port.conf && sudo systemctl daemon-reload && sudo systemctl restart ssh.socket` |
| sudo | `sudo rm /etc/sudoers.d/91-ansible-hardening` (при потере доступа к sudo: `su -` и то же самое) |
| Баннер | `harden_banner: false`; прежний motd — `/etc/motd.<дата>~` |
| AppArmor в GRUB | `harden_mac: false` (удаляет `/etc/default/grub.d/99-ansible-apparmor.cfg` и обновляет GRUB), перезагрузка |
| auditd | `harden_auditd: false`; пакет: `sudo apt purge auditd` |
| Модули ядра | `harden_kernel_modules: false`, перезагрузка |
| Снять бан fail2ban | `sudo fail2ban-client set sshd unbanip ВАШ_IP` |
| Потерян доступ по SSH | консоль хостера → удалите drop-in SSH (строка выше), проверьте `sudo ss -ltnp`, правила firewall и firewall хостера |

## Если что-то пошло не так

| Симптом | Что делать |
|---|---|
| Потерял SSH-доступ после запуска | зайдите через консоль хостера/монитор; проверьте `sudo ufw status` и `sudo systemctl status ssh` |
| Меня забанил fail2ban | `sudo fail2ban-client status sshd` покажет баны, `sudo fail2ban-client set sshd unbanip ВАШ_IP` снимет бан; добавьте IP в `fail2ban_ignore_ips` и запустите плейбук снова |
| Нужный порт недоступен | добавьте его в `firewall_allowed_ports` и запустите плейбук снова; проверьте также firewall хостера |
| Порт контейнера виден из интернета | Docker обходит UFW: задайте `docker_default_bind_ip: 127.0.0.1` или публикуйте порт с явным адресом |
| `sudo` просит пароль, а у пользователя его нет | `admin_user_sudo_nopasswd: true` или задайте `admin_user_password_hash` |
| Новая учётка не может войти | не заданы ни `admin_user_authorized_keys`, ни `admin_user_password_hash`; добавьте и запустите снова |
| `verify.yml`: FAIL «unexpected external TCP listeners» | `sudo ss -ltnp` покажет службу; закройте её или откройте порт осознанно |
| `verify.yml`: BBR/zram не применены | это нормально в контейнере; на VM/железе — перезагрузитесь и проверьте снова |
| Плейбук упал посередине | исправьте причину и запустите снова: он идемпотентен и продолжит с нужного места |

## Безопасность и ограничения

- Проверка идемпотентности: `.github/workflows/idempotency.yml` дважды запускает
  плейбук на чистом раннере (профили `default` и `hardened` из `ci/`); второй
  запуск должен дать `changed=0`.
- SSH по умолчанию остаётся в конфигурации дистрибутива: порт 22, вход по
  паролю включён (fail2ban банит перебор, а UFW при включении ограничивает
  частоту подключений). Для продакшена включите `ssh_harden` с
  `ssh_password_auth: false` и ключами.
- fail2ban не банит loopback и адреса из `fail2ban_ignore_ips`. Добавьте туда
  свои management-адреса, чтобы опечатки в пароле не привели к блокировке.
- **Docker обходит UFW:** он публикует порты через собственные iptables/nftables-
  правила, а fail2ban защищает только SSH. Чтобы опубликованные порты не были
  видны из интернета, задайте `docker_default_bind_ip: 127.0.0.1` и публикуйте
  нужное явно (`"0.0.0.0:443:443"` или `"192.168.1.10:8080:80"` в compose);
  иначе ограничивайте их правилами `DOCKER-USER`.
- `NOPASSWD` выключен по умолчанию; включайте только для аккаунта, который
  входит по ключу.
- `live-restore` сохраняет контейнеры при перезапуске Docker daemon, но не
  заменяет мониторинг и обновление контейнеров.
- Плейбук не открывает порты автоматически для контейнеров: используйте
  `firewall_allowed_ports`.

## Структура проекта

```
.
├── ansible.cfg
├── inventory.ini
├── site.yml
├── group_vars/all.yml         # общие переменные (admin_user*, firewall, основные ssh_*)
├── requirements.yml
├── vars.yml                   # ваши настройки: подключается к site.yml автоматически, перебивает inventory
├── verify.yml                 # проверка результата (читает систему, ничего не меняет)
├── rollback.yml               # откат частей настроек по тегам (ufw, fail2ban, needrestart, sysctl, zram, docker)
├── ci/                        # профили и annotate.py для проверки идемпотентности в CI
├── .github/workflows/idempotency.yml
└── roles/                     # у каждой роли свои defaults/main.yml
    ├── preflight/     # проверки до начала изменений (любая ошибка — стоп)
    ├── hardening/     # необязательная защита: sudo, pwquality, auditd, AppArmor, ...
    ├── base/          # обновление, пакеты, автообновления, chrony, journald
    ├── admin_user/    # admin_user, пароль/ключи, группа sudo, sudoers
    ├── ssh/           # опциональная настройка sshd: порт, ключи, таймауты, алгоритмы (по умолчанию выключена)
    ├── firewall/      # UFW (порт SSH открывается автоматически)
    ├── fail2ban/      # защита SSH: jail sshd, исключения, бан
    ├── kernel/        # BBR, IPv6, sysctl hardening, zram
    └── docker/        # официальный Docker CE и daemon.json
```
