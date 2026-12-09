# 🪟 온프레미스 내부망 구축 (Windows Server)

> 단일망 구조의 한계를 개선하기 위해 VLAN 망 분리와 HSRP 게이트웨이 이중화를 적용한 내부망을 구축하고,
> 그 위에 Windows Server 기반 핵심 서비스를 올린 팀 프로젝트

[⬅ 포트폴리오로 돌아가기](../README.md)

| 항목 | 내용 |
|---|---|
| 기간 | 2026.08 (5일) |
| 인원 | 5명 (KDT 클라우드 보안 과정 팀 프로젝트) |
| 내 역할 | **네트워크 애플리케이션 · 서비스 전담**<br>DHCP · DNS · Web · FTP · Intranet · Email 서버 구축 및 네트워크 연동 |
| 사용 기술 | Windows Server 2008 R2 / 2003, IIS, DHCP, DNS, POP3 / SMTP, Outlook<br>Cisco IOS (NAT · HSRP), EVE-NG, VMware Workstation 16 |
| 자료 | [📄 구축 보고서](https://drive.google.com/file/d/1rM9BhMGKCEsOZT_IK7qWK92JdFI4Zek0/view?usp=sharing) |

<br />

## 🗺 아키텍처

![윈도우 내부망 아키텍처](../docs/images/windows-server.png)

- **네트워크 (팀원 담당)** : Gateway Router 2 · Core 2 · Distribution 2 · Access 6, VLAN 20–70 망 분리
  - GW1은 VLAN 20–40, GW2는 VLAN 50–70의 Active 게이트웨이 (HSRP)
  - Trunk · EtherChannel(LACP) · Rapid-PVST+ · PortFast로 링크 이중화와 빠른 수렴
- **서비스 (본인 담당)** : 각 VLAN에 서버를 배치하고 네트워크와 연동

| 서버 | VLAN · IP | OS |
|---|---|---|
| Web + DNS | VLAN 20 · 10.1.20.200 | Windows Server 2008 R2 |
| Email | VLAN 40 · 10.1.40.200 | Windows Server 2003 |
| DHCP + FTP | VLAN 60 · 10.1.60.200 | Windows Server 2008 R2 |
| Intranet | VLAN 70 · 10.1.70.200 | Windows Server 2008 R2 |

<br />

## 🙋‍♀️ 내가 한 일

### 1. DHCP
- VLAN 20–70 각각에 범위를 만들고, 할당 범위를 `.200–.253`으로 지정
  - 게이트웨이(`.254`)가 범위 밖이라 별도 제외 범위가 필요 없다고 판단
- DHCP 서버가 VLAN 60에만 있기 때문에, 각 GW 서브인터페이스에 **`ip helper-address 10.1.60.200`** 을 설정해 다른 VLAN의 요청도 전달되게 함 (DHCP Relay)
- user1 · user2 PC에서 `ipconfig /all`로 자동 할당 확인

### 2. DNS
- 정방향(도메인 → IP) · 역방향(IP → 도메인) 주 영역 생성, 메일용 **MX 레코드** 추가
- A 레코드를 만들 때 **PTR 레코드가 자동 생성**되도록 설정
- `nslookup` 정방향 · 역방향 조회와 도메인으로 웹 접속 확인

### 3. Web (IIS)
- IIS 웹 사이트 구성, 내부 PC에서 `http://10.1.20.200` 접속 확인
- 외부 접속을 위해 GW에 **정적 NAT + HSRP 연동** 설정 _(아래 트러블슈팅 참고)_

### 4. Intranet (IIS)
- 사내 전용 서비스로 설계 → **외부 접근을 막기 위해 일부러 정적 NAT를 구성하지 않음**
- 내부 PC에서 `http://10.1.70.200` 접속 확인

### 5. FTP (IIS)
- FTP 사이트 생성, 로컬 사용자 user1 · user2 추가 후 사용자별 폴더 권한 설정
- `ftp 10.1.60.200`으로 사용자별 로그인 확인

### 6. Email (Windows Server 2003)
- POP3 서비스로 메일 도메인과 사서함 생성
- Outlook에 계정을 연결하고 user1 ↔ user2 송수신 확인

<br />

## 🔧 트러블슈팅

### 외부 PC에서 Web 서버에 접속할 수 없는 문제

- **문제** : 서비스 구축 후 외부 PC에서 Web 서버로 접속이 되지 않았다.
- **원인** : GW에는 내부 → 외부로 나가는 PNAT(overload)만 있고, **외부 → 내부 웹 서버로 들어오는 변환 규칙이 없었다.** 또 게이트웨이가 2대(HSRP)라서 정적 NAT를 단순히 양쪽에 걸면 두 GW가 같은 외부 주소를 동시에 처리하게 된다.
  <!-- 확인 필요: 실제 원인이 이게 맞는지 -->
- **해결** : 웹 서버의 80 · 443 포트를 외부 주소 `192.168.2.200`으로 매핑하는 정적 NAT를 만들고, `redundancy` 옵션으로 **HSRP 그룹과 연동**해 Active 게이트웨이에서만 변환되도록 구성

```
ip nat inside source static tcp 10.1.20.200 80  192.168.2.200 80  redundancy HSRP-NAT no-payload
ip nat inside source static tcp 10.1.20.200 443 192.168.2.200 443 redundancy HSRP-NAT no-payload
!
interface e0/1.20
 standby 20 name HSRP-NAT
```

- **결과** : 외부 PC에서 `http://192.168.2.200`으로 웹 서버 접속 성공

<br />

## 💭 회고

- 서버만 띄우면 서비스가 되는 게 아니라, DHCP Relay · NAT · DNS처럼 **네트워크와 맞물려야 비로소 동작**한다는 걸 직접 겪었습니다.
- 이중화된 게이트웨이 환경에서는 NAT 같은 기능도 **"어느 장비가 처리하는가"** 를 함께 설계해야 한다는 것을 배웠습니다.
- 이 경험을 바탕으로 이후 [리눅스 서버 이전 프로젝트](linux-server.md)에서는 서비스를 오픈소스로 옮기고, 서버 단 방화벽까지 추가했습니다.

<br />

[⬅ 포트폴리오로 돌아가기](../README.md)
