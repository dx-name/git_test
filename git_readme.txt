НАСТРОЙКА ГИТА

GIT (установка и настройка)
	sudo add-apt-repository ppa:git-core/ppa
	sudo apt update
	sudo apt install git
  настройка (пишем в терминале)
	git config --global user.name "dxname"
	git config --global user.email "dxname@yandex.ru"
  проверка
	git config --global --list
  устанавливаем правильное окончание строк
	git config --global core.autocrlf input
	git config --global core.safecrlf warn
	git config --global core.quotepath off
  имя для основной ветки по умолчанию (main)
	git config --global init.defaultBranch main
  открываем  терминал в папке git создаём репозиторий
	git init
  добавляем файл в отслеживаемые
	git add README.md (добавляем нужный файл)
  создаем коммит
	git commit -m "Initial commit"


  команда позволяет увидеть отслеживаемые и неотслеживаемые файлы
	git status
