# Install postgresql v16

```sh
sudo sh -c 'echo "deb https://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get -y install postgresql
```
# Streaming replication

## Master node
Master node дээрх postgresql-руу postgres хэрэглэгчээр орно. 
```sh
sudo -u postgres psql
```

Postgres хэрэглэгч дээр password тавьж өгнө.

```sh
ALTER USER postgres WITH PASSWORD 'password';
```
Streaming replication хийхэд replication хэрэглэгч хэрэгтэй тул үүсгэх хэрэгтэй. 

```sh
CREATE ROLE replica_user WITH REPLICATION LOGIN PASSWORD 'P@ssword321';
```

```sh
postgres-# \q
```

Одоо postgresql.conf дээр хэдэн тохиргоо хийх шаардлагатай.

```bash
sudo vim /etc/postgresql/16/main/postgresql.conf
```

`listen_addresses` тохиргоог хийх хэрэгтэй энэ нь postgresql ямар IP address-уудийг сонсох тохиргоо юм.

```sh
listen_addresses = '*'
```

Дараа нь wal_level тохиргоо
Энэ нь ямар хэмжээний мэдээлэл write ahead log ([WAL](https://www.postgresql.org/docs/current/runtime-config-wal.html)) дээр бичигдэх  тохиргоо юм. 

```sh
wal_level = logical
```

-   **`minimal`**: Хамгийн бага хэмжээнийх ба postgresql унахад recover хийхэд хангалттай мэдээлэл байдаг боловч replication хийхэд тохиромжгүй.
-   **`replica`** ( version 10-аас өмнө `hot_standby` гэдэг байсан): Physical replication хийхэд  хангалттай мэдээлэл байна.
-   **`logical`**: Physical replication хийхэд шаардлагатай бүх зүйлээс гадна logical replication дэмжихэд шаардлагатай мэдээллийг багтаасан байдаг.

Дараагийн тохиргоо бол `wal_log_hints`  дата consistency болон recovery reliability нилээн чухал үед тохируулснаар wal дээр илүү их мэдээлэл хадгална.

```sh
wal_log_hints = on
```

`pg_hba.conf` дээрх тохиргоо.
```bash
sudo vim /etc/postgresql/16/main/pg_hba.conf
```

slave node нь master node-рүү хандах боломжийг нээнэ.

```bash
host  replication   replica_user  192.168.2.32/24   md5
```

```sh
host    all             all             0.0.0.0/0            scram-sha-256
```

```bash
sudo systemctl restart postgresql
```

## Slave node

Postgresql эхлээд зогсооно.

```bash
sudo systemctl stop postgresql
```

Master node дээрх data-г slave node дээр байрлуулах тул хоослоно.

```bash
sudo rm -rv /var/lib/postgresql/16/main/
```

`pg_basebackup` command-аар data-гаа зөөнө.

```bash
sudo pg_basebackup -h 192.168.2.30 -U replica_user -X stream -C -S replica_1 -v -R -W -D /var/lib/postgresql/16/main/
```
Дараа нь хуулсан data дээр slave node-ийн ownership тохируулна.

```bash
sudo chown postgres -R /var/lib/postgresql/16/main/
```

Postgresql-ээ асаана.

```bash
sudo systemctl start postgresql
```


## Check

Master node дээрээ postgres-рүүгээ орно.

```bash
sudo -u postgres psql
```

`pg_stat_replication` table нь replication-ний тухай мэдээлэл байдаг тул select хийж харна.

```sql
SELECT client_addr, state
FROM pg_stat_replication;
```



