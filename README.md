# 🤖 Portfólio de Automação — Guilherme Ferreira Damasio

Portfólio de automação em construção, com workflows em **n8n**, integrações via APIs e projetos em Python e SQL. O objetivo é documentar, com problema, solução, testes e evidências, o caminho até a primeira vaga CLT como Analista de Automação e IA Júnior.

> 🔗 Conecte-se comigo no [LinkedIn](https://www.linkedin.com/in/guilherme-ferreira-damasio-b3110514a/) para acompanhar os projetos.

---

## 🚀 Sobre este portfólio

Sou formado em Segurança da Informação (Faculdade das Américas, Rio de Janeiro) e estou em transição de carreira para Automação e IA. Minha experiência anterior é administrativa — Departamento Pessoal, controle de estoque e distribuição de benefícios na Natrio (08/2019–11/2021) — e é justamente esse conhecimento do processo manual por dentro que quero automatizar.

Este repositório demonstra, na prática:

- Automações de processos administrativos com n8n
- Integrações entre sistemas e APIs REST, JSON e webhooks
- Classificação com IA (LLM via API) com saída em JSON estruturado
- Scripts em Python e consultas SQL para dados e conciliação

Cada projeto inclui documentação, o workflow exportado em JSON e instruções para reproduzir. Nada aqui é apresentado como implantado em empresa real quando for simulação — simulação é rotulada como simulação.

---

## 📂 Estrutura

```text
automacao-portfolio/
├── workflows/                          # Workflows exportados (.json)
│   ├── central-solicitacoes/           # Projeto 1 — Central de Solicitações Administrativas
│   ├── triagem-chamados/               # Projeto 2 — Triagem Inteligente de Chamados
│   └── conciliacao-estoque/            # Projeto 3 — Conciliação Automatizada de Estoque
├── docs/                               # Diagramas e documentação
├── screenshots/                        # Prints dos workflows
└── README.md
```

> 💡 Cada pasta em `workflows/` contém o arquivo `.json`, um `README.md` com detalhes e prints do fluxo.

---

## 🛠 Projetos

| Projeto | Stack | Gatilho | Status |
| --- | --- | --- | --- |
| `central-solicitacoes` — Central de Solicitações Administrativas | n8n, APIs, JSON | Formulário / webhook | 🚧 Em construção |
| `triagem-chamados` — Triagem Inteligente de Chamados | n8n, Python, SQL, IA (LLM via API) | Webhook | 🚧 Em construção |
| `conciliacao-estoque` — Conciliação Automatizada de Estoque | Python, SQL, n8n | Manual / agendado | 🚧 Em construção |

**1. Central de Solicitações Administrativas** — recebimento, validação, classificação por prioridade e registro de solicitações (férias, atestados e outras), substituindo o controle manual por e-mail.

**2. Triagem Inteligente de Chamados** — classificação automática por categoria e prioridade, com IA sugerindo a classificação e revisão humana nos casos de baixa confiança.

**3. Conciliação Automatizada de Estoque** — comparação entre estoque físico (planilha) e estoque do sistema, gerando relatório de divergências por SKU. Conectado à minha experiência real com abastecimento de estoque.

---

## ⚡ Como executar

### Pré-requisitos

- n8n (self-hosted ou n8n Cloud)
- Contas/credenciais dos serviços integrados (quando o projeto usar)

### Importar

1. Clone este repositório
2. No editor n8n: **Menu → Importar workflow → Selecionar arquivo .json**
3. Configure as credenciais nos nós correspondentes
4. Ative e teste

---

## 🔐 Segurança & Boas Práticas

- ❌ Nenhuma credencial hardcoded — todas as secrets usam o gerenciador nativo do n8n
- ✅ Workflows revisados antes de commit (sem dados sensíveis)
- ✅ Simulações rotuladas como simulações

---

## 📬 Contato

- 💼 [LinkedIn](https://www.linkedin.com/in/guilherme-ferreira-damasio-b3110514a/)

---

## 📄 Licença

MIT — Livre para estudo e referência.
