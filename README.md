# AdPulse-Marketing-Analytics

> Projeto completo de Marketing Analytics utilizando Python, Power BI, DAX, Figma e princípios de análise estruturada (Método DEASA).  
> Dados totalmente simulados de forma realista → Dashboards analíticos → Insights executivos acionáveis.

---

# 🧭 1. Visão Geral

O AdPulse é um projeto de referência em Marketing Analytics, criado para reproduzir com realismo o comportamento de campanhas digitais e offline, integrando:

- Geração de dados simulados realistas 
- Modelagem dimensional (Star Schema) 
- Dashboards profissionais em Power BI (4 páginas)  
- Design no Figma (tema Tech Minimalist) 
- Storytelling analítico completo
- Simulação de investimento (What-if) 
- Documentação executiva e técnica

O objetivo do projeto é servir como um case profissional de portfólio, demonstrando habilidades de:

- Data Analytics  
- Business Intelligence  
- Data Modeling  
- DAX  
- UI/UX para dashboards  
- Comunicação executiva  
- Análise de marketing  

---

# 🧭 2. Método Utilizado — DEASA

O projeto segue o método analítico **DEASA**, organizando o pensamento e a entrega:

| Etapa | Descrição |
|------|-----------|
| D — Definição do Problema | Entender necessidades do marketing e perguntas-chave |
| E — Estruturação | Construção do modelo de dados, hipóteses analíticas e métricas |
| A — Análise | Exploração dos dados, sazonalidade, CAC, ROI, CTR, conversão |
| S — Solução | Dashboards, simulações, recomendações |
| A — Apresentação | Visualização executiva (Power BI + Figma) + documentação |

Abaixo, cada seção do README incorpora explicitamente as fases DEASA.

---

# 🎯 3. Definição do Problema (D — DEASA)

O setor de marketing precisa responder perguntas como:

- Quais canais entregam melhor ROI?
- Quanto investir em cada campanha ao longo do ano?
- Como o desempenho varia por região e período do ano?
- Qual o CAC médio e quais campanhas são mais eficientes?
- Como simular aumentos de investimento e prever impacto na receita?

O AdPulse simula um ambiente real capaz de responder a essas perguntas.

---

# 🧱 4. Estruturação do Problema (E — DEASA)

## 4.1 Modelo de Dados — Star Schema

O modelo foi desenhado para suportar análises rápidas e flexíveis:

  Dim_Tempo
                   │
                   ▼

Dim_Regiao ◄── Fato_Marketing ──► Dim_Canal
│
▼
Dim_Campanha

## 4.2 Tabelas criadas

### Dim_Tempo
| Campo | Descrição |
|-------|-----------|
| Date | YYYY-MM-DD |
| Ano | Ano |
| Mes_Num | Número do mês |
| Mes_Nome | Nome do mês |
| Trimestre | Q1–Q4 |
| Estacao | Verão, Outono, etc |

### Dim_Regiao
| UF | Estado | Região | Peso_Vendas |

### Dim_Canal
| ID_Canal | Canal | Tipo | Custo_Médio_Click | Custo_Médio_Lead |

### Dim_Campanha
| ID_Campanha | Nome | Canal | Objetivo | Início | Fim | Segmento |

### Fato_Marketing
| ID | Date | ID_Campanha | ID_Canal | ID_Regiao | Investimento | Impressões | Cliques | CTR | Leads | Conversões | Receita | CAC | ROI | Satisfação |

---

# 🧪 5. Geração dos Dados (Python)

## 5.1 Regras Realistas Adotadas

- Sazonalidade com pico em Nov–Dez e queda em Janeiro  
- Correlação entre:
  - Investimento → Impressões  
  - Impressões → Cliques  
  - Cliques → Leads  
  - Leads → Conversões  
- ROI calculado respeitando retornos decrescentes (expoente 0.85)
- Influenciadores possuem:
  - Alta volatilidade  
  - Conversões acima da média  
- Offline possui:
  - Impressões elevadas  
  - CTR baixo  
  - CAC alto  
- CTR limitado entre 0–100%
- Outliers plausíveis (campanhas excelentes e fracassos)

---

# 📊 6. Análise dos Dados (A — DEASA)

Com base nos dados gerados, várias análises foram conduzidas:

---

## 📌 6.1 Sazonalidade

- Novembro e Dezembro apresentam aumento significativo de:
  - Investimento  
  - Impressões  
  - Conversões  
  - Receita  
- Janeiro sofre queda de até 30% em métricas de receita e conversão.

Interpretação: 
Período de Black Friday e Natal impulsiona demanda e eleva performance.

---

## 📌 6.2 Performance por Canal

| Canal | ROI Médio | CAC | Observações |
|--------|-----------|--------|------------|
| Google | Alto | Baixo | Melhor eficiência geral |
| Instagram | Médio | Médio | Bom CTR, perfis jovens |
| Influenciadores | Muito alto | Volátil | Melhor conversão |
| Facebook | Médio | Médio | Estável, mas pouco crescimento |
| LinkedIn | Baixo volume | Alto | Bom para B2B |
| TV | Baixo ROI | Muito alto | Alcance alto, eficiência baixa |
| Rádio | Baixo | Alto | Pouca conversão |

---

## 📌 6.3 Conversão e Engajamento

- CTR digital até 10× maior que offline  
- Influenciadores geram a maior taxa de conversão  
- TV tem alcance grande, mas CTR extremamente baixo  
- Satisfação cai em campanhas com descontos agressivos

---

## 📌 6.4 CAC (Custo por Aquisição)

- Canais offline têm CAC significativamente maior
- Canais digitais apresentam CAC inferior e mais previsível

---

## 📌 6.5 Insight Automático (DAX)

> 💡 “Maior pico em Nov/Dez — investir mais no digital com ROI testado.”

---

# 💡 7. Soluções Desenvolvidas (S — DEASA)

## 7.1 Dashboards (4 páginas)

### 📄 Página 1 — Resumo Executivo

<img width="638" height="723" alt="pag1Captura de tela" src="https://github.com/user-attachments/assets/6c348dca-084d-4cfe-b0af-0019a50a4c3e" />


- KPIs: Receita, Investimento, ROI Médio, CAC Médio  
- Tendência Mensal da Receita  
- Top Canais  
- Insight automático  
- Slicers globais (Ano, Canal, Região)

---

### 📄 Página 2 — Análise de Campanhas

<img width="959" height="722" alt="pag2Captura de tela" src="https://github.com/user-attachments/assets/abed332d-beb3-4393-9020-d9f8fc9840cd" />


- Scatter: Investimento vs ROI (tamanho = Receita)  
- Tabela completa de campanhas  
- Filtros por objetivo e canal  

---

### 📄 Página 3 — Eficiência de Investimento

<img width="960" height="684" alt="pag3Captura de tela" src="https://github.com/user-attachments/assets/c3c97620-da28-4f5d-aac9-ca902a09ffe4" />



- Matriz Região × Canal  
- CTR por canal  
- Satisfação média  
- Filtros (Período, Segmento)

---

### 📄 Página 4 — Público & Satisfação

<img width="960" height="757" alt="pag4Captura de tela" src="https://github.com/user-attachments/assets/a7aed67c-7290-432b-8f84-af494418c5a5" />

- CAC médio por canal  
- LTV vs CAC  
- Simulação What-if (Aumento de Investimento %)  
- Tabela simulada:
  - Investimento Atual  
  - Investimento Simulado  
  - Receita Simulada  
  - ROI Simulado  
  - Delta Receita  

---

# 📐 8. Design (Figma)

Tema: Tech Minimalist Dashboard

### Paleta:
- Azul Neon: `#00d4ff`  
- Verde Ciano: `#00ff88`  
- Ouro: `#ffeb3b → #ff9800`  
- Azul Marinho: `#0f2027 → #2c5364`  

### Ícones usados:
- ROI Médio → `trending-up`  
- CAC Médio → `target`  

### Features:
- Layout responsivo  
- Tarjas com sombra leve  
- Ícones outline  
- Grid de 12 colunas  
- Espaçamento amplo  

---

# 🧮 9. Medidas DAX Principais

DAX
Receita Total = SUM(Fato_Marketing[Receita_Gerada])

Investimento Total = SUM(Fato_Marketing[Investimento])

ROI Médio =
DIVIDE(SUMX(Fato_Marketing, Fato_Marketing[Receita_Gerada]-Fato_Marketing[Investimento]), [Investimento Total])

CAC Médio =
DIVIDE([Investimento Total], SUM(Fato_Marketing[Conversões]))

Taxa de Conversão =
DIVIDE(SUM(Fato_Marketing[Conversões]), SUM(Fato_Marketing[Leads]))

Insight Principal = 
"💡 Maior pico em Nov/Dez — investir mais no digital com ROI testado."

🚀 10. Apresentação (A — DEASA)

O projeto foi entregue com:

Dashboards executivos

Documentação GitHub

Storytelling visual

Simulação financeira

Análise detalhada por canal e período

Recomendações estratégicas

🔍 11. Análise Geral do Projeto (Solicitada)

Esta análise consolida todos os achados e implicações estratégicas.

🎯 Principais Descobertas

Forte sazonalidade em novembro e dezembro → período mais indicado para concentrar investimento.

Google e Influenciadores são os canais mais eficientes em ROI.

TV e Rádio possuem ROI negativo e CAC extremamente alto.

CTR digital supera offline em até 1000%.

Campanhas promocionais aumentam conversão mas reduzem satisfação.

Elasticidade do investimento = 0.85 (retornos decrescentes).

Com aumento de 20% no investimento:

Receita sobe ~15%

ROI marginal começa a cair após +40%

💼 Conclusões Executivas

Reforçar verba em canais digitais no período Nov–Dez.

Reduzir orçamento em TV e Rádio.

Priorizar campanhas com influenciadores e Google Ads.

Usar simulação trimestral para otimizar pontos de investimento.

Criar campanhas menos agressivas em desconto → manter satisfação.

📜 12. Licença

MIT License — Livre para uso acadêmico e profissional.

📣 13. Contato

Autor: Guilherme Alencar

LinkedIn: (https://www.linkedin.com/in/guilherme-alencar-327413213/)


Medium: https://medium.com/@GuilhermeAlencarCruz

GitHub: (https://github.com/GuilhermeAlencarSilva)
