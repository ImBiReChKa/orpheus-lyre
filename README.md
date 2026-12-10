# Лира Орфея — по следам Орфея в Болгарии

Интерактивный туристический маршрут по Болгарии по мотивам мифа об Орфее.
Тронь струну лиры — зазвучит фраза на гайде или кавале, и откроется место
на карте: что там происходит по мифу, что посмотреть рядом, галерея и финал
«Не оглядывайся».

## Файлы

- `index.html` — весь сайт (разметка, стили и скрипт в одном файле)
- `assets/instruments.json` — короткие образцы звука гайды и кавала
- `assets/orpheus-looked-back.svg`, `assets/orpheus-walks-on.svg` — иллюстрации финалов

## Как выложить на GitHub Pages

1. Создай новый репозиторий на github.com (например, `orpheus-lyre`), тип Public.
2. Нажми **Add file → Upload files** и перетащи `index.html`, `README.md`
   и папку `assets` целиком. Нажми **Commit changes**.
3. Открой **Settings → Pages**. В разделе *Build and deployment* выбери
   *Source: Deploy from a branch*, ветка `main`, папка `/ (root)`, и нажми **Save**.
4. Через 1–2 минуты сайт появится по адресу
   `https://<твой-логин>.github.io/orpheus-lyre/`.

Открывать `index.html` двойным щелчком с компьютера тоже можно, но звуки
гайды и кавала загружаются только когда сайт открыт с сервера (GitHub Pages
или локальный сервер). Без них лира играет синтезированным звуком.

## Источники

- Звуки кавала: запись «Traditional eastern instrument kaval — improvisation»,
  автор tomlija (Boris Todorović), freesound.org.
- Звуки гайды: запись соло на болгарской гайде (обучающее видео).
- Шрифты: Google Fonts (Ruslan Display, Philosopher, Lora, Amatic SC, Alegreya Sans).

Учебный проект, НИУ ВШЭ.
