# Исследования

<details>
<summary>Оглавление</summary>

- [Фоновое потребление служб и программ Windows](#фоновое-потребление-служб-и-программ-windows)
  - [MMCSS](#mmcss)
    - [`SystemResponsiveness`](#systemresponsiveness)
      - [Чтение и нормализация](#чтение-и-нормализация)
      - [Период и фазы планировщика](#период-и-фазы-планировщика)
      - [Ожидание и переходы фаз](#ожидание-и-переходы-фаз)
      - [Оценка загрузки логических процессоров](#оценка-загрузки-логических-процессоров)
    - [`NetworkThrottlingIndex`](#networkthrottlingindex)
      - [Диапазон значений](#диапазон-значений)
      - [Состояние сетевого ограничения](#состояние-сетевого-ограничения)
      - [Обработка ограничения в NDIS](#обработка-ограничения-в-ndis)
      - [Приём через NetAdapterCx](#приём-через-netadaptercx)
      - [Выбор обработчика приёма](#выбор-обработчика-приёма)
      - [Очередь NBL и владение буферами](#очередь-nbl-и-владение-буферами)
    - [Остальные параметры `SystemProfile`](#остальные-параметры-systemprofile)
      - [Ожидание планировщика](#ожидание-планировщика)
      - [Интервалы ожидания и дедлайны](#интервалы-ожидания-и-дедлайны)
      - [Лимиты регистрации потоков](#лимиты-регистрации-потоков)
      - [Резервирование и освобождение квот](#резервирование-и-освобождение-квот)
    - [Профили задач `SystemProfile\Tasks`](#профили-задач-systemprofiletasks)
      - [Интерфейс AVRT](#интерфейс-avrt)
      - [Категория, приоритет и привязка к CPU](#категория-приоритет-и-привязка-к-cpu)
      - [Расчёт базовых приоритетов](#расчёт-базовых-приоритетов)
      - [Параметры времени и дополнительные поля](#параметры-времени-и-дополнительные-поля)
    - [Адреса функций и диагностические данные](#адреса-функций-и-диагностические-данные)
  - [SysMain](#sysmain)
    - [Предварительная загрузка](#предварительная-загрузка)
    - [Приоритеты фоновых потоков](#приоритеты-фоновых-потоков)
    - [Конфигурация компонентов](#конфигурация-компонентов)
    - [Настройка memory compression](#настройка-memory-compression)
    - [Состояние функций `Get-MMAgent`](#состояние-функций-get-mmagent)
    - [Параметры Prefetch](#параметры-prefetch)
    - [Использование памяти и I/O](#использование-памяти-и-io)
    - [Специализированные конфигурации](#специализированные-конфигурации)
  - [Memory Compression](#memory-compression)
    - [Размещение страниц](#размещение-страниц)
    - [Выбор страниц и условия работы](#выбор-страниц-и-условия-работы)
    - [Формат сжатия](#формат-сжатия)
    - [Восстановление при page fault](#восстановление-при-page-fault)
    - [Хранилище и файл подкачки](#хранилище-и-файл-подкачки)
    - [Учёт памяти](#учёт-памяти)
    - [Управление через `MMAgent`](#управление-через-mmagent)
  - [Частота прерываний по системному таймеру (разрешение таймера)](#частота-прерываний-по-системному-таймеру-разрешение-таймера)
    - [Интервал, частота и точность ожидания](#интервал-частота-и-точность-ожидания)
    - [Запрос разрешения: `timeBeginPeriod` и `NtSetTimerResolution`](#запрос-разрешения-timebeginperiod-и-ntsettimerresolution)
    - [Хранение запроса в `_EPROCESS`](#хранение-запроса-в-_eprocess)
    - [Что показывает `NtQueryTimerResolution`](#что-показывает-ntquerytimerresolution)
    - [`Sleep`, готовность потока и per-process](#sleep-готовность-потока-и-per-process)
    - [`GlobalTimerResolutionRequests`](#globaltimerresolutionrequests)
    - [Windows 11 и игнорирование запроса](#windows-11-и-игнорирование-запроса)
    - [Микрорегулировка: `0,5` и `0,507 мс`](#микрорегулировка-05-и-0507-мс)
    - [RTSS и гибридное ожидание](#rtss-и-гибридное-ожидание)
    - [Рекомендация](#рекомендация)
    - [Адреса функций и диагностические данные](#адреса-функций-и-диагностические-данные-1)
  - [Сериализация окончания таймера (SerializeTimerExpiration)](#сериализация-окончания-таймера-serializetimerexpiration)
  - [О Tickless kernel (Bcd store параметры)](#о-tickless-kernel-bcd-store-параметры)
  - [GameInputSvc](#gameinputsvc)
    - [Клиент, хост службы и экземпляр сеанса](#клиент-хост-службы-и-экземпляр-сеанса)
    - [Триггер запуска и WNF](#триггер-запуска-и-wnf)
    - [Управление сеансами](#управление-сеансами)
    - [Выбор DLL и создание сервера](#выбор-dll-и-создание-сервера)
    - [Устройства и обработка ввода](#устройства-и-обработка-ввода)
    - [ALPC и общие буферы](#alpc-и-общие-буферы)
    - [Ожидания и восстановление экземпляров](#ожидания-и-восстановление-экземпляров)
    - [Отличие найденной GameInputRedist 3.1](#отличие-найденной-gameinputredist-31)
    - [`BackgroundInput` в локальном реестре](#backgroundinput-в-локальном-реестре)
    - [Что следует из исследования](#что-следует-из-исследования)
    - [Адреса функций](#адреса-функций)
- [Метрики PresentMon и анализ статтеров](#метрики-presentmon-и-анализ-статтеров)
  - [Какие интервалы измеряет PresentMon](#какие-интервалы-измеряет-presentmon)
  - [Как вычисляются метрики CPU и GPU](#как-вычисляются-метрики-cpu-и-gpu)
    - [CPU Busy, CPU Wait и FrameTime](#cpu-busy-cpu-wait-и-frametime)
    - [GPU Busy, GPU Time, GPU Wait и GPU Latency](#gpu-busy-gpu-time-gpu-wait-и-gpu-latency)
  - [Что показывают 1% low и 0,1% low](#что-показывают-1-low-и-01-low)
    - [Проверка на синтетических данных](#проверка-на-синтетических-данных)
    - [Ограничения 1% low и 0,1% low](#ограничения-1-low-и-01-low)
  - [Разбор пика на трассе](#разбор-пика-на-трассе)
  - [Frame Generation и задержка](#frame-generation-и-задержка)

</details>


## Фоновое потребление служб и программ Windows

Службы используют ресурсы и вызывают события, как и обычные программы, но это не означает, что их потребление будет значительным.

![servicesduration](/docs/services_duration.png)

Даже самые долгие потоки svhost.exe не длятся дольше 5-6 микросекунд, что очень мало

![serviceswork](/docs/services_work.png)

Суммарное количество потоков и их активность очень мизерная 

Отключение служб без учёта системных зависимостей нарушает работу связанных компонентов. Минимальная экономия ресурсов не оправдывает потерю функциональности и стабильности системы.

- Начиная с **23h2** (Май 2023 года) фоновые процессы были ограничены в фоновом потреблении за счет снижение частоты опроса ([1](https://blogs.windows.com/windowsdeveloper/2023/05/26/delivering-delightful-performance-for-more-than-one-billion-users-worldwide)), что еще больше уменьшает фоновую работу системы.

- Данное правило не распространяется на драйвера: обработчики DPC/ISR выполняются вне контекста стандартного планировщика, а сами драйверы работают по событиям и активируются только по прерыванию. При оценке влияния также учитывайте режим исполнения: user-mode или kernel-mode.

### MMCSS

Multimedia Class Scheduler Service (MMCSS) управляет приоритетами зарегистрированных мультимедийных потоков. Регистрация выполняется через `AvSetMmThreadCharacteristics` с указанием профиля задачи, например `Audio` или `Pro Audio`. [Microsoft Learn](https://learn.microsoft.com/ru-ru/windows/win32/procthread/multimedia-class-scheduler-service)

Глобальные параметры находятся в `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile`. `SystemResponsiveness` и `NetworkThrottlingIndex` имеют тип `REG_DWORD`.

| Параметр | Назначение | Штатное значение |
| --- | --- | --- |
| `SystemResponsiveness` | Долю периода, которую MMCSS оставляет низкоприоритетным потокам при конкуренции за CPU. | `20` DEC / `0x14` HEX |
| `NetworkThrottlingIndex` | Лимит обработки входящих сетевых данных, который MMCSS передаёт NDIS. | `10` DEC / `0x0A` HEX |

 Штатные значения в таблице приведены по документации Microsoft. [Windows MIDI Services](https://microsoft.github.io/MIDI/kb/mmcss-task-settings/#the-windows-defaults)

#### `SystemResponsiveness`

##### Чтение и нормализация

`CiConfigInitialize` нормализует значение до десятков и сохраняет результат в `CiSystemResponsiveness`. После открытия `SystemProfile` отсутствие параметра или ошибка чтения `REG_DWORD` дают подстановку `100` из `CiConfigReadDWORD`. Значение `100` завершает инициализацию с `STATUS_SERVER_DISABLED`.

| Значение в реестре (DEC) | Результат |
| --- | --- |
| `0–9` или больше `100` | Подстановка `20`. |
| `10–99` | Округление вниз до десятков: `19 → 10`, `99 → 90`. |
| `100` | Драйвер возвращает `STATUS_SERVER_DISABLED` (`0xC0000080`). |

```c
// CiConfigInitialize, после открытия SystemProfile
uint32_t value = CiConfigReadDWORD(key, SystemResponsivenessName, 100);
CiSystemResponsiveness = (value < 10 || value > 100)
    ? 20
    : (value / 10) * 10;

if (CiSystemResponsiveness == 100)
    return STATUS_SERVER_DISABLED;
```

Десятичное `100` соответствует `0x64`. Ввод `10` в шестнадцатеричном режиме Regedit сохраняет десятичное `16`, которое нормализуется до `10`. [Microsoft Learn](https://learn.microsoft.com/ru-ru/windows/win32/procthread/multimedia-class-scheduler-service#registry-settings)

##### Период и фазы планировщика

Драйвер читает `SchedulerPeriod` в единицах по 100 нс. Он принимает значения от `50 000` до `1 000 000` включительно (от 5 до 100 мс). При ошибке чтения или выходе за диапазон используется `100 000` (10 мс).

```c
// DriverEntry, после успешного чтения конфигурации
exhausted = CiSchedulerPeriod * CiSystemResponsiveness / 100;
boosted   = CiSchedulerPeriod - exhausted;
```

| `SystemResponsiveness` (DEC) | Boosted при периоде 10 мс | Exhausted при периоде 10 мс |
| --- | --- | --- |
| `20` | 8 мс | 2 мс |
| `10` | 9 мс | 1 мс |

Расчёт интервалов встроен в `DriverEntry` по смещению `mmcss+0xF773`. Публичный PDB этой версии не содержит отдельного символа `CsInitialize`.

##### Ожидание и переходы фаз

- **Boosted.** `CiSchedulerThreadFunction` через `CiSchedulerSetPriority` выставляет приоритеты с учётом категории и состояния задачи. После ожидания `CiSchedulerWait` проверяет загрузку логических процессоров. При признаках нехватки времени для других потоков следующий проход цикла выставляет exhausted-приоритеты.
- **Exhausted.** Потоки MMCSS получают заранее рассчитанный базовый приоритет в диапазоне `1–7`. Они могут продолжать выполняться, пока на процессоре нет готовых потоков с более высоким приоритетом. После ожидания цикл возвращается к boosted. [Microsoft Learn](https://learn.microsoft.com/ru-ru/windows/win32/procthread/multimedia-class-scheduler-service#thread-priorities)

`CiSchedulerWait` передаёт в `CiSchedulerSleep` режим ожидания `0`, `1` или `2` в зависимости от текущей фазы и `Lazy Mode`.

```c
if (!CiThreadsMovedUp) {
    CiSchedulerSleep(0, exhausted, wakeupReason);
    return true;  // следующий проход с boosted-приоритетами
}

if (CiSchedulerInLazyMode)
    CiSchedulerSleep(2, CiSchedulerLazyModeTimeout, wakeupReason);
else
    CiSchedulerSleep(1, boosted, wakeupReason);

// Далее проверяются причины пробуждения и загрузка CPU.
```

При отсутствии признаков нехватки CPU фаза boosted может продлеваться. `Lazy Mode`, события и дедлайны задач изменяют длительность ожидания. Рассчитанные интервалы задают сроки работы планировщика; фактическое время CPU определяется готовностью потоков и нагрузкой.

##### Оценка загрузки логических процессоров

В `CiSystemDetectPotentiallyStarvedProcessors` планировщик обходит логические процессоры. Для каждого он проверяет, простаивал ли процессор со времени предыдущего замера, и сравнивает изменения накопительных счётчиков, полученных от ядра. Одна разность строится из суммы трёх счётчиков. Другая используется как опорный интервал для расчёта порога. Драйвер сохраняет оба снимка для следующего замера.

Порог для одного логического процессора рассчитывается целочисленно.

```c
budget = (referenceDelta * (100 - CiSystemResponsiveness)) / 100;
threshold = (budget * 90) / 100;

if (!cpuIdledSinceLastSample && trackedDelta > threshold)
    potentiallyStarvedProcessors |= cpuBit;
```

При `referenceDelta = 1 000` и `CiSystemResponsiveness = 20` порог составляет `720` единиц счётчика. Бит устанавливается при `trackedDelta > 720` и отсутствии простоя. Проверка выполняется отдельно для каждого логического процессора.

- Если маска потенциально перегруженных процессоров ненулевая, драйвер сбрасывает историю простоя. В обычной ветке `CiSchedulerWait` следующий проход тогда использует exhausted-приоритеты.
- Если маска пустая, драйвер добавляет единицу в историю. Когда накопится `IdleDetectionCycles` таких замеров подряд, `CiSchedulerWait` может перейти к `LazyModeTimeout`.
- Если в списке планировщика нет потоков для обновления, `CiSchedulerThreadFunction` убирает свой дедлайн и переходит в `CiSchedulerDeepSleep`. Добавление подходящего потока может разбудить планировщик.

`CiSchedulerSleep` помещает срок текущей фазы в общую очередь дедлайнов задач и устанавливает таймер на ближайший срок. Дедлайн задачи может вызвать пробуждение до окончания boosted или exhausted. Следующая фаза определяется причиной пробуждения.

#### `NetworkThrottlingIndex`

##### Диапазон значений

| Значение в реестре | Результат |
| --- | --- |
| `0` | Драйвер подставляет `1`. |
| `1–70` (DEC) | Использует заданный лимит. |
| `71–4294967294` (DEC) | Драйвер подставляет `70`. |
| `0xFFFFFFFF` | MMCSS пропускает настройку этого ограничения в NDIS. Планировщик MMCSS запускается независимо от сетевого значения. |
| Значение отсутствует или не читается как `REG_DWORD` | Драйвер подставляет `10` (`0x0A`). |

При `SystemResponsiveness = 100` инициализация заканчивается до чтения `NetworkThrottlingIndex`.

##### Состояние сетевого ограничения

`CiScheduledThreadCount` учитывает зарегистрированные потоки с внутренним флагом задачи. Флаг устанавливается для категорий `Medium` и `High`. Создание записи потока и возобновление процесса увеличивают счётчик. Очистка записи и приостановка процесса уменьшают его. Переходы между boosted и exhausted оставляют счётчик прежним.

```c
// CiThreadIncrementScheduledCount, после проверки флага задачи
if (++CiScheduledThreadCount == 1)
    CiNdisUpdateThrottleState();

// CiThreadDecrementScheduledCount, после той же проверки
if (--CiScheduledThreadCount == 0)
    CiNdisUpdateThrottleState();
```

Обе функции обновляют счётчик под блокировкой. При переходах `0 → 1` и `1 → 0` функция `CiNdisUpdateThrottleState` может поставить рабочий элемент в очередь. Он вызывает `CiNdisThrottle`, который сверяет текущий счётчик с последним успешно применённым состоянием и при необходимости отправляет запрос в `\Device\Ndis`.

```c
// CiNdisThrottle, одна итерация обновления состояния
bool shouldThrottle = CiScheduledThreadCount != 0;

if (shouldThrottle != CiNdisThrottledDown) {
    uint32_t limit = shouldThrottle ? CiNetworkThrottlingIndex : 0xFFFFFFFF;
    if (NT_SUCCESS(SendToNdis(0x170040, limit)))
        CiNdisThrottledDown = shouldThrottle;
}
```

`SendToNdis` обозначает вызов `ZwDeviceIoControlFile` с подготовленным буфером. Если `0xFFFFFFFF` задано в реестре, MMCSS пропускает открытие `\Device\Ndis` для этого механизма.

##### Обработка ограничения в NDIS

Запрос `0x170040` попадает в `ndisConfigurePeriodicReceives`. Она сохраняет лимит, который `ndisPeriodicReceivesGetMaxNblCount` использует как верхнюю границу при выборе размера пачки. Приёмная ветка `ndisMIndicateReceiveNblsWithThrottling` может разбить цепочку на пачки или отложить передачу NBL.

- **`NET_BUFFER_LIST` (NBL).** Минипорт передаёт цепочку NBL через `NdisMIndicateReceiveNetBufferLists`. Один NBL может описывать несколько `NET_BUFFER`. Число NBL и число кадров на линии могут различаться. [Структура NET_BUFFER_LIST](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/nbl/ns-nbl-net_buffer_list), [NdisMIndicateReceiveNetBufferLists](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ndis/nf-ndis-ndismindicatereceivenetbufferlists)
- **`DISPATCH_LEVEL`.** Минипорт часто передаёт NBL из DPC и сообщает текущий IRQL флагом `NDIS_RECEIVE_FLAGS_DISPATCH_LEVEL`. Пока DPC выполняется на логическом процессоре, обычный поток MMCSS на том же процессоре ждёт даже с повышенным приоритетом. [Отслеживание IRQL в NDIS](https://learn.microsoft.com/en-us/windows-hardware/drivers/network/dispatch-irql-tracking), [Receive Side Throttle в NDIS](https://learn.microsoft.com/en-us/windows-hardware/drivers/network/receive-side-throttle-in-ndis-6-20)

Документированный интерфейс `NDIS_RECEIVE_THROTTLE_PARAMETERS` позволяет NDIS передать минипорту лимит `MaxNblsToIndicate` на один вызов DPC. Если у минипорта остались NBL, он выставляет `MoreNblsPending`, и NDIS вызывает DPC снова. [Microsoft Learn](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ndis/ns-ndis-_ndis_receive_throttle_parameters)

В документации для Windows Vista штатное значение `10` описывается как 10 пакетов за миллисекунду во время ограничения. В указанной реализации NDIS индекс участвует в выборе размера пачки NBL. [Windows Internals, 6-е издание](https://download.microsoft.com/download/1/4/0/14045a9e-c978-47d1-954b-92b9fd877995/97807356648739_samplechapters.pdf)

`CiNdisThrottle` формирует запрос размером 16 байт. MMCSS заполняет поля, NDIS проверяет версию, размер и параметры ограничения.

| Смещение в буфере | Размер | Значение и назначение |
| --- | --- | --- |
| `+0x00` | 2 байта | Версия `1` |
| `+0x02` | 2 байта | Размер `16` |
| `+0x04` | 4 байта | Индекс ограничения или `0xFFFFFFFF` для снятия ограничения |
| `+0x08` | 8 байт | `-1`. NDIS сохраняет это поле как относительный срок для `KeSetTimer` в ветке отложенного приёма. |

В `ndisPeriodicReceivesGetMaxNblCount` есть ветка, которая сравнивает индекс с текущим размером пачки из таблицы `ndisPeriodicReceivesNblCounts`. Например, при индексе `10` и табличном размере `8` функция возвращает `8`. При табличном размере `16` она возвращает `10`.

```c
// ndisPeriodicReceivesGetMaxNblCount, условные имена полей
if (!periodicReceivesEnabled)
    return 0xFFFFFFFF;
if (useConfiguredLimitDirectly)
    return configuredLimit;
return min(configuredLimit, nblCounts[currentBatchIndex]);
```

Обработчик проверяет версию и размер, отклоняет нулевой индекс и для конечного лимита требует ненулевое поле срока. В одном пути NDIS отбирает из очереди до рассчитанного числа NBL, затем обрабатывает следующую пачку отдельно. В другом такой предел передаётся минипорту перед вызовом receive DPC. Предел применяется на этапе разбора очереди либо перед передачей управления receive DPC минипорта.

##### Приём через NetAdapterCx

Классический минипорт передаёт цепочку `NET_BUFFER_LIST` в `NdisMIndicateReceiveNetBufferLists`. Клиент NetAdapterCx работает с кольцами `NET_RING`; преобразование данных очереди и передачу NBL в NDIS выполняет расширение класса. [Переход с минипорта NDIS на NetAdapterCx](https://learn.microsoft.com/en-us/windows-hardware/drivers/netcx/porting-ndis-miniport-drivers-to-netadaptercx)

1. Когда в очереди появляются принятые данные, клиент может уведомить расширение через `NetRxQueueNotifyMoreReceivedPacketsAvailable`. У PCI-адаптера уведомление часто приходит из DPC прерывания.
2. NetAdapterCx опрашивает очередь через `EvtPacketQueueAdvance`. Клиент заполняет дескрипторы пакетов и фрагментов, продвигает индексы колец, передаёт готовые данные ОС и выставляет новые буферы для устройства.
3. В `NetAdapterCx.sys` функция `NxNblDatapath::IndicateReceiveNetBufferLists` передаёт цепочку и число NBL в импортированную из `ndis.sys` функцию `NdisMIndicateReceiveNetBufferLists`. [Очереди и опрос NetAdapterCx](https://learn.microsoft.com/en-us/windows-hardware/drivers/netcx/transmit-and-receive-queues), [Приём через net rings](https://learn.microsoft.com/en-us/windows-hardware/drivers/netcx/receiving-network-data-with-net-rings)

```text
Классический минипорт ──────────────── цепочка NBL ──┐
                                                      ├─ NdisMIndicateReceiveNetBufferLists
Клиент NetAdapterCx ── net rings ── NetAdapterCx ─────┘
```

`NetworkThrottlingIndex` передаётся в NDIS запросом `0x170040`. Ограничение применяется в приёмных путях, использующих `ndisPeriodicReceives`. Выбор пути определяется конфигурацией минипорта и назначенным обработчиком приёма.

`EvtPacketQueueAdvance` допускает вызов при IRQL до `DISPATCH_LEVEL` включительно. Фактический IRQL определяется контекстом вызова очереди. [Контракт EvtPacketQueueAdvance](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/netpacketqueue/nc-netpacketqueue-evt_packet_queue_advance)

В WinDbg `!ndiskd.netadapter` показывает сетевой адаптер, `!ndiskd.cxadapter` — объект `NETADAPTER`, а `!ndiskd.netqueue` и `!ndiskd.netrb` — очереди и кольца NetAdapterCx. [Отладка клиента NetAdapterCx](https://learn.microsoft.com/en-us/windows-hardware/drivers/netcx/debugging-a-netadaptercx-client-driver)

##### Выбор обработчика приёма

`MiniportSupportsReceiveThrottle` учитывает версию интерфейса NDIS и флаги минипорта. В одной из веток включения периодического приёма NDIS перебирает минипорты. Для подходящего адаптера без поддержки ограничения в собственном DPC он может установить обработчик `ndisMIndicateReceiveNblsWithThrottling`.

`ndisMBeginNormalMode` назначает обработчик по полю режима приёма. В псевдокоде `receiveMode` обозначает поле блока минипорта по смещению `+0xC60`, `receiveHandler` — поле по `+0x858`.

```c
// ndisMBeginNormalMode, выбор обработчика
if (miniport->receiveMode == 1)
    miniport->receiveHandler = ndisMIndicateReceiveNblsWithThrottling;
else
    miniport->receiveHandler = ndisMDispatchReceiveNetBufferLists;
```

Один из путей `NdisMIndicateReceiveNetBufferLists` загружает этот указатель и вызывает обработчик с цепочкой NBL, номером порта, количеством элементов и флагами приёма. Для пути с собственной поддержкой ограничения в минипорте бюджет может применяться **до** этого вызова, через `MaxNblsToIndicate` в параметрах DPC. [Receive Side Throttle в NDIS](https://learn.microsoft.com/en-us/windows-hardware/drivers/network/receive-side-throttle-in-ndis-6-20)

NetAdapterCx планирует опрос очереди клиента и передаёт готовую цепочку через `NxNblDatapath::IndicateReceiveNetBufferLists → NdisMIndicateReceiveNetBufferLists`. NDIS обрабатывает цепочку в соответствии с назначенным минипорту receive handler. Расписание опроса очереди и выбор обработчика NDIS относятся к разным этапам приёма.

##### Очередь NBL и владение буферами

Флаг `NDIS_RECEIVE_FLAGS_RESOURCES` меняет время жизни буферов. При сброшенном флаге NDIS может удерживать исходные NBL до их явного возврата. При выставленном флаге минипорт забирает исходную цепочку сразу по завершении индикации. Для отложенной обработки NDIS может создать собственную копию. [Контракт NdisMIndicateReceiveNetBufferLists](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ndis/nf-ndis-ndismindicatereceivenetbufferlists), [Приём в протокольном драйвере](https://learn.microsoft.com/en-us/windows-hardware/drivers/network/receiving-data-in-protocol-drivers)

| Условие или этап | Обработка |
| --- | --- |
| `DISPATCH_LEVEL`, флаг `RESOURCES` сброшен | При активном режиме очереди NDIS связывает исходные NBL со списком отложенного приёма адаптера и обновляет счётчик элементов. В этой ветке суммарное число элементов после добавления должно быть меньше `1 000`. |
| Очередь не принимает цепочку | При переполнении входная цепочка передаётся в `ndisReturnNetBufferListsInternal`. Порог относится к вместимости очереди и задаётся отдельно от `NetworkThrottlingIndex`. |
| `DISPATCH_LEVEL`, флаг `RESOURCES` выставлен | Вызывается отдельная ветка по `ndis+0x33700`. Для отложенного приёма она выделяет новый NBL, копирует данные и пытается поставить копию в очередь. Исходная цепочка остаётся у минипорта после возврата. |
| Обработка очереди | `ndisPeriodicReceivesWorker` вызывает функцию по `ndis+0x331C0`. Она отрезает от начала очереди пачку до текущего лимита, обновляет указатели и счётчик под блокировкой. Дальнейшая передача учитывает порт, сохранённый при постановке в очередь. Если элементы остались, код планирует продолжение обработки. |

При очереди из `25` NBL и бюджете `10` проход извлекает до `10` элементов. Остальные остаются до следующего прохода. Интервал между проходами определяется планированием и таймером. Пропускная способность зависит также от размеров данных и частоты обработки.

`NxNblDatapath::IndicateReceiveNetBufferLists` ожидает сброшенный `RESOURCES`. Установленный флаг переводит выполнение в проверку `int 2Ch` перед обычным вызовом NDIS. Дальнейшее распределение по очередям и обработчикам выполняется внутри NDIS.

#### Остальные параметры `SystemProfile`

`CiConfigInitialize` читает глобальные параметры как `REG_DWORD`. Колонка «Подстановка» содержит внутреннее значение для отсутствующего или неподходящего параметра. Значения, записанные в реестр при установке Windows или OEM, могут отличаться от внутренних подстановок.

##### Ожидание планировщика

| Параметр | Допустимые значения (DEC) | Подстановка | Применение |
| --- | --- | --- | --- |
| `NoLazyMode` | Драйвер проверяет младший байт DWORD. Нулевой байт оставляет проверку включённой, ненулевой её пропускает. | `0` | `CiSystemDetectPotentiallyStarvedProcessors` выходит досрочно при ненулевом флаге. Глубокое ожидание без активных потоков — отдельная ветка. |
| `IdleDetectionCycles` | `1–31` циклов. За пределами диапазона используется `2`. | `2` | Число последовательных проверок без признаков нехватки процессорного времени для других потоков, после которых `CiSchedulerWait` может перейти в `Lazy Mode`. |
| `LazyModeTimeout` | Любой ненулевой DWORD в единицах по 100 нс. Ноль заменяется подстановкой. | `1 000 000` (100 мс) | Интервал ожидания в `Lazy Mode`. Дедлайны и события могут разбудить планировщик раньше. |
| `SchedulerTimerResolution` | `0–10 000` в единицах по 100 нс. Значения выше `10 000` ограничиваются этим числом. | `10 000` (1 мс) | Нижняя граница запрошенной задержки до дедлайна в `CiSchedulerTaskIndexYield`. |

История загрузки сдвигается на один бит при каждом замере. Обнаружение потенциальной нехватки процессорного времени обнуляет историю. При `IdleDetectionCycles = 2` две последовательные проверки без таких признаков формируют маску `0b11`.

```c
// CiSystemDetectPotentiallyStarvedProcessors, после проверки NoLazyMode
idleMask = (1u << IdleDetectionCycles) - 1;
idleHistory = potentiallyStarvedProcessors != 0
    ? 0
    : ((idleHistory << 1) | 1u) & idleMask;
// CiSchedulerWait сверяет idleHistory с idleMask.
```

`LazyModeTimeout = 0xFFFFFFFF` задаёт интервал около 429,5 с. Специальная обработка `0xFFFFFFFF` как отключения ограничения предусмотрена для `NetworkThrottlingIndex`.

##### Интервалы ожидания и дедлайны

При `SchedulerPeriod = 1 000 000` и `SystemResponsiveness = 20` интервалы составляют 80 мс boosted и 20 мс exhausted. `IdleDetectionCycles = 2` задаёт число последовательных проверок без признаков нехватки CPU. Частота этих проверок зависит от пробуждений планировщика. Обнаружение нехватки времени сбрасывает историю в `00`, в том числе после накопленного `01`.

`NoLazyMode` обрабатывается по младшему байту. Значение `1` пропускает проверку, значение `0x100` сохраняет её выполнение.

`SchedulerTimerResolution` применяется отдельно, в `CiSchedulerTaskIndexYield`. Там могут быть основной дедлайн и более ранний предварительный. Если после приведения к нижней границе предварительный дедлайн совпадает с основным или оказывается позже него, драйвер убирает предварительный.

```c
deadlineDelay = max(requestedDelay, CiSchedulerTimerResolution);
preDeadlineDelay = requestedPreDelay;  // 0xFFFFFFFF означает отсутствие
if (preDeadlineDelay != 0xFFFFFFFF) {
    preDeadlineDelay = max(preDeadlineDelay, CiSchedulerTimerResolution);
    if (preDeadlineDelay >= deadlineDelay)
        preDeadlineDelay = 0xFFFFFFFF;
}
deadline = KeQueryInterruptTimePrecise(...) + deadlineDelay;
```

При пороге 1 мс запрос с основным дедлайном через 3 мс и предварительным через 0,4 мс даст 3 мс и 1 мс. Если запросить 0,8 мс и 0,4 мс, оба значения сначала станут 1 мс. В очередь попадёт только основной дедлайн.

##### Лимиты регистрации потоков

| Параметр | Допустимые значения (DEC) | Подстановка | Область действия |
| --- | --- | --- | --- |
| `MaxThreadsPerProcess` | `8–128` | `32` | Число зарегистрированных в MMCSS потоков одного процесса. |
| `MaxThreadsTotal` | `64–65 535` | `256` | Общее число зарегистрированных в MMCSS потоков в системе. |

`CiThreadCreate` сначала проверяет общий лимит, затем лимит процесса. Когда один из них исчерпан, внутренняя регистрация возвращает `STATUS_TOO_MANY_THREADS` (`0xC0000129`). Лимиты учитывают регистрации MMCSS; создание обычных потоков использует отдельные ограничения системы. [Коды NTSTATUS](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-erref/596a1078-e883-4972-9bbc-49e60bebca55)

##### Резервирование и освобождение квот

При создании записи `CiThreadCreate` сначала резервирует место в общем счётчике `CiTotalThreads`, потом в счётчике процесса. При отказе второй проверки он возвращает первое место. Если обе проверки прошли, но запись потока создать не удалось, драйвер освобождает оба места напрямую или через `CiThreadCleanup`, в зависимости от стадии ошибки.

| Событие | Общая квота и квота процесса | Сетевой `CiScheduledThreadCount` |
| --- | --- | --- |
| Успешная регистрация | По одному занятому месту | `+1` для учитываемого потока, если процесс не приостановлен. |
| Процесс приостановлен | Места остаются заняты | Учитываемые потоки исключаются из счётчика до возобновления. |
| Поток снят с регистрации или завершился | Оба места освобождаются | Учитываемый поток вычитается, если ещё учитывался к моменту очистки. |

`CiThreadCleanup` повторно проверяет флаг очистки под блокировкой. Обработка закрытия дескриптора и уведомления о завершении потока освобождает квоту одной записи однократно.

Пример достижения квоты при `MaxThreadsPerProcess = 8`, `MaxThreadsTotal = 64`, профиль `Games`.

| Состояние процесса | Результат регистрации |
| --- | --- |
| Восемь отдельных потоков удерживают регистрации. | Девятая регистрация возвращает Win32 `565`. |
| Одна регистрация завершена через `AvRevertMmThreadCharacteristics`. | Освобождённое место допускает повторную регистрацию. |

#### Профили задач `SystemProfile\Tasks`

Профиль применяется к зарегистрировавшемуся потоку по имени, переданному в AVRT. `Tasks\Games` задаёт параметры регистраций с именем `Games`. Профили включают `Audio`, `Capture`, `DisplayPostProcessing`, `Distribution`, `Games`, `Playback`, `Pro Audio` и `Window Manager`. Набор может расширяться Windows и OEM. [Профили задач MMCSS](https://learn.microsoft.com/ru-ru/windows/win32/procthread/multimedia-class-scheduler-service#registry-settings), [Журнал чтения реестра](/docs/MMCSS-reg-keys.txt)

`CiConfigInitializeFromRegistry` перебирает подразделы `Tasks` и читает каждый профиль по таблице `CiConfigTaskValues`. Если чтение поля возвращает ошибку, `CiConfigQueryValue` берёт встроенную подстановку. Если значение прочитано, но проверка отвергает его, драйвер пропускает профиль. `Priority = 17` выходит за допустимый диапазон и приводит к пропуску профиля. В таблицах приведены внутренние подстановки драйвера; значения готовых профилей Windows могут отличаться. [Регистрация Audio и Pro Audio](https://microsoft.github.io/MIDI/kb/mmcss-task-settings/)

##### Интерфейс AVRT

`AvSetMmThreadCharacteristicsW` регистрирует **вызывающий поток**. При первом вызове приложение передаёт `TaskIndex = 0`. Возвращённый `TaskIndex` идентифицирует группу задачи, а дескриптор используется для управления конкретной регистрацией. `AvSetMmThreadPriority` задаёт относительный приоритет потока. `AvRevertMmThreadCharacteristics` завершает регистрацию. [AvSetMmThreadCharacteristicsW](https://learn.microsoft.com/en-us/windows/win32/api/avrt/nf-avrt-avsetmmthreadcharacteristicsw), [AvRevertMmThreadCharacteristics](https://learn.microsoft.com/en-us/windows/win32/api/avrt/nf-avrt-avrevertmmthreadcharacteristics)

В `avrt.dll` регистрация открывает `\Device\MMCSS\MmThread` через `NtCreateFile`. В ядре запрос проходит через `CiDispatchCreate` и `CiDispatchCreateMmThreadClient` к `CiThreadCreate`. Драйвер связывает поток с профилем, сохраняет исходные значения приоритета и маски CPU и создаёт запись регистрации.

| Операция в AVRT | Обработка |
| --- | --- |
| `AvSetMmThreadPriority` | Для обычного дескриптора посылает запрос `0x222003` с относительным приоритетом. `CiThreadSetRelativePriority` пересчитывает приоритеты записи потока. |
| `AvQuerySystemResponsiveness` | Посылает `0x222007` и читает значение, используемое MMCSS. |
| `AvTaskIndexYield` | Посылает `0x222017` с двумя DWORD. `CiSchedulerTaskIndexYield` проверяет и устанавливает сроки задачи. Это отдельный путь от регистрации потока. |
| `AvRevertMmThreadCharacteristics` | Закрывает обычный дескриптор через `NtClose`. `CiDispatchCleanup` вызывает очистку записи, которая освобождает квоты и восстанавливает сохранённые приоритеты. |

При недоступном пути к устройству и результате запуска `ERROR_SERVER_DISABLED` или `ERROR_SERVICE_DISABLED` AVRT поддерживает альтернативный путь со специальным дескриптором `-1`. Для него `AvQuerySystemResponsiveness` возвращает `100` внутри DLL, а `AvSetMmThreadPriority` отправляет для текущего потока альтернативный запрос со значением `9 + relative`. Обработка относится к вызывающему потоку.

Пример результатов AVRT при действующем MMCSS и `SystemResponsiveness = 20`. [AvQuerySystemResponsiveness](https://learn.microsoft.com/en-us/windows/win32/api/avrt/nf-avrt-avquerysystemresponsiveness)

| Имя профиля | Результат |
| --- | --- |
| `Audio`, `Pro Audio`, `Games` | Дескриптор регистрации; `AvQuerySystemResponsiveness` возвращает `20`. |
| Отсутствующее имя | Нулевой дескриптор и ошибка Win32 `1550`. |

##### Категория, приоритет и привязка к CPU

| Поле | Тип и значения | Подстановка | Применение |
| --- | --- | --- | --- |
| `Scheduling Category` | `REG_SZ`, `Low` / `Medium` / `High` | `Low` | Выбирает правила расчёта boosted-приоритета. Для `Medium` и `High` `CiConfigTaskPolicy` также выставляет флаг, который проверяют функции счётчика `CiScheduledThreadCount`. |
| `Priority` | `REG_DWORD`, `1–8` | `1` | Входит в расчёт приоритета, включая exhausted. Для `High` `CiConfigTaskPolicy` устанавливает boosted-базу `24` до относительной поправки потока. |
| `Background Only` | `REG_SZ`, `True` / `False` | `False` | По документации `True` обозначает задачу без интерфейса, чей приоритет не меняется из-за смены фокуса окна. |
| `BackgroundPriority` | `REG_DWORD`, `1–8` | Внутренняя подстановка `0` | `CiThreadUpdatePriorities` рассчитывает фоновый приоритет. Для заданных `1–8` расчёт даёт `8–15`. При подстановке используется относительный приоритет потока. Явно записанный `0` выходит за допустимый диапазон. |
| `Affinity` | `REG_DWORD`, битовая маска | `0xFFFFFFFF` | `CiConfigTaskPolicy` пересекает её с маской доступных системе логических процессоров. Если пересечение пустое, берётся маска системы. При регистрации потока `CiThreadCreate` пытается применить рассчитанную маску, если она отличается от текущей. |
| `Priority When Yielded` | `REG_DWORD`, `1–19` | `16` | Верхняя граница boosted-приоритета при обработке окна `yield` с дедлайном. Например, если обычный boosted-приоритет равен `22` и поле равно `16`, в этой ветке применяется `16`. |

`Priority When Yielded` применяется в отдельной ветке `CiSchedulerSetPriority`. Когда поток находится в boosted и для задачи действует ограничение yield, код выбирает меньшее из boosted-приоритета потока и `Priority When Yielded`. В exhausted используется свой приоритет из диапазона `1–7`.

##### Расчёт базовых приоритетов

`Priority` из реестра задаёт исходное значение профиля. `AvSetMmThreadPriority` передаёт относительную поправку для конкретного потока, например `AVRT_PRIORITY_NORMAL = 0` или `AVRT_PRIORITY_HIGH = +1`. Драйвер сначала рассчитывает возможные приоритеты, затем `CiSchedulerSetPriority` выбирает нужный с учётом фазы и дедлайна. [AvSetMmThreadPriority](https://learn.microsoft.com/en-us/windows/win32/api/avrt/nf-avrt-avsetmmthreadpriority)

`CiConfigTaskPolicy` и `CiThreadUpdatePriorities` рассчитывают приоритеты по категории, параметрам профиля и поправке `relative`. `Priority` переводится во внутренний диапазон `0–7` вычитанием единицы.

```c
p = Priority - 1;
exhausted = clamp((uint8_t)(p + relative), 1, 7);
background = 8 + (hasBackgroundPriority ? BackgroundPriority - 1 : relative);

switch (category) {
case Low:    boosted = background;                       break;
case Medium: boosted = clamp(16 + p + relative, 16, 23);  break;
case High:   boosted = clamp(24 + relative, 23, 26);      break;
}
```

| Категория | `Priority` | `BackgroundPriority` | `relative` | Boosted | Exhausted |
| --- | --- | --- | --- | --- | --- |
| `Medium` | `6` | `4` | `0` | `21` | `5` |
| `Medium` | `6` | `4` | `+1` | `22` | `6` |
| `Medium` | `8` | `4` | `+2` | `23` | `7` |
| `High` | `1` | `4` | `+1` | `25` | `1` |
| `Low` | `6` | `4` | `0` | `11` | `5` |

Таблица содержит рассчитанные поля записи до учёта yield и других состояний. При обычной регистрации `CiThreadCreate` включает в список периодического планировщика потоки с флагом `Medium` или `High`.

В этой реализации `CiThreadUpdatePriorities` ограничивает boosted-приоритет `Medium` значением `23`. Документированный диапазон Microsoft для `Medium` составляет `16–22`. [Документированные диапазоны MMCSS](https://learn.microsoft.com/en-us/windows/win32/procthread/multimedia-class-scheduler-service#thread-priorities)

При расчёте exhausted сумма приводится к беззнаковому байту до ограничения диапазона. При `Priority = 1` и `relative = −1` получается `255`, после ограничения — `7`.

##### Параметры времени и дополнительные поля

| Поле | Тип и значения | Подстановка | Обработка |
| --- | --- | --- | --- |
| `Clock Rate` | `REG_DWORD`, `5 000–10 000` в единицах по 100 нс | `10 000` (1 мс) | Драйвер читает значение и сохраняет его в профиле. Microsoft описывает его как подсказку для планирования. Гарантия, действовавшая в Vista и Server 2008, снята начиная с Windows 7 и Server 2008 R2. |
| `Latency Sensitive` | `REG_SZ`, `True` / `False` | `False` | Драйвер читает и сохраняет флаг. Дальнейшее применение к приоритетам, таймерам или задержке в описанных путях не установлено. |
| `GPU Priority` | `REG_DWORD`, по документации `0–31` | — | Microsoft указывает, что поле не используется. Поле отсутствует в `CiConfigTaskValues`. |
| `SFIO Priority` | `REG_SZ`, по документации `Idle` / `Low` / `Normal` / `High` | — | Поле относится к приоритету запланированного ввода-вывода. Microsoft указывает, что оно не используется. Поле отсутствует в `CiConfigTaskValues`. |

Диапазоны, внутренние подстановки и правила чтения полей задаются `CiConfigTaskValues` и `CiConfigQueryValue`. Публичные поля описаны в справочнике MMCSS. [Microsoft Learn](https://learn.microsoft.com/ru-ru/windows/win32/procthread/multimedia-class-scheduler-service#registry-settings)

#### Адреса функций и диагностические данные

<details>
<summary>Символы и адреса функций</summary>

| Участок | Символы и смещения |
| --- | --- |
| Чтение параметров | `mmcss!CiConfigInitialize` (`+0xF010`), `mmcss!CiConfigReadDWORD` (`+0xFD00`) |
| Расчёт интервалов и ожидание | `mmcss+0xF773` внутри `DriverEntry`, `mmcss!CiSchedulerWait` (`+0x2650`) |
| Счётчик потоков | `mmcss!CiThreadIncrementScheduledCount` (`+0xE880`), `mmcss!CiThreadDecrementScheduledCount` (`+0xE820`) |
| Запрос NDIS | `mmcss!CiNdisThrottle` (`+0xEC30`), `ndis+0x18EE26`, `ndis!ndisConfigurePeriodicReceives` (`+0x51300`) |
| Размер пачки и приём NBL | `ndis!ndisPeriodicReceivesGetMaxNblCount` (`+0x332C0`), `ndis!ndisMIndicateReceiveNblsWithThrottling` (`+0x32110`) |
| Передача NBL из NetAdapterCx | `NetAdapterCx!NxNblDatapath::IndicateReceiveNetBufferLists` (`+0x25740`), вызов импорта NDIS по `+0x25811` |
| Глобальные лимиты потоков | `mmcss!CiThreadCreate` (`+0xDC70`), `mmcss!CiTryIncrementTotalThreadCount` (`+0x3E60`) |
| Чтение полей профиля | `mmcss!CiConfigTaskValues` (`+0x12000`), `mmcss!CiConfigQueryValue` (`+0xFE90`) |
| Выбор обработчика приёма | `ndis!ndisMBeginNormalMode` (`+0x76410`), проверка поддержки `ndis!MiniportSupportsReceiveThrottle` (`+0x51260`) |
| Дедлайны задачи | `mmcss!CiSchedulerTaskIndexYield` (`+0x3320`) |
| Расчёт базового приоритета | `mmcss!CiConfigTaskPolicy` (`+0x10250`), `mmcss!CiThreadUpdatePriorities` (`+0xE330`) |
| Проверка загрузки и выбор срока | `mmcss!CiSystemDetectPotentiallyStarvedProcessors` (`+0x3040`), `mmcss!CiSchedulerSleep` (`+0x1F80`) |
| Очередь приёма | `ndis!ndisPeriodicReceivesWorker` (`+0x32AB0`), снятие пачки по `ndis+0x331C0`, ветка копирования по `ndis+0x33700` |
| Регистрация и очистка | `avrt!AvSetMmThreadCharacteristicsW` (`+0x16C0`), `mmcss!CiDispatchCreateMmThreadClient` (`+0xD7E0`), `mmcss!CiThreadCleanup` (`+0xE4E0`) |

![Декомпиляция чтения SystemResponsiveness и NetworkThrottlingIndex](/docs/MMCSS-SystemResponsiveness.png)

</details>

<details>
<summary>Поток MMCSS в процессе System и стек WinDbg</summary>

На снимке системный поток `CiSchedulerThreadFunction` ждёт таймер внутри `CiSchedulerWait`.

![Поток MMCSS в процессе System](/docs/MMCSS-Thread.png)

```text
    0: kd> ? 1084
    Evaluate expression: 4228 = 00000000`00001084
    0: kd> !thread -t 43c 6
    THREAD ffff9482ee22a040  Cid 0004.043c  Teb: 0000000000000000 Win32Thread: 0000000000000000 WAIT: (Executive) KernelMode Alertable
        ffff9482ee305360  Timer2SynchronizationObject
    Not impersonating
    DeviceMap                 ffffbe85132a1730
    Owning Process            ffff9482e275d040       Image:         System
    Attached Process          N/A            Image:         N/A
    Wait Start TickCount      450003
    Context Switch Count      718985         IdealProcessor: 13
    UserTime                  00:00:00.000
    KernelTime                00:00:01.265
    Win32 Start Address mmcss!CiSchedulerThreadFunction (0xfffff8074ea918f0)
    Stack Init fffff68f551df5f0 Current fffff68f551df0c0
    Base fffff68f551e0000 Limit fffff68f551d9000 Call 0000000000000000
    Priority 27  BasePriority 27  Priority Floor 27  IoPriority 2  PagePriority 5
    Child-SP          RetAddr               : Args to Child                                                           : Call Site
    fffff68f`551df100 fffff807`7905a764     : ffffce81`2b059180 ffffce81`2b059198 00000000`00000000 ffff9482`e2883280 : nt!KiSwapContext+0x76
    fffff68f`551df240 fffff807`79115cad     : 00000000`00000000 00000000`00000000 fffff68f`551df3d0 00000000`00000000 : nt!KiSwapThread+0x6d4
    fffff68f`551df2d0 fffff807`79113ec9     : 00000000`00000000 00000000`00000000 ffff53c7`00000000 00000000`00000000 : nt!KiCommitThreadWait+0x39d
    fffff68f`551df360 fffff807`4ea928be     : ffff9482`ee305360 fffff68f`00000000 ffff9482`f2cb4a00 ffff9482`f2cb4a01 : nt!KeWaitForSingleObject+0x859
    fffff68f`551df440 fffff807`4ea91a0d     : fffff807`4ea9a250 fffff807`4ea9a250 ffff9482`f6c62c90 ffff9482`f6c62c90 : mmcss!CiSchedulerWait+0x26e
    fffff68f`551df520 fffff807`7928b77a     : ffff9482`00000021 ffff9482`ee22a040 00000000`00000080 fffff807`4ea918f0 : mmcss!CiSchedulerThreadFunction+0x11d
    fffff68f`551df570 fffff807`794a31b4     : ffffce81`2a991180 ffff9482`ee22a040 fffff807`7928b720 00000000`00000000 : nt!PspSystemThreadStartup+0x5a
    fffff68f`551df5c0 00000000`00000000     : fffff68f`551e0000 fffff68f`551d9000 00000000`00000000 00000000`00000000 : nt!KiStartSystemThread+0x34
```

</details>

<details>
<summary>Примеры обращений к реестру</summary>

```text
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile : IdleDetectionCycles
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile : LazyModeTimeout
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile : MaxThreadsPerProcess
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile : MaxThreadsTotal
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile : NetworkThrottlingIndex
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile : NoLazyMode
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile : SchedulerPeriod
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile : SchedulerTimerResolution
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile : SystemResponsiveness
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile\Tasks\Audio : Affinity
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile\Tasks\Audio : Background Only
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile\Tasks\Audio : BackgroundPriority
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile\Tasks\Audio : Clock Rate
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile\Tasks\Audio : Latency Sensitive
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile\Tasks\Audio : Priority
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile\Tasks\Audio : Priority When Yielded
    Registry\Machine\SOFTWARE\Microsoft\Windows NT\CurrentVersion\MultiMedia\systemprofile\Tasks\Audio : Scheduling Category
```

[Список обращений из записи запуска Windows](/docs/MMCSS-reg-keys.txt)

</details>

### SysMain

SysMain выполняет предварительную загрузку данных и кода приложений, управляет компонентами page combining и передаёт ядру параметры memory compression. Для управления функциями предусмотрены отдельные параметры `MMAgent`. [Enable-MMAgent](https://learn.microsoft.com/en-us/powershell/module/mmagent/enable-mmagent?view=windowsserver2025-ps)

#### Предварительная загрузка

Предварительная загрузка использует историю обращений приложений к данным и коду. Выбранные страницы загружаются в физическую память до последующего обращения приложения. Пока страницы остаются резидентными, обращение к ним обходится без повторного чтения накопителя. [Enable-MMAgent](https://learn.microsoft.com/en-us/powershell/module/mmagent/enable-mmagent?view=windowsserver2025-ps)

`PfSvResPriContextPrefetch` формирует диапазоны из баз `cadrespri.7db`, `dynrespri.7db` и статической базы. Обработку выполняет `PfSvPrefetchContextPrefetchThread`. Внутренняя функция по RVA `0x299B0` упаковывает диапазоны в запрос `NtSetSystemInformation` класса `0x4F`, `SystemSuperfetchInformation`.

```cpp
request.Version = 0x2D;
request.Magic = 0x6B756843;
request.Operation = 5;
request.Data = preparedRanges;
request.DataLength = preparedRangesSize;

status = NtSetSystemInformation(
    0x4F,                 // SystemSuperfetchInformation
    &request,
    sizeof(request));    // обёртка 0x20 байт в этой DLL
```

Буфер запроса содержит выбранные диапазоны. Выполнение операции передаётся ядру.

| Операция `SystemSuperfetchInformation` | Назначение | Обработчик в DLL |
| --- | --- | --- |
| `2` | Получение текущих параметров. | `PfSvQueryPrefetchParameters` |
| `5` | Передача подготовленного запроса предварительной загрузки. | RVA `0x299B0` |
| `0x12` | Управление сбором данных. | `PfSvSuperfetchTracingControl` |

#### Приоритеты фоновых потоков

`PfSvServiceWorkerThreadSetUp` устанавливает приоритеты CPU, I/O и памяти в соответствии с флагами рабочего потока и глобального контекста.

| Флаг `workerFlags` | Действие |
| --- | --- |
| `0x01` | Пропустить установку приоритета памяти. |
| `0x02` | Пропустить установку приоритета I/O. |
| `0x04` | Пропустить установку приоритета CPU. |
| `0x08` | Выбрать приоритет CPU `-15`. |
| `0x10` | Выбрать приоритет CPU `-2`, если отсутствует `0x08`. |

При отсутствии `0x08` и `0x10` выбирается приоритет CPU `-1`. Приоритет CPU устанавливается только при `(globalFlags & 0x30000) == 0`. Установка приоритетов I/O и памяти допускается при `(globalFlags & 0x30000) < 0x30000`.

```cpp
if ((globalFlags & 0x30000) < 0x30000) {
    HANDLE thread = GetCurrentThread();

    if ((workerFlags & 0x02) == 0)
        PfSetIoPriorityThread(thread, 0);

    if ((workerFlags & 0x01) == 0)
        PfSetPagePriorityThread(thread, 1);

    if ((workerFlags & 0x04) == 0 &&
        (globalFlags & 0x30000) == 0) {
        int priority = -1;
        if (workerFlags & 0x08)
            priority = -15;
        else if (workerFlags & 0x10)
            priority = -2;
        SetThreadPriority(thread, priority);
    }
}
```

`PfSetIoPriorityThread` передаёт значение в `NtSetInformationThread` с классом `0x16`. `PfSetPagePriorityThread` использует класс `0x18`. Значение приоритета памяти `1` соответствует `MEMORY_PRIORITY_VERY_LOW`. При прочих равных страницы с более низким приоритетом раньше исключаются из рабочего набора. [MEMORY_PRIORITY_INFORMATION](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/ns-processthreadsapi-memory_priority_information)

Обработчик по RVA `0x780C4` также поддерживает временный приоритет памяти. В соответствующей ветви он сохраняет прежнее значение, устанавливает `1` на время обработки и восстанавливает сохранённое значение при выходе.

`PfSvPrefetchContextPrefetchThread` в обычной ветви передаёт `workerFlags=3`. В этом случае `PfSvServiceWorkerThreadSetUp` пропускает установку приоритетов I/O и памяти. В других ветвях используются другие сочетания флагов.

#### Конфигурация компонентов

`PfSvCompConfigure` получает параметры среды через `PfSvCompEnvGet`, затем `PfSvCompApplyRules` рассчитывает маску компонентов.

Входные условия включают SKU системы, параметры памяти, политики ресурсов и `HybridDriveEnabled`. `PfSvCompApplyRules` применяет таблицу из 20 правил и маску компонентов, разрешённых для SKU.

Раздел реестра — `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Superfetch`.

| Параметр | Назначение | Обработка |
| --- | --- | --- |
| `AdminEnable` | Маска административного включения компонентов. | `PfSvCompApplyRules` проверяет полученный набор на совместимость и зависимости. |
| `AdminDisable` | Маска административного отключения компонентов. | Полученный набор также проходит проверку. |
| `StartedComponents` | Маска запущенных компонентов. | Записывается SysMain и используется при формировании результата `Get-MMAgent`. |
| `MemCompressionOptions` | Параметр настройки хранилища памяти в ядре. | `PfSvConfigureKernelFeatures` принимает `0` или `1`. При отсутствии или другом значении применяется выбор по условиям системы. |

`AdminEnable` и `AdminDisable` имеют тип `REG_DWORD`. Отсутствующий параметр допускается, неподходящий тип приводит к ошибке. При `(AdminEnable & AdminDisable) != 0` административные маски пропускаются, сохраняется результат правил для среды.

Порядок применения правил и административных масок в `PfSvCompApplyRules` приведён ниже.

```cpp
allowed = AllowedComponentsForSku(environment.sku);
desired = 0;

for (const auto& rule : ComponentRules) { // 20 правил в этой DLL
    if (Matches(rule, environment)) {
        desired &= ~rule.disableMask;
        desired |= rule.enableMask | Dependencies(rule.enableMask);
    }
}

if ((adminEnable & adminDisable) == 0) {
    candidate = desired & ~adminDisable;
    if (adminDisable != 0 && VerifyComponents(candidate, allowed) == 0)
        desired = candidate;

    candidate = desired | adminEnable;
    if (adminEnable != 0 && VerifyComponents(candidate, allowed) == 0)
        desired = candidate;
}

desired &= allowed;
```

`PfSvCompGetDependencies` добавляет зависимости, а `PfSvCompVerify` проверяет их наличие и несовместимые сочетания. Административная маска применяется только после этих проверок.

Желаемая маска хранится в глобальном контексте по `+0x140`, маска запущенных компонентов — по `+0x144`. `StartedComponents` отражает результат запуска, который может отличаться от выбранного набора.

#### Настройка memory compression

`PfSvConfigureKernelFeatures` настраивает хранилище памяти в ядре. При наличии бита `0x200` в желаемой маске компонентов и выполнении дополнительных условий функция читает `MemCompressionOptions`, формирует параметры и вызывает `NtSetSystemInformation` класса `0x6D`, `SystemStoreInformation`.

Параметры запроса — внешняя версия `1`, операция `0x13`, внутренний блок версии `9`. Успешное выполнение устанавливает бит `0x200` в маске запущенных компонентов. При ошибке бит в этой ветви не устанавливается.

```cpp
if ((desiredComponents & 0x200) != 0 && CanConfigureStore()) {
    options = ReadAndValidateMemCompressionOptions();
    storeParameters = BuildStoreParameters(options, environment);
    storeRequest.Data = &storeParameters;

    status = NtSetSystemInformation(
        0x6D,             // SystemStoreInformation
        &storeRequest,    // операция 0x13 в этой DLL
        sizeof(storeRequest));

    if (NT_SUCCESS(status))
        startedComponents |= 0x200;
}
```

`CanConfigureStore`, `ReadAndValidateMemCompressionOptions` и `BuildStoreParameters` обозначают группы проверок и операций. Внутренние флаги запроса зависят от условий системы.

Этот путь выполняет конфигурирование Store Manager. Алгоритм сжатия, выбор страниц и обработка содержимого хранилища выполняются в ядре и находятся за пределами описанной функции.

#### Состояние функций `Get-MMAgent`

`PS_MMAgent_Invoke_Get` вызывает обработчик по RVA `0x8BBC0` в режиме `2`. Он запрашивает состояние SysMain и читает `StartedComponents`, если служба работает. Для остановленной службы локальная маска остаётся нулевой.

Поля результата формируются по следующим условиям.

| Поле результата | Условие или источник значения |
| --- | --- |
| `MemoryCompression` | В прочитанной маске `StartedComponents` есть бит `0x200`. |
| `PageCombining` | В той же маске есть бит `0x100`. |
| `ApplicationPreLaunch` | В той же маске есть бит `0x2000`. |
| `ApplicationLaunchPrefetching` | Есть бит компонента `0x1`, успешно открыты параметры Prefetch, положителен дополнительный запрос состояния и установлен младший бит `EnablePrefetcher`. |
| `OperationAPI` | Те же условия, с проверкой бита `0x2` в `EnablePrefetcher`. |
| `MaxOperationAPIFiles` | Отдельно читается `MaxPrefetchFiles`. Начальное значение при формировании результата — `512`. |

`MemoryCompression` возвращает состояние компонента через маску SysMain. Количество сжатых страниц, коэффициент сжатия и затраты CPU этим методом не запрашиваются. Для остановленной SysMain соответствующие булевы поля формируются из нулевой маски независимо от содержимого хранилища памяти в ядре. [Get-MMAgent](https://learn.microsoft.com/en-us/powershell/module/mmagent/get-mmagent?view=windowsserver2025-ps)

Режимы включения и отключения в общем обработчике `MMAgent` изменяют `AdminEnable`, `AdminDisable` и `EnablePrefetcher`. Компонентам memory compression, page combining и application prelaunch соответствуют маски `0x200`, `0x100` и `0x2000`. В предусмотренных ветвях обработчик также вызывает `ChangeServiceConfigW` с автоматическим типом запуска SysMain.

#### Параметры Prefetch

`EnableSuperfetch` и `EnablePrefetcher` находятся в `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management\PrefetchParameters`.

`PfSvSuperfetchCheckAndEnable` получает эффективные параметры через `PfSvQueryPrefetchParameters`. При значении первого поля ответа `0x80000000` функция записывает `EnableSuperfetch=3` и обновляет локальное состояние. Затем проверяются два младших бита состояния.

Эффективная конфигурация получается запросом к ядру. Состояние отдельного значения реестра и ответ ядра учитываются на разных этапах обработки.

В `C:\Windows\Prefetch` хранятся `.pf` и базы связанных механизмов, в том числе `dynrespri.7db`, `PfPre_*.mkd` и `ResPriUHMStaticDb.ebd`. Файлы сохраняют данные предыдущей работы; их наличие не является признаком текущей активности компонента.

#### Использование памяти и I/O

Предварительно загруженные страницы могут находиться в RAM вне рабочего набора процесса с `sysmain.dll`. Они сохраняются до повторного обращения или переназначения диспетчером памяти. Обращение к резидентной странице разрешается без повторного чтения накопителя. [Working Set](https://learn.microsoft.com/en-us/windows/win32/memory/working-set)

Рабочий набор процесса отражает его резидентную память. Подготовленные для приложений страницы учитываются диспетчером памяти отдельно. Standby содержит также страницы, оставшиеся после обычных обращений приложений.

SSD уменьшает стоимость многих обращений к накопителю, но не устраняет задержки чтения и конкуренцию за I/O. Результат зависит от того, какие обращения удалось перенести из критического интервала и сколько ресурсов стоила подготовка.

| Условие | Возможный результат |
| --- | --- |
| Нужные страницы подготовлены и сохранились до обращения. | Меньше ожидания чтений при запуске или возврате к данным. |
| Страницы не понадобились или вытеснились раньше обращения. | Затраты на подготовку без соответствующего выигрыша. |
| Предварительное чтение конкурирует с I/O приложения. | Дополнительные запросы в очереди накопителя; влияние на задержку зависит от их обслуживания. |
| Повторный запуск уже использует данные из RAM. | Дополнительная предварительная загрузка тех же данных может не требоваться. |

Стоимость механизма складывается из чтений, обработки запросов и размещения страниц в RAM. Результат определяется долей подготовленных данных, использованных приложением до вытеснения.

#### Специализированные конфигурации

| Конфигурация | Особенности применения |
| --- | --- |
| [Soft real-time устройство](https://learn.microsoft.com/en-us/windows/iot/iot-enterprise/soft-real-time/soft-real-time-device) | Руководство Microsoft включает отключение SysMain в настройку устройства и приложения для определённой задачи с согласованным распределением ядер CPU. |
| [VDI](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remote-desktop-services-vdi-optimize-configuration) | Виртуализированное хранилище и сброс накопленного состояния между сеансами изменяют условия предварительной загрузки. Microsoft предусматривает оценку SysMain для конкретного окружения. |

<details>
<summary>Версия реализации и адреса функций</summary>

Модуль — x64 `sysmain.dll`, версия `10.0.26100.1000`. Символы соответствуют публичному PDB. RVA отсчитываются от ImageBase `0x180000000`.

```text
SHA-256   e6fa0129eacaa51a7e02b14be0f5ecb1168098ba08f5fc30dd4ba19cf97f0f52
PDB GUID  AD1F374E-84D4-21B4-CA6D-427C1581604C, Age 1
```

| Функция или адрес | RVA | Назначение |
| --- | --- | --- |
| `PfSvCompConfigure` | `0x3F1E8` | Получение среды и пересчёт компонентов. |
| `PfSvCompEnvGet` | `0x3F2BC` | Условия выбора конфигурации. |
| `PfSvCompApplyRules` | `0x6A8C4` | Таблицы правил, административные маски и проверки. |
| `PfSvCompGetDependencies` | `0x7C7C4` | Требования компонентов. |
| `PfSvCompVerify` | `0x88434` | Проверка допустимости набора. |
| `PfSvConfigureKernelFeatures` | `0x3D3C0` | `MemCompressionOptions` и запросы `SystemStoreInformation`. |
| `PfSvQueryPrefetchParameters` | `0x89558` | Запрос текущих параметров через класс `0x4F`. |
| `PfSvSuperfetchCheckAndEnable` | `0x8A938` | Проверка ответа и ветвь записи `EnableSuperfetch`. |
| `PfSvSuperfetchTracingControl` | `0x765B4` | Управление сбором данных. |
| `PfSvPrefetchContextPrefetchThread` | `0x3430` | Окружение потока, обработка и отмена. |
| `PfSvServiceWorkerThreadSetUp` | `0x3658` | Условная установка трёх видов приоритетов. |
| `PfSetIoPriorityThread` | `0x99094` | `NtSetInformationThread`, класс `0x16`. |
| `PfSetPagePriorityThread` | `0x1F278` | `NtSetInformationThread`, класс `0x18`. |
| `PfSvResPriContextPrefetch` | `0x3FB94` | Диапазоны из баз приоритетов ресурсов. |
| `PS_MMAgent_Invoke_Get` | `0x7F9A0` | Получение и упаковка флагов `MMAgent`. |
| Вспомогательный обработчик `MMAgent` | `0x8BBC0` | Состояние SCM, `StartedComponents`, чтение и изменение параметров. |
| Вспомогательный обработчик предварительной загрузки | `0x780C4` | Выполнение запроса и временный приоритет памяти. |
| Подготовка и отправка запроса диапазонов | `0x299B0` | Обёртка операции `5` класса `0x4F`. |

Маски, смещения и внутренние запросы относятся к указанной версии DLL.

</details>

### Memory Compression

Memory Compression хранит содержимое выбранных страниц в сжатом виде. Сжатые данные размещаются в compression store, которым управляют Memory Manager и Store Manager в ядре. Механизм сокращает физическую память, необходимую для сохранения редко используемых данных, и позволяет отложить часть записей в файл подкачки. [Memory Compression in Windows 10 RTM](https://learn.microsoft.com/en-us/shows/seth-juarez/memory-compression-in-windows-10-rtm)

#### Размещение страниц

Приложение работает с обычными виртуальными адресами. При перемещении содержимого страницы в store физическая страница исходного рабочего набора может быть освобождена, а данные сохраняются в сжатой записи. Следующее обращение проходит через обработчик page fault, который восстанавливает страницу перед продолжением работы потока.

```text
Страница в рабочем наборе приложения
  → выбор страницы для сохранения
  → сжатие содержимого
  → запись в compression store
  → повторное обращение приложения
  → page fault и восстановление страницы
  → продолжение работы приложения
```

Сжатие выполняется без потери данных. Единица исходных данных в описанных путях — страница размером `0x1000`, или 4096 байт. Размер сжатой записи зависит от содержимого страницы. Несколько записей могут занимать меньше физических страниц, чем исходные данные.

Адресное пространство процесса `Memory Compression` используется для хранения данных от имени ядра. Это размещение отделено от рабочих наборов приложений, чьи страницы были сохранены. [Memory compression store process](https://blogs.windows.com/windows-insider/2017/12/19/announcing-windows-10-insider-preview-build-17063-pc/)

В символах ядра используются следующие группы функций.

| Компонент | Назначение |
| --- | --- |
| `MiStore*` | Выбор и учёт страниц на стороне Memory Manager, запись modified pages, завершение faults и взаимодействие с подкачкой. |
| `SmPageWrite`, `SmPageRead` | Передача запросов записи и чтения Store Manager. |
| `SMKM_STORE_MGR<SM_TRAITS>` | Управление хранилищами и заданиями, выбор хранилища для страницы. |
| `SMKM_STORE<SM_TRAITS>` | Обработка запросов конкретного хранилища. |
| `ST_STORE<SM_TRAITS>` | Размещение, поиск и перенос записей внутри хранилища. |
| `SmStoreCompressBuffer`, `SmStoreDecompressBuffer` | Выбор пути сжатия и распаковки буфера страницы. |

#### Выбор страниц и условия работы

Основной сценарий — сохранение pageable-данных, которые удаляются из рабочих наборов и понадобятся при последующем обращении. Для неизменённых страниц отображённого файла существует также возможность повторного чтения исходного файла. Изменённые данные требуют сохранения актуального содержимого. [Working Set](https://learn.microsoft.com/en-us/windows/win32/memory/working-set)

`MiStoreWriteModifiedPages` вызывает `MiStoreCheckCandidatePage` для проверки кандидата. После подготовки служебных структур данные передаются через `SmPageWrite`. Учёт страницы и завершение записи выполняются отдельными функциями `MiStoreModifiedWriteComplete` и `MiStoreModifiedWriteCompletePfn`.

```text
MiStoreWriteModifiedPages
  ├─ MiStoreCheckCandidatePage
  ├─ MiStoreGetWriteSupport
  └─ SmPageWrite
       → обработка запроса Store Manager
       → сжатие и размещение данных

завершение записи
  → MiStoreModifiedWriteComplete
  → обновление состояния исходных страниц
```

`MiStoreUpdateMemoryConditions` рассчитывает состояние памяти раздела и передаёт его в `SMKM_STORE_MGR<SM_TRAITS>::SmUpdateMemoryConditions`. В расчёте используются абсолютные счётчики доступных страниц, запас страниц для подкачки и внутренние пороги.

| Поле раздела памяти | Назначение в обработке |
| --- | --- |
| `Vp.AvailablePages` | Текущее число доступных физических страниц. Участвует в выборе состояния памяти. |
| `Vp.TotalPagesForPagingFile` | Счётчик страниц, учитываемых для подкачки. Сравнивается с внутренними порогами. |
| `Store.MemoryConditionsLock` | Синхронизация обновления состояния. |
| `Store.StoreProcess` | Процесс, связанный с размещением данных store. |

В начальных ветвях `MiStoreUpdateMemoryConditions` значение `AvailablePages` сравнивается с `0xA0` и `0x420` — 160 и 1056 страниц. Дальнейшие ветви используют дополнительные пороги и состояние раздела. Результирующее состояние памяти определяется совокупностью этих условий.

Выбор страницы и выбор режима обработки выполняются на разных уровнях. Наличие доступного compression store разрешает соответствующий путь сохранения, а пригодность конкретной страницы проверяется при формировании запроса.

#### Формат сжатия

`SmStoreCompressBuffer` получает внутренний формат store и исходный буфер страницы. Для формата `0` таблица форматов выбирает кодек, связанный с `RtlCompressBufferLz4`. В `SmStoreDecompressBuffer` тому же формату соответствует вызов `RtlDecompressBufferLz4`.

| Участок | Обработка формата `0` |
| --- | --- |
| `SmStoreCompressBuffer` | Сжатие исходных 4096 байт через `RtlCompressBufferLz4`. |
| `SmStoreDecompressBuffer` | Распаковка через `RtlDecompressBufferLz4` в буфер на 4096 байт. |
| Другие внутренние форматы | Обрабатываются отдельными ветвями диспетчера. |

Внутренний формат store и код формата в таблице RTL — разные значения. В этой версии первая запись таблицы по RVA `0x11D50` равна `6`; Store Manager обращается к ней по индексу `0`. Номера относятся к внутренней реализации ядра.

При сжатии ветвь формата `0` ограничивает выходной буфер оставшимся местом в текущей странице назначения.

```cpp
// SmStoreCompressBuffer, ветвь storeFormat == 0
const uint32_t sourceSize = 0x1000;
uint32_t destinationCapacity =
    0x1000 - (uintptr_t(destination) & 0xFFF);

status = CompressWithLz4(
    source,
    sourceSize,
    destination,
    destinationCapacity,
    &compressedSize,
    workspace);
```

`CompressWithLz4` обозначает вызов `RtlCompressBufferLz4` с сокращённой записью аргументов. Вместимость буфера зависит от текущего смещения назначения. Успех операции, длина результата и состояние запроса учитываются при дальнейшем размещении.

Степень сжатия определяется повторяемостью данных внутри страницы. Для уже сжатых или высокоэнтропийных данных уменьшение размера может быть небольшим. Расход памяти включает также описатели записей, индексы и свободное место внутри выделенных областей.

#### Восстановление при page fault

`MiIssueHardFaultIo` содержит отдельный путь вызова `SmPageRead`. Store Manager выбирает запись и организует чтение данных. Один из путей переносит страницу через `SMKM_STORE<SM_TRAITS>::SmStDirectReadIssue` и `ST_STORE<SM_TRAITS>::StDmPageRetrieve`.

Название `MiIssueHardFaultIo` относится к внутреннему пути обработки. При наличии нужных данных store в RAM восстановление страницы выполняется без чтения накопителя.

В `ST_STORE<SM_TRAITS>::StDmSinglePageCopy` размер сохранённых данных определяет дальнейшую операцию. В ветви с длиной меньше `0x1000` вызывается `SmStoreDecompressBuffer`. В ветви копирования несжатых данных используется перенос содержимого буфера.

```cpp
// StDmSinglePageCopy, сокращённая ветвь переноса данных
if (storedSize < 0x1000) {
    status = SmStoreDecompressBuffer(...);
} else {
    CopyStoredData(destination, source, storedSize);
}
```

Ветвь LZ4 в `SmStoreDecompressBuffer` проверяет результат распаковки и размер восстановленных данных.

```cpp
// SmStoreDecompressBuffer, ветвь storeFormat == 0
status = DecompressWithLz4(
    destination, 0x1000,
    source, compressedSize,
    &restoredSize, workspace);

if (NT_SUCCESS(status) && restoredSize != 0x1000)
    status = STATUS_FILE_CORRUPT_ERROR; // 0xC0000102
```

`DecompressWithLz4` обозначает сокращённый вызов `RtlDecompressBufferLz4`. Ошибка кодека сохраняется. Успешная распаковка с размером, отличающимся от страницы, переводится в ошибку. После восстановления Memory Manager завершает обработку fault и возвращает странице состояние, допускающее доступ приложения.

Распаковка входит в задержку обращения к сохранённой странице. Продолжение потока зависит от получения исходных данных, выполнения кодека и завершения операций Memory Manager.

#### Хранилище и файл подкачки

Compression store и файл подкачки участвуют в сохранении данных на разных этапах. Сжатые данные, доступные в RAM, могут обслужить обращение без дискового чтения. Подсистема store также содержит операции вытеснения, изменения рабочего набора и взаимодействия с подкачкой.

| Состояние данных | Операции при обращении |
| --- | --- |
| Обычная страница уже резидентна и отображена. | Доступ через существующее отображение. |
| Страница сохранена в резидентной сжатой записи. | Поиск записи, распаковка и восстановление отображения. |
| Данные, нужные для восстановления, требуют чтения с накопителя. | Чтение данных, затем необходимые операции восстановления и распаковки. |

В ядре предусмотрены `MiStoreEvictPageFile`, `MiStoreEvictThread` и `SMKM_STORE<SM_TRAITS>::SmStTrimWsStoreBatch`. Структура `_MI_PARTITION_STORES` содержит `VirtualPageFileNumber`, `StoreProcess` и структуры управления вытеснением. Виртуальная нумерация страниц store используется внутри Memory Manager; физический `pagefile.sys` хранится на накопителе.

Уменьшение занятой RAM сохраняет обязательство системы обеспечить содержимое выделенной приложением памяти. Пока приложение сохраняет выделение, его данные остаются частью учёта committed memory. Размер физического представления и размер commit учитываются раздельно. [Introduction to page files](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file)

Файл подкачки расширяет системный commit limit. Memory Compression уменьшает физический объём хранения подходящих данных. Допустимый объём выделений определяется учётом commit, а не коэффициентом сжатия уже сохранённых страниц.

#### Учёт памяти

Для оценки размещения используются исходный объём данных, размер сжатого представления и расходы самого хранилища.

| Обозначение | Величина |
| --- | --- |
| `U` | Размер содержимого до сжатия. |
| `C` | Размер сжатых данных. |
| `M` | Описатели, индексы, выравнивание и незаполненное место выделенных областей. |
| `U / C` | Коэффициент сжатия содержимого. |
| `U − C − M` | Экономия физического хранения при заданном наборе данных. |

Четыре страницы по 4096 байт содержат 16 КиБ исходных данных. Если их сжатые записи занимают суммарно 4 КиБ, разница составляет 12 КиБ до учёта `M`. Реальный объём выделенного store зависит также от заполнения его областей.

Перемещение данных из рабочего набора приложения в store может уменьшить резидентный объём приложения и увеличить резидентный объём хранилища. В системном учёте учитываются оба размещения. Сжатые данные продолжают занимать RAM, пока находятся в памяти.

Затраты CPU складываются из сжатия, распаковки, работы индексов и управления памятью. Сжатие оплачивается при сохранении, распаковка — при восстановлении. Экономия I/O зависит от числа обращений, обслуженных из RAM, и последующего вытеснения данных хранилища.

#### Управление через `MMAgent`

Публичные команды управления используют отдельный параметр `MemoryCompression`. Команды изменения выполняются в PowerShell с правами администратора. [Enable-MMAgent](https://learn.microsoft.com/en-us/powershell/module/mmagent/enable-mmagent?view=windowsserver2025-ps), [Disable-MMAgent](https://learn.microsoft.com/en-us/powershell/module/mmagent/disable-mmagent?view=windowsserver2025-ps)

| Операция | Команда |
| --- | --- |
| Получить состояние функции. | `Get-MMAgent \| Select-Object MemoryCompression` |
| Включить функцию. | `Enable-MMAgent -MemoryCompression` |
| Отключить функцию. | `Disable-MMAgent -MemoryCompression` |

В `sysmain.dll` версии `10.0.26100.1000` функция соответствует биту `0x200` масок компонентов. Настройка изменяет административные маски, а `PfSvConfigureKernelFeatures` передаёт конфигурацию через `SystemStoreInformation`. Формирование результата `Get-MMAgent` описано в [разделе SysMain](#состояние-функций-get-mmagent).

`Get-MMAgent` возвращает состояние компонента по данным SysMain. Количество сохранённых страниц и текущее выполнение сжатия этим запросом не измеряются. Активность компрессора и декомпрессора относится к операциям Store Manager в ядре.

`PageCombining` имеет отдельный переключатель. Он объединяет страницы с одинаковым содержимым. Memory Compression уменьшает представление содержимого страницы с помощью кодека. [Cache and Memory Manager Improvements](https://learn.microsoft.com/en-us/windows-server/administration/performance-tuning/subsystem/cache-memory-management/improvements-in-windows-server)

<details>
<summary>Версия реализации и адреса функций</summary>

```text
Модуль      ntoskrnl.exe, x64
Версия      10.0.26100.9549
ImageBase   0x140000000
SHA-256     ca0c17444fdd7b8a090c30fd28dc3f3caa2493472538f11a92542981c086a13b
PDB GUID    0B343933-8F40-DDCD-568A-30E465A9576B
PDB Age     1
```

| Функция | RVA | Назначение |
| --- | --- | --- |
| `MiStoreWriteModifiedPages` | `0x3266C4` | Формирование записи modified pages в store. |
| `MiStoreCheckCandidatePage` | `0x3274E8` | Проверка страницы-кандидата. |
| `MiStoreGetWriteSupport` | `0x458E40` | Подготовка служебных структур записи. |
| `SmPageWrite` | `0x2F73C4` | Передача записи Store Manager. |
| `SmStoreCompressBuffer` | `0x2A9FD0` | Диспетчер сжатия страницы. |
| `RtlCompressBufferLz4` | `0x2ABF90` | Кодек сжатия LZ4. |
| `MiStoreUpdateMemoryConditions` | `0x2F8A9C` | Обновление условий памяти раздела. |
| `SMKM_STORE_MGR<SM_TRAITS>::SmUpdateMemoryConditions` | `0x2F78C0` | Передача состояния обработчикам store. |
| `MiIssueHardFaultIo` | `0x37838C` | Выбор пути I/O, включая `SmPageRead`. |
| `SmPageRead` | `0x2F7D00` | Чтение через Store Manager. |
| `SMKM_STORE<SM_TRAITS>::SmStDirectReadIssue` | `0x245034` | Выполнение чтения из store. |
| `ST_STORE<SM_TRAITS>::StDmPageRetrieve` | `0x429100` | Получение сохранённой страницы. |
| `ST_STORE<SM_TRAITS>::StDmSinglePageCopy` | `0x2C3AA4` | Выбор распаковки или копирования данных. |
| `SmStoreDecompressBuffer` | `0x3B28A0` | Диспетчер распаковки и проверка размера. |
| `RtlDecompressBufferLz4` | `0x3B2A50` | Кодек распаковки LZ4. |
| `MiStoreEvictPageFile` | `0x28B410` | Обработка вытеснения. |
| `SMKM_STORE<SM_TRAITS>::SmStTrimWsStoreBatch` | `0x2F83E0` | Работа с рабочим набором store. |

[Фрагменты дизассемблирования и полей PDB](/docs/MemoryCompression-kernel.txt)

Маски, внутренние форматы, поля структур и RVA относятся к указанной версии ядра.

</details>

### Частота прерываний по системному таймеру (разрешение таймера)

Разрешение таймера определяет гранулярность обслуживания таймерных ожиданий. Меньший интервал позволяет точнее выдерживать короткие задержки, но может увеличивать число пробуждений CPU и энергопотребление. Это имеет значение для мультимедиа, VoIP, игр и ограничителей FPS, использующих ожидание по таймеру ([1](https://learn.microsoft.com/en-us/windows/win32/api/timeapi/nf-timeapi-timebeginperiod)).

Инструкции, смещения и идентификаторы файлов сохранены отдельно ([1](/docs/TimerResolution-kernel.txt)).

#### Интервал, частота и точность ожидания

Для интервала `T` эквивалентная частота составляет `f = 1 / T`:

| Интервал | Эквивалентная частота | Назначение |
| --- | --- | --- |
| `15,625 мс` | `64 Гц` | Типичный исходный интервал на рассматриваемых Windows-системах. |
| `1 мс` | `1000 Гц` | Распространённый запрос приложений через `timeBeginPeriod(1)`. |
| `0,5 мс` | `2000 Гц` | Минимальный поддерживаемый интервал на исследуемой системе. |

`0,5 мс` соответствует более высокому разрешению, чем `1 мс`: числовое значение интервала меньше. Поддерживаемые границы зависят от платформы. Посмотреть их и текущее значение можно через **[ClockRes](https://learn.microsoft.com/en-us/sysinternals/downloads/clockres)**; для запроса из программы используется `NtQueryTimerResolution` ([1](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-exsettimerresolution), [2](https://github.com/winsiderss/phnt/blob/master/ntexapi.h)).

В таблице приведено соотношение интервала и частоты, а не результат подсчёта ISR на каждом ядре. Современная Windows учитывает таймеры разных типов и может повышать частоту аппаратных прерываний только на необходимую часть времени. Номинальное разрешение само по себе не описывает весь поток прерываний и переключений контекста ([1](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/high-resolution-timers)).

Более частое обслуживание таймеров помогает потоку раньше завершить ожидание. При этом поток может получить CPU и по другим причинам: завершению I/O, сигналу события или освобождению объекта синхронизации. Поэтому разрешение таймера не является общей частотой работы планировщика.

#### Запрос разрешения: `timeBeginPeriod` и `NtSetTimerResolution`

- **`timeBeginPeriod`** принимает интервал в целых миллисекундах. Приложение должно сопоставлять каждый успешный вызов с `timeEndPeriod` с тем же значением. Например, запрос `1` означает разрешение порядка `1 мс`, а не гарантированный возврат из любого ожидания ровно через миллисекунду ([1](https://learn.microsoft.com/en-us/windows/win32/api/timeapi/nf-timeapi-timebeginperiod)).
- **`NtSetTimerResolution`** принимает интервал в единицах по `100 нс`. Это позволяет передать дробное число миллисекунд: `10000` — `1 мс`, `5000` — `0,5 мс`, `5070` — `0,507 мс`. Поддерживаемые значения и фактический результат определяет система. Описание Native API есть в заголовках PHNT и исходной справке ([1](https://github.com/winsiderss/phnt/blob/master/ntexapi.h), [2](http://undocumented.ntinternals.net/index.html?page=UserMode%2FUndocumented%20Functions%2FTime%2FNtSetTimerResolution.html)).
- **`ExSetTimerResolution`** — отдельный интерфейс для драйверов. Его запросы также учитываются при выборе системного интервала. Поведение драйверного вызова нельзя автоматически переносить на внешнюю пользовательскую утилиту ([1](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-exsettimerresolution)).

Пример жизненного цикла запроса через Native API; это код внутри запрашивающего приложения:

```cpp
ULONG actualInterval;
NTSTATUS status = NtSetTimerResolution(5070, TRUE, &actualInterval);

if (NT_SUCCESS(status)) {
    // Работа, для которой требуется этот запрос разрешения.
    NtSetTimerResolution(5070, FALSE, &actualInterval);
}
```

`TRUE` регистрирует запрос текущего процесса, `FALSE` снимает его. Снятие запроса не означает немедленный возврат системы к `15,625 мс`: более короткий интервал может оставаться нужен другому процессу или драйверу. Завершение процесса также учитывается ядром через очистку его запроса, в том числе в `ExCleanTimerResolutionRequest` ([1](/docs/TimerResolution-kernel.txt)).

#### Хранение запроса в `_EPROCESS`

`NtSetTimerResolution` получает текущий процесс и изменяет его состояние. В исследуемой версии используются следующие поля:

| Поле | Смещение | Назначение в разобранных путях |
| --- | --- | --- |
| `SetTimerResolution` | `Flags +0x1F4`, бит `12` | Признак активного запроса процесса. |
| `SetTimerResolutionLink` | `Flags +0x1F4`, бит `31` | Признак регистрации записи в списке запросов. |
| `TimerResolutionLink` | `+0x5A0` | Связь с `ExpTimerResolutionListHead`. |
| `RequestedTimerResolution` | `+0x5B8` | Запрошенный интервал в единицах по `100 нс`. |
| `SmallestTimerResolution` | `+0x5BC` | Минимальный интервал, сохраняемый для диагностического учёта процесса. |
| `TimerResolutionIgnore` | `Flags3 +0x5FC`, бит `26` | Исключение запроса из расчёта при действующей политике игнорирования. |

Наличие процесса в списке и активность запроса — разные состояния. В ветви снятия запроса `NtSetTimerResolution` очищает `SetTimerResolution` и обнуляет `RequestedTimerResolution`; при обходе списка ядро отдельно проверяет активность записи ([1](/docs/TimerResolution-kernel.txt)).

`ExpUpdateTimerResolution` выбирает требуемый интервал. При полном пересчёте она учитывает активный запрос ядра, обходит список процессов и пропускает процессы с `TimerResolutionIgnore`. Затем ограничивает результат поддерживаемой нижней границей и при необходимости передаёт его в `ExpUpdateTimerConfiguration`.

Смысл ветви полного пересчёта; быстрый путь для нового более короткого запроса здесь опущен:

```cpp
interval = KeMaximumIncrement;

if (kernelRequestIsActive) {
    interval = min(interval, ExpKernelRequestedTimerResolution);
}

for (process : ExpTimerResolutionListHead) {
    if (process->SetTimerResolution && !process->TimerResolutionIgnore) {
        interval = min(interval, process->RequestedTimerResolution);
    }
}

interval = max(interval, KeMinimumIncrement);

if (configurationNeedsUpdate) {
    ExpUpdateTimerConfiguration(&interval, /* ... */);
}
```

Здесь `KeMaximumIncrement` — наибольший интервал, а `KeMinimumIncrement` — наименьший. Это границы длительности, поэтому их числовой порядок обратен формулировкам «минимальное» и «максимальное разрешение» ([1](/docs/TimerResolution-kernel.txt)).

#### Что показывает `NtQueryTimerResolution`

В исследуемом ядре запрос возвращает три системных значения:

```cpp
*firstOutput  = KeMaximumIncrement;
*secondOutput = KeMinimumIncrement;
*thirdOutput  = KePseudoHrTimeIncrement;
```

Он не принимает PID и не вычисляет точность ожидания для конкретного процесса. Например, полученный на исследуемой системе снимок — `156250`, `5000`, `156250`, то есть границы `15,625 / 0,5 мс` и текущее значение `15,625 мс`. Это состояние в момент запроса, а не постоянная характеристика всех запущенных приложений ([1](/docs/TimerResolution-kernel.txt)).

Ситуация, когда утилита показывает `0,5 мс`, а отдельный процесс продолжает получать длительные `Sleep(1)`, воспроизведена в исследовании изменения поведения Windows. Системное показание и результат ожидания другого процесса нужно проверять отдельно ([1](https://github.com/valleyofdoom/PC-Tuning/blob/main/docs/research.md#6-fixing-timing-precision-in-windows-after-the-great-rule-change)).

#### `Sleep`, готовность потока и per-process

Для ограничителя FPS желательно, чтобы `Sleep(n)` выдерживала заданную задержку с небольшим разбросом. Однако её контракт не гарантирует возврат ровно через `n` миллисекунд. Завершение интервала ожидания делает поток готовым к выполнению; фактический запуск зависит от доступности CPU и планирования ([1](https://learn.microsoft.com/en-us/windows/win32/api/synchapi/nf-synchapi-sleep)).

Для положительного конечного ожидания в исследуемом ядре прослеживается путь:

```text
NtDelayExecution
  → KeDelayExecutionThread
    → KiCommitThreadWait
      → постановка таймера и ожидание
      → истечение ожидания, готовность потока
      → получение CPU и возврат в приложение
```

Поэтому измеренная длительность включает подготовку и обслуживание ожидания, а также задержку до возобновления потока. Разрешение таймера влияет на таймерную часть, но не устраняет конкуренцию за CPU и задержки обработки прерываний. Начиная с Windows 8, `KeDelayExecutionThread` использует более точный расчёт относительного срока ожидания; точность расчёта срока и своевременность выполнения потока также различаются ([1](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/timer-accuracy)).

Поведение `timeBeginPeriod` изменилось в Windows 10 2004:

| Версия | Область действия запроса |
| --- | --- |
| До Windows 10 2004 | Запрос более высокого разрешения влиял на остальные процессы глобально. |
| Windows 10 2004 и новее | Для процессов без собственного запроса более высокое разрешение не гарантируется. |
| Windows 11 | Дополнительно учитывается видимость и слышимость приложения; запрос может игнорироваться для полностью скрытого или свёрнутого приложения. |

Именно отсутствие гарантии для другого процесса описано Microsoft. Это не означает, что у каждого процесса появился отдельный аппаратный генератор прерываний или что общие накладные расходы исчезли ([1](https://learn.microsoft.com/en-us/windows/win32/api/timeapi/nf-timeapi-timebeginperiod)).

В исследуемом ядре `PsTimerResolutionActive` проверяет два поля процесса:

```cpp
bool PsTimerResolutionActive(EPROCESS* process)
{
    return process->SetTimerResolution && !process->TimerResolutionIgnore;
}
```

В `KiCommitThreadWait` есть проверка `KiGlobalTimerResolutionRequests`. Когда глобальное поведение выключено, выбор пути обработки таймера дополнительно зависит от результата `PsTimerResolutionActive`. Упрощённый фрагмент соответствующей ветви:

```cpp
timerType = previouslyComputedTimerType;

if (KiGlobalTimerResolutionRequests != 0 ||
    PsTimerResolutionActive(currentProcess)) {
    timerType = 0;
}

timer->TimerType = timerType;
KiInsertTimerTable(/* ... */);
```

Поле `TimerType` находится по смещению `+0x3A` в `_KTIMER`. Здесь показан выбор в конкретном пути ожидания; его нельзя превращать в обещание определённого времени возврата из любого таймерного API ([1](/docs/TimerResolution-kernel.txt)).

Per-process позволяет не распространять короткие обычные ожидания на процессы, которым они не требуются. Это уменьшает ненужные пробуждения по сравнению с глобальным поведением. Если приложение использует короткие ожидания, но не запрашивает нужное разрешение, темп событий может оказаться хуже ожидаемого. Такой случай возможен и в играх; само наличие игры в системе не означает, что её ограничитель реализован через `Sleep` ([1](https://randomascii.wordpress.com/2020/10/04/windows-timer-resolution-the-great-rule-change/), [2](https://randomascii.wordpress.com/wp-content/uploads/2020/10/image-5.png)).

#### `GlobalTimerResolutionRequests`

Для закрытой игры запрос изнутри процесса может потребовать изменения приложения или внедрения кода. Это часто недоступно, в том числе из-за ограничений античита. Глобальное поведение позволяет проверить влияние запроса, сделанного отдельной утилитой, на ожидания игры.

```reg
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\kernel]
"GlobalTimerResolutionRequests"=dword:00000001
```

В исследуемом `ntoskrnl.exe` связь с реестром подтверждается записью в `CmControlVector`:

```text
Путь:       Session Manager\Kernel
Имя:        GlobalTimerResolutionRequests
Назначение: KiGlobalTimerResolutionRequests
```

Запись таблицы находится по RVA `0xC83C80`, переменная — по RVA `0xFC6C4C`. Это подтверждает обработку параметра данным ядром, а не только наличие строки в файле ([1](/docs/TimerResolution-kernel.txt)).

Ключ включает глобальное поведение запросов, но сам по себе не запрашивает `0,5 мс`. Для этого нужен активный запрос, например от **[SetTimerResolution](https://github.com/valleyofdoom/TimerResolution)**. После изменения параметра перезагрузите систему перед сравнением.

В исходном исследовании параметр проверен на Windows Server 2022 и Windows 11. В проверенных автором клиентских ядрах Windows 10 2004–22H2 соответствующий параметр не найден. Это результат исследования конкретных версий, а не документированный Microsoft контракт для всех будущих сборок ([1](https://github.com/valleyofdoom/PC-Tuning/blob/main/docs/research.md#6-fixing-timing-precision-in-windows-after-the-great-rule-change)).

При глобальном поведении короткое ожидание может получить и фоновый процесс, которому высокая точность не нужна. Это возвращает часть накладных расходов, от которых защищает per-process. Речь о потоках, использующих такие ожидания, а не о принудительном выполнении каждого фонового процесса на каждом прерывании.

#### Windows 11 и игнорирование запроса

На Windows 11 сворачивание, полное перекрытие окна и отсутствие слышимого содержимого могут привести к игнорированию запроса разрешения. Глобальный параметр не следует считать безусловным обходом этой политики: запрос утилиты, который перестал учитываться, не создаёт требуемого интервала для остальных процессов ([1](https://learn.microsoft.com/en-us/windows/win32/api/timeapi/nf-timeapi-timebeginperiod), [2](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-setprocessinformation)).

В ядре это связано с `TimerResolutionIgnore`. У `ExUpdateTimerResolutionPolicy` есть ранний выход при `KeDisableLowQosTimerResolution == 0`. В активной ветви функция меняет соответствующий бит и при наличии запроса вызывает пересчёт через `ExpUpdateTimerResolution`:

```cpp
if (KeDisableLowQosTimerResolution != 0 &&
    process->TimerResolutionIgnore != ignoreRequest) {
    process->TimerResolutionIgnore = ignoreRequest;

    if (process->SetTimerResolution) {
        ExpUpdateTimerResolution(/* полный пересчёт */);
    }
}
```

Сохранённый запрос и его участие в расчёте — отдельные состояния ([1](/docs/TimerResolution-kernel.txt)).

Приложение может явно отключить игнорирование своего запроса через `SetProcessInformation`:

```cpp
PROCESS_POWER_THROTTLING_STATE policy{};
policy.Version = PROCESS_POWER_THROTTLING_CURRENT_VERSION;
policy.ControlMask = PROCESS_POWER_THROTTLING_IGNORE_TIMER_RESOLUTION;
policy.StateMask = 0;

BOOL applied = SetProcessInformation(
    GetCurrentProcess(), ProcessPowerThrottling, &policy, sizeof(policy));
```

`ControlMask` выбирает управляемую политику, а нулевой `StateMask` выключает игнорирование. `applied` показывает успех вызова. Этот вызов присутствует в исходниках SetTimerResolution; его наличие не отменяет необходимости проверить фактическое ожидание на своей системе ([1](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-setprocessinformation), [2](https://github.com/valleyofdoom/TimerResolution/blob/main/SetTimerResolution/SetTimerResolution.cpp)).

#### Микрорегулировка: `0,5` и `0,507 мс`

Меньший запрошенный интервал не всегда даёт меньшую ошибку конкретного `Sleep(1)`. В исходном исследовании опубликованы такие результаты:

| Запрошенный интервал | Возвращённое значение | Измеренная длительность `Sleep(1)`, приблизительно |
| --- | --- | --- |
| `1 мс` | `0,9996 мс` | `1,998–1,999 мс` |
| `0,5 мс` | `0,4992 мс` | `1,496–1,498 мс` |
| `0,507 мс` | `0,5068 мс` | `1,011–1,013 мс` |

Это измерения автора источника, а не результаты на исследуемом здесь компьютере. В них `0,507 мс` обеспечило меньшую дельту и небольшой разброс, хотя номинальное разрешение было ниже. Влияние зависит от системы; универсального оптимума `0,507 мс` из этих данных не следует ([1](https://github.com/valleyofdoom/PC-Tuning/blob/main/docs/research.md#7-micro-adjusting-timer-resolution-for-higher-precision)).

Результат зависит от фактического периода, момента постановки ожидания, обработки таймера и возобновления потока. Сравнение значений нужно выполнять под характерной нагрузкой. Хороший результат в простое может не сохраниться в игре.

Для измерений используется **[MeasureSleep](https://github.com/valleyofdoom/TimerResolution)**, для запроса интервала — **[SetTimerResolution](https://github.com/valleyofdoom/TimerResolution)**. Значения `5000` и `5070` соответствуют `0,5` и `0,507 мс`. Пример проверки внешнего запроса; его влияние на отдельный измерительный процесс зависит от выбранного глобального или per-process поведения:

```powershell
# Первое окно: держать запрос активным во время измерения.
.\SetTimerResolution.exe --resolution 5070

# Второе окно, с правами администратора: измерить Sleep(1).
.\MeasureSleep.exe --sleep_n 1 --samples 200
```

Для автоматизации перебора есть **[micro-adjust-benchmark.ps1](https://github.com/valleyofdoom/TimerResolution/blob/main/micro-adjust-benchmark.ps1)**. Скрипт запускает отдельный процесс с запросом, затем MeasureSleep и сохраняет среднюю дельту и STDEV. В режиме per-process такой перебор нельзя автоматически считать проверкой разрешения внутри игры ([1](https://github.com/valleyofdoom/TimerResolution/blob/main/micro-adjust-benchmark.ps1)).

При интерпретации текущего исходника MeasureSleep учитывайте следующее:

- Измерение выполняется через `QueryPerformanceCounter` до и после `Sleep`. Счётчик измеряет прошедшее время; его точность не повышается от `timeBeginPeriod` ([1](https://learn.microsoft.com/en-us/windows/win32/sysinfo/acquiring-high-resolution-time-stamps)).
- Программа устанавливает `REALTIME_PRIORITY_CLASS`. Это отличается от обычного приоритета игры и может уменьшать влияние конкуренции за CPU на результат теста.
- В режиме выборки первая проба удаляется; между последующими измерениями есть `Sleep(100)`. Это не непрерывный игровой цикл.
- В формуле дельты вычитается постоянная `1`, даже если передан другой `--sleep_n`. Для `Sleep(1)` расчёт соответствует `elapsed_ms - 1`; для другого `n` дельту нужно пересчитывать как `elapsed_ms - n` ([1](https://github.com/valleyofdoom/TimerResolution/blob/main/MeasureSleep/MeasureSleep.cpp)).

#### RTSS и гибридное ожидание

**[RTSS](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download)** остаётся альтернативным способом точного ограничения FPS. При выборе режима ожидания различаются три подхода:

| Ожидание | Работа потока | Связь с разрешением таймера |
| --- | --- | --- |
| Пассивное | Поток ждёт таймер, освобождая CPU. | Точность зависит от выбранного таймера и последующего планирования. |
| Активное, busy waiting | Поток проверяет время в цикле до срока. | Активная часть не ждёт системный таймер, но занимает CPU. |
| Гибридное | Основная часть ожидания пассивная, остаток — активный. | Сочетает освобождение CPU с более точным завершением ожидания. |

Разработчик RTSS отдельно подтверждает, что активное ожидание не зависит от разрешения таймера. Пропорция пассивной и активной частей и место ограничения в кадре зависят от конфигурации. Поэтому для точного ограничения FPS восстановление глобального поведения может не требоваться ([1](https://forums.guru3d.com/threads/windows-11-timer-resolution.451486/), [2](https://en.wikipedia.org/wiki/Busy_waiting)).

Приложения также могут использовать высокоточные waitable timers: `CREATE_WAITABLE_TIMER_HIGH_RESOLUTION` поддерживается с Windows 10 1803. Наличие такого API — ещё одна причина не распространять результаты теста `Sleep(1)` на любой игровой ограничитель ([1](https://learn.microsoft.com/en-us/windows/win32/api/synchapi/nf-synchapi-createwaitabletimerexw)).

При этом высокая стабильность фреймтайма и низкая задержка ввода — отдельные критерии. RTSS в некоторых сценариях может давать большую задержку, чем удачно реализованный внутриигровой ограничитель. Пример сравнения есть у Battle(non)sense; результат относится к проверенным играм и настройкам ([1](https://www.youtube.com/watch?t=377&v=T2ENf9cigSk)). Утверждение о задержке нельзя объяснять одним фактом busy waiting: значение имеют место ожидания в кадре и очередь отображения ([1](https://forums.guru3d.com/threads/nvidia%E2%80%99s-new-control-panel-fps-limiter-vs-rivatuner-vs-in-engine.430198/page-5)).

#### Рекомендация

**Я рекомендую отдать предпочтение реализации per-process (неглобальной), где это применимо, так как это снижает накладные расходы, и использовать RTSS для точного ограничения частоты кадров.** Так сохраняется преимущество неглобального поведения, а точность ограничения можно получить без распространения коротких ожиданий на остальные процессы.

Сравнивайте RTSS с микрорегулировкой запрашиваемого разрешения при глобальном поведении, учитывая и стабильность фреймтайма, и задержку. Если дальнейшее повышение разрешения относительно `1 мс` практически не влияет на результат, например благодаря реализации внутриигрового ограничителя, дополнительных действий не требуется.

**Главное, что я хочу донести до вас, — сравнить все доступные варианты, отдав предпочтение поведению для каждого процесса, которое используется по умолчанию в Windows 10 2004+, если вы обнаружите, что дальнейшее повышение разрешения практически не влияет на ситуацию.**

#### Адреса функций и диагностические данные

| Функция или переменная | RVA в `ntoskrnl.exe 10.0.26100.9549` |
| --- | --- |
| `NtSetTimerResolution` | `0x9BDCE0` |
| `NtQueryTimerResolution` | `0xA6C830` |
| `ExpUpdateTimerResolution` | `0x38A5D0` |
| `ExSetTimerResolution` | `0x4A0740` |
| `ExCleanTimerResolutionRequest` | `0x4B2C68` |
| `PsTimerResolutionActive` | `0x303DE0` |
| `NtDelayExecution` | `0x88F440` |
| `KeDelayExecutionThread` | `0x24B140` |
| `KiCommitThreadWait` | `0x24FBD0` |
| `PspSetProcessTimerResolutionPolicy` | `0x9BE2F0` |
| `ExUpdateTimerResolutionPolicy` | `0x9BE30C` |
| `KiGlobalTimerResolutionRequests` | `0xFC6C4C` |

RVA отсчитываются от базы образа; адрес загруженного ядра зависит от размещения. Смещения относятся только к указанному файлу. SHA-256, идентификатор PDB, фрагменты инструкций и исходный снимок `NtQueryTimerResolution` доступны отдельно ([1](/docs/TimerResolution-kernel.txt)).


### Сериализация окончания таймера (SerializeTimerExpiration)

На W11 24h2 ``SerializeTimerExpiration`` работает так:

``SerializeTimerExpiration``=``1`` (При условии что приложение вызывает 0,5 ms):

- Интервал между прерываниями системного таймера на **ядре 0** равен 0,495-0,500 ms, а интервал между прерываниями системного таймера на **остальных ядрах** равен 1,7 ms

``SerializeTimerExpiration``=``2`` (При условии что приложение вызывает 0,5 ms):

- Интервал между прерываниями системного таймера на всех ядрах равен 0,495-0,500 ms

``SerializeTimerExpiration``=``0``:

- Выбирает автоматически исходя из того доступен ли ``MODERN STANDBY`` (В основном это будет равноценно значению ``1``, если он доступен)

В итоге когда вы ставите значение ``2``, то вы лишь добавляете нагрузку на все ядра вместо одного **(ядро 0)** ради минимального улучшения точности системного таймера, так как судя по всему прерывания системного таймера со всех ядер будут обновлять системное время/часы, а не только прерывания с **ядра 0**, то есть асинхронно.

```reg
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\kernel]
"SerializeTimerExpiration"=dword:00000000
```

### О Tickless kernel (Bcd store параметры) 

- ``UsePlatformTick`` - Microsoft: *Заставляет часы опираться на платформный таймер, синтетические таймеры не допускаются. Опция доступна начиная с Windows 8 и Windows Server 2012* ([1](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/bcdedit--set)).

  - Отключает тик-систему TSC и использует вместо него тик источника платформы (RTC)

    - ``useplatformtick`` заставит использовать RTC, который является устаревшей системой тикрейта. Не являясь динамическим тиком и не имея интеллектуальных оптимизаций вычислений, он фактически снизит производительность вашей системы.

    - Форсирует использование таймера в *0.5 ms* и *1.0 ms* 

- ``disabledynamictick`` - Microsoft: *Включает и выключает функцию динамического тика таймера* ([1](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/bcdedit--set)).

  - Для большей информации прочитайте [это](https://en.wikipedia.org/wiki/Tickless_kernel#cite_note-ars-technica-win8-1) и [это](https://arstechnica.com/information-technology/2012/10/better-on-the-inside-under-the-hood-of-windows-8/2/) 

    - Когда динамический таймер включен: Функция, вызывающая слияние тиков таймера, когда находится в режиме ожидания.

    - Отключения динамического таймера ничего не даст, потому что начиная с Windows 10 таймер почти не уходит в простой ([1](/docs/idle_by_timer_duration.png)).
    - На 11 Windows из-за того, что приложения больше не зависят от одного таймера, отключение становится еще более нецелесообразным.

### GameInputSvc

`GameInputSvc` — хост серверной части системной GameInput. Он управляет экземплярами для отдельных сеансов, загружает реализацию GameInput и создаёт сервер, через который клиенты получают доступ к устройствам и состояниям ввода. В исследованной системной DLL есть обработка клавиатуры и мыши, обнаружение контроллеров, распределение данных между клиентами и поддержка обратной связи.

Исходные результаты анализа, SHA-256, идентификаторы PDB и снимок конфигурации сохранены отдельно ([1](/docs/GameInputSvc-local.txt)).

#### Клиент, хост службы и экземпляр сеанса

В системной реализации разделены три части:

- **Клиент в приложении.** Создаётся через GameInput API, устанавливает соединение с сервером и читает доступные ему состояния устройств.
- **Основной процесс GameInputSvc.** Обслуживает команды SCM, отслеживает сеансы и управляет дочерними экземплярами.
- **Экземпляр в сеансе.** Запускается из того же `GameInputSvc.exe` с аргументом, начинающимся с `Global\GameInputSession`. Он загружает DLL, создаёт сервер и ждёт событие остановки.

Схема разобранного системного пути:

```text
Приложение с клиентом GameInput.dll
    │
    ├─ WNF: активность клиента → триггер запуска GameInputSvc
    │
    └─ ALPC и общие буферы ↔ серверная DLL в экземпляре сеанса
                                ↑
                         GameInputSvc.exe
                                ↑
                    основной хост службы / SCM
```

Поэтому несколько процессов с именем `GameInputSvc.exe` могут соответствовать основному хосту и экземплярам сеансов. По одному имени процесса нельзя определить, какой из них выполняет конкретную работу.

#### Триггер запуска и WNF

В конфигурации службы зарегистрирован триггер изменения системного состояния:

```text
Type:   7 — CUSTOM_SYSTEM_STATE_CHANGE
Action: 1 — запуск службы
GUID:   2d7a2816-0c5e-45fc-9ce7-570e5ecde9c9
Data0:  75 30 BC A3 24 00 96 15
```

Данные триггера совпадают с 64-битным именем состояния `0x15960024A3BC3075`. В публичном PDB системной DLL оно называется `WNF_INPT_GAMEINPUT_CLIENT_ACTIVITY` и находится по RVA `0x52818`.

В `GameInputClient::Initialize` есть вызов `NtUpdateWnfStateData` с адресом этой переменной. Это связывает инициализацию клиента с механизмом активации службы:

```cpp
// Фрагмент ветви обычной Windows-платформы.
NtUpdateWnfStateData(&WNF_INPT_GAMEINPUT_CLIENT_ACTIVITY, /* ... */);

CreateClientSynchronizationObjects();
InitializeIpcClient();
ConnectToGameInputServer(/* ... */);
```

Здесь подтверждены совпадение состояния и вызов из клиента. Это не счётчик нажатий и не отдельный запрос на запуск службы для каждого события мыши ([1](/docs/GameInputSvc-local.txt)).

#### Управление сеансами

`EnsureSessionStarted` ищет сеанс в списке под критической секцией. Если запись уже существует, новый экземпляр не создаётся. Для нового сеанса подготавливаются именованное событие, процесс и поток наблюдения за ним.

В `CreateSession` по RVA `0x3ED4` прослеживается следующий порядок:

```cpp
session.stopEvent = CreateSessionStopEvent(/* ... */);

serviceToken = OpenProcessToken(GetCurrentProcess(), /* ... */);
sessionToken = DuplicateTokenEx(serviceToken, /* TokenPrimary */);
SetTokenInformation(sessionToken, TokenSessionId, &sessionId, sizeof(sessionId));

CreateProcessAsUserW(
    sessionToken,
    sameGameInputSvcExecutable,
    sessionCommandLine,
    /* ... */);

CreateThread(/* наблюдение за завершением экземпляра */);
```

Токен берётся у процесса службы; в дубликате меняется Session ID. При найденной конфигурации это запуск с токеном `LocalSystem` в нужном сеансе, а не получение токена вошедшего пользователя.

`HandleSessionChange` обрабатывает следующие события:

| Событие | Значение | Действие |
| --- | --- | --- |
| `WTS_CONSOLE_CONNECT` | `1` | Обеспечить наличие экземпляра. |
| `WTS_SESSION_LOGON` | `5` | Обеспечить наличие экземпляра. |
| `WTS_SESSION_UNLOCK` | `8` | Обеспечить наличие экземпляра. |
| `WTS_SESSION_LOGOFF` | `6` | Удалить запись и остановить экземпляр сеанса. |

При инициализации служба отдельно вызывает `EnsureSessionStarted` для `WTSGetActiveConsoleSessionId`. Команды остановки службы и завершения работы системы ведут в `StopAllSessions` и сигнализацию события завершения основного потока.

#### Выбор DLL и создание сервера

`GameInputServerManager::LoadGameInput` сначала пытается загрузить `GameInputRedist.dll`. Если пригодный модуль не получен на этом этапе, выполняется попытка загрузки системной `GameInput.dll`.

`GameInputModule::LoadModule` проверяет атрибуты файла, цепочку доверия, версию и наличие экспортов:

```text
GameInputCreate
DllCanUnloadNow
DllGetClassObject
```

После выбора модуля `GameInputServerManager::CreateServer` вызывает его `DllGetClassObject`, получает фабрику и вызывает её метод создания сервера. Это внутренний контракт хоста, отдельный от обычного вызова `GameInputCreate` приложением.

Смысл последовательности:

```cpp
module = TryLoadValidatedGameInputRedist();
if (!module) {
    module = LoadValidatedSystemGameInput();
}

factory = module.DllGetClassObject(serverClassId, serverFactoryIid);
server = factory.CreateServer(/* ... */);
WaitForSessionStopEvent();
```

В разобранном пути ошибка получения фабрики или создания сервера после успешного выбора Redist возвращается вызывающему коду. Дополнительной попытки системной DLL на этом этапе в `LoadGameInput` нет.

У хоста также есть отдельная подготовка файлов при старте. Процедура по RVA `0x2A7C` читает `HKLM\SOFTWARE\Microsoft\GameInput\RedistDir`, строит пути для системных каталогов и вызывает `CopyFileIfNewer` либо очистку файлов. При ошибке ветви подготовки вызывается ветвь очистки. Поэтому наличие `GameInputRedist.dll` на диске само по себе не определяет, какой модуль в итоге выберет запущенный экземпляр. Эти операции в ходе исследования не выполнялись.

#### Устройства и обработка ввода

В системной `GameInput.dll` сервер выполняет несколько видов работы:

- **Обнаружение устройств.** `StartDeviceWatchers` регистрирует PnP-уведомления и перечисляет существующие интерфейсы. `StartWgiControllerWatcher` подключает наблюдение за контроллерами через Windows Gaming Input.
- **Клавиатура и мышь.** Для них есть `RawInputWatcher`, `KeyboardMouseCallback`, `SendKeyboardInput` и `SendMouseInput`.
- **Состояния и маршрутизация.** Сервер хранит клиентов, устройства и связанные с ними буферы, учитывает активного клиента и политику фокуса. Есть отдельные пути для раскладки клавиатуры и системных кнопок.
- **Обратная связь.** В DLL присутствуют `HidForceFeedbackBroker`, `HidForceFeedbackScheduler`, обработчики эффектов и управление состоянием моторов. Наличие этих компонентов не означает, что эффекты постоянно вычисляются без запроса клиента.

У `RawInputWatcher::OnMessageWindowCreate` проверена непосредственно регистрация устройств. Константы по RVA `0x568F0` задают пары usage page / usage `(1, 6)` и `(1, 2)` — клавиатуру и мышь. Для окна вызывается `RegisterRawInputDevices` с двумя записями:

```cpp
flags = 0x2100;                 // INPUTSINK | DEVNOTIFY
if (alternateWatcherMode) {
    flags |= 0x30;              // NOLEGACY
}

RegisterRawInputDevices(devices, 2, sizeof(RAWINPUTDEVICE));
```

Маски подтверждены локальным `WinUser.h` из SDK `10.0.26100.0`. Регистрация относится к принимающему окну; из неё не следует изменение частоты опроса USB-устройства.

В `SendMouseInput` сервер обходит подходящие клиентские буферы. Для относительного движения он накапливает X/Y, обновляет биты кнопок и колесо, затем вызывает `GameInputServerDevice::AddMouseInputToBuffer`. Это конкретный путь подготовки состояния мыши для GameInput-клиентов, а не вывод только из имени функции.

Таким образом, отсутствие геймпада ещё не исключает использование серверной части: в исследованной реализации есть самостоятельные пути клавиатуры и мыши.

#### ALPC и общие буферы

Системная DLL содержит `SipcClient`, `SipcServer`, `SipcEndpoint` и `AlpcPort`. В проверенных путях используются ALPC-порты, секции памяти, отображения секций и ожидания завершения операций.

`AlpcPort::CreateServerPort` вызывает `NtAlpcCreatePort`. При подключении клиента `GameInputServer::OnSipcServerConnection` формирует его запись, принимает соединение и создаёт связанные с доступными устройствами буферы. Для передачи секций есть отдельные операции `ShareSection` и `ShareBuffer`.

Основная операция `GameInputClient::GetCurrentReading` выбирает состояние из `SharedBuffer::GetCurrentReading`. В этой части кода обходятся локально доступные записи, проверяются их актуальность и соответствие запрошенному виду ввода. Поэтому чтение состояния нельзя моделировать как обязательный синхронный обмен с процессом службы на каждый вызов API. Установка соединения, получение новых данных и чтение уже доступного состояния — разные пути.

#### Ожидания и восстановление экземпляров

В хосте найдены блокирующие ожидания:

| Путь | Ожидание или условие |
| --- | --- |
| Основной поток службы | `WaitForSingleObject(stopEvent, INFINITE)`. |
| Главный поток экземпляра сеанса | `WaitForSingleObject` на именованном событии остановки с `INFINITE`. |
| Поток наблюдения | Сначала ждёт завершения дочернего процесса, затем проверяет событие остановки. |
| Серверный рабочий поток системной DLL | Обрабатывает IPC/callback и очередь работ, затем переходит в alertable-ожидание через `NtWaitForSingleObject`. |

Рабочий поток сервера содержит `Sleep(500)` в ограниченной ветви повторного создания IPC-сервера после ошибки `0xC0000035`. Это повторная попытка инициализации, а не постоянный период опроса устройств. В клиентской и серверной инициализации также есть ожидания готовности до `2000` и `5000 мс`; эти числа не задают задержку каждого события ввода.

Внутренний watchdog восстанавливает неожиданно завершившийся экземпляр активного консольного сеанса. В его коде счётчик сбрасывается, если с предыдущего восстановления прошло больше `5000 мс`; новая попытка допускается при счётчике меньше `6`. При достижении ограничения есть событие `GameInputService watchdog runaway`.

Отдельно SCM настроен на пять перезапусков самой службы с задержкой `1000 мс` и периодом сброса счётчика `60 с`. Это другой уровень восстановления: его нельзя смешивать с внутренним watchdog дочернего экземпляра ([1](/docs/GameInputSvc-local.txt)).

#### Отличие найденной GameInputRedist 3.1

В `GameInputRedist.dll` экспорт `GameInputCreate` ведёт в `GameInputInitialize`. Процедура по RVA `0x2B6E0` создаёт frontend и backend внутри загружающего процесса; в исходных строках видны `gameinput3`, `frontend.cpp`, `backend.cpp` и отдельный scheduler.

Это отличается от рассмотренного клиент-серверного пути системной DLL `0.2309`. Переносить её внутреннюю схему ALPC и серверных буферов на любую версию Redist без проверки нельзя.

Для найденной пары файлов дополнительно выявлено несовпадение контракта фабрики:

| Участник | Проверенное поведение |
| --- | --- |
| Хост `GameInputSvc.exe` | В `CreateServer` запрашивает фабрику с IID `ff03efb3-9964-4a77-bbf0-2a387f32c83c`. |
| `DllGetClassObject` Redist 3.1 | Для соответствующего CLSID создаёт frontend через `GameInputInitialize`, затем передаёт запрошенный IID в его `QueryInterface`. |
| Карта интерфейсов frontend по RVA `0x2C628` | Распознаёт несколько клиентских интерфейсов и `IUnknown`; указанный IID фабрики в ней отсутствует, ветвь возвращает `0x80004002` (`E_NOINTERFACE`). |

Здесь проверен конкретный путь запроса интерфейса по декомпиляции и инструкциям. Если этот модуль выбран и вызов достигает данной ветви, требуемая хостом фабрика не будет получена. Это не результат запуска всей службы: до этого действуют подготовка файлов, проверки загрузки и выбор реализации.

Локальный снимок показывает остановленную службу с PID `0`. Отказ запроса интерфейса в работающем экземпляре не воспроизводился. Совместное наличие этих версий ещё не устанавливает, какая реализация фактически будет использована при запуске.

#### `BackgroundInput` в локальном реестре

На исследуемой системе найдено:

```text
HKLM\SOFTWARE\Microsoft\GameInput
    BackgroundInput    REG_MULTI_SZ    steam.exe
```

Разобранный обработчик политики в Redist 3.1 использует другую базовую ветку — `HKLM\SOFTWARE\Microsoft\GameInputRedist`. Процедура по RVA `0x13948` сначала проверяет параметр приложения, затем общий список:

```text
HKLM\SOFTWARE\Microsoft\GameInputRedist\<имя EXE>
    BackgroundInput    REG_DWORD

HKLM\SOFTWARE\Microsoft\GameInputRedist
    BackgroundInput    REG_MULTI_SZ
```

В первом случае ненулевой DWORD включает значение политики, во втором имя EXE ищется в списке без учёта регистра. Вызывающий код по RVA `0x13608` при соответствующей настройке добавляет бит `0x40` к параметрам frontend. Назначение остальных битов этим наблюдением не устанавливается.

На данной системе общий `BackgroundInput` в ветке `GameInputRedist` отсутствует. Найденное `steam.exe` находится в ветке `GameInput`; описанный обработчик 3.1 её не читает. Эти значения не следует считать одной настройкой только из-за совпадения имени. Отдельные встроенные исключения и другие версии реализации требуют собственной проверки.

#### Что следует из исследования

Основная работа GameInputSvc — управление серверной реализацией GameInput и её жизненным циклом в сеансах. В системной DLL сервер обеспечивает обнаружение устройств, получение и распределение состояний ввода, политику фокуса и обратную связь. Клавиатура и мышь входят в этот путь наряду с контроллерами.

Отключение службы запретит её запуск по найденному SCM-триггеру. Для клиентов, которым нужен этот серверный путь, это затрагивает инициализацию и доступность ввода. При этом DLL, загруженные в другие процессы, и их собственные реализации не удаляются и не выгружаются таким изменением.

Из блокирующих ожиданий не следует нулевая стоимость серверной части при активном вводе. Обработка событий, буферов, клиентов и эффектов выполняет работу.

В данном исследовании измерения под игровой нагрузкой не проводились: служба оставалась остановленной. Для оценки производительности нужен отдельный воспроизводимый сценарий с установленным API-путём приложения и сопоставлением потоков/событий в трассе.

#### Адреса функций

| Модуль | Функция или выбранный путь | RVA |
| --- | --- | --- |
| `GameInputSvc.exe 0.2309.26100.9278` | `GameInputServerManager::CreateServer` | `0x179C` |
| | `GameInputServerManager::LoadGameInput` | `0x1968` |
| | `GameInputServerManager::WaitForStopOnEvent` | `0x1CD4` |
| | Подготовка файлов | `0x2A7C` |
| | `EnsureSessionStarted` | `0x3C18` |
| | `HandleSessionChange` | `0x3E20` |
| | Создание экземпляра сеанса | `0x3ED4` |
| | Восстановление экземпляра | `0x4790` |
| | `GameInputModule::LoadModule` | `0x69D8` |
| `GameInput.dll 0.2309.26100.9278` | `GameInputClient::GetCurrentReading` | `0x64E0` |
| | `GameInputClient::Initialize` | `0x7858` |
| | `GameInputServer::Initialize` | `0x3C3AC` |
| | `GameInputServer::SendMouseInput` | `0x40C40` |
| | `GameInputServer::WorkerThreadProc` | `0x4309C` |
| | `RawInputWatcher::OnMessageWindowCreate` | `0x4AA30` |
| `GameInputRedist.dll 3.1.26100.6879` | Обработчик политики приложения | `0x13948` |
| | `DllGetClassObject` | `0x147C0` |
| | `GameInputInitialize` | `0x14C10` |
| | Карта интерфейсов frontend | `0x2C628` |

Имена из PDB и экспортов отделены от описательных названий выбранных процедур. RVA и выводы о совместимости относятся к указанным файлам; исходные фрагменты доступны отдельно ([1](/docs/GameInputSvc-local.txt)).

## Метрики PresentMon и анализ статтеров

**1% low и 0,1% low не подходят как самостоятельный показатель плавности.** Они сводят хвост фреймтайма за весь прогон к двум числам. По ним нельзя определить, где и почему произошёл статтер, увидеть все микрофризы или отличить одиночный рывок от серии просадок. Плавность оценивают по тому, как менялись интервалы вывода во времени, сколько было рывков и как долго они длились. [Релиз PresentMon 2.6.0](https://github.com/GameTechDev/PresentMon/releases/tag/v2.6.0), [описание Console Application](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/README-ConsoleApplication.md), [описание Capture Application](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/README-CaptureApplication.md)

### Какие интервалы измеряет PresentMon

PresentMon сопоставляет события ETW приложения, графического стека и вывода. Один процесс может использовать несколько цепочек буферов (`swap chain`). Для покадрового анализа выбирают цепочку игры по `ProcessID` и `SwapChainAddress`. При доступных метаданных вывода можно уточнить источник и слой по `VidPnSourceId` и `LayerIndex`. [Устройство PresentMon](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/README.md), [поля CSV консольной версии](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/README-ConsoleApplication.md#csv-columns)

| Метрика | Что измеряет |
| --- | --- |
| `MsBetweenSimulationStart`, `Simulation FPS` | Интервал и частоту стартов симуляции, связанных с кадрами приложения. Для этого нужны соответствующие маркеры. |
| `FrameTime` | Длительность кадра по меткам CPU, рассчитанную из `CPU Busy` и `CPU Wait`. |
| `MsBetweenPresents`, `Presented FPS` | Интервал и частоту вызовов `Present()`. |
| `DisplayedTime`, `Displayed FPS` | Время удержания показанного кадра и темп обновления изображений в отслеживаемом потоке вывода. |
| `MsBetweenDisplayChange` | Интервал от предыдущего изменения изображения до текущего. |
| `PresentMode` | Путь, по которому кадр был передан на вывод, например `Composed: Flip` или `Hardware Composed: Independent Flip`. |

`DisplayedTime` и `MsBetweenDisplayChange` привязывают интервал к разным строкам. Если кадр A появился на отметке 100 мс, а кадр B на отметке 130 мс, **30 мс** — это `DisplayedTime` кадра A и `MsBetweenDisplayChange` кадра B. При диагностике длинного удержания A нужно смотреть, что происходило с подготовкой и выводом следующего кадра B. Пустой `DisplayedTime` исключают из расчёта интервалов вывода. Пропущенные кадры учитывают по признаку вывода или отсутствия вывода в конкретном CSV. [Расчёт метрик вывода](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/IntelPresentMon/CommonUtilities/mc/MetricsCalculatorDisplay.cpp), [поля Capture Application](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/README-CaptureApplication.md#metric-and-csv-column-definitions)

### Как вычисляются метрики CPU и GPU

#### CPU Busy, CPU Wait и FrameTime

Для обычного кадра приложения PresentMon использует выход из предыдущего `Present()` как расчётный старт текущего кадра. Когда трасса содержит связанные отметки исходного кадра приложения, код использует их там, где они доступны. [Расчёт CPUStart](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/IntelPresentMon/CommonUtilities/mc/MetricsCalculator.cpp#L332), [расчёт CPU/GPU-метрик](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/IntelPresentMon/CommonUtilities/mc/MetricsCalculatorCpuGpu.cpp)

| Метрика | Расчёт для обычного кадра |
| --- | --- |
| `CPU Busy` / `MsCPUBusy` | Вход в текущий `Present()` минус выход из предыдущего. |
| `CPU Wait` / `MsCPUWait` | Выход из текущего `Present()` минус вход в него. |
| `FrameTime` | `CPU Busy + CPU Wait`. В этой схеме получается интервал между выходами из двух вызовов `Present()`. |
| `MsBetweenPresents` | Интервал между входами в два вызова `Present()`. |
| `MsInPresentAPI` | Длительность отслеживаемого вызова `Present()`. |

Например, предыдущий `Present()` начался на 0 мс и закончился на 2 мс. Текущий начался на 10 мс и закончился на 14 мс. Тогда `CPU Busy = 8 мс`, `CPU Wait = 4 мс`, `FrameTime = 12 мс`, а `MsBetweenPresents = 10 мс`. Значения расходятся, когда меняется длительность самого вызова.

`CPU Busy` — интервал реального времени между двумя метками. В него попадают работа игрового потока и возможные ожидания между вызовами `Present()`, например ожидание I/O, блокировки, лимитера или планировщика. Чтобы отличить выполнение от ожидания, сопоставляют кадр с состояниями потока в `CPU Usage (Precise)` в WPA. Для приложений с `PresentRuntime = Other`, например части игр на Vulkan или OpenGL, разработчики отдельно описывают ограничения точности части CPU-метрик. [Анализ CPU в WPA](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/cpu-analysis), [ограничения PresentMon для OpenGL и Vulkan](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/README.md#analyzing-opengl-and-vulkan-applications)

#### GPU Busy, GPU Time, GPU Wait и GPU Latency

| Метрика | Расчёт или смысл |
| --- | --- |
| `GPU Busy` / `MsGPUBusy` | Активное время GPU, отнесённое к этому кадру. |
| `GPU Wait` / `MsGPUWait` | Интервал от начала GPU-работы до готовности кадра за вычетом `GPU Busy`. Отрицательный результат ограничивается нулём. |
| `GPU Time` / `MsGPUTime` | `GPU Busy + GPU Wait`. |
| `GPU Latency` / `MsGPULatency` | От расчётного `CPUStart` до начала GPU-работы над кадром. |

Если начало GPU-работы отмечено на 5 мс, готовность кадра на 13 мс, а активная работа заняла 6 мс, получатся `GPU Time = 8 мс` и `GPU Wait = 2 мс`. В `GPU Latency` может входить время подготовки работы на CPU. По одному значению нельзя выделить ожидание в очереди GPU. Работа CPU и GPU может перекрываться, поэтому сложение `CPU Busy` и `GPU Busy` не даёт задержку кадра. [Расчёт GPU-метрик](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/IntelPresentMon/CommonUtilities/mc/MetricsCalculatorCpuGpu.cpp)

### Что показывают 1% low и 0,1% low

В отчёте важно указывать **исходную колонку, формулу и размер выборки**. `P99 DisplayedTime` и `P99 MsBetweenPresents` отвечают на разные вопросы, даже если они выражены в одинаковых единицах. Название `1% low` без формулы также допускает несколько трактовок. [Определения метрик CapFrameX](https://www.capframex.com/blog/post/Explanation%20of%20different%20performance%20metrics), [изменения расчёта перцентилей PresentMon](https://github.com/GameTechDev/PresentMon/releases)

| Метод | Что получается |
| --- | --- |
| `P99` / `P99.9` длительностей | Граница медленного хвоста по количеству кадров. Для метода ближайшего ранга сортируем длительности по возрастанию и берём элемент с номером `ceil(p × N)`, где `p = 0,99` или `0,999`, а нумерация начинается с 1. |
| FPS-эквивалент перцентиля | `1000 / P99` или `1000 / P99.9`, если длительность в миллисекундах. |
| Среднее по медленному хвосту | Один из вариантов — взять среднее время худших кадров и перевести в FPS формулой `1000 / среднее время`. Встречается и усреднение FPS отдельных кадров. Результаты этих формул различаются. |
| Перцентиль с весом по времени | Каждый интервал учитывается пропорционально его длительности. Доля относится ко времени прогона, а не к количеству кадров. |

#### Проверка на синтетических данных

Во всех прогонах по 10 000 интервалов вывода. В A и B по 9 940 интервалов длительностью 8 мс и по 60 интервалов длительностью 24 мс. В A длинные интервалы идут по одному через каждые 160 кадров, в B — одной серией. В C один интервал длится 500 мс, остальные — по 8 мс. Средний темп вывода рассчитан как `1000 × N / сумма интервалов в мс`. Для перцентилей использован метод ближайшего ранга. Соседние интервалы больше 16,67 мс объединены в эпизоды. Порог выбран для примера.

| Показатель | A — интервалы разбросаны | B — одна серия | C — одна пауза |
| --- | ---: | ---: | ---: |
| Средний темп вывода, FPS | 123,52 | 123,52 | 124,24 |
| `P99`, мс | 8 | 8 | 8 |
| `P99.9`, мс | 24 | 24 | 8 |
| `1000 / среднее время худших 100 кадров`, FPS | 56,82 | 56,82 | 77,40 |
| `1000 / среднее время худших 10 кадров`, FPS | 41,67 | 41,67 | 17,48 |
| Максимальный интервал, мс | 24 | 24 | 500 |
| Эпизоды выше порога | 60 | 1 | 1 |
| Длительность худшего эпизода, мс | 24 | 1 440 | 500 |
| Доля времени в интервалах выше порога | 1,78% | 1,78% | 0,62% |

**A и B дают одинаковые перцентили и одинаковую долю времени в длинных интервалах.** Во втором прогоне изображение обновляется примерно с темпом 42 FPS в течение непрерывных 1,44 с. Разницу показывает порядок интервалов и длительность эпизода.

**У C `P99.9` ниже, хотя в нём есть пауза на полсекунды.** Длинный интервал лежит за границей перцентиля. В среднем худших 10 кадров эта пауза выражена заметнее, чем в среднем худших 100. За 30 секунд при 120 FPS набирается около 3 600 кадров, поэтому хвост `0,1%` на коротком прогоне опирается всего на несколько наблюдений.

#### Ограничения 1% low и 0,1% low

**По этим числам нельзя объяснить причину статтера или фриза.** Одни и те же 30 мс на выводе могут появиться, если игровой поток задержался между кадрами, GPU дольше выполнял работу или готовый кадр задержался на пути к экрану. При одинаковом наборе интервалов значения low совпадут при любой из этих причин. Чтобы установить, где возникла пауза, находят её на графике и сопоставляют с `MsBetweenPresents`, `CPU Busy`, `CPU Wait`, `GPU Busy`, `MsUntilDisplayed` и режимом вывода. Причину ожидания конкретного потока или очереди уточняют по ETW-трассе. [Метрики и поля CSV PresentMon](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/README-ConsoleApplication.md#csv-columns), [анализ CPU в WPA](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/cpu-analysis)

**Регулярные микрофризы могут совсем исчезнуть из сводки.** Допустим, при темпе около 240 FPS в синтетическом прогоне есть 50 000 интервалов вывода. Из них 40 удвоились с 4,17 до 8,33 мс и встречаются примерно раз в пять секунд. Это каждый раз даёт паузу на один ожидаемый интервал обновления, но длинных интервалов всего **0,08%**. И `P99`, и `P99.9` методом ближайшего ранга останутся **4,17 мс**. Если в той же записи есть ещё 600 интервалов по 12 мс из тяжёлой сцены, прежние микрофризы могут исчезнуть и из **среднего худших 1% и 0,1%**. Обе выборки целиком займут интервалы по 12 мс, и показатель будет одинаковым с этими 40 рывками и без них. [Определения перцентиля и среднего медленного хвоста](https://www.capframex.com/blog/post/Explanation%20of%20different%20performance%20metrics)

**Сводка за прогон теряет место, длительность и характер проблемы.** По low нельзя узнать, развалилась ли плавность на одном повороте камеры, повторялся ли рывок каждые несколько секунд или целая сцена шла с низким темпом. Ровные интервалы `Present()` также могут сочетаться с рывками на выводе. А при ровном `DisplayedTime` движение всё ещё может выглядеть неровно, если игровой мир между кадрами продвигается неравномерно. В последнем случае полезны интервалы симуляции и `Animation Error`, если в трассе есть подходящие данные. [Метрики симуляции, вывода и анимации](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/README-CaptureApplication.md#metric-and-csv-column-definitions), [расчёт Animation Error](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/IntelPresentMon/CommonUtilities/mc/MetricsCalculatorAnimation.cpp)

| Что нужно оценить | Что смотреть |
| --- | --- |
| **Когда дёрнулось изображение** | График `DisplayedTime` в исходном порядке. Сопоставить пик с моментом на маршруте. |
| **Как часто проскакивают микрофризы** | Эпизоды в минуту. Для стабильного лимита можно считать интервалы выше заранее выбранного порога относительно целевого фреймтайма. Порог подбирают под сценарий и фиксируют для всех повторов. |
| **Насколько сильны рывки** | Максимальный интервал вывода, длительность худшего эпизода и доля времени в длинных интервалах. |
| **Почему возникла задержка** | `MsBetweenPresents`, метрики CPU/GPU, `MsUntilDisplayed` и `PresentMode` в окне вокруг пика. |
| **Почему движение неровное при ровной выдаче кадров** | `Simulation FPS`, интервалы симуляции и `Animation Error` при доступных данных. |

Для сравнения одинаковых прогонов low можно оставить рядом с графиком и метриками эпизодов. Если стоит вопрос «стало ли плавнее», сначала смотрят, **стало ли меньше рывков, сократились ли паузы и исчезли ли повторяемые проблемы на том же участке**.

### Разбор пика на трассе

Ищут длинный интервал на графике `DisplayedTime` и сопоставляют его с кадром, который должен был показаться следующим. Просмотр нескольких кадров до и после пика помогает увидеть, где отклонение возникло первым.

| Наблюдение | Что проверять |
| --- | --- |
| Растут `MsBetweenPresents` и `DisplayedTime`, `GPU Busy` близок к обычным значениям. | Ожидания и работу CPU, подготовку следующего кадра, длительность `Present()`. |
| Растёт `GPU Busy` около пика. | Изменение стоимости кадра для GPU. Сопоставить с разрешением рендера, сценой и GPU-трассой. |
| Растёт в основном `GPU Wait`. | Промежутки в работе GPU, подачу команд и зависимости между очередями. Причину уточняют по трассе. |
| Темп `Present()` ровный, на выводе есть провал. | Готовность следующего кадра, кадровую очередь, пропуски вывода, синхронизацию и смену `PresentMode`. |
| `DisplayedTime` ровный, движение на экране неровное. | Темп симуляции и `Animation Error`, если выбранная трасса позволяет их интерпретировать. |

В 2.6.0 `Animation Error` рассчитывается для показанных кадров приложения как разница между интервалом исходных отметок и интервалом вывода. Например, если по отметкам симуляции между кадрами прошло 16 мс, а по отметкам вывода 24 мс, получится `−8 мс`. Источником могут быть маркеры приложения, PCL-маркеры или расчётный `CPUStart`. Совпадение пика с событием служит основанием для проверки гипотезы. Например, для D3D12 в 2.6.0 появились данные ETW о компиляции PSO, которые можно сопоставить с пиком. [Расчёт Animation Error](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/IntelPresentMon/CommonUtilities/mc/MetricsCalculatorAnimation.cpp), [изменения 2.6.0](https://github.com/GameTechDev/PresentMon/releases/tag/v2.6.0)

### Frame Generation и задержка

При Frame Generation отдельно оценивают темп симуляции, темп кадров приложения и темп изменений изображения на выходе. Например, при 60 обновлениях симуляции в секунду и 240 изменениях изображения `DisplayedTime` характеризует интервал итогового вывода около 4,17 мс. Измерение базового темпа игры требует кадров приложения или маркеров симуляции. `FrameType` помогает различить исходные и сгенерированные кадры, когда в трассе есть нужная инструментализация. Статистику итоговой плавности считают по всему отслеживаемому выходному потоку, статистику базовых кадров — по соответствующему потоку приложения. [Отслеживание FrameType и маркеров приложения](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/README-ConsoleApplication.md), [описание FPS в Capture Application](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/README-CaptureApplication.md)

| Метрика | Откуда и докуда идёт отсчёт |
| --- | --- |
| `MsUntilDisplayed` | Вход в `Present()` → отметка вывода. |
| `DisplayLatency` | Расчётный `CPUStart` → отметка вывода в реализации 2.6.0. |
| `InstrumentedLatency` | Инструментированная отметка начала кадра → отметка вывода. |
| `MsPCLatency` | Сглаженная оценка интервала «ввод → старт симуляции» плюс интервал «старт симуляции → вывод», при наличии нужных маркеров. |

Рост `Displayed FPS` сам по себе не показывает изменение задержки управления. Программные метрики PresentMon заканчиваются на соответствующей временной отметке трассы. Полную физическую задержку от действия на устройстве до изменения яркости пикселя измеряют аппаратно, с фиксацией начала ввода и оптическим датчиком. [Расчёт метрик вывода](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/IntelPresentMon/CommonUtilities/mc/MetricsCalculatorDisplay.cpp), [расчёт PC Latency](https://github.com/GameTechDev/PresentMon/blob/v2.6.0/IntelPresentMon/CommonUtilities/mc/MetricsCalculatorInstrumented.cpp), [границы PC Latency по NVIDIA](https://developer.nvidia.com/blog/understanding-and-measuring-pc-latency/)
