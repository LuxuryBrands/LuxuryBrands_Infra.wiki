<h3>ECR</h3>
<ul>
<li>AWS 도커 이미지 저장소 서비스 (퍼블릭 레포 무료)</li>
</ul>

<br/>

<h3>ECS</h3>
<ul>
<li>
<p>AWS에서 직접 개발한 Docker 기반 컨테이너 예약 및 오케스트레이션 시스템 서비스</p>
<ul>
<li>컨테이너별 Task(컨테이너 이미지, CPU, 메모리, 환경 변수)를 정의한다</li>
<li>작업할 Task를 지정하고, Task에 맞춰 컨테이너를 실행한다</li>
</ul>
</li>
<li>
<p>EC2 인스턴스 , Fargate 실행 모드가 있다</p>
</li>
<li>
<p>(비용)</p>
<p>Fargate 하단 참고</p>
<p>EC2 → EC2 사용량 초단위 청구 시간당 약 $0.0778 시간당</p>
</li>
</ul>
<br/>

<h3>EKS</h3>
<ul>
<li>K8s 클러스터, 컨테이너 및 워크로드를 쉽게 배포하고 관리할 수 있도록 하는 서비스</li>
<li>EC2 인스턴스 , Fargate 실행 모드가 있다</li>
<li><a href="https://aws.amazon.com/ko/blogs/containers/running-airflow-workflow-jobs-on-amazon-eks-spot-nodes/">구현문서</a></li>
</ul>
<br/>

<blockquote>
<p><strong>AWS Fargate</strong>
<br/> : 완전 관리형 서버리스 컴퓨팅 서비스 → 사용량에 따라 요금부과</p>
<ul>
<li>
<p>컨테이너(인스턴스)  배포 및 관리 자동화 → 인프라관리는 AWS에게 위임함</p>
</li>
<li>
<p>컨테이너별 CPU , 메모리정보만 지정하면 자동으로 인스턴스를 생성한다</p>
</li>
<li>
<p>ECS 및 EKS 에서 작동 모드로 작동한다</p>
</li>
<li>
<p>(비용)</p>


  | 오하이오 | 절감계획 | spot
-- | -- | -- | --
시간당 vCPU당 | 0.04656 USD | 0.003556 USD | 0.01257475 USD
시간당 GB당 | 0.04048 USD | 0.032384 USD | 0.0013808 USD


<pre><code class="language-json">단위 변환 관리 이벤트
태스크 또는 포드 수: 1 일별 * (730 시간(1달 기준) / 24 시간(하루 기준)) = 30.42 월별
평균 기간: 10 minutes = 0.17 hours
요금 계산
30.42 태스크 x 1 vCPU x 0.17 시간 x 0.04656 시간당 USD = 0.24 vCPU 시간 요금 USD
30.42 태스크 x 2.00 GB x 0.17 시간 x 0.00511 시간당 GB당 USD = 0.05 GB 시간 요금 USD
20 GB - 20 GB(추가 요금 없음) = 0.00 태스크당 청구 가능한 임시 스토리지 GB
0.24 vCPU 시간 요금 USD + 0.05 GB 시간 요금 USD = 0.29 합계 USD
Fargate 비용 (월별): 0.29 USD
</code></pre>
</li>
</ul>
</blockquote>


> [Spot Instance](https://www.workfall.com/learning/blog/how-to-run-fault-tolerant-workloads-for-up-to-90-off-using-amazon-ec2-spot-instances/)
> 
> - 2020년 1월부터 스팟 인스턴스를 중지하고 다시 시작할 수 있습니다.
>     - Auto Scaling 그룹의 일부가 아니어야 합니다.
>     - EBS 지원이어야 합니다
>     - 사용자가 인스턴스를 직접 중지하거나 종료하는 경우 초 단위로 요금이 청구됩니다.