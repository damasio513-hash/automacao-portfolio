# Revisão — Semana 1 (Dia 1 e Dia 2)

## O que aprendi
- Recriei o fluxo do Dia 1 de memória, sem olhar o original: Manual Trigger → Edit Fields (nome).
- Troquei o gatilho manual por Schedule Trigger e vi o fluxo rodar sozinho: duas execuções automáticas, 01:17 e 01:18, sem clicar em nada.
- Montei minha primeira decisão com o nó IF: prioridade = alta → RH urgente; prioridade = baixa → RH normal, e provei os dois caminhos com print.
- O Include Other Input Fields mantém os campos anteriores na saída em vez de apagar tudo.

## O que travou
- No IF, não sabia onde arrastar o campo prioridade — vai na primeira caixinha, o value1, antes do "is equal to".
- Executei o fluxo com Schedule Trigger antes de adicionar o campo origem — tive que voltar e completar o passo.
- Deixei o agendamento em 1 minuto para o teste; depois voltei para segundas às 9h e publiquei (confirmado em 01/12).

## O que repito na semana que vem
- Recriar de memória antes de olhar o original.
- Testar os dois caminhos de toda decisão (true e false) com print de cada um.
- Travei mais de 20 minutos num erro: anotar, mandar print e pular — não ficar no escuro.
- Próximo passo: Dia 3 — Lab ViaCEP, primeira chamada de API.
