# Руководство по сборке LSDPACK-KIT — ROM со своими картинками

---

## 1. ЧТО ДЕЛАЕТ ЭТОТ ПРОЕКТ

LSDPACK-KIT берёт твои песни из LSDJ, объединяет их с изображениями (обложки треков, меню, сплэш-экран) и упаковывает всё в один Game Boy ROM-файл (.gb). На реальном железе или в эмуляторе ты запускаешь картридж, видишь сплэш, потом меню с обложками треков и можешь выбрать песню.

---

## 2. ЧТО НУЖНО УСТАНОВИТЬ

### 2.1 Обязательные инструменты

| Инструмент | Зачем | Где взять |
|------------|-------|-----------|
| **WSL** (Windows Subsystem for Linux) или Linux/macOS | Нужна unix-среда, Makefile не работает нативно в cmd/PowerShell | https://learn.microsoft.com/ru-ru/windows/wsl/install |
| **RGBDS 0.5.1+** | Компилятор ассемблера для Game Boy | https://rgbds.gbdev.io/install |
| **make** | Система сборки | `sudo apt install make` (в WSL/Linux) |
| **Python 3** | Сжатие ресурсов (pb16, pb8) | `sudo apt install python3` |
| **CMake 3.18+** | Сборка lsdpack (только первый раз) | `sudo apt install cmake` |
| **C++ компилятор (g++)** | Сборка lsdpack (только первый раз) | `sudo apt install g++` |
| **Git** | Клонирование репозитория с подмодулями | `sudo apt install git` |

### 2.2 Установка всего за одну команду (Debian/Ubuntu/WSL)

```bash
sudo apt update && sudo apt install -y make python3 cmake g++ git rgbds
```

> Если rgbds не находится через apt — установи вручную:
> ```bash
> # Последний релиз с GitHub
> wget https://github.com/gbdev/rgbds/releases/latest/download/rgbds-linux-x86_64.tar.gz
> tar -xzf rgbds-linux-x86_64.tar.gz
> sudo mv rgbasm rgblink rgbfix rgbgfx /usr/local/bin/
> ```

---

## 3. ПОЛУЧЕНИЕ ИСХОДНИКОВ

### 3.1 Клонирование (если ещё не клонировано)

```bash
git clone --recursive https://github.com/<автор>/lsdpack-kit.git
cd lsdpack-kit
```

Флаг `--recursive` обязателен — он скачивает подмодули:
- `src/include/hardware.inc/`
- `src/include/rgbds-structs/`
- `src/tools/lsdpack/`

### 3.2 Если репозиторий уже скачан (ZIP или без --recursive)

```bash
git submodule update --init
```

### 3.3 Проверь, что папки не пустые

```bash
ls src/include/hardware.inc/
ls src/include/rgbds-structs/
ls src/tools/lsdpack/
```

Если папки пусты — повтори `git submodule update --init`.

---

## 4. ПОДГОТОВКА СВОИХ ФАЙЛОВ

Все ресурсы кладутся в папку **`src/res/`**

### 4.1 LSDJ ROM и сохранение (.sav)

- Положи файл своего LSDJ ROM в `src/res/`, например `src/res/lsdj.gb`
- Файл сохранения с треками — `src/res/lsdj.sav` (уже лежит в проекте)

> Треки экспортируются автоматически из .sav при сборке через lsdpack.

### 4.2 Требования к изображениям

Все изображения должны быть в формате **PNG**.

| Изображение | Размер | Описание |
|-------------|--------|----------|
| **Обложки треков** (song1.png, song2.png ...) | 160×144 px | По одному файлу на каждый трек |
| **Меню** (menu.png) | 160×144 px | Экран выбора трека |
| **Сплэш** (splash.png) | 160×144 px | Заставка при запуске |
| **Курсор** (cursor.png) | Ширина 8 px, высота кратна 16 px | Курсор на экране меню |

**Требования к цвету изображений:**
- Оптимально: **индексированный PNG** (indexed color) с максимум 4 цветами (Game Boy — 2 бита на пиксель)
- Допустимо: обычный RGB PNG — RGBGFX сам преобразует, более светлые цвета → меньший индекс
- Курсор: строго **3 цвета** + прозрачность (цвет с индексом 0 считается прозрачным)

**Рекомендуемый способ подготовки PNG:**
- Открой изображение в Aseprite / GIMP / Photoshop
- Сконвертируй в режим **Indexed** с 4 цветами (оттенки серого: белый, светло-серый, тёмно-серый, чёрный)
- Экспортируй как PNG

### 4.3 Как конвертировать существующие картинки (пример в GIMP)

1. Открой картинку в GIMP
2. `Изображение → Масштабировать` → 160×144 пикселей
3. `Изображение → Режим → Индексированный` → 4 цвета, без сглаживания
4. `Файл → Экспортировать как` → сохрани как `.png`

---

## 5. НАСТРОЙКА КОНФИГУРАЦИИ

### 5.1 Файл `kit_config.inc` — настройки ассемблера

Открой файл `kit_config.inc` в текстовом редакторе и измени:

```asm
; Список обложек для каждого трека (имена PNG файлов из src/res, без расширения)
; Количество элементов = количество треков в ROM
def SONG_COVER_LIST equs "song1, song2, song3, song4"

; Сплэш-экран при запуске
def SPLASH_IMAGE equs "splash"   ; → src/res/splash.png

; Изображение меню
def MENU_IMAGE equs "menu"       ; → src/res/menu.png

; Позиции курсора для каждого трека на экране меню (X и Y в пикселях)
def MENU_SONG_X_POSITIONS equs "9, 9, 9,  96"
def MENU_SONG_Y_POSITIONS equs "57, 79, 102, 120"

; Изображение курсора
def CURSOR_IMAGE equs "cursor"   ; → src/res/cursor.png
def CURSOR_IMAGE_WIDTH = 16
def CURSOR_IMAGE_HEIGHT = 16

; Точка прицеливания курсора (можно быть отрицательной)
def CURSOR_TARGET_X = 16
def CURSOR_TARGET_Y = 7

; Палитра для спрайтов: 0 = белый, 3 = чёрный
def SPRITE_PALETTE_INDEX_1 = 0
def SPRITE_PALETTE_INDEX_2 = 3
def SPRITE_PALETTE_INDEX_3 = 3
```

**Важно:** количество элементов в `SONG_COVER_LIST` должно строго совпадать с количеством треков в .sav файле.

### 5.2 Файл `kit_config.mk` — настройки сборки

```makefile
# Название ROM (до 11 символов ASCII, отображается в эмуляторах)
TITLE := LSDPACK

# Имя выходного файла (результат будет bin/lsdpack.gb)
ROMNAME := lsdpack
ROMEXT  := gb

# Путь к LSDJ ROM файлу
LSDJ_ROMS := src/res/lsdj.gb
```

---

## 6. СБОРКА ROM

### 6.1 Первая сборка (компилирует lsdpack тоже)

```bash
cd /путь/к/lsdpack-kit
make
```

При первом запуске CMake скомпилирует `lsdpack` — это займёт минуту-другую.

### 6.2 Последующие сборки

```bash
make
```

### 6.3 Пересборка с нуля

```bash
make rebuild
```

### 6.4 Очистка временных файлов

```bash
make clean
```

Удаляет папки `bin/`, `obj/`, `dep/`, `res/` (сгенерированные ресурсы), **но не трогает** `src/res/` с твоими исходниками.

### 6.5 Полная очистка (включая скомпилированный lsdpack)

```bash
make full-clean
```

---

## 7. РЕЗУЛЬТАТ СБОРКИ

Готовый ROM-файл находится в:

```
bin/lsdpack.gb
```

Также создаются вспомогательные файлы:
- `bin/lsdpack.sym` — таблица символов (для отладки)
- `bin/lsdpack.map` — карта памяти

---

## 8. ТЕСТИРОВАНИЕ

### 8.1 В эмуляторе

Рекомендуемые эмуляторы:
- **[bgb](https://bgb.bircd.org/)** (Windows) — лучший для разработки, точная эмуляция, отладчик
- **[Emulicious](https://emulicious.net/)** (Java, кросс-платформенный)
- **[SameBoy](https://sameboy.github.io/)** (macOS/Windows/Linux)

Просто открой `bin/lsdpack.gb` в любом из них.

### 8.2 На реальном железе

Запиши ROM на картридж через:
- **[GB Operator](https://www.epilogue.co/product/gb-operator)** (Epilogue)
- **[GBxCart RW](https://www.gbxcart.com/)** — поддерживает флэш-картриджи (EverDrive GB, Everdrive GB X5 и др.)
- **Флэшкартридж**: скопируй `lsdpack.gb` на карту памяти EverDrive GB / BennVenn / аналогичный

---

## 9. ТИПИЧНЫЕ ОШИБКИ И ИХ РЕШЕНИЯ

| Ошибка | Причина | Решение |
|--------|---------|---------|
| `hardware.inc/hardware.inc not found` | Не инициализированы подмодули | `git submodule update --init` |
| `rgbasm: command not found` | RGBDS не установлен / не в PATH | Установи RGBDS, проверь `echo $PATH` |
| `cmake: command not found` | CMake не установлен | `sudo apt install cmake` |
| `python3: command not found` | Python не установлен | `sudo apt install python3` |
| Ошибка при конвертации PNG | Неправильный формат изображения | Убедись, что PNG, проверь размер и цветовой режим |
| Неверное число треков | `SONG_COVER_LIST` не совпадает с .sav | Синхронизируй список обложек и треки в LSDJ |
| `make clean` не помогает | Устаревшие зависимости | Удали `dep/` вручную, потом `make` |
| Кривые цвета на экране | PNG не индексированный / >4 цветов | Конвертируй в indexed 4 цвета в GIMP/Aseprite |

---

## 10. СТРУКТУРА ПРОЕКТА

```
lsdpack-kit/
├── Makefile              — система сборки
├── kit_config.mk         — ← РЕДАКТИРУЙ: название ROM, путь к LSDJ, имя файла
├── kit_config.inc        — ← РЕДАКТИРУЙ: обложки, меню, курсор, позиции
├── code_config.mk        — настройки компилятора (обычно не трогать)
├── src/
│   ├── res/              — ← СЮДА КЛАДЁШЬ СВОИ ФАЙЛЫ
│   │   ├── lsdj.gb       — LSDJ ROM (добавь сам)
│   │   ├── lsdj.sav      — LSDJ сохранение с треками
│   │   ├── song1.png     — обложка трека 1
│   │   ├── song2.png     — обложка трека 2
│   │   ├── song3.png     — обложка трека 3
│   │   ├── song4.png     — обложка трека 4
│   │   ├── menu.png      — экран меню
│   │   ├── splash.png    — заставка при старте
│   │   └── cursor.png    — курсор меню
│   ├── tools/
│   │   ├── pb16.py       — компрессор ресурсов
│   │   ├── pb8.py        — компрессор ресурсов
│   │   └── lsdpack/      — исходники lsdpack (подмодуль git)
│   └── include/
│       ├── hardware.inc/ — аппаратные константы GB (подмодуль git)
│       └── rgbds-structs/— библиотека структур (подмодуль git)
└── bin/
    └── lsdpack.gb        — ← ГОТОВЫЙ ROM (создаётся после make)
```

---

## 11. БЫСТРЫЙ СТАРТ — ЧЕКЛИСТ

- [ ] Установлены: WSL/Linux, make, python3, cmake, g++, RGBDS
- [ ] Репозиторий клонирован с `--recursive` (или `git submodule update --init`)
- [ ] Положен LSDJ ROM → `src/res/lsdj.gb`
- [ ] Положен LSDJ .sav с треками → `src/res/lsdj.sav`
- [ ] Подготовлены PNG обложки (160×144) → `src/res/song1.png`, `song2.png` и т.д.
- [ ] Подготовлено PNG меню (160×144) → `src/res/menu.png`
- [ ] Подготовлен PNG сплэш (160×144) → `src/res/splash.png`
- [ ] Подготовлен PNG курсора (8×16 или 8×32 и т.д.) → `src/res/cursor.png`
- [ ] В `kit_config.inc` прописаны имена файлов обложек и позиции курсора
- [ ] В `kit_config.mk` прописаны название ROM и путь к LSDJ ROM
- [ ] Запущено `make` в папке проекта
- [ ] ROM забран из `bin/lsdpack.gb`

