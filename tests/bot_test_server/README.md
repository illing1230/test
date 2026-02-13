# Bot 테스트 서버

프록시 패턴 Bot 기능 테스트용 API 서버입니다.

## 실행 방법

```bash
python tests/bot_test_server.py
```

서버가 `http://localhost:8001`에서 실행됩니다.

## API 엔드포인트

### 1. 질문 분석 (Bot 기본)
```http
POST /analyze
Content-Type: application/json

{
  "question": "불량 분석해줘"
}
```

응답:
```json
{
  "answer": "불량 분석 결과: 요청하신 불량 데이터 분석이 완료되었습니다. 상세 내용은 별도 보고서를 참고해주세요.",
  "timestamp": "2024-01-01T00:00:00.000000"
}
```

### 2. 텍스트 요약
```http
POST /summarize
Content-Type: application/json

{
  "question": "회의 내용을 요약해줘"
}
```

### 3. 텍스트 번역
```http
POST /translate
Content-Type: application/json

{
  "question": "이 텍스트를 영어로 번역해줘"
}
```

### 4. 헬스 체크
```http
GET /health
```

## Bot 테스트 방법

### 1. 테스트 서버 시작
```bash
python tests/bot_test_server.py
```

### 2. AI Memory Agent 백엔드 실행
```bash
python -m src.main
```

### 3. Agent Marketplace에서 Bot 생성
1. **Agent** → **Marketplace**
2. Agent Type 선택 → **"Instance 생성"**
3. Bot 설정:
   - **Instance 이름**: `테스트bot`
   - **Bot으로 생성**: 체크
   - **외부 API URL**: `http://localhost:8001/analyze`
   - **API Key**: (비워둠 - 테스트 서버는 인증 불필요)
   - **응답 추출 필드**: `answer`
4. **생성** 클릭

### 4. 대화방에서 Bot 테스트
1. 대화방 접속
2. 다음 메시지 입력:
   ```
   @테스트bot 불량 분석해줘
   @테스트bot 품질 분석해줘
   @테스트bot 생산 분석해줘
   ```
3. Bot 응답 확인

## 응답 패턴

테스트 서버는 질문의 키워드에 따라 다른 응답을 반환합니다:

| 질문 키워드 | 응답 유형 |
|-------------|-----------|
| 불량, 품질, 생산, 매출 | 분석 결과 |
| 회의, 보고, 요약 | 요약 결과 |
| 번역 | 번역 결과 |
| 기타 | 일반 응답 |

## 예제 테스트 케이

```bash
# 1. 불량 분석 Bot
curl -X POST http://localhost:8001/analyze \
  -H "Content-Type: application/json" \
  -d '{"question": "불량 분석해줘"}'

# 2. 요약 Bot (summarize 엔드포인트 사용)
curl -X POST http://localhost:8001/summarize \
  -H "Content-Type: application/json" \
  -d '{"question": "회의 내용을 요약해줘"}'

# 3. 번역 Bot (translate 엔드포인트 사용)
curl -X POST http://localhost:8001/translate \
  -H "Content-Type: application/json" \
  -d '{"question": "이 텍스트를 번역해줘"}'
```

## API 문서

브라우저에서 `http://localhost:8001/docs` 접속 → Swagger UI에서 API 테스트 가능

## 주의사항

- 테스트 서버는 개발/테스트 용도로만 사용하세요
- 실제 운영 환경에서는 사용하지 마세요
- 포트 8001이 다른 서비스에서 사용 중이지 않은지 확인하세요
