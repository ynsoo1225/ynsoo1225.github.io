---
title: "[AI-Ready Data Study] 1. AI-Ready Data와 시맨틱 레이어"
date: 2026-12-06 20:00:00 +0900
categories: [AI-Ready Data, Study]
tags: [ai-ready-data, semantic-layer, ontology, knowledge-graph, rdf]
description: AI가 기업 데이터를 이해하려면 무엇이 필요한지, 그리고 "시맨틱 레이어"라는 말이 왜 글마다 다른 뜻으로 쓰이는지 정리
---

> **AI-Ready Data Study 시리즈** · [시리즈 소개](/posts/ai-ready-data-study-intro/)
{: .prompt-info }

## TL;DR

1. AI가 기업 데이터에 대해 틀린 답을 내는 가장 큰 이유는 모델이 아니라 **데이터에 의미와 관계가 없기 때문**이다.
2. **시맨틱 레이어**는 물리 데이터(테이블·컬럼)와 비즈니스 언어 사이를 번역하는 계층이다.
3. 그런데 "시맨틱 레이어"는 자료마다 **지표 정의, 해석 규칙, 지식 그래프**처럼 서로 다른 범위를 가리킨다. 누군가 이 말을 쓰면 무엇을 뜻하는지 먼저 확인해야 한다.

## 이번 주 질문

- AI가 테이블만 보고 답하면 왜 틀릴까?
- 시맨틱 레이어, 온톨로지, 지식 그래프는 각각 무엇이고 어떻게 다를까?

## 1. 테이블만으로는 부족한 이유

OTT 서비스의 데이터가 이렇게 있다고 해 보자.

```
movies       (movie_id, title, release_year, genre_code, runtime)
credits      (movie_id, person_id, role)
watch_events (user_id, movie_id, watched_sec, ts)
```

여기에 "**지난달 시청 완료율이 가장 높은 봉준호 감독 영화는?**"이라고 물으면, LLM은 여러 가지를 **추측**해야 한다.

- **용어의 뜻**: "시청 완료"는 끝까지 본 것인가, 90% 이상 본 것인가?
- **기간의 뜻**: "지난달"은 달력상 지난달인가, 최근 30일인가?
- **조인 경로**: 감독 정보는 `credits.role = 'director'`인가? 어떤 테이블을 어떻게 이어야 하나?
- **코드값의 뜻**: `genre_code = 'D'`는 드라마인가, 다큐인가?

이런 정보는 회사 안에만 있어서 모델의 학습 데이터에 없다. 그래서 모델은 그럴듯한 SQL을 **자신 있게** 만들지만 결과가 틀릴 수 있다.

Sequeda 외(2023)의 벤치마크 연구는 같은 엔터프라이즈 질문셋에 대해, LLM이 SQL 스키마만 보고 답할 때보다 **지식 그래프로 의미를 제공했을 때 정확도가 크게 올라간다**는 결과를 보여 준다. 핵심은 더 큰 모델보다 **데이터가 무엇을 뜻하는지 기계가 읽을 수 있게 적어 두는 것**이다.

## 2. 용어 지도

비슷해 보이는 용어들을 "각각 어떤 질문에 답하는가"로 나눠 보면 정리가 쉽다.

| 용어 | 답하는 질문 | 예시 |
|---|---|---|
| **Data Catalog** | 어떤 데이터가 **어디에** 있지? | `watch_events.watched_sec`: 시청한 초 단위 시간 |
| **Business Glossary** | 이 업무 용어가 **무슨 뜻**이지? | 시청 완료 = 러닝타임의 90% 이상 시청 |
| **Taxonomy** | 이건 **어디에 속하지**? | 영화 > 액션 > SF 액션 |
| **Ontology** | 개념들은 **서로 어떤 관계**지? | 인물 —출연했다→ 영화, 영화 —속한다→ 장르 |
| **Knowledge Graph** | **실제로** 무엇이 무엇과 연결돼 있지? | 송강호 —출연했다→ 기생충 |
| **Semantic Layer** | 이 질문을 **어떻게 계산·조회**하지? | 시청 완료율 = 완료 재생 수 / 전체 재생 수 |

헷갈리기 쉬운 부분은 이렇다.

- **Catalog vs Glossary**: 컬럼 하나에 붙는 설명은 Catalog, 여러 컬럼을 조합해 정의되는 업무 개념은 Glossary다.
- **Taxonomy vs Ontology**: Taxonomy는 "~의 일종" 관계 하나뿐이고, Ontology는 여러 종류의 이름 있는 관계와 규칙을 가진다.
- **Ontology vs Knowledge Graph**: Ontology는 틀(스키마), Knowledge Graph는 그 틀에 실제 데이터를 채운 것이다.

## 3. 시맨틱 레이어란?

[Databricks 블로그](https://www.databricks.com/kr/blog/what-is-a-semantic-layer)는 시맨틱 레이어를 **여러 데이터 소스 위에 통합된 비즈니스 정의, 지표, 차원을 제공하는 추상화 계층**으로 설명한다.

### 구성 요소

| 구성 | 역할 |
|---|---|
| 메타데이터 저장소 | 비즈니스 정의, 데이터 간 관계, 규칙 보관 |
| 비즈니스 로직 | 매출, 전환율 같은 지표의 계산식 |
| 쿼리 변환 엔진 | 비즈니스 용어로 된 요청을 기술 쿼리로 변환 |
| 보안·캐싱 | 접근 통제와 성능 |

### 구현 방식

| 유형 | 예 | 특징 |
|---|---|---|
| 독립형 | AtScale | 특정 도구에 묶이지 않지만 초기 구성이 복잡함 |
| BI 내장형 | Power BI 등 | 구축은 쉽지만 그 도구 밖에서는 쓰기 어려움 |
| 데이터 플랫폼 내장형 | Unity Catalog Metric Views | 지표를 한 번 정의해 여러 BI·AI 도구가 공유 |

가장 큰 가치는 **지표의 일관성**이다. 같은 "월 매출"을 물었을 때 대시보드, 리포트, AI 어시스턴트가 모두 같은 숫자를 내야 한다. 그리고 자연어로 질문하는 AI는 시맨틱 레이어에 정의된 이름과 동의어로 질문을 해석하기 때문에, 시맨틱 레이어는 대화형 분석 정확도의 기반이 된다.

정의가 먼저 합의되어야 한다는 점도 중요하다. 팀마다 "MAU"를 다르게 쓰는 상태에서 시맨틱 레이어를 만들면, 틀린 숫자가 일관되게 나올 뿐이다. 그래서 같은 지표가 두 가지 이름으로 따로 정의되지 않도록 **지표마다 책임자를 두는 거버넌스**가 기술보다 먼저 필요하다.

## 4. 같은 단어, 다른 의미

여러 자료를 읽다 보면 "시맨틱 레이어"가 가리키는 범위가 다르다.

| 출처 | "시맨틱 레이어"가 가리키는 것 | 예 |
|---|---|---|
| [Databricks 블로그](https://www.databricks.com/kr/blog/what-is-a-semantic-layer) | 지표·차원 정의 계층 | `매출 = SUM(금액) WHERE 결제완료` |
| [미래에셋증권 사례](https://aws.amazon.com/ko/blogs/tech/miraeasset-sercurites-knowledgedb-ontology/) | 온톨로지 위에서 사용자 용어를 조회로 바꾸는 해석 규칙 | "국내 ETF" = 국내에 상장된 ETF 전체 |
| [웅진씽크빅 사례](https://aws.amazon.com/ko/blogs/tech/woongjin-ai-ready-data-semantic-layer-part-1/) | 의미와 관계를 담은 지식 그래프 자체 | 개념 —선수개념→ 개념 |

공통점은 **물리 데이터와 사람·AI가 쓰는 말 사이의 간극을 메운다**는 것이다. 차이는 그 간극을 어디까지, 어떤 방식으로 메우느냐다.

| 관점 | 무엇을 메우나 |
|---|---|
| 지표 정의 | 어떻게 **계산**하나 |
| 해석 규칙 | 사용자가 한 말이 무엇을 **뜻**하나 |
| 지식 그래프 | 무엇이 무엇과 **연결**되나 |

정리해 보면 이렇게 쌓아 볼 수 있다.

```
 AI Agent / BI / 애플리케이션
 ─────────────────────────────────────────
 관계·규칙·해석 (Ontology, Knowledge Graph, 해석 규칙)  ← 넓은 의미의 시맨틱 / "Context Layer"
 ─────────────────────────────────────────
 비즈니스 정의·지표 (Glossary, Metric)                   ← 좁은 의미의 시맨틱 레이어
 ─────────────────────────────────────────
 기술 메타데이터 (Catalog: 스키마, 타입, 위치)
 ─────────────────────────────────────────
 테이블·파일
```

최근에는 AI 에이전트가 데이터를 쓰는 상황을 가리켜 위쪽 층을 **Context Layer**라고 따로 부르는 흐름도 있다. 이 스터디에서는 **좁은 의미의 시맨틱 레이어(정의·지표)와 그 위의 관계·규칙 층을 구분해서** 쓰려고 한다.

## 5. 온톨로지와 지식 그래프 기초

### RDF: 데이터를 문장으로 쓰기

[RDF](https://www.w3.org/TR/rdf11-primer/)는 데이터를 **주어 - 술어 - 목적어** 세 단어짜리 문장(트리플)으로 표현하는 W3C 표준이다. 트리플을 모으면 그래프가 된다.

```turtle
:BongJoonho  :directed    :Parasite .
:SongKangho  :actedIn     :Parasite .
:Parasite    :releaseYear 2019 .
:Parasite    rdf:type     :Movie .
```

### T-Box와 A-Box

| | T-Box (스키마 = Ontology) | A-Box (인스턴스 = Knowledge Graph) |
|---|---|---|
| 담는 것 | 개념, 관계, 규칙 | 실제 대상과 사실 |
| 예 | 영화는 콘텐츠의 일종이다<br>모든 콘텐츠는 관람등급을 가진다 | 기생충은 영화다 |
| RDB 비유 | `CREATE TABLE` + 제약조건 | 실제 행 |

`:Parasite rdf:type :Movie` 한 줄만 있으면, "기생충은 콘텐츠다", "기생충도 관람등급을 가져야 한다"가 자동으로 따라온다. 규칙은 T-Box에 **한 번만** 쓰고 모든 데이터가 상속받는다.

### OWL과 SHACL

| | OWL | SHACL |
|---|---|---|
| 목적 | **추론**: 있는 사실에서 새 사실을 이끌어냄 | **검증**: 데이터가 규칙을 지키는지 검사 |
| 정보가 없으면 | 아직 모를 뿐 | 규칙 위반 |

LLM에게 규칙을 문장으로 알려 주면 답이 매번 조금씩 달라질 수 있지만, 온톨로지와 SHACL로 규칙을 선언해 두면 **항상 같은 결정**을 내릴 수 있다.

## 6. 이번 주 내가 내린 정의

- **시맨틱 레이어**: 물리 데이터를 비즈니스 용어와 지표로 번역해, 누가 어떤 도구로 물어도 같은 의미와 같은 숫자가 나오게 하는 계층
- **온톨로지**: 도메인에 어떤 개념이 있고 서로 어떻게 연결되며 어떤 규칙을 따르는지를 기계가 읽고 추론할 수 있게 정의한 모델
- **지식 그래프**: 온톨로지라는 틀에 실제 데이터를 채워 연결한 그래프

<!-- 싱크(12/7) 후 추가
## 토론에서 나온 이야기
- 합의한 것
- 아직 열린 질문
-->

## 참고 자료

- [Databricks: 시맨틱 레이어란?](https://www.databricks.com/kr/blog/what-is-a-semantic-layer)
- [AWS 기술 블로그: 미래에셋증권 상품지식 온톨로지 및 상품 AI 검색 구축기](https://aws.amazon.com/ko/blogs/tech/miraeasset-sercurites-knowledgedb-ontology/)
- [AWS 기술 블로그: 웅진씽크빅 AI-Ready Data 기반 콘텐츠 추천 에이전트 구축기 Part 1](https://aws.amazon.com/ko/blogs/tech/woongjin-ai-ready-data-semantic-layer-part-1/)
- Sequeda, Allemang, Jacob (2023), *A Benchmark to Understand the Role of Knowledge Graphs on LLM's Accuracy for Question Answering on Enterprise SQL Databases* ([arXiv:2311.07509](https://arxiv.org/abs/2311.07509))
- [W3C RDF 1.1 Primer](https://www.w3.org/TR/rdf11-primer/)
- [W3C SHACL](https://www.w3.org/TR/shacl/)
