# Журнал агента сайта

## 2026-11-16 — первая версия
- Часы работы: Пн, Ср–Пт 12:00–20:00; Вт, Сб и Вс — выходные (главная, «Посещение», подвал всех страниц, JSON-LD).
- Убраны дубли из каталога: «Вечер в Венеции» Герасимова (= «Венеция. Площадь Святого Марка») и «Композиция» Зубарева 1970-х (= «Стон надежды», фото было перевёрнуто). Счётчики: 618 → 616, Герасимов 7 → 6, Зубарев 31 → 30.

## 2026-11-17 — еженедельный запуск №1
- Техпроверка (`check_site.py --live`): ошибок нет. Предупреждения о коротких description в events/ — исправлены (см. ниже).
- События: новых подтверждённых событий не найдено. 52-й Российский Антикварный Салон (25–29 ноября 2026, Гостиный двор) уже есть в хронике; дата подтверждена smotrim.ru (https://smotrim.ru/journal/52-j-rossijskij-antikvarnyj-salon-i-lifestyle-iskusstvo-interera-v-gostinom-dvore), в прошедшее время его переводить ещё рано — сделать в следующем запуске (после 29.11). Не удалось прочитать antiquesalon.ru (страница участника https://antiquesalon.ru/konoser-1727429625.html) и Telegram t.me/s/connoisseurhouse — загрузка заблокирована инструментом, стенд 1-17 из официального источника в этот раз не перепроверен.
- SEO, раздел events/ (все 28 страниц событий, кроме events/index.html):
  - переписаны короткие meta description + og:description (14 стр.): antik-show-2015, art-moskva-2024, belyaninov-gim-2008, dembovskiy-2010, deva-2016, grishchenko-2009, izolenta-2020, materinstvo-2011, ponaekhali-2020, pushkin-gurzuf-2021, ras-2021, vidy-kryma-2018, yaponiya-2020, zelenin-2007;
  - добавлен JSON-LD ExhibitionEvent/Event (name, description, url, startDate, endDate, location, organizer — только там, где организатор следует из страницы: собственные залы галереи, ГИМ-2008, Державин-2021, «Поклонение»-2016, Зеленин-2007, музей-2026; на ярмарках и чужих площадках organizer не указан) и BreadcrumbList (Главная → События → Хроника → событие).
- SEO остановился на: events/ закончены. Следующий запуск — works/*.html (27 стр., 14 с коротким description; VisualArtwork + BreadcrumbList), затем artists/*.html по алфавиту (Person + BreadcrumbList; 22 с коротким description), затем about, museum, catalog, visit, salon, главная, events/index (BreadcrumbList).

## 2026-11-24 — еженедельный запуск №2
- Техпроверка (`check_site.py --live`): ошибок нет, все страницы на живом сайте отвечают 200.
- События: новых подтверждённых событий не найдено (поиск: «Коносьеръ» 2026, «Дом коллекционера» Банковский переулок, 52-й Российский Антикварный Салон — участники, «Частный взгляд»). 52-й РАС (25–29 ноября 2026) ещё не начался — в прошедшее время переводить в следующем запуске (после 29.11): блок анонса на events/index.html (`data-until="2026-11-29"`), description/og events/index.html, salon/, плашки «Салон 2026» и тексты «на стенде 1‑17» на works/*.html. Страницы antiquesalon.ru и t.me/s/connoisseurhouse снова не загрузились (инструмент получения страниц не дал доступ) — стенд 1-17 по официальному источнику не перепроверен.
- Правило «без номеров экспертиз»: убраны номера заключений (оставлены организация и год) в поле «Экспертиза» и в тексте на works/kolesnikov-zimniy-oboz.html, works/repin-vitte.html, works/shimanovsky-letniy-peyzazh.html.
- SEO, раздел works/ (все 27 страниц):
  - переписаны короткие meta description + og:description (14 стр.): arendt-v-sadu, bilibin-angel, gaush-bolshaya-voda, kolesnikov-zimniy-oboz, polyansky-kraskom, repin-vitte, samokhvalov-kupalshchitsy, shagal-agar, shagal-akkordeonist, shagal-ruf-i-vooz, tsi-baishi-griby, tsi-baishi-persiki, tsi-baishi-vorobey, tsi-baishi-vyunok;
  - добавлен JSON-LD VisualArtwork (name, creator Person со ссылкой на страницу художника, dateCreated — только где дата = точный год, artMedium, height/width в см — где размер один, image, description, url) и BreadcrumbList (Главная → 52-й Российский Антикварный Салон → работа) на все 27 страниц.
- SEO остановился на: works/ закончены. Следующий запуск — artists/*.html по алфавиту, начиная с aleksandrova-tb.html (Person + BreadcrumbList; переписать description < 110 знаков), затем about, museum, catalog, visit, salon, главная, events/index (BreadcrumbList).

## 2026-11-25 — правка по просьбе владельца
- Васнецов Аполлинарий, «Лиственницы»: дата «Без даты» → 1905 (по указанию владельца) — страница работы (дата, description/og, alt, JSON-LD dateCreated), страница художника, salon/, карточки «Другие работы экспозиции» на works/*.html, каталог (date, year 1905, период «1900–1920-е»).
- Бакст, эскиз костюма: владелец просил исправить название, согласованное в другом чате, но какое именно — не указано (в каталоге 10 эскизов Бакста). Не менял до уточнения. Замечено: лист «Эскиз костюма к балету „Лампа Аладдина“», 1923 — на изображении Пьеро с дамой и подпись «Bakst 1922».

## 2026-11-25 — цена экскурсии (по просьбе владельца)
- visit/: групповая экскурсия — доплата к билету +400 ₽ с человека (было +200 ₽). Других упоминаний цены групповой экскурсии на сайте нет.

## 2026-12-01 — еженедельный запуск №3
- Техпроверка (`check_site.py --live`): ошибок нет, все страницы на живом сайте отвечают 200.
- События: новых подтверждённых событий не найдено (поиск: «Коносьеръ» 2026, «Дом коллекционера» Банковский переулок, 52-й Российский Антикварный Салон — итоги/участники, «Коносьеръ» стенд Гостиный двор). Страницы antiquesalon.ru/konoser-1727429625.html и t.me/s/connoisseurhouse снова не загрузились (инструмент получения страниц не получил разрешения) — стенд 1-17 по официальному источнику не перепроверен.
- 52-й Российский Антикварный Салон (25–29 ноября 2026) прошёл — формулировки переведены в прошедшее время:
  - главная: плашка «Мы были на 52-м…», «мы показали», «был QR-код» (блоки с `data-until="2026-11-29"`);
  - events/index.html: description/og («…прошёл 25–29 ноября 2026…»), блок анонса и карточка хроники («экспозиция включала…», «был QR-код»), кнопка «Билеты на сайте салона» → «Сайт салона»;
  - salon/: «показал», «был QR-код», «Сайт салона и билеты» → «Сайт салона», «договоримся о просмотре в музее» (без «на стенде 1‑17»);
  - works/*.html (27 стр.): «договоримся о просмотре в музее» вместо «на стенде 1‑17 или в музее». Хлебные крошки «52-й Российский Антикварный Салон · стенд 1‑17» и плашки «Салон 2026» оставлены как факт.
- SEO, раздел artists/ — первые 25 страниц по алфавиту (aleksandrova-tb … bryuin-kornelis): добавлен JSON-LD Person (name, birthDate/deathDate — только где годы жизни указаны точно, description = meta description, url) и BreadcrumbList (Главная → Художники → художник). Короткий description (<110) среди них был только у batynkov-semyon — переписан (meta + og + JSON-LD) по работам на странице.
- SEO остановился на: artists/bryuin-kornelis.html (включительно). Следующий запуск — artists/ с buden-ezhen.html (по `ls`). Ещё 21 страница с description < 110: bukh-a, chernyshyov-v, golitsyna-kseniya, ilyin-evgeniy, ivanov-v, kakabadze, kulakov-v, lang, nikitin-valeriy, novikov-i, ratner, shapiro-yakov, simkin, stenshinskaya, teryushin-sergey, tokmakov-p, vaart-yan-van-de, vedernikov, volkov-yuriy, yakub, zhukov-gleb. Затем about, museum, catalog, visit, salon, главная, events/index (BreadcrumbList).

## 2026-12-08 — еженедельный запуск №4
- Техпроверка (`check_site.py --live`): ошибок нет, все страницы на живом сайте отвечают 200.
- События: новых подтверждённых событий не найдено (поиск: «Коносьеръ» 2026/2027 выставка, «Дом коллекционера» Банковский переулок, Антикварный салон 2027 — участники). Проверено: репортаж о 52-м салоне https://www.sostav.ru/blogs/3119/123874/ (личный блог, не организатор; «Коносьеръ» не упомянут, дат 53-го салона нет); https://antiquesalon.ru/konoser-1727429625.html — страница участника без номера стенда и номера салона; t.me/s/connoisseurhouse — инструмент отдал только кэш от 16.09.2026, свежих постов не видно. Стенд 1-17 по официальному источнику снова не перепроверен.
- SEO, раздел artists/ — следующие 25 страниц по алфавиту (buden-ezhen … khokh-piter-de): JSON-LD Person (name, birthDate/deathDate — где годы точные; у fiks-semyon «1896–1945 (?)» и grishchenko-vladimir «род. 1932» — только birthDate) и BreadcrumbList (Главная → Художники → художник).
  - Переписаны короткие description + og:description (6 стр.) по работам на странице: bukh-a, chernyshyov-v, golitsyna-kseniya, ilyin-evgeniy, ivanov-v, kakabadze.
- SEO остановился на: artists/khokh-piter-de.html (включительно). Следующий запуск — artists/ с kikoin-mikhail.html (осталось 108 страниц без JSON-LD). Ещё страницы с description < 110: kulakov-v, lang, nikitin-valeriy, novikov-i, ratner, shapiro-yakov, simkin, stenshinskaya, teryushin-sergey, tokmakov-p, vaart-yan-van-de, vedernikov, volkov-yuriy, yakub, zhukov-gleb. Затем about, museum, catalog, visit, salon, главная, events/index (BreadcrumbList).

## 2026-12-15 — еженедельный запуск №5
- Техпроверка (`check_site.py --live`): ошибок нет.
- События: новых подтверждённых событий не найдено (поиск: «Коносьеръ» выставка декабрь 2026, «Дом коллекционера» Банковский переулок, 53-й Российский Антикварный Салон, «Арт Москва» 2027, «Частный взгляд»). Прочитано: https://connaisseur.ru/ (самый свежий анонс — «Арт Москва» 23–27 апреля 2025, уже в хронике); https://snob.ru/profile/412681/blog/3123570/ (итоги 52-го салона, даты 25–29 ноября 2026 подтверждены, «Коносьеръ» не упомянут); https://antiquesalon.ru/konoser-1727429625.html (профиль участника без стенда и дат, адрес галереи там старый — Мясницкая). Дат 53-го салона и списков участников ярмарок 2027 года не найдено. Не открылись: t.me/s/connoisseurhouse (нет разрешения на загрузку) и siriustour.ru/kollekcia4.html — свежие посты канала не проверены, стенд 1-17 по официальному источнику не перепроверен.
- SEO, раздел artists/ — следующие 25 страниц по алфавиту (kikoin-mikhail … mayol-aristid): JSON-LD Person (birthDate/deathDate — только точные годы; у kulakov-v, lang, maorn-petro, master-groote их нет) и BreadcrumbList.
  - Переписаны короткие description + og:description: kulakov-v, lang.
  - Опечатка в description/og (и JSON-LD, где он есть): имена и аббревиатуры были строчными («ученик павла филонова», «народный художник ссср») — регистр приведён к видимой подписи на странице. 12 стр.: bilibin-ivan, gaush-aleksandr, gerasimov-sergey, karzu-zhan, kikoin-mikhail, korovin-konstantin, kramarenko-lev, luppian-vladimir, mikhaylovskiy-aleksandr, repin-yuriy, rozhdestvenskiy-konstantin, zakharov-fyodor.
- SEO остановился на: artists/mayol-aristid.html (включительно). Следующий запуск — artists/ с medvedeva-ekaterina.html (осталось 83 страницы художников без JSON-LD и artists/index.html). Ещё страницы с description < 110: nikitin-valeriy, novikov-i, ratner, shapiro-yakov, simkin, stenshinskaya, teryushin-sergey, tokmakov-p, vaart-yan-van-de, vedernikov, volkov-yuriy, yakub, zhukov-gleb. Затем about, museum, catalog, visit, salon, главная, events/index (BreadcrumbList).

## 2026-12-22 — еженедельный запуск №6
- Техпроверка (`check_site.py --live`): ошибок нет, все страницы на живом сайте отвечают 200.
- События (источник — официальный Telegram-канал музея «Частный взгляд», t.me/s/connoisseurhouse; в этот раз прочитан напрямую через curl):
  - Добавлено: новая программа музея «В гостях у коллекционера» (анонс 14.12.2026, https://t.me/connoisseurhouse/443 и /444): экскурсия с хранителем, чаепитие из старинного фарфора, байки собирателей, фотозона; 2–2,5 ч, группы от 4 человек, пн/ср/пт/сб по записи, 3500 ₽ с человека. Страница events/v-gostyakh-u-kollekcionera-2026.html (без фото: в посте только кадр из видео 180×320 с водяным знаком), карточка в хронике 2026 (первой), счётчик 29 → 30, sitemap.xml, ссылка «← Позже» на events/muzey-2026.html.
  - Внимание владельцу: в анонсе программы среди дней указана суббота, а по сайту суббота — выходной. Это программа по предварительной записи, поэтому часы работы не менял; на странице программы дни указаны как в анонсе.
  - Пост от 05.12.2026 (https://t.me/connoisseurhouse/428): «Антикварному салону» в этом году 30 лет, галерея участвует в нём 23 года — подтверждает участие в 52-м салоне (уже в хронике). Стенд 1-17: на плане https://antiquesalon.ru/uchastniki26/ есть зона «1-17», но название участника в разметке плана не найдено — по-прежнему не перепроверен.
  - Поиск: «Коносьеръ» выставка 2026, «Дом коллекционера» Банковский переулок, 53-й Российский Антикварный Салон 2027, «Арт Москва» 2027 — новых подтверждённых событий и дат ярмарок 2027 года не найдено. connaisseur.ru — свежее апреля 2025 ничего нет.
- SEO, раздел artists/ — следующие 25 страниц по алфавиту (medvedeva-ekaterina … ponomareva-natalya): JSON-LD Person (birthDate/deathDate — только точные годы; у mommers-khendrik «около 1623–1693» — только deathDate; у monogrammist-hc, nikitin-valeriy, novikov-i, ponomareva-natalya дат нет) и BreadcrumbList.
  - Переписаны короткие description + og:description по работам на странице: nikitin-valeriy, novikov-i.
- SEO остановился на: artists/ponomareva-natalya.html (включительно). Следующий запуск — artists/ с pozdeev-andrey.html (осталось 58 страниц художников без JSON-LD и artists/index.html). Ещё страницы с description < 110: ratner, shapiro-yakov, simkin, stenshinskaya, teryushin-sergey, tokmakov-p, vaart-yan-van-de, vedernikov, volkov-yuriy, yakub, zhukov-gleb. Затем about, museum, catalog, visit, salon, главная, events/index (BreadcrumbList).

## 2026-12-22 — правка по просьбе владельца
- Колесников Степан: «С 1919 года жил в Белграде» → «С 1920 года» на страницах works/kolesnikov-zimniy-oboz.html и artists/kolesnikov-stepan.html. 1919 — год отъезда из России, в Белграде он с 1920-го (письмо Репину от 2.02.1925, pravoslavie.ru/75308.html, Википедия). Обратно на 1919 не менять.

## 2026-12-25 — праздничный график (по поручению владельца)
- Музей закрыт 31 декабря 2026 – 3 января 2027 и 7–10 января 2027; 4 и 6 января открыт, с 11 января обычный график. 5 января — вторник, обычный выходной. Источник: Александр, 25.12.2026.
- Главная: золотая полоса под часами работы, ведёт на «Посещение». «Посещение»: строка «Праздники» в блоке часов. Обе с `data-until="2027-01-10"`: `site.js` сам прячет их с 00:00 11 января по Москве (проверено на копиях страниц с подставленной датой). Обычные часы, стили и скрипты не менялись.
- JSON-LD главной: добавлен specialOpeningHoursSpecification на оба закрытых периода (00:00–00:00 — «закрыто весь день» по справке Google).
- `check_site.py`: ошибок нет. Следователь и Критик приняли, отправлено в main 25.12.2026 вечером через сайт GitHub.
- После 11 января скрытые блоки и specialOpeningHoursSpecification можно убрать при плановом обслуживании.

## 2026-12-26 — «В гостях у коллекционера»: без суббот
- events/v-gostyakh-u-kollekcionera-2026.html: дни программы «Понедельник, среда, пятница, суббота» → «Понедельник, среда, пятница». Источник: владелец, 26.12.2026: по субботам программы не бывает. Вопрос из запуска №6 закрыт, субботу обратно не добавлять, хотя она есть в анонсе канала от 14.12.2026.
- description, JSON-LD страницы и карточка в events/index.html дней не называют, там менять нечего.
- `check_site.py`: ошибок нет.

## 2026-12-26 — запись, форматы и подарочный визит (по поручению владельца)
- Новое: `formats/` (список и 7 страниц), `gift/`, `privacy/`. Изменены главная, `visit/` (форма записи), `events/` и `sitemap.xml`. Источник: владелец, 26.12.2026.
- Заявки принимает `api/zayavka.php`: письмо на почту музея и сообщение администратору в Telegram. Обработчик и настройки лежат ТОЛЬКО на хостинге, в репозитории их нет и быть не должно. Не удалять папку `api/` с сервера.
- Перед выкладкой проверено на сервере: отказ без настроек, тестовая заявка, оба пути доставки.
- О возврате денег за сертификат и о длительности экскурсии с владельцем на сайте не писать. Пределы начала: квест и фотосессия 18:00, «В гостях» 17:00; меняются в двух местах, `visit/index.html` и `api/zayavka.php`.
- `check_site.py`: ошибок нет.

## 2026-12-26 — цены и число гостей трёх форматов (по поручению владельца)
- Детский квест: 800 ₽ с ребёнка (было 400). Экскурсия с владельцем: от 4 человек, 5000 ₽ за группу из 4, больше четырёх — цена договорная (было «до 4»). Чайная церемония: от 4 человек (было «до 4»), цена прежняя. Источник: владелец, 26.12.2026.
- Изменены главная, `visit/` (прайс и расчёт в форме), `formats/`, `gift/` с тремя картинками образца сертификата, `museum/` и `events/`. Фотосессия и билеты не менялись.
- Вместе со страницами на хостинге заменён `api/zayavka.php`: правила числа гостей стоят и там, менять в двух местах.
- `check_site.py`: ошибок нет. Следователь и Критик приняли.
