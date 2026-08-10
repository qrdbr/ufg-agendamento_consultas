# Agendamento de Consultas Médicas

## Descrição do projeto
Este projeto trata do desenvolvimento de um aplicativo móvel para agendamento de consultas médicas, com foco no atendimento de pacientes, no gerenciamento de agenda médica e na organização do fluxo de agendamento. O sistema deve contemplar funcionalidades de cadastro de usuários, consulta de disponibilidade, registro de consultas, validação de regras de negócio e integração com um sistema externo de prontuário, de forma a manter consistência entre os dados do paciente, a agenda médica e o registro clínico.

O contexto do projeto está em uma fase intermediária de desenvolvimento: parte das funcionalidades já foi entregue ou está em andamento, mas ainda há regras de negócio e fluxos críticos em ajuste com stakeholders. Isso gera necessidade de acompanhamento contínuo de mudanças de escopo e de reavaliação de prioridade, sobretudo no que se refere ao fluxo de agendamento e à integração com o sistema externo.

A execução do projeto é influenciada por restrições relevantes. A equipe de desenvolvimento conta com 4 desenvolvedores e 1 tester, o que limita a capacidade de validação e cobertura de testes em um cenário com regras de negócio ainda em evolução e integração externa crítica. Além disso, a documentação disponível da API externa é insuficiente e o sistema parceiro passou por mudanças recentes, elevando a dependência tecnológica e ampliando o risco de retrabalho, atraso e inconsistência no fluxo de dados.

## Objetivo do exercício
O objetivo deste exercício é registrar e organizar os principais riscos identificados no projeto, considerando o contexto de desenvolvimento intermediário, as mudanças de requisitos e a dependência crítica de uma integração externa.

## Organização do repositório
A estrutura do repositório foi organizada para manter a documentação do projeto em arquivos específicos, separados por contexto e finalidade.

```text
projeto-agendamento-consultas/
├── README.md                              # Documento central com contexto, objetivo e histórico do projeto.
├── riscos/                                # Diretório com a documentação de riscos.
│   ├── identificacao.md                   # Etapa 1 - identificação dos principais riscos.
│   ├── analise.md                         # Etapa 2 - análise qualitativa dos riscos.
│   └── respostas.md                       # Etapa 3 - definição das estratégias de resposta.
└── comunicacao/                           # Diretório com materiais de comunicação.
    └── status_stakeholders.md             # Etapa 4 - comunicação com stakeholders.
```

### Descrição detalhada
- `README.md`: arquivo principal com a visão geral do projeto, objetivo, organização do repositório, histórico das etapas e registro dos commits realizados.
- `riscos/identificacao.md`: reúne a lista inicial de riscos, com descrição breve, contexto de ocorrência e justificativa para inclusão no estudo.
- `riscos/analise.md`: apresenta a análise dos riscos e a qualificação de impacto, probabilidade e priorização.
- `riscos/respostas.md`: descreve as estratégias de resposta propostas para tratar, mitigar, transferir, aceitar ou monitorar os riscos.
- `comunicacao/status_stakeholders.md`: contém a síntese dos riscos e mensagens consolidadas para comunicação com os interessados.

## Histórico de etapas
- Etapa 1 - Identificação dos Riscos: concluída.
- Etapa 2 - Análise dos Riscos: concluída.
- Etapa 3 - Definição de Estratégia de Respostas: concluída.
- Etapa 4 - Comunicação para Stakeholders: concluída.
- Etapa 5 - Entrega da Atividade: concluída.

## Histórico evolutivos dos Commits realizados no github
- `9528373` (2026-08-10) - Criação estrutura projeto + Etapa 1
- `2e1ca29` (2026-08-10) - feat: Etapa 2 — Análise dos Riscos
- `eb7dc2d` (2026-08-10) - feat: Etapa 3 - Definição de Estratégias de Respostas
- `414fb43` (2026-08-10) - feat: Etapa 4 - Comunicação para Stakeholders
- `61b033c` (2026-08-10) - feat: Etapa 5 - Entrega da Atividade
