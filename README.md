# 📜 유지나 포트폴리오

> 유지나 (Jina Yu) · 네트워크 / 보안  엔지니어 지망

<br />

# 👋 Intro

> 안녕하세요! ***"직접 구축하고, 직접 점검하는"*** 엔지니어를 목표로 하는 유지나입니다.
> Docker·Kubernetes·AWS로 인프라를 구축하고, 그 위에 **방화벽·IDS·WAF**를 적용한 뒤
> 보안 가이드라인에 따라 **내가 만든 인프라를 내가 진단하고 조치**해 봤습니다.
> 네트워크·보안에서 시작해 클라우드/서버 엔지니어로 성장하는 것이 목표입니다.

<br />

# 🛠 Skills

| 분야 | 기술 |
|---|---|
| **Cloud** | AWS (VPC, EC2, S3, CloudFront, Route 53, ACM, RAM, CloudWatch, WAF) |
| **Container** | Docker, Docker Compose, Docker Registry, Kubernetes, NFS |
| **Security** | FortiGate (NGFW), FortiWeb (WAF), Snort (IDS), Nessus, Kali Linux |
| **Server** | Linux (Nginx, Apache, MariaDB, firewalld, Sendmail), Windows Server (IIS, DHCP, DNS, POP3) |
| **Network** | Cisco IOS (정적 NAT · HSRP 연동), EVE-NG |
| **OS / Etc** | CentOS Stream 9, Windows Server 2008 R2 / 2003, VMware, Git, Unity (C#) · Photon PUN 2 |

<br />

# 📜 Certificates

- 정보처리기사 <!-- TODO: 실기 결과 나오면 수정 -->
- 네트워크관리사 2급
- SQLD · ADsP
- 리눅스마스터 1급 (※ 1차만 합격, 추후 실기 응시 예정) <!-- TODO: 실기 결과 나오면 수정 -->
- JLPT N1
- TOEIC 755

<br />

# 📝 Projects

## 1. ☁️ AWS 하이브리드 클라우드 구축 & 보안 진단

> 조달청 인프라를 AWS 본사·지사 환경으로 전환하고 보안 진단까지 수행 _(KDT 클라우드 보안 과정 · 5인 팀 프로젝트)_
>
> - 기간 : KDT 과정 중 수행 (구축 20일 · 보안 진단 18일)
> - 핵심 역할 : **본사–지사 하이브리드 클라우드 연계 전체** (CloudFront · VPC Origin · AWS RAM · Route 53 · VPC 피어링), S3 정적 리소스 연결, CloudWatch, 보안그룹 · NACL, WAF 검증
> - Skill : AWS (VPC, EC2, S3, CloudFront, Route 53, ACM, RAM, CloudWatch, WAF)
> - 💡 하이라이트 : 본사·지사가 **하나의 도메인**을 쓰도록 VPC Origin + RAM으로 지사 리소스를 본사 CloudFront에 통합
>
> [📖 프로젝트 상세 설명](projects/aws-hybrid-cloud.md) · [📄 구축 보고서](https://drive.google.com/file/d/1dvDa6eo6lItXeg9p9NTkOhk9NvLGuIpM/view?usp=sharing) · [📄 보안 진단 보고서](https://drive.google.com/file/d/128O6Knuw5u_dQCc4zuhHrzSc4DCPVNzv/view?usp=sharing)

<br />

## 2. 🐳 컨테이너 기반 프라이빗 클라우드 구축 & 보안 진단

> 온프레미스 서버 5종을 Docker 컨테이너로 전환하고 방화벽 · IDS · WAF 구축 후 보안 진단 _(KDT 클라우드 보안 과정 · 5인 팀 프로젝트)_
>
> - 기간 : 2026.11 ~ 2026.12 (구축 11월 · 보안 진단 12월)
> - 핵심 역할 : **Docker 이미지 빌드 · Compose · Registry 전담**, NFS 서버, Email 서버, **FortiGate · FortiWeb 구축 및 정책 검증**, Snort 탐지 검증, Docker 보안 진단
> - Skill : Docker, Docker Compose, Registry, NFS, Sendmail, FortiGate, FortiWeb, Snort, Nessus
> - 💡 하이라이트 : FortiGate DoS 정책을 공격 테스트로 검증하면서 **세션 제한과 DoS 임계값의 판정 기준 차이**를 직접 밝혀냄
>
> [📖 프로젝트 상세 설명](projects/container-infra.md) · [📄 구축 보고서](https://drive.google.com/file/d/1PWp8fvXYdHleVWVeEkPXutu1muTnFBOw/view?usp=sharing) · [📄 보안 진단 보고서](https://drive.google.com/file/d/1DI0Hd5BFLVPnhDRU4NFYNVpOXnywubMP/view?usp=sharing)

<br />

## 3. 🐧 온프레미스 리눅스 서버 이전

> Windows Server 라이선스 종료에 대응해 내부망 핵심 서비스를 CentOS Stream 9 기반으로 전환 _(KDT 클라우드 보안 과정 · 5인 팀 프로젝트)_
>
> - 기간 : 2026.09 (5일)
> - 핵심 역할 : **Intranet 서버 구축 전담** (Nginx · Name-based Virtual Host · MariaDB 연동 · firewalld 접근 통제)
> - Skill : CentOS Stream 9, Nginx, MariaDB, firewalld, VMware, EVE-NG
> - 💡 하이라이트 : firewalld 전용 zone으로 **내부망(10.1.0.0/16)만** Intranet에 접근하도록 통제하고, 외부망 PC에서 차단되는 것까지 검증
>
> [📖 프로젝트 상세 설명](projects/linux-server.md) · [📄 구축 보고서](https://drive.google.com/file/d/1Vil25MG8KZdgN9TdwIN6aHjLnle5pMpR/view?usp=sharing)

<br />

## 4. 🪟 온프레미스 내부망 구축 (Windows Server)

> VLAN 망 분리 · HSRP 게이트웨이 이중화 내부망 위에 Windows Server 기반 핵심 서비스 구축 _(KDT 클라우드 보안 과정 · 5인 팀 프로젝트)_
>
> - 기간 : 2026.08 (5일)
> - 핵심 역할 : **네트워크 서비스 전담** — DHCP · DNS · Web · FTP · Intranet · Email 서버 구축 및 네트워크 연동
> - Skill : Windows Server 2008 R2 / 2003, IIS, DHCP, DNS, POP3 / SMTP, Cisco IOS (NAT · HSRP), EVE-NG
> - 💡 하이라이트 : 게이트웨이가 2대(HSRP)인 환경에서 **정적 NAT를 HSRP와 연동**해 외부에서 웹 서버에 접속하지 못하던 문제 해결
>
> [📖 프로젝트 상세 설명](projects/windows-server.md) · [📄 구축 보고서](https://drive.google.com/file/d/1rM9BhMGKCEsOZT_IK7qWK92JdFI4Zek0/view?usp=sharing)

<br />

## 5. ♟️ PHALANX : 실시간 온라인 변형 체스

> 말과 말을 '결속'시켜 새 병과를 만드는 **기물 합성 변형 체스** · Unity + Photon PUN 2 기반 1:1 실시간 대전 _(게임 개발 동아리 CIEN · 5인 팀 프로젝트)_
>
> - 기간 : 2025.07 ~ 2025.08
> - 핵심 역할 : **Photon 멀티플레이 환경 구축**, 로비 · 진영 선택, **턴 · 체스 시계 네트워크 동기화**, 저장소 관리 (PR 머지 · 충돌 해결)
> - Language : C#
> - Skill : Unity, Photon PUN 2 (RPC, Master Client)
> - 💡 하이라이트 : 상태 변경을 **Master Client 한 곳에서만 처리**하는 구조 위에서 턴 · 시계를 동기화하고, 서버 시간 기준 개선 방향까지 정리
>
> [📖 프로젝트 상세 설명](projects/phalanx.md) · [💻 GitHub 저장소](https://github.com/12grain/2025_tuto_PHALANX) · [🎮 빌드 다운로드](https://github.com/12grain/2025_tuto_PHALANX/releases)

<br />

# 🔧 Troubleshooting 모아보기

| 프로젝트 | 문제 | 해결 |
|---|---|---|
| AWS | 본사·지사가 각자 CloudFront로 배포하면 **도메인이 갈라짐** | 지사 ALB를 VPC Origin으로 만들고 AWS RAM으로 본사에 공유 → 본사 CloudFront 한 곳에서 통합 배포 |
| Container | Snort가 **URL 인코딩된 공격만 탐지**하고 평문 공격은 놓침 | 탐지 누락을 발견해 룰 팀에 보고 → 인코딩/평문 룰을 각각 추가 |
| Container | FortiGate DoS 테스트에서 SYN이 **10여 개만** 도달 | 세션 제한을 끄고 재검증 → 세션 수 제한과 DoS 임계값이 별개로 동작함을 확인 |
| Container | 같은 대역 VM 간 **메일 송수신 실패** | Sendmail `/etc/mail/access`에 VM 대역 릴레이 허용 추가 |
| Container | 팀원 PC에서 내 VM을 **Nessus로 진단할 수 없음** | 내 VM에 Nessus 설치 + FortiGate 포트포워딩으로 웹 콘솔 접근 제공 |
| Windows | 외부 PC에서 **Web 서버 접속 불가** | 정적 NAT(80 · 443 → 192.168.2.200)를 HSRP 그룹과 연동해 Active 게이트웨이에서만 변환되도록 구성 |

<br />

# 📞 Contact

- 이메일 : jina036050@gmail.com
- 깃허브 : [github.com/12grain](https://github.com/12grain)
