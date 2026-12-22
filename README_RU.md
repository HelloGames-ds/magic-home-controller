<div align="center">

# Magic Home Controller

🌐 **Доступно на:** [🇬🇧 English](README.md) | 🇷🇺 **Русский**

</div>

<p align="center">
  <img width="128" height="128" alt="Иконка Magic Home Controller" src="icon.ico" />
</p>

---

## Возможности

- Нативное приложение на Qt 6 для Windows и Linux (установщик/portable для Windows, tar.gz для Linux)
- Поиск устройств по Wi-Fi (UDP) и управление по TCP (протокол Magic Home, порт 5577) с автопереподключением
- HSV-колесо, яркость, плавные переходы и редактируемая палитра из двух–четырёх цветов
- Ambilight: захват экрана с выбором монитора, области и бэкенда (WGC, DXGI, GDI) с автопереключением
- 11 эффектов и 13 областей захвата, включая сетки и пользовательский прямоугольник
- Системный трей, окно быстрых настроек и диагностический журнал
- Сохранение настроек и необязательный автозапуск Windows

### Два редактора области захвата

- **Простой** — готовые области и общие ползунки.
- **Расширенный** — свои слои: прямоугольник, перемещение и рука, список слоёв, история действий.

### Слои Ambilight

В расширенной вкладке область захвата собирается из слоёв. У каждого слоя свои области,
собственные вырезы и свои настройки: **доля** (вес), **яркость**, **насыщенность**,
**сглаживание** и **кривые RGB/R/G/B** с гистограммой.

Внизу панели показываются два цвета:

- **слева** — цвет выбранного слоя сам по себе;
- **справа** — цвет, который получит лента: все включённые слои смешаны по их доле.

Кривые применяются по каналам после яркости и насыщенности и до смешивания слоёв —
так же, как Photoshop применяет свои слои коррекции. Точки кривой сохраняются вместе со
слоем и переживают перезапуск.

Точки кривой добавляются кликом, перетаскиваются и удаляются правой кнопкой;
крайние точки удалить нельзя — без них кривая не определена.

### Эффекты

| Эффект | Описание |
| :- | :- |
| **Static** | Сплошной цвет — Цвет 1 палитры |
| **Breath** | Плавное затухание и проявление Цвета 1 |
| **Rainbow (HSV)** | Полный HSV-цикл (палитра не используется) |
| **Gradient** | Плавный переход между Цветом 1 и Цветом 2 палитры |
| **Strobe** | Быстрые вспышки Цвета 1 (вкл/выкл) |
| **Pulse** | Затухающий импульс Цвета 1 |
| **Wave** | Волна по всей палитре (ease-in-out) |
| **Fire** | Случайные вспышки цветов палитры — имитация огня |
| **Random flashes** | Случайный цвет палитры, смена ~4 раза в секунду |
| **Chase** | Быстрое круговое перебирание цветов палитры |
| **Color cycle** | Плавный циклический перебор всех цветов палитры |

---

## Скриншоты

<table align="center">
  <tr>
    <td valign="top"><img src="screenshots/ru/main_screen_ru.png" width="280" alt="Главный экран"></td>
    <td valign="top"><img src="screenshots/ru/effects_ru.png" width="280" alt="Эффекты"></td>
    <td valign="top"><img src="screenshots/ru/settings_ru.png" width="280" alt="Настройки"></td>
  </tr>
</table>

<table align="center">
  <tr>
    <td valign="top"><img src="screenshots/ru/ambi_main_ru.png" width="280" alt="Ambilight"></td>
    <td valign="top"><img src="screenshots/ru/ambi_edit_easy_ru.png" width="580" alt="Редактор Ambilight, простой режим"></td>
  </tr>
  <tr>
    <td valign="top"></td>
    <td valign="top"><img src="screenshots/ru/ambi_edit_advanced_ru.png" width="580" alt="Редактор Ambilight, расширенный режим"></td>
  </tr>
</table>

<p align="center">
  <img src="screenshots/ru/tray_rgb_ru.png" height="280" alt="Трей">
  <img src="screenshots/ru/tray_ru.png" height="280" alt="Выбор цвета из трея">
</p>

---

## Установка

### Windows

1. Зайдите на страницу [**Releases**](https://github.com/HelloGames-ds/magic-home-controller/releases/latest).
2. [**Скачайте последнюю версию**](https://github.com/HelloGames-ds/magic-home-controller/releases/latest) — установщик `Magic-Home-Controller-Setup-<версия>-x64.exe`.
3. Запустите установщик и подтвердите запрос UAC.
4. Запустите **Magic Home Controller** из меню «Пуск» или с ярлыка на рабочем столе.

Установщик (~38 МБ) включает библиотеки Qt и MSVC Runtime — ничего устанавливать отдельно не нужно. По умолчанию программа ставится в `C:\Program Files\Magic Home Controller`.

### Linux

1. Скачайте `Magic-Home-Controller-<версия>-linux-x64.tar.gz` со страницы [**Releases**](https://github.com/HelloGames-ds/magic-home-controller/releases/latest).
2. Распакуйте в любой каталог:
   ```bash
   mkdir magic-home-controller && tar -xzf Magic-Home-Controller-<версия>-linux-x64.tar.gz -C magic-home-controller
   ```
3. Установите системные библиотеки через пакетный менеджер вашего дистрибутива. Qt уже входит в архив, но нужны системные библиотеки X11/XCB, OpenGL, fontconfig и D-Bus. Для сборки требуется glibc 2.39 или новее (Ubuntu 24.04+, Debian 13+, Fedora 40+, Arch Linux, openSUSE Tumbleweed).

   Debian / Ubuntu:
   ```bash
   sudo apt-get install -y libgl1 libegl1 libxkbcommon0 libxkbcommon-x11-0 libfontconfig1 libdbus-1-3 libxcb-cursor0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-render-util0 libxcb-shape0 libxcb-xfixes0 libxcb-xinerama0 libxcb-xkb1 libxcb-randr0 libxcb-render0 libxcb-shm0 libxcb-sync1
   ```

   Fedora:
   ```bash
   sudo dnf install -y mesa-libGL mesa-libEGL libxkbcommon libxkbcommon-x11 fontconfig dbus-libs xcb-util-cursor xcb-util-wm xcb-util-image xcb-util-keysyms xcb-util-renderutil libxcb
   ```

   Arch Linux:
   ```bash
   sudo pacman -S --needed mesa libxkbcommon libxkbcommon-x11 fontconfig dbus xcb-util-cursor xcb-util-wm xcb-util-image xcb-util-keysyms xcb-util-renderutil libxcb
   ```

   openSUSE:
   ```bash
   sudo zypper install -y libGL1 libEGL1 libxkbcommon0 libxkbcommon-x11-0 libfontconfig1 libdbus-1-3 libxcb-cursor0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-render-util0 libxcb-shape0 libxcb-xfixes0 libxcb-xinerama0 libxcb-xkb1 libxcb-randr0 libxcb-render0 libxcb-shm0 libxcb-sync1
   ```
4. Запустите `./Magic-Home-Controller`.

Имена пакетов могут немного отличаться в разных версиях дистрибутивов. Для значка в трее нужна поддержка StatusNotifier/AppIndicator (например, `gnome-shell-extension-appindicator` в GNOME или поддержка `libappindicator` в KDE/XFCE).

#### Пакет для Arch Linux

Пользователи Arch могут установить нативный пакет со страницы [**Releases**](https://github.com/HelloGames-ds/magic-home-controller/releases/latest) вместо tar.gz:

```bash
sudo pacman -U magic-home-controller-<версия>-1-x86_64.pkg.tar.zst
```

Пакет использует системный Qt 6 из репозиториев Arch и устанавливает `/usr/bin/magic-home-controller`, ярлык `.desktop` и иконку приложения. Сборка из PKGBUILD в этом репозитории:

```bash
cd packaging/arch && makepkg -si
```

При подготовке новой версии обновите `pkgver`, пересчитайте `sha256sums` командой `updpkgsums` и перегенерируйте `.SRCINFO` командой `makepkg --printsrcinfo > .SRCINFO`.

Ограничения Linux-версии:

- Бэкенды Ambilight DXGI, WGC и GDI работают только в Windows. В Linux Ambilight использует захват экрана средствами Qt (`QScreen::grabWindow`): он работает в X11/XWayland; в чистом Wayland композитор может запретить захват экрана.
- Автозапуск через реестр Windows недоступен — добавьте бинарник в автозапуск окружения рабочего стола вручную.
- Установщик Windows, `crash.log` и пути `%APPDATA%` неприменимы; настройки и журнал лежат в `~/.local/share/Magic Home Controller` (или `$XDG_DATA_HOME/Magic Home Controller`).

---

## Первое подключение

Компьютер и контроллер должны быть в одной сети. IP можно ввести вручную на вкладке **Настройки** или найти автоматически:

1. Вкладка **Настройки** → **Найти Magic Home устройства**.
2. Выберите контроллер из списка и нажмите **Использовать выбранное** — IP подставится автоматически.

При временном разрыве приложение само переподключается и восстанавливает последний цвет/паттерн.

---

## Сборка из исходного кода

### Windows

Необходимые инструменты (для Windows, MSVC x64, C++17):

- [Visual Studio](https://visualstudio.microsoft.com/) — workload «Разработка классических приложений на C++»
- [CMake](https://cmake.org/download/)
- [Ninja](https://ninja-build.org/)
- [Qt 6.8](https://www.qt.io/download-qt-installer) — модули Widgets и Network
- [Inno Setup 6](https://jrsoftware.org/isinfo.php) — только для сборки установщика
- Заголовки C++/WinRT (в каталоге `vendor/winrt`)

Сборка переносимой Release-версии:

```bat
build-release.cmd
```

Результат появится в `dist-cpp\`.

Сборка установщика:

```bat
build-installer.cmd
```

Готовый установщик:

```text
installer-output\Magic-Home-Controller-Setup-<версия>-x64.exe
```

### Linux

Необходимые инструменты (C++17):

- CMake 3.21+ и Ninja
- Компилятор с поддержкой C++17 (GCC 11+ или Clang 14+)
- Qt 6.8 или новее с модулями Widgets и Network (официальный Qt Online Installer, `aqtinstall` или дистрибутив с Qt 6.8+)
- Заголовки XCB/OpenGL

Установите зависимости для сборки через пакетный менеджер вашего дистрибутива. Команды ниже ставят и Qt 6 из репозиториев дистрибутива; если его версия старше 6.8, установите Qt 6.8+ отдельно (например, `pip install aqtinstall && aqt install-qt linux desktop 6.8.3 linux_gcc_64 -m qtbase`) и укажите путь к нему в `-DCMAKE_PREFIX_PATH`.

Debian / Ubuntu:
```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake ninja-build qt6-base-dev libgl1-mesa-dev libxkbcommon-dev libxkbcommon-x11-dev libxcb-cursor-dev libxcb-icccm4-dev libxcb-image0-dev libxcb-keysyms1-dev libxcb-render-util0-dev libxcb-shape0-dev libxcb-xfixes0-dev libxcb-xinerama0-dev libxcb-xkb-dev libxcb-randr0-dev libxcb-render0-dev libxcb-shm0-dev libxcb-sync1-dev libfontconfig1-dev libdbus-1-dev
```

Fedora:
```bash
sudo dnf install -y gcc-c++ cmake ninja-build qt6-qtbase-devel mesa-libGL-devel libxkbcommon-devel libxkbcommon-x11-devel xcb-util-cursor-devel xcb-util-wm-devel xcb-util-image-devel xcb-util-keysyms-devel xcb-util-renderutil-devel libxcb-devel fontconfig-devel dbus-devel
```

Arch Linux:
```bash
sudo pacman -S --needed base-devel cmake ninja qt6-base mesa libxkbcommon libxkbcommon-x11 xcb-util-cursor xcb-util-wm xcb-util-image xcb-util-keysyms xcb-util-renderutil libxcb fontconfig dbus
```

openSUSE:
```bash
sudo zypper install -y gcc-c++ cmake ninja qt6-base-devel Mesa-libGL-devel libxkbcommon-devel libxkbcommon-x11-devel xcb-util-cursor-devel xcb-util-wm-devel xcb-util-image-devel xcb-util-keysyms-devel xcb-util-renderutil-devel libxcb-devel fontconfig-devel dbus-1-devel
```

Затем настройка, сборка, развёртывание и запуск:

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH="$HOME/Qt/6.8.3/gcc_64"
cmake --build build --parallel
cmake --install build --prefix "$PWD/package"
./package/Magic-Home-Controller
```

`cmake --install` запускает скрипт развёртывания Qt (`qt_generate_deploy_app_script`), поэтому в `package/` окажется бинарник вместе с библиотеками и плагинами Qt. Сборка архива для релиза:

```bash
tar -C package -czf Magic-Home-Controller-1.2.4-linux-x64.tar.gz .
```

Workflow GitHub Actions (`.github/workflows/linux-build.yml`) делает то же самое на `ubuntu-24.04` с Qt 6.8.3: собирает, проверяет запуск в `QT_QPA_PLATFORM=offscreen`, добавляет provenance-attestation к архиву и прикрепляет его к GitHub-релизу при пуше тега `v*`.

---

## Настройки и журнал

Настройки и журналы хранятся отдельно для каждого пользователя, вне каталога установки.

### Windows

`%APPDATA%\Magic Home Controller`:

- `config.ini` — настройки
- `last.log` — диагностический журнал
- `crash.log` — отчёты о падениях со стеком вызовов (создаётся только при падении)

### Linux

`$XDG_DATA_HOME/Magic Home Controller` (по умолчанию `~/.local/share/Magic Home Controller`):

- `config.ini` — настройки
- `last.log` — диагностический журнал

---

## Лицензия

MIT License. См. [LICENSE](LICENSE).
