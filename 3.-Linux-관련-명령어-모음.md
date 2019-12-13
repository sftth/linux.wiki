## 1.리눅스 명령어 관련
#### 1.1 리눅스 서버 파일 및 폴더 전체 삭제
> `rm -rf ./*` 
#### 1.2 리눅스 폴더 복사
> `cp -r 원본폴더 목적지폴더`
#### 1.3 리눅스 폴더 이동
> `mv -r 원본폴더 목적지폴더`
#### 1.4 리눅스 폴더 삭제
> `rm -rf 폴더`
#### 1.5 리눅스 로그 보기
>  `tail -f log파일` <br>
> `tail -n 20 log파일` <br>
#### 1.6 리눅스 파일 이름변경
> `mv test test2`
#### 1.7 \r 제거
> `cat FILE | tr -d '\r' > FILE`
#### 1.8 리눅스 서버 LISTEN 중인 포트 확인
> netstat -tnlp
#### 1.9 touch 명령어
##### 1) 빈 파일 생성
> touch test.txt

## 2. Httpd 관련
#### 2.1 check httpd list
> `yum list httpd`
#### 2.2 install httpd
> `yum install httpd`
#### 2.3 설치 패키지확인
> `rpm -qa httpd`
#### 2.4 설치 경로검색
> `rpm -ql httpd`

## 3. 에러관련: /etc/httpd/modules/mod_jk.so: invalid ELF header
설치 버전: Apache 2.2.34 <br>
설치 방법: yum install httpd <br>
설치 경로: /etc/httpd (설치시 지정할 수 없음) <br>
에러 원인: /etc/httpd/modules/mod_jk.so의 버전이 apache 2.2.34와 맞지 않음.
해결 방법: 
> `https://archive.apache.org/dist/tomcat/tomcat-connectors/jk/binaries/linux/jk-1.2.28/x86_64/ 접속`<br>
> `mod_jk-1.2.28-httpd-2.2.X.so 다운로드`<br>
> `mod_js.so 이름변경<br>`
> `/etc/httpd/moduels/에 copy & paste`<br>

## 5. Postgre 관련
#### Postgresql 전체 테이블 조회
select tablename from pg_tables;
#### Postgresql 테이블 목록 가져오기
select * from pg_tables where tableowner = 'username';
#### Postgresql 전체 데이터베이스 조회
select datname from pg_database
#### Postgresql 사용자가 생성한 데이터베이스 목록 조회
select datname from pg_database where datistemplate = false
#### Postgresql 현재 db의 전체 스키마 조회
select nspname from pg_catalog.pg_namespace
## 6. JDK 관련
* TCServerMain : Unsupported major.minor version 52.0
This issue is because of Java version mismatch.<br>
Java Class Reference<br>
* J2SE 9 = 53
* J2SE 8 = 52
* J2SE 7 = 51
* J2SE 6.0 = 50
* J2SE 5.0 = 49
* JDK 1.4 = 48
* JDK 1.3 = 47
* JDK 1.2 = 46
* JDK 1.1 = 45 <br>
The error regarding the unsupported majaor.minor version is because during compile time you are using a higher JDK and a lower JDK during runtime.<br>
#### Linux Java version 확인
java -version
#### Linux 변경할 Java 목록 확인
update-alternatives --config java
## 7. Cassandra 관련
#### 7.1 cqlsh 버전 확인
pip list | grep cqlsh
#### 7.2 cassandra-driver 버전 확인
pip list | grep cass
