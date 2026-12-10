readme = """# AIFFEL LLM 엔지니어 2기 – 팀 스터디

3인 팀(윤지, 다영, 준호)의 학습 기록과 토론 정리를 모아둔 레포지토리입니다.

## 공부 방식
- 혼자 공부 → 만나서 실습·토론을 하루 세 번 반복합니다.
- 미팅마다 역할을 교대합니다: 드라이버(화면 공유) / 내비게이터(교안 안내) / 기록자(질문·에러 기록)
- 막힌 개념은 바로 채팅에 공유하고, 미팅 처음 5분은 '막힌 개념 공유' 시간으로 씁니다.

## 목차
| 폴더 | 내용 | 담당 |
|---|---|---|
| `day04-github/` | Git 명령어 정리, 에러 해결 기록 | 다영 |
| `generative-agents/` | Reflection 토론 정리 | 준호 |

## 작업 규칙
1. 작업 전 항상 `git pull origin main`
2. main에서 바로 작업하지 않고 브랜치 생성 (`이름/작업내용`)
3. Pull Request를 만들고 팀원 1명이 리뷰 후 Merge
"""
with open("/content/drive/MyDrive/aiffel-team-study/README.md", "w", encoding="utf-8") as f:
    f.write(readme)
print("README 작성 완료")
