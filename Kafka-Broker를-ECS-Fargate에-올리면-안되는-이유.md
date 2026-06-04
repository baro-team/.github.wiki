<blockquote>
<p>control-service는 Kafka에 차량 상태를 발행하고,<br>
dispatch-service는 Kafka 메시지를 소비해 Redis GEO를 갱신하는 구조 정리</p>
</blockquote>
<hr>
<h2 data-heading="들어가며">들어가며</h2>
<p>Kafka를 처음 인프라에 올리려고 했을 때 가장 먼저 든 생각은 이거였다.</p>
<blockquote>
<p>“우리 서비스가 이미 ECS Fargate에서 돌고 있는데, Kafka broker도 그냥 컨테이너로 띄우면 되지 않을까?”</p>
</blockquote>
<p>처음에는 꽤 괜찮아 보였다.<br>
Kafka도 Docker 이미지로 실행할 수 있고, ECS도 컨테이너를 관리해주는 서비스니까 자연스럽게 그렇게 생각했다.</p>
<p>그런데 막상 Kafka broker를 운영 관점에서 보니까 생각보다 단순하지 않았다.</p>
<p>이번 프로젝트에서는 최종적으로 이렇게 나눠서 보기로 했다.</p>
<pre><code class="language-text">control-service  → ECS Fargate, Kafka producer
dispatch-service → ECS Fargate, Kafka consumer
Kafka broker     → EC2 1대 + Docker + EBS + Cloud Map
</code></pre>
<p><code>control-service</code>와 <code>dispatch-service</code> 같은 애플리케이션은 ECS Fargate에 올리기 괜찮았다.<br>
반면 Kafka broker는 고정된 broker ID, 네트워크 주소, 디스크, 장애 복구까지 같이 봐야 했다.</p>
<p>정리하면 Kafka broker는 이런 것들을 챙겨야 했다.</p>
<pre><code class="language-text">- broker identity
- 고정 네트워크 주소
- persistent storage
- log directory 관리
- advertised.listeners 설정
- 장애 발생 시 복구 절차
</code></pre>
<p>그래서 이번 글에서는 Kafka broker를 ECS Fargate에 올리지 않고, EC2에 직접 구축하기로 한 이유를 정리해보려고 한다.</p>
<hr>
<h2 data-heading="현재 Kafka 사용 흐름">현재 Kafka 사용 흐름</h2>
<p>먼저 현재 프로젝트에서 Kafka가 어떻게 쓰이는지부터 정리해보면 이렇다.</p>
<pre><code class="language-text">[control-service]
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
</code></pre>
<p>여기서 중요한 건 Kafka broker가 Valkey에 직접 쓰는 구조가 아니라는 점이다.</p>
<p><code>control-service</code>는 차량 상태 데이터를 Kafka topic으로 발행한다.<br>
<code>dispatch-service</code>는 해당 topic을 소비해서 Redis GEO에 차량을 저장하거나 제거한다.</p>
<p>현재 역할을 나누면 다음과 같다.</p>

컴포넌트 | 역할
-- | --
control-service | 차량 상태를 Kafka에 발행
Kafka broker | vehicle-data-topic 메시지 전달
dispatch-service Kafka consumer | 차량 상태 메시지를 소비해 Redis GEO 갱신
ElastiCache Valkey | 배차 후보 차량 위치 캐시
dispatch-service 배차 API | Redis GEO에서 가까운 차량 조회


<p>이번 프로젝트에서는 완전관리형 서비스보다 Kafka 구조를 직접 제어하고, 비용을 줄이는 것이 더 중요했다.</p>
<p>그래서 최종 결론은 이렇게 정리했다.</p>
<pre><code class="language-text">Kafka producer/consumer application은 ECS Fargate에 올리고,
Kafka broker는 EC2에 직접 구축한다.
</code></pre>
<hr>
<h2 data-heading="정리">정리</h2>
<p>Kafka broker를 ECS Fargate에 올리는 것도 기술적으로 시도는 가능하다.<br>
다만 이번 프로젝트에서는 운영 구조를 생각했을 때 EC2가 더 맞다고 판단했다.</p>
<p>Kafka broker는 다음 요소들을 함께 봐야 했다.</p>
<pre><code class="language-text">- broker identity
- persistent log storage
- advertised.listeners
- 장애 복구
- producer / consumer 연결 안정성
</code></pre>
<p>반면 <code>control-service</code>, <code>dispatch-service</code> 같은 Kafka client application은 ECS Fargate와 잘 맞았다.<br>
<code>control-service</code>는 Kafka에 차량 상태를 발행하고, <code>dispatch-service</code>는 해당 메시지를 소비해 Redis GEO를 갱신한다.</p>
<p>MSK도 좋은 선택지였지만, 이번 프로젝트에서는 비용과 직접 제어 가능성을 같이 봐야 했다.<br>
서울 리전 기준으로 Kafka 인프라를 24시간 유지한다고 보면 MSK는 broker instance, storage, 데이터 전송량, Serverless의 cluster-hour 같은 비용이 붙는다. 작은 규모에서 가볍게 쓰기에는 EC2 직접 구축이 더 현실적이었다.</p>
<p>그래서 우리는 최종적으로 이렇게 결정했다.</p>
<blockquote>
<p><strong>Kafka client application은 ECS Fargate에 올리고, Kafka broker는 EC2에 직접 구축한다.</strong></p>
</blockquote>
<p>이번 결정은 단순히 비용만 보고 내린 건 아니었다.<br>
Kafka broker의 stateful한 특성을 직접 다뤄보고, broker ID, EBS volume, listener 설정, 장애 복구 흐름까지 확인해보는 것이 이번 프로젝트에 더 잘 맞았다.</p>
<p>Kafka는 처음 보면 메시지 큐처럼 보이지만, 실제로 운영 구조를 보면 디스크와 네트워크 정체성이 꽤 중요한 시스템처럼 느껴졌다.</p>
<p>이번 작업을 하면서 Kafka broker를 어디에 둘지는 단순한 배포 방식 선택이 아니라, 장애가 났을 때 어디까지 직접 이해하고 복구할 것인지에 대한 결정이라는 걸 느꼈다.</p>