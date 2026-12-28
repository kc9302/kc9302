
<div align="center">
  <img src="https://raw.githubusercontent.com/kc9302/kc9302/main/banner.png" width="100%" alt="Profile Banner" />
  <h1>노경철 | kc9302</h1>
  <p><strong>AI Engineer · 교육 AI · LLM 평가와 검증</strong></p>
  <p>교육 AI를 5년간 개발·운영한 엔지니어입니다.<br />AI가 만든 결과를 측정하고, 틀린 것을 찾아내고, 운영까지 책임집니다.</p>
</div>

---

## 대표 프로젝트

| 프로젝트 | 무엇을 | 어떻게 확인했나 |
| :--- | :--- | :--- |
| [ai_agent_setup](https://github.com/kc9302/ai_agent_setup) | AI 코딩 에이전트의 스킬·도구를 어느 컴퓨터에서나 같게 설치 | 커밋·버전·해시 고정, CI에서 3개 OS의 설치 결과를 비교, 미검증 환경 공개 |
| [Savvy](https://github.com/kc9302/Savvy) | 인스타그램 저장 목록을 브라우저 안에서만 분류하는 페이지 | 규칙을 고친 뒤 새 표본 100개로 재측정(일치율 52% → 61%), 측정 방법과 한계 공개 |
| [IRT_Service](https://github.com/kc9302/IRT_Service) | 문항반응이론(3PL) 기반 학생 능력·정답 확률 추정 | 단위 테스트 20개, README 예제 값을 실행 결과와 대조, 발견한 오류를 한계에 공개 |
| [SAKT_Service](https://github.com/kc9302/SAKT_Service) | 지식추적(SAKT) 모델의 학습·지식증류·서빙 | 새 환경에서 설치와 테스트 확인, 동작하지 않거나 측정하지 않은 부분 공개 |

---

## 해온 일

- **교육 AI 운영**: SAKT·DeepFM 기반 학습 진단·추천 모델을 KOLAS 공인시험(ISO/IEC 25023) 통과 후 5년간 실서비스로 운영했습니다. MLflow·Airflow 기반 MLOps와 지식증류를 담당했습니다. (서비스 운영 코드는 공개 저장소에 없습니다.)
- **LLM·에이전트**: LangGraph 기반 멀티에이전트와 RAG, 소형 LLM 로컬 파인튜닝을 실험했습니다.
- **지금 하는 일**: xAPI와 LLM을 이용한 학습 분석(AI-LRS), 대학 학사 데이터 기반 추천 시스템

---

## 실험 기록

| 저장소 | 내용 |
| :--- | :--- |
| [Multi-Agent_Test](https://github.com/kc9302/Multi-Agent_Test) | 과목별 멀티에이전트 (LangGraph, Qwen2-7B, RAG) |
| [sLLM_test](https://github.com/kc9302/sLLM_test) | 소형 LLM 로컬 파인튜닝 노트북 9개 (Unsloth, LoRA) |
| [sLVM_test](https://github.com/kc9302/sLVM_test) | 소형 비전 언어 모델 추론 노트북 5개 |
| [mlflow_hyperparameter_tuning](https://github.com/kc9302/mlflow_hyperparameter_tuning) | Optuna 튜닝과 MLflow 실험 기록 (PyTorch) |
| [DeepFM_Certification](https://github.com/kc9302/DeepFM_Certification) · [SAKT_Certification](https://github.com/kc9302/SAKT_Certification) | 품질 인증용 모델 평가 코드 |

---

## 기술

Python · PyTorch · FastAPI · LangGraph · LangChain · MLflow · Optuna · Ollama · Docker · Flutter · SQLite
