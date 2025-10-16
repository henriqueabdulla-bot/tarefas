# Como Configurar o AirTable

## Passo 1: Acessar sua Base do AirTable

Acesse: https://airtable.com/appDczzo6CFzsvtHk

## Passo 2: Criar a Tabela "Tarefas"

Na sua base do AirTable, você precisa criar uma tabela chamada **exatamente** "Tarefas" (com T maiúsculo).

## Passo 3: Configurar os Campos

A tabela precisa ter os seguintes campos:

| Nome do Campo | Tipo de Campo | Configuração |
|---------------|---------------|--------------|
| `titulo` | Single line text | Campo obrigatório |
| `descricao` | Long text | Campo obrigatório |
| `status` | Single select | Opções: "pendente", "em_progresso", "concluida" |
| `criadoEm` | Date | Formato: ISO (ex: 2025-10-16) - Opcional |

### Configuração do Campo "status" (Single Select)

Crie as seguintes opções no campo Single Select:
- `pendente` (cor laranja/amarelo)
- `em_progresso` (cor azul)
- `concluida` (cor verde)

## Passo 4: Credenciais já Configuradas ✅

As credenciais já estão configuradas no Replit:
- **AIRTABLE_API_KEY**: patA2l5SXHJ12ONQw.de037568e9aa5491a5bdb708eac7521c131f9942f58ca855ff7bc52c12a7e212
- **AIRTABLE_BASE_ID**: appDczzo6CFzsvtHk

## Passo 5: Testar a Aplicação

Após criar a tabela com os campos corretos:
1. Acesse a aplicação
2. Crie uma nova tarefa usando o formulário
3. Verifique se ela aparece no AirTable
4. Teste editar e deletar tarefas

## Estrutura da Tabela no AirTable

```
Tarefas
├── titulo (Single line text)
├── descricao (Long text)  
├── status (Single select: pendente | em_progresso | concluida)
└── criadoEm (Date - opcional)
```

## Troubleshooting

**Erro 500 ao buscar tarefas:**
- Verifique se a tabela "Tarefas" existe (nome exato com T maiúsculo)
- Verifique se os campos titulo, descricao e status existem
- Verifique se o campo status é do tipo Single Select

**Erro ao criar tarefa:**
- Verifique se todos os campos obrigatórios existem
- Verifique se o campo status tem as opções corretas

## API Endpoints Disponíveis

- `POST /api/tarefas` - Criar nova tarefa
- `GET /api/tarefas` - Listar todas as tarefas
- `GET /api/tarefas/:id` - Buscar tarefa por ID
- `PUT /api/tarefas/:id` - Atualizar tarefa completa
- `PATCH /api/tarefas/:id` - Atualização parcial
- `DELETE /api/tarefas/:id` - Deletar tarefa
