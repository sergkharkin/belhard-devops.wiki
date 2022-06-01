Создал директорию для работы с git:

    user@debian11-server:~$ mkdir belhard-git}

    cd belhard-git/

    git clone https://github.com/sergkharkin/belhard-devops

Вывод:

    Cloning into 'belhard-devops'...
    remote: Enumerating objects: 83337, done.
    remote: Counting objects: 100% (6/6), done.
    remote: Compressing objects: 100% (3/3), done.
    remote: Total 83337 (delta 1), reused 5 (delta 1), pack-reused 83331
    Receiving objects: 100% (83337/83337), 237.28 MiB | 7.00 MiB/s, done.
    Resolving deltas: 100% (7256/7256), done.`

Переход на ветку bh-devops-02-22:

    git checkout bh-devops-02-22

    cd belhard-devops
    git status

Вывод:

    user@debian11-server:~/belhard-git/belhard-devops$ git status 
    On branch master
    Your branch is up to date with 'origin/master'.

    nothing to commit, working tree clean

Переход на рабочую ветку:

    git checkout bh-devops-02-22