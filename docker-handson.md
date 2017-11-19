
## Dockerの基本コマンド ##

* コンテナの起動 (イメージの名前がmy-phpの想定で、8890ポートへのアクセスをコンテナ内の80ポートへフォワードする)

`docker run -p 8890:80 my-php`

* 停止状態のすべてのコンテナの破棄。イメージを削除するわけではない。

`docker rm -f $(docker ps -a -q)`

* ベースOS側のファイルシステムをマウントする場合はこんな感じ

`docker run -v /c/Users/ebi/Desktop/testdir:/usr/local/apache2/htdocs -p 8888:80 -d httpd`

* 稼働中のコンテナにSSHのようにアクセスする 

`docker exec -it NAME /bin/bash`

## Docker Toolboxで注意する事 ##
* コンテナにアクセスするときは、localhostではなく192.168.99.100のIPアドレスを指定する。Docker Toolboxは、内部でDocker MachineでDockerホストを作成し、そこでコンテナを起動するが、そのデフォルト設定が192.168.99.100。
```
yasu@dynamics MINGW64 ~
$ docker-machine.exe ls
NAME      ACTIVE   DRIVER       STATE     URL                         SWARM   DOCKER        ERRORS
default   *        virtualbox   Running   tcp://192.168.99.100:2376           v17.10.0-ce
```
