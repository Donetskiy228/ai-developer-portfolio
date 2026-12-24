# Portfolio — AI development

Статичне портфоліо українською мовою. Вебпроєкти відкриваються локально; у `assets/` додані Windows-збірка Prism Arcade та матеріали Blender.

## Перегляд

Відкрийте `index.html` у сучасному браузері. Для симуляції gravity і WebGL-демо потрібен локальний HTTP-сервер, якщо браузер обмежує скрипти з `file://`. Наприклад, у папці портфоліо можна виконати `node -e "require('http').createServer((q,s)=>require('fs').createReadStream('.'+(q.url==='/'?'/index.html':decodeURIComponent(q.url))).on('error',()=>{s.statusCode=404;s.end()}).pipe(s)).listen(8080)"`, після чого відкрити `http://localhost:8080`.

## Публікація

Папку можна завантажити в новий GitHub-репозиторій і ввімкнути GitHub Pages з гілки `main`, кореня репозиторію. Публічне посилання на Prism Arcade з'явиться після публікації цього репозиторію. Автор: Морозов Віталій, Telegram @NeChokoBoy. Ім'я та контакт уже додані до сайту.

## Вміст

- `index.html` — головна сторінка
- `projects/` — інтерактивні HTML-демо gravity і black hole
- `medical-content/` — приклади текстів для медичного онлайн-проєкту (портфоліо-приклади для Work.ua)
- `assets/` — Prism Arcade EXE, Blender-рендер, відео та `.blend`-сцени
