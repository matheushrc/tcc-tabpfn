# 1 INTRODUÇÃO

## 1.1 APRESENTAÇÃO

Nos últimos anos, estudos têm aplicado aprendizado de máquina (_machine learning_) a dados de sensoriamento remoto para apoiar o mapeamento geológico e a estimativa de informações geoquímicas. Um estudo combinou dados Landsat-8 e Sentinel-2 com análises geoquímicas para estimar a concentração de ouro em uma instalação de rejeitos (Zhang et al., 2023: <https://doi.org/10.1016/j.aiig.2023.01.005>). O sensoriamento remoto permite observar grandes áreas, inclusive locais de difícil acesso, e pode ajudar a selecionar pontos para investigação posterior. As previsões obtidas, contudo, precisam ser verificadas com dados geológicos e análises físicas.

As informações espectrais registradas por sensores remotos dependem da interação entre a radiação eletromagnética e os materiais presentes na superfície terrestre. Características de absorção, como posição e profundidade, podem estar relacionadas à composição dos materiais; estudos também mostram relações entre dados espectrais e variáveis geoquímicas, embora essa relação dependa do sensor, da superfície observada e dos dados de referência (Bai e Zhao, 2023: <https://www.mdpi.com/2072-4292/15/4/930>; Zhang et al., 2023: <https://doi.org/10.1016/j.aiig.2023.01.005>).

O _Tabular Prior-data Fitted Network_ (TabPFN) é um _foundation model_ para dados tabulares, pré-treinado com conjuntos de dados sintéticos. Durante a inferência, recebe os exemplos de treinamento como contexto para fazer previsões sobre novos exemplos, podendo ser aplicado a tarefas de classificação e regressão sem que seus parâmetros precisem ser treinados do zero para cada conjunto de dados (Hollmann et al., 2025: <https://www.nature.com/articles/s41586-024-08328-6>). Nesse estudo, o modelo apresentou desempenho superior aos métodos comparados em conjuntos tabulares com até 10 mil amostras. A versão 3.5, utilizada neste trabalho, amplia o limite recomendado para 1 milhão de amostras (Prior Labs, 2026: <https://arxiv.org/abs/2609.17895>). Aplicações recentes já investigam o TabPFN em problemas próximos, como a previsão de propriedades do solo a partir de dados espectrais e a caracterização geotécnica (<https://arxiv.org/html/2608.00608v1>; <https://doi.org/10.1016/j.geoai.2025.100040>). Esses estudos mostram que o uso do modelo em dados relacionados ao solo e à geociência já começou. Ainda assim, permanece relevante investigar seu comportamento na previsão de ocorrências minerais e na predição de composição química usando dados espectrais obtidos por satélite, objetivos específicos deste trabalho.

Este trabalho propõe-se a avaliar o desempenho do TabPFN na previsão de ocorrências minerais e na predição da composição química a partir de dados espectrais de satélite. Para preparar os dados, pretende-se integrar bases públicas nacionais de áreas brasileiras mapeadas e em exploração, como os processos minerários registrados em todo o país e as ocorrências minerais, as análises geoquímicas e o mapa geológico nacional, na escala 1:1.000.000, do Serviço Geológico do Brasil, já obtidas e em fase de inspeção, associando coordenadas, registros de ocorrências minerais e medidas laboratoriais compatíveis aos valores de reflectância de imagens Sentinel-2. A seleção das imagens e das amostras deverá considerar sua correspondência espacial e temporal e as condições da superfície observada.

A definição dos alvos dependerá da disponibilidade de referências adequadas: a composição química corresponde a teores de elementos ou óxidos medidos em laboratório, que não serão interpretados como proporções de minerais. Também será verificado se os registros de ocorrência provêm de observações geológicas, como ocorrências descritas em campo e áreas em lavra, ou apenas de registros administrativos, como requerimentos de pesquisa, que não comprovam a presença do minério. Como o sensor registra apenas a superfície, a previsão de ocorrências se baseará em indícios superficiais, sem comprovar depósitos em profundidade. A avaliação pretende considerar a distribuição espacial dos dados, testando os modelos em blocos do território brasileiro não utilizados no ajuste. Busca-se verificar o potencial de apoio à triagem inicial de áreas para investigação e disponibilizar no Kaggle os conjuntos derivados cuja redistribuição seja permitida, preservando a procedência e os procedimentos de preparação.

## 1.2 PROBLEMA DE PESQUISA

Em que medida o TabPFN pode prever ocorrências minerais e predizer a composição química a partir de dados espectrais de satélite associados a referências geológicas e laboratoriais, e qual é seu desempenho em áreas do Brasil não utilizadas no ajuste?

## 1.3 HIPÓTESE DE PESQUISA

A hipótese principal deste trabalho é que os dados espectrais de satélite, associados a referências adequadas, permitem ao TabPFN produzir previsões de ocorrência mineral e composição química com capacidade preditiva mensurável em amostras não utilizadas no ajuste do modelo. O potencial de apoio à priorização de áreas para investigação será discutido considerando os erros, a incerteza e as limitações observadas.

## 1.4 OBJETIVOS

### 1.4.1 Objetivos gerais

Avaliar o desempenho e a generalização do TabPFN na previsão de ocorrências minerais e na predição da composição química a partir de dados espectrais de satélite associados a referências geológicas e laboratoriais do Brasil.

### 1.4.2 Objetivos específicos

Para alcançar o objetivo geral, são definidos os seguintes objetivos específicos:

a) selecionar e preparar bases geológicas e geoquímicas nacionais, verificando procedência, materiais, métodos, unidades, coordenadas e referências disponíveis para cada tarefa;

b) construir conjuntos tabulares pela integração espacial das referências selecionadas com valores de reflectância de imagens Sentinel-2, considerando compatibilidade temporal, resolução espacial e condições da superfície;

c) aplicar o TabPFN à previsão de ocorrências minerais e à predição da composição química nos conjuntos que possuam referências adequadas, documentando as limitações dos alvos disponíveis;

d) avaliar as previsões com métricas apropriadas e validação cruzada por blocos espaciais em todo o Brasil;

e) disponibilizar no Kaggle os conjuntos derivados cuja redistribuição seja autorizada pelas fontes, acompanhados de documentação sobre procedência, transformações e limitações;

f) analisar o potencial e as limitações das previsões para apoiar a priorização de áreas para investigação física.

## 1.5 JUSTIFICATIVA

O Brasil detém a segunda maior reserva de terras raras do mundo, mas responde por apenas 1% da produção global; além disso, apenas 30% do território brasileiro está mapeado (fonte original: <https://g1.globo.com/jornal-nacional/noticia/2026/07/11/brasil-tem-2a-maior-reserva-de-terras-raras-do-mundo-mas-so-1percent-da-producao-global.ghtml>). Esse cenário tem levado o poder público a atuar diretamente sobre a lacuna: em setembro de 2026, o governo federal sancionou uma política nacional voltada à ampliação da pesquisa, extração e processamento de minerais críticos e estratégicos, prevendo até R$ 7 bilhões em instrumentos de incentivo e um aumento expressivo — de R$ 8 milhões para R$ 300 milhões — no orçamento destinado à investigação do subsolo brasileiro (fonte original: <https://www.jornalhoraextra.com.br/destaques/brasil-cria-politica-para-ampliar-producao-de-minerais-criticos>). Nesse contexto, o desenvolvimento de métodos mais eficientes para a previsão de ocorrências minerais e a predição de composição química a partir de dados de sensoriamento remoto se torna especialmente relevante, uma vez que pode contribuir para acelerar o mapeamento geológico do país e subsidiar decisões estratégicas relacionadas à exploração desses recursos.

O TabPFN será investigado por ser um modelo voltado para dados tabulares, como os formados por bandas espectrais e índices de sensoriamento remoto. Assim, o trabalho busca verificar se essa abordagem pode apoiar o mapeamento inicial de áreas de interesse, sem substituir a confirmação geológica e ambiental em campo (fonte original: <https://www.nature.com/articles/s41586-024-08328-6>).

A avaliação em blocos espaciais de todo o Brasil também permite investigar a transferência do modelo para condições não representadas no ajuste. Barkov et al. (2026) reconhecem que coleções obtidas com métodos e instrumentos distintos introduzem variabilidade e que o desempenho em regiões ou instrumentos diferentes exige avaliação adicional; seus resultados não demonstram que a diversidade de sensores, por si só, melhora a predição (fonte original: <https://arxiv.org/html/2608.00608v1>). Neste trabalho, o uso de bases nacionais e de uma fonte orbital comum busca construir conjuntos comparáveis entre as regiões do país para testar a generalização espacial. A documentação e a disponibilização dos derivados permitidos podem contribuir para a reprodução dos experimentos, independentemente de ser observado ganho de desempenho.

Do ponto de vista legal e institucional, o mapeamento de informações geológicas e minerais está relacionado às atribuições da Agência Nacional de Mineração (ANM), criada pela Lei nº 13.575/2017 para promover a gestão dos recursos minerais da União, além de regular e fiscalizar as atividades de aproveitamento desses recursos (fonte original: <https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/lei/l13575.htm>). O Plano Nacional de Mineração 2050 também reconhece a necessidade de ampliar o conhecimento geológico do território brasileiro e destaca a importância dos minerais críticos e estratégicos para a transição energética, a segurança alimentar, a tecnologia e a soberania nacional (documento original, publicado em 2026: <https://www.gov.br/mme/pt-br/assuntos/secretarias/geologia-mineracao-e-transformacao-mineral/pnm-2050/sobre-o-pnm-2050/pnm-2050_digital.pdf>; página institucional: <https://www.gov.br/mme/pt-br/assuntos/secretarias/geologia-mineracao-e-transformacao-mineral/pnm-2050/sobre-o-pnm-2050>). Portanto, uma ferramenta de triagem baseada em dados espectrais pode contribuir para organizar etapas iniciais de investigação, embora não substitua os procedimentos legais, ambientais e técnicos exigidos para a pesquisa e a lavra mineral.

Em termos práticos, a prospecção tradicional depende de levantamentos de campo, análises laboratoriais e deslocamento de equipes, atividades que podem ser demoradas e custosas quando aplicadas a grandes áreas. O uso de sensoriamento remoto associado a modelos preditivos permite analisar uma quantidade maior de pontos e indicar onde a coleta física pode ser mais informativa. Dessa forma, o resultado esperado não é confirmar a existência de uma jazida, mas apoiar a seleção de áreas para investigação posterior.
