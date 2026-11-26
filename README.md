# Backend Development with Agentic AI — прототип редизайну сторінки курсу

> **Unofficial redesign prototype prepared for internal review. Source content: SoftServe Academy.**
> Це не офіційна й не production-сторінка SoftServe. Сторінка має `noindex, nofollow`.

## Мета
Запропонувати SoftServe Academy оновлену структуру й дизайн сторінки курсу: ясніша відповідь на запитання «що це, для кого, чого навчусь, що створю, скільки коштує, як зареєструватися», позиціонування «від AI-assisted coding до контрольованої Agentic Story Delivery».

## Джерела
- Основна (факти): https://career.softserveinc.com/uk-ua/technology/course/backend-development-with-agentic-ai
- Референс (IA/UX): https://career.softserveinc.com/en-us/landings/complete-course-enterprise-software-engineer
- Референс (IA/UX): https://yurkovskiy.github.io/ESE/ese-course.html
- Внутрішній контекст курсу (позиціонування) — не публікується в репозиторії

Пріоритет: `course-context.md` для змісту/позиціонування → офіційна сторінка для оперативних фактів → референси лише для UX.

## Стек
Semantic HTML, сучасний CSS, ~80 рядків vanilla JS. Без build-інструментів, CDN, аналітики, зовнішніх шрифтів чи зображень.

## Структура
```
index.html            головна сторінка
styles.css            стилі
script.js             мобільне меню, плавна навігація, active state, sticky CTA
404.html              сторінка 404 для GitHub Pages
assets/favicon.svg    локальна favicon
docs/page-analysis.md аналіз трьох сторінок і IA
docs/content-questions.md  питання до контенту
(локально, не публікуються: docs/course-context.md — внутрішній контекст курсу, docs/main-prompt.md — вихідне завдання)
```

## Локальний запуск
```bash
python -m http.server 8000
# відкрити http://localhost:8000/
```
Щоб перевірити роботу в підкаталозі (як на GitHub Pages), запустіть сервер з батьківської папки й відкрийте `http://localhost:8000/<назва-папки>/`.

## Перевірка
```bash
npx lighthouse http://localhost:8000/ --only-categories=accessibility,best-practices,seo,performance --view
grep -n "TODO(content-review)" index.html   # відкриті питання до контенту
```
Вручну: Tab-навігація, FAQ з клавіатури (Enter/Space), ширини 320/375/768/1440 px, `prefers-reduced-motion`.

## Публікація на GitHub Pages (виконує власник репозиторію)
```bash
git add .
git commit -m "Add course page redesign prototype"
git push -u origin main
```
Далі: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save.** Сайт з'явиться за адресою `https://USERNAME.github.io/REPOSITORY/`. Усі шляхи відносні, тож subpath працює.

## Рішення щодо дизайну
- Темний hero + світлі секції для читання; лаймовий акцент як у референсі, але без брендових активів SoftServe.
- Картка «Коротко про курс» у hero — відповідь на ключові запитання за 5 секунд.
- Workflow-візуалізація (User Story → … → Human approval → PR) і шари harness (власний SVG).
- Програма розбита на «Build the harness» (сесії 1–3) і «Use the harness» (4–6).
- FAQ на нативному `<details>` — працює без JS і з клавіатури.
- Без countdown, форм, відгуків, партнерів, логотипів, статистики.

## Контентні припущення
- 6 сесій (за розкладом і планом), хоча офіційний текст каже «5 сесій».
- Заяву «3–5 разів швидше» не використано.
- Реєстрація: основний CTA веде на офіційну сторінку; пряме посилання на реєстрацію — другорядне, бо статус реєстрації неясний.
- Концепції harness/validation gates/review agent взято з `course-context.md`; в офіційному плані їх немає.
- Повний перелік — `docs/content-questions.md`.

## Відомі обмеження
- Дані (ціна, дати, статус реєстрації) — знімок на 2026-11-26.
- Немає зображень ментора, логотипа та брендових шрифтів.
- Lighthouse і перевірка в Chrome виконувались лише локально.

## Checklist перед передаванням на review
- [ ] Перевірити ціну, дати, час, часовий пояс, статус реєстрації й URL
- [ ] Закрити питання з `docs/content-questions.md`
- [ ] Узгодити програму сесій з внутрішнім планом
- [ ] Пройти сторінку з клавіатури та на телефоні
- [ ] Переконатися, що notice і footer disclaimer видимі
- [ ] Отримати дозвіл на публікацію та push
