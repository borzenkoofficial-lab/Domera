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
- `index.html` содержит адаптивную главную, каталоги Рязани и Москвы, а также демонстрационный шаблон детальной страницы объекта.
- Переходы работают через hash-маршруты: `#/ryazan`, `#/moscow`, `#/ryazan/object-demo`, `#/moscow/object-demo`.
- Каталог включает переключение цели поиска (покупка, аренда, инвестиции) и фильтры по типу, комнатности, бюджету и площади.
- Страница объекта содержит галерею-заглушку, характеристики, описание и панель запроса информации; демо-страница не является реальным объявлением.
- Объявления, цены, адреса, отзывы и контакты не выдумывать: подключать только после получения проверенных данных.
- Карточки городов и обложки каталогов используют локальные изображения из утверждённого визуального референса.

## Правило разработки
Не менять утверждённую композицию по собственной инициативе. Любые новые секции и страницы должны наследовать премиальную типографику, тёмную палитру и сдержанные детали существующего референса.


## Reference imagery
- `assets/ryazan-reference.webp` and `assets/moscow-reference.webp` are cropped directly from the user's approved DOMERA homepage reference screenshot so the city cards use the exact photographic composition shown in the reference.
- Do not replace these images with generic city stock photography unless the user explicitly approves a new reference.

## Reference fidelity checklist
- Desktop first viewport at 1536 × 1024: top navigation, centered “Выберите город” title, two equal city photographs side-by-side, labels and round arrows, restrained bottom information row.
- Preserve the exact city order: Рязань on the left, Москва on the right.
- Do not use fabricated experience, transaction counts, phone numbers, emails, reviews, or property listings.
- The approved user screenshot remains the visual source of truth; review it before every visual change.
- Responsive adaptation may stack the city cards on narrow screens but must retain the typography, border, image treatment, labels, and visual hierarchy.
