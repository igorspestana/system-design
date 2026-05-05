# Sistema de suporte com IA para marketplace de restaurantes

## Contexto

Desenho de um fluxo de atendimento com IA para resolver automaticamente os casos mais comuns e escalar rapidamente para atendimento humano quando necessário.

## Requisitos funcionais

- Classificar a intenção do usuário em categorias predefinidas.
- Resolver automaticamente as categorias automatizáveis.
- Escalar casos não automatizáveis com resumo estruturado.
- Nunca aprovar automaticamente reembolso acima de R$50.
- Transferir imediatamente para humano quando o cliente pedir atendimento humano.
- Tratar mensagens de saudação sem acionar o fluxo completo.

## Requisitos não-funcionais

- Primeira resposta em menos de 5 segundos.
- Guardrails críticos devem ser determinísticos e sem LLM.
- Rastrear histórico de decisões e resolução no banco.

## Decisões de arquitetura (refletidas no diagrama)

1. Guardrail inicial de saudação sem LLM
- Se for apenas saudação, responde com mensagem curta e pergunta como ajudar.
- Se houver conteúdo de problema, segue o fluxo normal.
- Motivação: reduzir custo e latência em mensagens triviais.

2. Enriquecimento com dados antes da classificação
- Buscar contexto de pedido, restaurante e cliente no banco antes de classificar.
- Motivação: aumentar assertividade do classifier e da resolução.

3. Guardrail de pedido de humano sem LLM
- Checagem determinística para identificar solicitação explícita de humano.
- Se positivo, vai direto para fila do humano.
- Motivação: previsibilidade e cumprimento do requisito de transferência imediata.

4. Classifier com LLM + validação estruturada
- Classificação de intenção via LLM.
- Implementação orientada por `FastAPI + Pydantic + Instructor` para saída validada.

5. Router por categoria automatizável
- Após classificar, o router decide entre:
- Fluxo de resolução automática (categoria automatizável).
- Fluxo de escalonamento (não automatizável).

6. Resolução automática com agente LLM e ferramentas
- O resolvedor pode usar tools para:
- Consultas e validações de contexto.
- Verificação de tempo e status.
- Comunicação com a loja.
- Direcionamento para reembolso.
- Encaminhamento para humano quando necessário.
- Persistência do histórico da resolução no banco.

7. Guardrail de valor de reembolso sem LLM
- Após proposta de resolução, aplicar regra determinística:
- Se reembolso for maior que R$50, não concluir automaticamente; escalar com resumo.
- Se menor ou igual a R$50, executar reembolso automático e enviar mensagem ao cliente.

8. Escalonamento com resumo via LLM
- Para casos não automatizáveis (ou bloqueados por guardrail), gerar resumo e enviar para fila humana.
- Motivação: reduzir tempo de handoff e retrabalho do atendente.

## Fluxo ponta a ponta

1. Usuário envia mensagem.
2. Guardrail de saudação:
- Se saudação simples, responde e aguarda novo input.
- Caso contrário, continua.
3. Busca contexto no banco (`pedido`, `restaurante`, `cliente`).
4. Guardrail de pedido de humano:
- Se sim, fila humana.
- Se não, classifier LLM.
5. Router decide se categoria é automatizável.
6. Se automatizável, resolvedor LLM gera ação/mensagem.
7. Guardrail de reembolso > R$50:
- Se sim, escalona com resumo.
- Se não, reembolso automático + mensagem ao cliente.
8. Se não automatizável, escalona com resumo.

## Tecnologias e componentes

- API/orquestração: `FastAPI`.
- Contratos e validação: `Pydantic`.
- Estruturação de saída LLM: `Instructor`.
- Modelos:
- Classifier com abordagem tipo `ModernBERT` fine-tuned.
- Resolver e resumo com LLM.
- Camada determinística para guardrails críticos (sem LLM).

## Trade-offs principais

- Mais guardrails determinísticos aumentam previsibilidade, mas exigem manutenção de regras.
- Uso de LLM na resolução melhora cobertura, mas exige controle de custo e observabilidade.
- Escalonar com resumo reduz tempo humano, porém depende da qualidade do contexto capturado.
