# landing-nothing

Лабораторна робота №10 — адаптивний лендінг за макетом Figma.

- **Варіант:** 2 — Nothing (сторінка `v2 Nothing`), методологія **BEM + ITCSS**
- **Макет:** (https://www.figma.com/design/xIVUXiPZ3hdpEFiIC0qbTL/BOSE-New-Version?node-id=6802-139&p=f&t=WIUdU7WzWeaCArBA-0)
- **Демо:** (https://<user>.github.io/landing-nothing/](https://ulianapostevka06.github.io/landing-nothing/)
- **Стек:** Vite, Pug, SCSS, PostCSS (Autoprefixer + Browserslist), Prettier, Stylelint, husky + lint-staged. Без JavaScript і без фреймворків.

## Команди

| Команда | Що робить |
|---|---|
| `npm install` | встановлює залежності |
| `npm run dev` | dev-сервер |
| `npm run build` | збірка в `dist/` |
| `npm run preview` | перегляд збірки |
| `npm run lint` | Stylelint |
| `npm run format` | Prettier |
| `npm run images` | AVIF + WebP + fallback, кілька ширин |

## Декомпозиція на BEM-блоки

| Блок | Елементи | Модифікатори | Де використано |
|---|---|---|---|
| `c-skip-link` | — | — | початок сторінки |
| `c-icon` | — | `--lg` | усюди (SVG-спрайт, `currentColor`) |
| `c-logo` | `__image` | — | шапка, меню, футер |
| `c-button` | — | `--secondary` | hero, картки, меню, форма |
| `c-field` | `__label`, `__input` | `__input--textarea` | форма контактів |
| `c-section-title` | — | — | заголовки секцій |
| `c-header` | `__logo`, `__actions`, `__phone`, `__phone-number` | — | шапка |
| `c-nav` | `__toggle`, `__burger`, `__close`, `__overlay`, `__top`, `__list`, `__link`, `__contacts`, `__phone` | — | меню без JS |
| `c-hero` | `__media`, `__image`, `__inner`, `__title`, `__text`, `__button` | — | hero |
| `c-product-card` | `__media`, `__image`, `__title`, `__text`, `__price`, `__button` | — | список товарів |
| `c-products` | `__title`, `__list`, `__item` | — | секція товарів (батько для карток) |
| `c-category` | `__image`, `__title` | — | галерея категорій |
| `c-categories` | `__title`, `__list`, `__item` | — | секція галереї (батько для категорій) |
| `c-about` | `__title`, `__text`, `__paragraph` | — | About us |
| `c-banner` | `__media`, `__image`, `__inner`, `__title` | — | темний банер |
| `c-contacts` | `__title`, `__info`, `__link`, `__form`, `__submit` | — | контакти |
| `c-footer` | `__logo`, `__list`, `__link`, `__copy` | — | футер |
| `o-grid` | — | `--inner`, `--debug` | усі секції |

Однакові за виглядом елементи — один блок (`c-product-card` для всіх карток, `c-category` для всіх категорій).

## Архітектура стилів (ITCSS)

```
src/styles/
├── 1-settings/    # токени: SCSS map-и + custom properties
├── 2-tools/       # міксин mq(), функції
├── 3-generic/     # box-sizing, reset
├── 4-elements/    # стилі тегів без класів: @font-face, body, h1-h3, a, img
├── 5-objects/     # o-grid
├── 6-components/  # c-* — один BEM-блок = один файл
├── 7-utilities/   # u-* (єдине місце, де дозволено !important)
└── main.scss
```

**Іменування.** BEM + префікс шару ITCSS: `o-` об'єкти, `c-` компоненти, `u-` утиліти. Приклад: `c-product-card__title`, `c-button--secondary`. «Елемент елемента» не використовується.

**Порядок каскаду.** У `main.scss` шари підключені строго від 1 до 7: від загального до конкретного, специфічність і «вага» правил зростають («перевернутий трикутник»). Тому утиліта перекриває компонент, компонент — елемент, елемент — generic.

**Міксі.** Блок не задає власних зовнішніх відступів і позиціонування. Це робить батьківський блок через мікс: `li.c-products__item` розташовує `c-product-card` у сітці.

**Правила.** Без `id` у селекторах, без тегових селекторів у блоках, вкладеність ≤ 3, без `!important` (крім `7-utilities`). Медіазапити — лише через `mq()` (mobile first).

## Модульна сітка

| Ширина | Колонки | Ширина колонки | Gutter | Margin |
|---|---|---|---|---|
| 320 | 2 | 130px | 20px | 20px |
| 744 | 6 | 80px | 24px | 72px |
| 1260 | 12 | 63px | 24px | 120px (контент 1020px) |

TODO: звірити з фреймами Grid / Info.

Реалізація — об'єкт `.o-grid` (CSS Grid): `grid-template-columns: repeat(var(--grid-columns), minmax(0, 1fr))`, `column-gap: var(--grid-gutter)`, `padding-inline: var(--grid-margin)`, `max-width: 1260px`, `margin-inline: auto`. Значення `--grid-*` перемикаються в `1-settings/_custom-properties.scss` через `mq()`. Елементи стоять по колонках (`grid-column: span 4`, `grid-column: 2 / span 4`). Повноширинні hero та банер — поза `.o-grid`. Режим налагодження: клас `o-grid--debug`.

## Перевірка

- PerfectPixel 320 / 744 / 1260: TODO скриншоти
- W3C Validator: TODO скриншот
- PageSpeed Insights (Mobile / Desktop): TODO скриншоти
