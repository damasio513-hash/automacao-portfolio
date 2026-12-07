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

[Uploading Semana 1 — Central simples.json…]()
{
  "name": "Semana 1 — Central simples.",
  "nodes": [
    {
      "parameters": {
        "path": "solicitacao",
        "options": {}
      },
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2.2,
      "position": [
        0,
        0
      ],
      "id": "cb54e62d-7c47-434a-bd92-e9c2d99c3d14",
      "name": "Receber",
      "webhookId": "b9490851-a2ee-4efd-818c-a86466dc6def"
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "dcfec4f3-6f7f-4a92-98c9-3ad66cc3c2d0",
              "name": "nome",
              "value": "={{ $json.query.nome }}",
              "type": "string"
            },
            {
              "id": "375c6907-0e74-4b20-8b5a-a90e94e63a9b",
              "name": "tipo",
              "value": "={{ $json.query.tipo }}",
              "type": "string"
            },
            {
              "id": "5cc04115-b740-4a1c-87fb-c7990a1412a8",
              "name": "=prioridade",
              "value": "={{ $json.query.prioridade }}",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.5,
      "position": [
        224,
        0
      ],
      "id": "26c66bac-f582-4901-acd1-3320247dbfaa",
      "name": "Extrair dados"
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "190b4d87-5c43-4a40-b38d-d85eda80a3e9",
              "name": "status",
              "value": "recebido",
              "type": "string"
            }
          ]
        },
        "includeOtherFields": true,
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.5,
      "position": [
        448,
        0
      ],
      "id": "a3334c89-714d-41e6-b335-c940ba996368",
      "name": "Criar status"
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 4
          },
          "conditions": [
            {
              "id": "0a3d99be-d336-4cce-9760-d6d0cdb09890",
              "leftValue": "={{ $json.prioridade }}",
              "rightValue": "alta",
              "operator": {
                "type": "string",
                "operation": "equals",
                "name": "filter.operator.equals"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      },
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.4,
      "position": [
        1184,
        48
      ],
      "id": "a0c3bead-0644-4723-8c8b-afea4f1a99fc",
      "name": "É urgente?"
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "8762ce63-2843-40a2-9196-965bd05c19b0",
              "name": "status",
              "value": "urgente — avisar gestor",
              "type": "string"
            }
          ]
        },
        "includeOtherFields": true,
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.5,
      "position": [
        1392,
        -80
      ],
      "id": "308f5222-ae66-43d9-8317-128df82332e8",
      "name": "Urgente — avisar gestor"
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "2499946d-6931-41c8-8ebb-44fd0d1b34cf",
              "name": "status",
              "value": "fila normal",
              "type": "string"
            }
          ]
        },
        "includeOtherFields": true,
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.5,
      "position": [
        1392,
        112
      ],
      "id": "62384546-4544-4efe-9bdf-c3aa9f04626e",
      "name": "Fila normal"
    },
    {
      "parameters": {
        "rules": {
          "values": [
            {
              "conditions": {
                "options": {
                  "caseSensitive": true,
                  "leftValue": "",
                  "typeValidation": "strict",
                  "version": 4
                },
                "conditions": [
                  {
                    "leftValue": "={{ $json.tipo }}",
                    "rightValue": "ferias",
                    "operator": {
                      "type": "string",
                      "operation": "equals"
                    },
                    "id": "1e0bcb39-ac83-4173-8aa2-afdc5dc0b655"
                  }
                ],
                "combinator": "and"
              },
              "renameOutput": true,
              "outputKey": "ferias"
            },
            {
              "conditions": {
                "options": {
                  "caseSensitive": true,
                  "leftValue": "",
                  "typeValidation": "strict",
                  "version": 4
                },
                "conditions": [
                  {
                    "id": "1ea60e3b-77a3-48ae-8ff2-3181abe7ced8",
                    "leftValue": "={{ $json.tipo }}",
                    "rightValue": "atestado",
                    "operator": {
                      "type": "string",
                      "operation": "equals",
                      "name": "filter.operator.equals"
                    }
                  }
                ],
                "combinator": "and"
              },
              "renameOutput": true,
              "outputKey": "atestado"
            }
          ]
        },
        "options": {
          "fallbackOutput": "extra"
        }
      },
      "type": "n8n-nodes-base.switch",
      "typeVersion": 3.5,
      "position": [
        624,
        0
      ],
      "id": "e21ef01f-cde3-4a7c-8531-f448d9b6a834",
      "name": "Switch"
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "b1172d29-a748-4095-866b-4049ec743464",
              "name": "setor_responsavel",
              "value": "Triagem manual",
              "type": "string"
            }
          ]
        },
        "includeOtherFields": true,
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.5,
      "position": [
        864,
        192
      ],
      "id": "2067d014-9e69-4ff4-8595-4e3315d2384f",
      "name": "Setor Triagem manual"
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "8c5b61e6-ae2f-478b-bca9-6bf44abd1908",
              "name": "setor_responsavel",
              "value": "Departamento Pessoal",
              "type": "string"
            }
          ]
        },
        "includeOtherFields": true,
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.5,
      "position": [
        848,
        0
      ],
      "id": "539c9bd6-b980-4eba-ac23-e3f6c5c272a6",
      "name": "Setor DP (atestado)"
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "c63c769f-0789-4d64-85b0-4abf1de0dcbb",
              "name": "setor_responsavel",
              "value": "Departamento Pessoal",
              "type": "string"
            }
          ]
        },
        "includeOtherFields": true,
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.5,
      "position": [
        848,
        -160
      ],
      "id": "ffb53bc6-126f-42f6-946a-2f2bffa35755",
      "name": "Setor DP (férias)"
    }
  ],
  "pinData": {},
  "connections": {
    "Receber": {
      "main": [
        [
          {
            "node": "Extrair dados",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Extrair dados": {
      "main": [
        [
          {
            "node": "Criar status",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Criar status": {
      "main": [
        [
          {
            "node": "Switch",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "É urgente?": {
      "main": [
        [
          {
            "node": "Urgente — avisar gestor",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Fila normal",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Switch": {
      "main": [
        [
          {
            "node": "Setor DP (férias)",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Setor DP (atestado)",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Setor Triagem manual",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Setor Triagem manual": {
      "main": [
        [
          {
            "node": "É urgente?",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Setor DP (atestado)": {
      "main": [
        [
          {
            "node": "É urgente?",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Setor DP (férias)": {
      "main": [
        [
          {
            "node": "É urgente?",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1",
    "binaryMode": "separate"
  },
  "versionId": "0ffac41f-c520-401c-b1fa-edec4518a77d",
  "meta": {
    "instanceId": "87e103764c8cc97ebdf81d6cd59c41341acae540ed5fea8862039ea79ed41a1a"
  },
  "nodeGroups": [],
  "id": "WHHo7Q6EA0zETmYg",
  "tags": []
}
