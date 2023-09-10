### VPC
- 이름태그 → DE-2-1
- IPv4 CIDR 블록   → 10.21.0.0/16
- Tenancy → 기본
- DNS 옵션
    - DNS 호스트 이름 활성화 -> EC2 인스턴스에 자동으로 호스트 이름 할당
    - DNS 확인 활성화


### S3
- 모든 퍼블릭 액세스 차단 해제
- 버킷정책 생성 (VPC제한)
    
    ```json
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "Access-to-specific-VPCE-only",
                "Effect": "Allow",
                "Principal": "*",
                "Action": "s3:*",
                "Resource": [
                    "arn:aws:s3:::de-2-1-s3",
                    "arn:aws:s3:::de-2-1-s3/*"
                ],
                "Condition": {
                    "StringEquals": {
                        "aws:SourceVpc": "{vpc-id}"
                    }
                }
            }
        ]
    }
    ```
- CORS
    
    ```json
    [
        {
            "AllowedHeaders": [
                "*"
            ],
            "AllowedMethods": [
                "HEAD",
                "GET",
                "PUT",
                "POST",
                "DELETE"
            ],
            "AllowedOrigins": [
                "*"
            ],
            "ExposeHeaders": []
        }
    ]
    ```


### Redshift
- private 서브넷으로 구성된 서브넷 그룹 지정
- dc2.large - 2cpu , 15memory , 0.16TB SSD
- 향상된 VPC 허용
- 퍼블릭 액세스 허용
    - 탄력적 IP 주소가 필요합니다. 하나를 선택하지 않으면 주소가 무작위로 할당됩니다.