**Метатег title** сообщает поисковой системе, каким оптимизатор хотел бы видеть заголовок страницы сайта в выдаче. Роботы придают большее значение содержанию обычного тега **title**, поэтому в **meta title** рекомендуется прописывать максимально похожую информацию.

Информацию я взял по этому адресу [Meta tag](http://nithinbekal.com/posts/rails-page-titles/) 
Как добавить meta title? 
Нужно в ApplicationHelper написать этот метод:

    module ApplicationHelper
     def title(text)
       content_for :title, text
     end
    end

Теперь изменим тег заголовка в app/views/layouts/application.html.erb эту будет выглядеть так:

    <title>
     <%= if content_for?(:title) then yield(:title) + ' | ' end %>
     Название сайта
    </title>
    Здесь написано, что в шапке нашего сайта будем всегда заголовок страницы и название сайта.
 Если нету тега title у страницы, то будет только Название сайта. 


Далее мы установим еще 2 метода в  ApplicationHelper 

    def meta_tag(tag, text)
     content_for :"meta_#{tag}", text
    end

    def yield_meta_tag(tag, default_text='')
     content_for?(:"meta_#{tag}") ? content_for(:"meta_#{tag}") : default_text
    end
    Эти методы нам нужны для того что бы, передавать для Поисковых оптимизаторов, описание сайта 
или ключевые слова содержащие на этом сайте.
 для того что бы это работало нужно будет на странице application.html.erb написать следующее:

    <meta name='description'
      content='<%= yield_meta_tag(:description, 'Default description') %>' />
    <meta name='keywords'
      content='<%= yield_meta_tag(:keywords, 'defaults,ruby,rails') %>' />
   на наших внутренних страницах мы напишем:
    
    <% meta_tag :description, описание какой то текст содержащий информацию %>
    <% meta_tag :keywords, ключевые слова для  %>

### **Управление**
  Для того что бы управлять через Админ панель, добавлять или удалять слова и описание.
> **нам понадобиться сущность с полями description title keywords.**

 тогда не будет необходимости
добавлять на каждой странице:

    <% meta_tag :description, "описание какой то текст содержащий информацию" %>
    <% meta_tag :keywords,"ключевые слова для"  %>

   

   