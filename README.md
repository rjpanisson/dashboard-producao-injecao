# 🏭 Dashboard de Produção & OEE — Power BI

## Visão Geral

Dashboard desenvolvido para monitoramento completo da produção de um setor de 
injeção, controlando eficiência, paradas, perdas e desempenho por 
operador e injetora. O projeto utiliza modelagem dimensional (Star Schema) e 
calcula o OEE (Overall Equipment Effectiveness) em tempo real.

---

## 🎯 Objetivo

Substituir controles manuais em planilhas por um painel interativo e dinâmico,
permitindo à liderança tomar decisões baseadas em dados sobre:

- Eficiência global das injetoras (OEE)
- Principais causas de parada de máquina
- Desempenho individual por operador
- Perdas de produção por peça e injetora
- Comparativo entre produção real x teórica

---

## 📐 Modelagem de Dados — Star Schema

O projeto utiliza arquitetura dimensional com separação clara entre fatos e dimensões:

| Tabela | Tipo | Descrição |
|--------|------|-----------|
| DADOS | Fato | Registros de produção por ciclo |
| PARADAS | Fato | Registros de paradas de máquina |
| DIM_INJETORA | Dimensão | Cadastro das injetoras |
| DIM_OPERADOR | Dimensão | Cadastro de operadores |
| DIM_PECA | Dimensão | Cadastro de peças e moldes |
| DIM_TURNO | Dimensão | Cadastro de turnos |
| CAD_PARADAS | Dimensão | Categorias de parada |
| CAD_PECAS | Dimensão | Dados técnicos dos moldes |
| ESCALA | Dimensão | Escala de trabalho por injetora |
| Calendário | Dimensão | Tabela de datas |

---

## 📊 KPIs Monitorados

- **OEE** — Eficiência Global do Equipamento (Disponibilidade × Performance × Aproveitamento)
- **Disponibilidade** — % do tempo que a máquina ficou disponível para produzir
- **Performance** — Velocidade real vs velocidade teórica
- **Aproveitamento** — % de peças boas sobre o total produzido
- **Produção Real x Teórica** — Gap entre o que foi produzido e o potencial máximo
- **Cachos Produzidos** — Volume de cachos por injetora
- **Paradas Totais (h)** — Horas perdidas por parada
- **Horas Sem Apontamento** — Tempo não registrado pelos operadores
- **Tempo Perdido por Perda (h)** — Impacto das perdas na capacidade produtiva

---

## 📁 Estrutura do Relatório — 9 Páginas

| Aba | Conteúdo |
|-----|----------|
| 01 - Visão Geral | OEE geral, evolução temporal e ranking por injetora |
| 02 - Produção & Capacidade | Produção real x teórica, aproveitamento e tabela detalhada |
| 03 - Paradas de Máquina | Motivos de parada, heatmap por injetora e evolução diária |
| 04 - Perdas | Peças perdidas, tempo perdido e impacto no OEE |
| 05 - Análise por Injetora | Drill-down completo por injetora individual |
| 05A - Análise por Operador | Desempenho individual de cada operador |
| 06 - Detalhe Operacional | Visão operacional detalhada |
| Tooltip Indicadores | Tooltip customizado para KPIs |
| Pesquisa | Aba de consulta livre |

---

## 🔍 Destaques Técnicos

- **Cálculo de OEE** com DAX — métrica industrial padrão mundial
- **Star Schema** com 10 tabelas modeladas corretamente
- **Filtros em cascata** por Período, Turno, Injetora e Operador
- **Tabelas com formatação condicional** destacando desvios críticos
- **Tooltip customizado** para enriquecer a experiência de análise
- **Coleta de dados via RQ** preenchida pelos operadores diariamente
- **Chave DTOI** como dimensão de data/hora para granularidade por turno

---

## 🛠️ Tecnologias Utilizadas

- Power BI Desktop
- Power Query (ETL e tratamento de dados)
- DAX (OEE, medidas complexas, formatação condicional)
- Modelagem dimensional — Star Schema
- Microsoft Excel (camada de entrada de dados)

---

## 📸 Screenshots

### Visão Geral — OEE
![Visão Geral](screenshots/01-visao-geral.png)

### Produção Real x Teórica
![Produção](screenshots/02-producao.png)

### Paradas de Máquina
![Paradas](screenshots/03-paradas.png)

### Análise de Perdas
![Perdas](screenshots/04-perdas.png)

### Análise por Injetora
![Injetora](screenshots/05-injetora.png)

### Análise por Operador
![Operador](screenshots/05a-operador.png)

### Modelo de Dados — Star Schema
![Modelo](screenshots/07-modelo-dados.png)

---

## 👤 Autor

**Jhonathan Panisson**  
Líder de Produção | Analista de Dados em Transição  
[LinkedIn](https://linkedin.com/in/seu-perfil) | [GitHub](https://github.com/rjpanisson)
