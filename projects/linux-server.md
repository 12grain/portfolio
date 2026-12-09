# 🐧 온프레미스 리눅스 서버 이전

> Windows Server 라이선스 종료에 대응해 내부망 핵심 서비스(Web·DNS·FTP·Email·Intranet)를
> CentOS Stream 9 오픈소스 환경으로 전환하고, 서비스별 서브넷으로 분리해 재구축한 팀 프로젝트

[⬅ 포트폴리오로 돌아가기](../README.md)

| 항목 | 내용 |
|---|---|
| 기간 | 2026.09 (5일) |
| 인원 | 5명 (KDT 클라우드 보안 과정 팀 프로젝트) |
| 내 역할 | **Intranet 서버 구축 전담**<br>Nginx 웹 서비스 · Name-based Virtual Host · MariaDB 연동 · firewalld 접근 통제 |
| 사용 기술 | CentOS Stream 9, Nginx, MariaDB, firewalld, VMware Workstation 16, EVE-NG |
| 자료 | [📄 구축 보고서](https://drive.google.com/file/d/1Vil25MG8KZdgN9TdwIN6aHjLnle5pMpR/view?usp=sharing) |

<br />

## 🗺 아키텍처

![리눅스 서버 아키텍처](../docs/images/linux-server.png)

| 서버 | VLAN · IP | 구성 | 담당 |
|---|---|---|---|
| Web + DNS | VLAN 20 · 10.1.20.200 | Apache VirtualHost, BIND, MariaDB, firewalld | 팀원 |
| Email | VLAN 40 · 10.1.40.200 | sendmail, dovecot, iptables | 팀원 |
| FTP | VLAN 60 · 10.1.60.200 | vsftpd (user_list, chroot) | 팀원 |
| **Intranet** | **VLAN 70 · 10.1.70.200** | **Nginx, MariaDB, firewalld** | **본인** |

- 도메인 : `konep7777.com` (내부 DNS에서 정·역방향 관리)

<br />

## 🙋‍♀️ 내가 한 일

### 1. Nginx 웹 서비스 구축
- Nginx 설치 후 `systemctl enable --now nginx`로 **재부팅 시 자동 시작**까지 설정
- `nginx.conf` 하나에서 포트, 기본 페이지, URL별 디렉터리를 관리하도록 구성

| URL | 용도 |
|---|---|
| `http://intranet.konep7777.com` | 인트라넷 메인 |
| `/en` | 영문 페이지 |
| `/admin` | 관리자 페이지 |
| 4xx · 5xx | 클라이언트 · 서버 에러 페이지 |

### 2. Name-based Virtual Host
- **IP 하나와 웹 서버 하나로 여러 도메인을 운영**하도록 구성 → 서비스별 페이지와 설정을 분리해 관리와 확장이 쉬워짐
- `intraedu.konep7777.com`, `intrahelp.konep7777.com` 두 도메인을 같은 서버에서 분리 운영

### 3. MariaDB 연동
- DB `intralogin`, 테이블 `EMPLOGIN` 생성
- 회원가입 페이지에서 입력한 로그인 정보가 DB에 저장되고, 조회되는지 확인해 **웹–DB 연동 검증**

### 4. firewalld 접근 통제
인트라넷은 사내 전용 서비스라서, **내부망에서만 접근**할 수 있도록 전용 zone을 만들었습니다.

```bash
firewall-cmd --permanent --new-zone=intranet
firewall-cmd --permanent --zone=intranet --add-source=10.1.0.0/16
firewall-cmd --permanent --zone=intranet --add-service={http,https,mysql}
firewall-cmd --reload
```

- 출발지가 내부망(10.1.0.0/16)이면 `intranet` zone 규칙으로 http · https · mysql 허용
- **검증** : 외부망(192.168.2.0/24) PC에서 `ping`과 `http://10.1.70.200` 접속을 시도 → **둘 다 실패**하는 것을 확인

<br />

## 💭 회고 & 개선 방향

- **네트워크 차단 + 서버 차단** : 앞선 [윈도우 프로젝트](windows-server.md)에서는 인트라넷에 정적 NAT를 걸지 않는 방식(네트워크 단)으로 외부 접근을 막았습니다. 이번에는 서버 자체 방화벽(호스트 단)으로 한 번 더 막아서, 한쪽 설정이 실수로 열려도 다른 쪽이 막아 주는 **이중 방어 구조**를 만들었습니다.
- **DB 포트 노출 범위** : 웹과 DB가 같은 서버라면 mysql(3306)은 내부망 전체에 열 필요가 없습니다. 다시 구성한다면 DB는 `localhost`에서만 받도록 바꿔서 노출 범위를 더 줄이겠습니다.
- 가상 호스트로 IP 하나에 여러 서비스를 올려 보면서, 클라우드의 로드밸런서나 Ingress가 **Host 헤더로 서비스를 나누는 원리**와 같다는 것을 이해했습니다.

<br />

[⬅ 포트폴리오로 돌아가기](../README.md)
