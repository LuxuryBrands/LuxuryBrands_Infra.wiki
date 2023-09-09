### [ECS-CLI](https://github.com/aws/amazon-ecs-cli)

`ecs-cli`는 주로 Docker Compose 파일을 ECS Task Definition으로 변환하고 관련된 작업을 수행하는데 사용됩니다.  
클러스터 목록 조회와 같은 작업은 일반 AWS CLI나 AWS Management Console에서 수행하는 것이 더 적합합니다.  

- 설정파일 위치 -> ~/.ecs 
- cluster
- service
    - Service는 한 개 이상의 Task 인스턴스를 관리하는 논리적인 단위입니다.
    - Service는 동일한 Task 정의를 기반으로 한 Task 인스턴스를 생성하고 관리합니다.
- task
    - Task는 하나 이상의 컨테이너를 실행하는 논리적인 단위입니다.
    - 한 Task 내에 여러 개의 컨테이너가 들어갈 수 있습니다. 일반적으로 관련된 컨테이너를 그룹화하여 실행할 때 사용합니다.
- ecs-parameter 
    - Docker Composefile 이 제공하지 않는, Task Definition에 대한 환경 변수와 같은 구성 정보를 제공


```
brew install amazon-ecs-cli

#ecs프로필 - 사용자
ecs-cli configure profile [default]
--profile-name profile_name 
--access-key $AWS_ACCESS_KEY_ID 
--secret-key $AWS_SECRET_ACCESS_KEY
[--session-token AWS_SESSION_TOKEN]

#클러스터 - 지역, ECS 클러스터
ecs-cli configure [default]
--config-name configuration_name
--cluster cluster_name 
--default-launch-type {*EC2|FARGATE} 
--region region_name 

#클러스터 생성
ecs-cli up --spot-price 0.03

ecs-cli compose \
--project-name DE-2-1-airflow \ 
--file docker-compose.dev.yaml \
--region us-west-2 \
--cluster-config de-2-1 \
--ecs-profile de-2-1 \
--debug
service up



# 작업 생성
ecs-cli compose up
ecs-cli compose ps

```