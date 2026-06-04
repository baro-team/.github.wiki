# ElastiCache Valkey로 Redis GEO 캐시 인프라 구성하기

> 배차 가능한 차량 위치를 빠르게 찾기 위해  
> Redis GEO 기반 캐시 인프라를 AWS에 구성한 과정 정리

---

## 들어가며

배차 시스템을 만들다 보면 결국 이런 고민을 하게 된다.

> “사용자 주변에 있는 배차 가능한 차량을 어떻게 빠르게 찾을 수 있을까?”

차량 위치는 계속 바뀐다.  
그리고 배차 요청이 들어올 때마다 현재 위치 기준으로 가까운 차량을 찾아야 한다.

이걸 매번 RDS에서 조회한다고 생각하면 조금 부담스럽다.  
위도, 경도 기반 거리 계산을 계속 수행해야 하고, 요청량이 늘어나면 DB 부하도 커진다.

그래서 이번에는 **배차 가능한 차량 위치를 Redis GEO로 관리하는 구조**를 잡았다.  
그리고 AWS 환경에서는 Redis OSS 대신 **ElastiCache Valkey**를 사용했다.

핵심은 다음과 같다.

```text
RDS PostgreSQL → 영속 데이터 저장소
ElastiCache Valkey → 실시간 차량 위치 캐시
```

---

## 왜 Redis GEO가 필요했을까?

배차 서비스에서는 사용자의 위치를 기준으로 주변 차량을 빠르게 찾아야 한다.

예를 들어 사용자가 강남역 근처에서 차량을 호출했다면, 시스템은 이런 질문에 답해야 한다.

```text
강남역 반경 3km 안에 있는 배차 가능한 차량은?
그중 가장 가까운 차량은?
현재도 연결되어 있는 차량은?
```

이런 위치 기반 조회에는 Redis의 GEO 기능이 잘 맞는다.

Redis GEO를 사용하면 차량 위치를 저장하고, 특정 좌표 기준 반경 내 데이터를 빠르게 조회할 수 있다.

예를 들어 차량 위치를 저장할 때는 다음과 같이 사용할 수 있다.

```redis
GEOADD drivers:available:seoul 127.0276 37.4979 driver-123
```

사용자 위치 주변의 차량을 찾을 때는 다음과 같이 조회할 수 있다.

```redis
GEOSEARCH drivers:available:seoul \
  FROMLONLAT 127.0280 37.4980 \
  BYRADIUS 3 km \
  ASC \
  COUNT 20
```

이렇게 하면 배차 로직에서 바로 사용할 수 있는 후보 차량 목록을 빠르게 만들 수 있다.

---

## 전체 구조

이번에 구성한 구조는 아래와 같다.

```text
[Driver App]
     |
     | 위치 갱신
     v
[dispatch-service / control-service]
     |
     | GEOADD / GEOSEARCH / ZREM
     v
[ElastiCache Valkey]
     |
     | 필요 시 최종 상태 조회
     v
[RDS PostgreSQL]
```

조금 더 인프라 관점에서 보면 다음과 같다.

```text
ECS Fargate Task
      |
      | private network
      v
ElastiCache Valkey Replication Group
      |
      v
Private Subnet
```

여기서 중요한 점은 **Valkey를 public subnet에 두지 않는 것**이다.

Valkey는 외부 인터넷에서 직접 접근할 필요가 없다.  
ECS task만 접근하면 되기 때문에 private subnet에 배치하고, security group으로 접근을 제한했다.

---

## 왜 직접 Redis를 띄우지 않았을까?

처음에는 단순하게 생각할 수 있다.

> “그냥 EC2나 컨테이너에 Redis 하나 띄우면 되는 거 아닌가?”

개발용이라면 가능하다.  
로컬 테스트나 작은 실험 환경에서는 Docker Compose로 Redis를 띄워도 충분하다.

하지만 AWS dev 환경부터는 이야기가 조금 달라진다.

운영 가능한 캐시 인프라를 만들려면 Redis 프로세스만 띄우는 것으로 끝나지 않는다.

고려해야 할 것들이 많다.

```text
- private subnet 구성
- security group 접근 제어
- 장애 발생 시 복구
- failover
- snapshot / backup
- version upgrade
- patching
- monitoring
- memory 사용량 관리
- connection 수 관리
- latency 확인
```

특히 차량 위치 캐시는 배차 흐름에 직접 들어간다.  
캐시가 느려지거나 장애가 나면 배차 요청 처리에도 영향을 줄 수 있다.

그래서 직접 Redis를 운영하기보다는 AWS managed service인 **Amazon ElastiCache**를 사용하는 쪽이 더 안전하다고 판단했다.

---

## 왜 Redis OSS가 아니라 Valkey를 선택했을까?

이번 구성에서 중요한 기준은 두 가지였다.

```text
1. Redis GEO 명령을 그대로 사용할 수 있어야 한다.
2. 비용을 줄일 수 있으면 좋다.
```

Valkey는 Redis OSS와 호환되는 오픈소스 인메모리 데이터 스토어다.  
ElastiCache에서도 Valkey 엔진을 지원하기 때문에, 애플리케이션에서는 기존 Redis client와 Redis 명령을 거의 그대로 사용할 수 있다.

즉, 아래와 같은 명령을 계속 사용할 수 있다.

```text
GEOADD
GEOSEARCH
GEODIST
GEOPOS
SET
GET
EXPIRE
ZREM
```

애플리케이션 입장에서는 “Redis GEO를 쓴다”는 구조를 유지하면서, 인프라 엔진만 Valkey로 가져갈 수 있는 셈이다.

그리고 비용 측면에서도 Valkey가 유리했다.

검토 당시 비용 예시는 다음과 같았다.

| 인스턴스 | Redis OSS | Valkey | 절감 |
| --- | ---: | ---: | ---: |
| `cache.t4g.micro` | 약 $17.52/월 | 약 $14.02/월 | 약 20% |
| `cache.t4g.small` | 약 $34.31/월 | 약 $27.45/월 | 약 20% |

물론 실제 비용은 리전, 사용 시간, node type, reserved node 여부, 백업 설정 등에 따라 달라질 수 있다.

그래도 dev 환경처럼 비용을 신경 써야 하는 단계에서는 **Redis GEO 호환성을 유지하면서 약 20% 정도 비용을 줄일 수 있다는 점**이 꽤 매력적이었다.

---

## Terraform으로 구성한 이유

이번 인프라는 AWS 콘솔에서 직접 만들지 않고 Terraform으로 구성했다.

이유는 간단하다.

> 인프라는 한 번 만들고 끝나는 게 아니라, 계속 재현하고 수정해야 하기 때문이다.

콘솔에서 수동으로 만들면 처음에는 편하다.  
하지만 나중에 dev, staging, production 환경을 나눠야 할 때 문제가 생긴다.

```text
dev에는 이 설정이 있는데 staging에는 없고,
staging에는 security group rule이 다른데 production은 또 다르고...
```

이런 상황을 줄이기 위해 Terraform으로 관리했다.

Terraform으로 관리하면 좋은 점은 다음과 같다.

```text
- 인프라 구성을 코드로 남길 수 있다.
- dev 환경을 쉽게 재현할 수 있다.
- subnet group, security group, replication group을 함께 관리할 수 있다.
- ECS task에 주입할 endpoint를 output으로 관리할 수 있다.
- 변경 이력을 Git으로 추적할 수 있다.
```

이번 구성에서 Terraform으로 관리한 주요 리소스는 다음과 같다.

```text
- ElastiCache subnet group
- ElastiCache security group
- ElastiCache Valkey replication group
- ECS task에 주입할 endpoint output
```

---

## 구성 핵심

이번 구성의 핵심은 다음과 같다.

```text
VPC
 └─ Private Subnet
     └─ ElastiCache Subnet Group
         └─ ElastiCache Valkey Replication Group
              └─ Primary Endpoint
```

그리고 ECS task에서는 Valkey endpoint를 환경변수로 주입받는다.

```text
VALKEY_HOST=dev-dispatch-cache.xxxxxx.ap-northeast-2.cache.amazonaws.com
VALKEY_PORT=6379
```

애플리케이션 설정에서는 다음처럼 사용한다.

```yaml
cache:
  redis:
    host: ${VALKEY_HOST}
    port: ${VALKEY_PORT}
```

이렇게 하면 애플리케이션 코드에는 특정 endpoint를 하드코딩하지 않아도 된다.

환경이 바뀌어도 ECS task definition이나 배포 설정에서 endpoint만 바꿔주면 된다.

---

## Security Group 구성

ElastiCache는 외부에 공개할 필요가 없다.

따라서 접근 구조는 이렇게 잡았다.

```text
ECS Task Security Group
        |
        | TCP 6379
        v
ElastiCache Security Group
```

ElastiCache security group은 전체 VPC나 `0.0.0.0/0`을 열지 않고, ECS task security group에서 들어오는 요청만 허용한다.

```text
허용:
  source: ecs-task-sg
  port: 6379

비허용:
  source: 0.0.0.0/0
  port: 6379
```

이렇게 구성하면 Valkey는 private subnet 내부에서만 접근 가능하고, 애플리케이션 task만 캐시에 접근할 수 있다.

---

## Replication Group을 사용한 이유

ElastiCache에서는 단순 cache cluster로도 만들 수 있지만, 이번에는 **replication group**으로 구성했다.

dev 환경에서는 replica를 최소화해 비용을 낮출 수 있다.  
하지만 나중에 staging이나 production으로 확장할 때는 replica, Multi-AZ, failover 구성이 필요할 수 있다.

처음부터 replication group 구조로 잡아두면 이후 확장이 더 자연스럽다.

환경별 기준은 다음처럼 나눌 수 있다.

| 환경 | 구성 기준 |
| --- | --- |
| dev | 작은 node type, replica 최소화, 비용 우선 |
| staging | 운영과 유사한 topology, 장애 테스트 가능 |
| production | replica, Multi-AZ, snapshot, monitoring 강화 |

dev 환경에서는 비용이 중요하다.  
하지만 production에서는 비용보다 장애 대응과 안정성이 더 중요하다.

그래서 지금은 작게 시작하되, 나중에 확장 가능한 구조로 잡았다.

---

## Redis GEO 데이터 설계

차량 위치 데이터는 region 단위로 나눠서 관리할 수 있다.

예를 들어 서울 지역의 배차 가능한 차량은 다음 key에 저장할 수 있다.

```text
drivers:available:seoul
```

차량이 배차 가능 상태가 되거나 위치를 갱신하면 GEO index에 추가한다.

```redis
GEOADD drivers:available:seoul 127.0276 37.4979 driver-123
```

주변 차량을 조회할 때는 다음처럼 반경 검색을 한다.

```redis
GEOSEARCH drivers:available:seoul \
  FROMLONLAT 127.0280 37.4980 \
  BYRADIUS 3 km \
  ASC \
  COUNT 20
```

차량이 배차 불가능 상태가 되면 GEO index에서 제거한다.

```redis
ZREM drivers:available:seoul driver-123
```

Redis GEO는 내부적으로 sorted set 기반으로 동작하기 때문에, member 제거에는 `ZREM`을 사용할 수 있다.

---

## TTL과 Heartbeat 전략

차량 위치 캐시에서 제일 조심해야 할 점은 **오래된 위치 데이터**다.

예를 들어 어떤 차량이 10분 전에 마지막 위치를 보냈는데, 아직도 배차 가능한 차량처럼 조회되면 문제가 생긴다.

그래서 GEO index만 사용하는 것보다 heartbeat key를 함께 두는 방식이 더 안전하다.

```redis
GEOADD drivers:available:seoul 127.0276 37.4979 driver-123
SETEX driver:heartbeat:driver-123 30 alive
```

조회 흐름은 다음과 같다.

```text
GEOSEARCH로 주변 차량 후보 조회
        ↓
각 driver의 heartbeat 확인
        ↓
heartbeat가 살아 있는 차량만 후보로 사용
        ↓
최종 배차 후보 선정
```

이렇게 하면 GEO index에 오래된 member가 남아 있더라도, heartbeat가 만료된 차량은 후보에서 제외할 수 있다.

추가로 주기적인 정리 작업도 고려할 수 있다.

```text
- heartbeat가 만료된 driver 제거
- 배차 불가능 상태가 된 차량은 즉시 ZREM
- 주기적으로 RDS 상태와 cache 상태 비교
- stale driver 비율 모니터링
```

---

## Valkey는 Source of Truth가 아니다

이 구조에서 가장 중요한 기준은 이것이다.

> Valkey는 빠른 조회를 위한 캐시이고, 최종 데이터 저장소는 RDS다.

차량 위치 캐시는 빠르게 변한다.  
그리고 네트워크 지연, 앱 종료, 위치 권한 문제, 이벤트 누락 등으로 인해 캐시가 항상 완벽하게 최신이라고 보장하기 어렵다.

그래서 역할을 명확히 나눠야 한다.

| 저장소 | 역할 |
| --- | --- |
| ElastiCache Valkey | 현재 배차 가능한 차량 후보 조회, 반경 검색, 임시 상태 |
| RDS PostgreSQL | 차량 최종 상태, 배차 이력, 운행 기록, 정산/결제 데이터 |

Valkey는 빠른 후보군을 만들기 위한 도구다.  
최종 상태나 감사 가능한 데이터는 RDS에 저장해야 한다.

---

## 모니터링 포인트

캐시 인프라를 만들었다면 모니터링도 같이 봐야 한다.

인프라 레벨에서는 다음 지표를 확인할 수 있다.

```text
- CPU 사용률
- Memory 사용량
- Evictions
- Current Connections
- Read / Write Latency
- Replication Lag
```

하지만 배차 서비스에서는 인프라 지표만으로는 부족하다.

진짜 중요한 것은 이것이다.

```text
- 주변 차량 조회가 빠르게 되는가?
- 조회 결과가 너무 자주 0건이 되지는 않는가?
- stale driver가 후보에 많이 섞이지 않는가?
- 위치 업데이트 실패가 발생하지 않는가?
```

그래서 애플리케이션 레벨 custom metric도 같이 남기는 것이 좋다.

```text
dispatch.geo.search.count
dispatch.geo.search.latency
dispatch.geo.candidate.count
dispatch.geo.empty_result.count
dispatch.geo.stale_candidate.count
dispatch.geo.update.failure.count
```

캐시가 살아 있는지만 보는 것이 아니라, **캐시가 배차 로직에 유효한 데이터를 주고 있는지**까지 봐야 한다.

---

## 최종 권장 구조

이번 프로젝트에서 정리한 권장 구조는 다음과 같다.

```text
dispatch-service / control-service → ECS Fargate
Kafka broker                       → AWS MSK 또는 ECS on EC2
Redis GEO cache                    → ElastiCache Valkey
Database                           → RDS PostgreSQL
```

각 컴포넌트의 역할은 이렇게 나눌 수 있다.

| 컴포넌트 | 역할 | 권장 인프라 |
| --- | --- | --- |
| dispatch-service | 배차 로직, Kafka consumer, GEO 조회 | ECS Fargate |
| control-service | 제어 로직, 이벤트 처리 | ECS Fargate |
| Kafka broker | 이벤트 스트리밍 인프라 | AWS MSK 또는 ECS on EC2 |
| Redis GEO cache | 차량 위치 캐시 | ElastiCache Valkey |
| Database | 영속 데이터 저장 | RDS PostgreSQL |

이렇게 나누면 stateless 서비스는 ECS Fargate에서 유연하게 운영하고, stateful 인프라는 managed service 중심으로 분리할 수 있다.

---

## 정리

이번 ElastiCache Valkey 구성의 핵심은 단순히 Redis를 하나 만든 것이 아니다.

**배차 가능한 차량 위치를 Redis GEO로 빠르게 조회할 수 있도록, AWS 환경에서 운영 가능한 캐시 인프라를 만든 것**이다.

정리하면 다음과 같다.

```text
차량 위치 조회가 자주 발생한다.
        ↓
RDS에 매번 위치 조회를 맡기기에는 부담이 크다.
        ↓
Redis GEO를 사용해 주변 차량을 빠르게 찾는다.
        ↓
직접 Redis를 운영하기보다는 ElastiCache를 사용한다.
        ↓
Redis GEO 호환성을 유지하면서 비용을 줄이기 위해 Valkey를 선택한다.
        ↓
Terraform으로 private subnet, security group, replication group을 코드화한다.
```

이번 선택으로 얻은 점은 크게 세 가지다.

```text
1. Redis GEO 기반 차량 위치 캐시를 AWS dev 환경에 배포할 수 있게 되었다.
2. Redis OSS 대비 약 20% 낮은 비용으로 캐시 인프라를 구성할 수 있었다.
3. ECS task에서 Valkey endpoint를 환경변수로 주입받는 구조를 만들었다.
```

결국 이 구조의 핵심은 역할 분리다.

```text
RDS PostgreSQL은 영속 데이터를 책임진다.
ElastiCache Valkey는 실시간 위치 조회 성능을 책임진다.
```

처음에는 “그냥 Redis 쓰면 되는 거 아닌가?”라고 생각했는데, 막상 AWS 환경에서 운영 가능한 형태로 구성하려고 보니 subnet, security group, replication group, endpoint 주입, 비용까지 같이 봐야 했다.

이번 작업을 통해 캐시도 단순한 부가 기능이 아니라, 서비스 성능과 안정성에 직접 영향을 주는 인프라라는 걸 다시 느꼈다.

특히 배차 서비스처럼 실시간성이 중요한 도메인에서는  
**빠른 조회를 위한 캐시와 신뢰 가능한 영속 저장소를 분리하는 것**이 정말 중요하다.