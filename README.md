# ERP System

## 📌 프로젝트 개요
ERP는 중소·중견 기업의 **구매, 생산, 영업, 기술, 인사 관리 업무**를 통합적으로 지원하기 위해 개발된 ERP 시스템입니다.  
업무 프로세스를 전산화하고, 데이터베이스 기반으로 효율적인 자원 관리와 업무 자동화를 목표로 설계되었습니다.  

본 프로젝트는 **Spring MVC + MyBatis + Oracle** 기반으로 구현되었으며,  
실제 기업 환경을 모사하여 **발주·생산·품질검사·배송·재고 관리**의 전 과정을 ERP 내부에서 처리할 수 있습니다.  

---

## ✨ 주요 기능
- **구매 관리 (PR/PO)**
  - 구매요청(PR), 발주(PO) 등록/승인/취소
  - 협력사 및 단가 관리
- **생산 관리**
  - 생산계획 수립, 생산 지시, 진행 현황 추적
  - 자재 소요량 연동 및 BOM 기반 계산
- **품질 관리**
  - 검사 항목(기능, 외관, 전원 등) 등록
  - 검사 결과 기록 및 불량률 관리
- **영업 관리**
  - 수주서 등록 및 진행 상태 추적
  - 출하 및 배송 관리
- **인사/조직 관리**
  - 조직도, 직원 정보, 휴가/근태 관리
- **대시보드**
  - 부서별 메인 화면 카드 형태 제공
  - 실시간 검색 및 데이터 조회 기능

---

## 🛠️ 기술 스택
- **Frontend**
  - JSP, HTML/CSS, JavaScript
  - Ajax, Fetch API
- **Backend**
  - Java (Spring MVC Framework)
  - MyBatis
- **Database**
  - Oracle 11g XE
  - SQL (테이블, 뷰, 시퀀스, 트리거)
- **Tools**
  - Eclipse, Tomcat 9
  - GitHub, ERD Cloud, Figma(UX/UI)

---

## 🗂️ 시스템 구조
src/main/java  
┣ controller (업무별 Controller)  
┣ dao (데이터 접근 계층)  
┣ vo (Value Object, DTO)  
┗ mapper (MyBatis XML Mapper)  

src/main/webapp  
┣ WEB-INF/views (JSP 화면)  
┣ resources/css (스타일시트)  
┣ resources/js (JavaScript)  
┗ resources/img (이미지/아이콘)  

---

👥 팀 정보
Team HUMIS

김시준 – DB 설계, 구매부서, 생산부서 모듈

채희정 – 로그인 로직, 인사부서, 기술부서 모듈

허현우 – 프론트엔드 디자인, 영업부서 모듈

---

🚀 개발 목적
기업 맞춤형 ERP 시스템 개발 경험 축적

실무형 DB 및 비즈니스 로직 설계 능력 향상

Spring MVC + Oracle 기반 전사적 자원 관리 시스템 제작 경험 확보
