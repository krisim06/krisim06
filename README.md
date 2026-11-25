<h1 align="center">송준용 · Junyong Song</h1>
<p align="center"><strong>Software Engineer at OrbiLabs</strong></p>

LG.com의 제품 페이지를 만들며 개발을 시작했습니다. 지금은 제조 스타트업 오르비랩스에서 주문이 들어와 제품이 출하되기까지의 과정을 소프트웨어로 옮깁니다. 개인 프로젝트에서는 영상 한 편이 업로드되어 재생되기까지 어떤 서비스를 거치는지 직접 구현해 봤습니다.

## Currently Building

- **제조 ERP** · 출하를 확정할 때 재고 차감과 출하 기록이 함께 반영되도록 하나의 데이터베이스 트랜잭션으로 묶었습니다.
- **설비 데이터 수집** · 사출기의 생산 데이터를 Modbus TCP로 읽어 TimescaleDB에 기록하고, 수집이 끊기거나 지연되는 상황을 감지하도록 구현했습니다.

## Selected Projects

### [Noissy Box](https://github.com/krisim06/Noissy-Box)

회원이 음악 영상을 올리고, 공유하고, 재생할 수 있는 서비스입니다. 로그인한 사용자에게 Firebase Functions가 업로드용 서명 URL을 발급하면 브라우저가 영상 파일을 Google Cloud Storage로 직접 전송합니다. 영상 변환은 Docker로 분리한 FFmpeg 서비스가 맡고, Next.js 웹 앱에서 결과를 재생합니다.

### [Online Air Ticket Reservation System](https://github.com/krisim06/Online-Air-Ticket-Reservation-System)

승객은 편도·왕복 항공편을 검색하고 표를 구매할 수 있고, 항공사 직원은 항공편을 등록하고 운항 상태를 변경할 수 있습니다. 두 사용자 유형에 필요한 조회·관리 기능을 Python과 Flask로 구현했습니다.

## Tech Stack

| 분야 | 주로 사용하는 기술 |
| --- | --- |
| Languages | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) |
| Web & API | ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-171717?logo=nextdotjs&logoColor=white) ![SvelteKit](https://img.shields.io/badge/SvelteKit-B93810?logo=svelte&logoColor=white) |
| Database | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-416687?logo=postgresql&logoColor=white) ![TimescaleDB](https://img.shields.io/badge/TimescaleDB-244A59) |
| Cloud | ![AWS EC2 · SES](https://img.shields.io/badge/AWS-EC2%20%C2%B7%20SES-32465A) ![Google Cloud Storage](https://img.shields.io/badge/Google_Cloud_Storage-315CA5?logo=googlecloud&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-12669A?logo=docker&logoColor=white) |

## Career & Education

| 기간 | 소속 | 역할 · 전공 |
| --- | --- | --- |
| 2026.06 – 현재 | 오르비랩스 (OrbiLabs) | Software Engineer · 제조 ERP/MES 개발 |
| 2023.09 – 2026.06 | HS Ad 북미 법인 | Frontend Developer · LG.com 캠페인 페이지 개발 및 운영 |
| 2016.09 – 2023.05 | New York University | Computer Science |
