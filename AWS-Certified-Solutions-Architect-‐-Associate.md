# AWS EC2
- 예약 인스턴스(RI)는 1 년 또는 3 년 기간으로 약정하는 경우 EC2 사용 요금을 상당히 
할인해 주는 EC2 상품
- 


# AWS S3

## AWS S3 File Gateway
- Amazon S3 파일 게이트웨이를 생성하여 회사의 스토리지 공간을 확장합니다. S3 수명 주기 정책을 생성하여 7일 후에 데이터를 S3 Glacier Deep Archive로 전환합니다. 
   - 사용 가능한 스토리지 공간을 늘림 = Storage Gateway.
   - 스토리지 게이트웨이는 온프레미스 스토리지와 AWS 스토리지를 합쳐 사실상 무제한의 스토리지를 향유하는 것을 목적으로 하는 서비스
   - Amazon S3 File Gateway 의 사용 사례로는 (a) 최근에 액세스한 데이터에 대해 빠른 로컬 액세스를 유지하면서 온프레미스 파일 데이터를 Amazon S3 로 마이그레이
     션.SMB(서버 메시지 블록) 버전 2 및 3 을 사용하여 게이트웨이에 연결하는 Windows 클라이언트를 지원합니다.
   - Amazon S3 File Gateway 는 온프레미스 애플리케이션이 Amazon S3 클라우드 스토리지를 원활하게 사용할 수 있도록 하는 하이브리드 클라우드 스토리지 서비스입니다. 
     Amazon S3 에 대한 파일 인터페이스를 제공하고 SMB 및 NFS 프로토콜을 지원합니다. 또한 지정된 기간이 지나면 데이터를 S3 Standard에서 S3 Glacier Deep Archive로     
     자동 전환할 수 있는 S3 수명 주기 정책을 지원합니다. 이 솔루션은 짧은 대기 시간 액세스를 유지하면서 회사의 사용 가능한 저장 공간을 늘리는 요구 사항을 충족합니다. 
     가장 최근에 액세스한 파일에 저장하고 파일 수명 주기 관리를 제공하여 향후 스토리지 문제를 방지합니다. 

##  S3 Intelligent-Tiering (S3 지능형 계층화) 
- S3 Intelligent-Tiering - 액세스 빈도 또는 불규칙한 사용 패턴을 모를 때 완벽한 사용 
사례입니다. 
Amazon S3는 다양한 사용 사례를 위해 설계된 다양한 스토리지 클래스를 제공합니다. 
여기에는 자주 액세스하는 데이터의 범용 스토리지를 위한 S3 Standard가 포함됩니다. 
액세스 패턴을 알 수 없거나 변경하는 데이터를 위한 S3 Intelligent-Tiering; S3 
Standard-Infrequent Access(S3 Standard-IA) 및 S3 One Zone-Infrequent Access(S3 One 
Zone-IA)는 수명이 길지만 액세스 빈도가 낮은 데이터를 위한 것입니다. 장기 아카이브 및 
디지털 보존을 위한 Amazon S3 Glacier(S3 Glacier) 및 Amazon S3 Glacier Deep Archive(S3 
Glacier Deep Archive). 기존 AWS 리전에서 충족할 수 없는 데이터 레지던시 요구 사항이 
있는 경우 S3 Outposts 스토리지 클래스를 사용하여 S3 데이터를 온프레미스에 저장할 수 
있습니다. 
Amazon S3는 수명 주기 동안 데이터를 관리하는 기능도 제공합니다. S3 수명 주기 정책이 
설정되면 애플리케이션을 변경하지 않고도 데이터가 자동으로 다른 스토리지 클래스로 
전송됩니다. 
[docs](https://aws.amazon.com/getting-started/hands-on/getting-started-using-amazon-s3-intelligent-tiering/?nc1=h_ls)
   예측할 수 없는 패턴 = S3 Intelligent Tiering.

## Amazon S3 Glacier Deep Archive
- Amazon S3 Glacier Deep Archive는 거의 액세스하지 않고 몇 시간의 
검색 시간이 허용되는 데이터의 장기 보존을 위한 안전하고 내구성이 있으며 매우 저렴한 
Amazon S3 스토리지 클래스입니다. Amazon S3에서 가장 저렴한 스토리지 옵션이므로 
1개월 후에 액세스하지 않는 백업 파일을 저장하는 데 비용 효율적인 선택입니다. S3 수명 
주기 구성을 사용하여 1개월 후에 객체를 S3 Standard에서 S3 Glacier Deep Archive로 
자동 전환할 수 있습니다. 이렇게 하면 자주 액세스하지 않는 백업 파일의 저장 비용이 
최소화됩니다. 
 
1개월 이후 파일에 접근하지 않음 = S3 Glacier Deep Archive  Amazon S3 Glacier Deep Archive 는 콜드 스토리지

# AWS EBS/EFS
- EBS와 EFS의 가장 큰 차이점 중 하나는 EBS는 단일 AZ안에서만 접근이 가능한 저장소인 반면, EFS 는 다중 AZ 안에서도 접근이 가능한 저장소라는 점
- 프로덕션 EBS 볼륨의 EBS 스냅샷을 만듭니다. EBS 스냅샷에서 EBS 빠른 스냅샷 복원 기능을 켭니다. 스냅샷을 새 EBS 볼륨으로 복원합니다. 테스트 환경의 EC2 인스턴스에 새 
  EBS 볼륨을 연결합니다. 

# AWS Snowball Edge
- AWS Snowball 및 AWS Snowball Edge 는 기존 저장소에서 네트워크 대역폭이 충분하지 않을 때, 대용량 데이터 세트를 클라우드로 이전하는데 도움이 됩니다. Snowball 장치는 80TB, Snowball Edge 는 100TB 까지 한번에 이동 가능합니다. [snowball edge docs](https://aws.amazon.com/ko/blogs/korea/aws-snowball-and-aws-snowball-edge-available-in-asia-pacific-seoul-region/)
- Snowball 과 Snowball Edge 의 기본적인 차이점은 제공하는 용량입니다. Snowball 은 총 50TB 또는 80TB를 제공하며 그 중 42TB 또는 72TB를 사용할 수 있고 Amazon Snowball Edge 는 100TB를 제공하며 그 중 83TB를 사용할 수 있습니다.

# AWS SQS
- Amazon SQS는 마이크로서비스, 분산 시스템 및 서버리스 애플리케이션을 분리하고 확장할 수 있는 완전관리형 메시지 대기열 서비스입니다. SQS 는 메시지 지향 미들웨어 관리 
  및 운영과 관련된 복잡성과 오버헤드를 제거하고 개발자가 차별화 작업에 집중할 수 있도록 합니다. 새 이미지가 S3 버킷에 업로드되면 SQS 는 Lambda 함수를 트리거하여 이미 
  지를 처리하고 압축합니다. 이미지가 처리되면 SQS 메시지가 삭제되어 Lambda 함수가 상태 비저장 및 내구성이 보장됩니다. 
- SQS Queue 로 갑작스레 작업이 몰려도 추후 처리하도록 보관 가능. Auto Scaling 그룹으로 여러 EC2 인스턴스의 확장/축소를 적절하게 지원
- 주문이 접수된 순서대로 처리되도록 하기 위한 최상의 솔루션은 Amazon SQS FIFO(선입선출) 대기열을 사용하는 것
- 대량의 데이터 처리 + 확장성 개선 = SQS queue + Lambda 조합

# AWS Secrets Manager
- 다중 리전 애플리케이션에 필수 리전의 복제된 암호에 대한 액세스 권한을 부여하고 Secrets Manager 를 사용하여 복제본이 기본 암호와 동기화된 상태를 유지할 수 있습니다. 
  Secrets Manager 를 사용하면 데이터베이스 자격 증명, API 키 및 기타 비밀을 포함한 비밀을 저장, 검색, 관리 및 교체할 수 있습니
  다. [Secrets Manager docs](https://aws.amazon.com/ko/blogs/security/how-to-replicate-secrets-aws-secrets-manager-multiple-regions/)

# AWS RDS
- Aurora 는 자동으로 3개의 AZ에 6개의 복제본을 생성. 이러한 복제본은 읽기 부하 분산 효과가 있음.
- 프로비저닝된 IOPS 볼륨은 솔리드 스테이트 드라이브(SSD)로 지원되며 중요한 I/O 
집약적인 데이터베이스 애플리케이션을 위해 설계된 최고 성능의 EBS 볼륨입니다. 
이러한 볼륨은 극히 짧은 대기 시간이 필요한 IOPS 집약적 워크로드와 처리량 집약적 
워크로드 모두에 이상적입니다.

# AWS Network Firewall
- 회사가 프로덕션 VPC 로 들어오고 나가는 트래픽을 보호하는 솔루션을 구현
   - AWS Network Firewall 을 사용하면 VPC 경계에서 네트워크 트래픽을 필터링할 수 있음 [network firewall docs](https://docs.aws.amazon.com/ko_kr/vpc/latest/userguide/network-firewall.html)

# AWS Firewall Manager 
- AWS Organization 의 여러 계정과 애플리케이션에서 방화벽 규칙을 중앙에서 구성 및 관리할 수 있는 보안 관리 서비스입니다. AWS Firewall Manager를 사용하면 조직의 여   
  러 계정 및 리소스에 대한 AWS WAF 규칙, AWS Shield Advanced 보호, Amazon Virtual Private Cloud(VPC) 보안 그룹 및 AWS Network Firewall 및 Amazon Route 53 
  Resolver DNS Firewall 규칙을 중앙에서 구성할 수 있습니다. [firewall manager docs](https://aws.amazon.com/ko/firewall-manager/faqs/)

# AWS Quicksight
- 시각화 = Quicksight
- 기본적으로 Amazon QuickSight 의 대시보드는 누구와도 공유되지 않으며 소유자만 액세스할 수 있습니다. 그러나 대시보드를 게시한 후에는 QuickSight 계정의 다른 사용자 
  또는 그룹과 공유할 수 있습니다. [docs](https://docs.aws.amazon.com/quicksight/latest/user/sharing-a-dashboard.html)
- Amazon QuickSight 는 PostgreSQL 용 Amazon S3 및 Amazon RDS 를 비롯한 다양한 데이터 소스에서 대화형 대시보드 및 보고서를 생성할 수 있는 데이터 시각화 서비스입니
  다. 모든 데이터 소스를 연결하고 QuickSight 에서 새 데이터 세트를 만든 다음 대시보드를 게시하여 데이터를 시각화할 수 있습니다. 또한 적절한 사용자 및 그룹과 대시보드  
  를 공유하고 IAM 역할 및 권한을 사용하여 액세스 수준을 제어할 수 있습니다.

# AWS ALB
## AWS Gateway Load Balancer
- Gateway Load Balancer 를 사용하면 방화벽, 침입 탐지 및 방지 시스템, 심층 패킷 검사 시스템과 같은 가상 어플라이언스를 배포, 확장 및 관리할 수 있습니다. Gateway Load Balancer 는 Gateway Load Balancer 엔드포인트를 사용하여 VPC 경계 전체에서 트래픽을 안전하게 교환합니다. [docs](https://docs.aws.amazon.com/ko_kr/elasticloadbalancing/latest/gateway/introduction.html) 
- 오늘 AWS Gateway Load Balancer(GWLB)가 정식 출시되었다는 소식을 알려드리고자 합니다. 이를 통해 타사 가상 어플라이언스의 가용성을 쉽고 비용 효율적으로 배포, 확장 
및 관리 할 수있는 서비스 방화벽 , 침입 감지 및 방지 시스템과 클라우드의 심층 패킷 검사 시스템. AWS 파트너 네트워크 및 AWS Marketplace 파트너는 규모, 가용성 및 서비스 제공이라는 복잡한 문제를 해결하지 않고도 AWS 고객에게 가상 어플라이언스를 서비스로 제공 할 수도 있습니다. [docs](https://aws.amazon.com/ko/blogs/korea/introducing-aws-gateway-load-balancer-easy-deployment-scalability-and-high-availability-for-partner-appliances/)

# AWS Cost Explorer
- AWS Cost Explorer는 비용과 사용량을 보고 분석할 수 있는 도구입니다. 기본 그래프, Cost 
Explorer 비용 및 사용량 보고서 또는 Cost Explorer RI 보고서를 사용하여 사용량 및 
비용을 탐색할 수 있습니다. 최대 지난 12개월 동안의 데이터를 보고 향후 12개월 동안 
지출할 가능성이 있는 금액을 예측하고 구매할 예약 인스턴스에 대한 추천을 받을 수 
있습니다. 비용 탐색기를 사용하여 추가 조사가 필요한 영역을 식별하고 비용을 이해하는 
데 사용할 수 있는 추세를 볼 수 있습니다. 
https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html

# AWS Config
- AWS Config는 AWS 리소스 구성을 측정, 감사 및 평가할 수 있는 서비스입니다. Config는 
AWS 리소스 구성을 지속적으로 모니터링 및 기록하고, 원하는 구성을 기준으로 기록된 
구성을 자동으로 평가해 줍니다.  
https://aws.amazon.com/ko/config/
- Amazon S3 버킷에 무단 구성 변경이 없도록 하려면 솔루션 설계자가 적절한 규칙으로 
AWS Config를 켜야 합니다. AWS Config는 사용자가 업계 표준 및 내부 정책을 준수하는지 
AWS 리소스 구성을 감사하고 평가할 수 있는 서비스입니다. 리소스가 서로 어떻게 
관련되어 있는지에 대한 정보를 포함하여 리소스 및 해당 구성에 대한 자세한 보기를 
제공합니다. 적절한 규칙으로 AWS Config 를 켜면 사용자는 Amazon S3 버킷에 대한 무단 
구성 변경을 식별하고 수정할 수 있습니다.

# AWS CloudWatch
- AWS 계정에 직접 액세스할 수 없는 사람들과 CloudWatch 대시보드를 공유할 수 있습니다. 
대시보드를 공유할 때 다음 세 가지 방법으로 대시보드를 볼 수 있는 사람을 지정할 수 
있습니다. 
◎하나의 대시보드를 공유하고 대시보드를 볼 수 있는 사람들의 특정 이메일 주소를 
지정합니다. 이러한 각 사용자는 대시보드를 보기 위해 입력해야 하는 고유한 암호를 
만듭니다. 
◎링크가 있는 모든 사용자가 대시보드를 볼 수 있도록 단일 대시보드를 공개적으로 
공유합니다. 
◎계정의 모든 CloudWatch 대시보드를 공유하고 대시보드 액세스를 위한 타사 SSO(Single 
Sign-On) 공급자를 지정합니다. 이 SSO 공급자 목록의 구성원인 모든 사용자는 계정의 
모든 대시보드에 액세스할 수 있습니다. 이를 활성화하려면 SSO 공급자를 Amazon 
Cognito 와 통합합니다. SSO 공급자는 SAML(Security Assertion Markup Language)을 
지원해야 합니다. 
https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-dashboard-sharing.html

# AWS Kinesis Data Streams
- 피크 시간에 수십만 명의 사용자에게 서비스 제공 = Kinesis 사용
- 수 천 개의 Edge 장치로부터 경고 수집 및 저장 = Kinesis 사용
-  Amazon Kinesis Data Streams를 사용하면 특수 요구에 맞춰 스트리밍 데이터를 처리 
또는 분석하는 사용자 지정 애플리케이션을 구축할 수 있습니다. 수십 만개의 소스에서 
클릭 스트림, 애플리케이션 로그, 소셜 미디어와 같은 다양한 유형의 데이터를 Kinesis 
데이터 스트림에 추가할 수 있습니다. 그러면 몇 초 안에 애플리케이션에서 스트림의 해당 
데이터를 읽고 처리할 수 있습니다. 
https://aws.amazon.com/ko/kinesis/data-streams/faqs/?nc=sn&loc=6
- Amazon Kinesis Data Streams(KDS)는 확장성과 내구성이 뛰어난 실시간 데이터 스트리밍 
서비스입니다. 
KDS 는 웹사이트 클릭 스트림, 데이터베이스 이벤트 스트림, 금융 거래, 소셜 미디어 피드, 
IT 로그 및 위치 추적 이벤트와 같은 수십만 개의 소스에서 초당 기가바이트의 데이터를 
지속적으로 캡처할 수 있습니다.

# AWS Shield Advanced
- AWS Shield Advanced 는 정교한 대규모 DDoS 공격에 대한 추가 보호 및 완화, 
실시간에 가까운 공격에 대한 가시성, 웹 애플리케이션 방화벽 AWS WAF 와의 통합을 
제공합니다. DDoS 관련 급증 시 Amazon Elastic Compute Cloud(EC2), Elastic Load 
Balancing(ELB), Amazon CloudFront, AWS Global Accelerator 및 Amazon Route 53 요금 
보호를 제공합니다.

# AWS AppFlow
- Amazon AppFlow 는 Salesforce, SAP, Zendesk, Slack 및 ServiceNow 와 같은 
SaaS(Software-as-a-Service) 애플리케이션과 Amazon S3 및 Amazon Redshift 와 같은 
AWS 서비스 간에 데이터를 안전하게 전송할 수 있는 완전 관리형 통합 서비스입니다. 클릭 
몇 번이면 됩니다. 
https://aws.amazon.com/appflow/ 
- SaaS = Appflow. Appflow 는 완전 관리형 통합 서비스이기 때문에 운영 오버헤드가 적음. 
Amazon AppFlow 는 클릭 몇 번으로 Salesforce, Marketo, Slack 및 ServiceNow 와 같은 
SaaS(Software-as-a-Service) 애플리케이션과 Amazon S3 및 Amazon Redshift 와 같은 
AWS 서비스 간에 데이터를 안전하게 전송할 수 있게 해 주는 완전관리형 통합 서비스. 
https://aws.amazon.com/ko/appflow/faqs/

# AWS Direct Connect
- Direct Connect는 전용선을 통과하기 때문에 인터넷에 전송중인 데이터가 노출되지 
않음
- 회사의 온프레미스 애플리케이션에 대한 대역폭 제한 문제를 해결하고 내부 사용자 연결에 
대한 영향을 최소화하려면 이 새로운 연결을 통해 백업 트래픽을 전달하도록 새로운 AWS 
Direct Connect 연결을 설정해야 합니다. 이 솔루션은 회사의 데이터 센터와 AWS 간에 
안전한 고속 연결을 제공하여 회사가 인터넷 대역폭을 사용하지 않고 데이터를 빠르게 
전송할 수 있도록 합니다. 
참조: 
AWS Direct Connect 설명서: https://aws.amazon.com/directconnect/ 

# Amazon Macie
- Amazon Macie는 AWS에서 PII와 같은 민감한 데이터를 자동으로 검색, 분류 및 보호하는 
관리형 서비스입니다. S3에서 Macie를 활성화하면 업로드된 객체에서 PII를 검색할 수 
있습니다.