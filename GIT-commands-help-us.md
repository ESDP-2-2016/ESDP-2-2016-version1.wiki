HEAD - это ползунок где мы находимся в ветке.
SHA1 это хеш коммита.

git checkout "название файла"     отмена локальных изменений в проекте.
git checkout "хеш коммита"  переход HEAD на этот коммит

git reset --hard    отменит все локальные изменения в проекте
git reset --hard HEAD^ откатит на один коммит назад.
git reset --hard HEAD~n откатит последние n коммитов.
git reset --hard SHA1 вернет нас обратно к этому SHA1.     

git revert b712c3c    процедура возврата одного или нескольких коммитов, которые нужно стереть из удалённой ветки. Обозначить конкретный коммит можно с помощью его хеша.

git reflog покажет последние коммиты, откаты и т.д. Смотрим нужный SHA1 и запоминаем/копируем/переписываем. CTRL + Z выйти из этого меню

git branch "название ветки" создание новой ветки.
Если видите что ваша ветка зашла в тупик, удалить её можно с гитхаба.





Команды для gitignora
http://stackoverflow.com/questions/1139762/ignore-files-that-have-already-been-committed-to-a-git-repository
git rm -r --cached .
git add .
it commit -m ".gitignore is now working"
