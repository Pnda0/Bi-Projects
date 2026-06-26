# 📊 Dashboard de Análise de Satisfação — Customer Experience (CX)

> 🔗 **[Acessar Dashboard Interativo na Web (Publicado)](https://app.powerbi.com/view?r=eyJrIjoiMjQyZWM4YWEtNmJlMC00NjRmLTk0ODAtZDEzMDlkZjQyYmJkIiwidCI6ImFkYWEwYTI5LThlNGEtNDIxNi04YWM4LTE4N2IxNjA4YzJlMSIsImMiOjR9)**

Este repositório contém o projeto de Business Intelligence desenvolvido no Power BI para monitoramento, análise e otimização do atendimento ao cliente. 

O painel centraliza métricas de satisfação, eficiência operacional e performance da equipe de suporte, fornecendo dados acionáveis que suportam tomadas de decisão estratégicas e impulsionam a melhoria contínua dos processos da empresa.

---

## 💡 Contexto e Origem do Projeto

### O Desafio
Antes da implementação deste dashboard, a gestão de performance da equipe de suporte era realizada de forma descentralizada e manual:
* **Processo Manual:** O acompanhamento dependia inteiramente de planilhas locais alimentadas individualmente.
* **Complexidade e Erros:** Cruzamentos de dados complexos eram feitos utilizando fórmulas como `PROCV` (`VLOOKUP`), o que tornava o processo lento, sujeito a erros de digitação e inconsistências estruturais.
* **Falta de Visão em Tempo Real:** A gestão não conseguia enxergar tendências semanais ou diárias de forma ágil, dificultando intervenções rápidas para melhoria do atendimento.

### A Oportunidade
Percebendo a necessidade de otimizar esse controle, este dashboard foi desenhado com o propósito de **democratizar o acesso aos dados, transformando tabelas frias em visualizações dinâmicas e interativas**. O projeto automatiza a coleta de informações e ajuda a liderança a tomar decisões embasadas em dados (data-driven) de forma rápida e precisa.

---

## 🏆 Engajamento e Gamificação (Modelo de Performance)

O dashboard tornou-se uma ferramenta tão confiável e integrada à rotina da empresa que a gestão estruturou um **modelo de gamificação e performance** baseado nos resultados apresentados:
* **Campanha Mensal:** O atendente que alcançar a maior nota média de satisfação no fechamento do mês é premiado com **1 dia de folga**.
* **Impacto Operacional:** Essa dinâmica elevou significativamente a motivação da equipe, refletindo em um aumento na qualidade do atendimento, maior cuidado nas interações com os clientes e uma redução no tempo de resolução dos chamados.

---

## 🏗️ Arquitetura de Dados e Conexões

O modelo de dados foi estruturado para cruzar informações operacionais com avaliações de satisfação enviadas pelos clientes, unindo diferentes fontes de dados:

1. **SharePoint (Excel extraído do Blip):**
   * Contém os dados operacionais brutos das interações dos clientes no Blip.
   * **Campos principais:** Histórico de tickets de atendimento, feedbacks textuais, tempo de atendimento (TMA/TME), status dos chamados e informações dos atendentes.
2. **Google Sheets:**
   * Contém as notas de avaliação consolidadas e as URLs das imagens/avatares dos atendentes.
   * **Campos principais:** Notas de satisfação (CSAT), IDs dos atendentes e links das imagens para exibição dinâmica dos perfis no dashboard.

```mermaid
graph TD
    subgraph Fontes de Dados
        A[Blip / Extrações de Tickets] -->|Armazenado em| B(SharePoint - Planilhas Excel)
        C[Notas de Avaliação & Imagens] -->|Armazenado em| D(Google Sheets)
    end

    subgraph Processamento e Modelagem
        B -->|Conexão Web/SharePoint Folder| E[Power BI Desktop]
        D -->|Conexão Google Drive / Sheets API| E
    end

    subgraph Visualização
        E -->|Cálculo de Medidas DAX| F[Dashboard de Performance]
    end
    
    style F fill:#f9f,stroke:#333,stroke-width:2px
```

---

## 📐 Modelagem e Medidas DAX (Por que são necessárias?)

> [!NOTE]  
> **Por que explicar as Medidas DAX no projeto?**  
> As medidas DAX (Data Analysis Expressions) são o motor de inteligência deste relatório. Sem elas, o dashboard exibiria apenas dados estáticos e agregados de forma simples. Elas garantem cálculos dinâmicos, que reagem aos filtros de período, atendentes e canais de forma instantânea.

Aqui estão algumas das lógicas calculadas via DAX implementadas neste modelo:

* **Média de CSAT (Customer Satisfaction):**
  Calcula a média aritmética ponderada das notas obtidas no Google Sheets, desconsiderando valores nulos para manter a integridade do indicador.
* **Tempo Médio de Atendimento (TMA):**
  Calcula a diferença de tempo (em minutos/segundos) entre o início e o fim de cada ticket registrado no Blip e extrai a média de duração por atendente.
* **Volume de Tickets Finalizados:**
  Contagem distinta dos IDs de tickets que possuem status como "Concluído" ou "Finalizado".
* **Ranking de Atendentes:**
  Uma medida de classificação (`RANKX`) que ordena dinamicamente os atendentes com base na sua média de nota no período selecionado, servindo como base oficial para a dinâmica de premiação (1 dia de folga).

---

## 🎨 Funcionalidades do Dashboard

* **Visualização Humanizada (Fotos):** O dashboard consome os links de imagem do Google Sheets para renderizar a foto de cada atendente no painel, tornando o ranking visualmente atraente e pessoal.
* **Filtros Avançados:** Segmentação por data (dia, semana, mês, ano), equipe, atendente individual e faixa de notas de satisfação.
* **Análise de Eficiência (TMA vs. Notas):** Gráfico de dispersão e correlação para entender se atendimentos mais rápidos geram ou não notas mais altas.
* **Leaderboard (Quadro de Líderes):** Painel focado na gamificação da equipe, evidenciando quem está liderando a corrida pelo dia de folga no mês corrente.

---

## 🛠️ Como Atualizar ou Replicar este Projeto

1. **Atualização dos Dados:**
   * Certifique-se de que os arquivos extraídos do Blip foram salvos com a estrutura idêntica na pasta mapeada do SharePoint.
   * O Google Sheets deve ser alimentado conforme novas avaliações forem sendo coletadas.
2. **Atualização no Power BI:**
   * Com o arquivo `.pbix` aberto, clique no botão **Atualizar (Refresh)** na página inicial.
   * Caso seja a primeira abertura em outra máquina, configure as credenciais de acesso para a conta do SharePoint e a conta Google Sheets (via OAuth2).
