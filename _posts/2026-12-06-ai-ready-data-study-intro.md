---
title: "[AI-Ready Data Study] 스터디를 시작하며"
date: 2026-12-06 19:00:00 +0900
categories: [AI-Ready Data, Study]
tags: [ai-ready-data, semantic-layer, ontology, knowledge-graph]
description: Semantic Layer, Ontology, Knowledge Graph를 개념부터 실습까지 공부하는 스터디의 목표와 로드맵
pin: true
---

## 왜 이 스터디를 하나

같은 LLM, 같은 Agent라도 **어떤 데이터를 읽느냐**에 따라 답변 품질이 크게 달라집니다.
테이블과 컬럼만 보고는 AI가 "이 데이터가 무엇을 뜻하는지", "무엇과 무엇이 연결되는지" 알 수 없기 때문입니다.

그래서 요즘 **AI-Ready Data**라는 말과 함께 Semantic Layer, Ontology, Knowledge Graph, Context Layer 같은 개념이 다시 주목받고 있습니다.
그런데 막상 자료를 찾아보면 같은 용어도 글마다 다른 뜻으로 쓰여서 헷갈립니다.

이 스터디는 이 개념들을 **처음부터 정리하고, 직접 실습해 보고, 기록으로 남기기** 위해 시작했습니다.

## 핵심 질문

> 데이터가 "AI-Ready"하다는 것은 무엇이며, 어떤 의미 정보를 어떤 형태로 제공해야 AI가 데이터를 올바르게 이해할 수 있는가?

- Semantic Layer, Ontology, Knowledge Graph, Data Catalog, Glossary는 각각 무엇을 해결하는가?
- 언제 Semantic Layer로 충분하고, 언제 Ontology가 필요한가?
- 이런 의미 정보를 Agent에게 어떻게 전달하는가?
- 효과를 어떻게 측정하는가?

## 로드맵

### Part 1. 개념 정리

| # | 주제 |
|---|---|
| 1 | AI-Ready Data란? 시맨틱 레이어의 여러 정의 |
| 2 | 사례 분석: 공개된 구축 사례 읽기 |
| 3 | 온톨로지 기초: RDF, OWL, SKOS, SHACL, R2RML |
| 4 | Knowledge Graph와 지식 추출: RDF vs LPG, 정형·비정형 |
| 5 | Semantic Layer 심화: 지표형 vs 해석형 |
| 6 | Context Layer와 Agent 연결: RAG, MCP, GraphRAG |
| 7 | 개념 총정리, 실습 유즈케이스 선정 |

### Part 2. 실습

1. 답해야 할 질문(Competency Question) 정의
2. 온톨로지 설계와 Knowledge Graph 구축
3. Semantic / Context Layer 구성과 Agent 연결
4. 의미 정보를 단계별로 더할 때 정확도가 어떻게 달라지는지 측정

## 참고 자료

- [Databricks: 시맨틱 레이어란?](https://www.databricks.com/kr/blog/what-is-a-semantic-layer)
- [AWS 기술 블로그: 미래에셋증권 상품지식 온톨로지 및 상품 AI 검색 구축기](https://aws.amazon.com/ko/blogs/tech/miraeasset-sercurites-knowledgedb-ontology/)
- [AWS 기술 블로그: 웅진씽크빅 AI-Ready Data 기반 콘텐츠 추천 에이전트 구축기 Part 1](https://aws.amazon.com/ko/blogs/tech/woongjin-ai-ready-data-semantic-layer-part-1/)
- Sequeda et al. (2023), *A Benchmark to Understand the Role of Knowledge Graphs on LLM's Accuracy for Question Answering on Enterprise SQL Databases* ([arXiv:2311.07509](https://arxiv.org/abs/2311.07509))
- [W3C RDF 1.1 Primer](https://www.w3.org/TR/rdf11-primer/)
