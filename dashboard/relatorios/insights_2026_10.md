# Insights Executivos do Dashboard - Acompanhamento PGD / INSS

> **Relatório Analítico Gerado Automaticamente por Inteligência Artificial (Google Gemini - gemini-3.5-flash-lite)**  
> **Última Atualização:** 01/12/2026 às 20:44  
> *Diagnóstico executivo sintetizado de forma autônoma a partir dos microdados oficiais tratados do PGD/INSS.*

---

> **Nota Metodológica & Governança**: Este relatório consolida as informações extraídas diretamente da base de dados oficial no formato Parquet, processada sob rígidos padrões de segurança criptográfica (integridade garantida via assinatura HMAC-SHA256). O tratamento de dados pessoais e o monitoramento individualizado observam rigorosamente as diretrizes da Lei Geral de Proteção de Dados Pessoais (LGPD - Lei nº 13.709/2018), assegurando a anonimização de registros sensíveis e a conformidade com a governança de pessoas no âmbito do Instituto Nacional do Seguro Social (INSS).

## Resumo Rápido da Série Histórica
A análise da série histórica abrangendo 37 competências (outubro de 2023 a outubro de 2026) evidencia a maturidade operacional do Programa de Gestão e Desempenho (PGD) no INSS. Nesse período, foram acompanhados 22.217 servidores distintos, acumulando um volume total de 697,284 atos de designação, com uma média mensal consistente de 18.846 designações. O ecossistema institucional opera atualmente com 26 programas de gestão ativos, registrando uma média de 2,08 vínculos por servidor, com observância ao teto máximo de 12 vínculos por matrícula.

## Destaques da Última Competência (10/2026 vs. 09/2026)
A comparação entre a competência de outubro de 2026 e o mês imediatamente anterior (setembro de 2026) demonstra estabilidade no efetivo pactuado e variações pontuais na movimentação de pessoal:
- **Servidores Designados (Plano Ativo)**: 17.491 servidores, ante 17.524 no mês anterior (variação MoM de -0,19%).
- **Servidores Não Designados**: 4.683 servidores, comparados a 4.662 em setembro (variação MoM de +0,45%).
- **Servidores Desligados no Mês**: 43 desligamentos, frente a 35 no período anterior (variação MoM de +22,86%).
- **Modalidade de Trabalho**: O teletrabalho (somando remoto e semipresencial) abrange 9.287 servidores, representando 53,0% do efetivo pactuado (variação MoM de -0,19%). A modalidade presencial responde por 8.250 servidores (47,0%).

---

## Análise Detalhada dos 6 Eixos do Painel

### Eixo 1: Visão Geral da Série e Efetivo
![Visão Geral](../imagens/visao_geral_dashboard.png)
O panorama geral da série consolida a capacidade do INSS em absorver o modelo de gestão por resultados em larga escala. A proporção entre servidores designados e não designados permanece equilibrada, refletindo a flexibilidade necessária para a alocação de forças de trabalho entre as unidades descentralizadas e a direção central.

### Eixo 2: Distribuição por Modalidades de Trabalho
![Modalidades de Trabalho](../imagens/modalidades_dashboard.png)
A distribuição do efetivo na última competência revela uma divisão equilibrada entre o trabalho presencial e as modalidades à distância, assegurando a continuidade do atendimento ao cidadão sem prejuízo aos indicadores de produtividade.

| Modalidade | Designações no Mês | Proporção no Mês |
| :--- | :---: | :---: |
| **Presencial** | 8,266 | 47.1% |
| **Remoto** | 8,059 | 45.9% |
| **Semipresencial** | 1,233 | 7.0% |

### Eixos 3 e 4: Programas de Gestão e Duração Média
![Programas de Gestão](../imagens/programas_dashboard.png)
A análise dos programas de gestão evidencia a coexistência de iniciativas voltadas à governança de longo prazo e programas de alta capilaridade operacional. Os dados indicam que programas de controle e estruturação apresentam ciclos mais longos, enquanto as centrais de análise operam sob ciclos periódicos focados na entrega contínua.

| Sigla do Programa | Duração Média (Dias) | Perfil de Gestão |
| :--- | :---: | :--- |
| **PG-ACS** | **1101 dias** | Governança / Controle / Estratégico |
| **PG-DTI** | **911 dias** | Governança / Controle / Estratégico |
| **CES1** | **887 dias** | Governança / Controle / Estratégico |
| **ATEND_ACGREVE** | **870 dias** | Governança / Controle / Estratégico |
| **DIR_CENTRAL1** | **727 dias** | Operacional / Ciclos Periódicos |
| **CEAB1** | **702 dias** | Operacional / Ciclos Periódicos |

Adicionalmente, o volume de servidores alocados nos principais programas demonstra a concentração de esforços nas centrais de reconhecimento de direitos e nas superintendências regionais:

| Programa | Volume |
| :--- | :---: |
| **PROGRAMA DA CEAB I** | 6,685 servidores |
| **PROGRAMA DAS SUPERINTENDÊNCIAS - PGD** | 4,571 servidores |
| **PROGRAMA DAS UNIDADES DE ATENDIMENTO - PT 1800** | 3,111 servidores |
| **PROG. PRESENCIAL 6H + PONTUAÇÃO** | 1,952 servidores |
| **PROGRAMA DAS ÁREAS DA DIREÇÃO CENTRAL** | 1,015 servidores |

### Eixo 5: Concentração por Lotações
![Lotações](../imagens/lotacoes_dashboard.png)
As unidades organizacionais com maior volume de servidores vinculados ao PGD refletem as áreas estruturantes de suporte administrativo, gestão de pessoas e análise técnica de benefícios e demandas judiciais:

| Lotação | Volume |
| :--- | :---: |
| **COORDENACAO DE GESTAO DE ORCAMENTO, FINANCAS E LOGISTICA** | 749 servidores |
| **COORDENACAO DE GESTAO DE PESSOAS** | 746 servidores |
| **SECAO DE ANALISE DE RECONHECIMENTO DE DIREITOS** | 655 servidores |
| **SECAO DE ATENDIMENTO DE DEMANDAS JUDICIAIS** | 608 servidores |
| **SERVICO DE GERENCIAMENTO DE BENEFICIOS** | 551 servidores |

### Eixo 6: Linhas de Trabalho Prioritárias
![Linhas de Trabalho](../imagens/linhas_trabalho_dashboard.png)
O mapeamento das linhas de trabalho demonstra a capilaridade regional do INSS, com destaque para a Superintendência Regional Nordeste (SRNE) e a Superintendência Regional Sudeste I (SRSE1), evidenciando o direcionamento de força de trabalho para frentes de atendimento e centrais de análise de reconhecimento de direitos.

| Linha de Trabalho | Volume |
| :--- | :---: |
| **Linha de Trabalho - Unidades de Atendimento SRNE** | 1,863 servidores |
| **Central de Análise de Benefícios de Reconhecimento de Direitos SRNE** | 1,689 servidores |
| **Superintendência Regional Nordeste** | 1,649 servidores |
| **Linha de Trabalho - Unidades de Atendimento SRSE1** | 1,400 servidores |
| **Central de Análise de Benefícios de Reconhecimento de Direitos SRSE1** | 1,173 servidores |

---

## Auditoria de Vínculos & Conformidade LGPD
![Auditoria LGPD](../imagens/lgpd_dashboard.png)
O monitoramento de múltiplos vínculos por servidor é essencial para evitar sobrecarga operacional e garantir a aderência às normas do PGD. A tabela abaixo apresenta a listagem de servidores com maior histórico de designações no período, anonimizados conforme os critérios da Lei Geral de Proteção de Dados:

| Servidor (Código LGPD) | Total Designações | Designações / Mês | Meses Observados |
| :---: | :---: | :---: | :---: |
| `USR-AAD51E3A` | **12** | 0.33 | 36 |
| `USR-FFB5C436` | **12** | 0.34 | 35 |
| `USR-79379680` | **10** | 0.27 | 37 |
| `USR-A81A7AAA` | **9** | 0.26 | 34 |
| `USR-DDAE3965` | **9** | 0.25 | 36 |
| `USR-EE5D9946` | **9** | 0.26 | 34 |
| `USR-360E60E9` | **9** | 0.24 | 37 |
| `USR-40746377` | **8** | 0.23 | 35 |

---

## Recomendações Executivas para o Próximo Ciclo

Com base nos achados analíticos consolidados neste relatório, recomenda-se à alta gestão do INSS a adoção das seguintes diretrizes operacionais para o próximo ciclo:

1. **Monitoramento e Alinhamento de Múltiplos Vínculos**: Embora a média de vínculos por servidor permaneça controlada em 2,08, a identificação de matrículas com histórico recorrente de designações (conforme demonstrado na auditoria LGPD) requer auditoria preventiva pelas chefias imediatas para assegurar a exequibilidade das entregas pactuadas e evitar o esgotamento da capacidade laboral.
2. **Revisão de Planos nas Áreas de Maior Concentração**: As unidades de gestão de pessoas, orçamento e as centrais de reconhecimento de direitos (CEAB) concentram os maiores volumes de servidores. Recomenda-se a implementação de painéis de produtividade específicos para essas lotações, visando mitigar gargalos operacionais identificados nas variações mensais de desligamentos e designações.
3. **Equilíbrio entre Modalidades de Trabalho**: Mantida a proporção de 53% em teletrabalho e 47% em regime presencial, sugere-se a realização de estudos periódicos de impacto para correlacionar o índice de resolutividade de benefícios nas linhas de trabalho prioritárias (SRNE e SRSE1) com o formato de execução, garantindo a eficiência do atendimento ao cidadão.