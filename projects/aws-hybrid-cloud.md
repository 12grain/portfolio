# ☁️ AWS 하이브리드 클라우드 구축 & 보안 진단

> VMware 기반 조달청 인프라를 AWS 본사·지사·인트라넷 환경으로 전환하고,
> 보안그룹·NACL·WAF를 적용한 뒤 AWS 보안 가이드라인에 따라 진단한 팀 프로젝트

[⬅ 포트폴리오로 돌아가기](../README.md)

| 항목 | 내용 |
|---|---|
| 기간 | KDT 과정 중 수행 (구축 20일 · 보안 진단 18일) |
| 인원 | 5명 (KDT 클라우드 보안 과정 팀 프로젝트) |
| 내 역할 | **본사–지사 하이브리드 클라우드 연계 전체**, S3 정적 리소스 연결, CloudWatch<br>본사 **보안그룹·NACL** 설계, **WAF** 공격 차단 검증 및 로그 분석 |
| 사용 기술 | AWS VPC, EC2, ALB, S3, CloudFront, Route 53, ACM, AWS RAM, VPC Peering, CloudWatch, WAF |
| 자료 | [📄 구축 보고서](https://drive.google.com/file/d/1dvDa6eo6lItXeg9p9NTkOhk9NvLGuIpM/view?usp=sharing) · [📄 보안 진단 보고서](https://drive.google.com/file/d/128O6Knuw5u_dQCc4zuhHrzSc4DCPVNzv/view?usp=sharing) |

<br />

## 🗺 아키텍처

![AWS 아키텍처](../docs/images/aws-architecture.png)

| VPC | CIDR | 구성 |
|---|---|---|
| 본사 | 10.20.0.0/16 | Public/Private 서브넷 × 2 AZ, ALB, EC2 |
| 지사 | 172.20.0.0/16 | Public/Private 서브넷 × 2 AZ, ALB, EC2 |
| 공통 인트라넷 | 172.30.0.0/16 | 컨테이너 운영 환경 |

- 사용자 → **Route 53** → **본사 CloudFront** → 본사 ALB / **VPC Origin(지사 ALB)**
- 본사 ↔ 지사 ↔ 인트라넷 : **VPC 피어링**으로 사설망 통신

<br />

## 🙋‍♀️ 내가 한 일

### Phase 1. 구축

**1) 본사–지사 하이브리드 클라우드 연계 (전체 담당)**
- **Route 53** 퍼블릭 호스팅 영역 생성, 도메인 업체에 NS 위임, 전파(`INSYNC`)와 `nslookup` 응답 확인
- **ACM** 인증서 발급 — CloudFront용 인증서는 **us-east-1(버지니아 북부)에서만** 쓸 수 있어 리전을 맞춰 발급
- **CloudFront** 배포 생성, 사용자 지정 도메인과 HTTPS 연결
- **VPC Origin + AWS RAM**으로 지사 ALB를 본사 계정에 공유 → 본사 CloudFront에서 본사·지사를 함께 배포 _(아래 트러블슈팅 참고)_

**2) CloudFront 캐시 동작 검증**
- 캐시 무효화(`/*`) 후 재요청해 캐시 재생성과 적중(Hit) 여부 확인

**3) VPC 피어링 & 라우팅**
- 본사 ↔ 지사 ↔ 인트라넷 피어링 연결, 양쪽 라우팅 테이블에 상대 CIDR 경로 등록
- 본사 Private EC2 → 지사 ALB, 지사 Private EC2 → 본사 ALB로 `curl` 요청을 보내 **양방향 사설 통신** 검증

**4) S3 정적 리소스 연결**
- 웹 서비스 인덱스 파일과 리소스를 S3 버킷에 올리고 각 컨테이너에서 사용하도록 연결

**5) CloudWatch**
- 로그 그룹 구성, 서버 상태 모니터링

### Phase 2. 보안

**1) 보안그룹 & NACL (본사)**
- 보안그룹 : HTTP / HTTPS / SSH만 인바운드 허용
  - 연결 확인용으로 ICMP를 임시 허용해 ping 테스트 → 확인 후 **ICMP Flood·Ping of Death 대비로 규칙 삭제**
- NACL : Public / Private 서브넷 4개에 적용, 서비스 포트와 응답용 임시 포트(1024–65535)만 허용
  - 내부→외부, 내부→내부, 외부→내부 통신 테스트로 **stateless 규칙** 동작 확인

**2) WAF 공격 차단 검증 & 로그 분석**
- 팀에서 준비한 웹 공격을 보내 WAF 차단 여부 확인
- 로그를 분석하던 중 **팀 테스트 트래픽이 아닌 외부 IP의 실제 공격 시도**도 탐지·차단되고 있는 것을 확인

<br />

## 🔧 트러블슈팅

### 1. 본사·지사를 하나의 도메인으로 서비스하기

- **문제** : 본사와 지사가 같은 도메인으로 서비스되길 원했지만, 각 계정에서 CloudFront를 따로 만들면 배포마다 도메인이 달라져서 하나로 묶을 수 없었다.
- **원인** : 본사와 지사는 **서로 다른 AWS 계정**이라 본사 CloudFront가 지사 계정의 ALB를 원본(Origin)으로 바로 지정할 수 없었다.
- **해결** :
  1. 지사 계정에서 지사 ALB를 **CloudFront VPC Origin**으로 생성
  2. **AWS RAM**으로 이 VPC Origin을 본사 계정에 공유
     (CloudFront 관련 리소스라 서울 리전이 아니라 **us-east-1**에서 공유해야 했음)
  3. 본사 CloudFront 배포에 본사 ALB와 공유받은 지사 VPC Origin을 함께 원본으로 등록
- **결과** : 본사 CloudFront 한 곳에서 본사·지사 서비스를 **같은 도메인으로 배포**하고 관리 지점도 하나로 줄였다.

<!-- TODO (선택): 경로별로 어떻게 나눴는지(예: /branch/* → 지사) 쓰면 더 구체적 -->

<br />

## 💭 회고 & 개선 방향

- **RAM 공유 범위** : 구축 당시 RAM 공유에서 "누구에게나 공유 허용" 옵션을 썼다. 보안 단계에서 접근 통제를 맡으며 다시 보니 공유 범위가 너무 넓었다. 다시 한다면 AWS Organizations 안에서만, 필요한 계정에만 공유하겠다.
- **SSH 허용 범위** : 보안그룹에서 SSH(22)를 0.0.0.0/0으로 열어 두었다. 실무라면 관리자 IP만 허용하거나 Bastion Host·SSM Session Manager로 접근을 대신하겠다.
- **WAF 로그에서 배운 점** : 테스트용으로 띄운 서비스에도 외부 공격이 바로 들어오는 것을 보고, 퍼블릭에 노출된 순간부터 보안 설정이 필요하다는 걸 체감했다.

<br />

[⬅ 포트폴리오로 돌아가기](../README.md)
