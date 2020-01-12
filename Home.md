정원사들 시즌4 출석부

## 01.설정. config.ini, users.yaml
[01.configuration](https://github.com/junho85/garden4/wiki/01.configuration)

## 02.Django 세팅
[02.Django](https://github.com/junho85/garden4/wiki/02.Django)

## 03.mongodb
[03.mongodb](https://github.com/junho85/garden4/wiki/03.mongodb)

## 06.cron
[06.cron](https://github.com/junho85/garden4/wiki/06.cron)

## 09.배포
[09.deployment](https://github.com/junho85/garden4/wiki/09.deployment)

## 11.slack message
[11.slack message](https://github.com/junho85/garden4/wiki/11.slack-message)

## API
* /attendance/users/ - 참석자 리스트를 불러옵니다.
* /attendance/api/users/<user> - user 의 출석 데이터를 불러옵니다.
  * e.g. /attendance/user/junho85 - junho85 의 출석 데이터를 불러옵니다.
* /attendance/collect/ - slack_messages 를 가져와서 db 에 넣습니다.
  * 구 collect_slack_messages.py
  * params
    * start yyyy-mm-dd
    * end yyyy-mm-dd
  * e.g. http://localhost:8000/attendance/collect/?start=2019-10-29&end=2019-11-01
* /attendance/csv/ - 출석부 csv 만들기
  * 구 generate_attendance_csv.py
  * slack_messages 의 데이터를 읽어서 출석부를 csv 를 생성합니다.
  * 이 값을 스프레드시트에 붙여 넣어서 사용합니다.
  * TODO API 결과로 가져올 수 있도록
* /attendance/get/<date> - 특정 날짜의 출석부 조회하기
  * http://localhost:8000/attendance/get/20191028

