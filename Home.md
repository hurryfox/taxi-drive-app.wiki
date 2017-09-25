# Taxi drive app

## Запуск приложения: 
1. Сперва необходимо установить докер: https://www.docker.com/ . После этого, для удобства можно поставить portainer командой:

**centos**
<pre>
docker run -d --name portainer --restart always -p 9000:9000 --privileged -v /var/run/docker.sock:/var/run/docker.sock portainer/portainer:1.13.4
</pre>

**ubuntu**
<pre>
sudo docker run --name portainer -d -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock portainer/portainer:1.13.4
</pre>

Запуск portainer после перезагрузки:
<pre>
sudo docker start portainer
</pre>

2. Для запуска приложения необходимо запустить базу данных - используется Cassandra. Наиболее удобный способ запуска - через Docker.

<pre>
docker run --name cassandra --restart always -p 9042:9042 -v /my/own/datadir:/var/lib/cassandra -d cassandra:3.11
</pre>

3. Приложение запускается стандартным плагином для идеи SpringBoot (эта настройка осуществляется в Edit Configuration -> Application)

_Не забыть прописать профиль local_

4. Для прогона миграций используется migrate-to-cassandra плагин:

<pre>
gradlew migratorDropKeyspace - чистит базу, удаляя keyspace
</pre>
<pre>
gradlew migratorExecute - исполняет скрипты из ресурсов
</pre>
Примеры запросов можно посмотреть в коде контроллеров, тестировать удобно через Postman или AdvanceRestClient

