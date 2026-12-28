# DOMERA — Real Estate

Премиальный сайт агентства недвижимости DOMERA.

## Обязательный визуальный референс

Главная страница должна соответствовать утверждённому пользователем изображению из переписки (референс DOMERA, выбор города). Это источник истины для всех последующих изменений. Перед изменением главной страницы, сетки, отступов, типографики, цветовой схемы или карточек городов необходимо сверяться с этим изображением.

### Главная страница — зафиксированная композиция
- Тёмный почти чёрный фон с ненавязчивой архитектурной фактурой.
- Слева в шапке монограмма и логотип DOMERA / REAL ESTATE.
- Лаконичная горизонтальная навигация, телефон и контурная кнопка заявки справа.
- Центральный заголовок «Выберите город».
- Две крупные горизонтальные карточки одинаковой ширины: Рязань слева, Москва справа.
- На каждой карточке — фотография города, тёмный градиент снизу, название, подпись «Недвижимость в [городе]» и круглая стрелка справа.
- Внизу — тонкая статистическая/позиционирующая строка.
- Палитра: чёрный/графит, шампань, молочный.
- На мобильном экране карточки складываются вертикально, сохраняя порядок Рязань → Москва.

## Текущее состояние
- `index.html` содержит адаптивную главную и начальные страницы каталогов городов.
- Переходы между главной и каталогами работают через hash-маршруты: `#/ryazan`, `#/moscow`.
- Реальные объекты недвижимости и контакты не добавлять без предоставленных пользователем данных.
- Фотографии карточек в текущем прототипе временные; заменить их на утверждённые изображения Рязани и Москвы перед публикацией.

## Правило разработки
Не менять утверждённую композицию по собственной инициативе. Любые новые секции и страницы должны наследовать премиальную типографику, тёмную палитру и сдержанные детали существующего референса.


## Photo credits and licenses
- Ryazan Kremlin bell tower photograph: Alexxx1979, Wikimedia Commons, CC BY-SA 4.0 — https://commons.wikimedia.org/wiki/File:Ryazan._Cathedral_belltower_of_the_Ryazan_Kremlin_P5160376_2800.jpg
- Moscow-City photograph: Gennady Grachev, Wikimedia Commons, CC BY 2.0 — https://commons.wikimedia.org/wiki/File:View_of_Moscow-City_from_Tarasa_Shevchenko_Embankment_(30585862203).jpg

Use the required attribution and license links wherever these images are distributed. If either image is replaced, update this section and the visible photo-credit treatment accordingly.

## Reference fidelity checklist
- Desktop first viewport at 1536 × 1024: top navigation, centered “Выберите город” title, two equal city photographs side-by-side, labels and round arrows, restrained bottom information row.
- Preserve the exact city order: Рязань on the left, Москва on the right.
- Do not use fabricated experience, transaction counts, phone numbers, emails, reviews, or property listings.
- The approved user screenshot remains the visual source of truth; review it before every visual change.
- Responsive adaptation may stack the city cards on narrow screens but must retain the typography, border, image treatment, labels, and visual hierarchy.
