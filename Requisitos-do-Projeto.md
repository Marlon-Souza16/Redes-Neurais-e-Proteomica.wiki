# Requisitos de Software

&nbsp;&nbsp;&nbsp;&nbsp;Nesta seção, são descritos os requisitos necessários para a construção do ambiente de desenvolvimento e execução do projeto, bem como os requisitos funcionais e não funcionais que orientam o comportamento e a qualidade do sistema.

## Requisitos Funcionais (RF)

**1. RF01 – Avaliação e comparação de modelos**

&nbsp;&nbsp;&nbsp;&nbsp;O sistema deve fornecer métricas de desempenho (Acurácia, Precisão, Recall, AUC-ROC) e uma matriz de confusão para cada modelo testado, possibilitando a comparação e seleção do melhor classificador.

**2. RF02 – Geração de recomendações**

&nbsp;&nbsp;&nbsp;&nbsp;A partir dos resultados dos modelos, o modelo de IA deve sugerir possíveis combinações de proteínas e aminoácidos com maior potencial terapêutico para o tratamento do câncer de mama.

**3. RF03 – Processamento de dados proteicos**

&nbsp;&nbsp;&nbsp;&nbsp;O sistema deve permitir a entrada de dados de proteínas e aminoácidos, oriundos de bases experimentais ou predições computacionais (e.g., AlphaFold), para posterior análise e correlação com cenários oncológicos.

## Requisitos Não Funcionais (RNF)

**RNF01 – Confiabilidade e disponibilidade**

&nbsp;&nbsp;&nbsp;&nbsp;O sistema deve manter registros consistentes dos resultados dos experimentos (logs, pesos dos modelos, parâmetros) e oferecer alta disponibilidade, minimizando o risco de falhas durante as rotinas de treinamento e teste.