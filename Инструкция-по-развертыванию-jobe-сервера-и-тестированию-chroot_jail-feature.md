# Развертывание jobe сервера

## Клонирование репозитория

```
git clone https://github.com/mirrin00/jobe.git && git checkout chroot_feature
```

## Развертывание jobe сервера в docker контейнере
Сборка образа
```
cd jobe
docker build -t jobe .
```
Запуск контейнера (опция `--privileged` используется, поскольку по умолчанию выполнение команды mount внутри контейнера запрещено, но эта команда используется в `create_chroot_env.py` скрипте).
```
docker run --privileged -d -p 8080:80 --name jobe jobe
```
Далее, для запуска тестов, нужно войти в контейнер в интерактивном режиме
```
docker exec -it jobe /bin/bash
```

# Запуск тестов
## Создание chroot окружения

Перед запуском тестов нужно создать chroot окружение
```
cd /var/www/html/jobe
python3 create-chroot-env.py -mk test
```

Убедиться, что оно точно создалось, можно, выведя список директорий
```
ls /home/jobe/test
```

Результат должен быть такой:
```
bin  dev  etc  files  lib  lib64  proc  runs  sys  usr
```

## Запуск тестов
Тесты находятся в следующих файлах:
* `/var/www/html/jobe/testsubmit.py` - весь код выполняется в стандартном окружении (вне chroot jail)
* `/var/www/html/jobe/testsubmit_chroot.py` - является полной копией предыдущего файла с тестами, за исключением того, что ко всем тест кейсам добавляется в `"parameters"` следующее поле - `{"chroot_dir": "test"}` (является указанием серверу, что следует запускать код, присланный запросом, в chroot jail)
* `/var/www/html/jobe/test_chrootFeature.py` - содержит тесты нескольких программ, которые выполняются частично в исходном окружении (код шаблона/код учавствующий в проверке) и частично в chroot jail окружении (код студента). Один из тестов выводит на экран текущую директорию для программы-шаблона и программы-студента. В остальном, по большей части, содержит тесты коректности запросов на сервер.

1. Тестирование стандартного выполнения (вне chroot jail)
```
python3 testsubmit.py 
```

Ожидаемый вывод:
```
...
39 tests, 39 passed, 0 failed, 0 exceptions

Checking parallel submissions in C
Test good C hello world OK
Test good C hello world OK
Test good C hello world OK
Test good C hello world OK
Test good C hello world OK
Test good C hello world OK
Test good C hello world OK
Test good C hello world OK
Test good C hello world OK
Test good C hello world OK
All done

Testing a submission with an excessive cputime parameter
OK

```


2. Тестирование выполнения в chroot jail
```
python3 testsubmit_chroot.py
```

Ожидаемый вывод такой же, как и в пункте 1

3. Тестирование выполнения в разных окружениях и корректности запросов
```
python3 -m unittest test_chrootFeature.py
```

Ожидаемый вывод
```
...............#Current directory (student.py): /runs/jobe_6gwsqz
#Current directory (prog.py): /home/jobe/test/runs/jobe_6gwsqz

...
----------------------------------------------------------------------
Ran 18 tests in 2.998s

OK


```

