1. Мастер сборки TDLib для Python https://tdlib.github.io/td/build.html?language=Python
2. https://github.com/tdlib/td/blob/master/example/README.md#python описание, как работать с библиотекой, используя разные языки программирования
3. собранный файл требуется разместить в проекте
4. для взаимодействия использовать одну из библиотек python (https://github.com/tdlib/td/tree/master/example#python), например: 
* https://python-telegram.readthedocs.io/main/tutorial.html
* https://github.com/JunaidBabu/tdlib-python 
5. развернуть проект python3 -m venv NAME-PROJECT
6. скопировать в него tdlib
7. для Ubuntu 22 требуется фикс (https://stackoverflow.com/questions/72133316/libssl-so-1-1-cannot-open-shared-object-file-no-such-file-or-directory)
* wget http://nz2.archive.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.1f-1ubuntu2.23_amd64.deb
* sudo dpkg -i libssl1.1_1.1.1f-1ubuntu2.23_amd64.deb



Полезные материалы
https://core.telegram.org/tdlib/docs/classtd_1_1td__api_1_1send_message.html
