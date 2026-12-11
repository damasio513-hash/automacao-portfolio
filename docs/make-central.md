# Central de Solicitações no Make

Reconstruí no Make a mesma Central de Solicitações que já tinha publicado em n8n. A lógica é a mesma: receber uma solicitação por webhook, recusar quando falta o nome, classificar por tipo e responder com o setor responsável. O que mudou foi a ferramenta, e foi minha primeira vez usando o Make.

## Como ficou

Custom webhook recebe nome, tipo e prioridade. Depois um Router separa em quatro rotas, cada uma com seu filtro e uma resposta em JSON:

- Sem nome: filtro nome Does not exist, responde status erro: nome obrigatório.
- Ferias: filtro nome Exists e tipo igual a ferias, responde setor Departamento Pessoal, status registrado.
- Atestado: filtro nome Exists e tipo igual a atestado, responde setor Departamento Pessoal, status registrado.
- Triagem manual: rota marcada como fallback, responde setor Triagem manual, status registrado.

## Equivalências que aprendi

- Webhook do n8n vira Custom webhook no Make. Nos dois, a primeira chamada de exemplo ensina a ferramenta a reconhecer os campos.
- Switch do n8n vira Router com filtros no Make. A diferença importante: o Switch manda o dado para uma saída só, o Router executa toda rota cujo filtro passa. Por isso as rotas de ferias e atestado também exigem nome Exists, para o caso sem nome não cair em duas rotas ao mesmo tempo.
- Fallback no Make não é só deixar a rota sem filtro, porque rota sem filtro roda sempre. É preciso marcar a opção de fallback nas configurações do filtro.
- Edit Fields de saída do n8n vira Webhook response no Make, com o JSON da resposta escrito direto no corpo.
- Ver o caminho executado é menos óbvio no Make. No n8n o caminho inteiro acende. No Make fica um check verde no módulo e um número ao lado do nome do filtro. Em workflow grande isso deve ser mais difícil de ler.

## Testes

| Caso | Entrada | Esperado | Resultado |
|---|---|---|---|
| Válido | nome Guilherme, tipo ferias, prioridade alta | Rota Ferias, Departamento Pessoal, registrado | Passou, só a rota Ferias executou |
| Sem nome | tipo ferias, sem nome | Rota Sem nome, erro nome obrigatório | Passou, só a rota Sem nome executou |
| Tipo fora da lista | nome Guilherme, tipo licenca | Fallback Triagem manual, registrado | Passou, só o fallback executou |

## Limitações

Simulação de estudo. Não grava nada em banco ou planilha, não tem autenticação e não está em produção. O objetivo foi aprender a ferramenta reconstruindo um fluxo que eu já dominava em outra.
