# Análise de Riscos

## 1. Análise estruturada dos riscos

### Risco: Instabilidade na integração com o sistema externo de prontuário
- Descrição: A integração com o sistema de prontuário pode falhar ou apresentar comportamento imprevisível em razão da falta de documentação clara da API e das mudanças recentes realizadas no sistema externo.
- Possíveis impactos no projeto: atraso na entrega, retrabalho no desenvolvimento, riscos para testes de integração, conflitos de coordenação com a área responsável pelo sistema externo e impacto direto no fluxo de agendamento.
- Fatores que influenciam a ocorrência: ausência de documentação clara da API, mudanças recentes no sistema externo, dependência crítica desta integração para a entrega e necessidade de sincronização com regras internas de negócio.
- Probabilidade (qualitativa): Alta
- Impacto (qualitativo): Alto
- Justificativa da classificação: A integração já apresenta instabilidade, é crítica para a entrega e depende de um serviço externo com evidências de mudança recente e falta de definição clara.

### Risco: Falta de documentação e definição de contrato da API externa
- Descrição: A ausência de documentação clara de API pode levar a interpretações divergentes sobre endpoints, payloads, regras e respostas esperadas.
- Possíveis impactos no projeto: atrasos na implementação, necessidade de revisão de código, falhas de comunicação entre a equipe técnica e o responsável do sistema externo, e risco de incompatibilidade funcional.
- Fatores que influenciam a ocorrência: indisponibilidade de documentação atualizada, mudanças recentes do sistema externo e dependência de troca de informações com um parceiro externo.
- Probabilidade (qualitativa): Alta
- Impacto (qualitativo): Alto
- Justificativa da classificação: Há indicação explícita de falta de documentação e de instabilidade no contexto da API; isso aumenta a chance de erro de integração e de revisão em trabalho já realizado.

### Risco: Alterações recentes no sistema externo e impacto na compatibilidade
- Descrição: O sistema externo pode ter evoluído em forma de regras, estrutura de dados ou comportamento, tornando implementações atuais incompatíveis com a operação real do prontuário.
- Possíveis impactos no projeto: necessidade de ajustes na integração, retrabalho em módulos já desenvolvidos, impactos na qualidade e em testes de aceitação.
- Fatores que influenciam a ocorrência: mudanças recentes, dependência direta com o sistema externo, ausência de alinhamento com contratos de comunicação externa e escopo ainda em desenvolvimento.
- Probabilidade (qualitativa): Média
- Impacto (qualitativo): Alto
- Justificativa da classificação: O risco é influenciado por elemento externo com mudanças recentes. A ocorrência pode ser moderada, mas o impacto pode ser forte se o sistema externo continuar a evoluir sem compatibilização.

### Risco: Alteração no fluxo de agendamento e novas regras de negócio
- Descrição: Stakeholders solicitaram alterações no fluxo de agendamento, com novas validações e regras de negócio, causando revisão de requisitos e comportamento esperado do sistema.
- Possíveis impactos no projeto: retrabalho em desenvolvimento, necessidade de revisão de backlog, impacto em cronograma e risco de inconsistência entre regras atuais e regras novas.
- Fatores que influenciam a ocorrência: mudanças de escopo em andamento, necessidade de validação com stakeholders e regras de negócio ainda sendo ajustadas.
- Probabilidade (qualitativa): Alta
- Impacto (qualitativo): Alto
- Justificativa da classificação: O contexto informa diretamente que houve solicitação de alterações em regras e validações, o que aumenta a chance de mudança contínua e impacto relevante sobre o produto em desenvolvimento.

### Risco: Replanejamento de tarefas em função de validações adicionais
- Descrição: Com novas regras de negócio, o projeto pode precisar reorganizar prioridades, reavaliar estimativas e redistribuir esforço entre funcionalidades em desenvolvimento.
- Possíveis impactos no projeto: prazo pressionado, replanejamento de atividades, aumento de esforço e impacto na coordenação entre desenvolvedores e tester.
- Fatores que influenciam a ocorrência: mudanças de escopo, regras complexas de validação, dependências do sistema externo e fluxo ainda em construção.
- Probabilidade (qualitativa): Média
- Impacto (qualitativo): Médio
- Justificativa da classificação: A probabilidade é vinculada a mudanças em curso, mas o impacto depende de quanto o retrofit de regras se espalha para módulos e entregas planejadas.

### Risco: Aumento da carga de trabalho da equipe
- Descrição: A equipe de desenvolvimento reportou aumento da carga de trabalho, com dificuldades para cumprir os prazos estimados originalmente.
- Possíveis impactos no projeto: impacto em qualidade, risco de atraso nos entregáveis, sobrecarga de desenvolvimento e necessidade de revisão de capacidade.
- Fatores que influenciam a ocorrência: necessidade de responder a mudanças de requisitos, problema de integração externa, quantidade de necessidades a serem desenvolvidas e estrutura de equipe com poucos recursos para validação.
- Probabilidade (qualitativa): Alta
- Impacto (qualitativo): Médio
- Justificativa da classificação: O contexto relata aumento de carga, o que é suficiente para indicar alta probabilidade de ocorrência; o impacto é moderado quando comparado ao alcance em relação ao prazo, mas ainda sensível à qualidade.

### Risco: Limite de capacidade para validação de qualidade com equipe reduzida
- Descrição: A equipe é composta por 4 desenvolvedores e 1 tester, o que pode vulnerabilizar a garantia de qualidade no cenário de múltiplos fluxos e dependências externas complexas.
- Possíveis impactos no projeto: redução de cobertura de testes, aumento de defeitos residuais, risco de retrabalho e dificuldade de validação do fluxo de agendamento.
- Fatores que influenciam a ocorrência: baixa relação entre número de tester e criação de regras/fluxos em desenvolvimento, mudanças frequentes no serviço externo e regras de negócio ainda em ajuste.
- Probabilidade (qualitativa): Média
- Impacto (qualitativo): Alto
- Justificativa da classificação: A disponibilidade de um único tester é um fator condicionante importante; a probabilidade é moderada, mas o impacto potencial sobre qualidade e entrega é alto.

### Risco: Comprometimento do cronograma e da data de entrega
- Descrição: O projeto está em fase intermediária e ainda depende de algo crítico, com mudanças de requisitos e integrações instáveis, o que pode afetar a data de entrega inicial.
- Possíveis impactos no projeto: atraso, revisão de prazos, desacoplamento do que foi planejado e necessidade de comunicação adicional com stakeholders.
- Fatores que influenciam a ocorrência: dependência crítica externa, mudanças de requisitos, sobrecarga na equipe e falta de clareza na documentação da API.
- Probabilidade (qualitativa): Média
- Impacto (qualitativo): Alto
- Justificativa da classificação: A ocorrência é impulsionada por fatores conhecidos no contexto. O impacto se configura como alto quando as entregas dependem da integração e das regras de negócio ainda em ajuste.

### Risco: Defasagem de comunicação com stakeholders e equipe técnica
- Descrição: Há necessidade de informar o andamento do projeto e compartilhar impactos de mudanças com stakeholders, mas o projeto enfrenta necessidades de alinhamento em diversas frentes.
- Possíveis impactos no projeto: má compreensão de prioridades, dificulta comunicação sobre ajustes, renúncia de decisões e atrasos na tomada de direção.
- Fatores que influenciam a ocorrência: mudanças recentes no prontuário, solicitações de stakeholders, dados insuficientes sobre integração externa e necessidade de ciclo de validação contínuo.
- Probabilidade (qualitativa): Média
- Impacto (qualitativo): Médio
- Justificativa da classificação: A comunicação é um fator de coordenação central, porém o risco de ocorrência depende de como as mudanças serão formalizadas e compartilhadas entre os envolvidos.

### Risco: Inconsistência de dados entre agendamento e prontuário
- Descrição: O fluxo de agendamento pode absorver validações e regras que ainda não estão completamente estabelecidas, gerando risco de inconsisência entre dados do paciente, agenda médica e prontuário externo.
- Possíveis impactos no projeto: falhas de negócio, dificuldades de integração, qualidade reduzida e retrabalho com dados.
- Fatores que influenciam a ocorrência: regras mutáveis, dependência de dados externos, integração crítica e necessidade de validação do fluxo.
- Probabilidade (qualitativa): Média
- Impacto (qualitativo): Alto
- Justificativa da classificação: A probabilidade é moderada porque o contexto indica que o fluxo está ainda sendo ajustado; o impacto é alto em função de dados críticos para consulta e prontuário.

## 2. Matriz Qualitativa de Riscos

| Probabilidade\Impacto | Baixo | Médio | Alto |
| ----------------------- | ----- | ----- | ---- |
| **Alta** | | | Instabilidade na integração com o sistema externo de prontuário; Falta de documentação e definição de contrato da API externa; Alteração no fluxo de agendamento e novas regras de negócio; Aumento da carga de trabalho da equipe |
| **Média** | | Replanejamento de tarefas em função de validações adicionais; Defasagem de comunicação com stakeholders e equipe técnica | Alterações recentes no sistema externo e impacto na compatibilidade; Limite de capacidade para validação de qualidade; Comprometimento do cronograma e da data de entrega; Inconsistência de dados entre agendamento e prontuário |
| **Baixa** | | | |

## 3. Observações finais
A qualificação acima foi ajustada com base apenas no contexto fornecido. Há incerteza em relação à documentação e ao impacto exato das mudanças recentes no sistema externo; por isso, a análise deve ser revisada quando as dependências externas forem mais bem conhecidas.
