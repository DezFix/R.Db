# Разработка

[English](DEVELOPMENT.md) · **Русский**

За что отвечают файлы и как собрать пакеты для браузеров.

## Файлы

| Файл | За что отвечает |
|---|---|
| `index.html`, `style.css`, `app.js` | Страница новой вкладки |
| `core.js` | Данные, хранение, синхронизация, перенос из 1.x, подбор иконок, строки интерфейса |
| `icons-index.js` | Список иконок, который работает офлайн |
| `popup.html`, `popup.js` | Окно кнопки расширения |
| `bg.js` | Меню правой кнопки и проверки в фоне |
| `tools/build-release.py` | Пакеты для Firefox и Chrome |
| `tools/build-icon-index.py` | Обновляет `icons-index.js` |

В Chrome можно загрузить папку проекта как есть. После изменения нажмите кнопку обновления на `chrome://extensions`.

## Сборка

```bash
python tools/build-release.py
```

Команда создаёт `release/firefox`, `release/chrome` и zip-архивы, готовые к загрузке. Манифесты различаются: в Firefox фоновый скрипт, в Chrome service worker. Папка `release` не попадает в репозиторий.

## Постоянная установка в Firefox

1. Соберите пакеты.
2. Загрузите `release/rdb-<версия>-firefox.zip` на [addons.mozilla.org](https://addons.mozilla.org/developers/).
3. Выберите **On your own**: дополнение не появится в общем каталоге.
4. Скачайте подписанный `.xpi` и откройте его в Firefox.
