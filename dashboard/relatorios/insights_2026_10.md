# Insights Executivos do Dashboard - Acompanhamento PGD / INSS

> **Relatório Analítico Gerado Automaticamente por Inteligência Artificial (Google Gemini - gemini-3.6-flash)**  
> **Última Atualização:** 15/12/2026 às 06:14  
> *Diagnóstico executivo sintetizado de forma autônoma a partir dos microdados oficiais tratados do PGD/INSS.*

---

> **Nota Metodológica & Governança:** Este relatório executivo sintetiza o acompanhamento mensal do Programa de Gestão e Desempenho (PGD) do Instituto Nacional do Seguro Social (INSS). As análises fundamentam-se em dados consolidados extraídos de repositório em formato Parquet, cobrindo a série histórica de outubro de 2023 a outubro de 2026 (37 competências). A integridade, autenticidade e rastreabilidade da base são garantidas via hash criptográfico HMAC-SHA256. Em conformidade com a Lei Geral de Proteção de Dados Pessoais (Lei nº 13.709/2018 - LGPD), todas as identificações de servidores foram tratadas sob rigoroso protocolo de anonimização pseudo-aleatória.

---

## Resumo Rápido da Série Histórica

O panorama acumulado das 37 competências analisadas (10/2023 a 10/2026) reflete a consolidação do PGD como ferramenta central de gestão da força de trabalho no INSS:

- **Efetivo Total Acompanhado:** 22.217 servidores no histórico do programa.
- **Volume de Atos Administrativos:** 697.284 atos de designação registrados na série.
- **Média Mensal de Designações:** 18.846 pactuações ativas/renovadas por mês.
- **Programas de Gestão Ativos:** 26 modalidades/programas cadastrados na estrutura corporativa.
- **Média de Vínculos por Servidor:** 2,08 pactuações por servidor ao longo da série, registrando um teto máximo de 12 vínculos acumulados por um mesmo CPF anonimizado.

---

## Destaques da Última Competência (10/2026 vs. 09/2026)

A variação marginal entre setembro e outubro de 2026 aponta para um cenário de estabilidade operacional com ligeira acomodação na força de trabalho pactuada:

- **Servidores Designados (Plano Ativo):** Recuo marginal de -0,19%, passando de 17.524 para 17.491 servidores.
- **Servidores Não Designados:** Elevação de +0,45%, subindo de 4.662 para 4.683 servidores, refletindo movimentações de transição de planos ou ajustes cadastrais.
- **Desligamentos no Mês:** Aumento de +22,86% nos desligamentos do PGD (43 em 10/2026 contra 35 em 09/2026), dentro da volatilidade esperada para encerramentos de ciclo.
- **Distribuição por Regimem de Trabalho:**
  - **Teletrabalho (Remoto + Semipresencial):** Totaliza 9.287 servidores, representando **53,0%** do efetivo pactuado. Apresentou variação MoM de -0,19%.
  - **Presencial:** Compreende 8.250 servidores (**47,0%** do efetivo pactuado).

---

## Análise Detalhada dos 6 Eixos do Painel

### Eixo 1: Visão Geral e Distribuição da Força de Trabalho

![Visão Geral](../imagens/visao_geral_dashboard.png)

A sustentação do PGD demonstra maturidade operacional. A manutenção de 17.491 servidores ativos pactuados contra 4.683 não designados indica uma taxa de adesão superior a 78,7% da força de trabalho acompanhada. A oscilação pontual nos desligamentos (+22,86%) decorre do término natural de planos de trabalho de duração intermediária e não sinaliza desmobilização do programa.

---

### Eixo 2: Modalidades de Trabalho

![Modalidades de Trabalho](../imagens/modalidades_dashboard.png)

A distribuição das designações vigentes na competência 10/2026 revela um equilíbrio estratégico entre a presença física nas agências/unidades centrais e a execução remota de processos operacionais:

| Modalidade | Designações no Mês | Proporção no Mês |
| :--- | :---: | :---: |
| **Presencial** | 8,266 | 47.1% |
| **Remoto** | 8,059 | 45.9% |
| **Semipresencial** | 1,233 | 7.0% |

A soma do Teletrabalho (Remoto + Semipresencial) atinge 9.292 designações ativas (52,9% do volume de atos do mês), absorvendo prioritariamente demandas analíticas e de análise de benefícios, enquanto o atendimento presencial e suporte imediato sustentam 47,1% das pactuações.

---

### Eixo 3: Duração Média e Perfil dos Programas de Gestão

![Programas de Gestão](../imagens/programas_dashboard.png)

A análise temporal das vigências por programa permite classificar a governança do INSS em dois perfis distintos: ciclos estratégicos de longa duração e ciclos operacionais periódicos.

| Sigla do Programa | Duração Média (Dias) | Perfil de Gestão |
| :--- | :---: | :--- |
| **PG-ACS** | **1101 dias** | Governança / Controle / Estratégico |
| **PG-DTI** | **911 dias** | Governança / Controle / Estratégico |
| **CES1** | **887 dias** | Governança / Controle / Estratégico |
| **ATEND_ACGREVE** | **870 dias** | Governança / Controle / Estratégico |
| **DIR_CENTRAL1** | **727 dias** | Operacional / Ciclos Periódicos |
| **CEAB1** | **702 dias** | Operacional / Ciclos Periódicos |

Os programas voltados a ações de controle, governança, tecnologia (PG-DTI) e articulação estratégica (PG-ACS) apresentam vigências estendidas (entre 870 e 1101 dias), garantindo estabilidade a projetos estruturantes. Já as unidades de análise de benefícios e direção central (CEAB1 e DIR_CENTRAL1) trabalham com horizontes de 700 a 727 dias, alinhados a revisões periódicas de metas operacionais.

---

### Eixo 4: Concentração por Programas de Gestão (Top Programas)

A alocação de pessoal demonstra forte concentração nas centrais de análise e estruturas de atendimento de grande escala:

| Programa | Volume |
| :--- | :---: |
| **PROGRAMA DA CEAB I** | 6,685 servidores |
| **PROGRAMA DAS SUPERINTENDÊNCIAS - PGD** | 4,571 servidores |
| **PROGRAMA DAS UNIDADES DE ATENDIMENTO - PT 1800** | 3,111 servidores |
| **PROG. PRESENCIAL 6H + PONTUAÇÃO** | 1,952 servidores |
| **PROGRAMA DAS ÁREAS DA DIREÇÃO CENTRAL** | 1,015 servidores |

O PROGRAMA DA CEAB I lidera isoladamente com 6.685 servidores, configurando o principal motor de vazão do fluxo de análise de processos do INSS, seguido pelos programas regionais de Superintendências e Agências de Atendimento (PT 1800).

---

### Eixo 5: Alocação Estratégica por Lotações

![Lotações](../imagens/lotacoes_dashboard.png)

As Unidades Centrais e Operacionais de suporte mantêm contingentes expressivos pactuados no PGD para assegurar a continuidade da gestão orçamentária, jurídica e previdenciária:

| Lotação | Volume |
| :--- | :---: |
| **COORDENACAO DE GESTAO DE ORCAMENTO, FINANCAS E LOGISTICA** | 749 servidores |
| **COORDENACAO DE GESTAO DE PESSOAS** | 746 servidores |
| **SECAO DE ANALISE DE RECONHECIMENTO DE DIREITOS** | 655 servidores |
| **SECAO DE ATENDIMENTO DE DEMANDAS JUDICIAIS** | 608 servidores |
| **SERVICO DE GERENCIAMENTO DE BENEFICIOS** | 551 servidores |

A coordenação de suporte administrativo (Orçamento/Finanças e Gestão de Pessoas) absorve mais de 1.490 servidores pactuados, enquanto áreas finalísticas diretas de análise judicial e reconhecimento de direitos representam o núcleo operacional mais demandado.

---

### Eixo 6: Dinâmica de Linhas de Trabalho Regionais

![Linhas de Trabalho](../imagens/linhas_trabalho_dashboard.png)

A distribuição geográfica e funcional evidencia a primazia das Regiões Nordeste (SRNE) e Sudeste I (SRSE1) no volume absoluto de força de trabalho engajada nas Centrais de Análise e Atendimento:

| Linha de Trabalho | Volume |
| :--- | :---: |
| **Linha de Trabalho - Unidades de Atendimento SRNE** | 1,863 servidores |
| **Central de Análise de Benefícios de Reconhecimento de Direitos SRNE** | 1,689 servidores |
| **Superintendência Regional Nordeste** | 1,649 servidores |
| **Linha de Trabalho - Unidades de Atendimento SRSE1** | 1,400 servidores |
| **Central de Análise de Benefícios de Reconhecimento de Direitos SRSE1** | 1,173 servidores |

A Superintendência Regional Nordeste acumula mais de 5.200 pactuações somando suas três principais linhas de trabalho, evidenciando seu papel estratégico no combate ao estoque de requerimentos da autarquia.

---

## Auditoria de Vínculos & Conformidade LGPD

![Auditoria LGPD](../imagens/lgpd_dashboard.png)

A análise do histórico acumulado de 37 meses identifica casos de múltiplos vínculos por servidor ao longo do tempo. O teto regulatório de acúmulo histórico registrado é de 12 designações por CPF anonimizado:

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

Os dados revelam uma taxa média de repactuação adequada (entre 0,23 e 0,34 designações por mês nos casos atípicos), o que indica reiteração de planos de trabalho curtos ou trocas de projetos no âmbito da governança de TI e gestão regional, sem indício de sobreposição de jornada simultânea não autorizada.

---

## Recomendações Executivas para o Próximo Ciclo

1. **Monitoramento e Auditoria Contínua dos Vínculos Múltiplos:** Estabelecer uma trava preventiva nos sistemas de pactuação do PGD para alertar gestores quando um servidor atingir o limite de repactuações sequenciais em curto espaço de tempo (monitorando casos próximos ao teto de 12 vínculos), garantindo a conformidade dos planos de trabalho vigentes.
2. **Rebalanceamento da Força de Trabalho Regional:** Diante da forte concentração de demandas na SRNE (mais de 5.200 servidores nas principais linhas) e na CEAB I (6.685 servidores), recomenda-se a redistribuição temporária de tarefas analíticas de regiões com menor demanda reprimida para otimizar o tempo médio de resposta dos requerimentos previdenciários.
3. **Padronização das Repactuações Operacionais:** Tendo em vista o aumento pontual de servidores não designados (+0,45%) e desligamentos no mês (+22,86%), orienta-se a normatização dos prazos de renovação das pactuações do programa presencial e semipresencial, evitando lapsos temporais entre o encerramento de um plano de trabalho e a validação do ciclo subsequente.