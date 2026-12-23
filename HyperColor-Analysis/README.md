# Анализ HyperColor APK

## Источник и результат декодирования

- APK в репозитории: `../HyperColor-v3.apk` (отдельного `HyperColor.apk` в репозитории нет).
- SHA-256: `b3533d78d3c1bf9c292e458a5a8f197b7262a884b8536b0741abad331f059acb`.
- Манифест декодирован Apktool 2.7.0; каталог `res/` и `assets/` извлечены из APK.
- Оригинальный APK и существующие файлы проекта не изменялись.
- `classes-and-methods.txt` содержит символы и сигнатуры, полученные из DEX через smali. Это индекс, не восстановленный Java/Kotlin-код; фиктивные исходники не создавались.

## Манифест и приложение

- Package: `com.makoaddarli.hypercolor`
- Версия: `3.7.2` (version code `164`)
- Min SDK: `30`; target SDK: `35`; compile SDK: `35`
- Xposed/libxposed: `minApiVersion=101`, `targetApiVersion=102`

Объявленные компоненты:

| Компонент | Назначение |
| --- | --- |
| `SettingsActivity` | Activity запуска приложения, также принимает настройки Quick Settings tile |
| `ShortcutActivity` | Неэкспортируемый alias для `SettingsActivity` |
| `PauseTile` | Экспортируемый Quick Settings tile; защищён `BIND_QUICK_SETTINGS_TILE` |
| `PrefsProvider` | Экспортируемый provider `com.makoaddarli.hypercolor.prefs` |

Разрешения: собственное signature-разрешение `com.makoaddarli.hypercolor.permission.CONTROL`, `INTERNET`, `REQUEST_INSTALL_PACKAGES`, `POST_NOTIFICATIONS` и использование собственного `CONTROL`.

Xposed bootstrap-файлы сохранены в `META-INF/xposed/`; список целевых пакетов — в `res/values/arrays.xml` и `META-INF/xposed/scope.list`.

## Ресурсы

- Декодированный манифест: `AndroidManifest.xml`.
- Ресурсы и XML: `res/` — 21 файл, включая 13 растровых изображений, 8 XML-файлов ресурсов и локализованные строки.
- Изображения: `glass_flower.jpg`, `ic_launcher_art.png`, `logo.png`, иконки `ic_launcher` и `ic_launcher_round` для mdpi–xxxhdpi.
- В APK не обнаружены файлы шрифтов, XML-анимации (`res/anim`/`res/animator`) или XML-макеты (`res/layout`).
- `assets/xposed_init` извлечён. Доступные анимации реализованы в DEX-коде, а не отдельными XML-ресурсами.

## DEX и UI

В `classes.dex` найдено 731 класс и 4074 метода. Полный индекс имён и DEX-сигнатур — в `classes-and-methods.txt`; код методов не декомпилировался и не включён.

Группы классов:

- `com.makoaddarli.hypercolor`: 481
- `com.makoaddarli.hypercolor.cc`: 185
- `com.makoaddarli.hypercolor.telon`: 53
- `com.makoaddarli.hypercolor.xp`: 12

Jetpack Compose не обнаружен: в smali нет ссылок на `androidx.compose` или `androidx.activity.compose`. Используются Android Views — сигнатуры `SettingsActivity` строят `ScrollView`, `LinearLayout`, `TextView` и другие обычные View; XML-макетов нет.

Обнаруженные собственные классы, непосредственно наследующие Android View-классы:

- `Controls$Slider`, `Controls$Toggle`, `GlassBar`, `GlassPreview`, `IntroLogo`, `LockClockPreview`, `Marquee`, `Odometer`, `SettingsActivity$PulseDot`, `SplitTitle`, `SpringGraph`, `TabReveal$Ring`, `TapCatcher$Catcher`, `TopBlur`, `UpdateSheet$Badge`, `UpdateSheet$Particles`, `UpdateSheet$ProgressButton`
- `FeatureWheel`, `Onboarding`, `UpdateSheet`
- `LiveBackground$2`, `UpdateSheet$2`
- `cc.FluidClock$Flight`, `cc.LockClock$ClockView`, `telon.Squeeze$FrameView`

Среди классов и методов, связанных с анимациями и переходами: `AppEntrance`, `WindowAnim`, `TabReveal`, `PushMorph`, `FolderMorph`, `StackSwipe`, `Motion`, `Spring`.
