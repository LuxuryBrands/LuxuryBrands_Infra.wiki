- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-exec.html
- [https://towardsthecloud.com/amazon-ecs-execute-command-access-container#:~:text=To access an Amazon ECS,include the required SSM permissions](https://towardsthecloud.com/amazon-ecs-execute-command-access-container#:~:text=To%20access%20an%20Amazon%20ECS,include%20the%20required%20SSM%20permissions).

```
enableExecuteCommand:true
```

```
aws ecs update-service \
    --cluster de-2-1-ecs \
    --task-definition de-2-1-airflow \
    --service de-2-1-airflow-service \
    --enable-execute-command

aws ecs describe-tasks \
    --cluster cluster-name \
    --tasks task-id
```

```
aws ecs execute-command --cluster de-2-1-ecs \
    --task {task_id} \
    --container webserver \
    --interactive \
    --command "/bin/sh"
```