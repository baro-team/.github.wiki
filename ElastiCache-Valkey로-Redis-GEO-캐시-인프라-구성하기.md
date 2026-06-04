<blockquote>
<p>Kafka로 들어온 차량 상태 데이터를 기반으로<br>
배차 가능한 차량 위치를 Redis GEO에 저장하고 조회하는 구조 만들기</p>
</blockquote>
<hr>
<h2 data-heading="들어가며">들어가며</h2>
<p>배차 시스템을 만들다 보면 결국 이런 고민을 하게 된다.</p>
<blockquote>
<p>“사용자 주변에 있는 배차 가능한 차량을 어떻게 빠르게 찾을 수 있을까?”</p>
</blockquote>
<p>차량 위치는 계속 바뀐다.<br>
그리고 배차 요청이 들어올 때마다 현재 위치 기준으로 가장 가까운 차량을 찾아야 한다.</p>
<p>처음에는 그냥 RDS에서 차량 위치를 조회하고 거리 계산을 하면 되는 거 아닌가 싶었다.<br>
근데 요청량이 늘어난다고 생각하면 좀 찝찝하다.</p>
<p>배차 요청이 들어올 때마다 DB에서 후보 차량을 찾고, 거리 계산까지 계속 수행하면 DB 부하가 커질 수밖에 없다.<br>
그래서 이번 프로젝트에서는 <strong>배차 가능한 차량 위치를 Redis GEO 기반 캐시로 관리하는 구조</strong>를 구성했다.</p>
<p>AWS 환경에서는 Redis OSS 대신 <strong>ElastiCache Valkey</strong>를 사용했다.<br>
Valkey는 Redis protocol과 Redis GEO 명령을 그대로 사용할 수 있고, Redis OSS 대비 비용도 줄일 수 있었기 때문이다.</p>
<p>이번 구조의 핵심 흐름은 다음과 같다.</p>
<pre><code class="language-text">control-service
  → Kafka vehicle-data-topic
  → dispatch-service Kafka consumer
  → ElastiCache Valkey Redis GEO 저장/삭제
  → dispatch-service 배차 API에서 GEOSEARCH
</code></pre>
<hr>
<h2 data-heading="왜 Redis GEO가 필요했을까?">왜 Redis GEO가 필요했을까?</h2>
<p>배차 서비스에서는 사용자의 위치를 기준으로 주변 차량을 빠르게 찾아야 한다.</p>
<p>예를 들어 사용자가 특정 위치에서 차량을 호출하면, 시스템은 이런 질문에 답해야 한다.</p>
<pre><code class="language-text">현재 배차 후보로 볼 수 있는 차량은 어디에 있는가?
요청 위치 기준 가장 가까운 차량은 누구인가?
반경 5km 안에 차량이 없으면 더 넓은 반경에서 찾을 것인가?
</code></pre>
<p>이런 위치 기반 조회에는 Redis의 GEO 기능이 잘 맞는다.</p>
<p>Redis GEO를 사용하면 차량 위치를 저장하고, 특정 좌표 기준 반경 내 데이터를 빠르게 조회할 수 있다.</p>
<p>이번 프로젝트에서는 배차 후보 차량 위치를 다음 key에 저장했다.</p>
<pre><code class="language-text">dispatch:cars:idle:geo
</code></pre>
<p>예를 들어 차량 위치를 저장할 때는 다음과 같이 사용할 수 있다.</p>
<pre><code class="language-redis">GEOADD dispatch:cars:idle:geo 127.0276 37.4979 101
</code></pre>
<p>여기서 <code>101</code>은 차량 ID다.</p>
<p>배차 요청이 들어오면 사용자 위치를 기준으로 가장 가까운 차량 1대를 조회한다.</p>
<pre><code class="language-redis">GEOSEARCH dispatch:cars:idle:geo \
  FROMLONLAT 127.0280 37.4980 \
  BYRADIUS 5 km \
  ASC \
  COUNT 1
</code></pre>
<p>현재 구현에서는 한 번에 많은 차량을 가져오는 방식이 아니라, <strong>가장 가까운 차량 1대</strong>를 찾는 방식으로 구성했다.</p>
<p>그리고 5km 안에 차량이 없다고 바로 실패시키지는 않았다.<br>
그건 좀 너무 야박하니까 반경을 점진적으로 넓혀서 다시 조회하도록 했다.</p>
<pre><code class="language-text">5km → 10km → 15km
</code></pre>
<p>즉, 배차 API의 조회 흐름은 다음과 같다.</p>
<pre><code class="language-text">사용자 위치 기준 5km 조회
        ↓
결과 없음
        ↓
10km 조회
        ↓
결과 없음
        ↓
15km 조회
        ↓
가장 가까운 차량 1대 선택
</code></pre>
<hr>
<h2 data-heading="현재 차량 위치 저장 흐름">현재 차량 위치 저장 흐름</h2>
<p>처음에는 단순히 “차량 앱에서 dispatch-service로 위치를 보내고 Redis에 저장하면 되지 않나?”라고 생각하기 쉽다.</p>
<p>하지만 현재 구현은 이 흐름이 아니다.</p>
<p>현재 구조에서는 <strong>control-service가 차량 상태 데이터를 관리하고 Kafka로 발행</strong>한다.<br>
그리고 <strong>dispatch-service가 Kafka 메시지를 소비한 뒤 Redis GEO에 반영</strong>한다.</p>
<p>전체 흐름은 다음과 같다.</p>
<pre><code class="language-text">[control-service]
     |
     | Kafka vehicle-data-topic
     v
[dispatch-service Kafka consumer]
     |
     | GEOADD / ZREM
     v
[ElastiCache Valkey]
     |
     | GEOSEARCH
     v
[dispatch-service 배차 API]
</code></pre>
<p>즉, Valkey에 직접 GEO 데이터를 쓰고 지우는 책임은 <code>dispatch-service</code>에 있다.</p>
<p>역할을 나누면 다음과 같다.</p>

컴포넌트 | 역할
-- | --
control-service | 차량 상태 데이터 관리 및 Kafka 발행
Kafka vehicle-data-topic | 차량 상태 이벤트 전달
dispatch-service Kafka consumer | 차량 상태 이벤트 소비 후 Redis GEO 저장/삭제
ElastiCache Valkey | 배차 후보 차량 위치 캐시
dispatch-service 배차 API | Redis GEO 기반 가까운 차량 조회


<p>흐름을 다시 정리하면 다음과 같다.</p>
<pre><code class="language-text">control-service
     |
     | vehicle-data-topic 발행
     v
Kafka broker
     |
     | consume
     v
dispatch-service
     |
     | idle / relocating → GEOADD
     | moving_to_pickup / driving → ZREM
     v
ElastiCache Valkey
     |
     | GEOSEARCH 5km → 10km → 15km
     v
dispatch-service 배차 API
     |
     | 배차 요청 / 배차 엔티티 저장
     v
RDS PostgreSQL
</code></pre>
<p>이렇게 나누면 control-service는 차량 상태 이벤트를 발행하는 역할에 집중할 수 있다.<br>
그리고 dispatch-service는 배차에 필요한 Redis GEO 캐시를 자체적으로 관리할 수 있다.</p>
<p>역할이 분리되니 구조도 더 명확해졌다.</p>
<hr>
<h2 data-heading="정리">정리</h2>
<p>이번 ElastiCache Valkey 구성의 핵심은 단순히 Redis를 하나 만든 것이 아니다.</p>
<p><strong>Kafka로 전달되는 차량 상태 데이터를 기반으로, 배차 가능한 차량 위치를 Redis GEO에 반영하고 빠르게 조회할 수 있는 캐시 인프라를 만든 것</strong>이다.</p>
<p>정리하면 다음과 같다.</p>
<pre><code class="language-text">차량 상태 데이터가 control-service에서 발생한다.
        ↓
vehicle-data-topic으로 Kafka에 발행된다.
        ↓
dispatch-service가 Kafka 메시지를 소비한다.
        ↓
idle, relocating 차량은 Redis GEO에 저장한다.
        ↓
moving_to_pickup, driving 차량은 Redis GEO에서 제거한다.
        ↓
배차 API는 5km → 10km → 15km 순서로 가장 가까운 차량 1대를 찾는다.
</code></pre>
<p>이번 선택으로 얻은 점은 크게 세 가지다.</p>
<pre><code class="language-text">1. Redis GEO 기반 차량 위치 캐시를 AWS dev 환경에 배포할 수 있게 되었다.
2. Redis OSS 대비 약 20% 낮은 비용으로 캐시 인프라를 구성할 수 있었다.
3. ECS task에서 REDIS_HOST, REDIS_PORT 환경변수로 Valkey endpoint를 주입받는 구조를 만들었다.
</code></pre>
<p>결국 이 구조의 핵심은 역할 분리다.</p>
<pre><code class="language-text">control-service는 차량 상태 이벤트를 발행한다.
dispatch-service는 배차 후보 캐시를 관리한다.
ElastiCache Valkey는 실시간 위치 조회 성능을 책임진다.
RDS PostgreSQL은 배차 요청과 영속 데이터를 책임진다.
</code></pre>
<p>처음에는 “그냥 Redis 쓰면 되는 거 아닌가?”라고 생각했는데, 막상 AWS 환경에서 운영 가능한 형태로 구성하려고 보니 그렇게 단순하지 않았다.</p>
<p>subnet, security group, replication group, endpoint 주입, 비용까지 같이 봐야 했다.<br>
역시 인프라는 만들기 시작하면 생각할 게 계속 늘어난다.</p>
<p>이번 작업을 통해 캐시도 단순한 부가 기능이 아니라, 서비스 성능과 안정성에 직접 영향을 주는 인프라라는 걸 다시 느꼈다.</p>
<p>특히 배차 서비스처럼 실시간성이 중요한 도메인에서는 <strong>빠른 조회를 위한 캐시와 신뢰 가능한 영속 저장소를 분리하는 것</strong>이 중요하다.</p>
<p>아무튼 이번에는 ElastiCache Valkey로 Redis GEO 캐시 인프라를 구성해봤다.<br>
다음에는 이 구조를 Terraform으로 어떻게 관리했는지도 따로 정리해봐야겠다.</p>