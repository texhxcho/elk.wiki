Welcome to the elk wiki!

# grok debugger

## 기본적인 사용 방법
- 먼저 온라인 grok debugger 의 discover 에서 해당 로그 Raw 데이터를 넣어서 discover 버튼을 클릭함
- 이때 나온 결과 예시를 기반으로 필요한 필드에 %{grok패턴:내가사용할필드명} 을 입력해서 작업한다.

## 상세 사용법
- input 입력받는 부분에 대해 정의
- filter 필터링할 부분에 대해 정의
- output elasticsearch 에 넣어줄 부분 정의
~~~
input {
  beats {
    port => 5044
    host => "0.0.0.0"
  }
}

filter {
    grok {
      match => {
        "message" => "\[%{TIMESTAMP_ISO8601:dt}\] \[%{DATA:info}\] \[%{LOGLEVEL:loglevel}%{SPACE}\] \[%{JAVACLASS:class} %{NUMBER:line}\] - %{GREEDYDATA:msg}"
      }

    if [loglevel] == "ERROR" and [msg] =~ "^ERROR" {
       grok {
          match => { "msg" => "%{WORD} \(code : %{WORD:ecode}, message : %{DATA:emsg}\)" }
       }
    }

    mutate {
      remove_field => [ "beat", "input_type", "offset", "source", "prospector", info, "line", "@version", "dt", "emsg", "message", "pifsyslog", "DATA"]
    }
}

output {
    if [host] =~ "^STG" {
      if [pifToken] and [pifToken] != "" {
        if [CpReqRes] and [CpReqRes] != "" and [CpReqRes] =~ "^\[Cp" {
          elasticsearch {
            hosts => "localhost"
            index => "myservice2-%{+YYYYMMdd}"
            document_type => "myservice2"
          }
        }
      } else {
        elasticsearch {
          hosts => "localhost"
          index => "myservice1-%{+YYYYMMdd}"
          document_type => "myservice1"
        }
      }
    } else {
      elasticsearch {
        hosts => "localhost"
        index => "myservice-%{+YYYYMMdd}"
        document_type => "myservice"
      }
    }
    #stdout { codec => rubydebug }
}
~~~

## 예시1
### 원본 로그
~~~
[Weather Redis Client] cache_key : INDEX_UV, address : 서울특별시 중구 태평로1가
~~~
### 필터링 
~~~
%{SYSLOG5424SD} cache_key : %{WORD:weatherCacheKey}, address : %{GREEDYDATA:weatherAddress}
~~~

## 예시2
### 원본 로그
~~~
~~~
### 필터링
- (, ) 등의 escape 문자 앞에 반드시 \ 를 붙여줘야 하며
- json 데이터 파싱시 json {} filter 를 이용한 후 mutate { add_field => "" => "%{[a][b][c]}"} 를 이용한다. 
~~~
    if [msg] =~ "^AICloudRequest after DM" {
       grok {
          match => { "msg" => "AICloudRequest after DM\(json_type\) = %{GREEDYDATA:airequest}" }
       }
       json {
           source => "airequest"
           target => "parsedJson"
           remove_field=>["airequest"]
       }
       mutate {
           add_field => {
               "deviceTypeCode" => "%{[parsedJson][client][device_type_code]}"
               "domain" => "%{[parsedJson][workflow_information][domain]}"
               "intent" => "%{[parsedJson][workflow_information][intent]}"
               "wakeupWord" => "%{[parsedJson][request][client_status][wakeup_word]}"
               "asr_text" => "%{[parsedJson][originalEngineResult][0][text]}"
           }
           remove_field=>["parsedJson"]
       }
    }
~~~

- Json 데이터와 Json 이 아닌 데이터가 섞여 있는 경우 아래와 같이 처리함
- presentation= 이하가 Json 데이터임
~~~
    if [msg] =~ "^SwfResponse: SwfResponse" {
       grok {
          match => { "msg" => "SwfResponse: SwfResponse\(resultCode=%{GREEDYDATA}, presentation=%{GREEDYDATA:presentation}, workflowInformation=%{GREEDYDATA}" }
       }
       json {
           source => "presentation"
           target => "parsedJson"
           remove_field=>["presentation"]
       }
       mutate {
           add_field => {
               "tts" => "%{[parsedJson][presentation][command][tts]}"
           }
           remove_field=>["parsedJson"]
       }
    }
~~~



* 참고 : https://stackoverflow.com/questions/43232683/parsing-nested-json-string-in-logstash
https://discuss.elastic.co/t/how-to-grok-using-json-filter/94261
https://www.elastic.co/guide/en/logstash/current/plugins-filters-json.html
