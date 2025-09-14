
### Tema: Conceitos básicos de machine learning.

1. **Explique, com suas palavras, o que é machine learning?**

R.:  Machine Learning é um subconjunto da inteligência artificial e dentro dela há outras tantas subáreas. Em sua essência está o aprendizado a partir de dados, com algoritmos que encontram padrões e relações das informações e a partir disso ter um modelo que consiga realizar  tarefas de previsão, classificação e recomendação. Esses modelos podem melhorar seu desempenho conforme recebem novos dados, ou seja, quanto mais exemplos analisam, mais refinados se tornam.
Um exemplo prático são os sistemas de recomendação em plataformas de streaming. Quando um usuário cria uma conta pela primeira vez, o sistema utiliza dados de perfis semelhantes (como idade, gênero e preferências de outros usuários) para sugerir conteúdos iniciais, aplicando indução e generalização. À medida que o usuário interage com a plataforma, consumindo conteúdos específicos, o modelo adapta suas recomendações com base no comportamento individual, tornando-as cada vez mais personalizadas.

2. **Explique o conceito de conjunto de treinamento, conjunto de validação e conjunto de teste em machine learning.**

R.:  Os 3 conjuntos fazem parte do processo construir um modelo dividindo os dados disponíveis com suas respectivas finalidades, essa divisão é importante para que o modelo seja capaz de generalizar. Conceituando cada um individualmente:

**Conjunto de treinamento** - É o conjunto de dados de exemplo, é fase de ensinar o modelo, mapeando as características de entrada para os resultados de saída e ajustando os parâmetros.

**Conjunto de validação** - É utilizado durante o processo de treinamento para avaliar o desempenho do modelo a partir de dados que não foram vistos por ele ainda. Assim é possível avaliar a capacidade de previsão do modelo. Então, enquanto o modelo aprende com o conjunto de treinamento,  em paralelo é aplicado no de validação e realizando os ajustes de melhoria.

**Conjunto de teste** - É utilizado para avaliar o desempenho final do modelo, ele também são aplicados dados ainda não visto, mas não utilizado para ajustar o modelo, visto que aí voltamos para a função da validação. Se comporta como uma estimativa imparcial e realista de como o modelo se comportará com dados do mundo real.

3. **Explique como você lidaria com dados ausentes em um conjunto de dados de treinamento.**
R.: Primeiro, analisaria a proporção de dados ausentes e verificaria se há padrões na forma como ocorrem. Caso a quantidade de valores faltantes fosse pequena e pouco relevante para o conjunto, consideraria a remoção desses registros ou atributos. Em caso contrário, estudaria quais das opções técnicas seria melhor para o cenário especifico.

4. **O que é uma matriz de confusão e como ela é usada para avaliar o desempenho de um modelo preditivo?**
R.: Uma matriz de confusão é uma tabela que compara as previsões do modelo com os valores reais de um conjunto de dados. Ela organiza os resultados em quatro categorias principais:

- Verdadeiros Positivos (VP): o modelo previu positivo e estava correto.
- Falsos Positivos (FP): o modelo previu positivo, mas estava errado.
- Verdadeiros Negativos (VN): o modelo previu negativo e estava correto.
- Falsos Negativos (FN): o modelo previu negativo, mas estava errado.

E assim é possível calcular métricas importantes de desempenho, como acurácia, precisão, recall e F1-score, permitindo uma avaliação mais detalhada do modelo do que apenas a acurácia.

5. **Em quais áreas (tais como construção civil, agricultura, saúde, manufatura,entre outras) você acha mais interessante aplicar algoritmos de machine learning?**

R.:  Particularmente tenho uma grande curiosidade de trabalhar os algoritmos de aprendizado nas mais diversas áreas. Mas a saúde é um dos setores que mais tem me despertado curiosidade com os avanços de pesquisas cientificas, como discussões sobre reconhecer/ identificar sinais emocionais que indique possibilidade depressão pós parto em pacientes grávidas e também com o que já tem sido aplicado em prática com as análises de imagens médicas, na automação de processos hospitalares.