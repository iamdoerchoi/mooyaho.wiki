# 개요
웹어플리케이션을 개발할 때 DB를 사용한다면 Local 환경을 구성하여 개발하는 것이 좋다.

우리는 local에 직접 DB를 설치하지 않고 Docker image로 container를 만들어 local DB를 구성하도록 하겠습니다.

# 환경 구축
## 1. Docker 설치
* OS에 맞는 docker 설치 : https://www.docker.com/products/docker-desktop

## 2. 설치 확인
```shell
$ docker -v
```
위 명령어로 docker 버전을 확인 한다면 잘 설치가 되어진 것이다.

## 3. MySQL Docker image 다운로드
* 최신버전 mysql docker image 다운로드
```shell
$ docker pull mysql
```
* 특정 버전 image 다운로드
```shell
$ docker pull mysql:5.7.20
```

## 4. Docker image 다운로드 확인
```shell
$ docker images
```
`mysql` 이름으로 이미지가 리스트에 보인다면 다운로드 성공

## 5. MySQL 컨테이너 생성 및 실행
```shell
$ docker run --name <container name> -e MYSQL_ROOT_PASSWORD=<password> -d -p 3306:3306 mysql
```
저의 경우 예시
`$ docker run --name mooyaho-mysql -e MYSQL_ROOT_PASSWORD=qwe123 -d -p 3306:3306 mysql`

* 컨테이너의 이름은 `mooyaho-mysql`
* mysql root계정의 비밀번호는 `qwe123`
* `-p 3306:3306` 로컬의 3306포트를 컨테이너의 3306포트로 포워딩 해준다.
* `mysql` 의 이미지로 만든다.

## 6. MySQL 컨테이너 실행 확인
```shell
$ docker ps
```
* 아래와 같이 뜬다면 mysql 컨테이너가 실행중이다.
<img width="1046" alt="Screen Shot 2022-04-08 at 2 43 23 PM" src="https://user-images.githubusercontent.com/18342765/162372183-05548f08-71bd-470c-8655-6a44ce518501.png">

# Django DB 연결 정보
```python
DB_USER = 'root'
DB_PASSWORD = '<password>'
DB_HOST = '127.0.0.1'
```
위와 같이 변경하고 나머지는 동일하다

# 이후 해야 할 일
1. migrate 및 데이터 dump 할 데이터베이스 생성 - query `CREATE DATABASE mooyaho`
2. `python manage.py makemigrations`
3. `python manage.py migrate`

### 참고
[Docker를 이용하여 MySQL 설치하고 접속하기](https://happymemoryies.tistory.com/68)
