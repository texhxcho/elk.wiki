Welcome to the elk wiki!

# grok debugger
## 예시
### 원본 로그
~~~
[Weather Redis Client] cache_key : INDEX_UV, address : 서울특별시 중구 태평로1가
~~~
### 필터링 
~~~
%{SYSLOG5424SD} cache_key : %{WORD:weatherCacheKey}, address : %{GREEDYDATA:weatherAddress}
~~~
