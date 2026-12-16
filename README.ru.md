# Windows Animations Plus

[EN](README.md) · **RU**

Windows Animations Plus добавляет эффекты сворачивания, восстановления, запуска, закрытия и переключения окон в Windows 11. Оригинальный мод [Windows Animations](https://windhawk.net/mods/windows-animations) написал ReDrag. FRe1ze добавил выбор цели анимации и исправил позиционирование на дополнительных мониторах.

## Установка и язык

1. Установите [Windhawk](https://windhawk.net/).
2. Скачайте [исходник мода](windows-animations.wh.cpp) через кнопку **Download raw file** на странице файла.
3. В Windhawk включите режим разработчика, откройте **Создать модификацию** и замените весь код содержимым скачанного файла. Для обновления уже созданной локальной копии откройте её в редакторе.
4. Нажмите **Compile Mod**. Затем откройте настройки мода и выберите нужные эффекты.
5. Чтобы увидеть русские подписи и описания, выберите **Русский** в общих настройках языка Windhawk. Для английского выберите **English**.

Если включён оригинальный мод из каталога, отключите его перед включением этой локальной сборки. Обе версии управляют одними и теми же оконными переходами.

## Куда направляется анимация

Откройте **Сворачивание, восстановление и запуск → Цель сворачивания и восстановления**. Настройка действует для **Genie** и **Windows 10**.

| Режим | Как выбирается цель |
| --- | --- |
| Кнопка на панели задач | Используется кнопка приложения. Это настройка по умолчанию. |
| Адаптивный режим | Сначала проверяется кнопка на панели задач, затем подходящий видимый значок в трее. |
| Приоритет значка в трее | Сначала проверяется подходящий видимый значок в трее, затем кнопка на панели задач. |

Если подходящая цель отсутствует, используется запасная точка на панели задач. Для восстановления направление анимации меняется на обратное. Фактическое скрытие окна в трей определяется самим приложением. Для анимации скрытия включите **Закрытие → Анимировать скрытие окна в трей**.

## Совместимость

- Некоторые защищённые приложения, окна Microsoft Store и компоненты оболочки используют системные переходы.
- Окна MMC, включая «Службы», «Планировщик заданий» и «Просмотр событий», используют переходы Windows.
- Для закрытия Excel мод захватывает видимую область окна. Если её нельзя безопасно захватить, срабатывает штатный переход. При наличии другой открытой книги Excel может закончить закрытие, пока эффект ещё проигрывается.
- Анимация запуска выключена по умолчанию. Анимации показа рабочего стола можно передать Windows через **Оптимизировать показ рабочего стола**.

## Галерея анимаций

### Закрытие · 6 эффектов

| Эффект | Пример |
| --- | --- |
| **Square Shatter** | ![Square Shatter](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/a7e46c466c7b88552d5d92cad113b652fbd3f10e/shatter_close.gif) |
| **Thanos Snap** | ![Thanos Snap](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/0e0508083d6c3108b2b3da8c5f0140f01cd21e37/close_preview.gif) |
| **Perlin Dissolve** | ![Perlin Dissolve](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/a7e46c466c7b88552d5d92cad113b652fbd3f10e/perlin_close.gif) |
| **Cyber Glitch** | ![Cyber Glitch](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/b96dea88ab53f4b781e472d3683f645f4e368f8e/cyber_glitch.gif) |
| **Retro TV Off** | ![Retro TV Off](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/b96dea88ab53f4b781e472d3683f645f4e368f8e/tv_retro.gif) |
| **Pixel Melt** | ![Pixel Melt](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/b96dea88ab53f4b781e472d3683f645f4e368f8e/pixel_melt.gif) |

### Сворачивание, восстановление и запуск · 8 эффектов

| Эффект | Пример |
| --- | --- |
| **Genie** | ![Genie](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/a7e46c466c7b88552d5d92cad113b652fbd3f10e/genie_preview.gif) |
| **Windows 10** | — |
| **Ink Splash** | ![Ink Splash](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/ff3a17e818f2d08e43ee4f79059b4ccb3c663cb0/ink_splash.gif) |
| **Scorch** | ![Scorch](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/b96dea88ab53f4b781e472d3683f645f4e368f8e/scorch.gif) |
| **Splinter** | ![Splinter](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/b96dea88ab53f4b781e472d3683f645f4e368f8e/splinter.gif) |
| **Mirage** | ![Mirage](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/b96dea88ab53f4b781e472d3683f645f4e368f8e/mirage.gif) |
| **Stipple** | ![Stipple](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/b96dea88ab53f4b781e472d3683f645f4e368f8e/stipple.gif) |
| **Swell** | ![Swell](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/b96dea88ab53f4b781e472d3683f645f4e368f8e/swell.gif) |

### Переключение через Alt+Tab

| Вид | Пример |
| --- | --- |
| До | ![Alt+Tab до установки](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/ba4e9efd647c954eb619ec2181d5435a80af7b15/switch_before.gif) |
| После | ![Alt+Tab с модом](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/ba4e9efd647c954eb619ec2181d5435a80af7b15/switch_after.gif) |

В совместимых версиях Simple Window Switcher эффект также срабатывает при подтверждении выбора с клавиатуры или тачпада. Отмена выбора оставляет текущее окно. Для свёрнутого окна запускается эффект восстановления. Если восстановление нельзя передать потоку интерфейса целевого окна, используется штатный путь переключателя.

## Как работает отрисовка

Переключатели ускорения разрешают использовать GPU там, где он подходит. При отключении ускорения соответствующая группа эффектов использует CPU.

| Анимация | Рендерер | Причина |
| --- | --- | --- |
| Обычное сворачивание | CPU и многослойное окно | Меньше накладных расходов и мерцания при передаче состояния панели задач. |
| Обычное восстановление | D3D11 и DirectComposition в совместимых условиях | Прямой вывод снижает затраты на синхронизацию. Для показа рабочего стола действует отдельная настройка. |
| Запуск приложения | Прогретый D3D11 и DirectComposition либо CPU | Резервный CPU позволяет отрисовать эффект без ожидания холодного запуска GPU. |
| Закрытие через Thanos или Perlin, частицы 1 пиксель, окно от 1,5 млн пикселей | D3D11 и многослойное окно | При высокой плотности частиц ускорение может окупить синхронизацию. |
| Другие сценарии закрытия | CPU и многослойное окно | При меньшей нагрузке обычно ниже стоимость кадра. |
| Alt+Tab | Миниатюра DWM | Этот эффект работает независимо от двух переключателей ускорения. |

Тестовый вариант с принудительным GPU ускорял восстановление, но замедлял обычное сворачивание и закрытие. Прототип сворачивания через DirectComposition иногда мерцал при переключении состояния панели задач. Эти наблюдения определили правила выбора рендерера.

### Результаты замеров ReDrag

Время в таблице измерено в потоке анимации, в миллисекундах на кадр. Меньше — лучше. Покрытие показывает долю выведенных кадров от числа возможных обновлений дисплея за время анимации. Это результаты оригинального мода на тестовой системе ReDrag.

| Сценарий | CPU 1.2.0 | Оптимизированный CPU | Прототип с принудительным GPU | Покрытие 1.2/CPU/GPU |
| --- | ---: | ---: | ---: | ---: |
| Сворачивание с панели, 8 эффектов | 1,29 | 1,30 | 3,71 | 100%/100%/100% |
| Восстановление с панели, 8 эффектов | 1,35 | 1,39 | 0,45 | 100%/100%/100% |
| Обычное закрытие, 5 пикселей, 6 эффектов | 1,97 | 1,95 | 4,78 | 100%/100%/100% |
| Плотное полноэкранное закрытие, 1 пиксель, 3 эффекта | 16,28 | 9,97 | 9,19 | 29%/60%/57% |

[Методика замеров на русском](BENCHMARKS.ru.md) · [Полный отчёт ReDrag на английском](https://github.com/redrag2105/windhawk-windows-animations-preview/blob/windows-animations-v1.3.0/windows-animations-1.3.0-benchmarks.md)

## Авторы и лицензия

- ReDrag — оригинальный мод и демонстрации. [Страница автора](https://github.com/redrag2105)
- FRe1ze — режимы выбора цели, поправки для дополнительных мониторов и русская локализация.
- Abdullah Masood — эффект Classic Genie из [macOS Minimize Animation](https://windhawk.net/mods/macos-minimize-animation).

Исходник распространяется по [лицензии MIT](LICENSE).

## Поддержка

- FRe1ze — [DonationAlerts](https://www.donationalerts.com/r/ggcmrfreeze)
- ReDrag, автор оригинального мода — [Ko-fi](https://ko-fi.com/redrag2105)
