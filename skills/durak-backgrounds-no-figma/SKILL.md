---
name: "durak-backgrounds-no-figma"
description: "Пустые задники (локации без персонажа) для «Дурак Бот» без доступа к Figma: иерархия объектов, обводка только у главных предметов, свободное место под маскота или интерфейс. Для «сгенерируй задник», «фон под дурашку», когда Figma не подключена."
---

# Задники для «Дурак Бот» — версия без Figma

Версия для артистов. Нужен только коннектор OpenRouter. Пустые локации без персонажа в манере готовых ассетов. Сцены с самим маскотом делает скилл `durak-mascot-scenes-no-figma`; этот — только фон.

Артист описывает задник по-русски обычными словами. Английский промпт собираешь ты по шаблону ниже. Если что-то в запросе пришлось адаптировать, скажи об этом в отчёте.

## Суть: иерархия объектов

Задник строится как лестница важности. Чем важнее объект, тем он контрастнее и тем твёрже нарисован:

1. **Маскот** (его поставят потом) — самая толстая обводка, самый насыщенный цвет. В заднике под него или под колонку интерфейса оставлено пустое спокойное место в середине переднего плана.
2. **Главные предметы переднего плана** — с обводкой тёмным локальным цветом, полный цвет, чуть спокойнее маскота.
3. **Средний план** — без обводки: тональные силуэты, край образован встречей двух цветовых пятен, цвета приглушённые, одного семейства.
4. **Фон** — без обводки, самые бледные и мягкие формы, самый низкий контраст.

Время суток и палитра любые: утро, полдень, пасмурно, вечер, ночь, интерьер. В тёмной сцене дальние планы уходят к тону неба и теряют контраст, а не чернеют.

Чтобы маскот остался первой ступенью: насыщенный красный и оранжевый в заднике — только в мелких акцентах.

## Что нужно

- **Модель:** GPT Image 2.6 Sunburst через OpenRouter (`openai/gpt-image-2.6-sunburst` на 26.12.2026). Перед работой проверить slug через `list-image-models`.
- **Референс один** — лист-эталон маскота, он нужен как образец манеры рисунка. Постоянная ссылка:

  `https://raw.githubusercontent.com/pepu-motion/durak-assets/main/durak_mascot_etalon.png`

  Передавать её единственной картинкой в `reference_image_urls`. Если генерация отвечает, что картинка по ссылке недоступна, остановиться и сказать пользователю: ссылку на эталон надо проверить у арт-директора.
- Референс уходит в стороннюю модель (OpenAI через OpenRouter). Для этого проекта это разрешено арт-директором. Других изображений не подавать.
- Генерация идёт за кредиты OpenRouter того, кто запускает: около $0.03–0.06 за картинку.
- Формат 16:9, `resolution` и `n` не задавать, один вызов на картинку.

## Шаблон промпта

Общая часть, дословно, первой:

```
Image 1 shows the drawing manner of the main objects only: thick even outlines in a darker shade of each colour, smooth gradient fills with soft glossy highlights, rounded friendly shapes. The character from image 1 is absent: draw an empty scene with no characters and no people. The picture has a hierarchy of objects drawn in different ways. Foreground, the main objects nearest to the viewer: drawn like image 1, with thick outlines in a darker shade of their own colour, full colour and contrast. Middle distance: painted as lineless tonal silhouettes, their edges formed only by one colour area meeting another, in muted colours of one family with a few faint same-hue inner details. Background: the palest lineless shapes, softly graded, the lowest contrast in the frame.
```

Затем абзац сцены по порядку:

1. `Full-bleed banner background illustration:` место и время одной фразой.
2. `Foreground main objects, outlined:` слева 2–3 предмета, справа 2–3 предмета. Цвет каждого крупного предмета назвать явно (`a mint-green bicycle`, `a striped teal deck chair`), иначе модель красит их насыщенно-красным.
3. `Middle distance, lineless:` 3–4 объекта.
4. `Background, lineless:` 3–5 крупных форм.
5. `The middle of the foreground, <поверхность>, is calm and empty, left free for a character to be added later.`
6. `Palette:` свои 4–5 цветов сцены и фраза `saturated red and orange are used only in tiny accents`.
7. `Light:` время суток, откуда свет, какие тени.
8. `No text, letters, numbers or logos.`

Пример:

```
Full-bleed banner background illustration: a desert oasis at noon. Foreground main objects, outlined: on the left sand-coloured clay jars and a rolled blue-and-cream carpet; on the right a grey stone well with a bucket and a wooden cart. Middle distance, lineless: three palm trees, a striped tent, a cactus, a small pool of turquoise water with reeds. Background, lineless: big smooth sand dunes, a distant caravan as tiny simple shapes, flat-topped rocks, a pale hot sky with a white sun. The middle of the foreground, a flat patch of sand, is calm and empty, left free for a character to be added later. Palette: pale sand, warm beige and soft yellow, turquoise water, dusty green palms, pale blue sky; saturated red and orange are used only in tiny accents. Light: bright high noon sun, short crisp shadows, slight heat haze near the horizon. No text, letters, numbers or logos.
```

Правила сцены:

- Сначала решить, что в сцене главное, и только это ставить в `Foreground main objects`. Всё второстепенное — в средний план или фон, даже если по смыслу оно «рядом».
- Крупный объект у самого края кадра модель считает передним планом и обводит. Если он второстепенный, отодвинуть его словами вглубь.
- Игру и жанр не называть; материалы описывать как smooth, plain, rounded. Слова вроде `rusty`, `dented`, `game map` уводят окружение в фактуры.
- Чужие миры не копировать: если просят конкретную игру, карту или бренд — сделать свою локацию «в духе» и сказать об этом.
- Без логотипов, чужих персонажей, людей и читаемых надписей: `plain flag without any emblem`, `blank chalkboard`, `neon signs made of abstract shapes`.
- В окнах и транспорте людей тоже нет: `plain glowing windows`, `an empty tram`, `the street is empty`.
- Для мини-игр пустая середина совпадает с колонкой интерфейса в макете ПК 1440×810; сеттинг брать из текущего фона игры, если артист не сказал иначе.

## Порядок работы

1. Первой строкой сказать, сколько задников и каких будет сделано и сколько это стоит.
2. Все генерации пачки отправить одним сообщением.
3. Скачать каждую (`curl -sS -f -L -o`), проверить `file`, пересохранить в PNG.
4. Посмотреть самому; средний план проверять на увеличенных кропах. На каждой картинке:
   - лестница читается: передний план твёрже и контрастнее среднего, средний — фона;
   - главные предметы переднего плана обведены;
   - средний план без линии или почти без неё; дальний фон без линии;
   - середина переднего плана свободна;
   - окружение гладкое и округлое, без фактур;
   - нет крупных насыщенно-красных и оранжевых предметов;
   - нет персонажей, людей, силуэтов в окнах, текста и логотипов.
   Картинку с людьми, текстом, занятым центром, фактурами или перевёрнутой иерархией перегенерировать один раз. Про тонкую обводку на среднем плане честно сказать в отчёте.
5. Отправить картинки файлами. В отчёте: что получилось, что адаптировано относительно запроса, недочёты, стоимость.

## Что известно о результате

- На 10 задниках к мини-играм по этому шаблону: передний план обведён, средний план и фон без линии, центр свободен — на всех 10, включая вечерние и ночные сцены.
- Мелкие красные акценты на переднем плане встречаются даже при названных цветах; крупные красные предметы — брак.

## Чего не делать

- Не писать запреты про детали (`no outlines on the houses`): названная деталь рисуется. Способ рисования задавать позитивно, по ступеням.
- Не генерировать задник в два прохода под вставку персонажа: сцены с маскотом делаются одним проходом в `durak-mascot-scenes-no-figma`.
- Не подавать других референсов, кроме листа-эталона.