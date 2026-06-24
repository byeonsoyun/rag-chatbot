# 충북대학교 공지사항 RAG 챗봇

충북대학교 공지사항을 자동 수집하고, 질문 복잡도에 따라 벡터 검색과 LLM을 선택적으로 활용하는 AI 챗봇 시스템입니다.

## 주요 기능

- **자동 크롤링**: Scrapy 기반으로 충북대 공지사항 웹사이트에서 데이터를 자동 수집
- **의미론적 검색**: ko-sroberta-multitask 임베딩 모델로 768차원 벡터 생성, pgvector로 유사도 검색
- **복잡도 기반 라우팅**: 단순 질문은 벡터 검색만으로 빠르게 응답, 복잡한 질문은 LLM(llama3) + RAG로 정확하게 응답
- **대화 맥락 유지**: 세션 기반으로 이전 대화 기억, 연속적인 질문 처리

## 시스템 아키텍처

```
사용자 질문
    ↓
복잡도 감지 (키워드 기반 분류)
    ↓
질문 임베딩 (ko-sroberta-multitask, 768차원)
    ↓
pgvector 유사도 검색 (Top 5)
    ↓
단순 질문 → 구조화된 검색 결과 반환
복잡 질문 → llama3 (Ollama) + 검색 컨텍스트 → 답변 생성
    ↓
세션 기반 대화 기록 저장
```

## 기술 스택

| 분류 | 기술 |
|------|------|
| Backend | Django, Django REST Framework |
| 크롤링 | Scrapy |
| 임베딩 | ko-sroberta-multitask |
| 벡터 DB | PostgreSQL + pgvector |
| LLM | llama3 (Ollama) |

## 핵심 구현 내용

### 복잡도 감지 로직
질문을 분석해 단순 검색과 LLM 분석을 자동으로 구분합니다.

- **단순 검색**: "찾아줘", "알려줘", "있어?" 등 → 벡터 검색 결과 직접 반환 (응답 < 1초)
- **LLM 분석**: "어떻게", "왜", "비교", "방법" 등 → RAG 파이프라인으로 생성형 답변 (응답 5~15초)

### RAG 파이프라인
검색 증강 생성(RAG)으로 환각(hallucination) 없이 공지사항 기반의 정확한 답변을 생성합니다. 검색된 문서를 컨텍스트로 llama3에 전달하고, 출처 링크를 함께 반환합니다.

### 벡터 검색
pgvector를 활용해 768차원 임베딩 벡터 간 코사인 유사도 검색을 수행합니다.

## 실행 방법

```bash
# 1. 저장소 클론
git clone https://github.com/byeonsoyun/rag-chatbot.git
cd rag-chatbot/code/backend/cbnu_chatbot/backend

# 2. 자동 환경 설정 (PostgreSQL, pgvector, Python 가상환경)
./setup.sh

# 3. 데이터 수집 및 인덱싱
source venv/bin/activate
python manage.py run_crawler
python manage.py run_rag_index

# 4. 서버 실행
python manage.py runserver
```

## 사전 요구사항

- PostgreSQL (pgvector 확장 포함)
- Ollama + llama3 모델 (`ollama pull llama3`)
- Python 3.10+

## 임베딩 벡터 차원

- 768차원 (ko-sroberta-multitask)

---

2025년 2학기 충북대학교 산학협력 프로젝트
