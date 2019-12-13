
## 4. Apache & Tomcat 연동

#### 4.1 mod_jk다운도르 및 설정
- https://archive.apache.org/dist/tomcat/tomcat-connectors/jk/binaries/에서 mod_jk 다운로드 <br>
- $APACHE_HOME/modules 디렉토리에 복사<br>
- httpd.conf 파일의 LoadModule 부분에 mod_jk Module을 추가<br>
> `LoadModule jk_module modules/mod_jk.so`

#### 4.2 workers.properties파일 설정
- workers.properties 파일 설정<br>
- $APACHE_HOME/conf/workers.properties 파일을 아래 예제와 같이 생성
>`worker.list=sample`<br>
>`# 톰캣 server.xml 파일 AJP/1.3 Connector의 Port를 입력한다.`<br>
>`worker.sample.port=8009`<br>
>`# 톰탯 server 호스트`<br>
>`worker.sample.host=localhost`<br>
>`# 아파치 + 톰캣 통신 프로토콜`<br>
>`worker.sample.type=ajp13`
- workers.properties 파일은 일반적으로 httpd.conf 파일과 같은 디렉토리에 위치<br>

#### 4.3 workers.properties 경로 지정
- httpd.conf파일에 workers.properties파일 경로를 지정
> `# workers.properties 파일 추가`<br>
> `JkWorkersFile conf/workers.properties`<br>

#### 4.4 VirtualHost 설정 변경
- $APACHE_HOME/conf/vhosts/extra/httpd-vhost.conf 파일의 VirtualHost의 DocumentRoot를 Tomcat 디렉토리로 변경<br>
- JkMount 설정을 추가
> `NameVirtualHost *:80`<br>
> `<VirtualHost *:80>`<br>
>     `ServerName test.apache.org`<br>
>     `DocumentRoot C:\dev\apache-tomcat-6.0.32webapps\ROOT `<br>
>  `# URL중 jsp로 오는 Request만 Tomcat에서 처리 함`<br>
>  `# sample은 workers.properties에서 등록한 worker이름`<br>
> `JkMount  /*.jsp  sample   `<br>

`# servlet 예제 실행을 위해서 추가`<br>
> `JkMount  /examples/* sample`<br>
> `</VirtualHost>`<br>

#### 4.5 Tomcat의 server.xml수정
- <Context> 태그의 docBase 디렉토리를 Apache HTTP Server 설정과 동일하게 Tomcat 서버의 webapps/ROOT 디렉토리를 절대경로로 지정
> `<Host name="localhost"  appBase="webapps"`<br>
>            `unpackWARs="true" autoDeploy="true"`<br>
>            `xmlValidation="false" xmlNamespaceAware="false">`<br>
>  `<Context path="" docBase="C:\dev\apache-tomcat-6.0.32\webapps\ROOT" reloadable="true"/>`<br>
>  `..`<br>
> `</Host>`<br>
#### 출처 : http://wiki.gurubee.net/pages/viewpage.action?pageId=26739703&