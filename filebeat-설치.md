# filebeat 설치

## rpm 설치
~~~
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-6.1.2-x86_64.rpm
chmod 700 filebeat-6.1.2-x86_64.rpm
rpm -vi filebeat-6.1.2-x86_64.rpm
cd /etc/filebeat
vi  filebeat.yml
~~~

## 설정
- yml 파일이므로 indent 에 주의
~~~
filebeat.prospectors:
- type: log
  enabled: true

  paths:
    - /myservice/service.log

  multiline.pattern: '^\['
  multiline.negate: true
  multiline.match: after

logging.level: info
logging.files:
  path: /var/log/filebeat
  name: filebeat.log
  keepfiles: 7
  permissions: 0644

#----------------------------- Logstash output --------------------------------
output.logstash:
  hosts: ["xx.xx.xx.xx:5044", "xx.xx.xx.xx:5044"]
~~~


* https://www.elastic.co/guide/en/beats/filebeat/current/index.html