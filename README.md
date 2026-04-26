# Квиз «Какая квартира вам подходит»

Статическая одностраничная мини-вставка для сайта риэлтора: стартовый экран, **12 вопросов** с прогрессом и кнопкой «назад», анимация «квартира мечты» по мере ответов, персональный итог и кнопка заявки в **Telegram**.

## Запуск

Откройте `index.html` в браузере или подключите папку к любому статическому хостингу (GitHub Pages, Netlify, nginx, хостинг сайта).

## Настройка под себя

В `index.html` в скрипте найдите и замените:

| Переменная / место | Назначение |
|--------------------|------------|
| `TELEGRAM_USERNAME` | Логин Telegram без `@` |
| `catalogUrl` у `#btn-details` | Ссылка на подбор / каталог на вашем сайте (`#podbor` или полный URL) |

## Публикация на GitHub

```bash
cd kviz-kvartira
git init   # если репозиторий ещё не создан
git add .
git commit -m "Initial commit: квиз для риэлтора"
git branch -M main
git remote add origin https://github.com/ВАШ_ЛОГИН/ИМЯ_РЕПО.git
git push -u origin main
```

**GitHub Pages:** в настройках репозитория → *Pages* → Source: *Deploy from a branch* → ветка `main`, папка `/ (root)` — сайт будет доступен по адресу вида `https://ВАШ_ЛОГИН.github.io/ИМЯ_РЕПО/`.

## Структура

```
kviz-kvartira/
├── index.html      # вся логика и стили в одном файле
├── README.md
├── LICENSE
├── .gitignore
└── .gitattributes
```

## Лицензия

MIT — см. файл `LICENSE`. При публикации можете указать своё имя в копирайте в `LICENSE` и в этом README.
