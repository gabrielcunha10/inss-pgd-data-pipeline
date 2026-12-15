# Insights Executivos do Dashboard - Acompanhamento PGD / INSS

> **Relatório Analítico Gerado Automaticamente por Inteligência Artificial (Google Gemini - gemini-3.5-flash)**  
> **Última Atualização:** 07/12/2026 às 22:35  
> *Diagnóstico executivo sintetizado de forma autônoma a partir dos microdados oficiais tratados do PGD/INSS.*

---

> **Nota Metodológica & Governança**: Este relatório foi construído a partir do processamento de dados consolidados em formato Apache Parquet, cobrindo a série temporal de 10/2023 a 10/2026. Em estrita conformidade com a Lei Geral de Proteção de Dados Pessoais (Lei nº 13.709/2018 - LGPD), as identificações individuais dos servidores foram anonimizadas mediante criptografia irreversível via algoritmo HMAC-SHA256. Todos os indicadores apresentados refletem a rastreabilidade e a integridade da base oficial do Programa de Gestão e Desempenho (PGD) do INSS.

---

## Resumo Rápido da Série Histórica

Ao longo das 37 competências analisadas (outubro de 2023 a outubro de 2026), o Programa de Gestão e Desempenho do INSS manteve o acompanhamento contínuo de **22.217 servidores**, contabilizando um volume acumulado de **697.284 atos de designação**. 

- **Média mensal de designações**: 18.846 atos/mês.
- **Estrutura de Programas**: 26 programas de gestão ativos simultaneamente.
- **Densidade de Vínculos**: Média institucional de **2,08 vínculos por servidor**, mantendo-se significativamente abaixo do teto normativo de 12 designações por indivíduo.

A maturidade do modelo reflete uma arquitetura de trabalho estável, com alta adesão das unidades operacionais e finalísticas, consolidando o PGD como a principal ferramenta de governança de força de trabalho da autarquia.

---

## Destaques da Última Competência (10/2026 vs. 09/2026)

O comparativo entre a competência corrente (10/2026) e a anterior (09/2026) aponta um cenário de estabilidade no volume geral pactuado, acompanhado de ligeira oscilação na distribuição de desligamentos e não designados:

- **Efetivo Designado (Plano Ativo)**: Registrou **17.491 servidores**, apresentando retração marginal de **-0,19%** em relação aos 17.524 do mês anterior (variação liquida de -33 servidores).
- **Servidores Não Designados**: Atingiram **4,683 pessoas**, com incremento de **+0,45%** frente aos 4.662 registrados em 09/2026 (+21 servidores).
- **Movimentação de Desligamentos**: Ocorreram **43 desligamentos** na competência atual contra 35 no mês anterior (alta de **+22,86%**), exigindo acompanhamento pontual dos motivos de saída dos planos.
- **Distribuição do Efetivo Pactuado**: O modelo flexível (Teletrabalho Remoto + Semipresencial) engloba **9.287 servidores**, representando **53,0%** do total de pactuados (variação MoM de -0,19%), enquanto a modalidade Presencial responde por **8.250 servidores** (**47,0%**).

---

## Análise Detalhada dos 6 Eixos do Painel

### Eixo 1: Visão Geral e Dinâmica do Efetivo

![Visão Geral](../imagens/visao_geral_dashboard.png)

A sustentação da força de trabalho no PGD demonstra que 78,7% do contingente total acompanhado na série histórica encontra-se ativamente vinculado a um plano de trabalho. A variação mensal de -0,19% no número de designados ativos sinaliza a consolidação da capacidade operacional, sem picos abruptos de entrada ou saída, garantindo previsibilidade para a gestão de entregas das superintendências e áreas centrais.

---

### Eixo 2: Distribuição por Modalidades de Trabalho

![Modalidades de Trabalho](../imagens/modalidades_dashboard.png)

A distribuição das vagas ativas reflete o equilíbrio entre o atendimento presencial nas agências e o processamento remoto de demandas do fluxo de benefícios.

| Modalidade | Designações no Mês | Proporção no Mês |
| :--- | :---: | :---: |
| **Presencial** | 8,266 | 47.1% |
| **Remoto** | 8,059 | 45.9% |
| **Semipresencial** | 1,233 | 7.0% |

Os dados evidenciam que a modalidade **Presencial** contêm a maior parcela individual (47,1%), assegurando a manutenção da força de trabalho nas unidades físicas. O **Teletrabalho Remoto** (45,9%) e o **Semipresencial** (7,0%) somam 52,9% do volume total de pactuações na competência 10/2026, viabilizando o ganho de produtividade no processamento de processos de reconhecimento de direitos.

---

### Eixos 3 e 4: Caracterização dos Programas de Gestão e Duração dos Ciclos

![Programas de Gestão](../imagens/programas_dashboard.png)

Os programas de gestão do INSS subdividem-se entre estruturas focadas em governança/controle (de maior ciclo de duração) e estruturas de execução operacional periódica.

#### Duração Média por Programa

| Sigla do Programa | Duração Média (Dias) | Perfil de Gestão |
| :--- | :---: | :--- |
| **PG-ACS** | **1101 dias** | Governança / Controle / Estratégico |
| **PG-DTI** | **911 dias** | Governança / Controle / Estratégico |
| **CES1** | **887 dias** | Governança / Controle / Estratégico |
| **ATEND_ACGREVE** | **870 dias** | Governança / Controle / Estratégico |
| **DIR_CENTRAL1** | **727 dias** | Operacional / Ciclos Periódicos |
| **CEAB1** | **702 dias** | Operacional / Ciclos Periódicos |

Programas como **PG-ACS** (1.101 dias) e **PG-DTI** (911 dias) possuem horizontes temporais expandidos, alinhados à natureza contínua das atividades de TI, governança e controle. Por outro lado, programas voltados para a análise descentralizada (como **CEAB1**, com 702 dias) operam com ciclos mais dinâmicos de renovação.

#### Volumes por Programa de Destaque

| Programa | Volume |
| :--- | :---: |
| **PROGRAMA DA CEAB I** | 6,685 servidores |
| **PROGRAMA DAS SUPERINTENDÊNCIAS - PGD** | 4,571 servidores |
| **PROGRAMA DAS UNIDADES DE ATENDIMENTO - PT 1800** | 3,111 servidores |
| **PROG. PRESENCIAL 6H + PONTUAÇÃO** | 1,952 servidores |
| **PROGRAMA DAS ÁREAS DA DIREÇÃO CENTRAL** | 1,015 servidores |

O **PROGRAMA DA CEAB I** concentra o maior contingente absoluto de participantes (6.685 servidores), reafirmando sua centralidade como motor da análise de processos de concessão da autarquia.

---

### Eixo 5: Alocação e Distribuição por Lotações

![Lotações](../imagens/lotacoes_dashboard.png)

A análise da distribuição por unidade organizacional demonstra a concentração da força de trabalho pactuada nos órgãos de gestão logística, de pessoas e no núcleo operacional de análise de benefícios.

| Lotação | Volume |
| :--- | :---: |
| **COORDENACAO DE GESTAO DE ORCAMENTO, FINANCAS E LOGISTICA** | 749 servidores |
| **COORDENACAO DE GESTAO DE PESSOAS** | 746 servidores |
| **SECAO DE ANALISE DE RECONHECIMENTO DE DIREITOS** | 655 servidores |
| **SECAO DE ATENDIMENTO DE DEMANDAS JUDICIAIS** | 608 servidores |
| **SERVICO DE GERENCIAMENTO DE BENEFICIOS** | 551 servidores |

As áreas estruturantes centrais de orçamento e gestão de pessoas demandam contingentes expressivos pactuados para suporte à rede, acompanhadas de perto pelas seções operacionais de análise de direito e demandas judiciais, que garantem o cumprimento das metas finalísticas do órgão.

---

### Eixo 6: Linhas de Trabalho e Produção Operacional

![Linhas de Trabalho](../imagens/linhas_trabalho_dashboard.png)

A distribuição da força de trabalho por linhas funcionais destaca o peso das Superintendências Regionais (com destaque para a SRNE e SRSE1) na recepção e processamento de demandas de atendimento e análise de requerimentos.

| Linha de Trabalho | Volume |
| :--- | :---: |
| **Linha de Trabalho - Unidades de Atendimento SRNE** | 1,863 servidores |
| **Central de Análise de Benefícios de Reconhecimento de Direitos SRNE** | 1,689 servidores |
| **Superintendência Regional Nordeste** | 1,649 servidores |
| **Linha de Trabalho - Unidades de Atendimento SRSE1** | 1,400 servidores |
| **Central de Análise de Benefícios de Reconhecimento de Direitos SRSE1** | 1,173 servidores |

A regionalização dos fluxos produtivos através das centrais de análise (CEABs) regionalizadas demonstra a efetividade do modelo descentralizado do PGD na equalização da demanda de análises operacionais entre as diferentes regiões do país.

---

## Auditoria de Vínculos & Conformidade LGPD

![Auditoria LGPD](../imagens/lgpd_dashboard.png)

Com a finalidade de auditar o cumprimento dos limites normativos de pactuação por servidor e assegurar a governança de dados conforme a LGPD, o painel monitora de forma contínua a quantidade de atos associados a cada usuário anonimizado.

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

**Avaliação de Conformidade**:
- **Respeito aos Tetos Regulametares**: Os servidores de maior engajamento na série temporal (`USR-AAD51E3A` e `USR-FFB5C436`) atingiram o limite exato de **12 designações**, distribuídas ao longo de 35 a 36 meses (média de 0,33 a 0,34 pactuações/mês). Não foram identificadas ocorrências que superem o teto permitido de 12 vínculos.
- **Média Global de Segurança**: A média institucional mantida em **2,08 vínculos/servidor** comprova que a ampla maioria dos participantes opera em padrões estritamente controlados, afastando riscos de sobreposição indevida de planos de trabalho.

---

## Recomendações Executivas para o Próximo Ciclo

Com base nos dados consolidados da competência 10/2026 e na evolução histórica observada, recomendam-se as seguintes ações estratégicas à Governança do PGD/INSS:

1. **Aprimoramento do Arranjo Semipresencial para Equilíbrio de Modalidades**
   - *Fundamentação*: A modalidade semipresencial representa atualmente apenas 7,0% das pactuações (1.233 servidores), enquanto o modelo remoto puro abrange 45,9%. 
   - *Ação*: Estimular a migração parcial de perfis do modelo presencial ou remoto estrito para o semipresencial em áreas de atendimento com alta demanda flutuante, otimizando o uso do espaço físico nas agências e mantendo o ganho produtivo das plataformas digitais.

2. **Revisão e Padronização dos Ciclos de Repactuação dos Programas Estratégicos**
   - *Fundamentação*: Programas como PG-ACS (1.101 dias) e PG-DTI (911 dias) possuem durações médias que ultrapassam 2,5 anos contínuos sem repactuação formal expressa nos registros.
   - *Ação*: Estabelecer marcos institucionais de validação intermediária a cada 12 meses para programas estratégicos e de governança, garantindo que as entregas acumuladas permaneçam aderentes às metas anuais do Plano Diretoria e do PET (Planejamento Estratégico Transformacional).

3. **Monitoramento Proativo de Desligamentos e Acompanhamento do Teto de Vínculos**
   - *Fundamentação*: Registrou-se uma elevação de +22,86% nos desligamentos do PGD na última competência (43 servidores em 10/2026 vs 35 em 09/2026), e há servidores no limite regulamentar de 12 designações.
   - *Ação*: Implementar alertas automatizados no painel para acompanhar as justificativas de desligamento dos planos e notificar gestores imediatos quando um servidor atingir 10 vínculos registrados, evitando impedimentos administrativos por estouro do teto normativo.