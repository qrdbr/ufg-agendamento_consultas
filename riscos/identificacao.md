# Identificação de Riscos

## 1. Lista de riscos identificados

### 1. Risco: Instabilidade na integração com o sistema externo de prontuário
- Descrição: A integração com o sistema de prontuário pode falhar ou apresentar comportamento imprevisível em razão da falta de documentação clara da API e das mudanças recentes realizadas no sistema externo.
- Contexto de ocorrência: A integração é crítica para a entrega do projeto e já apresenta instabilidade, o que pode impactar o fluxo de agendamento e os testes de integração.

### 2. Risco: Falta de documentação e definição de contrato de interface da API externa
- Descrição: A ausência de documentação clara de API aumenta a probabilidade de interpretação errada de regras, campos, respostas e limites de integração.
- Contexto de ocorrência: A API externa mudou recentemente e a equipe ainda não dispõe de uma referência consistente para garantir compatibilidade funcional e de integração.

### 3. Risco: Mudanças recentes no sistema externo impactando compatibilidade
- Descrição: Alterações no sistema externo podem tornar implementações já realizadas incompatíveis com as novas regras de troca de dados ou com os formatos adotados pela interface.
- Contexto de ocorrência: O contexto informa que existem mudanças recentes no sistema externo e que essa dependência é crítica para a entrega.

### 4. Risco: Requisitos de negócio ainda em evolução
- Descrição: Alterações nos requisitos relacionados ao fluxo de agendamento, com novas validações e regras de negócio, podem gerar retrabalho e comprometer a conformidade com o que já foi implementado.
- Contexto de ocorrência: Stakeholders solicitaram mudanças no fluxo de agendamento, com impacto direto em regras de validação, regras de negócio e comportamento do aplicativo.

### 5. Risco: Necessidade de replanejamento após inclusão de novas regras no fluxo de agendamento
- Descrição: Novas regras de negócio podem exigir revisão de tarefas em andamento, reorganização de prioridades e redistribuição de esforço entre a equipe.
- Contexto de ocorrência: A mudança no fluxo de agendamento indica que a rotina de cadastro, validação e agendamento precisa ser reavaliada conforme as solicitações dos stakeholders.

### 6. Risco: Aumento da carga de trabalho da equipe
- Descrição: A equipe de desenvolvimento relatou aumento da carga de trabalho, com dificuldades para cumprir os prazos iniciais estimados, o que pode afetar a produtividade e a qualidade do produto.
- Contexto de ocorrência: O projeto está em fase intermediária, com parte das funcionalidades implementadas e outras ainda em progresso; a necessidade de revisão de requisitos e suporte à integração externa aumenta a pressão sobre a equipe.

### 7. Risco: Limite de capacidade de validação com poucos recursos de teste
- Descrição: A estrutura atual da equipe, composta por 4 desenvolvedores e 1 tester, pode limitar a capacidade de validação e cobertura de testes, principalmente em cenário de requisitos mutáveis e dependências externas instáveis.
- Contexto de ocorrência: O tester é responsável por validar um conjunto de funcionalidades que já inclui integração crítica, regras de negócio e fluxos de uso com mudanças frequentes.

### 8. Risco: Comprometimento do cronograma de entrega
- Descrição: A combinação de integração crítica, mudanças de requisitos e suporte técnico adicional pode gerar atrasos no cronograma inicial.
- Contexto de ocorrência: O projeto tem parte do desenvolvimento concluída, mas ainda há pendências críticas e novas demandas que podem influenciar a data de entrega.

### 9. Risco: Impacto em qualidade e aceitação de funcionalidades
- Descrição: Se o fluxo de agendamento e as regras de validação forem alterados sem pronta análise de impacto, pode ocorrer inconsistência entre a implementação e as expectativas de stakeholders.
- Contexto de ocorrência: Mudanças solicitadas por stakeholders podem rever critérios de aceitação, comportamento do aplicativo e a forma como os usuários realizam o agendamento.

### 10. Risco: Defasagem na comunicação entre stakeholders, equipe técnica e sistema externo
- Descrição: A falta de comunicação formal sobre mudanças, dependências e critérios de implementação pode criar divergência de entendimento e atrapalhar a alinhamento do projeto.
- Contexto de ocorrência: O contexto menciona instabilidade da integração e solicitações de requisitos em andamento, o que exige maior alinhamento com stakeholders e com a área responsável pelo sistema externo.

### 11. Risco: Risco de inconsistência de dados no fluxo de agendamento
- Descrição: Com novas validações e regras de negócio, há risco de inconsistência entre dados de consulta, disponibilidade médica, usuários e registros enviados ao sistema externo.
- Contexto de ocorrência: O fluxo de agendamento pode absorver mudanças de validação e exigir compatibilidade com o prontuário, sendo necessário manter consistência em toda a cadeia de dados.

### 12. Risco: Dependência crítica para a entrega do projeto sem mitigação de contingência
- Descrição: A integração com o prontuário é essencial para a entrega, mas ainda não há evidência de estabilidade suficiente para que a dependência externa seja tratada como completamente controlada.
- Contexto de ocorrência: O projeto depende de uma interface externa que foi indicada como crítica e apresenta sinais de instabilidade e mudança recente.
