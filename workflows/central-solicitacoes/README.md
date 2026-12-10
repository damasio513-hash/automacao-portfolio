# Central de Solicitações Administrativas

> Projeto de portfólio — simulação de estudo, não está em produção.

![Fluxo da Central v1 no n8n](../../screenshots/fluxo-central-v1.png)

## Problema
Numa empresa, solicitações administrativas (férias, atestado, licenças) chegam misturadas e alguém precisa ler uma por uma para decidir para qual setor cada uma vai. É um processo manual, repetitivo e sujeito a erro — exatamente o tipo de processo que dá para automatizar.

## Solução
Um workflow no n8n que recebe a solicitação por webhook, valida se os dados obrigatórios vieram preenchidos e classifica a solicitação para o setor responsável:

`Webhook → Normalizar entrada → Nome preenchido? → Classificar por tipo → setor responsável`

- Solicitação sem nome é recusada com `status: erro: nome obrigatório`.
- `ferias` e `atestado` vão para o Departamento Pessoal.
- Qualquer outro tipo cai na Triagem manual (fallback), em vez de sumir.
- Solicitação válida sai com `status: registrado`.

## Stack
- n8n (workflow de automação)
- Webhook HTTP (GET, parâmetros na URL)
- JSON
- Git/GitHub (versionamento e documentação)

## Como importar
1. No n8n, crie um workflow novo e importe o arquivo `workflow.json` desta pasta.
2. Abra o nó Webhook e copie a Test URL.
3. Clique em **Listen for test event** e chame a URL com parâmetros, por exemplo:
   `?nome=Guilherme&tipo=ferias&prioridade=alta`
4. Confira a saída: setor responsável e status da solicitação.

## Testes
Testes executados de verdade no n8n na v1 (09/12/2026), conferidos por print da saída:

| Caso | Entrada | Resultado obtido |
|---|---|---|
| Válido | `nome=Guilherme&tipo=ferias&prioridade=alta` | Departamento Pessoal, `status: registrado` |
| Sem nome | `tipo=ferias&prioridade=alta` | `status: erro: nome obrigatório` (tipo e prioridade preservados na saída) |
| Tipo outro | `nome=Guilherme&tipo=licenca&prioridade=normal` | Triagem manual (fallback), `status: registrado` |

![Teste válido executando no n8n](../../screenshots/teste-valido-ferias.png)

## Limitações
- É uma simulação de estudo: não está conectada a nenhum sistema real de RH, e-mail ou banco de dados.
- A entrada é por parâmetros na URL (GET); um sistema real usaria formulário ou POST com autenticação.
- Não há persistência: a solicitação é classificada e devolvida, mas não é gravada em lugar nenhum ainda.
- Sem credenciais no workflow: nenhum token ou senha faz parte do arquivo exportado.

## O que aprendi construindo
- Erro de campo/expressão no n8n costuma ser silencioso: o nó roda verde com saída `null`/`undefined`. A conferência é na saída e no preview da expressão, não na cor do nó (documentado em `docs/erros-comuns.md`).
- Toda classificação precisa de uma saída de fallback, senão o caso imprevisto some sem deixar rastro.
- Validar antes de classificar: sem a checagem de nome, solicitação incompleta entraria no fluxo como se estivesse tudo certo.
