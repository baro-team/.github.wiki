> Consumer는 ECS Fargate에 올리고,
> Kafka broker는 EC2에 직접 구축하기로 결정한 이유 정리

---

## 들어가며

Kafka를 처음 인프라에 올리려고 했을 때 가장 먼저 든 생각은 이거였다.

> “우리 서비스가 이미 ECS Fargate에서 돌고 있는데, Kafka broker도 그냥 컨테이너로 띄우면 되지 않을까?”

처음에는 꽤 괜찮아 보였다.
Kafka도 Docker 이미지로 실행할 수 있고, ECS도 컨테이너를 관리해주는 서비스니까 자연스럽게 그렇게 생각했다.

그런데 막상 Kafka broker를 운영 관점에서 보니까 생각보다 단순하지 않았다.

이번 프로젝트에서는 최종적으로 이렇게 나눠서 보기로 했다.

```text
Kafka consumer application → ECS Fargate
Kafka broker               → EC2 + Docker + EBS + Cloud Map
```

`dispatch-service`, `control-service` 같은 애플리케이션은 ECS Fargate에 올리기 괜찮았다.
반면 Kafka broker는 고정된 broker ID, 네트워크 주소, 디스크, 장애 복구까지 같이 봐야 했다.

정리하면 Kafka broker는 이런 것들을 챙겨야 했다.

```text
- broker identity
- 고정 네트워크 주소
- persistent storage
- replication
- partition leadership
- 장애 복구
- advertised.listeners 설정
```

그래서 이번 글에서는 Kafka broker를 ECS Fargate에 올리지 않고, EC2에 직접 구축하기로 한 이유를 정리해보려고 한다.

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

Kafka는 topic을 partition으로 나누고, 각 partition을 여러 broker에 나눠서 저장한다.
각 partition에는 leader replica와 follower replica가 있고, leader broker가 읽기와 쓰기 요청을 처리한다.

그래서 broker 하나가 죽으면 단순히 프로세스 하나가 내려간 정도로 끝나지 않는다.

broker 장애가 나면 이런 상황들이 같이 따라올 수 있다.

```text
- 해당 broker가 가지고 있던 partition replica 상태 변화
- partition leader 이동
- producer / consumer client의 metadata 갱신
- ISR(in-sync replica) 변화
- replication lag 발생 가능성
- under-replicated partition 발생 가능성
- 장애 복구 이후 leader rebalance 필요
```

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
- dispatch-service
- control-service
- Kafka consumer application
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

처음에는 그냥 숫자 하나처럼 보이지만, 이 값은 Kafka cluster metadata, partition replica 배치, broker 역할과 연결된다.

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
partition replica, retention, compaction, 장애 복구, replica sync가 모두 disk 상태와 연결된다.

Fargate도 storage를 늘릴 수 있고, EBS volume을 붙이는 선택지도 있다.
하지만 Kafka broker 관점에서 중요한 건 단순히 디스크를 붙일 수 있는지가 아니었다.

우리가 봐야 했던 질문은 이런 쪽이었다.

```text
- broker별 data directory를 계속 유지할 수 있는가?
- broker가 내려갔다가 다시 떠도 같은 데이터를 볼 수 있는가?
- broker ID와 storage를 예측 가능한 방식으로 묶을 수 있는가?
- 장애 상황에서 복구 흐름을 사람이 이해하고 제어할 수 있는가?
```

Kafka broker는 disk에 저장된 log를 기반으로 복제와 복구를 수행한다.
그래서 broker별로 EBS volume을 붙이고, broker ID와 data directory를 명확히 매칭할 수 있는 EC2 구조가 더 자연스럽다고 봤다.

---

## 3. Kafka 장애 복구는 단순 재시작으로 끝나지 않았다

일반 웹 애플리케이션은 task가 죽으면 새 task를 띄우고, health check가 통과하면 다시 트래픽을 받으면 된다.

Kafka broker는 그렇게 단순하게 보기 어려웠다.

broker 하나가 죽으면 cluster 전체에서 partition leader와 replica 상태가 바뀔 수 있다.
그리고 broker가 다시 떠도 “프로세스가 실행 중이다”만 보고 끝낼 수 없었다.

실제로 확인해야 할 것들은 이런 쪽이었다.

```text
- under-replicated partition이 없는가?
- offline partition이 없는가?
- ISR이 정상적으로 복구되었는가?
- 특정 broker에 leader가 과하게 몰리지 않았는가?
- consumer lag가 갑자기 증가하지 않았는가?
- produce / fetch latency가 정상 범위인가?
- disk usage가 안전한 수준인가?
```

Kafka broker 운영은 단순히 컨테이너를 잘 띄우는 문제보다, 분산 로그 클러스터 상태를 관리하는 문제에 더 가까웠다.

이 부분에서 Fargate는 편하지만, Kafka broker 복구 과정을 우리가 원하는 만큼 세밀하게 다루기에는 조금 애매하다고 판단했다.

---

## Consumer는 ECS Fargate에 올려도 괜찮았다

여기서 중요한 건 Kafka broker와 Kafka consumer를 따로 보는 것이다.

`dispatch-service`나 `control-service` 같은 consumer 애플리케이션은 broker와 성격이 다르다.
consumer task 하나가 죽더라도 consumer group이 partition assignment를 다시 수행한다.

offset commit 전략만 잘 잡혀 있다면 다른 consumer task가 이어서 메시지를 처리할 수 있다.

그래서 consumer는 Fargate와 잘 맞았다.

```text
Kafka lag 증가
        ↓
CloudWatch custom metric
        ↓
ECS Service Auto Scaling
        ↓
consumer task 증가
        ↓
처리량 증가
```

결국 ECS가 문제라는 뜻은 아니었다.
Fargate에 잘 맞는 서비스는 그대로 올리고, Kafka broker처럼 고정된 저장소와 주소가 중요한 부분만 EC2로 분리하자는 판단이었다.

```text
Stateless consumer → ECS Fargate
Stateful broker    → EC2
```

---

## MSK도 고민했다

Kafka broker를 직접 운영하지 않는 선택지도 있었다.
바로 Amazon MSK다.

MSK는 AWS에서 제공하는 managed Kafka 서비스다.
broker provisioning, monitoring, version upgrade 같은 운영 부담을 줄일 수 있다.

처음에는 MSK도 꽤 좋아 보였다.
Kafka broker를 직접 띄우고 EBS 붙이고, listener 설정하고, 장애 복구까지 챙기는 것보다 훨씬 편해 보였기 때문이다.

다만 이번 프로젝트에서는 비용이 꽤 부담이었다.

---

## MSK 비용 구조

우리 인프라는 서울 리전인 `ap-northeast-2` 기준으로 보고 있었다.
그래서 MSK 비용도 서울 리전 기준으로 확인해야 했다.

MSK Provisioned Standard broker 기준으로 비용은 대략 이런 항목으로 구성된다.

```text
MSK 월 비용
= broker instance 요금
+ broker storage 요금
+ 선택 사항: provisioned storage throughput 요금
+ 데이터 전송 요금
+ 선택 사항: PrivateLink / Multi-VPC connectivity 요금
```

쉽게 말하면 MSK는 Kafka 운영 부담을 줄여주는 대신, 기본 고정비가 생기는 구조였다.

특히 broker를 여러 대 구성하면 인스턴스 시간 비용이 계속 붙고, topic retention을 길게 가져가면 storage 비용도 같이 커진다.
여기에 데이터 전송량이나 CloudWatch 로그 설정까지 고려하면 비용을 가볍게 보기 어려웠다.

운영 환경이라면 이 비용을 감수하고 MSK를 쓰는 게 더 안정적일 수 있다.
하지만 이번 프로젝트는 부트캠프 프로젝트였고, 아직 트래픽 규모도 크지 않았다.

그래서 서울 리전 기준으로 비용을 봤을 때, MSK는 우리 상황에는 조금 무겁다고 판단했다.

---

## MSK Serverless도 항상 저렴하진 않았다

MSK Serverless도 같이 봤다.

이름만 보면 Serverless가 더 저렴할 것 같았는데, 비용 구조를 보면 꼭 그렇지는 않았다.

MSK Serverless는 broker instance를 직접 고르는 대신 아래 항목을 기준으로 과금된다.

```text
- cluster-hour
- partition-hour
- data-in
- data-out
- storage 사용량
```

즉, broker를 직접 관리하지 않아도 되는 대신 사용량에 따라 비용이 붙는다.
트래픽이 작고 들쭉날쭉한 서비스라면 장점이 있을 수 있지만, partition 수나 data-in/out이 늘어나면 비용이 꽤 커질 수 있다.

이번 프로젝트에서는 Kafka를 운영해보는 학습 목적도 컸고, 비용도 최대한 줄여야 했다.
그래서 Serverless도 최종 선택에서는 제외했다.

---

## 우리 프로젝트에서는 EC2가 더 맞았다

MSK는 분명 좋은 선택지다.

특히 이런 상황이면 MSK가 훨씬 편할 수 있다.

```text
- broker 장애 복구 부담을 줄이고 싶다
- Kafka version upgrade를 직접 하고 싶지 않다
- CloudWatch 기반 metric 연동을 쉽게 가져가고 싶다
- 운영 안정성이 비용보다 더 중요하다
- 팀 안에 Kafka 운영 경험자가 많지 않다
```

하지만 이번 프로젝트는 조금 달랐다.

우리에게 더 중요했던 조건은 이런 쪽이었다.

```text
- 부트캠프 프로젝트라 비용을 크게 늘리기 어렵다
- Kafka broker 운영 구조를 직접 이해하고 싶다
- broker, storage, network 설정을 직접 다뤄보는 것이 의미 있다
- 트래픽 규모가 아직 크지 않다
- 고가용성 운영보다 구조 이해와 실습 경험이 더 중요하다
```

그래서 MSK는 좋은 선택지로 남겨두되, 이번 프로젝트에서는 EC2에 Kafka broker를 직접 구축하기로 했다.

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

기본 구조는 이렇게 잡았다.

```text
broker-1 → EC2 instance 1 + EBS volume 1 + broker.id=1
broker-2 → EC2 instance 2 + EBS volume 2 + broker.id=2
broker-3 → EC2 instance 3 + EBS volume 3 + broker.id=3
```

Fargate보다 손이 더 많이 가는 구조다.
대신 Kafka broker가 필요로 하는 고정성과 상태 관리를 더 명확하게 다룰 수 있다.

특히 broker ID와 EBS volume을 같이 관리할 수 있다는 점이 중요했다.

```text
broker.id=1
        ↓
broker-1 전용 EBS volume
        ↓
broker-1 private DNS
        ↓
advertised.listeners에 고정 주소 사용
```

Kafka broker 입장에서는 “내가 어떤 broker인지”, “내 데이터가 어디 있는지”, “다른 broker와 client가 나를 어떻게 찾는지”가 중요하다.
EC2 기반 구성에서는 이 부분을 직접 제어할 수 있었다.

---

## EC2 기반 Kafka 운영 체크리스트

EC2에 Kafka를 올린다고 끝나는 건 아니었다.
직접 운영하는 만큼 최소한 아래 항목은 챙겨야 한다고 봤다.

```yaml
Kafka on EC2 운영 체크리스트:
  identity:
    - broker별 고정 broker.id 설정
    - broker별 advertised.listeners 설정
    - private DNS 또는 private IP 정리
    - Cloud Map 등록 확인

  storage:
    - broker별 독립 EBS volume 사용
    - log.dirs를 EBS mount path로 지정
    - disk usage monitoring 설정
    - retention 정책 관리

  availability:
    - 가능하면 Multi-AZ 배치
    - replication.factor >= 3
    - min.insync.replicas >= 2
    - broker 장애 시 복구 절차 문서화

  recovery:
    - broker 재시작 절차 정리
    - EBS volume 재연결 절차 정리
    - under-replicated partition 확인
    - leader rebalance 확인

  monitoring:
    - broker CPU / memory
    - disk usage
    - network in/out
    - consumer lag
    - under-replicated partitions
    - offline partitions
```

운영 난이도는 올라간다.
그래도 Kafka가 실제로 어떻게 동작하는지 직접 이해하기에는 더 좋은 구조라고 느꼈다.

---

## 현재 프로젝트 기준 전체 구조

이번 프로젝트에서 정리한 구조는 다음과 같다.

```text
dispatch-service / control-service → ECS Fargate
Kafka broker                       → EC2 + Docker + EBS + Cloud Map
Redis GEO cache                    → ElastiCache Valkey
Database                           → RDS PostgreSQL
```

조금 더 그림처럼 표현하면 다음과 같다.

```text
[control-service]        [dispatch-service]
       |                         |
       | Kafka produce            | Kafka consume
       v                         v
+-------------------------------------------+
|              Kafka Cluster                |
|        EC2 + Docker + EBS + Cloud Map      |
+-------------------------------------------+
       |
       | vehicle-data-topic
       v
+-------------------+      +----------------------+
| ElastiCache Valkey|      | RDS PostgreSQL        |
| Redis GEO cache   |      | 영속 데이터 저장소       |
+-------------------+      +----------------------+
```

이 구조에서는 애플리케이션은 Fargate에서 유연하게 운영할 수 있다.
Kafka broker는 EC2 위에서 고정된 storage와 identity를 가지고 운영한다.

역할을 나누면 다음과 같다.

| 컴포넌트             | 역할                      | 현재 인프라                         |
| ---------------- | ----------------------- | ------------------------------ |
| control-service  | 차량 상태 관리, Kafka 발행      | ECS Fargate                    |
| dispatch-service | Kafka consume, 배차 로직 처리 | ECS Fargate                    |
| Kafka broker     | 이벤트 스트리밍 인프라            | EC2 + Docker + EBS + Cloud Map |
| Redis GEO cache  | 차량 위치 캐시                | ElastiCache Valkey             |
| Database         | 배차 요청 및 영속 데이터 저장       | RDS PostgreSQL                 |

---

## 선택 기준 정리

Kafka broker를 어디에 올릴지 결정할 때는 “할 수 있나?”보다 “우리 상황에 맞나?”를 먼저 봤다.

| 선택지         | 장점                                         | 단점                                           | 이번 프로젝트 판단         |
| ----------- | ------------------------------------------ | -------------------------------------------- | ------------------ |
| ECS Fargate | 서버 관리 부담이 적고 배포가 편하다                       | broker identity와 persistent storage 관리가 애매하다 | broker에는 맞지 않다고 판단 |
| Amazon MSK  | 운영 부담이 적고 관리형 기능을 제공한다                     | 월 고정비가 크고 학습 목적에는 과할 수 있다                    | 비용 때문에 제외          |
| EC2 직접 구축   | broker identity, EBS, network를 직접 제어할 수 있다 | 운영 부담을 직접 감당해야 한다                            | 최종 선택              |

이번 프로젝트에서는 완전관리형 서비스보다 Kafka 구조를 직접 이해하고, 비용을 줄이는 것이 더 중요했다.

그래서 최종 결론은 이렇게 정리했다.

```text
Kafka consumer는 ECS Fargate에 올리고,
Kafka broker는 EC2에 직접 구축한다.
```

---

## 정리

Kafka broker를 ECS Fargate에 올리는 것도 기술적으로 시도는 가능하다.
다만 이번 프로젝트에서는 운영 구조를 생각했을 때 EC2가 더 맞다고 판단했다.

Kafka broker는 다음 요소들을 함께 봐야 했다.

```text
- broker identity
- persistent log storage
- replication
- partition leadership
- advertised.listeners
- 장애 복구
```

반면 Kafka consumer는 stateless하게 설계할 수 있어서 ECS Fargate와 잘 맞았다.

MSK도 좋은 선택지였지만, 이번 프로젝트에서는 비용이 부담이었다.
서울 리전 기준으로 확인했을 때 MSK는 broker instance, storage, 데이터 전송량에 따라 비용이 붙고, 작은 프로젝트에서 가볍게 쓰기에는 고정비가 꽤 크게 느껴졌다.

그래서 우리는 최종적으로 이렇게 결정했다.

> **Consumer는 ECS Fargate에 올리고, Kafka broker는 EC2에 직접 구축한다.**

이번 결정은 단순히 비용만 보고 내린 건 아니었다.
Kafka broker의 stateful한 특성을 직접 다뤄보고, broker ID, EBS volume, listener 설정, 장애 복구 흐름까지 이해해보는 것이 이번 프로젝트의 학습 목표와 잘 맞았다.

Kafka는 처음 보면 메시지 큐처럼 보이지만, 실제로 운영 구조를 보면 분산 로그 저장소에 더 가깝게 느껴졌다.

이번 작업을 하면서 Kafka broker를 어디에 둘지는 단순한 배포 방식 선택이 아니라, 장애가 났을 때 어디까지 직접 이해하고 복구할 것인지에 대한 결정이라는 걸 느꼈다.

[1]: https://aws.amazon.com/ko/msk/pricing/?utm_source=chatgpt.com "관리형 Apache Kafka - Amazon MSK 요금"