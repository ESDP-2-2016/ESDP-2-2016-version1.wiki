git checkout "название файла"     отмена локальных изменений в проекте

HEAD - это ползунок где мы находимся в ветке.
SHA1 это хеш коммита.

git reset --hard    отменит все локальные изменения в проекте
git reset --hard HEAD^ откатит на один коммит назад.
git reset --hard HEAD~n откатит последние n коммитов.
git reset --hard SHA1 вернет нас обратно к этому SHA1.     

git revert b712c3c    процедура возврата одного или нескольких коммитов, которые нужно стереть из удалённой ветки. Обозначить конкретный коммит можно с помощью его хеша.

git reflog покажет последние коммиты, откаты и т.д. Смотрим нужный SHA1 и запоминаем/копируем/переписываем. CTRL + Z выйти из этого меню

git branch -D название "ветки"   удаление ненужной ветки. Надо чтобы вы не были в ней. test2 это имя.
Не пашет!!!! Хоть и пишет что удалил. Ветки удаляются с гитхаба.





Команды для gitignora
http://stackoverflow.com/questions/1139762/ignore-files-that-have-already-been-committed-to-a-git-repository
git rm -r --cached .
git add .
it commit -m ".gitignore is now working"
