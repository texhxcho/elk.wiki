# filebeat rpm 설치
~~~
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-6.1.2-x86_64.rpm
chmod 700 filebeat-6.1.2-x86_64.rpm
rpm -vi filebeat-6.1.2-x86_64.rpm
cd /etc/filebeat
vi  filebeat.yml
~~~