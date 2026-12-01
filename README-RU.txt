TAPDIM — iPhone PWA DEMO

Это веб-демоверсия, подготовленная для добавления на главный экран iPhone.
Она НЕ является нативным IPA-приложением и пока не подключена к серверу.

Публикация без компьютера:
1. Создайте бесплатный аккаунт GitHub в Safari: https://github.com
2. Создайте Public repository с именем tapdim-demo.
3. В репозитории нажмите Add file -> Upload files.
4. Загрузите ВСЕ файлы из этой папки в корень репозитория:
   index.html, manifest.webmanifest, sw.js,
   tapdim-icon-180.png, tapdim-icon-192.png, tapdim-icon-512.png.
5. Нажмите Commit changes.
6. Откройте Settings -> Pages.
7. В Build and deployment выберите Deploy from a branch.
8. Выберите branch main и folder /(root), затем Save.
9. Дождитесь публикации. Ссылка будет вида:
   https://ВАШ-ЛОГИН.github.io/tapdim-demo/
10. Откройте эту ссылку в Safari на iPhone.
11. Нажмите Share -> Add to Home Screen -> включите Open as Web App -> Add.

Ограничения:
- Заявки в демо не сохраняются на сервере.
- Нет реальной регистрации, чата, оплаты и push-уведомлений.
- Не публикуйте личные данные или секретные ключи в репозитории.
- Для настоящего backend нужны отдельная настройка Supabase и политики доступа.
