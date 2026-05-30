# Домашнє завдання 5
# Завдання 1
# 1.   ubuntu@ubuntu:~$ ip a  
Мережевий інтерфейс має локальну IP-адресу 10.0.2.15

# 2.ubuntu@ubuntu:~$ ping 8.8.8.8
Доступ до інтерфейсу є, вузол 8.8.8.8 успішно відповів на ping

# 3.ubuntu@ubuntu:~$ ss -tulpn
У системі є відкриті порти, що слухають підключення. Наприклад, на локальному інтерфейсі 127.0.0.1 активовано порт 631

# Завдання 2
# 1. ubuntu@ubuntu:~$ ssh-keygen

# 2. ubuntu@ubuntu:~$ ssh-copy-id ubuntu@localhost

# 3. ubuntu@ubuntu:~$ nano ~/.ssh/config
Host myserver
    HostName localhost
    User ubuntu
    IdentityFile ~/.ssh/id_rsa
ubuntu@ubuntu:~$ chmod 600 ~/.ssh/config

# 4, 5 ubuntu@ubuntu:~$ ssh myserver
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0-40-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro
 
Пароль не запитувався

# Завдання 3
# 1. ubuntu@ubuntu:~$ echo "test" > test.txt

# 2.ubuntu@ubuntu:~$ scp test.txt ubuntu@localhost:/home/ubuntu/
test.txt                                      100%    5     5.1KB/s   00:00    

# 3. ubuntu@ubuntu:~$ ssh myserver
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0-40-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro


Last login: Sat May 30 17:07:46 2026 from 127.0.0.1
ubuntu@ubuntu:~$ mkdir -p ~/sync_folder
ubuntu@ubuntu:~$ exit
logout
Connection to localhost closed.

# 4. ubuntu@ubuntu:~$ rsync -av ./ myserver:~/sync_folder/

# 5. ubuntu@ubuntu:~$ sftp myserver
Connected to myserver.
sftp> cd sync_folder
sftp> ls
test.txt  
sftp> exit

