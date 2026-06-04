<blockquote>
<p>public으로 열지 않은 RDS에<br>
DataGrip, DBeaver 같은 로컬 DB 툴로 접속하는 구조 만들기</p>
</blockquote>
<hr>
<h2 data-heading="들어가며">들어가며</h2>
<p>개발하다 보면 결국 DB를 직접 확인해야 하는 순간이 온다.</p>
<p>로그만 보고는 애매하고, API 응답만 봐도 찝찝하고, 결국 DataGrip이나 DBeaver를 켜서 테이블을 직접 보고 싶어지는 그런 순간이 있다.</p>
<p>그런데 이번 프로젝트의 RDS는 private subnet에 있었다.</p>
<pre><code class="language-text">Local PC ─ X ─> Private RDS
</code></pre>
<p>당연히 로컬 PC에서 RDS endpoint로 바로 접속할 수 없다.<br>
그리고 보안상 RDS를 public으로 여는 것도 하고 싶지 않았다.</p>
<p>처음에는 “그냥 내 IP만 보안그룹에 열면 되는 거 아닌가?” 싶기도 했다.<br>
근데 그렇게 하기 시작하면 운영 실수의 여지가 너무 커진다.</p>
<p>그래서 이번에는 <strong>RDS는 private subnet에 그대로 두고, SSM 전용 Bastion EC2를 경유해서 로컬 DB 툴로 접속하는 구조</strong>를 만들었다.</p>
<p>최종 구조는 다음과 같다.</p>
<pre><code class="language-text">Local PC
  → AWS Systems Manager Session Manager
  → Private Subnet Bastion EC2
  → Private RDS PostgreSQL
</code></pre>
<p>즉, SSH로 Bastion에 들어가는 방식이 아니라, <code>aws ssm start-session</code>으로 포트포워딩을 여는 방식이다.</p>
<hr>
<h2 data-heading="왜 이런 구조가 필요했을까?">왜 이런 구조가 필요했을까?</h2>
<p>RDS는 가능하면 public으로 열지 않는 게 좋다.</p>
<p>물론 public RDS에 보안그룹으로 내 IP만 허용하는 방식도 가능하다.<br>
하지만 개발자가 여러 명이거나, IP가 바뀌거나, 임시로 열어둔 규칙을 까먹으면 문제가 생길 수 있다.</p>
<p>특히 이런 설정은 조금 무섭다.</p>
<pre><code class="language-text">publicly_accessible = true
5432 open
</code></pre>
<p>보안그룹으로 막는다고 해도, DB가 인터넷에서 접근 가능한 위치에 있다는 것 자체가 찝찝하다.</p>
<p>그래서 RDS는 private subnet에 두고, 외부에서는 직접 접근하지 못하게 유지했다.</p>
<pre><code class="language-text">publicly_accessible = false
</code></pre>
<p>문제는 개발할 때다.</p>
<p>개발 중에는 DB 툴로 직접 접속해서 확인해야 할 일이 꽤 많다.</p>
<pre><code class="language-text">- 회원가입 후 user row가 제대로 생겼는지
- dispatch_request 상태가 PENDING에서 MATCHED로 바뀌었는지
- 테스트 데이터가 의도대로 들어갔는지
- API 오류가 DB 데이터 문제인지 확인해야 할 때
</code></pre>
<p>RDS는 private으로 유지하고 싶은데, 로컬 DB 툴 접속은 필요하다.<br>
그래서 중간 경로가 필요했다.</p>
<p>이번에는 그 중간 경로로 <strong>SSM Bastion EC2</strong>를 사용했다.</p>
<hr>
<h2 data-heading="Bastion이란?">Bastion이란?</h2>
<p>Bastion은 외부에서 직접 접근할 수 없는 private 리소스에 접근하기 위한 중간 접속 서버다.</p>
<p>이번 경우에는 RDS가 private subnet에 있으므로 로컬 PC에서 바로 접속할 수 없다.</p>
<pre><code class="language-text">Local PC ─X─> Private RDS
</code></pre>
<p>그래서 VPC 내부에 작은 EC2를 하나 두고, 그 EC2를 경유해서 RDS에 접속한다.</p>
<pre><code class="language-text">Local PC
  → Bastion EC2
  → Private RDS
</code></pre>
<p>여기까지만 보면 일반적인 Bastion 구조다.</p>
<p>그런데 이번에 만든 건 SSH Bastion이 아니라 <strong>SSM Bastion</strong>이다.</p>
<hr>
<h2 data-heading="SSH Bastion이 아니라 SSM Bastion을 쓴 이유">SSH Bastion이 아니라 SSM Bastion을 쓴 이유</h2>
<p>전통적인 Bastion은 SSH를 쓴다.</p>
<pre><code class="language-text">Local PC
  → SSH 22번 포트
  → Bastion EC2
  → RDS
</code></pre>
<p>이 방식은 익숙하긴 한데, 챙겨야 할 게 있다.</p>
<pre><code class="language-text">- public IP
- SSH key
- 22번 포트 inbound rule
- 접속자별 key 관리
- 보안그룹 관리
</code></pre>
<p>이번에는 굳이 SSH를 열고 싶지 않았다.</p>
<p>그래서 AWS Systems Manager Session Manager, 줄여서 SSM을 사용했다.</p>
<p>SSM Bastion 구조에서는 EC2가 있어도 외부에서 직접 접속하지 않는다.</p>
<pre><code class="language-text">Local PC
  → AWS SSM
  → Private EC2 Bastion
  → Private RDS
</code></pre>
<p>즉, Bastion EC2는 있지만 다음이 필요 없다.</p>
<pre><code class="language-text">- public IP 없음
- SSH key 없음
- 22번 포트 안 엶
- inbound rule 없음
- SSM Agent와 IAM Role로만 접속
</code></pre>
<p>이게 꽤 마음에 들었다.</p>
<p>서버는 있지만 외부에서 SSH로 들어갈 구멍은 만들지 않는 구조다.</p>
<hr>
<h2 data-heading="전체 접속 흐름">전체 접속 흐름</h2>
<p>최종 접속 흐름은 다음과 같다.</p>
<pre><code class="language-text">Local PC
  |
  | aws ssm start-session
  v
AWS Systems Manager
  |
  v
Private Subnet Bastion EC2
  |
  | TCP 5432
  v
Private RDS PostgreSQL
</code></pre>
<p>로컬에서는 SSM 세션을 열면서 포트포워딩을 만든다.</p>
<pre><code class="language-bash">aws ssm start-session \
  --region ap-northeast-2 \
  --target {bastion_instance_id} \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["{rds_endpoint}"],"portNumber":["5432"],"localPortNumber":["15432"]}'
</code></pre>
<p>여기서 중요한 건 <code>localPortNumber</code>다.</p>
<p>위 명령을 실행하면 로컬 PC의 <code>15432</code> 포트가 RDS의 <code>5432</code> 포트로 연결된다.</p>
<p>그래서 DB 툴에서는 실제 RDS endpoint가 아니라 <code>localhost</code>로 접속한다.</p>
<pre><code class="language-text">Host: localhost
Port: 15432
Database: {database_name}
User: {database_user}
Password: Secrets Manager에서 조회한 RDS password
</code></pre>
<p>처음에는 이게 약간 헷갈렸다.</p>
<p>RDS에 접속하는 건 맞는데, DB 툴에는 RDS host를 넣지 않는다.<br>
SSM 포트포워딩이 로컬 포트와 RDS를 이어주기 때문에 DB 툴 입장에서는 <code>localhost:15432</code>로 접속하는 것이다.</p>
<hr>
<h2 data-heading="왜 EC2가 필요한가?">왜 EC2가 필요한가?</h2>
<p>SSM 포트포워딩은 결국 VPC 내부에서 RDS에 접근할 수 있는 대상이 필요하다.</p>
<p>현재 로컬 PC는 VPC 내부에 없다.</p>
<p>그래서 다음 중 하나가 필요하다.</p>
<pre><code class="language-text">- VPN
- Bastion EC2
- ECS task
</code></pre>
<p>VPN이 있으면 제일 깔끔할 수도 있다.</p>
<pre><code class="language-text">Local PC
  → VPN
  → VPC
  → RDS
</code></pre>
<p>하지만 현재는 VPN을 구성하지 않았다.</p>
<p>ECS task를 통해 SQL을 실행하는 방법도 있긴 하다.<br>
하지만 DataGrip이나 DBeaver 같은 로컬 DB 툴을 연결하기에는 애매하다.</p>
<p>결국 개발자가 로컬 DB 툴로 접근하는 용도까지 고려하면 Bastion EC2가 가장 단순했다.</p>
<hr>
<h2 data-heading="왜 t3.nano인가?">왜 t3.nano인가?</h2>
<p>Bastion EC2는 실제 애플리케이션을 실행하지 않는다.</p>
<p>역할은 정말 단순하다.</p>
<pre><code class="language-text">- SSM 세션 유지
- 로컬 포트 → RDS 포트 중계
</code></pre>
<p>그래서 큰 인스턴스가 필요 없다.</p>
<p>현재는 Amazon Linux 2023 기반 x86_64 AMI를 사용했고, 가장 단순한 저비용 선택지로 <code>t3.nano</code>를 사용했다.</p>
<p>솔직히 Bastion에 큰 인스턴스를 쓰는 건 좀 아깝다.<br>
얘는 뭔가를 열심히 계산하는 서버가 아니라, 안전하게 길만 열어주는 서버에 가깝다.</p>
<hr>
<h2 data-heading="보안그룹은 어떻게 잡았나?">보안그룹은 어떻게 잡았나?</h2>
<p>이번 구조에서 중요한 건 Bastion EC2가 외부 접속을 받지 않는다는 점이다.</p>
<h3 data-heading="Bastion Security Group">Bastion Security Group</h3>
<p>Bastion EC2는 외부에서 SSH로 들어가지 않는다.</p>
<p>그래서 inbound rule이 없다.</p>
<pre><code class="language-text">ingress: 없음
egress: 필요 범위 허용
</code></pre>
<p>egress는 SSM endpoint 접근과 RDS 접속을 위해 필요하다.</p>
<h3 data-heading="RDS Security Group">RDS Security Group</h3>
<p>RDS는 아무 곳에서나 접근하면 안 된다.</p>
<p>그래서 RDS security group에는 Bastion security group에서 오는 <code>5432</code>만 허용했다.</p>
<pre><code class="language-text">source: Bastion Security Group
port: 5432
</code></pre>
<p>즉, RDS 입장에서는 이런 구조다.</p>
<pre><code class="language-text">RDS에 접속 가능한 대상 = Bastion EC2만
</code></pre>
<p>로컬 PC는 RDS에 직접 접속하지 않는다.<br>
로컬 PC는 SSM을 통해 Bastion으로 포트포워딩을 열고, Bastion이 RDS에 접속한다.</p>
<hr>
<h2 data-heading="DB 비밀번호는 어디서 가져오나?">DB 비밀번호는 어디서 가져오나?</h2>
<p>RDS password는 코드나 문서에 직접 박아두면 안 된다.</p>
<p>이번 구조에서는 RDS password를 AWS Secrets Manager에서 조회한다.</p>
<p>DB 툴에 넣는 값은 이런 식이다.</p>
<pre><code class="language-text">Host: localhost
Port: 15432
Database: {database_name}
User: {database_user}
Password: Secrets Manager의 RDS master password
</code></pre>
<p>처음에 내부 문서에는 실제 password를 붙여넣어두기도 했는데, 블로그나 공개 문서에는 당연히 쓰면 안 된다.<br>
이런 값은 항상 <code>{password}</code>나 <code>Secrets Manager에서 조회</code> 정도로만 남기는 게 맞다.</p>
<p>아무튼 민감값은 글에 넣지 말자.<br>
나중에 지우는 게 더 귀찮다.</p>
<hr>
<h2 data-heading="SSH Bastion과 비교하면">SSH Bastion과 비교하면</h2>
<p>SSM Bastion은 SSH Bastion보다 관리 부담이 적다.</p>

항목 | SSH Bastion | SSM Bastion
-- | -- | --
Public IP | 보통 필요 | 불필요
SSH key | 필요 | 불필요
22번 포트 | 열어야 함 | 안 열어도 됨
Inbound rule | 필요 | 불필요
접속 제어 | SSH key / Security Group | IAM 권한
감사 로그 | 별도 구성 필요 | SSM / CloudTrail 기반 가능


<p>물론 SSM Bastion도 공짜로 모든 게 해결되는 건 아니다.</p>
<p>SSM Agent, IAM Role, Session Manager 권한, 네트워크 경로 같은 것들은 맞춰줘야 한다.<br>
그래도 SSH key를 관리하고 22번 포트를 여는 것보다 훨씬 깔끔하게 느껴졌다.</p>
<hr>
<h2 data-heading="실제 접속 순서">실제 접속 순서</h2>
<p>정리하면 실제 접속 순서는 이렇다.</p>
<h3 data-heading="1. AWS CLI 설정 확인">1. AWS CLI 설정 확인</h3>
<p>먼저 로컬에 AWS CLI가 설치되어 있고, profile 또는 credential 설정이 되어 있어야 한다.</p>
<pre><code class="language-bash">aws configure
</code></pre>
<p>또는 프로젝트에서 사용하는 profile이 있다면 해당 profile을 기준으로 설정한다.</p>
<h3 data-heading="2. SSM 포트포워딩 세션 열기">2. SSM 포트포워딩 세션 열기</h3>
<pre><code class="language-bash">aws ssm start-session \
  --region ap-northeast-2 \
  --target {bastion_instance_id} \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["{rds_endpoint}"],"portNumber":["5432"],"localPortNumber":["15432"]}'
</code></pre>
<p>이 터미널은 세션이 유지되는 동안 계속 켜둔다.</p>
<h3 data-heading="3. DB 툴에서 localhost로 접속">3. DB 툴에서 localhost로 접속</h3>
<p>DataGrip이나 DBeaver에서는 다음처럼 입력한다.</p>
<pre><code class="language-text">Host: localhost
Port: 15432
Database: {database_name}
User: {database_user}
Password: Secrets Manager에서 조회
</code></pre>
<p>여기서 host가 RDS endpoint가 아니라 <code>localhost</code>라는 점이 중요하다.</p>
<hr>
<h2 data-heading="정리">정리</h2>
<p>이번 작업의 핵심은 RDS를 public으로 열지 않고도 로컬 DB 툴에서 접근할 수 있는 안전한 경로를 만든 것이다.</p>
<p>정리하면 다음과 같다.</p>
<pre><code class="language-text">RDS는 private subnet에 둔다.
publicly_accessible = false를 유지한다.
로컬 PC는 RDS에 직접 접근하지 않는다.
SSM Bastion EC2를 경유해 포트포워딩한다.
DB 툴은 localhost:15432로 접속한다.
RDS password는 Secrets Manager에서 조회한다.
</code></pre>
<p>최종 구조는 다음과 같다.</p>
<pre><code class="language-text">Local PC
  → AWS SSM start-session
  → Private Bastion EC2
  → Private RDS PostgreSQL
</code></pre>
<p>처음에는 “DB 툴로 접속하려고 EC2까지 만들어야 하나?” 싶었다.<br>
근데 private RDS를 유지하면서 개발 편의성도 챙기려면 꽤 괜찮은 타협점이었다.</p>
<p>특히 SSH key, public IP, 22번 포트 없이 IAM 기반으로 접근을 제어할 수 있다는 점이 좋았다.</p>
<p>아무튼 이번에는 SSM Bastion으로 private RDS에 접속하는 구조를 정리해봤다.<br>
다음에는 이걸 VPN 기반 접근과 비교해봐도 좋을 것 같다.</p>