# 🎯 Smart Questionnaire and Seekr: Basic Architecture

## 🔄 Diagram

```mermaid
flowchart LR
    U["Users<br/>Dev / Support / BDE teams"] --> C["Chatbot UI"]
    C --> API["Smart Questionnaire REST APIs<br/>Spring Boot microservices"]

    API --> F["Response Filter<br/>keeps essential fields only"]
    API --> A["Issue Analysis<br/>keyword-based categorization"]

    API -->|REST / JSON| S["Seekr<br/>defect knowledge tool"]
    API -->|REST / JSON| B["BugDB<br/>defect management"]

    A --> DB[("Oracle Database")]
    A --> D["Dashboards<br/>trends and category charts"]
    U --> D
```

## 🔄 ASCII version

```
Users (Dev / Support / BDE)
        |
        v
   Chatbot UI
        |
        v
 Smart Questionnaire REST APIs (Spring Boot, microservices)
   |-- Response Filter
   |-- Issue Analysis (keyword categories) --> Oracle DB
   |                                       --> Dashboards (trends)
   |
   |--REST/JSON--> Seekr  (search, retrieve, keywords)
   |--REST/JSON--> BugDB  (search, create, comment, track)
```d