# Padavan для TP-Link EC220-G5 v2.0

Сборка прошивки Padavan для TP-Link EC220-G5 v2.0 на чипсете **MT7620**.

Базируется на форке [nilabsent/padavan-ng](https://github.com/nilabsent/padavan-ng)

## Особенности

- Процессор MT7620 @ 600 MHz
- Wi-Fi 2.4 ГГц (RT3092 v2.7) + 5 ГГц (MT7612E v3.0)
- IPv6 и IPSec
- OpenVPN, WireGuard и **AmneziaWG 3.1**
- HTTPS, SSL/TLS
- ZRAM и SFE (ускорение NAT)
- DNSCrypt, Stubby, HTTPS-DNS-Proxy
- **Zapret** (`nfqws`) и `ipset`
- XUPNPD, SFTP, EoIP
- Русский интерфейс

## Изменения в этой сборке

- **AmneziaWG 3.1**: модуль ядра и tools, поддержка `jc/jmin/jmax`, `s1-s4`, `h1-h4`, `i1-i5`, header protection, content padding, rekey/timeout-параметров.
- **Статус VPN в UI**: отображаются «Применено», «Подключение», «Подключено»; раньше при состоянии `0` статус скрывался.
- **Маршрутизация удалённых сетей**: `0.0.0.0/0` и `::/0` больше не попадают в IPv4-ipset `vpn.remote`, из-за чего split-tunnel мог матчить весь трафик.
- **Списки VPN**: сняты ограничения `maxlength` для удалённых и исключаемых сетей.
- **Zapret**:
  - сняты `maxlength` со списков «добавлены вручную», «добавлены автоматически», «исключения»;
  - добавлен переключатель `zapret_auto` («Добавлять автоматически в список»: Да/Нет).
- **Сборка `accel-pptpd`**: добавлен `-std=gnu11` для совместимости с современным host-gcc (C23).
- **Мобильный веб-интерфейс**: добавлены viewport-метатеги и адаптивная вёрстка для страниц и iframe-контента.
- **Версия в веб-интерфейсе**: отображается в формате `3.4.4.0-105-<sha>` и совпадает с именем файла релиза.
- **Подписанные релизы**: публикуются `SHA256SUMS` и `SHA256SUMS.bundle` (keyless-подпись cosign).

Подробный патч основных изменений (AmneziaWG, zapret, VPN): [`firmware-changes.patch`](firmware-changes.patch).

## Сборка

### Зависимости (Ubuntu 24.04)

```sh
apt install --no-install-recommends -y \
  autoconf automake autopoint cmake bison build-essential flex gawk gettext \
  git gperf libtool libtool-bin pkg-config fakeroot kmod cpio doxygen texinfo \
  help2man libncurses5-dev zlib1g-dev libsqlite3-dev gcc-multilib curl dos2unix \
  unzip wget locales xxd libltdl-dev libgmp3-dev libmpfr-dev libarchive-tools \
  libblkid-dev ca-certificates zstd mc
```

### Тулчейн

Сборка ожидает тулчейн в `../toolchain/out` относительно `trunk/`.

Можно использовать готовый тулчейн `hadzhioglu/padavan-ng`:

```sh
wget -qO- https://gitlab.com/api/v4/projects/hadzhioglu%2Fpadavan-ng/packages/generic/toolchain/latest/toolchain.tzst \
  | tar -C . --zstd -xf -
```

### Конфигурация и сборка

```sh
cp build.config trunk/.config

cd trunk
./clear_tree.sh
./build_firmware.sh
```

Готовый образ появится в `trunk/images/`.

## Прошивка

### Обновление через веб-интерфейс

1. Подключитесь к роутеру по LAN (не по Wi-Fi).
2. Откройте веб-интерфейс Padavan.
3. Администрирование → Обновление прошивки.
4. Выберите `.bin` (не архив) и нажмите «Обновить».
5. Дождитесь перезагрузки (3–5 минут).

### Восстановление через TFTP

1. Отключите брандмауэр Windows.
2. Подключите кабель в LAN-порт.
3. Задайте IP ПК `192.168.0.66`.
4. Запустите `tftpd64` и положите `tp_recovery.bin` в папку TFTP.
5. Выключите роутер, зажмите Reset, включите питание.
6. Через 10–15 секунд отпустите Reset и дождитесь завершения прошивки.
7. После прошивки верните автоматическое получение IP-адреса.

## Готовые образы

Смотрите раздел [Releases](../../releases):

- `TL_EC220_G5-V2_3.4.4.0-***.bin` — обновление через веб-интерфейс.
- `tp_recovery.bin` — восстановление через TFTP (128 KiB нулей + web-образ).
- `SHA256SUMS` — контрольные суммы SHA-256.
- `SHA256SUMS.bundle` — подпись cosign (keyless).

Образы автоматически собираются и публикуются в Releases через GitHub Actions при каждом пуше в `main`.

### Проверка целостности и подписи

Скачайте `SHA256SUMS` и `SHA256SUMS.bundle` в один каталог с образами, затем выполните:

```sh
sha256sum -c SHA256SUMS

cosign verify-blob --bundle SHA256SUMS.bundle \
  --certificate-identity "https://github.com/most2820/TP-Link-EC220-G5-v2.0-Padavan/.github/workflows/build.yml@refs/heads/main" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  SHA256SUMS
```

`sha256sum -c` проверит, что файлы не повреждены. `cosign verify-blob` проверит, что `SHA256SUMS` подписан workflow GitHub Actions этого репозитория.

## Благодарности

- Оригинальный проект Padavan
- [nilabsent/padavan-ng](https://github.com/nilabsent/padavan-ng)
- AmneziaVPN / AmneziaWG
- Zapret

## Лицензия

Проект основан на Padavan-NG и следует его условиям лицензирования.
