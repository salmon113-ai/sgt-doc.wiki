# 개요
## UseCase

- 클라이언트로부터 암호화된 메시지 수신
    - JWT 검증을 통해 유효한 요청인지 확인
    - 메시지 복호화
    - 메시지 서명 검증
    - OWASP 서버를 통해 메시지 검증
    - 메시지 내용 로깅
    - 메시지 Rag 서버로 전달
        - 사용자가 접근 가능한 자원 ID 포함
- Rag 서버로부터 메시지 수신
    - OWASP 서버를 통해 메시지 검증
    - 메시지 내용 로깅
    - 메시지 서명
    - 메시지 암호화
    - 클라이언트로 전달
- 내부 연계 시스템과의 연결 확인하여 Admin으로 전달
- 암/복호화 키, 인증서 Admin으로 부터 가져오기

## Spec

- 개발 언어: Java 21
- 프레임워크: Spring cloud gateway (React version)
- Spring boot 3.4.0
- Spring cloud 2024.0.0-RC1

## 기능

- 모든 요청 JWT 검증
- Client request message
    - 요청 메시지 복호화
    - 요청 메시지 서명 검증
    - 요청 로깅
    - 메시지 검증 -> OWSAP 통신
    - 사용자의 접근 가능한 자원 ID 포함하여 Rag로 전달
    - Client response message
- 응답 메시지 암호화
    - 응답 메시지 전자서명
    - 메시지 검증 -> OWASP
    - 응답 로깅
- 내부 연계 시스템과의 연결 확인
    - 대상 시스템
        - Admin server
        - OWASP server
        - Rag server
    - 연결 확인 결과를 Admin server로 전달
- 암/복호화 키, 인증서 관리
    - Admin server

# 암호화키, 인증서 로드 구현

## 설명

- 클라이언트에서 통신 구간 암호화를 위한 키교환
- URI: /security-credentials
- 인증: JWT
- 요청 포맷
    
    ```json
    {
    	"clientPublicKey":""
    }
    ```
    
- 응답 포맷
    
    ```json
    {
      "timestamp": "2024-02-13T10:30:00",
      "requestId": "550e8400-e29b-41d4-a716-446655440000",
      "status": 200,
      "success": true,
      "message": "Success",
      "data": {
        "sessionKey": "base64EncodedAESKey...",
        "serverPublicKey": "base64EncodedRSAPublicKey..."
      },
      "error": null
    }
    ```
    
- `/security-credentials` path로 요청 시 메시지 암호화 키, 공개키 리턴
    - 개인키는 admin server를 통해 DB에 저장
        - key: jwt
        - expire: jwt 유효기간
        - client_public_key: 클라이언트 공개키
        - server_public_key: 서버 공개키
        - server_private_key: 서버 개인키
    - 주기적으로 db 에서 유효기간이 지난 키 삭제 필요

# 암/복호화, 전자 서명/검증 구현
## 설명

- 클라이언트로 부터 받은 메시지 처리
    - 서명 검증, 복호화
    - JWT키로 저장된 `암호화 키`, `서버 개인키` 조회
    - `암호화 키`로 암호화한 문자열, 암호화된 문자열 `서버 개인키`로 서명 검증
    - 수신 포맷
    
- 복호화된 메시지만 다른 서버로 전달
- 서버로 부터 받은 응답 처리
    - 메시지 `암호회 키`로 암호화
    - 암호화 문자열 `서버 개인키`로 전자 서명
    - 응답 포맷

# 토큰량 제한 필터

## 기능

- 일인 당 할당된 토큰 수 (예: 1000 개)
- 1분 당 충전되는 토큰 수 (예: 100 개)
- 할당된 토큰 수가 소진되면 예외 발생

## 현재 구현 기능

- 요청 메시지의 토큰 수를 계산해서 적용

## 개선

- 서버로 부터 사용자의 토큰 현황 동기화
- 요청 횟수 당 제한 기능
- 토큰 당 제한 기능
    - 요청 메시지 토큰 수 계산
    - 응답 시 LLM에서 계산 해준 토큰 수 활용
        - LLM 별로 파싱 로직이 별로도 필요