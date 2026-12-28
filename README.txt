ЭВАКУАТОР ШПОЛА 24/7 — статический сайт
========================================

Домен: https://evakuator-shpola.mrteleskop.com
Телефон: 067 503 39 73 (+380675033973)
Технологии: чистый HTML/CSS (без PHP, базы данных и сборки)


СТРУКТУРА САЙТА
---------------
index.html                  — главная страница (украинская версия, /)
ru/index.html               — главная страница (русская версия, /ru/)
articles/                   — 3 статьи на украинском:
  - vyklyk-evakuatora/
  - platforma-do-4-tonn/
  - vartist-evakuatora/
ru/articles/                — те же 3 статьи на русском языке
style.css                   — стили
evakuator.webp              — иллюстрация эвакуатора
favicon.svg, icon-192.png, icon-512.png, manifest.webmanifest — иконки и манифест
robots.txt                  — правила для поисковых роботов (ссылается на sitemap.xml)
sitemap.xml                 — карта сайта (все 8 страниц)
seo-notes.md                — карта ключевых запросов (служебный файл, на хостинг можно не загружать)


ЗАГРУЗКА НА ХОСТИНГ
-------------------
1. Загрузите содержимое этой папки (кроме README.txt и seo-notes.md) в корневую директорию домена evakuator-shpola.mrteleskop.com на хостинге.
2. Убедитесь, что сайт открывается по HTTPS: https://evakuator-shpola.mrteleskop.com/
3. Проверьте доступность служебных файлов:
   - https://evakuator-shpola.mrteleskop.com/robots.txt
   - https://evakuator-shpola.mrteleskop.com/sitemap.xml


GOOGLE SEARCH CONSOLE
---------------------
В <head> файла index.html уже добавлен метатег подтверждения права собственности (google-site-verification).
Не удаляйте его — он нужен, чтобы подтверждение оставалось активным.

После загрузки файлов на хостинг:
1. В Google Search Console нажмите «Подтвердить» для ресурса https://evakuator-shpola.mrteleskop.com/ (способ «Тег HTML»).
2. В разделе «Файлы Sitemap» отправьте адрес:
   https://evakuator-shpola.mrteleskop.com/sitemap.xml


ЛОКАЛЬНЫЙ ПРОСМОТР
------------------
Обычное открытие index.html двойным щелчком не поддерживает корневые пути (/style.css, /ru/ и т. д.).
Для локальной проверки запустите в этой папке:

  python -m http.server 8000

и откройте в браузере http://localhost:8000/


СМЕНА ДОМЕНА В БУДУЩЕМ
----------------------
Если сайт понадобится перенести на другой домен, замените https://evakuator-shpola.mrteleskop.com
на новый адрес во всех файлах *.html (главных и статей), в sitemap.xml и в robots.txt.
Это необходимо для корректных canonical, hreflang, Open Graph, Twitter Card и микроразметки Schema.org.
