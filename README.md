# xrMPE Launcher

## Последняя версия - 0.9.28

### Русский:

- Исправлен редкий вылет приложения при старте загрузки игры.
- Добавлена опция проверки целостности файлов игры.
- Добавлена возможность приостановки и возобновления загрузки файлов. Прогресс сохраняется при закрытии приложения.
- Исправлена ошибка, из-за которой приложение могло заново скачивать файлы, которые не требуют загрузки.
- Исправлено название карты `mp_military2`. Теперь игра работает с ней корректно.
- Исправлен процесс загрузки файлов и добавлена поддержка HTTP/2. Это должно немного увеличить скорость скачивания.
- Добавлена проверка наличия свободного места для игры перед её скачиванием.
- Исправлена ошибка, из-за которой при выборе Spacewar опции лаунчер некоротно считал, что файлы игры повреждены.

### English:

- Fixed a rare application crash when starting a game download.
- Added an option to verify the integrity of game files.
- Added the ability to pause and resume file downloads. Progress is saved when the application is closed.
- Fixed an issue where the application could re-download files that did not need to be downloaded.
- Fixed the name of the `mp_military2` map. The game now handles it correctly.
- Fixed the file download process and added HTTP/2 support. This should slightly improve download speeds.
- Added a check for available disk space before downloading the game.
- Fixed an issue where the launcher would incorrectly determine that the game files for Spacewar were corrupted.
