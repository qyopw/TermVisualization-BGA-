## Разработка на macOS (Visual Studio Code)

Установите Xcode Command Line Tools, Homebrew и расширение C/C++ для VS Code.
В терминале установите SDL2 и CMake:

```bash
xcode-select --install
brew install cmake sdl2
```

Из терминала VS Code, открытого в корне проекта, соберите и запустите:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/bga_visualizer --no-can
# For sensors that transmit temperature bytes most-significant first:
./build/bga_visualizer --can-byte-order big
```

## Разработка на Windows (Visual Studio Code)

### Предварительные требования

Установите следующее ПО:

1. **Visual Studio 2022 Community** (или Visual Studio Build Tools) с нагрузкой
   **Разработка классических приложений на C++** (*Desktop development with C++*).
   Это даст компилятор MSVC, линковщик и генератор CMake для Visual Studio.
2. **CMake** (https://cmake.org/download/) — добавьте `cmake.exe` в PATH.
3. **Git** (https://git-scm.com/download/win) — добавьте `git.exe` в PATH.
4. **VS Code** с расширением **C/C++** (опционально).

### Установка SDL2 через vcpkg

Откройте PowerShell и выполните:

```powershell
git clone https://github.com/microsoft/vcpkg "$env:USERPROFILE/vcpkg"
& "$env:USERPROFILE/vcpkg/bootstrap-vcpkg.bat"
& "$env:USERPROFILE/vcpkg/vcpkg.exe" install sdl2:x64-windows
```

### Сборка приложения

Из корня проекта выполните настройку и сборку через CMake:

```powershell
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE="$env:USERPROFILE/vcpkg/scripts/buildsystems/vcpkg.cmake" -A x64
cmake --build build --config Release
```

Ключ `-A x64` явно указывает 64-битную сборку (совместимую с `sdl2:x64-windows`).

### Запуск приложения

Запустите собранный исполняемый файл с отключённым CAN-приёмом (SocketCAN доступен
только в Linux-сборке):

```powershell
.\build\Release\bga_visualizer.exe --no-can
```

### Важно: SDL2.dll

Для запуска `bga_visualizer.exe` рядом с ним должен находиться `SDL2.dll`.
Скопируйте его из каталога установки vcpkg:

```powershell
Copy-Item "$env:USERPROFILE\vcpkg\installed\x64-windows\bin\SDL2.dll" ".\build\Release\SDL2.dll"
```

Если вы запускаете программу из другой рабочей директории, убедитесь, что
`SDL2.dll` доступна в PATH или лежит рядом с `.exe`.

### Параметры командной строки

```
bga_visualizer.exe [model.stl] [sensors.csv] [--can-interface NAME] [--can-byte-order little|big] [--no-can]
```

Без аргументов используются встроенные в исполняемый файл модель и список датчиков.
На Windows всегда запускайте с `--no-can`.

### Файл конфигурации `config.txt`

В корне проекта находится файл `config.txt`, в котором хранятся настройки
приложения. Программа загружает его при запуске и сохраняет при закрытии.

Формат файла:

```
# 1. Параметры запуска программы
no-can=1
can-ids=0x3C0
temperature-step=0.001

# 2. Углы просмотра для кнопки "AUTO PERSPECTIVE" (в градусах)
auto-perspective-heading=70.0
auto-perspective-pitch=-44.5
auto-perspective-distance=18.0

# 3. Начальные значения ползунков (0.0 .. 0.95)
model-transparency=0.0
model-z-offset=0.0

# 4. Список выключенных kernel (номера от 0 до 34, через запятую)
disabled-kernels=
```

- `no-can=1` отключает CAN, `no-can=0` включает его. Аргумент `--no-can`
  имеет приоритет над настройками файла; `--forced-can` включает CAN.
- `can-ids` — список от 1 до 10 стандартных CAN-ID в диапазоне `0x000–0x7FF`,
  разделённых запятыми. Указывайте значения в десятичной форме или с префиксом
  `0x`; по умолчанию используется `can-ids=0x3C0`. Пример: `can-ids=0x3C0,0x3C1`.
  Некорректный список целиком игнорируется, и используется `0x3C0`.
- `temperature-step` — множитель значения модуля температуры в градусах Цельсия.
  Допустимы только `1`, `0.1`, `0.01` и `0.001`; значение по умолчанию — `0.01`.
  Например, сырое значение `0x0064` при шаге `0.001` означает `0.100 °C`,
  а при шаге `0.1` — `10 °C`. При шаге `0.001` диапазон равен от `−32.767 °C`
  до `+32.767 °C`.
- `auto-perspective-*` — углы и расстояние, которые применяются при нажатии
  кнопки **AUTO PERSPECTIVE**.
- `model-transparency` и `model-z-offset` — начальные значения ползунков
  прозрачности модели и смещения по оси Z.
- `disabled-kernels` — список номеров kernel (от 0 до 34), которые должны быть
  скрыты при запуске. Например, `disabled-kernels=1,5,7` скроет kernel 1, 5 и 7.
  При закрытии программы список обновляется из текущего состояния интерфейса.

### Пересборка после изменений

После изменения исходников или файлов в `data/` можно пересобрать проект
вручную двумя командами CMake (настройку и сборку), либо использовать
готовый скрипт `rebuild.ps1`, который делает всё автоматически:

```powershell
.\rebuild.ps1
```

Скрипт:

1. Закрывает запущенный экземпляр `bga_visualizer.exe` (если есть),
2. Выполняет конфигурацию CMake с vcpkg toolchain-файлом,
3. Собирает проект в режиме Release,
4. Копирует `SDL2.dll` из vcpkg рядом с исполняемым файлом.

Скрипт `rebuild.sh` предназначен только для Linux.