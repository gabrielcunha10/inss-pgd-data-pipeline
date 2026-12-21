# Insights Executivos do Dashboard - Acompanhamento PGD / INSS

> **Relatório Analítico Gerado Automaticamente por Inteligência Artificial (Google Gemini - gemini-3.8-flash)**  
> **Última Atualização:** 21/12/2026 às 18:45  
> *Diagnóstico executivo sintetizado de forma autônoma a partir dos microdados oficiais tratados do PGD/INSS.*

---

> **Nota Metodológica & Governança:** O presente relatório executivo consolida dados extraídos da base oficial em formato colunar Apache Parquet, assegurando integridade transacional, alta performance de processamento e rastreabilidade temporal. Em estrita conformidade com a Lei Geral de Proteção de Dados Pessoais (Lei nº 13.709/2018 - LGPD), a identificação individual dos agentes públicos é resguardada por algoritmo criptográfico HMAC-SHA256, gerando identificadores pseudonimizados consistentes para auditoria sem exposição de dados sensíveis ou pessoais.

---

## Resumo Rápido da Série Histórica

A série histórica compreende 37 competências mensais, estendendo-se de outubro de 2023 a outubro de 2026. A consolidação dos registros reflete a maturidade institucional na governança de metas e pactuações:

- **Efetivo Total Acompanhado:** 22.217 servidores distintos registrados ao longo da série.
- **Volume Global de Designações:** 697.284 atos formais de designação processados.
- **Média Mensal de Designações:** 18.846 atos/mês, demonstrando regularidade na manutenção dos planos de trabalho.
- **Ecossistema de Programas:** 26 programas de gestão com vigência ativa no período.
- **Taxa de Vínculos por Servidor:** Média histórica de 2,08 designações por servidor, registrando um teto amostral de 12 designações vinculadas a um único CPF ao longo do período observado.

---

## Destaques da Última Competência (10/2026 vs. 09/2026)

O fechamento de outubro de 2026 sinaliza estabilidade operacional na força de trabalho do INSS, mantendo os patamares de cobertura das pactuações de desempenho, com variações marginais que indicam consolidação das rotinas:

- **Servidores Designados (Plano Ativo):** 17.491 servidores em 10/2026 frente a 17.524 em 09/2026, representando uma retração marginal de 0,19% (-33 servidores).
- **Servidores Não Designados:** 4.683 servidores frente a 4.662 no mês anterior, acréscimo de 0,45% (+21 servidores), compreendendo afastamentos legais, licenças, transições de lotação ou perfis funcionais externos ao PGD.
- **Desligamentos Registrados:** 43 ocorrências na competência frente a 35 em 09/2026, variação pontual de +22,86% (+8 desligamentos).
- **Equilíbrio de Modalidades (Efetivo Pactuado):** A força de trabalho em teletrabalho amplo (remoto somado ao semipresencial) atingiu 9.287 servidores (53,0% do efetivo pactuado), com leve variação negativa MoM de -0,19%, ao passo que o modelo presencial concentrou 8.250 servidores (47,0% do total de participantes ativos).

---

## Análise Detalhada dos 6 Eixos do Painel

### Eixo 1: Visão Geral e Capacidade Operacional

O monitoramento global atesta a consolidação do PGD como ferramenta prioritária da gestão da força de trabalho da autarquia. A manutenção do patamar de aproximadamente 17,5 mil pactuados reflete a cobertura abrangente sobre o contingente ativo da Casa.

![Visão Geral](imagens/visao_geral_dashboard.png)

A variação de -0,19% no número de designados na passagem mensal é compensada pelo crescimento na mesma ordem de servidores não designados (+0,45%), o que aponta para ajustes ordinários de fluxo administrativo e rotatividade natural de encerramento e renovação de planos, sem evidência de desmobilização estrutural.

---

### Eixo 2: Distribuição por Modalidade de Trabalho

A distribuição das designações vigentes na competência 10/2026 denota um arranjo equilibrado entre as demandas de atendimento presencial ao público e a atividade finalística de análise de processos.

![Modalidades de Trabalho](imagens/modalidades_dashboard.png)

| Modalidade | Designações no Mês | Proporção no Mês |
| :--- | :---: | :---: |
| **Presencial** | 8.266 | 47,1% |
| **Remoto** | 8.059 | 45,9% |
| **Semipresencial** | 1.233 | 7,0% |

O volume de 8.266 designações no modelo presencial sustenta a infraestrutura da rede de Agências da Previdência Social (APS) e postos de atendimento. Concomitantemente, o teletrabalho integral (45,9%) preserva a produtividade concentrada nas Centrais de Análise de Benefícios, complementado por 7,0% em arranjo híbrido (semipresencial).

---

### Eixo 3: Distribuição e Engajamento nos Programas de Gestão

A concentração de participantes reflete o direcionamento prioritário da autarquia para o enfrentamento do estoque de requerimentos e suporte à rede física descentralizada.

![Programas de Gestão](imagens/programas_dashboard.png)

| Programa | Volume |
| :--- | :---: |
| **PROGRAMA DA CEAB I** | 6.685 servidores |
| **PROGRAMA DAS SUPERINTENDÊNCIAS - PGD** | 4.571 servidores |
| **PROGRAMA DAS UNIDADES DE ATENDIMENTO - PT 1800** | 3.111 servidores |
| **PROG. PRESENCIAL 6H + PONTUAÇÃO** | 1.952 servidores |
| **PROGRAMA DAS ÁREAS DA DIREÇÃO CENTRAL** | 1.015 servidores |

O Programa da CEAB I se mantém como o principal pilar operacional da instituição, agregando 6.685 servidores focados diretamente na concessão e manutenção de direitos. Em seguida, os programas das Superintendências e das Unidades de Atendimento absorvem mais de 7,6 mil servidores, assegurando a descentralização gerencial.

---

### Eixo 4: Ciclo Temporal e Duração Média dos Programas

A análise do ciclo de vida dos atos formais revela dois perfis de gestão com naturezas operacionais distintas dentro do Instituto:

| Sigla do Programa | Duração Média (Dias) | Perfil de Gestão |
| :--- | :---: | :--- |
| **PG-ACS** | **1101 dias** | Governança / Controle / Estratégico |
| **PG-DTI** | **911 dias** | Governança / Controle / Estratégico |
| **CES1** | **887 dias** | Governança / Controle / Estratégico |
| **ATEND_ACGREVE** | **870 dias** | Governança / Controle / Estratégico |
| **DIR_CENTRAL1** | **727 dias** | Operacional / Ciclos Periódicos |
| **CEAB1** | **702 dias** | Operacional / Ciclos Periódicos |

Os programas voltados à governança, estratégia e tecnologia (PG-ACS, PG-DTI e CES1) operam com vigências longas, superando 800 a 1.100 dias, condizentes com projetos contínuos e de médio a longo prazo. Já programas finalísticos e de produção (como CEAB1 e DIR_CENTRAL1) possuem rotações temporais menores (702 e 727 dias), viabilizando revisões periódicas de metas e adequações conjunturais de metas produtivas.

---

### Eixo 5: Alocação da Força de Trabalho por Lotação Estrutural

A distribuição do quadro de servidores alocados reflete as áreas de suporte central e núcleos decisórios essenciais à manutenção da autarquia.

![Lotações](imagens/lotacoes_dashboard.png)

| Lotação | Volume |
| :--- | :---: |
| **COORDENACAO DE GESTAO DE ORCAMENTO, FINANCAS E LOGISTICA** | 749 servidores |
| **COORDENACAO DE GESTAO DE PESSOAS** | 746 servidores |
| **SECAO DE ANALISE DE RECONHECIMENTO DE DIREITOS** | 655 servidores |
| **SECAO DE ATENDIMENTO DE DEMANDAS JUDICIAIS** | 608 servidores |
| **SERVICO DE GERENCIAMENTO DE BENEFICIOS** | 551 servidores |

Destacam-se as coordenações estruturantes de Orçamento/Logística (749) e Gestão de Pessoas (746), ambas essenciais para o sustento corporativo do INSS. No flanco finalístico e jurídico, a análise de reconhecimento inicial (655) e o cumprimento de decisões judiciais (608) concentram volumes significativos de força de trabalho dedicada.

---

### Eixo 6: Foco Produtivo e Linhas de Trabalho Regionais

A análise por linhas de trabalho evidencia uma expressiva demanda operacional concentrada nas Regiões Nordeste (SRNE) e Sudeste 1 (SRSE1).

![Linhas de Trabalho](imagens/linhas_trabalho_dashboard.png)

| Linha de Trabalho | Volume |
| :--- | :---: |
| **Linha de Trabalho - Unidades de Atendimento SRNE** | 1.863 servidores |
| **Central de Análise de Benefícios de Reconhecimento de Direitos SRNE** | 1.689 servidores |
| **Superintendência Regional Nordeste** | 1.649 servidores |
| **Linha de Trabalho - Unidades de Atendimento SRSE1** | 1.400 servidores |
| **Central de Análise de Benefícios de Reconhecimento de Direitos SRSE1** | 1.173 servidores |

A Superintendência Regional Nordeste responde pelas três maiores alocações de linhas de trabalho, reunindo mais de 5.200 servidores em suas estruturas de atendimento e centrais de análise de direitos. De forma análoga, a SRSE1 totaliza mais de 2.500 servidores atuando de forma focada no atendimento presencial e na análise descentralizada.

---

## Auditoria de Vínculos & Conformidade LGPD

O cruzamento dos registros sob a ótica de integridade cadastral e conformidade com a Lei nº 13.709/2018 atesta a rastreabilidade segura dos atos funcionais via identificador criptográfico. 

Embora a média global seja de 2,08 vínculos ao longo da série de 37 meses (evidenciando a transição programada de planos de trabalho), identificou-se um grupo amostral de servidores que atingiram patamares atípicos de até 12 designações históricas.

![Auditoria LGPD](imagens/lgpd_dashboard.png)

| Servidor (Código LGPD) | Total Designações | Designações / Mês | Meses Observados |
| :---: | :---: | :---: | :---: |
| `USR-AAD51E3A` | **12** | 0,33 | 36 |
| `USR-FFB5C436` | **12** | 0,34 | 35 |
| `USR-79379680` | **10** | 0,27 | 37 |
| `USR-A81A7AAA` | **9** | 0,26 | 34 |
| `USR-DDAE3965` | **9** | 0,25 | 36 |
| `USR-EE5D9946` | **9** | 0,26 | 34 |
| `USR-360E60E9` | **9** | 0,24 | 37 |
| `USR-40746377` | **8** | 0,23 | 35 |

A taxa média de substituição/renovação de planos para esses casos situa-se entre 0,23 e 0,34 designações ao mês (aproximadamente uma nova pactuação a cada 3 a 4 meses). Essa dinâmica aponta para múltiplos remanejamentos de projetos ou substituições funcionais temporárias, demandando averiguação de conformidade com os regulamentos vigentes.

---

## Recomendações Executivas para o Próximo Ciclo

Com base nas evidências consolidadas, submetem-se à apreciação da Diretoria Colegiada as seguintes providências gerenciais:

1. **Instituição de Rotina de Auditoria de Múltiplos Vínculos:** Estabelecer controle sistemático preventivo na Coordenação de Gestão de Pessoas para monitorar servidores com mais de 8 designações acumuladas na série, validando se as sobreposições ou encerramentos extemporâneos de planos estão devidamente justificados nos relatórios individuais de entrega.
2. **Revisão e Equalização da Carga de Trabalho Regional:** Diante da forte concentração de pessoal nas linhas de trabalho da SRNE (mais de 5.200 servidores), recomenda-se avaliar a taxa de vazão processual e o índice de cumprimento de metas da região frente à SRSE1 e demais regionais, orientando a redistribuição dinâmica de processos digitais de análise de benefícios.
3. **Padronização dos Ciclos de Vigência dos Programas:** Alinhar as diretrizes de vigência de planos de trabalho para áreas estratégicas e finalísticas, evitando durações excessivamente alongadas (superiores a 900 dias em programas como PG-ACS e PG-DTI) por meio da fixação de marcos avaliativos formais anuais, garantindo agilidade na repactuação de entregas institucionais.