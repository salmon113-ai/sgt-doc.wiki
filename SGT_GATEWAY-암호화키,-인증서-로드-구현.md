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