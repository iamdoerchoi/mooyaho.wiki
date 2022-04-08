# 개요
무야호 프로젝트는 하나의 RDS(DB)서버를 두고 5명의 팀원이 개발을 하고 있었다. 그리고 실제 서비스하는 서버도 그 RDS서버를 사용하고 있다. 하여 개발용과 서비스용은 따로 분리되어지는 게 맞다고 판단되어 각 로컬 환경에 DB서버를 구축해야 하고, 지금까지 쌓인 RDS 데이터를 각 로컬 DB 서버로 옮겨 테스트 환경을 구축하는 게 필요하다고 생각했다.

# 사전 환경 구축
로컬에 MySQL을 설치되어 있어야 한다.  
[Local DB 구성 가이드](https://github.com/joong8812/mooyaho/wiki/Local-DB-%EA%B5%AC%EC%84%B1-%EA%B0%80%EC%9D%B4%EB%93%9C) 참고

# Dump 방법 (Local DB가 docker 컨테이너일 경우)
## 1. docker MySQL container bash로 접속
```shell
$ docker exec -it <MySQL container ID> bash
```
container ID는 고유값이므로 모두가 다 다를 수 있다. 그리고 `$ docker ps`로 현재 실행중인 컨테이너의 ID를 알 수 있다.   
   
[나의 예시 - 아래 이미지 참고]
<img width="1063" alt="Screen Shot 2022-04-08 at 3 04 42 PM" src="https://user-images.githubusercontent.com/18342765/162374515-8d524ed2-3f9c-4a1b-9f23-c0685f2dc477.png">

## 2. AWS RDS로 부터 dump.sql 생성
```shell
$ mysqldump -h rds.host.name -u remote_user_name -p remote_db > dump.sql
```
[나의 예시]  
`$ mysqldump -h <AWS RDS Endpoint> -u admin -p mooyaho > dump.sql`
* AWS RDS Endpoint : DB_HOST (RDS url)


## 3. dump.sql(데이터) 로컬 DB에 넣기
```shell
$ mysqldump -u local_user_name -p local_db < dump.sql
```
[나의 예시]  
`$ mysqldump -u root -p mooyaho < dump.sql`

### 마무리
로컬 DB에 들어간 데이터를 확인 후 개발을 하면 된다 :)

### 참고
[AWS RDS dump하기](https://velog.io/@prayme/AWS-RDS-dump%ED%95%98%EA%B8%B0)