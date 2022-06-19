# Django
## Проект 1
https://www.python.org/downloads/

### Настройка ПК

1. Установить Python3 на ПК 
https://www.python.org/downloads/

2. Установка PIP и VENV (виртуальное кружение)
Полезное видео про Виртуальное окружение в Python, Менеджер пакетов PIP, Файл requirements.txt
https://www.youtube.com/watch?v=rsG1Y5k-9jo
для Windows
**py -m pip install --upgrade pip**
**py -m pip install --user virtualenv** (прописать указанный в варнинге путь в Path)

для *nix
python3 -m pip install --user --upgrade pip
python3 -m pip install --user virtualenv

3. создать в проекте VENV и активировать
Предварительно требуется разрешить выполнение скриптов в PowerShell - Изменить политику выполнения для PowerShell. Для этого запускаем PS от имени администратора, вставляем Set-ExecutionPolicy RemoteSigned подтверждаем действие для всех, нажимаем - А
python.exe -m venv venv
.\venv\Scripts\Activate





