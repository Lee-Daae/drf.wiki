# Django REST Framework (DRF) - Class Views and Serialization

## Class-Based Views in DRF

### 특징
- DRF는 브라우저 요청과 클라이언트 요청을 자동으로 구분하여 처리합니다:
  - 브라우저 요청: API 모드 (Browsable API) 응답
  - 기타 클라이언트 요청: JSON 모드 응답 (curl, httpie, postman, vue.js, react.js 등)

## Serialization in DRF

### 직렬화(Serialization) 개념
- 정의: 데이터 구조와 상태를 유지하면서 다른 컴퓨팅 환경에서 사용 가능한 포맷으로 변환하는 과정
- 목적: 
  - 네트워크 통신 효율성 향상
  - 다양한 프로그래밍 언어 간 데이터 호환성 제공
  - JSON을 통한 표준화된 데이터 교환

### DRF Serializer 특징
1. 복잡성 관리
   - 클라이언트의 다양한 요구사항 처리
   - 복잡한 출력 포맷 지원
   - 다중 테이블 정보 처리

2. ModelSerializer 활용
   - 모델 필드 자동 매핑
   - Meta.depth 옵션을 통한 관계 데이터 처리
   - many=True 옵션으로 다중 객체 처리

### 직렬화 모듈 사용 시 고려사항
1. 책임 분리
   - 명확한 역할 구분
   - 모듈화된 코드 구조

2. 디버깅
   - 체계적인 에러 처리
   - 로깅 구현

## 참고 문서
- [Django REST Framework 공식 문서](https://www.django-rest-framework.org/)
