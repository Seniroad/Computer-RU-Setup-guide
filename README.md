# Руководство по настройке Windows

>[!NOTE]
> Почему гайд не обновляется: [`ccd2fbc`](https://github.com/Seniroad/Computer-RU-Setup-guide/commit/ccd2fbc91ff9bdd34a9a856faf5cf591d18cec99)

## Связь

 Если вы хотите задать вопрос, поделиться своими исследованиями или добавить разборы других авторов — вы можете сделать это в моём Boosty ([ссылка](https://boosty.to/seniro)) или через телеграм (Seniro_gd).

## Бенчмаркинг

- **[FrameView](https://www.nvidia.com/en-gb/geforce/technologies/frameview)** - Мало информации. Если хотите - используйте. Я не советую использовать её.

- **[CapFrameX](https://www.capframex.com/)** - Добавили модуль PresentMon, теперь дает очень много информации.

- **[PresentMon](https://github.com/GameTechDev/PresentMon)** - Большое количество метрики и хорошие показатели. Для визуализации фреймтайма используйте **[Frame Time Analysis](https://boringboredom.github.io/Frame-Time-Analysis/)**. Полный список параметров запуска для PresentMon **[здесь](https://github.com/GameTechDev/PresentMon/blob/main/README-CaptureApplication.md#metric-definitions)**.

- **[Windows Performance Toolkit](https://learn.microsoft.com/en-us/windows-hardware/test/wpt)** - Расширенный анализ работы Windows через трассировку. Например, измерьте время выполнения ISR/DPC с помощью **[xperf](/files/xperf-test-script.bat)**. Для более детального анализа используется **[Media eXperience Analyzer](https://learn.microsoft.com/en-us/windows-hardware/test/weg/delivering-a-great-media-experience)**.

- **[Mouse Tester](https://github.com/valleyofdoom/MouseTester)** - Проверьте интервал опроса, частоту работы мыши, узнайте о стабильности чувствительности.

- **[NVIDIA Reflex Analyzer](https://www.nvidia.com/en-gb/geforce/news/reflex-latency-analyzer-360hz-g-sync-monitors)** - Полезная утилита для игр с Reflex.

- **[RTSS](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/)** - В новой версии добавили полезной метрики (ищите на guru3d или других проверенных источниках бета [версию](https://www.youtube.com/watch?v=7DtEJlx-UQI)).

## [Обсуждение версий и сборок Windows](/guide/About_Versions.md)

## [Руководство по настройке Windows](/guide/Windows_Optimization.md)

## [Исследования](/guide/Explorations.md)

## [Руководство по работе с Xperf](/guide/xperf_guide.md)

## [Рекомендуемые программы и утилиты](/guide/Recommended_Programs_and_Utilities.md)

#

Благодарность вот этим классным ребятам: **[Amitxv(valleyofdoom)](https://github.com/valleyofdoom/PC-Tuning)**, **[Timecard](https://github.com/djdallmann/GamingPCSetup)**, **[Boring Boredom](https://github.com/BoringBoredom/PC-Optimization-Hub)** и другие (список будет дополняться).
Я не запрещаю использовать информацию из данного руководства, но если вы все же это делаете (не важно в каком виде, цитируете, используете в своем гайде и т.д.), то пожалуйста, оставляйте ссылки на этот гайд для продвижения (на гайд, а не на автора).
Для обращения или сотрудничества пишите в личные сообщения tg/boosty.
