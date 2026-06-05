> control-service는 Kafka에 차량 상태를 발행하고,  
> dispatch-service는 Kafka 메시지를 소비해 Redis GEO를 갱신하는 구조 정리

---

## 들어가며

Kafka를 처음 인프라에 올리려고 했을 때 가장 먼저 든 생각은 이거였다.

> “우리 서비스가 이미 ECS Fargate에서 돌고 있는데, Kafka broker도 그냥 컨테이너로 띄우면 되지 않을까?”

처음에는 꽤 괜찮아 보였다.  
Kafka도 Docker 이미지로 실행할 수 있고, ECS도 컨테이너를 관리해주는 서비스니까 자연스럽게 그렇게 생각했다.

그런데 막상 Kafka broker를 운영 관점에서 보니까 생각보다 단순하지 않았다.

이번 프로젝트에서는 최종적으로 이렇게 나눠서 보기로 했다.

```text
control-service  → ECS Fargate, Kafka producer
dispatch-service → ECS Fargate, Kafka consumer
Kafka broker     → EC2 1대 + Docker + EBS + Cloud Map
```

`control-service`와 `dispatch-service` 같은 애플리케이션은 ECS Fargate에 올리기 괜찮았다.  
반면 Kafka broker는 고정된 broker ID, 네트워크 주소, 디스크, 장애 복구까지 같이 봐야 했다.

정리하면 Kafka broker는 이런 것들을 챙겨야 했다.

```text
- broker identity
- 고정 네트워크 주소
- persistent storage
- log directory 관리
- advertised.listeners 설정
- 장애 발생 시 복구 절차
```

그래서 이번 글에서는 Kafka broker를 ECS Fargate에 올리지 않고, EC2에 직접 구축하기로 한 이유를 정리해보려고 한다.

다만 결론부터 말하면, EC2를 선택한 가장 큰 이유는 비용이었다.  
MSK가 운영 편의성 면에서 더 좋은 선택지라는 점은 분명했다.  
하지만 현재 규모에서 Kafka를 24시간 유지하려고 보니, managed Kafka의 고정비가 꽤 부담스럽게 느껴졌다.

그래서 이번에는 EC2 단일 broker로 작게 시작하기로 했다.

---

## 현재 Kafka 사용 흐름

먼저 현재 프로젝트에서 Kafka가 어떻게 쓰이는지부터 정리해보면 이렇다.

```text
[control-service]
     |
     | Kafka vehicle-data-topic 발행
     v
[Kafka broker on EC2]
     |
     | consume
     v
[dispatch-service Kafka consumer]
     |
     | idle / relocating        → GEOADD
     | moving_to_pickup/driving → ZREM
     v
[ElastiCache Valkey]
     |
     | GEOSEARCH
     v
[dispatch-service 배차 API]
```

여기서 중요한 건 Kafka broker가 Valkey에 직접 쓰는 구조가 아니라는 점이다.

`control-service`는 차량 상태 데이터를 Kafka topic으로 발행한다.  
`dispatch-service`는 해당 topic을 소비해서 Redis GEO에 차량을 저장하거나 제거한다.

현재 역할을 나누면 다음과 같다.

| 컴포넌트 | 역할 |
| --- | --- |
| control-service | 차량 상태를 Kafka에 발행 |
| Kafka broker | `vehicle-data-topic` 메시지 전달 |
| dispatch-service Kafka consumer | 차량 상태 메시지를 소비해 Redis GEO 갱신 |
| ElastiCache Valkey | 배차 후보 차량 위치 캐시 |
| dispatch-service 배차 API | Redis GEO에서 가까운 차량 조회 |

즉, Kafka는 차량 상태 이벤트를 전달하는 통로이고, Redis GEO 갱신 책임은 `dispatch-service`에 있다.

---

## Kafka Broker는 웹 서버처럼 가볍게 다루기 어려웠다

일반적인 API 서버는 비교적 단순하게 운영할 수 있다.

예를 들어 API 서버 task가 죽으면 새 task가 뜨고, 로드밸런서가 새 task로 요청을 보내면 된다.  
task IP가 바뀌어도 큰 문제가 없는 경우가 많다.

상태는 보통 외부 저장소에 맡긴다.

```text
- RDS
- Redis
- S3
- Kafka
- 외부 API
```

그래서 API 서버는 “죽으면 다시 띄우면 된다”는 방식으로 운영하기 쉽다.

Kafka broker는 조금 달랐다.

Kafka broker는 topic 데이터를 디스크에 저장하고, producer와 consumer가 접속할 broker 주소도 안정적으로 제공해야 한다.  
현재 프로젝트는 단일 broker 구성이지만, 이 단일 broker도 broker ID, log directory, advertised listener가 흔들리면 producer/consumer 연결에 영향을 줄 수 있다.

여기서 생각이 조금 바뀌었다.

```text
Kafka broker를 컨테이너로 실행할 수는 있다.
하지만 Fargate에서 편하게 운영할 수 있는지는 따로 봐야 한다.
```

실행 가능성과 운영하기 좋은지는 다르게 봐야 했다.

---

## ECS Fargate가 Kafka Broker와 애매했던 이유

ECS Fargate는 정말 편하다.

서버를 직접 관리하지 않아도 되고, task 단위로 애플리케이션을 띄울 수 있다.  
API 서버나 worker를 운영할 때는 이 장점이 크게 느껴진다.

특히 이런 서비스에는 Fargate가 잘 맞는다.

```text
- API server
- batch worker
- notification worker
- control-service 같은 Kafka producer application
- dispatch-service 같은 Kafka consumer application
```

이런 애플리케이션은 task가 죽어도 새 task가 뜨면 된다.  
CPU나 메모리 사용량을 보고 scale out, scale in하기도 쉽다.

그런데 Kafka broker는 조금 달랐다.

Kafka broker에는 “새 task를 빨리 띄우는 것”보다 “같은 broker가 같은 정체성과 같은 데이터를 계속 유지하는 것”이 더 중요했다.

---

## 1. Broker identity를 안정적으로 유지해야 했다

Kafka broker는 고유한 broker ID를 가진다.

```properties
broker.id=1
```

처음에는 그냥 숫자 하나처럼 보이지만, 이 값은 Kafka가 broker를 식별하는 기준이 된다.

Kafka broker 입장에서는 이런 조건이 중요했다.

```text
나는 broker-1이다.
나는 항상 같은 data directory를 사용한다.
나는 항상 같은 주소로 접근 가능해야 한다.
```

그런데 Fargate task는 고정 서버보다는 필요할 때 새로 뜨는 task에 가깝다.  
task가 재시작되거나 교체될 수 있고, task 단위의 네트워크 정체성을 Kafka broker가 원하는 수준으로 안정적으로 가져가기가 애매했다.

Kafka broker에는 이런 설정들이 중요하다.

```properties
broker.id=1
log.dirs=/var/lib/kafka/data
advertised.listeners=PLAINTEXT://broker-1.internal:9092
```

특히 `advertised.listeners`는 producer와 consumer가 broker에 접속할 때 사용하는 주소다.  
이 주소가 흔들리면 client가 broker를 찾는 과정에서 문제가 생길 수 있다.

그래서 Kafka broker는 “컨테이너 하나 새로 띄우면 되는 서비스”처럼 보기 어려웠다.  
고정된 정체성을 가진 서버처럼 다뤄야 했다.

---

## 2. Kafka log 저장소는 계속 유지되어야 했다

Kafka는 메시지를 append-only log 형태로 디스크에 저장한다.

여기서 broker의 disk는 잠깐 쓰고 버리는 공간이 아니다.  
topic 데이터, consumer가 읽어갈 메시지, retention 정책이 모두 broker의 log directory와 연결된다.

Fargate도 task storage 옵션은 있다.  
하지만 Kafka broker 관점에서 중요한 건 단순히 디스크를 붙일 수 있는지가 아니었다.

우리가 봐야 했던 질문은 이런 쪽이었다.

```text
- broker의 data directory를 계속 유지할 수 있는가?
- broker가 내려갔다가 다시 떠도 같은 데이터를 볼 수 있는가?
- broker ID와 storage를 예측 가능한 방식으로 묶을 수 있는가?
- 장애 상황에서 복구 흐름을 사람이 이해하고 제어할 수 있는가?
```

Kafka broker는 디스크에 저장된 log를 기반으로 동작한다.  
그래서 EC2에 EBS를 붙이고, broker ID와 data directory를 명확히 매칭하는 구조가 더 단순하다고 봤다.

현재 구성은 이렇게 잡았다.

```text
Kafka broker → EC2 1대 + Docker + EBS + Cloud Map
```

단일 broker라서 운영 부담은 줄이고, 그래도 broker identity와 storage는 명확하게 가져갈 수 있는 구조다.

---

## 3. Kafka 장애 복구는 단순 재시작으로 끝나지 않았다

일반 웹 애플리케이션은 task가 죽으면 새 task를 띄우고, health check가 통과하면 다시 트래픽을 받으면 된다.

Kafka broker는 그렇게 단순하게 보기 어려웠다.

현재는 단일 broker라서 3 broker Kafka cluster처럼 replication이나 leader rebalance까지 운영하고 있지는 않다.  
하지만 단일 broker여도 장애가 나면 producer와 consumer가 모두 영향을 받는다.

그래서 최소한 아래 항목은 확인할 수 있어야 했다.

```text
- broker 프로세스가 정상 실행 중인가?
- Docker container가 정상 상태인가?
- EBS volume이 정상 mount 되었는가?
- log.dirs 경로가 유지되고 있는가?
- advertised.listeners 주소로 producer/consumer가 접근 가능한가?
- topic 데이터가 유지되고 있는가?
- consumer lag가 갑자기 늘어나지 않았는가?
```

이 부분에서 Fargate는 편하지만, Kafka broker 복구 과정을 우리가 원하는 만큼 세밀하게 다루기에는 조금 애매하다고 판단했다.

EC2 기반으로 두면 장애 상황에서 확인할 지점이 더 명확했다.

```text
EC2 상태 확인
        ↓
EBS mount 확인
        ↓
Docker container 확인
        ↓
Kafka broker listener 확인
        ↓
producer / consumer 연결 확인
```

손은 더 가지만, 어디를 봐야 하는지가 더 분명했다.

---

## Producer와 Consumer는 ECS Fargate에 올려도 괜찮았다

여기서 중요한 건 Kafka broker와 Kafka client application을 따로 보는 것이다.

현재 프로젝트에서는 `control-service`가 Kafka producer 역할을 한다.  
차량 상태 데이터를 `vehicle-data-topic`으로 발행한다.

반대로 `dispatch-service`는 Kafka consumer 역할을 한다.  
해당 topic을 소비해서 Redis GEO를 갱신한다.

```text
control-service
     |
     | produce vehicle-data-topic
     v
Kafka broker
     |
     | consume vehicle-data-topic
     v
dispatch-service
```

이런 애플리케이션은 Kafka broker와 성격이 다르다.  
task가 재시작되어도 애플리케이션은 다시 broker에 연결하면 된다.

특히 `dispatch-service` consumer는 offset commit 전략만 잘 잡혀 있으면, 재시작 이후에도 이어서 메시지를 처리할 수 있다.

그래서 producer/consumer application은 Fargate와 잘 맞았다.

```text
control-service  → ECS Fargate
dispatch-service → ECS Fargate
Kafka broker     → EC2
```

결국 ECS가 문제라는 뜻은 아니었다.  
Fargate에 잘 맞는 서비스는 그대로 올리고, Kafka broker처럼 고정된 저장소와 주소가 중요한 부분만 EC2로 분리하자는 판단이었다.

---

## 향후에는 Kafka lag 기반 autoscaling도 고려할 수 있다

현재 구현에 Kafka lag 기반 ECS Service Auto Scaling이 들어가 있는 것은 아니다.

다만 `dispatch-service`가 Kafka consumer이기 때문에, 나중에 트래픽이 늘어나면 consumer lag를 기준으로 scaling을 붙일 수 있다.

예를 들면 이런 식이다.

```text
Kafka consumer lag 증가
        ↓
CloudWatch custom metric 또는 exporter
        ↓
ECS Service Auto Scaling
        ↓
dispatch-service task 증가
        ↓
처리량 증가
```

이건 현재 구현이라기보다는 확장 방향에 가깝다.

지금은 먼저 Kafka broker를 안정적으로 띄우고, `control-service → Kafka → dispatch-service → Valkey` 흐름을 만드는 것에 집중했다.

---

## MSK도 고민했다

Kafka broker를 직접 운영하지 않는 선택지도 있었다.  
바로 Amazon MSK다.

MSK는 AWS에서 제공하는 managed Kafka 서비스다.  
broker provisioning, monitoring, version upgrade 같은 운영 부담을 줄일 수 있다.

처음에는 MSK를 고려했다.  
Kafka broker를 직접 띄우고 EBS 붙이고, listener 설정하고, 장애 복구까지 챙기는 것보다 훨씬 편해 보였기 때문이다.

다만 비용을 계산해보니 현재 규모에서는 조금 무겁게 느껴졌다.

MSK를 쓰지 않은 가장 큰 이유는 비용이었다.

Kafka를 24시간 켜두는 구조에서는 broker instance 비용과 storage 비용이 계속 붙는다.  
MSK Serverless도 이름만 보면 가벼워 보이지만, 24시간 유지하면 cluster-hour 비용이 꽤 크게 잡힐 수 있었다.

운영 편의성만 보면 MSK가 더 좋다.  
다만 현재 트래픽 규모와 비용을 생각했을 때는 EC2 단일 broker로 시작하는 쪽이 더 현실적이었다.

---

## MSK, MSK Serverless, EC2 비용 비교

우리 인프라는 서울 리전인 `ap-northeast-2` 기준으로 보고 있었다.  
그래서 Kafka 인프라 비용도 서울 리전 기준으로 비교했다.

아래 비용은 작성 시점의 서울 리전 온디맨드 기준 추정치다.  
실제 비용은 AWS Pricing Calculator와 청구서를 기준으로 다시 확인해야 한다.

계산 가정은 다음과 같다.

```text
월 사용 시간: 730시간
환율/부가세: 제외
데이터 전송비: 제외
CloudWatch 로그 저장비: 제외
NAT Gateway 비용: 제외
EC2는 Linux On-Demand 기준
스토리지는 gp3 또는 MSK broker storage 기준
```

| 선택지 | 구성 가정 | 월 예상 비용 | 느낌 |
| --- | --- | ---: | --- |
| EC2 직접 구축 - 현재 구성 | `t3.small` 1대 + gp3 30GB | 약 `$22/월` | 가장 단순하고 저렴한 구성 |
| EC2 직접 구축 - 확장 구성 | `t3.small` 3대 + gp3 30GB씩 | 약 `$66/월` | 3 broker로 확장할 때의 대략적인 기준 |
| EC2 직접 구축 - 여유 구성 | `t3.medium` 3대 + gp3 50GB씩 | 약 `$128/월` | 조금 더 넉넉하게 잡은 확장 기준 |
| MSK Provisioned 최소급 | `kafka.t3.small` 2 brokers + 100GB/broker | 약 `$87+/월` | 관리형 중 낮은 편 |
| MSK Provisioned 3 brokers | `kafka.t3.small` 3 brokers + 100GB/broker | 약 `$130+/월` | EC2 3 broker보다 비싼 편 |
| MSK Provisioned 운영급 | `kafka.m5.large` 3 brokers + 100GB/broker | 약 `$490+/월` | 운영 편의성은 좋지만 비용 부담 큼 |
| MSK Serverless 소규모 | 1 cluster, 6 partitions, data-in 1GB/day, data-out 2GB/day | 약 `$560+/월` | 24시간 유지 시 의외로 비쌀 수 있음 |

숫자로 놓고 보니 느낌이 꽤 달랐다.

MSK Provisioned는 broker instance와 storage 비용이 계속 붙는다.  
MSK Serverless는 broker를 직접 고르지 않아도 되지만, cluster-hour와 partition-hour 같은 기본 비용이 있어서 24시간 켜두는 구조에서는 생각보다 저렴하지 않았다.

반면 EC2 직접 구축은 운영을 직접 챙겨야 하는 대신 비용은 확실히 낮았다.

---

## 계산식으로 보면 더 와닿았다

### EC2 1 broker 예시

```text
t3.small 1대:
약 $0.026 × 730h = 약 $18.98

gp3 30GB:
30GB × 약 $0.096 = 약 $2.88

합계:
약 $21.86/월
```

현재 프로젝트의 Kafka broker는 이쪽에 가깝다.

```text
Kafka broker → EC2 1대 + Docker + EBS + Cloud Map
```

### EC2 3 broker 확장 예시

```text
t3.small 3대:
약 $0.026 × 730h × 3 = 약 $56.94

gp3 30GB × 3:
90GB × 약 $0.096 = 약 $8.64

합계:
약 $65.58/월
```

이건 현재 구현이 아니라 운영 확장 시 비교용이다.

### MSK Provisioned 2 broker 예시

```text
kafka.t3.small 2대:
약 $0.0456 × 730h × 2 = 약 $66.58

broker storage 100GB × 2:
약 $20 내외

합계:
약 $87+/월
```

### MSK Serverless 소규모 예시

```text
cluster-hour:
약 $0.75 × 730h = 약 $547.50

partition-hour:
6 partitions × 730h × 약 $0.0015 = 약 $6.57

data-in:
30GB × 약 $0.10 = 약 $3.00

data-out:
60GB × 약 $0.05 = 약 $3.00

합계:
약 $560+/월
```

Serverless라는 이름만 보면 비용도 가벼울 것 같았다.  
그런데 24시간 켜두는 Kafka 기준으로 보면 cluster-hour 비용이 꽤 크게 잡혔다.

그래서 “운영이 편한가?”와 “싸게 쓸 수 있는가?”는 따로 봐야 했다.

---

## 가격 말고 다른 기준도 같이 봤다

비용만 보면 EC2가 바로 답처럼 보일 수 있다.  
하지만 Kafka는 운영 난이도도 같이 봐야 한다.

그래서 비용 외의 기준도 숫자로 비교해봤다.  
5점 만점이고, 높을수록 좋다고 보면 된다.

| 항목 | EC2 직접 구축 | MSK Provisioned | MSK Serverless |
| --- | ---: | ---: | ---: |
| 비용 저렴함 | 5 | 3 | 1 |
| 운영 편의성 | 1 | 4 | 5 |
| 직접 제어 가능성 | 5 | 2 | 1 |
| broker ID / EBS / listener 제어 | 5 | 2 | 1 |
| 장애 복구 편의성 | 2 | 4 | 4 |
| 고가용성 구성 편의성 | 2 | 4 | 5 |
| 비용 예측성 | 4 | 4 | 2 |
| scale 편의성 | 2 | 3 | 5 |
| 현재 프로젝트 적합도 | 5 | 3 | 2 |
| 운영 서비스 적합도 | 3 | 5 | 4 |

이렇게 보니 각 선택지의 성격이 더 분명해졌다.

MSK Provisioned는 운영 편의성과 안정성 쪽에서 좋았다.  
MSK Serverless는 scale이나 관리 편의성은 좋지만, 작은 규모에서 24시간 켜두면 비용이 꽤 튈 수 있었다.  
EC2 직접 구축은 운영은 귀찮지만, 비용 면에서는 확실히 장점이 있었다.

---

## 현재 프로젝트 기준으로 점수를 매겨봤다

이번에는 단순히 “좋다/나쁘다”가 아니라, 현재 프로젝트에서 중요하게 보는 기준에 가중치를 줬다.

이번 선택에서 제일 큰 기준은 비용이었다.  
직접 제어 가능성이나 운영 구조 이해도도 장점이었지만, EC2를 선택한 결정적인 이유는 MSK의 고정비 부담이었다.

| 기준 | 가중치 |
| --- | ---: |
| 비용 | 45 |
| 운영 편의성 | 15 |
| 안정성 | 15 |
| 직접 제어 가능성 | 10 |
| 운영 구조 이해도 | 10 |
| 확장성 | 5 |
| 총점 | 100 |

이 기준으로 보면 대략 이렇게 나왔다.

| 선택지 | 비용 | 운영 편의 | 안정성 | 직접 제어 | 구조 이해 | 확장성 | 총점 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| EC2 직접 구축 | 45 | 3 | 5 | 10 | 10 | 2 | 75 |
| MSK Provisioned | 27 | 12 | 12 | 4 | 6 | 3 | 64 |
| MSK Serverless | 9 | 15 | 12 | 2 | 4 | 5 | 47 |

표로 놓고 보니 EC2를 선택한 이유가 더 분명해졌다.

MSK는 운영 편의성과 안정성 면에서는 좋다.  
하지만 현재 프로젝트에서는 비용 비중이 가장 컸고, 이 기준에서는 EC2 단일 broker 구성이 더 현실적이었다.

직접 제어 가능성이나 Kafka 구조를 이해할 수 있다는 점도 장점이었지만, 결정적인 이유는 비용이었다.

---

## 한 줄로 정리하면

| 상황 | 더 맞는 선택 |
| --- | --- |
| 비용을 최대한 줄이고 싶다 | EC2 직접 구축 |
| 현재 규모에서 Kafka를 작게 시작하고 싶다 | EC2 직접 구축 |
| broker ID, EBS, listener를 직접 제어하고 싶다 | EC2 직접 구축 |
| 운영 부담을 줄이는 게 가장 중요하다 | MSK Provisioned |
| 안정적인 managed Kafka가 필요하다 | MSK Provisioned |
| broker capacity를 신경 쓰고 싶지 않다 | MSK Serverless |
| 24시간 켜두는 작은 Kafka 구성이 필요하다 | MSK Serverless는 비용 확인 필수 |

정리하면 이렇다.

```text
MSK Provisioned:
운영은 편하지만, 현재 프로젝트 규모에서는 비용이 조금 부담된다.

MSK Serverless:
운영은 제일 편하지만, 24시간 유지되는 작은 구성에서는 cluster-hour 때문에 생각보다 비싸다.

EC2 직접 구축:
운영은 직접 챙겨야 하지만 가장 저렴하고, 단일 broker로 작게 시작하기 좋다.
```

---

## 우리 프로젝트에서는 EC2가 더 맞았다

MSK는 분명 좋은 선택지다.

특히 이런 상황이면 MSK가 훨씬 편할 수 있다.

```text
- broker provisioning을 직접 하고 싶지 않다
- Kafka version upgrade를 직접 관리하고 싶지 않다
- broker 장애 복구 부담을 줄이고 싶다
- CloudWatch 기반 metric 연동을 쉽게 가져가고 싶다
- 운영 편의성이 비용보다 더 중요하다
```

하지만 이번 프로젝트에서는 비용이 더 큰 기준이었다.

Kafka를 24시간 유지해야 하는데, MSK를 쓰면 broker instance 비용과 storage 비용이 계속 붙는다.  
MSK Serverless도 이름만 보면 가벼워 보이지만, 24시간 켜두는 구조에서는 cluster-hour 비용이 생각보다 크게 잡힐 수 있었다.

그래서 이번에는 EC2 단일 broker로 시작하기로 했다.

```text
- 현재 트래픽 규모에서는 단일 broker로도 충분하다고 봤다
- MSK보다 월 고정비를 낮출 수 있었다
- Kafka broker의 storage와 listener 설정을 직접 확인할 수 있었다
- 나중에 필요하면 3 broker 구성이나 MSK 전환을 다시 검토할 수 있다
```

정리하면, EC2를 선택한 가장 큰 이유는 비용이었다.  
직접 운영하면서 Kafka 구조를 더 이해할 수 있었던 건 추가로 얻은 장점에 가까웠다.

---

## EC2에 직접 구축하기로 한 이유

Kafka broker를 직접 운영한다면 Fargate보다 EC2가 더 맞다고 봤다.

EC2에서는 broker별로 필요한 요소를 직접 고정할 수 있다.

```text
- broker.id
- private IP 또는 private DNS
- EBS volume
- log.dirs
- security group
- Docker 실행 방식
- Cloud Map 기반 service discovery
- 장애 복구 절차
```

현재 구성은 단일 broker라서 아래처럼 단순하게 시작했다.

```text
Kafka broker
  → EC2 1대
  → Docker
  → EBS volume
  → broker.id=1
  → Cloud Map private DNS
```

Fargate보다 손이 더 많이 가는 구조다.  
대신 Kafka broker가 필요로 하는 고정성과 상태 관리를 더 명확하게 다룰 수 있다.

특히 broker ID와 EBS volume을 같이 관리할 수 있다는 점이 중요했다.

```text
broker.id=1
        ↓
broker 전용 EBS volume
        ↓
Cloud Map private DNS
        ↓
advertised.listeners에 고정 주소 사용
```

Kafka broker 입장에서는 “내가 어떤 broker인지”, “내 데이터가 어디 있는지”, “producer와 consumer가 나를 어떻게 찾는지”가 중요하다.  
EC2 기반 구성에서는 이 부분을 직접 제어할 수 있었다.

---

## 현재 EC2 기반 Kafka 운영 체크리스트

현재는 단일 broker 구성이기 때문에 replication이나 failover보다는 기본 동작과 복구 가능성을 먼저 봐야 했다.

```yaml
현재 Kafka on EC2 운영 체크리스트:
  identity:
    - broker.id=1 고정
    - advertised.listeners 설정
    - Cloud Map private DNS 등록 확인

  storage:
    - EBS volume 사용
    - log.dirs를 EBS mount path로 지정
    - disk usage 확인
    - retention 정책 확인

  network:
    - security group 설정
    - ECS task에서 broker 접근 가능한지 확인
    - producer / consumer 연결 확인

  recovery:
    - EC2 재시작 시 EBS mount 확인
    - Docker container 재시작 절차 확인
    - Kafka broker listener 확인
    - topic 데이터 유지 여부 확인

  monitoring:
    - EC2 CPU / memory
    - disk usage
    - network in/out
    - Kafka container 상태
    - dispatch-service consumer lag
```

이 정도만 해도 단순히 “컨테이너 하나 띄웠다”보다는 훨씬 운영에 가까워진다.

---

## 운영 확장 시에는 3 broker 구성을 고려할 수 있다

현재 프로젝트는 비용과 단순성을 우선해서 단일 broker로 구성했다.

다만 운영 환경에서 Kafka를 더 안정적으로 가져가려면 단일 broker만으로는 부족할 수 있다.  
그때는 3 broker 구성을 고려할 수 있다.

확장 구조는 이런 식이다.

```text
broker-1 → EC2 instance 1 + EBS volume 1 + broker.id=1
broker-2 → EC2 instance 2 + EBS volume 2 + broker.id=2
broker-3 → EC2 instance 3 + EBS volume 3 + broker.id=3
```

이 경우에는 Kafka의 replication 설정도 같이 봐야 한다.

```yaml
운영 확장 시 고려사항:
  availability:
    - 3 broker 구성
    - 가능하면 Multi-AZ 배치
    - replication.factor=3
    - min.insync.replicas=2

  recovery:
    - broker 장애 복구 절차
    - under-replicated partition 확인
    - offline partition 확인
    - leader rebalance 확인

  monitoring:
    - broker별 CPU / memory
    - broker별 disk usage
    - consumer lag
    - under-replicated partitions
    - offline partitions
```

여기서 중요한 건 이 항목들이 현재 구현된 것은 아니라는 점이다.  
현재는 단일 broker 구성이고, 위 내용은 운영 확장 시 고려할 수 있는 방향이다.

---

## 현재 프로젝트 기준 전체 구조

이번 프로젝트에서 정리한 구조는 다음과 같다.

```text
control-service              → ECS Fargate, Kafka producer
dispatch-service             → ECS Fargate, Kafka consumer
Kafka broker                 → EC2 1대 + Docker + EBS + Cloud Map
Redis GEO cache              → ElastiCache Valkey
Database                     → RDS PostgreSQL
```

조금 더 그림처럼 표현하면 다음과 같다.

```text
[control-service]
       |
       | produce vehicle-data-topic
       v
+-------------------------------+
| Kafka broker on EC2            |
| Docker + EBS + Cloud Map       |
+-------------------------------+
       |
       | consume vehicle-data-topic
       v
[dispatch-service Kafka consumer]
       |
       | idle / relocating        → GEOADD
       | moving_to_pickup/driving → ZREM
       v
+-------------------------------+
| ElastiCache Valkey             |
| Redis GEO cache                |
+-------------------------------+
       |
       | GEOSEARCH
       v
[dispatch-service 배차 API]
       |
       | 배차 요청 / 배차 엔티티 저장
       v
+-------------------------------+
| RDS PostgreSQL                 |
+-------------------------------+
```

이 구조에서는 애플리케이션은 Fargate에서 유연하게 운영할 수 있다.  
Kafka broker는 EC2 위에서 고정된 storage와 identity를 가지고 운영한다.

역할을 나누면 다음과 같다.

| 컴포넌트 | 역할 | 현재 인프라 |
| --- | --- | --- |
| control-service | 차량 상태 관리, Kafka 발행 | ECS Fargate |
| dispatch-service | Kafka consume, Redis GEO 갱신, 배차 로직 처리 | ECS Fargate |
| Kafka broker | 차량 상태 이벤트 전달 | EC2 1대 + Docker + EBS + Cloud Map |
| Redis GEO cache | 차량 위치 캐시 | ElastiCache Valkey |
| Database | 배차 요청 및 영속 데이터 저장 | RDS PostgreSQL |

---

## 선택 기준 정리

Kafka broker를 어디에 올릴지 결정할 때는 “할 수 있나?”보다 “우리 상황에 맞나?”를 먼저 봤다.

| 선택지 | 장점 | 단점 | 이번 프로젝트 판단 |
| --- | --- | --- | --- |
| ECS Fargate | 서버 관리 부담이 적고 배포가 편하다 | broker identity와 storage lifecycle 관리가 애매하다 | broker에는 맞지 않다고 판단 |
| Amazon MSK | 운영 부담이 적고 관리형 기능을 제공한다 | 월 고정비가 크고 직접 제어할 수 있는 범위가 줄어든다 | 비용 때문에 제외 |
| MSK Serverless | broker capacity를 직접 신경 쓰지 않아도 된다 | 24시간 켜두면 cluster-hour 비용이 부담될 수 있다 | 비용 때문에 제외 |
| EC2 직접 구축 | broker identity, EBS, network를 직접 제어할 수 있다 | 운영 부담을 직접 감당해야 한다 | 최종 선택 |

이번 프로젝트에서는 비용을 가장 크게 봤고, 그다음으로 현재 규모에 맞는 단순한 구성인지 확인했다.

그래서 최종 결론은 이렇게 정리했다.

```text
Kafka producer/consumer application은 ECS Fargate에 올리고,
Kafka broker는 EC2 단일 broker로 구축한다.
```

---

## 정리

Kafka broker를 ECS Fargate에 올리는 것도 기술적으로 시도는 가능하다.  
다만 이번 프로젝트에서는 broker identity, log storage, advertised.listeners를 더 명확하게 다루기 위해 EC2가 더 단순하다고 판단했다.

MSK도 좋은 선택지였다.  
운영 편의성만 보면 MSK가 훨씬 편하다.

하지만 이번 프로젝트에서는 비용이 가장 큰 기준이었다.  
서울 리전 기준으로 Kafka 인프라를 24시간 유지한다고 보면 MSK는 broker instance, storage, 데이터 전송량, Serverless의 cluster-hour 같은 비용이 계속 붙는다.  
현재 규모에서 managed Kafka를 쓰기에는 고정비가 부담스러웠다.

그래서 우리는 최종적으로 이렇게 결정했다.

> **Kafka client application은 ECS Fargate에 올리고, Kafka broker는 EC2 단일 broker로 구축한다.**

이번 결정은 “직접 운영이 무조건 더 좋아서” 내린 결정은 아니었다.  
운영 편의성만 보면 MSK가 더 편하다.  
다만 현재 프로젝트 규모와 비용을 생각했을 때 EC2 단일 broker가 더 현실적이었다.

결과적으로 EC2에 Kafka broker를 올리면서 broker ID, EBS volume, listener 설정, Cloud Map 연결까지 직접 확인할 수 있었다.  
비용을 줄이기 위해 선택한 구조였지만, Kafka broker가 왜 일반 API 서버처럼 가볍게 다루기 어려운지도 같이 이해할 수 있었다.