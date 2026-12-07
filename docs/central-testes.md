[Semana 1 — Central simples.json](https://github.com/user-attachments/files/35992759/Semana.1.Central.simples.json)
# Central de Solicitações — testes

Workflow: Semana 1 — Central simples (n8n local)
Fluxo: Webhook GET /solicitacao → Extrair dados (nome, tipo, prioridade) →
Criar status (status = recebido) → Switch por tipo (ferias / atestado /
fallback) → setor_responsavel → IF prioridade = alta → status final.

| Caso | Entrada (query) | Esperado | Resultado real |
|---|---|---|---|
| 1. Férias urgente | nome=Teste, tipo=ferias, prioridade=alta | setor_responsavel = Departamento Pessoal; status = urgente — avisar gestor | Conforme o esperado (07/12/2026) |
| 2. Atestado normal | nome=Teste, tipo=atestado, prioridade=normal | setor_responsavel = Departamento Pessoal; status = fila normal | Conforme o esperado (07/12/2026) |
| 3. Tipo não previsto (fallback) | nome=Teste, tipo=licenca, prioridade=alta | setor_responsavel = Triagem manual; status = urgente — avisar gestor | Conforme o esperado (07/12/2026) |

Observação: no modo teste, o webhook só escuta uma chamada por clique em
"Listen for test event" — é preciso clicar de novo antes de cada teste.
