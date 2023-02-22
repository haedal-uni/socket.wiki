
### JMeter
Apache에서 만든 자바로 만들어진 웹 어플리케이션 성능 테스트 오픈 소스

설치 및 사용하기 쉬울 것 같아서 사용

- Thread Group
  - Number of Threads(users) : 5
  - Ramp-up period(seconds) : 1
  - Loop Count : 1

- HTTP Request
path : `/join` (랜덤채팅 : 2명 랜덤으로 채팅)

- View Results Tree

![image](https://user-images.githubusercontent.com/74857364/220153569-8f305e55-9a3a-48c2-9968-3ecd1a86cb09.png)

![image](https://user-images.githubusercontent.com/74857364/220154106-0f436a96-6fd0-4c3c-b004-1ed734115ad8.png)

![image](https://user-images.githubusercontent.com/74857364/220154164-069af48d-be05-40b0-8fec-836d8b26afa4.png)

1번과 2번이 roomId가 같았고 3번과 4번의 roomId가 같았다. 나머지 한명은 남은 한명이 들어오지 않았기에 timeout이 되었다.

<br><br>

![image](https://user-images.githubusercontent.com/74857364/220155428-ac6c0f30-c9e6-47f7-9d92-08af10598ba5.png)

![image](https://user-images.githubusercontent.com/74857364/220155337-b32e2bef-8134-4fe5-ae7c-fd17c14d1ed4.png)

Sampler result에서 Load time과 Latency가 같게 나온 값도 있고 다르게 나온 경우도 있는데   
                  
같게 나온 경우에는 요청이 굉장히 짧게 끝났기 때문에 측정이 되지 않은 것이다.        

<br><br>

![image](https://user-images.githubusercontent.com/74857364/220155531-db60c769-59d9-4a3e-a4a7-02759227a7e7.png)

timeout된 Load time을 보면 20.9초로 길게 나와있는데 이는 내가 채팅방 대기 시간을 20초로 설정했기 때문이다.              
(원래는 분단위로 2명이 채워질때까지 대기를 하다가 인원이 채워지면 채팅방이 만들어지는 것으로 구현하려다가                 
test를 위해서 20초로 줄여놔서 20초 대기 후에 timeout이 된다.)