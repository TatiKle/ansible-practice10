# Практика 10. Настраиваемый сайт на nginx

Один плейбук делает каталог сайта, страницу и конфиг nginx по переменным, потом перечитывает конфиг nginx.

Переменные в playbook.yml:
- app_name - название сайта, оно попадает в заголовок страницы
- root_dir - каталог сайта
- nginx_port - порт на котором слушает nginx

Файлы:
- inventory.ini - сервер web1 и пользователь deploy
- playbook.yml - плейбук
- templates/nginx.conf.j2 - полный конфиг nginx
- templates/index.html.j2 - html страница
- ansible_site_log.txt - вывод всех команд
- screens - скрины

Запускала так:

```
ansible-playbook -i inventory.ini playbook.yml --syntax-check
ansible-playbook -i inventory.ini playbook.yml --check --diff -K
ansible-playbook -i inventory.ini playbook.yml -K
```

Сначала было название Weather App и порт 8080. Потом поменяла название на "Второе название" и порт на 8081, запустила плейбук еще раз. Новую страницу смотрела через ssh туннель:

```
ssh -f -N -L 9000:localhost:8081 deploy@127.0.0.1
curl http://localhost:9000
```

Что получилось:
- первый запуск changed=4, страница открывается на 8080
- после смены порта страница открывается через туннель на localhost:9000, там новое название, а 8080 больше не отвечает
- повторный запуск без изменений: каталог и оба шаблона ok, а перечитывание nginx снова changed, потому что reloaded выполняется каждый раз
