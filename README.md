# LLM1 실습 노트북

LLM 응용 수업 주차별 코랩 실습 노트북 모음

## 주차별 노트북

| 주차 | 주제 | 노트북 | 코랩에서 열기 |
|---|---|---|---|
| 7주차 | 펑션 콜링으로 만드는 AI 투자자 | [week07/7W7_function_calling_stock.ipynb](week07/7W7_function_calling_stock.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MinkyeongKim-Kelly/LLM1/blob/main/week07/7W7_function_calling_stock.ipynb) |
| 9주차 | 랭체인으로 기억하고 도구 쓰는 챗봇 | [week09/9W8_langchain.ipynb](week09/9W8_langchain.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MinkyeongKim-Kelly/LLM1/blob/main/week09/9W8_langchain.ipynb) |
| 10주차 | 내 문서로 답하는 RAG 챗봇 | [week10/10W9_rag.ipynb](week10/10W9_rag.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MinkyeongKim-Kelly/LLM1/blob/main/week10/10W9_rag.ipynb) |
| 11주차 | 인터넷 검색을 활용해 답변하는 챗봇 | [week11/11W10_web_search_agent.ipynb](week11/11W10_web_search_agent.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MinkyeongKim-Kelly/LLM1/blob/main/week11/11W10_web_search_agent.ipynb) |
| 12주차 | 랭그래프로 판단하고 도구 쓰는 에이전트 | [week12/12W11_langgraph.ipynb](week12/12W11_langgraph.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MinkyeongKim-Kelly/LLM1/blob/main/week12/12W11_langgraph.ipynb) |
| 13주차 | 랭그래프 멀티에이전트 RAG와 자율 AI 팀 | [week13/13W_multiagent.ipynb](week13/13W_multiagent.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MinkyeongKim-Kelly/LLM1/blob/main/week13/13W_multiagent.ipynb) |
| 14주차 | 로컬 LLM(딥시크)과 MCP | [week14/14W_local_llm_mcp.ipynb](week14/14W_local_llm_mcp.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MinkyeongKim-Kelly/LLM1/blob/main/week14/14W_local_llm_mcp.ipynb) |
| 15주차 | 슈퍼바이저와 벡터·웹 검색 멀티에이전트 | [week15/15W_supervisor_search_agents.ipynb](week15/15W_supervisor_search_agents.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MinkyeongKim-Kelly/LLM1/blob/main/week15/15W_supervisor_search_agents.ipynb) |

## 시작 전 준비: API 키 등록

API 키는 노트북 코드에 직접 쓰지 않고 코랩 **보안 비밀**에서 읽어 옴

1. 코랩 왼쪽 메뉴의 열쇠 아이콘(보안 비밀) 클릭
2. `+ 새 보안 비밀 추가` → 이름 `OPENAI_API_KEY`, 값에 수업에서 받은 키 입력
3. `노트북 액세스` 스위치 켜기
4. 노트북 첫 셀 실행

```python
from google.colab import userdata
userdata.get("OPENAI_API_KEY")   # 노트북 안에서 키를 읽는 방법
```

- 11·15주차 타빌리 검색은 같은 방법으로 `TAVILY_API_KEY`도 등록 (없으면 덕덕고 검색으로 대체)
- 키를 코드·노트북·깃허브에 붙여 넣지 않음
- 노트북을 내 드라이브에 저장하려면 `파일 → Drive에 사본 저장`

## 사용 모델

| 용도 | 모델 |
|---|---|
| 답변·도구 호출 | `gpt-6-luna` (`reasoning_effort="none"`) |
| 임베딩(10·13·15주차) | `text-embedding-3-large` |

gpt-4o·gpt-4o-mini API는 2027-01-14 종료 예정이라 교재 코드의 모델명을 위와 같이 바꿔 사용
