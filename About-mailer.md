http://rusrails.ru/action-mailer-basics
в этой ссылке можно посмотреть как создать и сгенерировать рассыльщик
главное указать с какой почты будут отправляться письма для этого в
config/environments/development добавляем(development или production в зависимости
от надобности)

    config.action_mailer.default_url_options = { :host => 'http://localhost:3000' }

    config.action_mailer.delivery_method = :smtp

    config.action_mailer.smtp_settings = {
         address:              'smtp.gmail.com',
         port:                 587,
         domain:               'gmail.com',
         user_name:            'socialhubs2016@gmail.com',
         password:             'bishkek2016',
         authentication:       'plain',
         enable_starttls_auto: true  }

здесь мы вводим реальный email и в настройках email открываем доступ сторонним
приложениям