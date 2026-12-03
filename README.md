# Algoritmos genéticos

## Sumário

- [O que são algoritmos genéticos?](#o-que-são-algoritmos-genéticos)
- [Implementação geral](#implementação-geral)
- [Etapas do algoritmo genético](#etapas-do-algoritmo-genético)
- [Técnicas para melhorar eficiência do algoritmo](#técnicas-para-melhorar-eficiência-do-algoritmo)
- [Tipos de Algoritmos genéticos](#tipos-de-algoritmos-genéticos)
- [Base de Dados](#base-de-dados)
- [Funções Benchmark](#funções-de-benchmark)
- [Representação de cromossomos](#representação-dos-cromossomos)
- [Conversão de valores binários para reais](#conversão-de-valores-binários-para-reais)
- [Algoritmos Selecionados](#algoritmos-selecionados)
- [Base de Dados Utilizados](#bases-de-dados-utilizados)
- [Resultados dos Experimentos](#resultado-dos-experimentos)
- [Glossário](#glossário)

## O que são algoritmos genéticos?

Algoritmos genéticos são práticas para solucionar problemas de análise combinatória complexos em algoritmos com lógica similar a uma forma que a genética funciona

### Implementação geral

A forma que ela é implementada depende especialmente de qual é o problema que espera-se ser solucionado. Portanto, a aplicação destes algoritmos são personalizadas de acordo com o problema que se busca solucionar.

Para um algoritmo ser genético, é necessário que ele possua os seguintes elementos:
- Uma população¹ inicial;
- Que cada indiviuo² seja analisado individualmente e convertido em um cromossomo³;
- Possuir um critério de parada de acordo com a aptidão⁴ do indivíduo analisado.
Enquanto o critério não for alcançado, deve ser feito:  
    - Realizar o crossover⁵ e mutações⁶;
    - Manter as características dos individuos mais aptos nas combinações posteriores;
    - Armazenar esses indivíduos cruzados/mutados como uma nova população;
    - Refazer a análise de cada indivíduo dessa nova população;

### Etapas do algoritmo genético
![gráfico de etapas do algoritmo genético](./utils/imgs_readme/grafico_etapas_genetico.png)

### Técnicas para melhorar eficiência do algoritmo

Para melhorar um algoritmo genético e alcançar o resultado ótimo de forma mais eficiente (ou então, o mais próximo do ótimo), existem duas técnicas que podem ser usadas:

- **Elitismo**: Crossover e mutação podem destruir o melhor indivíduo. O elitismo copia o melhor para a geração seguinte, mantendo as características com maior aptidão nas seguintes gerações;

- **Técnicas de parada**: cada problema vai necessitar de uma técnica de parada diferente para conseguir um resultado de forma mais rápida, gastando menos recursos ou mais próximo do ótimo. Algumas dessas técnicas são de acordo com: Número de gerações; solução encontrada (quando conhecida); perda de diversidade; convergência (sem melhora da aptidão nas últimas k gerações).

## Tipos de Algoritmos Genéticos

Existem vários tipos de algoritmos genéticos que possuem estruturas diferentes para determinados casos. O caso utilizado deve ser escolhido de acordo com o problema, que também permite a mesclagem de dois ou mais algoritmos. Alguns exemplos são:
- **Caixeiro Viajante (TSP)**: Encontrar a rota de menor distância que visita todas as cidades e retorna à origem.
- **Mochila 0/1 (Knapsack)**: Escolher quais itens irão para a mochila com capacidade limitada, buscando maximizar o lucro dos itens selecionados, respeitando a capacidade da mochila.
- **Coloração de Grafos**: Minimizar a quantidade de cores utilizadas, evitando conflitos entre vértices adjacentes.
- **Funções de Benchmark**: Encontrar o mínimo global das funções Sphere, Rastrigin e Rosenbrock.

### Base de Dados
As bases de dados utilizadas para estas analises foram:

| Problema | Repostitório | Exemplos
| --- | --- | --- | 
| Caixeiro Viajante (TSP) | https://comopt.ifi.uni-heidelberg.de/software/TSPLIB95/tsp/tspindex.html| eil51, berlin52, st70, eil76, kroA100
| Mochila 0/1 | https://people.sc.fsu.edu/~jburkardt/datasets/knapsack_01/knapsack_01.html | Cinco instâncias com diferentes quantidades de itens e capacidades
| Coloração de Grafos | https://mat.tepper.cmu.edu/COLOR/instances.html | myciel3, myciel4, myciel5, myciel6, myciel7

## Funções de Benchmark

As funções utilizadas para calcular o benchmarek são:

| Função | Equação | Solução ótima | Valor mínimo |
| --- | --- | --- | --- |
| Sphere (1D) | 𝑓(𝑥) = 𝑥² | 𝑥* = 0 | 0 |
| Rastrigin (1D) | 𝑓(𝑥) = 10 + 𝑥² − 10 cos(2π𝑥) | 𝑥* = 0 | 0 |
| Rosenbrock (2D) | 𝑓(𝑥₁, 𝑥₂) = 100(𝑥₂ − 𝑥₁²)² + (1 − 𝑥₁)² | 𝑥₁* = 1, 𝑥₂* = 1 | 0 |

### Representação dos Cromossomos

As funções deverão utilizar cromossomos com representação binária.
- **Sphere e Rastrigin**: O cromossomo deverá representar uma única variável (por exemplo: 𝑥).
- **Rosenbrock**: O cromossomo deverá representar obrigatoriamente duas variáveis (por exemplo: 𝑥₁ e 𝑥₂).

Por exemplo (para a função Rosenbrock), utilizando 10 bits para cada variável:
![Explicação de variáveis Rosenbrock](./utils/imgs_readme/explicacao-variavel-rosenbrock.png)

### Conversão de valores binários para reais 
Para utilizar um Algoritmo Genético na otimização de funções matemáticas, é necessário converter o cromossomo binário em um valor real dentro do intervalo de busca definido.

A conversão é realizada pela fórmula:

$$
x = - a + \frac{d}{2^n - 1} . (b - a)
$$

Onde:
- 𝑎: limite inferior do intervalo.
- 𝑏: limite superior do intervalo.
- 𝑑: valor decimal do cromossomo binário.
- 𝑛: quantidade de bits do cromossomo.
- 𝑥: valor real obtido.


## Algoritmos Selecionados

### Caixeiro Viajante

O algoritmo do Caixeiro Viajante consiste em encontrar a melhor rota possível em um grafo completo, levando em conta a distância entre uma cidade e outra.

- **Fórmula de Aptidão:**

$$d = \text{round}\left(\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}\right)$$

- **Método de seleção de indivíduos para próximas gerações:** torneio com elitismo

- **Método de corte para crossover:** separando o cromossomo em 4 partes iguais, resultado em 25% de alelos em cada parte

### Mochila 0/1

O algoritmo do Mochila, consiste em encontrar a melhor combinação binária de itens disponíveis para maximizar o lucro total, respeitando o limite de capacidade da mochila e utilizando reparo heurístico para garantir soluções viáveis.

- **Fórmula de Aptidão:**

$$f(x) = \begin{cases} \sum_{i=1}^{n} p_i x_i, & \text{se } \sum_{i=1}^{n} w_i x_i \le C \\ -\infty, & \text{caso contrário} \end{cases}$$

- **Método de seleção de indivíduos para próximas gerações:** torneio ($k = 3$) com elitismo (preservando os 2 melhores indivíduos)

- **Método de corte para crossover:** corte de um único ponto aleatório, trocando os segmentos entre os dois cromossomos pais (seguido de mutação bit-flip e reparo guloso pela razão lucro/peso)


## Bases de Dados Utilizados 

### Caixeiro Viajante

- berlin52
- eil101
- kroA100
- rat99
- st70

### Mochila 0/1

- p01
- p02
- p03
- p04
- p05

## Resultado dos Experimentos 

### Mochila 0/1

O algoritmo genético executado em 5 sementes (0 a 4) com população de 10 indivíduos, 10 gerações, taxa de cruzamento 0,3, taxa de mutação de 0,13, torneio de tamanho 3 e elitismo de 2 indivíduos alcançou o lucro ótimo conhecido em todas as 5 instâncias (p01 a p05) com 100% de soluções viáveis respeitando a fórmula fitness e as penalidades

| Instância | Itens | Capacidade | Lucro Médio | Lucro Máximo | Desvio Padrão | Lucro Ótimo | Viabilidade | Tempo Médio (s) | Melhor Cromossomo | Peso Final |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| **p01** | 10 | 165.0 | 309.0 | 309.0 | 0.0 | 309.0 | 100.0% | 0.0069 | `[1 1 1 1 0 1 0 0 0 0]` | 165.0 / 165.0 |
| **p02** | 5 | 26.0 | 51.0 | 51.0 | 0.0 | 51.0 | 100.0% | 0.0040 | `[0 1 1 1 0]` | 26.0 / 26.0 |
| **p03** | 6 | 190.0 | 148.4 | 150.0 | 2.2 | 150.0 | 100.0% | 0.0051 | `[1 1 0 0 1 0]` | 190.0 / 190.0 |
| **p04** | 7 | 50.0 | 106.6 | 107.0 | 0.9 | 107.0 | 100.0% | 0.0046 | `[1 0 0 1 0 0 0]` | 50.0 / 50.0 |
| **p05** | 8 | 104.0 | 899.2 | 900.0 | 1.1 | 900.0 | 100.0% | 0.0035 | `[1 0 1 1 1 0 1 1]` | 104.0 / 104.0 |

- **Convergência constante nas instâncias menores(p01 e p02):** O algoritmo atingiu o valor ótimo em todas as 5 execuções, resultando em desvio padrão igual a 0,0, mesmo utilizando apenas 10 indivíduos e 10 gerações

- **Variação entre sementes(p03, p04 e p05):** Como o teste utilizou apenas 10 indivíduos e 10 gerações, houve uma pequena oscilação na média entre as sementes, mas a melhor execução sempre encontrou o ótimo global, caso fossem utilizados mais indivíduos ou gerações, o desvio padrão sempre daria 0 porcausa do elitismo, mas aumentaria muito o tempo de execução.

- **Uso total da capacidade:** Em todas as instâncias, a melhor solução encontrada preencheu exatamente 100% da capacidade máxima da mochila sem violações.

## Glossário
**População¹**: o conjunto de dados que serão analisados. Ele depende do tipo de indivíduo que será analisado e do tipo de dado que pertence a população. Por exemplo: um dicionário pode ser uma população, desde que os indivíduos sejam cada valor dentro deste dicionário, mas um valor int, float, double, etc. não pode ser uma população. Uma população pode ter indivíduos com tipagens diferentes entre si, embora não seja uma boa prática.

**Indivíduo²**: Um elemento que será feito as análises e mutações/crossovers. Ele pode ser qualquer tipo de dado, desde que existam outros indivíduos onde ele não englobe os outros. Por exemplo: um int, float, double, string são indivíduos em todos os casos. Entretanto, uma lista ou dicionário pode ser um indivíduo desde que a população tenha outras listas e dicionários semelhantes a eles.

**Cromossomo³**: estrutura de dados que representa uma solução, ou seja, a decomposição do indivíduo em um valor significativo (vetor de reais, de inteiros, cadeia de bits)

**Aptidão⁴**: nota que avalia quão boa é a solução; pode ser a própria função objetivo (que determina o ponto de parada) ou basear-se no ranking de elementos mais condizentes com a solução ideal.

**Crossover⁵**: é o cruzamento de cromossomos de um indivíduo com outro, normalmente feito ao cortar um vetor em duas ou mais partes e gerar dois novos indivíduos com as partes dos indivíduos pais cruzadas entre si.

**Mutações⁶**: é o ato de alterar aleatóriamente um nos elementos do cromossomo. Ele deve ser feito na medida correta, pois mutar um indivíduo o tempo todo faz com que as características boas dos pais que gera uma alta aptidão sejam perdidos, mas nunca usar pode fazer com que o algoritmo fique preso e longe do resultado ideal.