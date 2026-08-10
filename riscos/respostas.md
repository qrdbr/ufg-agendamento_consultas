# Respostas aos Riscos

## 1. Estratégias de resposta possíveis

### i. Evitar
Evitar um risco significa alterar a forma como o projeto trabalha para reduzir a exposição ao cenário que gera o problema. No contexto do projeto, isso pode ocorrer quando a equipe deixar de depender de uma regra de negócio ou processo que ainda não esteja estabilizado, por exemplo, adiando alterações no fluxo de agendamento até que a regra seja validada com stakeholders. Também pode significar evitar a dependência de um fluxo de integração que ainda não tem contrato definido, transferindo parte do desenvolvimento para um ambiente de simulação ou reduzindo a entrega ponta-a-ponta para uma etapa controlada.

### ii. Mitigar
Mitigar um risco envolve reduzir sua probabilidade ou impacto por meio de ações específicas. Para a integração com prontuário, a mitigação pode incluir a revisão de endpoints, a elaboração de contrato mínimo de integração, a criação de testes com payloads controlados e a reprodução de cenários de falha com foco em interoperabilidade. Para mudanças de requisitos, a mitigação pode incluir revisão formal de impacto no backlog, validação de regras com stakeholders e rastreio de mudanças. Para a sobrecarga da equipe, a mitigação passa por ajuste de prioridades e distribuição de tarefas entre os 4 desenvolvedores com apoio do tester em validação crítica.

### iii. Transferir
Transferir um risco significa buscar que outra parte assuma responsabilidade ou repasse responsabilidade para infraestrutura, fornecedor, área externa ou processo de negócio. No contexto fornecido, isso pode ser aplicado à integração com o sistema externo, por meio de apoio do fornecedor ou da área responsável pelo prontuário para fornecer documentação, exemplos de uso e alinhamento de contrato técnico. Também pode ser entendido como priorizar validação e rastreio de negócios com uma área responsável, reduzindo o risco de implementação com regras ambíguas.

### iv. Aceitar
Aceitar um risco é uma decisão quando o risco é considerado baixo em impacto ou quando a organização conclui que o custo de mitigação supera a necessidade. No projeto, essa abordagem pode ser considerada apenas para incertezas de menor impacto, como ajustes secundários de comunicação interna, ou para itens que dependam de decisões futuras e ainda não têm contexto suficiente para justificar ação mais intensa. A aceitação deve ser explícita e acompanhada de monitoramento.

## 2. Considerações sobre aplicação das estratégias

### Risco: Instabilidade na integração com o sistema externo de prontuário
- Estratégia proposta: Mitigar e transferir.
- Justificativa da escolha: A instabilidade está vinculada a uma dependência externa crítica, com ausência de documentação e mudança recente no sistema. Mitigar é importante para reduzir o impacto na solução. Transferir é adequado na medida em que a área responsável pelo prontuário possa fornecer apoio técnico e validação documental.
- Possíveis ações associadas: registrar contrato mínimo da API, solicitar documentação atualizada, criar cenários de teste com respostas esperadas e planejar testes de integração com regras de degradação conhecidas.

### Risco: Falta de documentação e definição de contrato da API externa
- Estratégia proposta: Mitigar.
- Justificativa da escolha: A falta de documentação é um fator de risco diretamente ajustável com ações de coleta, registro e formalização de entendimento.
- Possíveis ações associadas: checklist de documentação mínima, levantamento de endpoints, exemplos de payload, e definição de interface com apoio da área responsável pelo sistema externo.

### Risco: Alteração no fluxo de agendamento e novas regras de negócio
- Estratégia proposta: Mitigar e evitar.
- Justificativa da escolha: A mudança de requisitos pode ser tratada com mitigação quando há possibilidade de análise de impacto e priorização. Evitar pode ser aplicado quando a recomendação é postergar regras muito novas que ainda não estejam consolidadas.
- Possíveis ações associadas: revisão de regras com stakeholders, controles de dependência em backlog, validação de impacto em cada módulo e rastreio de regras conflitantes.

### Risco: Aumento da carga de trabalho da equipe
- Estratégia proposta: Mitigar.
- Justificativa da escolha: O risco é interno, com origem em desenvolvimento em paralelo e integrações críticas. A mitigação é a estratégia mais adequada porque a equipe tem capacidade de refletir e redistribuir trabalho.
- Possíveis ações associadas: revisão de cronograma, replanejamento de prioridades, distribuição de tarefas entre 4 desenvolvedores e apoio de teste em casos críticos.

### Risco: Limite de capacidade para validação de qualidade
- Estratégia proposta: Mitigar.
- Justificativa da escolha: O risco está associado ao número de recursos para teste e à complexidade do sistema em desenvolvimento. A mitigação exige foco em cenários críticos e o planejamento de validações de maior valor.
- Possíveis ações associadas: priorizar testes de integração e regressão, revisar critérios de aceitação e liberar tempo de teste para fluxos com maior impacto.

### Risco: Comprometimento do cronograma e da data de entrega
- Estratégia proposta: Mitigar.
- Justificativa da escolha: O aspecto de prazo é tratável com revisão de esforço e priorização. O projeto já está em fase intermediária, portanto, a mitigação depende de monitoramento real de execução.
- Possíveis ações associadas: revisão de estimativas, identificação de objetivos críticos e reorganização das entregas conforme prioridade e dependência.

## 3. Observações gerais
- Limitações das sugestões apresentadas: as estratégias de resposta são exploratórias e qualitativas, porque o contexto fornecido não apresenta dados de tempo, capacidade real nem histórico de falhas da API externa.
- Dependência de contexto adicional para tomada de decisão: é necessário confirmar com stakeholders e com a área do sistema externo quais regras de negócio serão efetivamente adotadas e qual documentação técnica está disponível.
- Pontos que exigem validação com stakeholders: novas regras do fluxo de agendamento, impacto de prazos, critérios de aceitação e definição de suporte da integração externa.
- Conclusão: para uma unidade de projeto em desenvolvimento com dependência crítica externa, as estratégias mais adequadas tendem a ser mitigação e transferência parcial de risco para o suporte externo, enquanto a aceitação deve permanecer restrita a riscos de impacto claramente secundário e com validação de contexto.
