# ⚽ Projeto de Análise Exploratória e Histórica da Copa do Mundo (1930 - 2014)

Este projeto consiste em uma análise de dados exploratória e estatística sobre o histórico de todas as edições da **Copa do Mundo da FIFA**, cobrindo os dados desde a primeira edição em 1930 até a Copa de 2014. O objetivo principal foi extrair *insights* sobre o engajamento do público, a evolução técnica do esporte (média de gols) e o comportamento disciplinar (cartões) ao longo das décadas.

---

## 🚀 O Que Foi Feito (Fases do Projeto)

1. **Carga e Inicialização de Dados:** Leitura e centralização de múltiplos arquivos estruturados de dados históricos (Copas, Partidas e Jogadores).
2. **Limpeza e Higienização (Data Cleaning):** Tratamento de valores ausentes (`NaN`), eliminação de registros inválidos e correção de problemas de codificação (*encoding*) para preservar caracteres e acentuações especiais dos nomes de atletas e nações.
3. **Engenharia de Recursos (*Feature Engineering*):** Extração e conversão de dados textuais semiestruturados (colunas de eventos de partidas) em variáveis numéricas discretas e quantificáveis.
4. **Integração de Dados (*Data Merge*):** Cruzamento e unificação dos datasets através de chaves primárias e estrangeiras (`MatchID` e `Year`), permitindo análises correlacionadas.
5. **Análise Estatística e Agrupamentos:** Aplicação de funções de agregação para analisar tendências de público, médias táticas e comportamento histórico.
6. **Visualização de Dados Dinâmica:** Geração de gráficos estilizados e informativos para traduzir os dados em narrativas visuais claras.

---

## 🛠️ Tecnologias e Ferramentas Utilizadas

O ecossistema do projeto foi construído inteiramente sobre a linguagem **Python**, utilizando as principais bibliotecas do mercado para Ciência de Dados:

*   **Python 3:** Linguagem base de programação.
*   **Jupyter Notebook (`.ipynb`):** Ambiente de desenvolvimento interativo focado na prototipagem e narrativa de dados.
*   **Pandas:** Biblioteca utilizada para a leitura de arquivos CSV, manipulação de DataFrames, filtragem, limpeza e junção de dados.
*   **Matplotlib:** Biblioteca fundamental de plotagem para a criação e customização da estrutura dos gráficos.
*   **Seaborn:** Biblioteca de visualização baseada no Matplotlib, utilizada para aplicar temas estéticos modernos e plotar gráficos estatísticos avançados.

---

## 🧠 Conceitos e Métodos Aplicados

### 1. Tratamento de Codificação (*Encoding*)
Devido à presença de caracteres especiais (como acentos e tremas) em nomes de jogadores e países de origem europeia ou latina (ex: *Özil*, *Götze*), foi aplicado o tratamento de *encoding* (`utf-8`) na leitura dos arquivos para mitigar a corrupção de strings e garantir a fidelidade do banco de dados.

### 2. Funções Lambda e Manipulação de Strings
Para extrair métricas de eventos específicos que ocorriam no formato de texto acumulado (ex: `"G40' Y65'"` para um jogador que fez gol aos 40 minutos e tomou cartão aos 65), foi utilizado o método `.apply()` combinado com expressões **Lambda**. O código mapeou e contou os caracteres de controle padrão da FIFA:
*   `G` para **Gols**
*   `Y` para **Cartões Amarelos**
*   `R` para **Cartões Vermelhos**

### 3. Agrupamento Relacional (*Merge*)
Aplicação do conceito de bancos de dados relacionais utilizando a função `pd.merge()` com a estratégia `how='left'`. Isso garantiu que os dados dos jogadores fossem enriquecidos com o contexto da partida e do ano correspondente, sem perder os registros estruturais da tabela principal.

### 4. Agregações Estatísticas (`groupby`)
Utilização do método `.groupby()` para segmentar os dados por horizontes temporais (`Year`) e geográficos (`Country`), permitindo o cálculo de métricas acumuladas e médias flutuantes.

---

## 📊 Principais Insights Obtidos

*   **Evolução do Público (Engajamento):** O engajamento do público nos estádios seguiu uma linha crescente contínua a partir de 1970, atingindo o seu **ápice histórico absoluto na Copa de 1994 (EUA)**, impulsionado pela grande capacidade dos estádios americanos de futebol americano adaptados para o futebol.
*   **Média de Gols (Tática):** As primeiras Copas (com destaque para a de 1954) possuíam médias altíssimas, chegando a superar 5 gols por jogo. Com a evolução tática do futebol, a compactação espacial e a profissionalização das defesas, a média estabilizou-se abaixo de 3 gols por partida a partir dos anos 1970.
*   **Anatomia da Indisciplina (Regras):** O mapeamento de cartões comprovou de forma gráfica um marco histórico da arbitragem: o número de cartões antes de 1970 é nulo (as advertências eram verbais). A partir da década de 1990, há um salto drástico em cartões amarelos, resultado de novas diretrizes rígidas da FIFA para coibir faltas violentas por trás (carrinhos) e proteger atletas técnicos.

---

## 📂 Estrutura de Arquivos Recomendada

Para a execução deste projeto, certifique-se de que a estrutura de diretórios esteja organizada da seguinte forma:
```text
├── projeto/
│   ├── Analise_Copa_Do_Mundo.ipynb   # O Notebook Jupyter com o código e análises
│   ├── WorldCupMatches.csv           # Dados de todas as partidas
│   ├── WorldCupPlayers.csv           # Dados de todos os jogadores e eventos
│   └── WorldCups.csv                 # Dados gerais das edições das Copas
```
