Установка Angular на windows:
1. Install Node JS with default settings for everything https://nodejs.org/en/download/
1. Download Visual Studio Code: https://code.visualstudio.com/download
1. Open PowerShell in admin mode. Install Angular CLI: `npm install -g @angular/cli`
1. Изменить политику выполнения для PowerShell. Для этого запускаем PS от имени администратора, вставляем `Set-ExecutionPolicy RemoteSigned` подтверждаем действие для всех, нажимаем - А
1. Navigate to the folder where you want to make your angular app. I went to my C:/ directory in my PowerShell to run the following command. I am calling mine “my-new-angular-app” but you can name it anything you like.
`ng new my-new-angular-app`
1. Для того, чтобы запустить приложение вводим `ng serve`
1. Проверить запущенный проект `http://localhost:4200/`





