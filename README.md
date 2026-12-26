# [RUS]

# GTorrent

GTorrent — BitTorrent-клиент для Windows, построенный на **MonoTorrent**. Приложение позволяет добавлять загрузки через `.torrent`-файлы и magnet-ссылки, управлять очередью и скоростью, создавать собственные торрент-файлы и просматривать информацию о пирах и трекерах.

<p align="center">
  <img src="https://i.ibb.co/Q7ytj2xR/image.png" width="60%">

## Возможности

- Добавление загрузок из `.torrent`-файлов и по magnet-ссылкам.
- Получение метаданных magnet-ссылок от пиров с просмотром списка файлов до добавления загрузки.
- Выбор папки сохранения, создание подпапки, выбор файлов и настройка их приоритетов.
- Создание `.torrent`-файлов из отдельных файлов и папок, настройка трекеров, комментария и приватности торрента.
- Управление загрузками: запуск, пауза, остановка, принудительный запуск, перепроверка хеша, открытие файла или папки и копирование magnet-ссылки.
- Очередь загрузок с изменением порядка и ограничением количества одновременно активных загрузок.
- Общие и индивидуальные ограничения скорости загрузки и отдачи, отдельный лимит отдачи при отсутствии активных загрузок.
- Настройки DHT, обмена пирами (PEX), локального обнаружения пиров (LPD) и перенаправления портов через UPnP / NAT-PMP.
- Просмотр файлов, информации о торренте, пиров, трекеров и графиков скорости.
- Метки для загрузок, тёмная и светлая темы, русский и английский интерфейс, системный трей и автозапуск Windows.

## Добавление и создание торрентов

GTorrent поддерживает два способа добавления загрузок: `.torrent`-файлы и magnet-ссылки.

При добавлении magnet-ссылки приложение получает метаданные от пиров и после этого показывает список файлов. До начала загрузки можно выбрать папку назначения, создать отдельную подпапку, задать метку и указать, какие файлы загружать.

Также GTorrent умеет создавать `.torrent`-файлы из выбранного файла или папки. При создании можно указать трекеры и комментарий, а также отметить торрент как приватный.

## Управление загрузками

Для каждой загрузки доступны запуск, пауза, остановка, принудительный запуск и перепроверка хеша. Можно открыть загруженный файл или папку с ним, скопировать magnet-ссылку, назначить метку и задать индивидуальные ограничения скорости.

GTorrent поддерживает очередь загрузок: порядок можно менять вручную, а максимальное количество одновременно активных загрузок задаётся в настройках. Когда активная загрузка завершается или приостанавливается, следующая ожидающая загрузка запускается автоматически, если доступен слот очереди.

## Соединение и поиск пиров

Для поиска и обмена пирами доступны настройки **DHT** и **PEX**. Дополнительно можно включить локальное обнаружение пиров (**LPD**) и автоматическое перенаправление порта через **UPnP / NAT-PMP**.

В настройках скорости можно задать глобальные лимиты загрузки и отдачи, лимиты для отдельных торрентов, а также отдельную скорость отдачи, когда нет активных загрузок.

## Информация о пирах и трекерах

В нижней панели доступны сведения о файлах и их приоритетах, общая информация о торренте, список пиров и список трекеров. Для пиров отображаются адрес, название клиента и скорости обмена; при включённом определении страны также показывается флаг.

Определение страны использует сервис `ipwho.is`: публичный IP-адрес пира отправляется этому сервису для получения страны. Локальные и частные IP-адреса не отправляются, а полученные результаты кэшируются в памяти на время работы GTorrent. Эту функцию можно отключить в настройках приватности.

## Интерфейс и запуск

GTorrent поддерживает тёмную и светлую темы, русский и английский языки, работу через системный трей, сворачивание в трей при закрытии окна, запуск вместе с Windows и запуск сразу свёрнутым в трей.


# [ENG]

# GTorrent

GTorrent is a Windows BitTorrent client built on **MonoTorrent**. The application lets you add downloads using `.torrent` files and magnet links, manage the queue and transfer speeds, create torrent files, and view peer and tracker information.

## Features

- Adding downloads from `.torrent` files and magnet links.
- Retrieving magnet metadata from peers and viewing the file list before adding a download.
- Choosing a download folder, creating a subfolder, selecting files, and setting their priorities.
- Creating `.torrent` files from individual files or folders, with configurable trackers, comments, and private-torrent settings.
- Download management: start, pause, stop, force start, hash recheck, open a downloaded file or its folder, and copy a magnet link.
- A download queue with manual reordering and a limit on the number of active downloads.
- Global and per-torrent download and upload speed limits, including a separate upload limit when there are no active downloads.
- Settings for DHT, Peer Exchange (PEX), Local Peer Discovery (LPD), and port forwarding via UPnP / NAT-PMP.
- Views for torrent files, information, peers, trackers, and transfer-speed graphs.
- Download labels, dark and light themes, Russian and English interfaces, system tray support, and Windows startup.

## Adding and creating torrents

GTorrent supports two ways to add downloads: `.torrent` files and magnet links.

When a magnet link is added, the application retrieves its metadata from peers and then displays the file list. Before downloading starts, you can choose the destination folder, create a separate subfolder, assign a label, and select which files to download.

GTorrent can also create `.torrent` files from a selected file or folder. You can specify trackers and a comment, and mark the torrent as private.

## Download management

Each download can be started, paused, stopped, force-started, or hash-rechecked. You can open a downloaded file or its containing folder, copy its magnet link, assign a label, and set individual speed limits.

GTorrent supports a download queue. Items can be reordered manually, and the maximum number of active downloads can be configured in Settings. When an active download completes or is paused, the next queued download starts automatically when a queue slot is available.

## Connections and peer discovery

Peer discovery and exchange can use **DHT** and **PEX**. You can also enable Local Peer Discovery (**LPD**) and automatic port forwarding via **UPnP / NAT-PMP**.

Speed settings let you configure global download and upload limits, per-torrent limits, and a separate upload speed when there are no active downloads.

## Peer and tracker information

The lower panel provides views for torrent files and their priorities, general torrent information, the peer list, and trackers. For peers, GTorrent displays the address, client name, and transfer speeds; when country detection is enabled, it also displays a country flag.

Country detection uses the `ipwho.is` service: a peer's public IP address is sent to this service to retrieve its country. Local and private IP addresses are not sent, and lookup results are cached in memory while GTorrent is running. This feature can be disabled in Privacy settings.

## Interface and startup

GTorrent supports dark and light themes, Russian and English languages, the system tray, minimizing to the tray when the window is closed, starting with Windows, and starting minimized to the tray.

**Created by: frz** [frz](https://github.com/frz13)
