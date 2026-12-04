# AI / LLM Repository

LLM 인프라, 모델 실행·서빙, 파인튜닝, 퍼블릭 클라우드 AI 서비스를 정리한 문서와 예제 코드 모음입니다.

## 구성

| 디렉터리 | 내용 |
|---|---|
| [`AI_LLM_Infrastructure_Guide/`](AI_LLM_Infrastructure_Guide/) | AI 모델, GPU 시스템·실행 환경, 모델 서빙, 인프라 사이징, RAG·학습, GPU 클러스터 운영을 주제별로 정리한 가이드 |
| [`docs/`](docs/) | AI 기본 개념, LLM 모델, 필요 VRAM 예측, GPU VM 환경 구성·비용 비교, Claude Code·Gemini 연동 설정 |
| [`Local_LLM_Loaders/`](Local_LLM_Loaders/) | vLLM, Ollama, LM Studio 설치·비교와 Docker Model Runner 예제 |
| [`Public_Cloud_AI_Services/`](Public_Cloud_AI_Services/) | AWS Bedrock, Azure OpenAI, GCP Vertex AI 비교와 호출 예제 |
| [`Model_Fine-Tuning/`](Model_Fine-Tuning/) | 한국어 뉴스 감성 분석 모델 파인튜닝·평가 스크립트 |
| [`news_sentiment_analysis/`](news_sentiment_analysis/) | 뉴스 수집·요약·감성 분석 애플리케이션과 학습 데이터 파이프라인 |
| [`Agentic_AI_example/`](Agentic_AI_example/) | 의도 기반 캐시를 갖춘 AI 에이전트 예제 |
| [`huggingface_model_api/`](huggingface_model_api/) | Hugging Face 모델 다운로드·업로드 스크립트 |
| [`colab_notebooks/`](colab_notebooks/) | 파인튜닝, ngrok으로 vLLM API 엔드포인트를 여는 Colab 노트북 |

각 디렉터리의 README에 자세한 실행 방법이 있습니다.

## 참고

- API 키와 토큰은 코드에 넣지 않고 `.env` 같은 로컬 설정 파일이나 환경 변수로 전달합니다. `config.ini`의 `CHANGE_ME_*` 값은 자리표시자입니다.
