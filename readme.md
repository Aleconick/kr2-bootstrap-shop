# Задушевный книжный — КР2 (Bootstrap)

## Контрольная работа №2
Тема: «CSS-фреймворки: разработка интерфейса на Bootstrap или альтернативном CSS-фреймворке».

## Описание проекта
Многостраничный сайт книжного магазина «Задушевный книжный», переработанный с использованием Bootstrap 5.3.8. Фирменный стиль сохранён через собственный файл `css/style.css`.

## Ссылка на опубликованный проект
[GitHub Pages: https://aleconick.github.io/kr1-html-css-shop](https://aleconick.github.io/kr2-bootstrap-shop/)

## Используемый фреймворк
Bootstrap 5.3.8.

## Способ подключения
Bootstrap подключён через CDN (jsDelivr):
- CSS: `https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css`
- JS Bundle: `https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js`

Порядок подключения: сначала Bootstrap CSS, затем собственный `css/style.css`.

## Самостоятельные доработки
1. Сохранён фирменный стиль КР1 поверх Bootstrap через `css/style.css`.
2. Адаптивная сетка каталога с блоком фильтров.
3. Компонент `accordion` для FAQ и характеристик книги.
4. Модальное окно быстрого заказа на странице товара.
5. Поле телефона с префиксом `+7` через `input-group`.
6. Адаптивное меню-бургер в `navbar`.

## Структура проекта
```text
kr2-bootstrap-shop/
├── css/
│   └── style.css
├── images/
│   ├── alica.jpg
│   ├── ledy.jpg
│   ├── palata.jpg
│   ├── ponedel.jpg
│   └── sianie.jpg
├── catalog.html
├── index.html
├── order.html
├── product.html
└── readme.md
