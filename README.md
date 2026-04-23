# 🏭 Monitoramento Inteligente de Equipamentos com Detecção de Anomalias

## 🧠 Sobre o projeto
Este projeto foi desenvolvido com o objetivo de simular um cenário real de monitoramento de equipamentos industriais, utilizando dados de telemetria para identificar padrões de operação e detectar possíveis anomalias.

A proposta consiste em analisar variáveis operacionais como temperatura, vibração, uso da máquina e outros sensores, aplicando conceitos estatísticos e regras de negócio para antecipar comportamentos que possam indicar falhas.

O projeto foi estruturado com foco em aprendizado prático e compreensão do uso de dados em ambientes operacionais, simulando desafios reais encontrados na indústria.

---

## 🎯 Objetivo
Desenvolver uma solução capaz de:
- Monitorar o comportamento de equipamentos ao longo do tempo  
- Identificar desvios em relação ao padrão operacional  
- Gerar alertas para possíveis falhas  
- Apoiar a tomada de decisão em contextos operacionais  

---

## 🏭 Contexto operacional
Em ambientes industriais, equipamentos operam continuamente e geram grandes volumes de dados. Pequenas variações em sensores podem indicar problemas futuros.

A análise desses dados permite:
- Antecipar falhas  
- Reduzir paradas não planejadas  
- Melhorar a manutenção preventiva  
- Aumentar a eficiência operacional  

---

## ⚙️ Variáveis analisadas e regras de negócio

### 🌡️ Temperatura
- Representa o aquecimento do equipamento  
- Pode indicar atrito, sobrecarga ou falha mecânica  

**Faixas:**
- Normal: 55 – 80  
- Atenção: 80 – 90  
- Crítico: > 90  

---

### 🔊 Vibração
- Indica estabilidade mecânica  
- Pode representar desalinhamento ou desgaste  

**Faixas:**
- Normal: 1 – 4  
- Atenção: 4 – 5  
- Crítico: > 5  

---

### ⚙️ Uso da máquina
- Indica o nível de esforço operacional  

**Faixas:**
- Normal: 60 – 85  
- Alto: 85 – 100  

---

### ⚡ Corrente elétrica
- Mede o esforço do motor  

**Faixas:**
- Normal: 100 – 220  
- Alto: > 220  

---

### 🛢️ Nível de combustível
- Controle operacional do equipamento  

**Faixas:**
- Normal: > 30  
- Baixo: < 30  

---

## 🧠 Lógica de detecção de anomalias

O projeto utiliza uma abordagem estatística baseada em:

- Média → comportamento esperado  
- Desvio padrão → variação dos dados  
- Z-score → distância em relação ao padrão  

Para cada registro, é calculado o desvio das variáveis, sendo considerado o maior desvio entre elas como referência para classificação.

---

## 🚨 Regras de alerta

### 🟢 Normal
- Sensores dentro do padrão esperado  
- Sem desvios relevantes  

### 🟡 Atenção
- Uma variável fora do padrão  
- Indícios de comportamento anormal  

### 🔴 Crítico
- Múltiplas variáveis com desvio elevado  
- Forte indicação de falha ou risco operacional  

---

## 🔥 Regras combinadas (análise avançada)

- Temperatura alta + vibração alta → risco elevado de falha  
- Uso alto + aumento de temperatura → possível sobrecarga  
- Temperatura alta com uso baixo → comportamento anormal  

---

## 📊 Tecnologias utilizadas
- Python  
- PySpark (Databricks)  
- Pandas  
- Matplotlib  
- Power BI  

---

## 📈 Resultados esperados
A solução permite:
- Monitoramento contínuo de equipamentos  
- Identificação de anomalias em tempo quase real  
- Geração de alertas operacionais  
- Visualização dos dados em dashboards  

---

## 📚 Aprendizados
- Aplicação de estatística em dados reais  
- Construção de lógica de detecção de anomalias  
- Estruturação de dados para análise  
- Interpretação de dados em contexto operacional  

---

## 🚀 Possíveis melhorias
- Uso de dados reais  
- Implementação de modelos de machine learning  
- Integração com sistemas em tempo real  
- Escalabilidade em ambientes de Big Data  

---

## 👨‍💻 Autor
João Pedro Maniezi
