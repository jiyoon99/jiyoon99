# jiyoon99 Portfolio

운영 업무를 자동화하고, 실제 사용 가능한 관리 도구와 서버/시스템 유틸리티를 만드는 개발 포트폴리오입니다.  
프로젝트는 운영 환경 기준으로 보기 쉽게 분류했습니다.

## 대표 프로젝트

| 구분 | 프로젝트 | 설명 |
| --- | --- | --- |
| Windows 운영 자동화 | [order-workflow-windows](https://github.com/jiyoon99/order-workflow-windows) | 주문 접수, 생산, 출고, 취소, 감사 로그를 관리하는 Windows 로컬 운영 시스템 |
| 재고 운영 콘솔 | [stitch-inventory-console](https://github.com/jiyoon99/stitch-inventory-console) | 재고 현황, 입출고 기록, 카테고리 필터, 운영 콘솔을 제공하는 재고 관리 포트폴리오 |
| 운영 워크플로우 | [operations-workflow-system](https://github.com/jiyoon99/operations-workflow-system) | 내부 운영 업무를 역할별로 관리하는 Python 기반 업무 시스템 |
| Linux 주문 처리 | [order-workflow-linux](https://github.com/jiyoon99/order-workflow-linux) | Linux 환경에서 주문, 생산, 배송 흐름을 처리하는 운영 자동화 프로젝트 |

## Windows / PowerShell

| 프로젝트 | 주요 내용 | 기술 |
| --- | --- | --- |
| [inspection-automation](https://github.com/jiyoon99/inspection-automation) | 노트북 점검, 하드웨어 진단, 검사 리포트 생성 | PowerShell, Windows Forms, WMI/CIM |
| [driver-check-helper](https://github.com/jiyoon99/driver-check-helper) | 장치 드라이버 확인과 검색 리포트 생성 | PowerShell, Windows Forms, Hardware ID |
| [usb-qc-automation](https://github.com/jiyoon99/usb-qc-automation) | USB 및 하드웨어 출고 QC 자동화 | Batch, PowerShell, Windows |
| [order-workflow-windows](https://github.com/jiyoon99/order-workflow-windows) | Windows 로컬 주문 운영 시스템 | Python, HTML, JavaScript, Batch |

## Linux / System

| 프로젝트 | 주요 내용 | 기술 |
| --- | --- | --- |
| [kernel-proc-lab](https://github.com/jiyoon99/kernel-proc-lab) | Linux 커널 모듈, procfs, ioctl, DKMS 실습 | C, Linux Kernel, DKMS |
| [linux-system-monitor](https://github.com/jiyoon99/linux-system-monitor) | Linux 서버 상태, Docker, Ollama 모니터링 | FastAPI, Docker, nginx |
| [linux-desktop-widget](https://github.com/jiyoon99/linux-desktop-widget) | Linux 데스크톱 상태 위젯 | Python, GTK, Docker CLI |
| [linux-web-log-sql-analyzer](https://github.com/jiyoon99/linux-web-log-sql-analyzer) | 웹 접근 로그와 SQL 실행 로그 분석 | Python, SQLite, FastAPI |
| [linux-chess-portfolio](https://github.com/jiyoon99/linux-chess-portfolio) | 실시간 체스 서비스와 Linux 운영 문서 | Go, React, PostgreSQL, Redis |

## Backend / Web

| 프로젝트 | 주요 내용 | 기술 |
| --- | --- | --- |
| [fieldops-ai](https://github.com/jiyoon99/fieldops-ai) | 현장 운영, 점검, 사고 처리, AI 진단 보조 플랫폼 | FastAPI, React, SQLAlchemy |
| [shop](https://github.com/jiyoon99/shop) | 카페/매장 탐색 서비스 | Java, Spring Boot, JPA, QueryDSL |
| [stitch-inventory-console](https://github.com/jiyoon99/stitch-inventory-console) | 웹 기반 재고 운영 콘솔 | HTML, JavaScript, Python |
| [operations-workflow-system](https://github.com/jiyoon99/operations-workflow-system) | 업무 운영 관리 시스템 | Python, Web UI |

## Automation / AI / Game

| 프로젝트 | 주요 내용 | 기술 |
| --- | --- | --- |
| [ai-development-team-playbook](https://github.com/jiyoon99/ai-development-team-playbook) | AI 협업 개발 역할 분담과 작업 운영 규칙 | Shell, Prompt Engineering |
| [unity-game-portfolio](https://github.com/jiyoon99/unity-game-portfolio) | Unity 게임 포트폴리오와 Windows 빌드 정리 | Unity, C# |

## 기술 영역

| 영역 | 사용 기술 |
| --- | --- |
| Windows 자동화 | PowerShell, Batch, Windows Forms, WMI/CIM |
| Linux 시스템 | Linux, Bash, systemd, Docker, nginx, kernel module |
| Backend | Python, FastAPI, Go, Java, Spring Boot |
| Frontend | HTML, CSS, JavaScript, React, Thymeleaf |
| Data | SQLite, PostgreSQL, MySQL, Redis, JSON/CSV |
| 운영 품질 | 테스트, 로그, 감사 기록, 배포 문서, 실제 실행 화면 캡처 |

## 정리 기준

- 저장소 이름에는 실행 환경이나 주제를 드러냅니다. 예: `linux-*`, `*-windows`, `*-automation`
- 각 저장소 README는 실제 실행 화면과 기능 흐름 중심으로 구성합니다.
- 임시 실행 파일, 로그, 실제 데이터, 로컬 캡처 산출물은 `.gitignore`로 제외합니다.
- GitHub 토픽은 `windows`, `linux`, `powershell`, `python`, `portfolio`, `automation`처럼 검색 가능한 단어로 통일합니다.

## Links

- GitHub: <https://github.com/jiyoon99>
