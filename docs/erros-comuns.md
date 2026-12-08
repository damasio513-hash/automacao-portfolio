# Erros comuns no n8n — lab de erros (08/12/2026)

Laboratório: cópia do fluxo `Lab — ViaCEP`, quebrada de propósito, um erro por vez.

| # | Erro provocado | Mensagem que o n8n mostrou | Causa | Conserto |
|---|---|---|---|---|
| A | CEP com 7 dígitos na URL do HTTP Request (`2004003` em vez de `20040030`) | `Problem in node 'HTTP Request' — Bad request - please check your parameters` | A API ViaCEP recusou o pedido (erro 400): o parâmetro enviado estava inválido. O fluxo parou no nó que quebrou e o Edit Fields nem executou. | Restaurar o zero que faltava na URL (`https://viacep.com.br/ws/20040030/json/`) e executar de novo — a resposta completa do ViaCEP voltou (Rua do Ouvidor, Centro, Rio de Janeiro, RJ). |
| B | Nome do campo `cidade` apagado no Edit Fields (sobrou só o valor `{{ $json.localidade }}`) + **Include Other Input Fields** desligado | Nenhuma — o nó rodou **verde**, com check de sucesso, mas a saída foi `{ "Rio de Janeiro" }`: um valor sem nome de campo, e sem os demais dados da entrada | O n8n não reclama de campo sem nome nem de dado que some no caminho. Verde significa "executou", não "a saída está certa" — um próximo nó procurando `$json.cidade` não encontraria nada. | Escrever `cidade` de novo no nome do campo e religar o **Include Other Input Fields**. Conferido na saída: `"cidade": "Rio de Janeiro"` junto com o restante dos dados. |
| C | Expressão com nome de campo errado: `{{ $json.localidadee.toUpperCase() }}` (o campo real é `localidade`) | Nenhuma — rodou **verde** de novo. O preview embaixo da expressão mostrou `undefined` e a saída saiu `"cidade": null` | O campo `localidadee` não existe na entrada, e a expressão do n8n não quebra por isso: ela devolve `undefined`, que vira `null` na saída. O sinal de alerta estava no preview da expressão, antes de executar. | Conferir o nome do campo no painel de entrada (INPUT) e olhar o preview da expressão antes de executar. Restaurada a expressão `{{ $json.localidade }}`, a saída volta a trazer `"cidade": "Rio de Janeiro"`. |

## O que aprendi
- "Bad request" num nó HTTP aponta primeiro para a URL/parâmetro que eu mandei, não para a API fora do ar.
- Verde não significa certo: dos 3 erros, 2 rodaram verdes com a saída quebrada. A conferência é na saída do nó, não só na cor dele.
- Expressão com campo inexistente não dá erro — devolve `undefined`/`null`. O preview embaixo da expressão é onde isso aparece antes de executar.
