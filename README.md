# AVINI RESTAURANTS — Bakıxanov (концепт-сайт)

Демонстрационный концепт сайта для презентации владельцу. **Не официальный сайт.**
Языки: AZ (по умолчанию) / RU / EN. Один файл `index.html`, без сборки и зависимостей.

## Структура
```
index.html      — весь сайт (HTML + CSS + JS)
assets/         — сюда класть логотип и фото
.nojekyll       — чтобы GitHub Pages отдавал файлы как есть
```

## Запуск локально
Открой `index.html` в браузере (двойной клик).

## Публикация на GitHub Pages
1. Создай репозиторий на github.com (например `avini-demo`), загрузи все файлы (Add file → Upload files).
2. Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.
3. Через 1–2 минуты сайт откроется по адресу `https://<твой-ник>.github.io/avini-demo/`.

## Публикация на Netlify
1. Зайди на app.netlify.com/drop.
2. Перетащи папку проекта (или zip) в окно — сайт сразу получит ссылку.

## Как добавить логотип и фото
Положи файлы в `assets/` и в конце `index.html` (блок «ADD REAL BRAND ASSETS HERE») впиши пути:
```js
const LOGO_SRC='assets/logo.png';
const HERO_PHOTO='assets/hero.jpg';
const PHOTOS=['assets/1.jpg','assets/2.jpg','assets/3.jpg','assets/4.jpg','assets/5.jpg','assets/6.jpg'];
```
Фото лучше сжать (до ~300 КБ каждое, ширина до 1600 px).

## Меню
Сейчас в разделе «Меню» только структура-заглушка (без выдуманных блюд и цен). Реальные позиции добавляются в функцию `renderDishes` в `index.html` после подтверждения владельцем.

## Подтверждённые данные
Адрес, два телефона, Instagram, Facebook, кухня (турецкая и национальная, пицца, лахмаджун). Часы работы, доставка, бронь, отзывы — **не подтверждены**, на сайте помечены как «уточняется».
