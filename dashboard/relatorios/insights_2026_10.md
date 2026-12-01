# Insights Executivos do Dashboard - Acompanhamento PGD / INSS

> **Relatório Analítico Gerado Automaticamente por Inteligência Artificial (Google Gemini - gemini-3.5-flash-lite)**  
> **Última Atualização:** 30/11/2026 às 22:01  
> *Diagnóstico executivo sintetizado de forma autônoma a partir dos microdados oficiais tratados do PGD/INSS.*

---

> **Nota Metodológica & Governança**: Este relatório consolida os dados extraídos diretamente da base oficial em formato Parquet, cobrindo o período de 10/2023 a 10/2026 (37 competências). Para garantir a integridade analítica e a rastreabilidade, os registros foram submetidos a algoritmos de hash criptográfico (HMAC-SHA256). O tratamento de dados pessoais obedece rigorosamente às diretrizes da Lei Geral de Proteção de Dados (Lei nº 13.709/2018 - LGPD), garantindo a anonimização dos servidores auditados.

---

## Resumo Rápido da Série Histórica

O acompanhamento contínuo do Programa de Gestão e Desempenho (PGD) do INSS ao longo de 37 competências revela uma estrutura de governança de pessoas robusta e capilarizada. Os principais indicadores da série histórica demonstram:

- **Total de servidores acompanhados no histórico:** 22.217
- **Volume total de atos de designação:** 697.284
- **Média mensal de designações:** 18.846
- **Programas de gestão ativos:** 26
- **Média de vínculos por servidor:** 2.08 (com teto máximo registrado de 12 vínculos)

---

## Destaques da Última Competência (10/2026 vs. 09/2026)

A análise comparativa entre a competência atual (10/2026) e a imediatamente anterior (09/2026) evidencia estabilidade no efetivo pactuado e variações pontuais nas movimentações de pessoal:

- **Servidores Designados (Plano Ativo):** 17.491 frente a 17.524 no mês anterior (Variação MoM de -0,19%).
- **Servidores Não Designados:** 4.683 frente a 4.662 (Variação MoM de +0,45%).
- **Servidores Desligados no mês:** 43 frente a 35 (Variação MoM de +22,86%).
- **Modalidade Teletrabalho (Remoto + Semipresencial):** 9.287 servidores, representando 53,0% do efetivo pactuado, com variação MoM de -0,19%.
- **Modalidade Presencial:** 8.250 servidores, correspondendo a 47,0% do efetivo.

---

## Análise Detalhada dos 6 Eixos do Painel

### Eixo 1: Visão Geral e Macroindicadores
![Visão Geral](../imagens/visao_geral_dashboard.png)
O panorama geral demonstra a consolidação do PGD como ferramenta central de gestão de capacidade operativa. A relação entre servidores designados e não designados mantém um patamar de estabilidade, ao passo que o monitoramento do teto de vínculos (média de 2,08 por servidor, alcançando o limite de 12) assegura a aderência às normas de acumulação e dedicação pactuada.

### Eixo 2: Distribuição por Modalidades de Trabalho
![Modalidades de Trabalho](../imagens/modalidades_dashboard.png)
A distribuição do efetivo na última competência reflete o equilíbrio entre o atendimento presencial indispensável às unidades da autarquia e as entregas em regime de teletrabalho.

| Modalidade | Designações no Mês | Proporção no Mês |
| :--- | :---: | :---: |
| **Presencial** | 8.266 | 47,1% |
| **Remoto** | 8.059 | 45,9% |
| **Semipresencial** | 1.233 | 7,0% |

### Eixos 3 e 4: Programas de Gestão e Duração Média
![Programas de Gestão](../imagens/programas_dashboard.png)
Os programas de gestão dividem-se entre iniciativas de alta durabilidade voltadas à governança e programas de grande volume operacional.

**Tabela de Duração Média por Programa:**
| Sigla do Programa | Duração Média (Dias) | Perfil de Gestão |
| :--- | :---: | :--- |
| **PG-ACS** | **1.101 dias** | Governança / Controle / Estratégico |
| **PG-DTI** | **911 dias** | Governança / Controle / Estratégico |
| **CES1** | **887 dias** | Governança / Controle / Estratégico |
| **ATEND_ACGREVE** | **870 dias** | Governança / Controle / Estratégico |
| **DIR_CENTRAL1** | **727 dias** | Operacional / Ciclos Periódicos |
| **CEAB1** | **702 dias** | Operacional / Ciclos Periódicos |

**Tabela de Top Programas por Volume:**
| Programa | Volume |
| :--- | :---: |
| **PROGRAMA DA CEAB I** | 6.685 servidores |
| **PROGRAMA DAS SUPERINTENDÊNCIAS - PGD** | 4.571 servidores |
| **PROGRAMA DAS UNIDADES DE ATENDIMENTO - PT 1800** | 3.111 servidores |
| **PROG. PRESENCIAL 6H + PONTUAÇÃO** | 1.952 servidores |
| **PROGRAMA DAS ÁREAS DA DIREÇÃO CENTRAL** | 1.015 servidores |

### Eixo 5: Concentração por Lotações
![Lotações](../imagens/lotacoes_dashboard.png)
A distribuição da força de trabalho por unidades organizacionais evidencia a concentração de servidores em áreas de suporte estratégico, orçamento, finanças e análise de direitos.

**Tabela de Top Lotações:**
| Lotação | Volume |
| :--- | :---: |
| **COORDENACAO DE GESTAO DE ORCAMENTO, FINANCAS E LOGISTICA** | 749 servidores |
| **COORDENACAO DE GESTAO DE PESSOAS** | 746 servidores |
| **SECAO DE ANALISE DE RECONHECIMENTO DE DIREITOS** | 655 servidores |
| **SECAO DE ATENDIMENTO DE DEMANDAS JUDICIAIS** | 608 servidores |
| **SERVICO DE GERENCIAMENTO DE BENEFICIOS** | 551 servidores |

### Eixo 6: Distribuição por Linhas de Trabalho
![Linhas de Trabalho](../imagens/linhas_trabalho_dashboard.png)
As linhas de trabalho detalham o direcionamento operacional da força de trabalho, com forte ênfase nas centrais de análise de reconhecimento de direitos e nas superintendências regionais.

**Tabela de Top Linhas de Trabalho:**
| Linha de Trabalho | Volume |
| :--- | :---: |
| **Linha de Trabalho - Unidades de Atendimento SRNE** | 1.863 servidores |
| **Central de Análise de Benefícios de Reconhecimento de Direitos SRNE** | 1.689 servidores |
| **Superintendência Regional Nordeste** | 1.649 servidores |
| **Linha de Trabalho - Unidades de Atendimento SRSE1** | 1.400 servidores |
| **Central de Análise de Benefícios de Reconhecimento de Direitos SRSE1** | 1.173 servidores |

---

## Auditoria de Vínculos & Conformidade LGPD

![Auditoria LGPD](../imagens/lgpd_dashboard.png)
O monitoramento de múltiplos vínculos ativos por servidor é uma diretriz essencial de conformidade. A tabela abaixo apresenta a listagem anonimizada dos servidores com maior concentração de designações ao longo do histórico avaliado, em estrito cumprimento à Lei nº 13.709/2018 (LGPD).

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

---

## Recomendações Executivas para o Próximo Ciclo

Com base nos dados consolidados e nas variações observadas na competência 10/2026, recomendam-se as seguintes ações estratégicas para a alta gestão:

1. **Revisão e Monitoramento de Vínculos Múltiplos:** Dado o registro de servidores com até 12 designações acumuladas ao longo da série histórica, sugere-se a implementação de travas preventivas e auditorias periódicas automatizadas para mitigar riscos de sobrecarga de atribuições e assegurar a compatibilidade da dedicação horária.
2. **Otimização da Alocação nas Centrais de Análise (CEAB):** Frente à alta concentração de servidores nas linhas de trabalho voltadas ao reconhecimento de direitos (SRNE e SRSE1), recomenda-se avaliar a redistribuição dinâmica de metas e capacidade operacional para equalizar os estoques de processos pendentes entre as superintendências regionais.
3. **Acompanhamento da Dinâmica de Desligamentos:** Embora o quantitativo de desligamentos no mês (43 servidores) represente uma fração reduzida do efetivo total, a variação MoM de +22,86% indica a necessidade de monitoramento preventivo por parte das coordenações de gestão de pessoas para reposição tempestiva e manutenção da continuidade dos planos de trabalho ativos.