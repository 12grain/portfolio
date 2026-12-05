# 🐳 컨테이너 기반 프라이빗 클라우드 구축 & 보안 진단

> 온프레미스 물리 서버(Web·DNS·Intranet·FTP·Email)를 Docker 컨테이너로 전환하고,
> FortiGate·FortiWeb·Snort를 구축해 공격을 검증하고 Docker 보안 진단까지 수행한 팀 프로젝트

[⬅ 포트폴리오로 돌아가기](../README.md)

| 항목 | 내용 |
|---|---|
| 기간 | <!-- TODO --> |
| 인원 | 5명 (KDT 클라우드 보안 과정 팀 프로젝트) |
| 내 역할 | **Docker 이미지 빌드·Compose·Registry 전담**, NFS 서버, Email 서버<br>**FortiGate·FortiWeb 구축 및 정책 검증**, Snort 탐지 검증, Nessus 진단 환경 구성, Docker 보안 진단 (체크리스트 1–12번) |
| 사용 기술 | Docker, Docker Compose, Docker Registry, Kubernetes, NFS, Sendmail, CentOS Stream 9, VMware<br>FortiGate 7.4, FortiWeb 7.4, Snort, Nessus, Kali Linux, hping3 |
| 자료 | [📄 구축 보고서](TODO-구글드라이브-링크) · [📄 보안 진단 보고서](TODO-구글드라이브-링크) |

<br />

## 🗺 아키텍처

<!-- TODO: 이미지 2장 추천 → docs/images/ 에 넣고 주석 해제
  (1) 구축 : Dockerfile → Registry → 컨테이너 / NFS
  (2) 보안 : 외부망 — FortiGate — FortiWeb — 내부 서버, Snort 미러링 -->
<!-- ![구축 아키텍처](../docs/images/container-build.png) -->
<!-- ![보안 아키텍처](../docs/images/container-security.png) -->

<br />

## 🙋‍♀️ 내가 한 일

### Phase 1. 구축

**1) Docker 이미지 빌드 · Compose · Registry (전담)**
- 서버 5종(WebDNS, Intranet, FTP, Email, Router)을 각각 **Dockerfile + entrypoint.sh**로 이미지화
- 서비스별 Docker 네트워크를 분리하고 컨테이너마다 고정 IP 지정
- 개별 `docker run`으로 띄우던 컨테이너를 **`docker-compose.yml` 하나로 통합** → `docker compose up -d --build` 한 번에 빌드·구동
- **Local Registry(:5000)** 에 5개 이미지를 태그·push해서 다른 노드도 같은 이미지로 배포 가능하게 구성

**2) NFS 서버**
- NFS 서버를 구축하고 웹 서비스 인덱스 파일과 리소스를 올림
- 클라이언트에서 **`/etc/fstab`으로 자동 마운트** 설정 → 재부팅 후에도 공유 디렉터리 유지
- 내 PC에 있던 리소스 파일이 많아 VM으로 옮기기 번거로웠는데, Git 저장소에 올리고 VM에서 `git pull`로 받아 깔끔하게 배포

**3) Email 서버 (Sendmail)**
- 메일 서버 구축 및 VM 간 송수신 테스트 _(아래 트러블슈팅 참고)_

### Phase 2. 보안

**1) FortiGate (NGFW) 구축 및 검증**
- WAN / LAN 인터페이스, 라우팅, 내부→외부 SNAT, 외부→내부 웹서버 포트포워딩(DNAT)
- 방화벽 정책과 **DoS 방어 정책** 설정 후 `hping3`로 SYN / UDP / ICMP Flood를 보내 검증 _(아래 트러블슈팅 참고)_

**2) FortiWeb (WAF) 구축**
- 네트워크 설정, 웹 방화벽 정책과 추가 보안 정책 적용

**3) Snort 탐지 검증 (보조)**
- OS Command Injection 등 공격을 보내며 룰이 제대로 탐지하는지 확인 _(아래 트러블슈팅 참고)_

**4) Nessus 진단 환경 구성**
- 진단 담당 팀원 PC에서 내 Docker VM에 직접 접근할 수 없어 진단이 막힘
- 내 VM에 Nessus를 설치하고 **FortiGate 포트포워딩**으로 Nessus 웹 콘솔을 열어 줘서, 팀원이 원격으로 내 VM의 취약점을 점검할 수 있게 함

**5) Docker 보안 진단 (체크리스트 1–12번 담당)**
- Host 설정(보안 패치, docker 그룹, audit), 도커 데몬 설정(Bridge 트래픽 제한, 클라이언트 인증, 추가 권한 획득 제한) 점검

<!-- TODO: 담당 12개 항목 결과 (양호 n / 취약 n → 조치 n) 표로 추가하면 좋음 -->

<br />

## 🔧 트러블슈팅

### 1. FortiGate DoS 정책은 무엇을 기준으로 막는가

- **문제** : `hping3`로 SYN Flood를 보냈는데 대상 서버에 SYN 패킷이 **10여 개만** 도착했다. DoS 임계값이 동작한 건지, 다른 설정이 먼저 막은 건지 알 수 없었다.
- **원인 분리** : 출발지·목적지 IP별 동시 세션 제한(`ip_src_session`, `ip_dst_session`)을 끄고 같은 공격을 다시 보냈다.
- **결과** :
  - 약 200여 개가 들어온 뒤 차단됨 → 처음의 차단은 **세션 수 제한** 때문이었고, `tcp_syn_flood` 임계값에 따른 방어는 **별개로** 동작한다는 걸 확인. UDP Flood도 같은 결과
  - ICMP Flood는 세션 제한을 켜든 끄든 차이가 없었음 → Fortinet 공식 문서를 확인해 보니 세션 제한은 **동시 세션 수**, `icmp_flood`는 **초당 패킷 수(pps)** 기준. ICMP는 전용 임계값으로 막아야 한다는 결론
- **배운 점** : 정책을 켜 두는 것과 실제로 그 정책이 막고 있는지는 다른 문제다. 변수를 하나씩 끄면서 원인을 분리하는 습관이 생겼다.

### 2. Snort가 URL 인코딩된 공격만 탐지하는 문제

- **문제** : OS Command Injection 테스트에서 **URL 인코딩된 페이로드는 탐지**되는데, **인코딩하지 않은 페이로드는 탐지되지 않았다.**
- **원인** : 룰이 인코딩된 문자열 한 가지 형태만 매칭하도록 작성되어 있었다.
- **해결** : 탐지 누락을 룰 작성 팀에 보고 → 인코딩된 버전과 평문 버전 룰을 각각 추가해 두 경우 모두 탐지되도록 수정
- **배운 점** : 공격자는 같은 공격을 여러 형태로 보낼 수 있으니, 탐지 룰은 **우회 가능한 표현까지** 고려해서 검증해야 한다.
  <!-- 더 알아볼 점 (면접 대비): Snort의 http_inspect 전처리기가 URI를 디코딩한 정규화 버퍼(http_uri)에 매칭하면 룰 하나로 두 경우를 모두 잡을 수 있음 -->

### 3. 같은 대역 VM 간 메일이 오가지 않는 문제

- **문제** : Email 서버를 구축한 뒤 같은 대역의 다른 VM과 메일이 송수신되지 않았다.
- **원인** : Sendmail은 기본적으로 허용된 호스트만 메일을 릴레이하는데, 다른 VM 주소가 허용 목록에 없었다.
- **해결** : `/etc/mail/access`에 VM 주소(대역)를 `RELAY`로 추가해 해결

### 4. 다른 PC에서 내 VM을 Nessus로 진단할 수 없는 문제

- **문제** : 진단 담당 팀원 PC의 Nessus에서 내 PC 안의 Docker VM으로 접근할 수 없어 진단을 진행할 수 없었다.
- **해결** : 진단 대상 VM에 Nessus를 직접 설치하고, FortiGate에서 Nessus 웹 콘솔 포트를 **포트포워딩**해서 팀원이 외부에서 접속할 수 있게 함
- **결과** : 팀원이 내 Nessus 서버로 접속해 VM 취약점 진단을 끝까지 수행

<br />

## 💭 회고 & 개선 방향

- **내가 만든 컨테이너를 내가 진단하기** : 진단 대상은 Phase 1에서 내가 Compose로 올린 바로 그 컨테이너였다. 구축할 때는 서비스가 뜨는 데 집중해서 `--privileged` 실행처럼 권한을 넓게 줬는데, 진단 항목 "추가 권한 획득 제한" 등에 걸리는 설정이었다. 진단 결과를 내가 만든 컨테이너에 다시 반영하면서, **보안 기준을 구축 단계부터 알고 있어야 한다**는 걸 배웠다.
- 장비를 구축하는 것보다 **실제 트래픽을 흘려 보고 정책이 어떤 기준으로 동작하는지 검증하는 과정**이 더 중요하다는 걸 배웠다.

<br />

[⬅ 포트폴리오로 돌아가기](../README.md)
