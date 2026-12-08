# SonicFlame Player — Плагины

Официальный репозиторий готовых плагинов (`.sfp`) для аудиоплеера [**SonicFlame Player**](https://github.com/ramzes-s/SonicFlamePlayer).

## Доступные плагины

| Плагин | Версия | Описание | Файл плагина | Документация |
| :--- | :--- | :--- | :--- | :--- |
| **Визуализатор музыки** (`audio_visualizer`) | `1.3.1` | Визуализация спектра и ритма в нижней панели (6 режимов) | [audio_visualizer.sfp](plugins/audio_visualizer.sfp) | [audio_visualizer.md](plugins/audio_visualizer.md) |
| **Поиск дублей в библиотеке** (`duplicate_finder`) | `1.3.0` | Поиск дубликатов треков и безопасное удаление копий | [duplicate_finder.sfp](plugins/duplicate_finder.sfp) | [duplicate_finder.md](plugins/duplicate_finder.md) |
| **Объединение папок исполнителей** (`folder_merger`) | `1.0.2` | Объединение разрозненных папок одного исполнителя | [folder_merger.sfp](plugins/folder_merger.sfp) | [folder_merger.md](plugins/folder_merger.md) |
| **Статистика библиотеки** (`library_stats`) | `1.5.0` | Подробная аналитика жанров, исполнителей и прослушиваний | [library_stats.sfp](plugins/library_stats.sfp) | [library_stats.md](plugins/library_stats.md) |

## Установка и обновление
1. Скачайте нужный файл `.sfp` из папки [`plugins/`](plugins).
2. В **SonicFlame Player** откройте **Настройки → Плагины**.
3. Нажмите **Добавить плагин** (для новой установки) или **Обновить** на карточке уже установленного плагина и выберите скачанный `.sfp`.

## Для разработчиков
Подробное руководство по созданию собственных плагинов (`.sfp`), структуре манифеста, WASM/JS API и CSS-переменным тем находится в [docs/PLUGIN_DEVELOPMENT.md](docs/PLUGIN_DEVELOPMENT.md).
