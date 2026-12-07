---
layout: default
---
# MetaHub란?

데이터 레이크를 위한 통합 메타데이터·카탈로그·정책 플랫폼입니다. 단일 Helm chart 로 메타데이터 플랫폼(DataHub),
Iceberg REST 카탈로그(Apache Polaris), 정책 엔진(OPAL/OPA), 카탈로그 API 게이트웨이, 관리 콘솔, AI 도구 연동(MCP)을
배포·운영합니다. 통합 chart 버전이 곧 제품 릴리즈입니다.

## Release Notes

최신 릴리즈부터 나열합니다. 각 노트는 What's New · Breaking Changes · Features · Improvements · Fixes · Known Issues ·
Deprecations · Upgrade Notes 순서입니다. 업그레이드 시 조치가 필요한 변경은 요약 바로 뒤에서 확인할 수 있습니다.

| 버전 | 발행일 | 요약 |
|---|---|---|
| [0.6.1](releases/v0.6.1.md) | 2026-12-07 | Catalog Gateway·MCP 서버 Service annotation·라벨 설정(클러스터 간 공유 서비스 표시) |
| [0.6.0](releases/v0.6.0.md) | 2026-12-07 | DataHub v1.8.0 업그레이드 · 권한 데이터를 AuthzManager 로 일원화(조직 기준 동기화 포함) · MCP 서버 v0.8.0(엔터티 변경 이력 도구) · 사용 중단 테이블 목록 후순위 · chart 의 Apache Polaris 1.8.0 정렬 |
| [0.5.10](releases/v0.5.10.md) | 2026-11-19 | MCP 서버 워커 수 설정 · chart 의 Apache Polaris 1.7.0 정렬·확장 선택 설정 · Polaris 뷰 자동 등록 · 권한 데이터 전담 컴포넌트(선택 설정) · 정책 클라이언트 롤링 배포 중 권한 확인 실패 수정 |
| [0.5.9](releases/v0.5.9.md) | 2026-11-09 | 정책 엔진 OPAL 0.9.9(브로드캐스트 자동 복구) · 외부 OPA 컨테이너 선택 설정 · MCP 요청 상세 이력 · 등록·업로드 오류 코드 세분화 |
| [0.5.8](releases/v0.5.8.md) | 2026-10-22 | 관리 콘솔 페이징·전역 검색·접근 제어 보완 · Polaris 운영 설정(graceful shutdown·오토스케일·LoadBalancer) values 지원 |
| [0.5.6](releases/v0.5.6.md) | 2026-10-15 | 빈 PostgreSQL 에서 chart 만으로 Polaris 설치 가능(dbInit, 기본 꺼짐) · Catalog Gateway 요청 이력 로그 누락 수정 |
| [0.5.0](releases/v0.5.0.md) | 2026-10-07 | 메타데이터 플랫폼 코어 DataHub v1.7.0.1 업그레이드 · MCP 전송 방식 선택(sse/http) · 폐쇄망 UI 수집 |

0.5.7 의 변경은 0.5.8 노트에 함께 실었습니다. 0.5.1 ~ 0.5.5 의 상품 노트는 준비 중이며, 그 사이 변경은 0.5.6 노트의 Upgrade Notes 에 요약되어 있습니다.
