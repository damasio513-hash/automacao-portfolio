# Central de Solicitações no Power Automate Desktop

Primeiro contato com o Power Automate Desktop, feito em 18/12/2026. A ideia foi repetir, em outra ferramenta, a mesma lógica da Central de Solicitações que já existe no n8n: perguntar a categoria, decidir a mesa responsável e avisar o destino.

Em linguagem simples: é a recepcionista automática separando os papéis por mesa. No n8n, ela aparece como um mapa de nós ligados por fios. No Power Automate Desktop, ela aparece como uma lista de ordens, uma embaixo da outra, na ordem em que são executadas.

## Como o fluxo foi montado

Nome do fluxo: `Central Desktop - primeiro contato`

1. **Exibir caixa de diálogo de entrada.** Pergunta "Qual a categoria da solicitação? Digite ferias, atestado ou outro" e guarda a resposta na variável `UserInput`. No n8n, esse dado chegava pelo webhook. Aqui, quem entrega é a pessoa, digitando.
2. **If.** Confere se o valor guardado em `UserInput` é igual a `ferias`. Para buscar o valor da variável, o Power Automate usa `%UserInput%`. No n8n, o endereço equivalente seria a expressão que busca o campo `tipo`.
3. **Exibir mensagem, dentro do If.** Se for ferias, mostra "Solicitação de ferias registrada. Mesa responsável: RH".
4. **Else.** É o senão. Tudo que está entre o Else e o End só roda quando a condição do If não é verdade.
5. **Exibir mensagem, dentro do Else.** Mostra "Solicitação registrada. Mesa responsável: Administrativo".
6. **End.** Fecha a condição.

## Testes realizados

Os mesmos três testes usados na Central do n8n, conferidos na mensagem exibida e no valor da variável `UserInput`:

| Teste | Entrada | Resultado |
|---|---|---|
| 1 | ferias | Mesa responsável: RH |
| 2 | atestado | Mesa responsável: Administrativo |
| 3 | outro | Mesa responsável: Administrativo, pelo caminho do senão |

## O que aprendi

- A lógica é a mesma do n8n: perguntar, decidir e avisar. O que muda é o desenho.
- No n8n, o IF tem duas saídas desenhadas, true e false. No Power Automate Desktop, o If abre um trecho da lista e o Else divide esse trecho em caminho do sim e caminho do não.
- Variável se busca com sinais de porcentagem, como `%UserInput%`, no lugar da expressão do n8n.
- O Power Automate tem duas versões. A da nuvem roda nos servidores da Microsoft, reage a gatilhos como e-mail, formulário e arquivo novo, e avisa no Teams ou no e-mail. A Desktop roda num computador de verdade e clica nas telas, o que serve para sistema antigo sem integração. O fluxo deste documento é da versão Desktop, em modo assistido, iniciado manualmente.
- A versão da nuvem não aceita mais conta pessoal desde julho de 2025, só conta de empresa ou escola. A versão Desktop aceita conta pessoal e foi instalada pela Microsoft Store no Windows 10.

## Limites honestos

Este é um fluxo de estudo, de primeiro contato guiado. A entrada é manual e a saída é só uma mensagem na tela. Ele ainda não lê planilha, não grava em banco, não envia aviso para ninguém e não roda sozinho.

O próximo passo natural é o fluxo ler uma planilha de solicitações e separar as linhas por mesa sem ninguém digitar, que é como esse tipo de automação aparece no dia a dia de uma empresa.
