# Decisões — versão R2

**Registro:** 26/10/2026. **Base:** [análise do dashboard R2](https://github.com/fga-eps-mds/2026-2-AnatoQuizUp-Doc/blob/main/docs/dashboard-r2.md), [app Streamlit](https://2026-2-anatoquizup-doc.streamlit.app/) e [plano de custos v2.1](https://github.com/fga-eps-mds/2026-2-AnatoQuizUp-Doc/blob/main/docs/produto/plano-de-custos.md).

Decisões gerenciais tomadas a partir dos indicadores do dashboard R2 para orientar o planejamento da R3.

| # | Evidência do dashboard | Decisão gerencial | Acompanhamento |
| --- | --- | --- | --- |
| 1 | 27 das 33 issues da R2 foram fechadas na última sprint completa (19–25/10); a distribuição normalizada caiu de 29,2 para 24,2. | Distribuir as entregas ao longo de cada sprint: dividir itens grandes, limitar o trabalho simultâneo e revisar bloqueios no meio da semana. | Comparar os fechamentos semanais com as metas acumuladas do [planejamento de capacidade da R3](https://github.com/fga-eps-mds/2026-2-AnatoQuizUp-Doc/blob/main/docs/produto/roadmap.md#planejamento-de-capacidade) em cada review. |
| 2 | A série R1/R2 não tem story points, e o plano de custos não registra horas reais; burndown por pontos e CPI não podem ser calculados. | Estimar em story points os itens elegíveis da R3, congelar a baseline da sprint e registrar horas reais por integrante. | Revisar burndown e SPI no ZenHub; exibir CPI no dashboard somente quando o custo realizado (AC) for medido. |
| 3 | A Web é o único repositório com nota de segurança C na R2; o Quiz-Service passou de C para A. | Priorizar a triagem e a correção dos achados de segurança da Web no backlog da R3 antes de ampliar o escopo do frontend. | Vincular issues e PRs aos achados do SonarCloud e conferir a nota na próxima coleta semanal. |

## Uso crítico de IA na análise

- **Aceito:** comparar releases por repositório e combinar métricas normalizadas, sempre com fórmula e fonte visíveis.
- **Corrigido:** a primeira conclusão de queda na velocidade ignorava a última sprint completa; os 33 fechamentos de 28/09 a 25/10 foram recontados.
- **Rejeitado:** tratar as issues `bug` do repositório Doc como contagem de defeitos do produto.
- **Pendente de julgamento humano:** pesos dos índices, causas da concentração de fechamentos e limiares de qualidade.

## Pendências de governança

- [ ] Registrar a data de deliberação coletiva e os participantes.
- [ ] Designar responsável individual e prazo para cada decisão na planning da R3.
- [ ] Validar pesos e limiares dos índices com a equipe e o professor.
- [ ] Atualizar o resultado de cada ação ao longo da R3.