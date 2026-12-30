# 🌲 Mystery Shack — E-Commerce Web Store (Gravity Falls)

### 🌍 Language / Язык

*Click on a section below to expand it / Нажмите на секцию ниже, чтобы развернуть её*

<details open>
<summary><strong>[ RU ] РУССКАЯ ВЕРСИЯ — ОБЗОР ПРОЕКТА</strong></summary>

<br>

Многостраничный тематический интернет-магазин по вселенной **Gravity Falls**, написанный на чистом **HTML5, CSS3 и Vanilla JavaScript** без использования фреймворков.

🔗 **Live Demo:** [Открыть веб-магазин](https://ostrovskyiv.github.io/web_shopping_store/)

---

#### 🛠 Технологический стек

* **Frontend:** HTML5, CSS3 (Keyframe-анимации, `clip-path`), Vanilla JavaScript (ES6+)
* **Storage:** `localStorage` и `sessionStorage` для хранения корзины, заказов, бронирований и профиля
* **APIs & Icons:** Яндекс.Карты JavaScript API (геокодирование адресов), `FileReader API`, Font Awesome

---

#### ✨ Ключевая функциональность

* **Главная страница (`index.html`):** плавное переключение дневного и ночного режимов через `clip-path` с полной сменой контента, карусель товаров и интерактивная анимация экспонатов.
* **Каталог и экскурсии (`shop.html`):** 38 тематических товаров с интерактивным рейтингом, модальными окнами описания и системой бронирования экскурсий с выбором гида, даты и расчётом стоимости.
* **Корзина и доставка (`basket.html`):** управление количеством товаров, валидация формы заказа и живое геокодирование адреса доставки на Яндекс.Картах с `debounce`.
* **Личный кабинет (`account.html`):** редактирование профиля, загрузка аватара через `FileReader`, маскирование персональных данных (email/телефон), история заказов и управление активными бронями.

---

#### 📂 Структура проекта

```text
web_shopping_store/
├── index.html      # Главная страница (День/Ночь, карусель, сотрудники)
├── shop.html       # Каталог товаров и бронирование экскурсий
├── basket.html     # Корзина, оформление заказа и Яндекс.Карты
├── account.html    # Личный кабинет, история заказов и броней
├── css/            # Модульные стили страниц
├── js/             # Логика (script.js, shop.js, basket.js, account.js)
└── pictures/       # Графика и иллюстрации
```

</details>

<details>
<summary><strong>[ US ] ENGLISH VERSION — PROJECT OVERVIEW</strong></summary>

<br>

A multi-page themed e-commerce web store inspired by **Gravity Falls**, built from scratch using pure **HTML5, CSS3, and Vanilla JavaScript** with zero external frameworks.

🔗 **Live Demo:** [Open Web Store](https://ostrovskyiv.github.io/web_shopping_store/)

---

#### 🛠 Tech Stack

* **Frontend:** HTML5, CSS3 (Keyframe animations, `clip-path`), Vanilla JavaScript (ES6+)
* **Storage:** `localStorage` & `sessionStorage` for cart state, orders, tour bookings, and user profile
* **APIs & Icons:** Yandex Maps JS API (live address geocoding), `FileReader API`, Font Awesome

---

#### ✨ Key Features

* **Landing Page (`index.html`):** smooth Day/Night mode transition via CSS `clip-path` with dynamic content switching, product carousel, and animated exhibits.
* **Catalog & Tours (`shop.html`):** 38 themed products with interactive star ratings, detail modals, and an excursion booking flow with guide selection and dynamic pricing.
* **Shopping Cart & Delivery (`basket.html`):** item quantity controls, checkout validation, and debounced live address geocoding on Yandex Maps.
* **User Account (`account.html`):** profile editing, avatar upload via `FileReader`, sensitive data masking (email/phone), order history, and tour booking management.

---

#### 📂 Project Structure

```text
web_shopping_store/
├── index.html      # Main page (Day/Night mode, carousel, staff)
├── shop.html       # Product catalog & tour booking
├── basket.html     # Cart, checkout form & Yandex Maps integration
├── account.html    # User profile, orders & booking management
├── css/            # Modular page stylesheets
├── js/             # Vanilla JS modules (script.js, shop.js, basket.js, account.js)
└── pictures/       # Graphic assets
```

</details>
