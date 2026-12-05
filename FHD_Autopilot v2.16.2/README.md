# FHD_Autopilot (v2.16.2 Universal)

Мод серии **FHD_MODS** для **Space Rangers HD: A War Apart (Build 2.1.2500)**.

## Описание
Автопилот с запуском прямо с карты галактики (привязка кнопок `FHDAutopilotGalLaunch`/`GalOpen`/`GalGuardArea` к `Anim` на любой карте + синхронизация зелёной индикации автопилота в космосе `StarMap`).

## Состав исходников
- `ModuleInfo.txt` — метаданные мода (`CP1251 + CRLF`).
- `CFG/Main.txt`, `CFG/Rus/Lang.txt`, `CFG/CacheData.txt` — читаемые исходники BlockPar.
- `build.py` — скрипт сборки BlockPar `.dat` в одну команду.
- `.github/workflows/build.yml` — CI-проверка сборки на GitHub Actions.

## Нативные зависимости / WinAPI
Без нативных DLL (BlockPar + RScript).

## Сборка в одну команду
```bash
python3 build.py
```
Скомпилированные `.dat` и бинарные ассеты не хранятся в ветке исходного кода и публикуются отдельно в **GitHub Releases**.
