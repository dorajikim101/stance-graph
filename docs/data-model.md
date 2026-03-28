# Data Model Draft

## Core Entities

### Person
- id
- name
- summary
- tags[]
- orgIds[]

### Organization
- id
- name
- summary

### Topic
- id
- name
- category

### Relationship
- id
- sourceId
- targetId
- type
- strength
- direction
- evidenceIds[]

### Evidence
- id
- type
- title
- url
- quote
- publishedAt
- reliability

### StanceSnapshot
- id
- personId
- topicId
- position
- rationale
- confidence
- evidenceIds[]
- capturedAt

### SimulationRun
- id
- mode
- selectedPersonIds[]
- topicIds[]
- prompt
- output
- createdAt

## Notes
- 사실 데이터와 생성 결과를 분리한다.
- 모든 stance는 가능하면 evidence에 연결한다.
- 예측 결과는 raw fact처럼 저장하지 않는다.
