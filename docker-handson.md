
## Dockerの基本コマンド ##

* コンテナの起動 (イメージの名前がmy-phpの想定で、8890ポートへのアクセスをコンテナ内の80ポートへフォワードする)

`docker run -p 8890:80 my-php`

* 停止状態のすべてのコンテナの破棄。イメージを削除するわけではない。

`docker rm -f $(docker ps -a -q)`


## Docker Toolboxで注意する事 ##
* コンテナにアクセスするときは、localhostではなく192.168.99.100のIPアドレスを指定する。
```
yasu@dynamics MINGW64 ~
$ docker-machine.exe ls
NAME      ACTIVE   DRIVER       STATE     URL                         SWARM   DOCKER        ERRORS
default   *        virtualbox   Running   tcp://192.168.99.100:2376           v17.10.0-ce
```
