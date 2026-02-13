# Задание 1. Установка RabbitMQ
1.	Установка зависимостей
apt install -y curl gnupg apt-transport-https
2.	Установка RabbitMQ Server
apt install -y rabbitmq-server
3.	Включение Management Plugin (Web UI)
rabbitmq-plugins enable rabbitmq_management
4.	Перезапускаем
systemctl restart rabbitmq-server
5.	Создание пользователя
rabbitmqctl add_user admin admin123
rabbitmqctl set_user_tags admin administrator
rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"
 
<img width="1872" height="748" alt="image" src="https://github.com/user-attachments/assets/59f539db-b6ac-481e-81d5-2e99fb3c9a8a" />



# Задание 2. Отправка и получение сообщений
Для работы скриптов вам необходимо установить Python версии 3 и библиотеку Pika. Также в скриптах нужно указать IP-адрес машины, на которой запущен RabbitMQ, заменив localhost на нужный IP.
pip install pika

Подготовка Python 3 и Pika
1. sudo apt update
2. sudo apt install -y python3 python3-pip
3. python3 --version
4. pip3 --version
Установка библиотеки Pika:
5. pip3 install pika
<img width="811" height="574" alt="image" src="https://github.com/user-attachments/assets/5024538a-a704-4589-8109-ae2a1ea76229" />
<img width="810" height="577" alt="image" src="https://github.com/user-attachments/assets/7ba89384-9dfa-4eb1-9c69-301ebc3227fe" />

1. Готовим скрипты для демонстрации:
2. mkdir -p ~/rabbitmq_test
3. cd ~/rabbitmq_test
4. Файл producer.py (отправка сообщения)
<img width="555" height="602" alt="image" src="https://github.com/user-attachments/assets/1fc00ad7-1216-4725-bb41-f5ef7fa0b8c5" />
Файл consumer.py (получение сообщения)
<img width="498" height="557" alt="image" src="https://github.com/user-attachments/assets/73bc1373-30e2-4908-9596-512ba3142c52" />
Запуск по заданию
сначала запустим "отправку" и "получение"
python3 producer.py
<img width="1420" height="660" alt="image" src="https://github.com/user-attachments/assets/c30164bc-1576-47ec-a94a-48b97a237769" />
<img width="787" height="429" alt="image" src="https://github.com/user-attachments/assets/0bf533cf-c3d2-4989-a580-2aca322b39ab" />
######
# Задание 3. Подготовка HA кластера
1.  Пример содержимого hosts файла:
2.  $ cat /etc/hosts
3.  192.168.0.10 wim
4.  192.168.0.11 wim
5.  Также приложите вывод команды с двух нод:
6.  rabbitmqctl cluster_status
7.  Для закрепления материала снова запустите скрипт producer.py и приложите скриншот выполнения команды на каждой из нод:
8.  rabbitmqadmin get queue='hello'
9.  Cтавим на 2 ноду, тоже самое что и на первую:

# apt install -y curl gnupg apt-transport-https
# apt install -y rabbitmq-server
# Включаем Management Plugin (Web UI)
# rabbitmq-plugins enable rabbitmq_management
# Перезапускаем:
# systemctl restart rabbitmq-server
# Создаём пользователя:
# rabbitmqctl add_user admin admin123
# rabbitmqctl set_user_tags admin administrator
# rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"


# Далее вводим вот эти команду:
<img width="166" height="68" alt="image" src="https://github.com/user-attachments/assets/ad80f5ed-2b31-41c8-9fae-e79b19b2bc95" />
# получаем:
<img width="588" height="48" alt="image" src="https://github.com/user-attachments/assets/944182e7-4d59-420b-86d0-16119a3a66a4" />
после ввода команды из 2 задания, получаем:
<img width="169" height="40" alt="image" src="https://github.com/user-attachments/assets/bfec8c98-f642-431b-bf4f-defafd00f286" />

