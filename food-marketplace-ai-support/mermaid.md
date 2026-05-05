```mermaid
---
config:
  layout: fixed
---
flowchart TB
    n4["`**Busca no banco** <br>(pedido, restaurante, cliente)`"] --> n5["`**Guardrail: pediu humano? (sem LLM)**<br>`"]
    n5 -- Sim --> n6["`**Fila do humano**`"]
    n7["Critério: Velocidade e determinismo"] -.- n5
    n5 -- não --> n8["`**Classifier (LLM)** <br>(classifica entre as categorias)`"]
    n9["Fastapi + Pydantic + Instructor"] -.- n8
    n8 --> n10["`**Router** <br>(categoria automatizável?)`"]
    n10 -- sim --> n11["`**Resolução (LLM)** <br>(gera ação e mensagem)`"]
    n10 -- não --> n12["`**Escalation (LLM)**<br>(gera um resumo do caso)`"]
    n13["- tools<br>- consultas<br>- verifica o tempo<br>- comunicação com a loja<br>- encaminha para humano<br>- direciona para o reembolso<br>- salva no banco o histórico da resolução"] -.- n11
    n11 --> n14["`**Guardrail: &gt; R$50?** <br>(código simples sem LLM)`"]
    n12 --> n6
    n14 -- sim --> n12
    n14 -- não --> n15["`**Reembolso automático + mensagem ao cliente**`"]
    n19["Modern Bert com fine tunning"] -.- n17["`**Guardrail: é saudação? (sem LLM)**<br>(verifica se é apenas uma saudação ou já possui conteúdo para disparar o fluxo)`"] & n5
    n17 -- não --> n4
    n17 -- sim --> n20["`**Responde a saudação e pergunta como pode ajudar**<br>`"]
    n18["`**User Prompt**`"] --> n17
    n20 --> n18

    n4@{ shape: rounded}
    n5@{ shape: rounded}
    n6@{ shape: rounded}
    n7@{ shape: text}
    n8@{ shape: rounded}
    n9@{ shape: text}
    n10@{ shape: rounded}
    n11@{ shape: rounded}
    n12@{ shape: rounded}
    n13@{ shape: text}
    n14@{ shape: rounded}
    n15@{ shape: rounded}
    n19@{ shape: text}
    n17@{ shape: rounded}
    n20@{ shape: rounded}
    n18@{ shape: rounded}
    style n5 fill:#FFCDD2
    style n7 stroke-width:2px,stroke-dasharray: 2
    style n9 stroke-width:2px,stroke-dasharray: 2
    style n13 stroke-width:2px,stroke-dasharray: 2
    style n14 fill:#FFCDD2
    style n19 stroke-width:2px,stroke-dasharray: 2
    style n17 fill:#FFCDD2
    style n18 fill:#ffffff
```

