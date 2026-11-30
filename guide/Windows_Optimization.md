# Руководство по настройке Windows

## Обход OOBE

- Windows Server может потребовать ввести пароль, который при желании можно убрать потом.

Если вы настраиваете Windows 11, нажмите Shift+F10, чтобы открыть **cmd**, затем введите ``regedit``, чтобы открыть редактор реестра и добавить приведённый ниже ключ реестра. Он позволит продолжить установку без подключения к интернету, разблокировав пункт «Продолжить с ограниченной настройкой». Таким образом убирается требование входа с учётной записью Microsoft, чего я в целом крайне не рекомендую делать по соображениям конфиденциальности. После применения записи реестра введите в CMD команду ``shutdown /r /t 0`` для перезагрузки.

```reg
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\OOBE]
"BypassNRO"=dword:00000001
```

>[!NOTE]
> Старый способ с `oobe\bypassNRO` все еще работает.

## После установки

Настройте под себя меню пуск, ярлыки, панель задач. Настройками персонализации можно будет воспользоваться попозже.

- Установите обновления в Центре обновлений с драйверами (рекомендуется для ноутбуков) или займитесь этим после отключения установки драйверов.

Перенесите папку ``files`` из репозитория в корень диска системы (должно получится вот так: ``C:\files``)

## Настройка файловой системы

Откройте ``cmd`` от имени администратора и введите команды ниже.

- Отключение создания имён файлов в формате 8.3 символа на томах, отформатированных в FAT и NTFS, что повышает производительность и безопасность ([1](https://web.archive.org/web/20200217151754/https://ttcshelbyville.wordpress.com/2018/12/02/should-you-disable-8dot3-for-performance-and-security)).
  
    ```bat
    fsutil 8dot3name set 1
    ```

- Отключение обновления временной метки Last Access Time при обращении к каталогам на томе NTFS. Это повышает скорость доступа к файлам и папкам ([1](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/fsutil-behavior#remarks)). Учтите, что отключение функции Last Access Time может повлиять на работу программ резервного копирования и удалённого хранения (см. официальные примечания).
  
    ```bat
    fsutil behavior set disablelastaccess 1
    ```

## Контроль учётных записей (UAC)

Установите параметр User Account Control (UAC) на «Всегда уведомлять» (наивысший уровень), введя в окно ``Win+R`` команду ``useraccountcontrolsettings``.
Это снижает риск того, что вредоносная программа обойдёт UAC, что возможно при настройке по умолчанию ([1](https://devblogs.microsoft.com/oldnewthing/20160816-00/?p=94105), [2](https://github.com/hfiref0x/UACME#system-requirements)).

## Неограниченная политика выполнения PowerShell

> [!WARNING]
> Установка политики выполнения PowerShell в режим Unrestricted может негативно сказаться на безопасности и сделать систему уязвимой. Пользователям следует оценить риски, связанные с изменением данного параметра. В качестве альтернативы можно использовать параметр -ExecutionPolicy Bypass при запуске экземпляра PowerShell, вместо изменения политики глобально.

Это необходимо для выполнения скриптов из данного репозитория. Откройте PowerShell от имени администратора и введите команду:

```powershell
Set-ExecutionPolicy Unrestricted
```

## Process Mitigations (Windows 10 1709+)

> [!WARNING]
> Отключение механизмов защиты процессов может негативно сказаться на безопасности и сделать систему уязвимой. Пользователям следует внимательно оценить риски, связанные с изменением данного параметра.

В операционной системе по умолчанию включен ряд механизмов защиты ([1](https://learn.microsoft.com/en-us/powershell/module/processmitigations/set-processmitigation?view=windowsserver2019-ps#-disable)), которые могут снижать производительность. При желании их можно отключить на странице «Exploit Protection» в Windows Defender. Очевидно, что отключение этих механизмов уменьшает уровень безопасности. Этот шаг рекомендуется выполнить именно сейчас, так как в случае отключения Windows Defender на следующих этапах доступ к интерфейсу будет невозможен. Однако переключение параметров остаётся возможным через команды [Get-ProcessMitigation](https://learn.microsoft.com/en-us/powershell/module/processmitigations/get-processmitigation?view=windowsserver2022-ps) и [Set-ProcessMitigation](https://learn.microsoft.com/en-us/powershell/module/processmitigations/set-processmitigation?view=windowsserver2019-ps) в PowerShell.

Следует учитывать, что некоторые программы требуют включённых механизмов защиты, и при их отключении могут перестать работать, поэтому действуйте с осторожностью.

## Импортирования Настроек в регистр

>[!WARNING]
> Я не утверждаю, что данная настройка реестра является оптимальной или полностью лишена недостатков. При необходимости вы можете внести изменения самостоятельно через файл конфигурации. **Следует учитывать, что скрипт не выполняет возврат параметров при изменении значения с ``true`` на ``false``.**

- Откройте файл конфигурации
  
```bat
C:\files\registry-options.json
```

- Установите необходимые флаги.

### Таблица настроек реестра

| Опция | Описание |
|-------|------------|
| ``disable windows update`` | Отключение Windows Update входит в рекомендации Microsoft по настройке устройств для производительности в реальном времени ([1](https://learn.microsoft.com/en-us/windows/iot/iot-enterprise/soft-real-time/soft-real-time-device)). Вместо полного отключения Windows Update можно отключить автоматические обновления, что дает тот же эффект с точки зрения снижения нагрузки на процессор, но при этом позволяет обновлять Windows, установив значение ``disable windows update`` в ``false`` и ``disable automatic windows updates`` в ``true``. Известно, что процессы обновления Windows потребляют много ресурсов процессора и памяти. Отключение Windows Update нарушает работу Microsoft Store, однако вы можете загружать и устанавливать пакеты Appx напрямую ([инструкции](https://superuser.com/questions/1721755/is-there-a-way-to-install-microsoft-store-exclusive-apps-without-store)).<br><br>Этот вариант не влияет на обновления, которые можно контролировать с помощью групповых политик ([инструкции](https://www.tenforums.com/tutorials/159624-how-specify-target-feature-update-version-windows-10-a.html)). Однако вы ограничены в предотвращении обновлений до тех пор, пока указанная версия не достигнет окончания срока службы. |
|``disable automatic windows updates``| Значение ``true`` может негативно повлиять на безопасность и подвергнуть систему уязвимостям. Пользователям следует оценить риски безопасности, связанные с изменением указанного параметра. Этот параметр переопределяется, если ``disable windows update`` установлено в ``true``. Обновления могут происходить в неудобное время, что приводит к чрезмерному использованию CPU и памяти в случайные моменты, а также в некоторых случаях мешает завершению работы системы. Периодически проверяйте наличие обновлений вручную на странице настроек. Этот параметр не влияет на функциональные обновления и апгрейды, см. ``disable feature updates``|
|``disable feature updates``| Значение ``true`` может негативно повлиять на безопасность и подвергнуть систему уязвимостям. Пользователям следует оценить риски безопасности, связанные с изменением указанного параметра. Windows будет принудительно оставаться на текущей установленной версии до окончания срока её поддержки, блокируя автоматические обновления ([1](https://www.tenforums.com/tutorials/159624-how-specify-target-feature-update-version-windows-10-a.html)). После достижения версией конца срока поддержки эта политика не оказывает эффекта. Поскольку после этого обновления больше не ожидаются, вы можете рассмотреть отключение Windows Update, установив ``disable windows update`` в ``true`` и повторно запустив скрипт.|
| ``disable driver installation via windows update`` | Предотвращает установку устаревших, уязвимых и потенциально плохо работающих драйверов через Windows Update. Рекомендуется вручную устанавливать только минимальные версии драйверов, которые требуются вашей системе (так как полная программа установки часто устанавливает другие программы, которые постоянно работают в фоновом режиме), а также последние версии непосредственно с сайта производителя, как описано в разделе [Установка драйверов](#установка-драйверов). Эта опция отменяется, если для параметра ``disable windows update`` установлено значение ``true``. |
| ``disable automatic store app updates`` | Предотвращает автоматическую загрузку и установку обновлений приложений магазина по сравнению с полным отключением обновлений приложений, что нежелательно с точки зрения снижения нагрузки на процессор. Вместо этого время от времени проверяйте наличие обновлений приложений вручную. |
| ``disable windows defender`` | Эта опция полностью отключает Защитник Windows. Вместо этого часто запускайте сканирование системы, используйте защищенный браузер с [uBlock Origin](https://ublockorigin.com), держите UAC включенным и отдавайте предпочтение бесплатному, открытому исходному коду и надежному программному обеспечению. Держитесь подальше от проприетарного программного обеспечения, где это возможно, и проверяйте файлы и исполняемые файлы с помощью [VirusTotal](https://www.virustotal.com/gui/home/upload) перед их открытием. |
| ``disable gamebarpresencewriter`` | Процесс постоянно работает в фоновом режиме и, по моим данным, не требуется для работы игрового режима или игровой панели. |
| ``disable background apps`` | Запрещает приложениям работать в фоновом режиме. Фоновые приложения отключаются с помощью политик с этой опцией, поскольку в интерфейсе Windows 11 эта опция недоступна. |
| ``disable transparency effects`` | Отключение эффектов прозрачности ([1](/docs/transparency-effects-benchmark.png)). |
| ``disable notifications network usage`` | Отключает телеметрию ([1](https://learn.microsoft.com/en-gb/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services#10-live-tiles)). |
| ``disable windows marking file attachments with information about their zone of origin`` | Предотвращает [это](https://www.tenforums.com/tutorials/85418-how-disable-downloaded-files-being-blocked-windows.html) навязчивые предупреждения безопасности, поскольку загруженные файлы постоянно требуют разблокировки, однако это может негативно сказаться на безопасности, поскольку пользователь не будет уведомлен о заблокированных файлах с помощью предупреждения безопасности ([1](https://www.tenforums.com/tutorials/85418-how-disable-downloaded-files-being-blocked-windows.html)). |
| ``disable malicious software removal tool updates`` | Предотвращение предложения Windows средства удаления вредоносных программ через Windows Update. |
| ``disable sticky keys`` | Отключает отображение сообщения "Хотите включить залипание клавиши?" при нажатии горячей клавиши определенное количество раз. Это очень навязчиво в приложениях, использующих клавишу ``Shift`` для управления, например в играх. |
| ``disable pointer acceleration`` | Обеспечивает отклик мыши один к одному в играх, которые не подписываются на необработанные события ввода, и на Рабочем столе. |
| ``disable fast startup`` | Вмешивается в процесс выключения в том смысле, что система не переходит в S5, что может привести к неожиданным проблемам ([объяснение](https://www.youtube.com/watch?v=OBGxt8zhbRk)). Соответствующую информацию см. в разделе [Быстрый запуск, переход в ждущий режим и гибернация](#быстрый-запуск-переход-в-режим-ожидания-и-спящий-режим). Можно завершить работу без отключения быстрого запуска, удерживая ``Shift`` при нажатии ``Выключить`` в меню Пуск. Однако недостатком этого способа является то, что вы можете забыть удерживать клавишу ``Shift``. |
| ``disable customer experience improvement program`` | Рекомендовано [privacyguides.org](https://www.privacyguides.org/en/os/windows/group-policies). |
| ``disable windows error reporting`` | Рекомендовано [privacyguides.org](https://www.privacyguides.org/en/os/windows/group-policies). |
| ``disable clipboard history`` | Рекомендовано [privacyguides.org](https://www.privacyguides.org/en/os/windows/group-policies). |
| ``disable activity feed`` | Рекомендовано [privacyguides.org](https://www.privacyguides.org/en/os/windows/group-policies). |
| ``disable advertising id`` | Рекомендовано [privacyguides.org](https://www.privacyguides.org/en/os/windows/group-policies). |
| ``disable autoplay`` | Рекомендовано [privacyguides.org](https://www.privacyguides.org/en/os/windows/group-policies). |
| ``disable cloud content`` | Рекомендовано [privacyguides.org](https://www.privacyguides.org/en/os/windows/group-policies). |
| ``disable account-based explorer features`` | Рекомендовано [privacyguides.org](https://www.privacyguides.org/en/os/windows/group-policies). |
| ``disable mdm enrollment`` | Рекомендовано [privacyguides.org](https://www.privacyguides.org/en/os/windows/group-policies). |
| ``disable microsoft store push to install feature`` | Рекомендовано [privacyguides.org](https://www.privacyguides.org/en/os/windows/group-policies). |
| ``mitigate web-based search info`` | Рекомендовано [privacyguides.org](https://www.privacyguides.org/en/os/windows/group-policies). |
| ``disable sending inking and typing data to microsoft`` | Рекомендовано [privacyguides.org](https://www.privacyguides.org/en/os/windows/group-policies). |
| ``disable automatic maintenance`` | N/A. |
| ``disable program compatibility assistant`` | Предотвращает анонимное применение изменений Windows после запуска средств устранения неполадок. |
| ``disable remote assistance`` | N/A. |
| ``disable sign-in and lock last interactive user after a restart`` | N/A ([1](https://www.stigviewer.com/stig/windows_server_2012_2012_r2_member_server/2014-06-30/finding/V-43245)). |
| ``show file extensions`` | N/A ([1](https://www.youtube.com/watch?v=nYdS3FIu3rI)). |
| ``disable widgets`` | N/A ([1](https://www.youtube.com/watch?v=m9d-fXl3Z8k)). |
| ``disable telemetry`` | N/A. |
| ``disable retrieval of online tips and help in the immersive control panel`` | N/A. |
| ``disable typing insights`` | N/A. |
| ``disable suggestions in the search box and in search home`` | N/A. |
| ``disable computer is out of support message`` | Отключает [это](https://support.microsoft.com/en-us/topic/you-received-a-notification-your-windows-7-pc-is-out-of-support-3278599f-9613-5cc1-e0ee-4f81f623adcf) навязчивое сообщение. Не актуально для пользователей с современной версией Windows. |
| ``disable fault tolerant heap`` | Предотвращает автономное применение Windows средств защиты для предотвращения будущих сбоев на основе каждого приложения ([1](https://learn.microsoft.com/en-us/windows/win32/win7appqual/fault-tolerant-heap)), что может привести к проблемам ([1](https://www.mak.com/mak-one/support/help/knowledge/performance-issues-caused-by-the-fault-tolerant-heap-windows)). |

- Откройте PowerShell от администратора (не через Win+R, и ручками тоже не получится запустить) и введите

    ```powershell
    C:\files\apply-registry.ps1
    ```

- Убедитесь, что скрипт выводит в консоль сообщение "successfully applied", если этого не происходит, значит, файлы реестра не были успешно объединены.

- Если команда не сработала, попробуйте отключить Tamper protection (Защита от Эксплоитов) в Windows Defender. Если это не помогло, перезагрузитесь, а затем выполните команду снова.

- Если у вас не получается объединить файлы реестра, попробуйте в безопасном режиме при помощи MinSudo.

## Установка драйверов

Windows уже обслуживает часть устройств штатными драйверами. Необходимость пакета чипсета зависит от его состава и платформы.

### Драйверы чипсета

Драйвера чипсета обычно не требуются, но если они есть, то их функциональность, скорее всего, можно повторить вручную, используя например Affinity или CPU-Sets, при этом преимущество заключается в отсутствии фоновой обработки правил внешнего планировщика и циклов, связанных с постоянным запуском драйверов и принудительным переключением контекста ([1](https://www.intel.com/content/www/us/en/developer/articles/guide/12th-gen-intel-core-processor-gamedev-guide.html), [2](https://learn.microsoft.com/en-us/windows/win32/procthread/cpu-sets)).

- **AMD.** Пакет включает драйверы системных устройств и компоненты управления питанием и нагрузкой. На Ryzen 9 7900X3D и 7950X3D они помогают выбирать между CCD с V-Cache и CCD с более высокой частотой, тогда как на 9800X3D и 7800X3D позволяют более оптимально использовать 3D V-Cache ([1](https://www.amd.com/en/resources/support-articles/release-notes/RN-RYZEN-CHIPSET-6-05-28-016.html), [2](https://hwbusters.com/cpu/amd-ryzen-9-7950x3d-cpu-review-performance-thermals-power-analysis/2/)).
  
- **Intel.** Chipset Device Software устанавливает INF-файлы с описаниями устройств. Если Windows уже распознаёт их, пакет в основном уточнит названия. Драйверы других компонентов поставляются отдельно и могут содержать функциональные исправления ([1](https://www.intel.com/content/www/us/en/support/articles/000005835/software/chipset-software.html)).

  - **Intel Thread Director** встроен в поддерживаемые гибридные Core начиная с 12-го поколения. Он передаёт планировщику ОС подсказки для распределения потоков между P- и E-ядрами ([1](https://www.intel.com/content/www/us/en/support/articles/000097053/processors/intel-core-processors.html)).

### Поиск и установка

- Скачивайте драйверы для своей версии Windows с сайта производителя. Для поиска используйте **HWID**: **Диспетчер устройств → Свойства → Сведения → ИД оборудования** ([1](/docs/device-hwid-example.png)).
- Для установки без сопутствующих приложений используйте **INF-пакет** через диспетчер устройств. Некоторые EXE-пакеты распаковываются через **7-Zip**. Если нужны дополнительные компоненты, используйте штатный установщик с выбором устанавливаемых приложений, когда он доступен.

Настройка драйвера видеокарты описана отдельно ([1](#настройте-графический-драйвер)).

## Настройка политик для Windows Server

- В диспетчере сервера перейдите в раздел ``Управление`` -> ``Свойства диспетчера сервера`` и включите опцию, запрещающую автоматический запуск диспетчера сервера

- Установите тип запуска служб ``Windows Audio`` и ``Windows Audio Endpoint Builder`` на автоматический, набрав ``services.msc`` в ``Win+R``.

- Перейдите в раздел ``Конфигурация компьютера`` -> ``Параметры Windows`` -> ``Параметры безопасности`` -> ``Политики учетных записей`` -> ``Политика паролей``, набрав ``gpedit.msc`` в ``Win+R`` и отключите ``Пароль должен соответствовать требованиям сложности``

- Откройте cmd и введите ``gpupdate /force``, чтобы немедленно применить изменения

- Перейдите в раздел ``Конфигурация компьютера`` -> ``Административные шаблоны`` -> ``Система``, набрав ``gpedit.msc`` в ``Win+R`` и отключите ``Display Shutdown Event Tracker``, чтобы отключить приглашение к выключению.

- Чтобы удалить пароль пользователя, введите свой текущий пароль и оставьте поля для ввода нового/подтверждения пароля пустыми в разделе ``Учетные записи пользователей``, набрав ``control userpasswords`` в ``Win+R``.

## Базовая настройка основных аспектов

- Активируйте Windows используя ключ.

- Настройте раздел ``Time & Language``, который можно вызвать при помощи комбинации ``Win+I``

  - Установите необходимый языковой пакет, если у вас его нет

- Установите браузер.

- Установите проигрыватель, например [VLC](https://www.videolan.org)

## Установка библиотек (Устарело)

> [!IMPORTANT]
> Обычно, программы или игры сами докачивают необходимые библиотеки, поэтому можно не заморачиваться с ручной установкой, но это увеличит время установки программ/игр.

Установите библиотеки, которые необходимы для большинства программ:

- [Visual C++ Redistributable](https://gitlab.com/stdout12/vcredist)

- [.NET 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48) (уже установлено на Windows 10 1909+)

- [WebView](https://developer.microsoft.com/en-us/microsoft-edge/webview2)

- [DirectX](https://www.microsoft.com/en-gb/download/details.aspx?id=8109)

## Первоначальная настройка системы

- По желанию установите максимальный возраст пароля, чтобы он никогда не истекал, чтобы Windows периодически запрашивала смену или ввод пароля ([1](https://www.tenforums.com/tutorials/87386-change-maximum-minimum-password-age-local-accounts-windows-10-a.html))

```bat
net accounts /maxpwage:unlimited
```

- Опциональное отключение [зарезервированного хранилища](https://www.tenforums.com/tutorials/124858-enable-disable-reserved-storage-windows-10-a.html) (Windows 10 1903+)

```bat
DISM /Online /Set-ReservedStorageState /State:Disabled
```

- Настройте имя операционной системы, рекомендуется задать ему какое-нибудь значимое или уникальное название, например ``Windows 11 GAMES`` или ``Windows 11 Default`` для наглядности при двойной загрузке. Ярлык раздела также можно переименовать аналогичным образом для наглядности

```bat
bcdedit /set {current} description OS_NAME
```

```bat
label C: OS_NAME
```

- Настройте параметры, используя ``sysdm.cpl`` в ``Win+R``.

  - ``Защита системы`` - отключение и удаление точек восстановления системы. Было доказано, что она ненадежна ([1](https://askleo.com/why_i_dont_like_system_restore))

- Отключите все ненужные разрешения в разделе ``Приватность``, нажав ``Win+I``.

## Индексирование поиска

Определенные каталоги в файловой системе индексируются для поиска в Windows, что можно увидеть, набрав ``control srchadmin.dll`` в Win+R. Индексирование происходит периодически в фоновом режиме и часто приводит к заметной нагрузке на процессор, что можно увидеть с помощью Process Explorer. Поэтому лучше предотвратить индексирование поиска глобально, отключив службу Windows Search, однако при этом функции поиска могут быть ограничены. Откройте CMD от имени администратора и введите следующую команду.

  ```bat
  reg add "HKLM\SYSTEM\CurrentControlSet\Services\WSearch" /v "Start" /t REG_DWORD /d "4" /f
  ```

- [Исследование о службах и их потреблении](/guide/Explorations.md#фоновое-потребление-служб-и-программ-windows)

## Удаление неиспользуемого ПО

- Откройте [AppxPackagesManager](https://github.com/valleyofdoom/AppxPackagesManager), затем удалите все, что вам не нужно (а это может быть всё). Обычно можно оставить установленные пакеты, если они не работают в фоновом режиме (а это почти все пакеты).

  - Необходимые пакеты для Microsoft Store. Возможно, стоит оставить это, так как при желании вы сможете загружать приложения в будущем. Хотя можно загружать пакеты ``.appx`` напрямую и устанавливать их вручную без магазина, но это может стать утомительным. Дополнительную информацию см. на [здесь](https://superuser.com/questions/1721755/is-there-a-way-to-install-microsoft-store-exclusive-apps-without-store).

    - ``Microsoft.WindowsStore``

  - Необходимые пакеты для Xbox Game Bar. Настоятельно рекомендуется сохранить этот пакет для доступа к ``Запомнить, что это игра`` в Game Bar, чтобы решить проблемы с обнаружением игр (Важно для процессоров с CCD/CCX или разным типов ядер).

    - ``Microsoft.XboxGamingOverlay``

  - Необходимые пакеты для Xbox Game Pass

    - ``Microsoft.XboxIdentityProvider``
    - ``Microsoft.Xbox.TCUI``
    - ``Microsoft.StorePurchaseApp``
    - ``Microsoft.GamingApp``
    - ``Microsoft.WindowsStore``
    - ``Microsoft.GamingServices``
    - ``Microsoft.XboxGamingOverlay``

- Откройте CMD и введите следующую команду, чтобы удалить OneDrive

```bat
for %a in ("SysWOW64" "System32") do (if exist "%windir%\%~a\OneDriveSetup.exe" ("%windir%\%~a\OneDriveSetup.exe" /uninstall)) && reg delete "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Desktop\NameSpace\{018D5C66-4533-4307-9B53-224DE2ED1FE6}" /f > nul 2>&1
```

- Отключите Chromium Microsoft Edge

  - Браузер должен быть отключен, а не удален, чтобы сохранить среду выполнения WebView

  - Откройте Edge, перейдите в настройки и отключите автозапуск.

  - Загрузите [Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns) и перейдите в раздел ``Everything``, затем выполните поиск *"edge"*. Отключите все элементы, которые появятся в отфильтрованных результатах

  - Обновление браузера отменит некоторые изменения, сделанные на предыдущем этапе. Чтобы браузер не обновлялся при случайном открытии, можно выполнить следующую команду. Убедитесь, что в диспетчере задач не запущено ни одного скрытого процесса Microsoft Edge.

    ```bat
    rd /s /q "C:\Program Files (x86)\Microsoft\EdgeUpdate"
    ```

  - Откройте cmd и введите следующую команду, чтобы удалить все связанные с ним ярлыки.

    ```bat
    for /f "delims=" %a in ('where /r C:\ *edge.lnk*') do (del /f /q "%a")
    ```

- Удалите все ненужные программы, набрав ``appwiz.cpl`` в ``Win+R``.

- Отключите при необходимости Xbox Game Bar в настройках или с помощью приведенных ниже ключей реестра, чтобы предотвратить запуск ``GameBar.exe``.

    ```bat
    reg add "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\GameDVR" /v "AppCaptureEnabled" /t REG_DWORD /d "0" /f
    ```

    ```bat
    reg add "HKCU\System\GameConfigStore" /v "GameDVR_Enabled" /t REG_DWORD /d "0" /f
    ```

- В меню "Пуск" *удалите* остаточные ссылки на приложения. Помните, что эти приложения на самом деле не установлены, они устанавливаются только в том случае, если пользователь нажимает на них, поэтому не нажимайте на них случайно

- Удалите ненужный мусор в разделе ``Приложения -> Установленные приложения``, нажав ``Win+I``.

- В разделе ``Система -> Дополнительные компоненты`` удалите все, что вам не нужно.

- Если Windows Defender был отключен на этапе [Объединить параметры реестра](#импортирования-настроек-в-регистр), ``smartscreen.exe`` игнорирует ключ реестра, контролирующий постоянный запуск в фоновом режиме на более поздних версиях Windows. По этой причине откройте ``cmd`` от имени ``TrustedInstaller`` с помощью команды ``C:\files\MinSudo.exe --TrustedInstaller --Privileged`` и введите следующую команду для удаления файла

    ```bat
    taskkill /f /im smartscreen.exe > nul 2>&1 & ren C:\Windows\System32\smartscreen.exe smartscreen.exee
    ```

- Вы можете использовать диспетчер задач, чтобы проверить, не запущен ли в фоновом режиме остаточный мусор, и, возможно, создать issue(или реквест с решением) в репозитории, чтобы  можно было добавить решение.

## Остановка запланированных задач

Есть несколько плановых заданий, которые поставляются вместе с Windows и которые можно проанализировать с помощью **[TaskSchedulerView](https://www.nirsoft.net/utils/task_scheduler_view.html)**. Их оценка помогает получить более точный контроль над тем, что запускается в системе **тихо и автоматически** — будь то связанные с обновлениями, телеметрией, защитником и т. д. Обращай внимание на столбцы **Last Run**, **Next Run** и **Triggers**, чтобы понять, есть ли смысл **отключать** конкретную задачу.

- Посмотреть все запланированные задачи можно в ``taskschd.msc``.

## Установка 7-Zip

Скачайте и установите [7-Zip](https://www.7-zip.org). Откройте ``C:\Program Files\7-Zip\7zFM.exe``, затем перейдите ``Tools -> Options`` и ассоциируйте 7-Zip со всеми расширениями файлов, нажав кнопку ``+``. Вам придется нажать ее дважды, чтобы отменить существующие ассоциированные расширения.

## Настройте графический драйвер

- **NVIDIA:** Смотрите [setup_nvidia_driver.md](/guide/setup_nvidia_driver.md)

- **AMD:** Смотрите [setup_amd_driver.md](/guide/setup_amd_driver.md)

## Настройте MSI Afterburner

- Если вы используете [MSI Afterburner](https://www.msi.com/Landing/afterburner/graphics-cards), скачайте и установите его.

  - Рекомендуется настраивать статическую скорость вентилятора, поскольку использование функции кривой вентилятора требует постоянного запуска программы.

  - Чтобы при запуске системы автоматически применялся профиль 1, введите ``shell:startup`` в ``Win+R``, затем создайте ярлык с целью ``"C:\Program Files (x86)\MSI Afterburner\MSIAfterburner.exe" /Profile1 /Q``.

## Разрешения и режимы масштабирования экрана

Масштабирование подгоняет изображение под экран. Нативное разрешение соответствует числу пикселей матрицы монитора.

### Масштабирование

- **GPU.** Видеокарта масштабирует изображение перед передачей на монитор. В панели NVIDIA режим «ГП» преобразует выбранное разрешение в нативное разрешение дисплея ([1](https://www.nvidia.com/content/control-panel-help/vlatest/ru-ru/mergedprojects/nvdsprus/Adjust_Desktop_Size_and_Position_-_Windows_Vista_and_Later.htm)).

- **Дисплей.** Монитор масштабирует полученный сигнал. Рендеринг кадра на GPU и масштабирование в мониторе — отдельные этапы. Разница в задержке зависит от оборудования.

- **Identity scaling.** При совпадении разрешений источника и выходного режима Windows масштабирование не требуется. Проверить режим можно через **[QueryDisplayScaling](https://github.com/valleyofdoom/QueryDisplayScaling)**. Пункт «Не выполнять масштабирование» в панели NVIDIA соответствует запросу центрирования ([1](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/scaling-the-desktop-image), [2](https://github.com/valleyofdoom/PC-Tuning/blob/main/docs/research.md#8-what-is-identity-scaling-and-how-can-you-use-it)).

### Разрешения и тайминги в CRU

**CRU** изменяет список разрешений и другие сведения EDID для Windows. Сохраните исходную конфигурацию через **Export** ([1](https://www.monitortests.com/forum/Thread-Custom-Resolution-Utility-CRU)).

- Добавьте нужные игровые разрешения, если монитор ещё не сообщает их как поддерживаемые. Доступные режимы дублировать не нужно. Разрешения для масштабирования на GPU формируются отдельно ([1](https://www.monitortests.com/forum/Thread-Custom-Resolution-Utility-CRU)).

- Используйте **DisplayID** в **Extension blocks**, если режим превышает ограничения обычного EDID. Выбирайте совместимую версию, например **1.3 или 2.0**. Это касается и 240+ Гц при высокой пиксельной частоте ([1](https://www.monitortests.com/forum/Thread-Custom-Resolution-Utility-CRU)).

- **VBI** — интервал гашения между кадрами. Его можно уменьшить через **Vertical Back Porch** или **Vertical Total**. Влияние на частоту и развёртку зависит от остальных таймингов ([1](https://www.monitortests.com/blog/timing-parameters-explained/)).

  - Для **V-Sync и G-Sync** уменьшение VBI не всегда полезно. Увеличенный Vertical Total позволяет ускорить передачу видимой части кадра в поддерживаемых монитором режимах **QFT** ([1](https://forums.blurbusters.com/viewtopic.php?f=7&t=8946)).

### Alt+Tab и дополнительные дисплеи

- При чёрном экране во время **Alt+Tab**, включая `Hardware: Legacy Flip`, сравните разрешение и частоту сигнала в игре и на рабочем столе: переключение может сопровождаться сменой видеорежима ([1](https://learn.microsoft.com/en-us/windows/win32/direct3darticles/dxgi-best-practices)).

  - Попробуйте временно оставить в CRU только нужный нативный режим. Сохраняйте используемые блоки аудио, HDR и VRR. Для возврата исходной конфигурации используйте **Import** ([1](https://www.monitortests.com/forum/Thread-Custom-Resolution-Utility-CRU)).

- Проверьте разрешение и частоту через свойства адаптера: **Win+R → `rundll32.exe display.dll,ShowAdapterSettings`**.

- Настройте мониторы через **Win+I → Система → Дисплей → Несколько дисплеев**. При необходимости отключите упрощение перемещения курсора между дисплеями и сворачивание окон при отключении монитора ([1](https://support.microsoft.com/en-us/windows/experience/backup-recovery/windows-backup-settings-catalog)).

## Spectre, Meltdown и микрокод процессора

Данный раздел актуален только для Windows 10 и/или процессоров Intel до 9 поколения включительно.

> [!CAUTION]
> 🔒 Отключение Spectre и Meltdown может негативно сказаться на безопасности и сделать систему уязвимой. Пользователям следует тщательно оценить риски, связанные с изменением данного параметра.

- Отключение Spectre и Meltdown является давним приёмом повышения производительности, известным многим пользователям. Однако на новых платформах и архитектурах систем это может привести к обратному эффекту — снижению производительности ([1](https://www.phoronix.com/review/amd-zen4-spectrev2)). По этой причине необходимо проводить тщательные тесты, чтобы определить, как именно влияют изменения: улучшают ли они производительность, ухудшают или вовсе не оказывают заметного влияния.

- Состоянием можно управлять с помощью утилиты [InSpectre](https://www.grc.com/inspectre.htm) и/или путём переименования DLL-файлов микрокода в ОС, если присутствует несовпадение версии микрокода между ОС и BIOS ([1](https://superuser.com/a/895447), [2](https://support.mozilla.org/en-US/kb/microcode-update)). Следует учитывать, что версии микрокода могут изменяться вместе с обновлениями Windows.

<details>
<summary>Отключение (спойлер)</summary>

- Скачайте [InSpectre](https://www.grc.com/inspectre.htm) и проверьте показатель Performance. В случае если у вас не стоит ``GOOD`` , то попробуйте отключить один из пунктов.

  - Уязвимость Meltdown не затрагивает архитектуру AMD ([1](https://www.theverge.com/2018/1/3/16844630/intel-processor-security-flaw-bug-kernel-windows-linux), [2](https://www.phoronix.com/news/x86-PTI-Initial-Gaming-Tests), [3](https://lkml.org/lkml/2018/1/3/425)) и требуется лишь для небольшого числа античитов (например, FACEIT).

- Откройте **cmd** от имени TrustedInstaller с помощью команды ``C:\bin\MinSudo.exe --TrustedInstaller --Privileged`` и выполните соответствующую вашему процессору команду для удаления обновлений микрокода CPU.
  
    ```cmd
    ren C:\Windows\System32\mcupdate_GenuineIntel.dll mcupdate_GenuineIntel.dlll
    ```

    ```cmd
    ren C:\Windows\System32\mcupdate_AuthenticAMD.dll mcupdate_AuthenticAMD.dlll
    ```

  - Для отката изменений достаточно поменять имена файлов, чтобы восстановить исходную DLL.

- Перезагрузитесь и используйте функции проверки [InSpectre](https://www.grc.com/inspectre.htm) и [CPU-Z's](https://www.cpuid.com/softwares/cpu-z.html) для проверки состояния после перезагрузки.

  - Смотрите [meltdown-spectre-example.png](/docs/meltdown-spectre-example.png)

  - Смотрите [cpu-z-vulnerable-microcode.png](/docs/cpu-z-vulnerable-microcode.png)

</details>

## Быстрый запуск, переход в режим ожидания и спящий режим

Это зависит от личных предпочтений, восприятия и опыта, однако некоторые люди предпочитают не использовать такие функции, как быстрый запуск, режим ожидания и гибернация, поскольку они могут привести к неожиданным проблемам ([пояснение](https://www.youtube.com/watch?v=OBGxt8zhbRk)), а также предпочитают выполнять чистую загрузку системы вместо сохранения и восстановления состояния ядра и программного обеспечения, ограничивая таким образом состояния питания системы до S0 (рабочее состояние) и S5 (мягкое выключение). О состояниях питания системы и их значении можно узнать [здесь](https://learn.microsoft.com/en-us/windows/win32/power/system-power-states) и [здесь](https://www.sciencedirect.com/topics/computer-science/sleeping-state). Эти опции в BIOS часто называются Fast Startup, Suspend to RAM, S-States (ищите *S1*, *S2*, *S3*, *S4*, *S5*), standby или аналогичные опции. Состояние S-State можно проверить с помощью команды ``powercfg /a`` в CMD.

В Windows также есть переключатель, который отключает быстрый запуск, спящий режим и удаляет ``C:\hiberfil.sys``:

```bat
powercfg /h off
```

## Настройте параметры электропитания

>[!CAUTION]
>Не рекомендуется для ноутбуков.

Откройте CMD и введите приведенные ниже команды.

- Установите ``Высокая производительность`` как активная схема  

    ```bat
    powercfg /setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
    ```

- Удалите схему сбалансированного питания
  
    ```bat
    powercfg /delete 381b4222-f694-41f0-9685-ff5bb260df2e
    ```

- Удалите схему энергосбережения

    ```bat
    powercfg /delete a1841308-3541-4fab-bc81-f71556f20b4a
    ```

- USB 3 Link Power Management - Выкл (Энергосбережение)

    ```bat
    powercfg /setacvalueindex scheme_current 2a737441-1930-4402-8d77-b2bebba308a3 d4e98f31-5ffe-4ce1-be31-1b38b384c009 0
    ```

- USB Selective Suspend - Выкл (Энергосбережение)

    ```bat
    powercfg /setacvalueindex scheme_current 2a737441-1930-4402-8d77-b2bebba308a3 48e6b7a6-50f5-4782-a5d4-53bb8f07e226 0
    ```

- Processor performance core parking min cores - 100 (Парковка ядер)

  - По умолчанию с Windows 10 парковка ядер процессора была отключена в схеме питания High Performance ([1](https://learn.microsoft.com/en-us/windows-server/administration/performance-tuning/hardware/power/power-performance-tuning#using-power-plans-in-windows-server)). Однако в Windows 11+ с современными процессорами парковка ядер необходима, поэтому её вернули (например для E-ядер). Пользователи могут определить, припаркованы ли ядра процессора, набрав ``resmon`` в ``Win+R``. Помимо того, что парковка задумывалась как функция энергосбережения, в таких видео, как [это](https://www.youtube.com/watch?v=2yOYfT_r0xI) и [это](https://www.youtube.com/watch?v=gyg7Gm7aN2A), объясняется, что это желаемое поведение для правильного планирования потоков, что, вероятно, хорошо для обычного пользователя, но они не учитывают штраф за задержку при "распарковке" ядер (как при переходе в C-State) вместе с активностью DPC и прерываний. Что касается планирования для каждого процессора, вы можете легко достичь того же результата, управляя нагрузкой на каждый процессор вручную (например, прикрепить приложение к [одному CCX/CCD](https://hwbusters.com/cpu/amd-ryzen-9-7950x3d-cpu-review-performance-thermals-power-analysis/2) или P-Core), настроив аффинити, при этом преимуществом является отсутствие фоновой нагрузки и DPC от драйверов чипсета и процессов Xbox, постоянно работающих в фоновом режиме и заставляющих выполнять ненужные переключения контекста. Дополнительную информацию см. в разделе [Планирование в kernel-mode (прерывания, DPC и многое другое)](#планирование-в-пользовательском-режиме-процессы-потоки)

    ```bat
    powercfg /setacvalueindex scheme_current 54533251-82be-4824-96c1-47b60b740d00 0cc5b647-c1df-4637-891a-dec35c318583 100
    ```

    ```bat
    powercfg /setacvalueindex scheme_current 54533251-82be-4824-96c1-47b60b740d00 0cc5b647-c1df-4637-891a-dec35c318584 100
    ```

- Processor performance time check interval - 5000 (Частота обновления политик питания)

  - Существует несколько DPC управления питанием ntoskrnl, которые запланированы на периодический интервал для переоценки P-States и припаркованных ядер. При статической частоте процессора и отключенной парковке ядер эти проверки становятся неактуальными, поэтому ненужные DPC становятся пустой тратой циклов. Параметр ``Интервал проверки времени производительности процессора`` контролирует частоту этих проверок, поэтому увеличение значения параметра может снизить нагрузку на процессор, так как будет выполнено значительно меньше DPC. Для справки и на момент проверки схемы энергосбережения, сбалансированного и высокопроизводительного питания имеют значения по умолчанию 200, 15 и 15 соответственно. 5000 - это максимально допустимое значение. Конечно, если используется динамическая частота процессора (например, Precision Boost Overdrive, Turbo Boost) и включена парковка, следует оценить эффект от увеличения этого значения, поскольку ядра могут не успеть поднять свою частоту в ответ на рабочую нагрузку, так как ОС будет реже оценивать текущий сценарий.

<table>
  <thead>
    <tr>
      <th align="center" rowspan="2">Функция DPC</th>
      <th align="center" colspan="3">Средние DPC Rate</th>
      <th align="center" colspan="3">Всего DPCs</th>
    </tr>
    <tr>
      <th align="center">15</th>
      <th align="center">200</th>
      <th align="center">5000</th>
      <th align="center">15</th>
      <th align="center">200</th>
      <th align="center">5000</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><code>ntoskrnl!PpmPerfAction</code></td>
      <td align="center">15.45Hz</td>
      <td align="center">3.07Hz</td>
      <td align="center">N/A</td>
      <td align="center">311</td>
      <td align="center">60</td>
      <td align="center">1</td>
    </tr>
    <tr>
      <td align="center"><code>ntoskrnl!PpmCheckRun</code></td>
      <td align="center">12.99Hz</td>
      <td align="center">2.29Hz</td>
      <td align="center">N/A</td>
      <td align="center">262</td>
      <td align="center">46</td>
      <td align="center">1</td>
    </tr>
    <tr>
      <td align="center"><code>ntoskrnl!PpmCheckPeriodicStart</code></td>
      <td align="center">60.39Hz</td>
      <td align="center">4.99Hz</td>
      <td align="center">0.2Hz</td>
      <td align="center">1213</td>
      <td align="center">100</td>
      <td align="center">4</td>
    </tr>
  </tbody>
</table>

```bat
powercfg /setacvalueindex scheme_current 54533251-82be-4824-96c1-47b60b740d00 4d2b0152-7d5c-498b-88e2-34345392a2c5 5000
```

- Установите активную схему в качестве текущей (требуется для применения настроек без перезагрузки)

    ```bat
    powercfg /setactive scheme_current
    ```

## Замените диспетчер задач на Process Explorer

Диспетчеру задач не хватает полезных показателей по сравнению с таким инструментом, как Process Explorer. Даже после исправления расчёта процентной загрузки процессора в Windows 11 24h2+ ([1](https://aaron-margosis.medium.com/task-managers-cpu-numbers-are-all-but-meaningless-2d165b421e43)), в нём всё ещё не хватает действительно полезных метрик.

- Загрузите и извлеките [Process Explorer](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer)

- Скопируйте файл ``procexp64.exe`` в безопасную директорию, например ``C:\Windows``, и откройте его

- Перейдите в раздел ``Options`` и выберите ``Replace Task Manager``. По желанию настройте следующие параметры:

  - Confirm Kill

  - Allow Only One Instance

  - Always On Top (Полезно для случаев, когда приложения падают и пользовательский интерфейс не реагирует на запросы)

  - Включите следующие столбцы для получения подробных показателей измерения ресурсов

    - Context Switch Delta (Process Performance)

    - CPU Cycles Delta (Process Performance)

    - Delta Reads (Process I/O)

    - Delta Writes (Process I/O)

    - Delta Other (Process I/O)

  - Включите колонку ``VirusTotal``.

- В качестве альтернативы можно использовать [System Informer](https://systeminformer.sourceforge.io)

## Настройка параметров управления памятью

SysMain управляет предварительной загрузкой и настройкой отдельных функций памяти. Наличие SSD само по себе не обосновывает её отключение.

### SysMain

- **Предварительная загрузка** использует CPU, I/O и память. Она может ускорить обращение к данным, если они подготовлены заранее и сохранились в RAM.
- **Soft real-time.** Microsoft рекомендует отключать SysMain для специально спроектированного устройства и приложения с согласованным распределением ядер CPU. Эта рекомендация не распространяется на все компьютеры без HDD ([1](https://learn.microsoft.com/en-us/windows/iot/iot-enterprise/soft-real-time/soft-real-time-device)).

Пример запрета запуска SysMain через `Start=4`. Команда не останавливает уже работающую службу; это вариант изменения конфигурации, а не обязательный шаг настройки:

```bat
reg add "HKLM\SYSTEM\CurrentControlSet\Services\SysMain" /v "Start" /t REG_DWORD /d "4" /f
```

Запуск службы, внутренние маски, запросы к ядру и проверка влияния на конкретную нагрузку разобраны в [исследовании SysMain](/guide/Explorations.md#sysmain).

### Memory Compression и PageCombining

- **MemoryCompression** сжимает содержимое страниц.
- **PageCombining** объединяет страницы с одинаковым содержимым. У функций отдельные параметры управления.

Для просмотра состояния функций откройте PowerShell и выполните:

```powershell
Get-MMAgent
```

Команда показывает состояние функций, но не объём сжатой памяти и не затраты на их работу. Формирование ответа описано отдельно ([1](/guide/Explorations.md#состояние-функций-get-mmagent), [2](https://learn.microsoft.com/en-us/powershell/module/mmagent/get-mmagent?view=windowsserver2025-ps)).

Пример отключения отдельной функции в PowerShell с правами администратора. Команда приведена для пояснения синтаксиса, а не как рекомендация отключать сжатие ([1](https://learn.microsoft.com/en-us/powershell/module/mmagent/disable-mmagent?view=windowsserver2025-ps)):

```powershell
Disable-MMAgent -MemoryCompression
```

Размещение сжатых данных, условия обработки, восстановление страниц и связь с файлом подкачки описаны в [исследовании Memory Compression](/guide/Explorations.md#memory-compression).

[Исследование служб и их потребления ресурсов](/guide/Explorations.md#фоновое-потребление-служб-и-программ-windows)).

## Настройка сетевого адаптера

- Откройте ``Сетевые подключения``, набрав ``ncpa.cpl`` в ``Win+R``.

  - Отключите все неиспользуемые сетевые адаптеры, затем щелкните правой кнопкой мыши на основном адаптере и выберите ``Свойства``.

  - Отключите все элементы, которые вам не нужны, а это, как правило, все, кроме ``QoS Packet Scheduler``, драйвера ExitLag (если вы используете NDIS) и ``Internet Protocol Version 4 (TCP/IPv4)`` для большинства пользователей.

    - ``Internet Protocol Version 6 (TCP/IPv6)`` требуется для некоторых VPN соединений.

  - Отключите ``NetBIOS по TCP/IP`` для всех сетевых адаптеров в ``Internet Protocol Version 4 (TCP/IPv4) -> Properties -> General -> Advanced -> WINS`` для предотвращения ненужного прослушивания системы ([1](https://github.com/djdallmann/GamingPCSetup/blob/master/CONTENT/DOCS/NETWORK/README.md))

- Откройте ``Диспетчер устройств`` (``devmgmt.msc``) и в разделе Адаптеры интернета найдите ваш адаптер.

  - Отключите все энергосберегающие параметры в разделе ``Дополнительно``

    - Примерный список всех подобных параметров:

    ```txt
        Disabled Advanced EEE
        Energy Efficient Ethernet (EEE)
        Gigabit Ethernet
        Gigabit Lite
        Power Saving Mode
        Reduce Speed on Power Down
        Selective Suspend
        Ultra Low Power Mode
        System Idle Power Saver
    ```

  - **НЕ Отключайте** параметры связанные с Offload, так как они уменьшают нагрузку на ЦП, перенося частичную обработку пакетов на сетевую карту. Включите, если они выключены.

## Настройка звуковых устройств

- Панель управления звуком можно открыть, набрав ``mmsys.cpl`` в ``Win+R``.

  - Отключение неиспользуемых устройств воспроизведения и записи

  - Отключите улучшение звука, так как оно расходует ресурсы ([1](/docs/audio%20enhancements-benchmark.png))

  - По желанию установите на вкладке коммуникаций опцию ``Не делать ничего``, чтобы предотвратить автоматическую настройку уровней звука между источниками звука, поскольку это раздражает большинство пользователей ([1](https://multimedia.easeus.com/ai-article/windows-audio-ducking.html), [2](https://superuser.com/questions/1147371/how-can-i-disable-automatic-windows-7-8-10-audio-ducking)).

  - Минимизируйте размер аудиобуфера с помощью параметра [LowAudioLatency](https://github.com/spddl/LowAudioLatency) или на уровне вашего ЦАП ([1](https://www.youtube.com/watch?v=JTuZvRF-OgE&t=464s)).
    Имейте в виду, что при высокой нагрузке на процессор возможны обрывы звука, если система не будет успевать обрабатывать данные (компенсируется правильным выставлением прерываний и приоритета audiodg).

## Настройте Диспетчер устройств

>[!IMPORTANT]
> Отключение устройств имеет только визуальный характер.

- Откройте Диспетчер устройств, набрав ``devmgmt.msc`` в ``Win+R``.

  - Перейдите в раздел ``Вид -> Устройства по типу``.

    - В категории ``Дисковые накопители`` в разделе ``Свойства -> Политики`` отключите очистку буфера кэша при записи на всех дисках.

  - Перейдите в раздел ``Вид -> Устройства по подключению``.

    - Отключите все контроллеры PCIe, SATA, NVMe и XHCI, а также USB-концентраторы, к которым ничего не подключено.

    - Отключите все устройства, не являющиеся GPU, на том же порту PCIe, что и GPU, если они вам не нужны.

- По желанию используйте [DeviceCleanup](https://www.uwe-sieber.de/files/DeviceCleanup.zip) для удаления данных о удаленных/отключенных устройствах.

## Отключить энергосбережение устройства

- Откройте PowerShell и введите приведенную ниже команду, чтобы отключить опцию ``Разрешить компьютеру выключить это устройство для экономии энергии`` для всех соответствующих устройств в диспетчере устройств:

    ```powershell
    Get-WmiObject MSPower_DeviceEnable -Namespace root\wmi | ForEach-Object { $_.enable = $false; $_.psbase.put(); }
    ```

  - Переподключение устройств может привести к повторному включению этой опции, поэтому либо избегайте этого, выполняя эту команду каждый раз заново, либо поместите ее в сценарий и запускайте при запуске системы в качестве меры предосторожности с помощью планировщика задач ([инструкции](https://www.windowscentral.com/how-create-automated-task-using-task-scheduler-windows-10)). Убедитесь, что все пути заключены в кавычки, если в них есть пробелы. Убедитесь, что все работает правильно после перезагрузки системы. Если требуются привилегии администратора, необходимо включить опцию ``Запуск с наивысшими привилегиями``. Для сценариев PowerShell задайте в качестве запуска программы ``PowerShell``, а в качестве аргументов - путь к сценарию (например, ``C:\device-power-saving.ps1``).

## (Опционально) Сеансы трассировки событий (ETS)

В этом разделе описаны инструкции по массовому отключению сеансов трассировки событий, которые можно просмотреть, набрав ``perfmon`` в ``Win+R`` и перейдя в ``Data Collector Sets -> Event Trace Sessions``. Программы, которые полагаются на трассировщики событий, не смогут регистрировать данные до тех пор, пока не будут восстановлены необходимые сессии, для чего и создаются два файла реестра, чтобы переключаться между ними. Откройте CMD от имени администратора и введите приведенные ниже команды, чтобы создать файлы реестра в каталоге ``C:\``. Эти файлы реестра должны быть запущены с помощью Trusted Installer (используйте [NSudo](https://github.com/M2TeamArchived/NSudo/releases/latest)), чтобы избежать ошибок с правами доступа.

- ``ets-enable.reg``

    ```bat
    reg export "HKLM\SYSTEM\CurrentControlSet\Control\WMI\Autologger" "C:\ets-enable.reg"
    ```

- ``ets-disable.reg``

    ```bat
    >> "C:\ets-disable.reg" echo Windows Registry Editor Version 5.00 && >> "C:\ets-disable.reg" echo. && >> "C:\ets-disable.reg" echo [-HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\WMI\Autologger]
    ```

- Дополнительно отключите SleepStudy (UserNotPresentSession)

    ```bat
    for %a in ("SleepStudy" "Kernel-Processor-Power" "UserModePowerService") do (wevtutil sl Microsoft-Windows-%~a/Diagnostic /e:false)
    ```

## Прерывания с сигналом сообщения (Message signaled interrupts (MSI))

Прерывания с сигналом сообщения (MSI) быстрее, чем традиционные прерывания на основе линий, и могут также решить проблему общих прерываний, которые часто являются причиной высокой задержки и стабильности прерываний ([1](https://repo.zenk-security.com/Linux%20et%20systemes%20d.exploitations/Windows%20Internals%20Part%201_6th%20Edition.pdf)).

- Загрузите и откройте [MSI Utility](https://forums.guru3d.com/threads/windows-line-based-vs-message-signaled-based-interrupts-msi-tool.378044) или [GoInterruptPolicy](https://github.com/spddl/GoInterruptPolicy).

  - MSI можно включить на устройствах, которые его поддерживают. Стоит отметить, что в намерения разработчика может входить не включать MSI в INF-файле драйвера, поэтому MSI будет отключен по умолчанию после установки драйвера. А именно, NVIDIA, похоже, выборочно включает MSI в зависимости от архитектуры GPU ([1](https://www.nvidia.com/en-us/geforce/forums/game-ready-drivers/13/528356)).

  - Чтобы проверить, использует ли устройство MSI, перезагрузите компьютер и проверьте, имеет ли данное устройство отрицательный IRQ в MSI Utility.

  - Оставьте параметр Msi Limit пустым, чтобы система автоматически определила необходимое значение.
  
## XHCI Модерация прерываний (IMOD)

### Что регулирует IMOD

Когда xHCI-контроллер заканчивает USB-передачу и должен сообщить о результате, он записывает **событие завершения** (`Transfer Event`) в очередь в памяти (`Event Ring`). Прерывание сообщает процессору, что в очереди есть работа. Драйвер может забрать несколько событий за один проход. **IMOD (Interrupt Moderation)** задаёт минимальный интервал между прерываниями одного канала контроллера, чтобы процессор реже отвлекался на обработку USB. [Спецификация xHCI, §4.9.4 и §4.17.2](https://www.intel.com/content/dam/www/public/us/en/documents/technical-specifications/extensible-host-controler-interface-usb-xhci.pdf)

Здесь есть два разных интервала. **Polling rate** задаёт, как часто контроллер опрашивает USB-устройство, например запрашивает новый отчёт мыши. **IMOD** влияет на то, когда контроллер сообщит процессору об уже завершённых передачах. [Интервалы опроса USB-устройств](https://learn.microsoft.com/ru-ru/windows-hardware/drivers/ddi/usbspec/ns-usbspec-_usb_endpoint_descriptor)

### У чего именно есть настройка IMOD

Канал уведомлений внутри xHCI-контроллера называется **Interrupter**. У каждого Interrupter своя очередь событий и свой регистр IMOD. Контроллер может использовать несколько таких каналов. Когда для уведомления используется MSI или MSI-X, прерывание отправляет сам xHCI-контроллер. Какой USB-разъём занят и какой номер у прерывания в Windows, сами по себе не показывают, куда попадёт событие мыши. [Спецификация xHCI, §4.17.4 и §5.5.2](https://www.intel.com/content/dam/www/public/us/en/documents/technical-specifications/extensible-host-controler-interface-usb-xhci.pdf)

- **Несколько устройств могут делить один Interrupter.** Если события мыши и клавиатуры попадают в одну очередь, изменение IMOD затронет обе.
- **Одно устройство может использовать несколько Interrupter.** У устройства может быть несколько `endpoint` — каналов USB-обмена для разных передач. Драйвер указывает целевой Interrupter в описании передачи (`Interrupter Target`). Поэтому события разных передач одного устройства могут попадать в разные очереди. Для некоторых событий контроллер берёт назначение из общих настроек устройства (`Slot Context`).
- **MSI-X позволяет контроллеру использовать несколько векторов прерываний.** Чтобы понять, где окажутся отчёты о движении мыши, нужно знать назначение передач, которыми эти отчёты читаются. Наличие нескольких векторов само по себе такого назначения не показывает.

Дерево подключений в USBView или в диспетчере устройств показывает, к какому xHCI-контроллеру относится устройство. Настройки IMOD у разных контроллеров независимы. Перестановка мыши между портами одного контроллера оставляет её на том же контроллере. Порт другого контроллера подчиняется уже его настройкам IMOD. [USBView и диспетчер устройств](https://learn.microsoft.com/ru-ru/windows-hardware/drivers/debugger/usbview)

### Как читать значение IMOD

В регистре IMOD есть два поля. `IMODI` задаёт интервал в шагах по **250 нс**, а `IMODC` хранит текущий отсчёт. После прерывания начинается отсчёт до следующего момента, когда канал снова может подать сигнал. Если за это время появилось новое событие и драйвер ещё не забрал его из очереди, оно может дождаться конца отсчёта. Если отсчёт уже закончился, следующее событие может вызвать прерывание сразу при готовности обработчика. Например, при IMOD 50 мкс событие, пришедшее через 20 мкс после предыдущего прерывания, может ждать оставшиеся 30 мкс. [Спецификация xHCI, §4.17.2 и §5.5.2.2](https://www.intel.com/content/dam/www/public/us/en/documents/technical-specifications/extensible-host-controler-interface-usb-xhci.pdf)

| `IMODI`, HEX | Интервал |
| --- | --- |
| `0x0000` | Модерация этим счётчиком отключена |
| `0x00C8` | 50 мкс |
| `0x0FA0` | 1 мс, значение по умолчанию по спецификации xHCI |
| `0xFA00` | 16 мс |

Драйвер может задать другой интервал при инициализации контроллера. Чем меньше интервал, тем меньше возможное ожидание из-за IMOD и тем чаще контроллер может прерывать CPU при активном USB-обмене. Чем больше интервал, тем больше событий драйвер может обработать за один раз и тем менее равномерно они могут поступать в приложения. Даже при `IMODI = 0` драйвер может обработать несколько событий за одно прерывание, если они уже накопились в очереди.

Для обычной мыши с polling rate 1000 Hz новый отчёт приходит примерно раз в 1 мс. При IMOD 50 µs задержка модерации обычно мала относительно периода опроса мыши. Но если несколько устройств или endpoint’ов сидят на одном Interrupter’е, они делят один и тот же интервал модерации. В таком случае события могут обрабатываться пачками, что потенциально добавляет небольшой jitter. Для устройств с высоким polling rate, например 4000–8000 Hz, влияние IMOD может быть заметнее. У мыши 8000 Hz отчёты приходят примерно каждые 125 µs, поэтому IMOD 50 µs уже становится более значимой частью временного окна. Это не обязательно приводит к потере данных, но может влиять на равномерность доставки событий в систему.

Например, интервал IMOD в 1 мс с мышью 8 кГц уже проблематичен, поскольку вы ожидаете данные каждые 0,125 мс, что значительно превышает заданный интервал, что приводит к серьезному узкому месту ([1](https://www.overclock.net/threads/usb-polling-precision.1550666/page-61#post-28576466)).

- Смотрите [How to persistently disable XHCI Interrupt Moderation | BoringBoredom](https://github.com/BoringBoredom/PC-Optimization-Hub/blob/main/content/xhci%20imod/xhci%20imod.md)

- Для загрузки драйвера [RWEverything](http://rweverything.com) может потребоваться отключение блок-листа уязвимых драйверов Microsoft с помощью приведенной ниже команды, однако в некоторых игровых античит-играх отключение блок-листа не предусмотрено (например, CS2, THE FINALS).

    ```bat
    reg add "HKLM\SYSTEM\CurrentControlSet\Control\CI\Config" /v "VulnerableDriverBlocklistEnable" /t REG_DWORD /d "0" /f
    ```

- В некоторых случаях индекс прерывателя может измениться после перезагрузки, что означает, что адрес станет недействительным, если он жестко закодирован. Чтобы обойти эту проблему, можно просто отключить IMOD для всех прерывателей, поместив скрипт [XHCI-IMOD-Interval.ps1](/files/XHCI-IMOD-Interval.ps1) в безопасное место и запустив его при запуске с помощью планировщика задач ([инструкции](https://www.windowscentral.com/how-create-automated-task-using-task-scheduler-windows-10)) или используя пользовательский автозапуск ``Shell:startup``. Убедитесь, что все пути заключены в кавычки, если в них есть пробелы. Убедитесь, что все работает правильно после перезагрузки системы. Если требуются привилегии администратора, необходимо включить опцию ``Запуск с наивысшими привилегиями``. Для сценариев PowerShell задайте в качестве запуска программы ``PowerShell``, а в качестве аргументов - путь к сценарию (например, ``C:\XHCI-IMOD-Interval.ps1``)

  ```bat
  PowerShell C:\XHCI-IMOD-Interval.ps1
  ```

- Чтобы определить, действует ли изменение интервала IMOD, можно временно установить интервал на ``0xFA00`` (62,5 Гц). Если при движении курсор мыши заметно замирает, значит, изменения успешно вступили в силу

- Если у вас больше 1 контролера, то измените параметры скрипта так, чтобы для вашей мыши и клавиатуры был отключен IMOD, а для остальных устройств интервал был выставлен на максимальное значение, которое не вызывает проблем с устройствами. Это позволит уменьшить количество ненужных обработок DPC.

## Частота сообщений фонового окна

Windows 11 и выше ограничивает частоту сообщений окон для фоновых процессов ([1](https://blogs.windows.com/windowsdeveloper/2023/05/26/delivering-delightful-performance-for-more-than-one-billion-users-worldwide)). Наряду с внедрением этой функции в сборке [22621.1928](https://support.microsoft.com/en-gb/topic/june-27-2023-kb5027303-os-build-22621-1928-preview-1ada2c0a-fa85-43f8-91c4-6ee13fdf278b), были также добавлены параметры реестра для управления её поведением. Один из параметров позволяет настроить частоту сообщений для фоновых окон. По умолчанию интервал составляет примерно 8 мс / 125 Гц (0x8).

Это можно наблюдать, если запустить лог [Mouse Tester](https://github.com/valleyofdoom/MouseTester), затем переключиться в другое окно, чтобы Mouse Tester перешёл в фоновый режим, и начать двигать мышь. После построения графика и обрезки данных, соответствующих периоду, когда Mouse Tester был в фоне во время движения мыши, интервал опроса должен быть близок к значению параметра ``RawMouseThrottleDuration``. Этот интервал можно увеличить, чтобы сильнее подчеркнуть эффект. (минимальное 0x3, максимальное 0x14)

```reg
[HKEY_CURRENT_USER\Control Panel\Mouse]
"RawMouseThrottleDuration"=dword:00000008
```

## Ограничение частоты кадров

- Установите частоту кадров кратной частоте обновления монитора ([калькулятор](https://boringboredom.github.io/tools/fpscapcalculator)), чтобы предотвратить несовпадение кадров и разрывов ([1](https://www.youtube.com/watch?v=_73gFgNrYVQ), [2](https://github.com/BoringBoredom/PC-Optimization-Hub/blob/main/content/peripherals/mistiming/mistiming.md)). Уменьшение частоты обновления во избежание несовпадения кадров также применимо ([инструкция](https://forums.blurbusters.com/viewtopic.php?t=8946)), но не эффективно, когда существует FreeSync(Gsync).

>Убедитесь, что GPU используется не полностью, так как снижение загрузки GPU уменьшает системную задержку ([1](https://www.youtube.com/watch?v=8ZRuFaFZh5M&t=859s), [2](https://www.youtube.com/watch?v=7CKnJ5ujL_Q)).

- Влияние сильно преувеличено. Неограниченная частота кадров обеспечивает лучшие результаты, чем ограниченная.

- Ограничение частоты кадров с помощью [RTSS](https://www.guru3d.com/files-details/rtss-rivatuner-statistics-server-download.html) вместо внутриигрового ограничителя обеспечит стабильную частоту кадров и более плавное воспроизведение, поскольку в этом случае используется функция busy-wait, которая обеспечивает более высокую точность, чем 100% пассивное ожидание, но ценой заметно более высокой задержки и потенциально большей нагрузки на процессор ([1](https://www.youtube.com/watch?t=377&v=T2ENf9cigSk), [2](https://en.wikipedia.org/wiki/Busy_waiting)). Отключение параметра ``Включить службу выделенного сервера кодирования`` предотвращает запуск ``EncoderServer.exe``.

  - Если игра поддерживает, то используйте механизм лимитера NVIDIA Reflex
  
  - Если вы играете в игру без античита, рекомендую использовать альтернативу [SpecialK](https://www.special-k.info/).

### Режимы масштабирования

- Всегда проверяйте, использует ли ваша игра нужный режим презентации с помощью PresentMon ([инструкции](https://boringboredom.github.io/Frame-Time-Analysis)).

- Вы можете поэкспериментировать и сравнить различные режимы масштабирования, чтобы определить, какой из них вам больше нравится.

  - Смотрите [Presentation Model | Special K Wiki](https://wiki.special-k.info/en/Presentation_Model)

- Если поиск имени приложения в ``HKCU\SYSTEM\GameConfigStore`` в реестре не дал результатов, возможно, вам нужно зарегистрировать игру, нажав ``Win+G`` и включив ``Remember this is a game``, пока она открыта. Проверьте, была ли создана запись под вышеупомянутым ключом реестра после завершения регистрации.
  
>[!WARNING]
>Разницы в задержке между FSO (``Hardware: Independent Flip``) и FSE (``Hardware: Legacy Flip``) не существует. При отсутствии оверлеев, FSO начинает вести себя как FSE ([1](https://devblogs.microsoft.com/directx/demystifying-full-screen-optimizations/), [2](https://boosty.to/seniro/posts/47f721c4-608b-4fdd-b729-368c9edfb48e?share=post_link)).

- Если вы хотите использовать режим презентации ``Hardware: Legacy Flip``, установите флажок ``Отключить полноэкранную оптимизацию``. Если это не помогло, попробуйте выполнить приведенные ниже команды в CMD и перезагрузиться. К этим ключам реестра обычно обращаются игра и Windows при запуске

    ```bat
    reg add "HKCU\SYSTEM\GameConfigStore" /v "GameDVR_DXGIHonorFSEWindowsCompatible" /t REG_DWORD /d "1" /f
    ```

    ```bat
    reg add "HKCU\SYSTEM\GameConfigStore" /v "GameDVR_FSEBehavior" /t REG_DWORD /d "2" /f
    ```

- Есть заблуждение, что MPO вызывает статтеры, проблемы с отображением и мерцания. Да, эти проблемы присутствовали на старых драйверах/верисиях Windows, но при тестировании на Windows 24H2 такого не было замечено.
  - Также, все еще существует заблуждение, что при помощи ключа реестра ``OverlayTestMode`` можно отключить MPO. Нет, эта возможность была давно закрыта. Как показали мои исследования, ``OverlayTestMode`` не меняет значение ``MPO Max Planes``, которые можно узнать в ``dxdiag``.

<table align="center">
  <tr>
    <th align="center" colspan="2">OverlayTestMode</th>
  </tr>
  <tr>
    <th align="center">Значение</th>
    <th align="center">Примерное описание</th>
  </tr>
  <tr>
    <td align="center"><code>null</code> (отсутствие ключа)</td>
    <td align="center"><code>=0</code></td>
  </tr>
  <tr>
    <td align="center"><code>0</code></td>
    <td align="center">Разрешает <code>MPO</code>, и не разрешает <code>CDrawingContext::GetSwapChainOverlayColor</code></td>
  </tr>
  <tr>
    <td align="center"><code>1-3</code></td>
    <td align="center">Разрешает <code>MPO</code> и <code>CDrawingContext::GetSwapChainOverlayColor</code></td>
  </tr>
  <tr>
    <td align="center"><code>4</code></td>
    <td align="center">Принудительное выполнение для поддержки <code>MPO</code> (<code>COverlayContext::CheckMultiPlaneOverlaySupport</code> обходит запрос на поддержку), но это не означает, что поверхности получают плоскость оверлея.</td>
  </tr>
  <tr>
    <td align="center"><code>5</code></td>
    <td align="center">Отключить <code>MPO</code> (<code>COverlayContext::OverlaysEnabled</code> возвращает <code>false</code>, а <code>COverlayContext::IsCompatibleOutputScaling</code> возвращает <code>0</code> для одного значения <code>CompatibleOutputScaling</code>)</td>
  </tr>
  <tr>
    <td align="center"><code>&gt;=6</code></td>
    <td align="center">Возвращает <code>Invalid</code></td>
  </tr>
</table>

- Проблемы с MPO редко наблюдаются только в приложениях на базе *Сhromium*, что можно исправить данным ключем реестра ([1](https://www.kernel.org/doc/html/next/gpu/amdgpu/display/mpo-overview.html), [2](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/multiplane-overlay-support), [3](https://answers.microsoft.com/en-us/windows/forum/all/lags-with-mpo-multi-plane-overlay/3c0e7566-842d-4bdf-9e8e-af2930b47201)):

  ```bat
  reg add "HKLM\SOFTWARE\Microsoft\Windows\Dwm" /v "OverlayMinFPS" /t REG_DWORD /d "0" /f
  ```

## Планирование в режиме ядра (прерывания, DPC и многое другое)

> Актуально, требует переработки

Windows по умолчанию планирует прерывания и DPC на CPU 0 для нескольких драйверов и модулей ядра. В любом случае, планирование множества задач на одном ядре может привести к оверхеду и ожиданию обработки потоков процессов пользовательского режима. Чтобы смягчить эту проблему, можно настроить аффинити для изоляции определенных драйверов от друг друга, включая обслуживание чувствительных ко времени модулей ядра и драйверов на неиспользуемых ядрах, вместо того чтобы сваливать все на одно ядро процессора.

- Используйте отчет xperf DPC/ISR, создаваемый скриптом [xperf-dpcisr.bat](/files/xperf-test-script.bat), чтобы проанализировать, на каких ядрах обслуживаются драйвера. Вы не сможете управлять аффинити, если не знаете, что и на каком ядре выполняется. Та же концепция применима к потокам процессов пользовательского режима. Кроме того, проверьте, работает ли аффинити так, как ожидается, проанализировав использование каждого процессора для соответствующего драйвера, когда устройство занято

  - Кроме того, контрольные показатели задержки между ядрами могут помочь в принятии решений по управлению аффинити.

    - Смотрите [CXWorld/MicroBenchX](https://github.com/CXWorld/MicroBenchX)

- Убедитесь, что соответствующий DPC для ISR обрабатывается на одном и том же ядре ([пример](/docs/isr-dpc-same-core.png)). Если они обрабатываются на разных ядрах, то могут возникнуть дополнительные циклы обработки, связанные с увеличением межпроцессорного взаимодействия и нарушением согласованности кэша.

- Используйте [Microsoft Interrupt Affinity Tool](https://www.techpowerup.com/download/microsoft-interrupt-affinity-tool) или [GoInterruptPolicy](https://github.com/spddl/GoInterruptPolicy) для настройки аффинити драйверов. Устройство можно определить, проверив ``Расположение`` в разделе ``Свойства -> Общие`` устройства в диспетчере устройств

### XHCI(USB контроллер) и аудиоконтроллер

Драйвера, связанные с XHCI и аудиоконтроллером, генерируют значительное количество прерываний при взаимодействии с соответствующим устройством. Изолирование соответствующих модулей в малоиспользуемом ядре позволяет уменьшить влияние прерываний.

- Разделение контроллеров при наличии достаточного количества ядер снижает нагрузку на отдельное ядро.

### Сетевая карта

***Справочная информация:***

Для правильной работы сетевой карты необходимо, чтобы она поддерживала MSI-X для масштабирования стороны приема ([1](https://old.reddit.com/r/intel/comments/9uc03d/the_i219v_nic_on_your_new_z390_motherboard_and)). В большинстве случаев базового процессора RSS достаточно для переноса DPC и ISR для драйвера сетевой карты, что устраняет необходимость в политике аффинити прерываний.

Приведенная ниже команда может быть использована для настройки базового процессора RSS. Убедитесь, что ключ драйвера соответствует нужной сетевой карте. Помните, что количество очередей RSS определяет количество последовательных CPU, на которых планируется работа сетевого драйвера. Например, драйвер будет запланирован на CPU 2/3/4/5 (2/4/6/8 с включенным HT/SMT), если для базового CPU RSS установлено значение 2, а также настроено 4 очереди RSS.

- Смотрите [Сколько очередей RSS вам нужно?](https://github.com/valleyofdoom/PC-Tuning/blob/main/docs/research.md#4-how-many-rss-queues-do-you-need)

- Смотрите [assets/images/find-driver-key-example.png](/docs/find-driver-key-example.png), чтобы получить правильный ключ драйвера в диспетчере устройств.

    ```bat
    reg add "HKLM\SYSTEM\CurrentControlSet\Control\Class\{4d36e972-e325-11ce-bfc1-08002be10318}\0000" /v "*RssBaseProcNumber" /t REG_SZ /d "6" /f
    ```

- Если RSS работает не так, как ожидалось, смотрите [это](https://github.com/djdallmann/GamingPCSetup/blob/master/CONTENT/RESEARCH/NETWORK/README.md#q-my-onboard-network-adapter-i225-v-supports-rss-msi-and-msi-x-but-why-is-my-indirection-table-missing-that-gives-proper-support-for-rss-in-microsoft-windows) для возможного обходного пути.

***Рекомендации:***

- Узнайте, какой у вас драйвер: NDIS или NetAdapterCx
  - Это можно узнать по описанию драйвера или потоку ExecutionContext (есть только у NetAdapterCx) в System

- Так как драйвера интернета не создают большое количество DPC, выгоднее поставить его на 1 ядро, чем раскидывать их на 2.
  
<details>
<summary>NDIS</summary>

- Для ``NDIS`` поставьте ``RssBaseProcNumber`` на необходимое ядро.
  - Аффинити не работают для NDIS.

> [!WARNING]
> Некоторые сетевые адаптеры не поддерживают подобную настройку, и DPC остаётся на ядре 0, даже если параметр ``RssBaseProcNumber`` установлен на другое ядро и прерывания выполняются на нём. Рекомендуется оставить настройки этого адаптера по умолчанию или воспользоваться решением от [таймкарда](https://github.com/djdallmann/GamingPCSetup/blob/master/CONTENT/RESEARCH/NETWORK/README.md#q-my-onboard-network-adapter-i225-v-supports-rss-msi-and-msi-x-but-why-is-my-indirection-table-missing-that-gives-proper-support-for-rss-in-microsoft-windows).

</details>
<details>
<summary>NetAdapterCx</summary>

- Для ``NetAdapterCx`` поставьте аффинити на необходимое ядро.

</details>

- Отключите Interrupt Moderation.

### Видеокарта

> [!IMPORTANT]
> Почему падает производительность при назначении прерываний видеокарты на одно ядро: При назначении прерываний на одно ядро производительность и должна снижаться. Анализ работы DPC/ISR в MXA показывает, что прерывания могут «прерывать сами себя», чтобы передавать ресурсы (данные) в реальном времени. Причины этого явления: DPC/ISR не имеют прямого доступа к памяти, поэтому не знают, выполняются ли другие задачи на данном ядре, медленное выполнение DPC также способствует возникновению конфликтов и снижению производительности.

Прерывания графического процессора, также как контроллеров SATA и NVMe выполняются параллельно. Это может затруднять их работу, если они обрабатываются на одном ядре.

- Чтобы распределить DPC/ISR GPU на несколько ядер, убедитесь с помощью **SCEWIN**, что в параметре **Interrupt Redirection Mode Selection** установлено значение ``Round robin``.
  
- В настройках политики прерываний назначьте не одно, а два ядра (учитывая, что на ядре 0 выполняется наибольшее количество операций).

## Планирование в пользовательском режиме (процессы, потоки)

Существует несколько методов установки аффинити для процессов. Один из них - диспетчер задач, но он сохраняется только до тех пор, пока процесс не будет закрыт. Более популярным и постоянным решением является [Process Lasso](https://bitsum.com), который позволяет сохранить конфигурацию, однако при этом процесс должен постоянно работать в фоновом режиме, что создает небольшие накладные расходы. Чтобы обойти эту проблему, вы можете просто запускать приложение с заданным сродством процессора, что избавит вас от необходимости использовать такие программы, как Process Lasso, для управления сродством в ущерб удобству использования.

- Используйте [CPU Affinity Mask Calculator](https://bitsum.com/tools/cpu-affinity-calculator), чтобы определить желаемую битовую маску аффинити.

- В некоторых случаях процесс может быть защищен, поэтому указание аффинити может не сработать. Чтобы обойти эту проблему, можно попробовать указать аффинити для родительских процессов, что приведет к тому, что дочерний процесс при порождении унаследует это сродство. Например, программа запуска игр обычно является родительским процессом игры. Для определения родительских и дочерних процессов можно использовать дерево процессов [Process Explorer's](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer)

  - [Process Hacker](https://processhacker.sourceforge.io) и [WindowsD](https://github.com/katlogic/WindowsD) могут обойти несколько защит на уровне процессов с помощью эксплойтов, но их не рекомендуется использовать, так как они мешают работе античитов.

- Возможно, стоит проверить эффективность масштабирования производительности вашего приложения в зависимости от количества ядер, поскольку оно может вести себя по-разному из-за плохой реализации планирования в приложении и/или ОС. В некоторых случаях приложение может работать лучше при меньшем количестве ядер, назначенных ему с помощью маски сродства ([1](https://developer.nvidia.com/blog/limiting-cpu-threads-for-better-game-performance)). Это также даст вам примерное представление о том, сколько ядер вы можете зарезервировать. В других случаях это может сильно навредить производительности, поскольку существует вероятность того, что игра создаст больше рабочих потоков, чем процессоров, поскольку игра учитывает только количество доступных физических ядер, поэтому очень важно измерять масштабирование производительности

Приведенная ниже команда запускает ``notepad.exe`` с аффинити CPU 1 и CPU 2, что будет отражено в диспетчере задач. Эту команду можно поместить в bat скрипт для легкого доступа и использовать каждый раз для запуска нужного приложения с указанным сродством.

```bat
start /affinity 0x6 notepad.exe
```

- Иногда процессы, которым вы хотите задать маску аффинити, уже запущены, поэтому предыдущая команда здесь неприменима. В качестве примера ниже приведена команда, устанавливающая маску аффинити для процессов ``svchost.exe`` и ``audiodg.exe`` на CPU 3. Используйте этот пример для создания сценария PowerShell, а затем запустите его при запуске с помощью Task Scheduler ([инструкции](https://www.windowscentral.com/how-create-automated-task-using-task-scheduler-windows-10)) или используя пользовательский автозапуск ``Shell:startup``. Убедитесь, что все пути заключены в кавычки, если в них есть пробелы. Убедитесь, что все работает правильно после перезагрузки системы. Если требуются привилегии администратора, необходимо включить опцию ``Запуск с наивысшими привилегиями``. Для сценариев PowerShell установите для запуска программы значение ``PowerShell``, а в качестве аргументов - путь к сценарию (например, ``C:\process-affinities.ps1``).

    ```powershell
    Get-Process @("svchost", "audiodg") -ErrorAction SilentlyContinue | ForEach-Object { $_.ProcessorAffinity=0x8 }
    ```

## Зарезервированные наборы процессоров

[ReservedCpuSets](https://github.com/valleyofdoom/ReservedCpuSets) можно использовать для предотвращения маршрутизации Windows ISR, DPC и планирования других потоков на определенных ядрах. Изоляция модулей от помех на уровне пользователя и ядра помогает снизить количество конфликтов, джиттера и позволяет чувствительным ко времени модулям получать необходимое им процессорное время.

- Как упоминалось в разделе [Планирование в пользовательском режиме (процессы, потоки)](#планирование-в-пользовательском-режиме-процессы-потоки), вы должны определить, насколько хорошо или плохо производительность вашего приложения зависит от количества ядер, чтобы получить приблизительное представление о том, сколько ядер вы можете позволить себе зарезервировать.

- Поскольку политики аффинити прерываний, аффинити процессов и потоков имеют более высокий приоритет, вы можете использовать их вместе с пользовательскими аффинити, чтобы сделать еще один шаг вперед и гарантировать, что ничего, кроме того, что вы назначили определенным процессорам, не будет запланировано на этих процессорах.

- Убедитесь, что у вас достаточно ядер для работы приложения в реальном времени, и не резервируйте слишком много процессоров, чтобы изолированные модули не обеспечивали производительность в реальном времени.

- Поскольку наборы процессоров считаются мягкими политиками, конфигурация не гарантируется. Процесс с интенсивным использованием процессора, например стресс-тест, будет использовать зарезервированные ядра, если потребуется

### Примеры использования резервации ядер

- Подсказка ОС для планирования задач на группе ядер. Примером такого подхода на современных платформах может быть резервирование E-Core (эффективных ядер) или CCX/CCD, чтобы задачи по умолчанию планировались на P-Core (производительных ядрах) или других CCX/CCD. При таком подходе вы можете явно заставить фоновые и неважные задачи планироваться на зарезервированных процессорах. Обратите внимание, что это всего лишь пример, и логику можно изменить, но некоторые процессы и модули, чувствительные к задержкам, защищены, поэтому политики сродства могут не сработать, что является серьезным ограничением. Существует несколько возможностей и компромиссов, которые необходимо учитывать. Обратите внимание, что производительность может снижаться при резервировании E-Core или других CCX/CCD, поскольку приложения могут их использовать. Поэтому очень важно измерять масштабирование производительности при резервировании ядер, будь то одно, несколько или целый набор процессоров. Другой способ серьезного снижения производительности при резервировании E-Core или CCX/CCD заключается в том, что планировщик или приложения могут специально нацеливаться на зарезервированные ядра для планирования работы на них, поскольку поле ``RealTime`` установлено в 1 в структуре [SYSTEM_CPU_SET_INFORMATION](https://learn.microsoft.com/en-us/windows/win32/api/winnt/ns-winnt-system_cpu_set_information).

- Резервирование процессоров, для которых назначены определенные модули.

## Анализ средства просмотра событий

Этот шаг не является обязательным, но может помочь обосновать необъяснимые проблемы с производительностью или проблемы в целом. Убедитесь в отсутствии ошибок в Event Viewer, набрав ``eventvwr.msc`` в ``Win+R``, поскольку любые изменения в операционной системе могут привести к периодическому возникновению внутренних ошибок или исключений.

- Объедините файл ``ets-enable.reg``, созданный в разделе [Сеансы трассировки событий (ETS)](#опционально-сеансы-трассировки-событий-ets), если это необходимо, так как он требуется для регистрации событий

## Безопасность на базе виртуализации (VBS)

Virtualization Based Security негативно влияет на производительность ([1](https://www.tomshardware.com/news/windows-11-gaming-benchmarks-performance-vbs-hvci-security)), и в некоторых случаях она включена по умолчанию. Его статус можно определить, набрав ``msinfo32`` в ``Win+R``, и при необходимости отключить ([1](https://www.tomshardware.com/how-to/disable-vbs-windows-11), [2](https://support.microsoft.com/en-us/windows/options-to-optimize-gaming-performance-in-windows-11-a255f612-2949-4373-a566-ff6f3f474613)). С другой стороны, [privacyguides.org](https://www.privacyguides.org/en/os/windows/group-policies/) рекомендует держать его включенным.

## Квантование и планирование потоков

> Частично устарело, более актуальная информация на бусти

Квант - это время, в течение которого поток может выполняться до того, как планировщик оценит, не запланирован ли на выполнение другой поток с тем же приоритетом. Если поток завершает свой квант, а другие потоки с его приоритетом не готовы к выполнению, планировщик позволяет потоку продолжить работу еще на один квант. Квант можно контролировать с помощью приведенного ниже ключа реестра, а также определять, сколько времени из кванта отводится фоновым и фоновым потокам. Значение представлено в виде 6-битной битовой маски, каждая из трех пар битов определяет характеристики кванта и распределение времени между фоновыми и фоновыми потоками. По умолчанию установлено значение ``0x2``, что соответствует ``0b000010`` и имеет разные значения в клиентской и серверной версиях, о чем будет рассказано ниже.

```
[HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Control\PriorityControl]
"Win32PrioritySeparation"=dword:00000002
```

### Объяснение битовой маски

- Самая левая пара битов (**XX**YYZZ) определяет длину кванта. Она представлена ``PspForegroundQuantum``.

  |Значение|Описание|
  |---|---|
  |00/11|Короткие интервалы (клиент Windows), длинные интервалы (сервер Windows)|
  |01|Длинные интервалы|
  |10|Короткие интервалы|

- Средняя пара битов (XX**YY**ZZ) определяет, является ли длина кванта переменной или фиксированной. Если используется квант фиксированной длины, то крайняя правая битовая пара игнорируется, так как соотношение, определяющее время, выделяемое фоновым и передним потокам в пределах кванта, фиксировано. Это представлено ``PspForegroundQuantum``.

  |Значение|Описание|
  |---|---|
  |00/11|Переменная длина (клиент Windows), фиксированная длина (сервер Windows)|
  |01|Переменная длина|
  |10|фиксированная длина|

- Крайняя правая пара битов (XXYY**ZZ**) определяет соотношение времени в кванте, выделяемого фоновым и передним потокам, при этом передним потокам может быть выделено в три раза больше процессорного времени, чем фоновым. Как уже говорилось, это можно настроить только с квантами переменной длины. Это представлено функцией ``PsPrioritySeparation``

  |Значение|Описание|
  |---|---|
  |00|1:1|
  |01|2:1|
  |10/11|3:1|

- Используя приведенную выше информацию, значение по умолчанию ``0x2`` соответствует короткому, переменной длины, 3:1 на Windows Client и длинному, фиксированной длины, 3:1 на Windows Server.

### Значения Win32PrioritySeparation

Приведенная ниже таблица содержит все возможные значения, которые соответствуют клиентским и серверным редакциям Windows, поскольку ``00`` или ``11`` не использовались в **XX***YY*ZZ битовой маске, которая имеет разные значения в клиентских и серверных редакциях. Любое значение, не указанное в таблице, идентично тому, которое указано в таблице, как объяснено [здесь](https://github.com/valleyofdoom/PC-Tuning/blob/main/docs/research.md#5-ambiguous-win32priorityseparation-values-explained), поэтому значения в таблице являются единственными, которые следует использовать. Время в миллисекундах основано на разрешении таймера современных мультипроцессоров x86/x64.

Хотя повышение приоритета переднего плана не может быть использовано при использовании кванта фиксированной длины, PsPrioritySeparation все равно изменяется, и механизм повышения приоритета другого потока просто использует его значение, так что в действительности фиксированный квант 3:1 должен иметь ощутимую разницу по сравнению с фиксированным квантом 1:1. См. приведенный ниже параграф из Windows Internals.

>Как будет описано далее, каждый раз, когда поток в процессе переднего плана завершает операцию ожидания над объекта ядра, ядро повышает его текущий (не базовый) приоритет на текущее значение PsPrioritySeparation. (Оконная система отвечает за определение того, какой процесс считается находящимся на переднем плане). Как описано ранее в этой главе в разделе "Управление квантами", PsPrioritySeparation отражает индекс таблицы квантов, используемый для выбора квантов для потоков приложений переднего плана. Однако в данном случае он используется как значение повышения приоритета.

>[!WARNING]
>На версии 24h2 изменили переменную *KiVelocityFlags* на 70000. Это озночает, что теперь Quantum Unit будет равен 1/18 от стандартного значения таймера (16.625мс), то есть 0.868055мс. Теперь поток может достичь квантума (который теперь равен 1.73611мс), и это будет не единичный случай.

Хотя, смесь длины кванта и соотношения распределения времени переднего и заднего плана может влиять на то, как часто поток переключает контекст в зависимости от того, превышает ли время выполнения потока выделенное ему время в кванте, как описано ранее, поэтому вы можете проверить, влияет ли это на производительность в выбранных вами приложениях, если хотите. Если вы используете Windows Server на настольной системе, значение может быть установлено в ``0x26``, что имитирует то же поведение, что и ``0x2`` в клиентских версиях Windows.

|**Шестнадцатеричное**|**Десятичное**|**Двоичное**|**Длина**|**Интервал**|**PsPrioSep**|
|---|---|---|---|---|---|
|0x14|20|0b010100|Длинный|Переменный|0|
|0x15|21|0b010101|Длинный|Переменный|1|
|0x16|22|0b010110|Длинный|Переменный|2|
|0x18|24|0b011000|Длинный|Фиксированный|0|
|0x19|25|0b011001|Длинный|Фиксированный|1|
|0x1A|26|0b011010|Длинный|Фиксированный|2|
|0x24|36|0b100100|Короткий|Переменный|0|
|0x25|37|0b100101|Короткий|Переменный|1|
|0x26|38|0b100110|Короткий|Переменный|2|
|0x28|40|0b101000|Короткий|Фиксированный|0|
|0x29|41|0b101001|Короткий|Фиксированный|1|
|0x2A|42|0b101010|Короткий|Фиксированный|2|

## Уборка и обслуживание

Не лишним будет время от времени пересматривать этот шаг. Установить напоминание об этом может быть полезно для поддержания чистоты системы.

- Полюбите такие инструменты, как [Bulk-Crap-Uninstaller](https://github.com/Klocman/Bulk-Crap-Uninstaller) для удаления программ, поскольку обычная панель управления не удаляет остаточные файлы.

- Используйте [Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns), чтобы удалить все нежелательные программы из запуска, и проверяйте его часто, особенно после установки программы.

- Настройка очистки диска

  - Откройте ``cmd`` и введите приведенную ниже команду, отметьте все пункты, кроме ``DirectX Shader Cache``, затем нажмите ``OK``.

      ```bat
      cleanmgr /sageset:0
      ```

  - Run Disk Cleanup

      ```bat
      cleanmgr /sagerun:0
      ```

- Некоторые места, которые вы можете захотеть проверить на наличие остаточных файлов

  - ``C:\`` - остаточный хлам
  - ``"C:\ProgramData\Microsoft\Windows\Start Menu\Programs"`` - ярлыки стартового меню (не удаляйте ярлыки, связанные с окнами)
  - ``C:\Windows\Prefetch`` - файлы предварительной выборки и базы связанных механизмов. Сохранённые файлы не доказывают, что SysMain работает сейчас. Удаление меняет условия следующих запусков и не заменяет проверку состояния службы ([подробнее](/guide/Explorations.md#параметры-prefetch)).
  - ``C:\Windows\SoftwareDistribution`` - Кэш загрузки обновления Windows
  - ``C:\Windows\Temp`` - временные файлы
  - ``"%userprofile%"`` - остаточный хлам
  - ``"%userprofile%\AppData\Local\Temp"`` - временные файлы
  - ``"%userprofile%\AppData\Roaming\Microsoft\Windows\Start Menu\Programs"`` - ярлыки стартового меню (не удаляйте ярлыки, связанные с окнами)
  - Пользовательские каталоги - например, "Загрузки", "Документы", "Изображения", "Музыка", "Видео", "Рабочий стол".

- По желанию очистите папку WinSxS, чтобы уменьшить ее размер ([1](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/clean-up-the-winsxs-folder?view=windows-11)) с помощью приведенной ниже команды в CMD. Обратите внимание, что это может быть длительным процессом

    ```bat
    DISM /Online /Cleanup-Image /StartComponentCleanup /ResetBase
    ```

## Отключение MMCSS

> Актуально, требует более точного объяснения

- MMCSS является частью операционной системы Microsoft Windows уже довольно давно и изначально была разработана для улучшения обработки мультимедийных приложений, чувствительных к времени, обеспечивая этим процессам/потокам необходимое время работы на процессоре, позволяя при этом работать приложениям с более низким приоритетом. Разработчики могут регистрировать потоки своих приложений в MMCSS под настраиваемым набором групп мультимедийных задач, которые определяют, какой тип приоритета и ресурсов ЦП они должны получить ([1](https://github.com/djdallmann/GamingPCSetup/blob/master/CONTENT/RESEARCH/WINSERVICES/README.md#q-what-is-multimedia-class-scheduler-service-mmcss) [2](https://learn.microsoft.com/ru-ru/windows/win32/procthread/multimedia-class-scheduler-service)).

- При отключении MMCSS (как службы) ``audiodg.exe`` перестанет получать буст приоритета, что может вызывать статтеры звука на нестабильных системах, но при этом поток ``audiodg`` будет всегда с приоритетом 15.

  - Отключение значительно понизит количество событий и ресурсов, связанных с довольно частым изменением приоритета у потока ``audiodg`` потока и других потоков.

<details>
<summary>NDIS</summary>

- При ``NetworkThrottlingIndex`` на  ``FFFFFFFF`` время выполнения DPC ``ndis`` повышается, что несет негативные последствия для других потоков (потому что DPC выполняется всегда и его нельзя прервать, зато вы получаете буст в микросекундах для пинга), но при этом пропадает поток ``MMCSS`` из System, который задействует ресурсы. Это происходит из-за того, что пропадает поток ``ndis``, и вся обработка уходит на DPC. Но в этом случае ``NET BUFFER LIST`` получит ``FFFFFFFF`` поэтому время обработки DPC вырастет в разы.
  
  - Чтобы убрать поток ``ndis`` и поток MMCSS и этом поставить приоритет  ``audiodg`` ``15`` установите ``SystemResponsiveness`` на  ``100``, чтобы отключить MMCSS и поток ``ndis``.

  - Если вам важна производительность, то наоборот оставьте поток ``ndis`` и MMCSS, чтобы их могли прервать другие потоки. Установите ``NetworkThrottlingIndex`` и ``SystemResponsiveness`` на  ``10`` и значения **Priotity** ``1`` и **Scheduling Category** ``Low``.

</details>
<details>
<summary>NetAdapterCx</summary>

- Поскольку NetAdapterCx не регистрируется в MMCSS, его можно полностью отключить, установив ``SystemResponsiveness``  ``100``. Учтите, что после этого ``audiodg.exe`` получит приоритет ``15`` (Не представляет проблемы, если вы умеете настраивать потоки).

</details>

- [Детальный разбор псевдокода и всех параметров MMCSS](/guide/Explorations.md#mmcss)

- [Исследование о службах и их потреблении](/guide/Explorations.md#фоновое-потребление-служб-и-программ-windows)
