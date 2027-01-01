---
name: "durak-mascot-scenes-no-figma"
description: "Сцены с маскотом-шутом «Дурак Бот» без доступа к Figma: GPT Image через OpenRouter, лист-эталон по постоянной ссылке, иерархия контраста. Для «сгенерируй дурашку в…», «сценку с дураком», когда Figma не подключена."
---

# Сцены с маскотом «Дурак Бот» — версия без Figma

Версия для артистов. Нужен только коннектор OpenRouter. Маскот подаётся в модель картинкой-референсом по постоянной ссылке; общая часть промпта не меняется, меняется только описание сцены. Текстом без референса точный маскот не получается: модель путает цвета рук и ног.

Артист описывает сцену по-русски обычными словами. Английский промпт собираешь ты по правилам ниже. Если запрос содержит то, что ломает персонажа или стиль (обхват лапой, взгляд, название игры), адаптируй и скажи в отчёте, что изменил и почему.

## Что нужно

- **Модель:** GPT Image 2.6 Sunburst через OpenRouter (`openai/gpt-image-2.6-sunburst` на 26.12.2026). Перед работой проверить slug через `list-image-models`.
- **Референс один** — лист-эталон маскота в трёх видах (анфас, три четверти, профиль). Постоянная ссылка:

  `https://raw.githubusercontent.com/pepu-motion/durak-assets/main/durak_mascot_etalon.png`

  Передавать её единственной картинкой в `reference_image_urls`. Если генерация отвечает, что картинка по ссылке недоступна, остановиться и сказать пользователю: ссылку на эталон надо проверить у арт-директора. Без референса не генерировать.
- Референс уходит в стороннюю модель (OpenAI через OpenRouter). Для этого проекта это разрешено арт-директором. Других изображений в модель не подавать.
- Генерация идёт за кредиты OpenRouter того, кто запускает: около $0.04–0.07 за картинку 16:9.
- Формат 16:9 по умолчанию, 1:1 по просьбе. `resolution` и `n` не задавать, один вызов на картинку.

## Базовый промпт

Общая часть, дословно, первой:

```
Image 1 is the reference sheet of a stuffed jester toy character shown in three views: front, three-quarter and side. Draw exactly this character; its design, proportions, shapes, face, bells, boots, outlines and shading all come from image 1. Colours, as seen from the front: on the viewer's left a red hood half, a red arm and an orange leg; on the viewer's right an orange hood half, an orange arm and a red leg; the body and collar are red. Dashed stitch seams in a dark shade of the fabric they lie on: down the centre of the hood where red meets orange; a curved seam where each side horn joins the cap; down the centre of the body; along the edges of each arm; down each leg, bending into an arc across the boot to the toe, and just above the sole. Only one figure of the character appears in the picture. The character is shaded exactly as in image 1 in every scene: evenly lit from the front, flat fills with one soft tone step and the same small glossy band; the light of the scene falls only on the surroundings. Everything around the character is drawn in the manner of image 1: rounded, soft, toy-like simplified shapes, smooth clean fills, plain surfaces. The picture has a hierarchy of contrast in four steps. The character: the thickest outlines, the most saturated colour and the strongest contrast in the frame. Foreground main objects next to the character: thick outlines in a darker shade of their own colour, smooth plain fills, a little calmer in colour than the character. Middle distance: painted as lineless tonal silhouettes, their edges formed only by one colour area meeting another, in muted colours of one family with a few faint same-hue inner details. Background: the palest lineless shapes, softly graded, the lowest contrast in the frame.
```

Сразу после неё идёт абзац сцены.

## Как писать сцену

Один абзац на английском. Порядок:

1. `Full-bleed banner illustration:` и место и время одной фразой.
2. Если ракурс необычный — три вещи: где стоит камера, что ближе всего к ней и нарисовано крупно, что уходит вдаль и нарисовано мелко. Мягкие слова вроде `a gentle low angle` не работают.
3. Персонаж: размер и положение в кадре (`large`, `the whole figure visible from the top bell to the boots`, `in the left part of the frame`), действие, что на какой лапе, эмоция. Закрытый глаз — `closed as a dark curved arc`.
4. `Foreground main objects, outlined:` 3–5 главных предметов. Цвет каждого крупного предмета назвать явно, иначе модель красит их красным.
5. `Middle distance, lineless:` 3–4 объекта.
6. `Background, lineless:` 3–5 крупных форм.
7. `Palette:` 4–5 цветов сцены и фраза `the toy stays the only saturated red and orange in the frame`.
8. `Light:` время суток, откуда свет, какие тени — только про окружение. Свет описывать на предметах и поверхностях сцены (`a warm pool under the lamp on the floor`), а не на маскоте: иначе модель перекрашивает его светом сцены, и шейдинг уходит от эталона (мутные мягкие тени, цветные блики).
9. `No text, letters, numbers or logos.`

Правила:

- **Руки без пальцев, всегда.** Кисть — гладкий круглый конец руки: `its smooth round paw`, `the round end of its arm`. Не использовать слова mitten, fist, clenched, fingers, thumb, grip, grabs, pinches, points, holds between, pressing.
- **Предметы в руках:** зажат между двумя лапами (`pressed between its two smooth round paws` — только для круглых лёгких предметов), лежит на лапе плашмя (`lies flat on top of its paw`), привязан к руке, прижат к телу (`tucked under its arm`), лапа лежит на предмете (`rests flat on top of`). Обхват одной лапой и нажим дают пальцы и складки-«костяшки».
- **Лапа у лица** («лапа к щеке», «прикрыл рот») даёт «большой палец»: руку опустить или поднять в сторону.
- **Взгляд словами не задавать:** фразы вроде `looks at` заменяют пуговицы на белые глаза со зрачками. Направление — поворотом и наклоном головы (`face turned straight to the viewer`).
- **Лапа не смотрит торцом в камеру.** Когда круглый конец руки направлен прямо в объектив, модель замыкает шов руки в кружок на лапе, а такого шва в концепте нет. Руку разворачивать боком (`seen from the side, exactly as the arms look in the front view of image 1`), опускать вдоль тела или убирать из кадра. Исключение — очень крупная лапа с предметом на ней: там шов уходит вдоль руки.
- **Про ноги и пропорции не писать ничего.**
- **Запреты про детали персонажа не писать:** названная деталь рисуется.
- **Игру и жанр не называть.** Слова вроде `shooter game map`, `rusty`, `dented`, `sun-baked` уводят окружение в фактуры. Материалы описывать как smooth, plain, rounded, toy-like.
- **Чужие миры не копировать.** Если просят конкретную игру, карту, бренд или известного персонажа — сделать свою сцену «в духе» из обычных предметов и сказать об этом. Без логотипов, реальных людей и читаемых надписей.
- **Людей в сцене нет,** включая окна и транспорт: `the street is empty`, `plain glowing windows`.
- Головные уборы и аксессуары сажать так, чтобы три рога и бубенцы оставались видны.
- **Подарки Telegram:** официальные дизайны не копировать. Описывать обычные предметы словами — `a plush teddy bear`, `a rose under a glass dome`, `a round cake with one candle`, `a diamond ring`, `a toy rocket`, `a snow globe`, `a top hat`, `a crystal ball`, `a wrapped gift box with a ribbon bow` — приглушённых цветов, без логотипа и ценников.

Пример сцены:

```
Full-bleed banner illustration: a seaside promenade on a clear morning. The toy, large, the whole figure visible from the top bell to the boots, stands in the centre of the foreground on pale paving, facing the viewer in a three-quarter turn, an ice cream cone pressed between its two smooth round paws, wide happy smile. Foreground main objects, outlined: on the left a mint-green bicycle with a basket and a white flower tub; on the right a striped teal deck chair and a cream lifebuoy on a post. Middle distance, lineless: a row of pastel beach huts, an ice cream kiosk with a striped awning, a white railing. Background, lineless: the sea, a tiny lighthouse on a green cape, two sailboats, big soft clouds. Palette: sky blue, turquoise, mint, cream and pale sand; the toy stays the only saturated red and orange in the frame. Light: fresh morning sun from the left, short soft shadows. No text, letters, numbers or logos.
```

## Порядок работы

1. Первой строкой сказать, сколько картинок и каких сюжетов будет сделано и сколько это примерно стоит.
2. Все генерации пачки отправить одним сообщением.
3. Скачать каждую (`curl -sS -f -L -o`), проверить `file`, пересохранить в PNG.
4. Посмотреть самому; лапы и лицо проверять на увеличенных кропах. На каждой картинке:
   - колпак слева красный, справа оранжевый (от зрителя, вид спереди); тело и воротник красные;
   - рука слева красная, справа оранжевая; нога слева оранжевая, справа красная;
   - пуговицы с белым крестиком, шов-«лесенка» на лбу, три бубенца;
   - на лапах нет пальцев, выступа-«большого пальца», складок;
   - на лапах нет круглого шва: шов идёт одной петлёй вдоль края руки, как на эталоне;
   - нет деталей, которых нет на эталоне: лишних швов, заплаток, манжет, карманов, одежды поверх тела (аксессуары из запроса не в счёт);
   - если маскот перевёрнут или лежит, цвета рук и ног поменялись сторонами вместе с колпаком;
   - крупная голова, короткие ноги, нет провисающего пуза; фигура маскота одна;
   - иерархия: маскот самый насыщенный и контрастный, главные предметы обведены, средний план и фон без линии и тише;
   - окружение гладкое и округлое, без фактур; нет крупных красных и оранжевых предметов;
   - нет текста, логотипов, людей и чужих персонажей.
   Картинку с ошибкой в раскраске, пальцами, белыми глазами, фактурным окружением или перевёрнутой иерархией перегенерировать один раз, поменяв позу или формулировку сцены. Описание персонажа не трогать.
5. Отправить картинки файлами. В отчёте: что получилось, что адаптировано относительно запроса, замеченные недочёты, стоимость.

## Чего не делать

- Не расписывать персонажа словами подробнее базового промпта: пропорции, ноги, цвета в hex сдвигают остальное.
- Не править одну деталь переписыванием промпта. Если после одной перегенерации брак остался — сказать пользователю, что картинку надо править руками по эталону.
- Не генерировать маскота без референса и не подавать других референсов.
- Не делить генерацию на два прохода (локация, потом персонаж): проверено, лапы лучше не становятся, стоит почти вдвое дороже.
- Вид со спины не делать без согласования с арт-директором: в эталоне его нет.

## Решения арт-директора по маскоту

Для оценки результата, в промпт не вносить:

- пальцев нет никогда; кисть — круглый конец руки;
- шов на руке идёт одной петлёй вдоль края руки; отдельного круглого шва на лапе нет — кружок на лапе это брак;
- блик на бубенце — один маленький мягкий овал; на пояске бубенца бликов нет;
- швы тёмным оттенком своей ткани, на стыке красного и оранжевого тёмно-красные; горизонтального шва и линии на щиколотке нет;
- обводка тёмным локальным цветом, не чёрная; заливка плоская с одной ступенью тени, без объёмного «3D»-шейдинга;
- башмачок низкий, остроносый, с маленьким загнутым носком, в цвет своей ноги;
- палитра: красный около #bb0c2a, оранжевый около #fb9144;
- большое провисающее пузо — брак.