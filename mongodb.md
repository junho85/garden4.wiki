## docker 로 설치 하기
docker 로 설치하면 간단하다.
```
docker run --name mymongo -p 127.0.0.1:27017:27017 -d mongo
```


```
docker exec -it mymongo /bin/bash
```

stop
```
docker stop mymongo
```

start
```
docker start mymongo
```

삭제
```
docker rm mymongo
```

```
sudo systemctl start docker
sudo systemctl stop docker
```

## create database
use garden 하면 garden database 가 생성된다.
```
use garden
```

## create collection
```
db.createCollection("slack_messages")
db.slack_messages.createIndex({ts:1}, {unique: true})
```

## slack_messages



## backup
### commits
* 유저별 커밋 내역들
* user
  * commits

### attendance
* 출석부
* dates
  * users
    * commits
* slack 메시지 올라오지 않은 케이스를 위해 수작업으로 넣어 준다면 type 이 필요할듯.
