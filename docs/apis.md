# APIs — primeiros passos

## O que é um GET
GET é o método HTTP usado para buscar/ler dados de um sistema, sem alterar nada nele. Quando meu workflow chama uma URL com GET, o servidor responde com os dados pedidos — no nosso caso, em formato JSON.

## Lab — ViaCEP (01/12/2026)
- URL usada: https://viacep.com.br/ws/20040030/json/
- Método: GET
- Autenticação: nenhuma (API pública)

### Campos que a API retornou
- cep: 20040-030 — o CEP consultado
- logradouro: Rua do Ouvidor — a rua
- bairro: Centro — o bairro
- localidade: Rio de Janeiro — a cidade
- uf: RJ — o estado (sigla)
- ddd: 21 — o DDD da região
- (também retornou: complemento, unidade, estado, regiao, ibge, gia e siafi)

## O fluxo no n8n (Lab — ViaCEP)
1. Manual Trigger — dispara o fluxo com um clique.
2. HTTP Request (GET) — chama a URL do ViaCEP e recebe o JSON com os dados do CEP.
3. Edit Fields — cria um campo novo "cidade" a partir do campo "localidade" da resposta, usando a expressão {{ $json.localidade }}, mantendo todos os campos originais.

## O que aprendi
- Uma API é um sistema conversando com outro: meu fluxo pede (request), a API responde (response) em JSON.
- Ler a resposta em modo JSON mostra os campos e os tipos de cada um (texto entre aspas, número sem aspas, true/false sem aspas).
- Com expressões, dá para transformar o dado que veio da API em campos novos dentro do meu fluxo.
