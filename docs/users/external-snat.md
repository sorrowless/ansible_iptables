# Внешний SNAT для виртуальных машин

Документ описывает архитектуру роли Ansible для управления пакетным фильтром `iptables` с доработками для поддержки внешнего SNAT виртуальных машин (`external_snat`) и атомарного сохранения конфигурации `netfilter-persistent`. Эта настройка завершает конфигурацию гипервизора после развёртывания роли [ansible_foreign_gateway](https://github.com/Jony321/ansible_foreign_gateway), которая настраивает внешний аплинк через Netplan, bridge для виртуальных машин, транзитный DHCP (`dnsmasq`) и IPv4-форвардинг.

## Цели

- Обеспечить трансляцию исходящего трафика виртуальных машин (SNAT) на пул внешних IP-адресов гипервизора в изолированной цепочке `nat/EXTERNAL_SNAT`.
- Исключить потерю SNAT-правил при сбросе таблицы правил ролью (`flush_all: yes`) или ручном вызове `netfilter-persistent flush`, а также после перезагрузки хоста.
- Изолировать правила роли от сторонних правил `POSTROUTING` (Docker, libvirt, VPN).
- Защитить файл `/etc/iptables/rules.v4` от повреждения или обнуления при сбое `iptables-save`.

## Что не входит в задачи (Non-goals)

- Настройка сетевых интерфейсов, Netplan, `dnsmasq` и маршрутизации — ожидается, что это уже выполнено внешней ролью [ansible_foreign_gateway](https://github.com/Jony321/ansible_foreign_gateway) до запуска `iptables`.
- Поддержка приватных подсетей ВМ с маской, отличной от `/24` (диапазоны строятся по 4-му октету адреса).
- Поддержка IPv6 (`ip6tables`) для External SNAT.
- Изменение или удаление сторонних правил в `nat/POSTROUTING` (Docker, libvirt, VPN).

## Высокоуровневые компоненты

| Компонент в роли | Артефакт на хосте | Назначение |
| --- | --- | --- |
| `tasks/rules.yml` | `/root/iptables-rules-generator.sh` | Установка пакетов, применение базовых правил фильтрации и подключение `external_snat.yml` |
| `files/15-ip4tables` | `/usr/share/netfilter-persistent/plugins.d/15-ip4tables` | Плагин `netfilter-persistent` для загрузки, сброса и атомарного сохранения правил IPv4 |
| `tasks/external_snat.yml` | — | Валидация переменных, деплой/удаление плагина SNAT и очистка legacy-цепочек/правил |
| `templates/20-external-snat.j2` | `/usr/share/netfilter-persistent/plugins.d/20-external-snat` | Идемпотентный плагин `netfilter-persistent`, управляющий цепочкой `EXTERNAL_SNAT` и её восстановлением после `flush` |

### Основные переменные и конфигурация

Базовые настройки фильтрации объединяются в `tasks/main.yml` через `iptables_defaults | combine(iptables)`. Параметры External SNAT вынесены на верхний уровень переменных роли и по умолчанию выключены.

#### Параметры External SNAT в `defaults/main.yml`

| Переменная | Значение по умолчанию | Назначение |
| --- | --- | --- |
| `external_snat_enabled` | `false` | Включает развёртывание плагина `20-external-snat` и создание цепочки SNAT. При `false` удаляет плагин и цепочку. |
| `external_snat_chain` | `EXTERNAL_SNAT` | Имя пользовательской цепочки в таблице `nat`, содержащей правила SNAT. |
| `external_snat_vms_per_ip` | `5` | Размер чанка: количество последовательных IP-адресов ВМ, привязанных к одному внешнему IP. |

#### Внешние переменные (задаются в `group_vars` / `host_vars`)

Обязательны только при `external_snat_enabled: true`:

| Переменная | Формат / ограничения | Назначение |
| --- | --- | --- |
| `external_interface` | Строка, должен присутствовать в `ansible_interfaces` | Единый исходящий (uplink) интерфейс, например `enp1s0f0`. |
| `external_ip` | Список IPv4 или строка через запятую | Пул публичных IP для SNAT на `external_interface`, например `[203.0.113.10, 203.0.113.11]`. |
| `external_subnet_mask` | Целое число `0..32` | Маска внешней подсети (используется ролью шлюза `ansible_foreign_gateway`; проверяется здесь при валидации). |
| `external_gateway` | IPv4-адрес | Next-hop шлюз внешней сети (используется ролью шлюза `ansible_foreign_gateway`; проверяется наличие переменной). |
| `external_vm_private_subnet` | Подсеть формата `X.Y.Z.0/24` | Приватная подсеть ВМ (поддерживается только `/24`). |
| `external_vm_private_gateway` | IPv4-адрес в той же `/24` | Шлюз приватной подсети ВМ (первые 3 октета должны совпадать с `external_vm_private_subnet`). |
| `external_vm_dhcp_start` | IPv4-адрес в той же `/24` (4-й октет `>= 1`, не равен шлюзу) | Начальный адрес DHCP-пула для ВМ в `dnsmasq` (например `198.51.100.10`); его 4-й октет задаёт старт первого SNAT-чанка. |

### Валидация предусловий (`tasks/external_snat.yml`)

Перед генерацией плагина Ansible выполняет проверку через `assert`, чтобы не допустить неконсистентных или нерабочих правил на хосте:

1. **Проверка наличия переменных**: убеждается, что все обязательные `external_*` переменные определены (`external_interface`, `external_ip`, `external_subnet_mask`, `external_gateway`, `external_vm_private_subnet`, `external_vm_private_gateway`, `external_vm_dhcp_start`). Проверка выполняется до нормализации `external_ip`, чтобы избежать неинформативной ошибки `undefined variable`.
2. **Нормализация `external_ip`**: преобразует строку вида `"ip1, ip2"` или YAML-список в очищенный список `external_ip_list` (с `trim` и отбрасыванием пустых элементов).
3. **Проверка инвариантов**:
   - `external_ip_list` не пуст и каждый элемент соответствует IPv4-формату `^\d{1,3}(\.\d{1,3}){3}$`;
   - `0 <= external_subnet_mask <= 32`;
   - `external_vm_private_subnet` имеет префикс ровно `/24`;
   - первые 3 октета `external_vm_private_gateway` совпадают с `external_vm_private_subnet`;
   - `external_vm_dhcp_start` соответствует IPv4-формату и находится в той же `/24` подсети, что и `external_vm_private_subnet`;
   - 4-й октет `external_vm_dhcp_start` не меньше `1` и не совпадает с 4-м октетом `external_vm_private_gateway`;
   - верхняя граница последнего чанка `(4-й октет external_vm_dhcp_start) + len(external_ip_list) * external_snat_vms_per_ip - 1 <= 254` (все чанки помещаются в `/24` без выхода за `.254`);
   - интерфейс `external_interface` уже существует в `ansible_interfaces` (гарантия того, что Netplan / внешняя роль отработали раньше).

### Атомарное сохранение правил (`files/15-ip4tables`)

В оригинальном скрипте `15-ip4tables` функция `save_rules()` перенаправляла вывод напрямую:

```sh
iptables-save > /etc/iptables/rules.v4
```

При сбое `iptables-save` (или нехватке прав/места) файл `/etc/iptables/rules.v4` мог оказаться пустым или обрезанным, что при следующей перезагрузке лишало сервер правил.

В обновлённой версии используется атомарная запись:

1. Создаётся временный файл `mktemp /etc/iptables/rules.v4.XXXXXX`.
2. Вывод `iptables-save` пишется во временный файл.
3. При успехе выставляются права `0640` и выполняется атомарный `mv "$tmp" /etc/iptables/rules.v4`.
4. При ошибке временный файл удаляется (`rm -f "$tmp"`), выставляется код возврата `rc=1`, а существующий `rules.v4` остаётся нетронутым.

### Плагин `20-external-snat` (`templates/20-external-snat.j2`)

Скрипт устанавливается в `/usr/share/netfilter-persistent/plugins.d/20-external-snat` с правами `0755` и строгим режимом выполнения (`set -euo pipefail`). При рендеринге шаблона в переменную `CHUNK_START` подставляется 4-й октет `external_vm_dhcp_start`.

Префикс `20-` выбран намеренно: `netfilter-persistent` выполняет плагины в лексикографическом порядке, поэтому `20-external-snat` всегда запускается **после** `15-ip4tables`.

Внутренние функции плагина:

- **`apply_snat()`**:
  - Создаёт цепочку `nat/$CHAIN` (`-N`, игнорируя ошибку если она уже есть) и очищает её (`-F`), чтобы при повторных запусках или изменении списка `external_ip` удалить старые правила без дублей.
  - Для каждого IP из `EXTERNAL_IPS` добавляет правило с диапазоном `-m iprange --src-range <префикс_подсети>.<первый_октет>-<префикс_подсети>.<последний_октет>` (например, `198.51.100.10-198.51.100.14`), `-o $IFACE -m comment --comment "external SNAT chunk $i" -j SNAT --to-source $ip`.
  - В конец цепочки добавляет fallback-правило для всей подсети `-s $VM_SUBNET -o $IFACE -m comment --comment "external SNAT fallback" -j SNAT --to-source ${EXTERNAL_IPS[0]}`.
  - Проверяет наличие перехода из `POSTROUTING` через `iptables -C` и добавляет `-A POSTROUTING -s $VM_SUBNET -o $IFACE -j $CHAIN` только если его ещё нет. Цепочку `POSTROUTING` нельзя очищать через `-F` (там живут правила Docker, libvirt, VPN), а проверка `-C` не даёт плодить дубли при повторных запусках (идемпотентность).
- **`cleanup_legacy()`**:
  - Удаляет устаревший файл `/usr/share/netfilter-persistent/plugins.d/20-foreign-snat`.
  - Построчно сканирует `nat/POSTROUTING` (`--line-numbers -n`) и удаляет старые inline-правила по комментариям `SNAT Chunk` и `SNAT Fallback for remaining VMs`. После каждого удаления список перечитывается заново из-за сдвига номеров правил.
- **`save_rules()`**:
  - Атомарно сохраняет текущие таблицы `iptables-save` в `/etc/iptables/rules.v4` через `mktemp` + `chmod 0640` + `mv`.

Все вызовы `iptables` выполняются с флагом `-w 10` (ожидание блокировки xtables до 10 секунд) для защиты от гонок с другими процессами (например, Docker или libvirt).

## Поток выполнения (Execution flow)

### Порядок работы при запуске Ansible-роли (`tasks/rules.yml`)

```text
1. Установка iptables и netfilter-persistent
2. Включение systemd-юнита `netfilter-persistent` (`enabled: true`)
3. Деплой 15-ip4tables
4. Генерация и запуск /root/iptables-rules-generator.sh  (может выполнить flush_all)
5. Выполнение tasks/external_snat.yml:
     ├── всегда: удаление legacy-файла 20-foreign-snat
     ├── если enabled=true:  валидация -> деплой 20-external-snat -> запуск `start`
     └── если enabled=false: удаление 20-external-snat -> удаление jump-правил и цепочки EXTERNAL_SNAT
6. Выполнение `netfilter-persistent save` (вызывает 15-ip4tables save, затем 20-external-snat save)
```

### Поведение `netfilter-persistent` в зависимости от команды

Поскольку `15-ip4tables` и `20-external-snat` работают последовательно (`15-` → `20-`), жизненный цикл выглядит так:

| Команда | Действие `15-ip4tables` | Действие `20-external-snat` | Итоговое состояние |
| --- | --- | --- | --- |
| `start` / `restart` / `reload` / `force-reload` | Загружает `/etc/iptables/rules.v4` через `iptables-restore` | `cleanup_legacy` → `apply_snat` | Базовые правила восстановлены, цепочка `EXTERNAL_SNAT` актуальна, дублей в `POSTROUTING` нет |
| `save` | Атомарно сохраняет правила в `rules.v4` | `cleanup_legacy` → `apply_snat` → `save_rules` | На диске в `rules.v4` зафиксировано состояние уже после пересборки `EXTERNAL_SNAT` |
| `flush` | Сбрасывает политики в `ACCEPT`, очищает и удаляет все цепочки во всех таблицах | `apply_snat` → `save_rules` | Все правила сброшены, но SNAT немедленно восстановлен и сохранён — ВМ не теряют доступ в сеть |

## Модель распределения адресов (Chunking model)

Стартовый октет (`CHUNK_START` внутри скрипта `20-external-snat`) вычисляется из 4-го (последнего) октета переменной `external_vm_dhcp_start`. Диапазоны для `i`-го внешнего IP (индексация с `0`) считаются по формуле:

```text
first_octet = CHUNK_START + i * PER_IP
last_octet  = first_octet + PER_IP - 1
```

Пример при `VM_SUBNET = 198.51.100.0/24`, `external_vm_dhcp_start = 198.51.100.10` (`CHUNK_START = 10`), `EXTERNAL_IPS = [203.0.113.10, 203.0.113.11]`, `PER_IP = 5`:

```text
198.51.100.1  – 198.51.100.9   ──► (ниже dhcp_start) ──► fallback ──► SNAT 203.0.113.10
198.51.100.10 – 198.51.100.14  ──► chunk 0           ──► SNAT 203.0.113.10
198.51.100.15 – 198.51.100.19  ──► chunk 1           ──► SNAT 203.0.113.11
198.51.100.20 – 198.51.100.254 ──► fallback          ──► SNAT 203.0.113.10
```

Адреса ниже `external_vm_dhcp_start` (`.1–.9`) остаются под шлюз/служебные нужды хоста и при необходимости (если с такого IP пойдёт трафик наружу) обрабатываются fallback-правилом. Все адреса ВМ за пределами последнего чанка также уходят через первый внешний IP (`EXTERNAL_IPS[0]`).

## Миграция со старой схемы и отключение

Механизм спроектирован так, чтобы безопасно заменять предыдущую реализацию (`20-foreign-snat` и inline-правила в `POSTROUTING`) и корректно отключаться:

- **Переход со старой схемы**:
  - На этапе Ansible безусловно удаляется файл `20-foreign-snat`.
  - При `start` и `save` плагин `20-external-snat` удаляет из `POSTROUTING` только правила с комментариями `SNAT Chunk` и `SNAT Fallback for remaining VMs`. Чужие правила `POSTROUTING` не затрагиваются.
- **Отключение (`external_snat_enabled: false`)**:
  - Удаляется плагин `/usr/share/netfilter-persistent/plugins.d/20-external-snat`.
  - В `nat/POSTROUTING` ищутся и удаляются по номеру строки все переходы, у которых target (`$2`) равен `external_snat_chain` (`EXTERNAL_SNAT`).
  - Цепочка `EXTERNAL_SNAT` очищается (`-F`) и удаляется (`-X`).
  - Последующий вызов `netfilter-persistent save` фиксирует чистое состояние в `/etc/iptables/rules.v4`.

## Интеграция в плейбук и порядок запуска

Роль `iptables` должна выполняться **после** применения сетевой конфигурации (Netplan / роли шлюза) в отдельном `play`. Это гарантирует, что handler-ы Netplan уже отработали и интерфейс `external_interface` появился в `ansible_interfaces` до проверки предусловий.

Так как роли запускаются в разных `play`, `defaults/main.yml` роли `ansible_foreign_gateway` недоступны внутри `iptables`. Поэтому в `group_vars`/`host_vars` должны быть явно заданы `external_snat_enabled: true` и все `external_vm_*` переменные (`external_vm_private_subnet`, `external_vm_private_gateway`, `external_vm_dhcp_start`).

```yaml
- hosts: hypervisors
  roles:
    - jony321.foreign_gateway

- hosts: hypervisors
  roles:
    - role: sorrowless.iptables
      when:
        - external_interface is defined
        - external_ip is defined
```

## Обработка ошибок и надёжность

- **Ошибки конфигурации**: неполный набор переменных, неверный формат IP/маски, выход чанков за `.254` или отсутствие uplink-интерфейса останавливают выполнение в `tasks/external_snat.yml` до изменения правил на хосте.
- **Конкурентный доступ к xtables**: все команды `iptables` в плагине и задачах отключения используют `-w 10`.
- **Повреждение `rules.v4`**: исключено за счёт записи через временный файл и атомарного `mv` как в `15-ip4tables`, так и в `20-external-snat`.
- **Повторные запуски**: создание цепочки (`-N ... || true`), её очистка (`-F`) и проверка перехода в `POSTROUTING` (`-C`) делают `20-external-snat` полностью идемпотентным.
