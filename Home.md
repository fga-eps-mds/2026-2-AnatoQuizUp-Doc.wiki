# Dashboard R2 — decisões gerenciais

**Registro:** 26/10/2026. **Base:** [análise do dashboard no PR #112](https://github.com/fga-eps-mds/2026-2-AnatoQuizUp-Doc/pull/112) e [plano de custos v2.1](https://github.com/fga-eps-mds/2026-2-AnatoQuizUp-Doc/blob/main/docs/produto/plano-de-custos.md).

As decisões abaixo foram registradas como diretrizes de planejamento da R3 com base nos indicadores. A equipe ainda precisa anotar a deliberação coletiva, o responsável individual e a data de conclusão de cada ação; este registro não afirma que houve uma ata ou aprovação do professor.

## 1. Distribuir as entregas durante a sprint

**Evidência:** nas quatro sprints completas da R2 (28/09–25/10), 33 issues foram fechadas, média de 8,25 por semana. A última sprint completa (19–25/10) concentrou 27/33 fechamentos. A semana de 20–26/10 contém 26 fechamentos, mas inclui o dia 26/10, que era parcial na coleta.

**Decisão:** dividir itens grandes, limitar o trabalho simultâneo e fazer uma revisão de bloqueios no meio de cada sprint da R3 para evitar acúmulo de fechamentos no último dia.

**Acompanhamento:** conferir fechamentos por semana no dashboard e discutir desvios na review/retrospectiva. **Responsável individual e prazo:** a designar na planning da R3.

## 2. Estimar histórias e medir custo realizado

**Evidência:** a série R1/R2 contém contagem de issues, sem story points; o plano de custos v2.1 não registra horas reais por integrante. O burndown por pontos e o CPI não podem ser calculados com esses dados. CPI depende de AC medido, não apenas de story points.

**Decisão:** estimar em story points os itens elegíveis da R3, congelar a baseline da sprint e registrar horas reais por integrante. Exibir CPI somente quando o custo realizado estiver disponível.

**Acompanhamento:** revisar burndown e SPI em pontos no ZenHub e comparar AC ao EV no dashboard após a medição. **Responsável individual e prazo:** a designar na planning da R3.

## 3. Priorizar a segurança do Web

**Evidência:** o Web é o único repositório com nota de segurança C na comparação R2; o Quiz-Service passou de C para A.

**Decisão:** priorizar a triagem e a correção dos achados de segurança do Web no backlog da R3 antes de ampliar o escopo do frontend.

**Acompanhamento:** vincular issues e PRs aos achados do SonarCloud e conferir a nota na próxima coleta. **Responsável individual e prazo:** a designar na planning da R3.

## Pendências de governança

- [ ] Registrar a data de deliberação coletiva e os participantes.
- [ ] Designar responsável individual e prazo para cada decisão.
- [ ] Validar os pesos e limiares dos índices com equipe e professor.
- [ ] Atualizar o resultado de cada ação ao longo da R3.