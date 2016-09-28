1) Скачиваем версию Firefox 46.0 отсюда https://ftp.mozilla.org/pub/firefox/releases/46.0/linux-x86_64/ru/. В этой же ссылке можно найти любую версию FIrefox.

2) Распаковываем скаченный архив в любое место на компьютере.

3) Запускаем Firefox и заходим в Меню, Настройки, Дополнительные, Обновления и выбираем пункт никогда не обновлять.

4) В проекте. В файле features/support/env.rb добавить:
require 'selenium-webdriver'
Selenium::WebDriver::Firefox::Binary.path='/home/maxim/firefox/firefox'

(Binary.path это путь до файла Firefox. Чтобы узнать путь до файла firefox, в терминале находясь в папке firefox наберите команду pwd)
(Откуда взял информацию https://gist.github.com/wbotelhos/3905937)