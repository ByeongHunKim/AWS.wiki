

# EBS/EFS
- EBS와 EFS의 가장 큰 차이점 중 하나는 EBS는 단일 AZ안에서만 접근이 가능한 저장소인 반면, EFS 는 다중 AZ 안에서도 접근이 가능한 저장소라는 점

# Snowball Edge
- AWS Snowball 및 AWS Snowball Edge 는 기존 저장소에서 네트워크 대역폭이 충분하지 않을 때, 대용량 데이터 세트를 클라우드로 이전하는데 도움이 됩니다. Snowball 장치는 80TB, Snowball Edge 는 100TB 까지 한번에 이동 가능합니다. [snowball edge docs](https://aws.amazon.com/ko/blogs/korea/aws-snowball-and-aws-snowball-edge-available-in-asia-pacific-seoul-region/)
- Snowball 과 Snowball Edge 의 기본적인 차이점은 제공하는 용량입니다. Snowball 은 총 50TB 또는 80TB를 제공하며 그 중 42TB 또는 72TB를 사용할 수 있고 Amazon Snowball Edge 는 100TB를 제공하며 그 중 83TB를 사용할 수 있습니다.

# SQS
- SQS Queue 로 갑작스레 작업이 몰려도 추후 처리하도록 보관 가능. Auto Scaling 그룹으로 여러 EC2 인스턴스의 확장/축소를 적절하게 지원. 