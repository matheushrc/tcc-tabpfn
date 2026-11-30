# Dataset do Brasil

Dono do inventário, dos rótulos e das lacunas dos dados usados no TCC. Os dados ficam em `datasets/brasil/`, fora do git; o `README.md` dessa pasta tem os arquivos, as fontes e as contagens, e o `SHA256SUMS.txt`, os hashes. O escopo (alvo, classes e validação) está em D24 de `docs/decisoes-projeto.md`.

## Conteúdo

Camadas nacionais:
- **Processos minerários ativos:** 270.994 polígonos, com `SUBS`, `FASE` e `UF`. Fonte: ANM, SIGMINE, <https://dadosabertos.anm.gov.br/SIGMINE/PROCESSOS_MINERARIOS/BRASIL.zip>, listado em <https://dados.gov.br/dados/conjuntos-dados/sistema-de-informacoes-geograficas-da-mineracao-sigmine>.
- **Ocorrências minerais:** 36.484 pontos e 42.631 relações ocorrência–substância. Fonte: SGB, <https://geoportal.sgb.gov.br/server/rest/services/geologia/ocorrencias/MapServer>.
- **Geoquímica de baixa densidade:** 3.756 amostras de solo e 14.373 de sedimento de corrente, com cerca de 50 elementos. Fonte: SGB, <https://geoportal.sgb.gov.br/server/rest/services/gestaoterritorial/geoquimica_baixa_densidade/MapServer>.
- **Geologia:**
  - 1:1.000.000 do Brasil, com 46.712 polígonos. Fonte: SGB, <https://geoportal.sgb.gov.br/server/rest/services/geologia/litoestratigrafia_1000000/MapServer>;
  - 24 mapas estaduais, sem BA, PB e DF. O de MG tem 8.893 polígonos e 399 unidades. Fonte: SGB, <https://geoportal.sgb.gov.br/server/rest/services/geologia/litoestratigrafia_estados/MapServer>.
- **Estruturas geológicas:** 32.323 linhas. Fonte: SGB, <https://geoportal.sgb.gov.br/server/rest/services/geologia/Estruturas_GIS_Brasil_2004/MapServer>.
- **Drenagem:** 210.382 trechos da Base Cartográfica Contínua ao Milionésimo (BCIM 2016). Fonte: IBGE, <https://geoftp.ibge.gov.br/cartas_e_mapas/bases_cartograficas_continuas/bcim/versao2016/shapefile/bcim_2016_shapefiles_21-11-2018.zip>.
- **Limites estaduais:** 27 unidades da federação, malha de 2024. Fonte: IBGE, <https://geoftp.ibge.gov.br/organizacao_do_territorio/malhas_territoriais/malhas_municipais/municipio_2024/Brasil/BR_UF_2024.zip>.
- **Elevação:** NASADEM de 1" (cerca de 30 m), em 819 blocos de 1° × 1° que tocam o território brasileiro, com `.hgt` (elevação), `.num` (origem de cada pixel) e `.swb` (máscara de água), cerca de 6,7 GB. Fonte: NASA, <https://www.earthdata.nasa.gov/data/catalog/lpcloud-nasadem-hgt-001> (DOI 10.5067/MEASURES/NASADEM/NASADEM_HGT.001); o download exige conta no NASA Earthdata. É atributo opcional da ablação (D22). Substitui o SRTM do CGIAR-CSI, cuja licença proíbe a redistribuição (D03, D08).

Os shapefiles da ANM e do IBGE estão em SIRGAS 2000 (EPSG:4674); as camadas do SGB e o NASADEM, em WGS 84 (EPSG:4326). Integrá-los exige um sistema métrico comum para distâncias, áreas e margens de exclusão.

Material auxiliar:
- **USGS Spectral Library 7, reamostrada para o Sentinel-2:** 3.152 arquivos em `Assinaturas_Espectrais/usgs_splib07/`, extraídos de `usgs_splib07.zip` ([Kokaly et al., 2017](https://doi.org/10.5066/F7RR1WDJ)). Apoio fora do modelo (D03).
- **Bibliotecas do coorientador:** 27 bibliotecas ENVI, com 1.783 espectros (USGS, JPL, JHU, IGCP e vegetação), copiadas do software ENVI. Não são usadas (D03); conferência na seção Bibliotecas espectrais.
- **MapBiomas SoilData:** dois estudos de solo com reflectância, sem coordenadas utilizáveis.

## O que os rótulos informam

- **`SUBS` dos processos.** Cada registro tem uma substância cadastrada, com 326 valores distintos; 10.522 processos têm "DADO NÃO CADASTRADO". As fases vão de requerimento a concessão, e um processo não é necessariamente uma mina em operação. A [ANM descreve o SIGMINE como um cadastro de áreas de processos minerários](https://www.gov.br/anm/pt-br/assuntos/exploracao-mineral/sistemas-de-exploracao-mineral). A substância cadastrada não demonstra predominância, teor nem reserva na área. `AREA_HA` é área, e `ANO` é do processo, não da coleta.
- **Ocorrências do SGB.** São observações de campo. Locais sem registro são não rotulados, e não ausências.
- **Geologia.** Os litotipos são listas qualitativas da unidade cartografada, não proporções nem a rocha de cada pixel. Comparar com o mapa mede concordância com a cartografia. Milhões de pixels com o mesmo rótulo não são milhões de amostras independentes.
- **Geoquímica.** Os teores medem solo e sedimento de corrente, não a superfície observada pelo satélite. O valor associado a um pixel vem do ponto mais próximo ou de interpolação.

## Dados espectrais de satélite em tabela

A proposta não depende de análise visual de imagens. Cada ponto amostrado vira uma linha de tabela, com a reflectância de cada banda como coluna e o rótulo como alvo. Os metadados descrevem a banda (por exemplo, B4 centrada em cerca de 665 nm, com 10 m de resolução); a medição é a fração da luz daquela faixa que voltou do terreno e está nos pixels das imagens.

| ponto (lat, lon) | B2 | B3 | B4 | … | B12 | rótulo (`SUBS`) |
| --- | --- | --- | --- | --- | --- | --- |
| −19,95; −43,90 | 0,08 | 0,11 | 0,14 | … | 0,21 | Ouro |

Valores ilustrativos. A elevação, a unidade geológica e os teores geoquímicos entram como colunas adicionais (D22).

## Bibliotecas espectrais

Em uso (D03): a USGS Spectral Library 7 já reamostrada pelo USGS para as 13 bandas do Sentinel-2 (`s07SNTL2`), com as funções de resposta espectral de cada banda. Serve para:
- escolher bandas e índices espectrais (seção de construção do conjunto de dados brasileiro da metodologia);
- interpretar a ablação (D22);
- discutir os limites do sensor, comparando a curva de laboratório com a versão em 13 bandas.

As bibliotecas do coorientador não são usadas. São cópias das que acompanham o ENVI, e a IA as conferiu com as fontes oficiais em 22 de novembro de 2026:
- **USGS (`usgs_min`, `usgs_veg`, `igcp_4`):** iguais à versão 7 em 98% a 100% dos espectros pareados.
- **JPL e JHU:** iguais ao [ECOSTRESS](https://speclib.jpl.nasa.gov/), exceto 35% da JHU de minerais, que divergem por motivo não verificado.
- **Sem fonte conferida:** `veg_1dry`, `veg_2grn` e IGCP medidas fora do USGS.

Nenhuma biblioteca tem localidades brasileiras.

Um modelo treinado com espectros de laboratório reamostrados não equivale a um treinado com observações de satélite. Medições do mesmo espécime em instrumentos ou granulometrias diferentes devem ficar no mesmo grupo na avaliação.

## Campos para o treino

Levantamento da IA em 27 de novembro de 2026 sobre os arquivos de `datasets/brasil/`. É apoio às pendências 2 e 3 de `docs/decisoes-projeto.md`, não decisão do autor.

| Base | Campos prováveis | Com cautela | Fora do treino |
| --- | --- | --- | --- |
| ANM | `SUBS` (rótulo), `FASE` (confirmação, 15 valores), `USO` (filtro; 27 valores, "Construção civil" em 68.318 processos) | — | `AREA_HA`, `ANO`, `ULT_EVENTO`, `NOME`: administrativos, podem vazar o rótulo |
| Geoquímica (solo e sedimento) | Fe, Mn, Cu, Pb, Zn, Ni, Co, Cr, V, Al, Ce, La, Y, Th, U, Nb, Sc, Ba, Sr, Rb, Ga e Mo: preenchidos em quase 100% e com poucos valores no limite de detecção | Li, Ti, P, Zr, As e Sb (20% a 66% no menor valor no sedimento); Ca, Mg, K e Na | Au (99% no menor valor no sedimento), Pt, Re, Pd, Ta, Ge e Te (81% a 98%); granulometria do sedimento (`argila_pct`, `areia_pct`), preenchida em menos da metade |
| Geologia 1:1.000.000 | `ERA_MIN`/`ERA_MAX` (10 valores), `IDADE_MIN`/`IDADE_MAX` (numéricos, em Ma) | `LITOTIPOS` (520 termos, como colunas de presença dos mais frequentes) | `SIGLA` (2.331 valores, quase um identificador do local); `AMBIENTE_TECTONICO` (34% preenchido) |
| Ocorrências do SGB | `SUBSTANCIA_MINERAL` com `IMPORTANCIA` "Principal" (36.181) | `STATUS_ECONOMICO` (mina 7.479, garimpo 5.010, indeterminado 14.906) | — |

O menor valor positivo de cada elemento foi tomado como provável limite de detecção; o arquivo não marca os valores censurados. `METODO_GEOPOSICIONAMENTO` mostra que 13.843 ocorrências foram posicionadas em carta 1:250.000 e 14.083 por GPS.

Bandas, pela mediana dos espectros da USGS reamostrados para o Sentinel-2:

| Bandas | Feição | Minerais |
| --- | --- | --- |
| B2, B3, B4 | Reflectância sobe do azul ao vermelho; no cobre, cai no vermelho | Hematita, goethita, jarosita; malaquita, crisocola |
| B8, B8A | Lado da absorção do ferro perto de 0,9 µm | Goethita |
| B5, B6, B7 | Queda em B6 entre B5 e B7 | Monazita, bastnaesita (terras raras) |
| B11, B12 | Queda de B11 para B12 (Al-OH) | Caulinita, montmorilonita, alunita, muscovita, lepidolita |
| Todas | Reflectância perto de 0,06 e quase plana | Pirita, cassiterita, ilmenita, pirolusita |

As bandas B1, B9 e B10 têm 60 m e ficam como candidatas fracas. Os espectros são de minerais puros em laboratório; misturas, solo e vegetação reduzem as feições na imagem.

Leitura da IA (27 de novembro de 2026), sem decisão do autor: índices candidatos são B4/B2 (óxidos de ferro), B11/B12 (argilas e micas, Al-OH) e a queda de B6 em relação a B5 e B7 (terras raras).

## Lacunas

| Lacuna | Situação |
| --- | --- |
| Reflectância Sentinel-2 (L2A, B2–B12) | Não obtida. Dado público (Copernicus Data Space ou Google Earth Engine). |
| Lineamentos geofísicos | Sem camada nacional equivalente. A aerogeofísica do SGB está em <https://geoportal.sgb.gov.br/server/rest/services/geofisica/aerogeofisica/MapServer>, em rasters por projeto. |
| Posição das ocorrências | Parte das ocorrências foi posicionada em carta 1:250.000 (levantamento da IA, 27 de novembro de 2026; contagens em Campos para o treino); o critério de posição na validação depende de decisão do autor. |
| Teor de ouro | 99% dos valores no sedimento ficam no menor valor positivo (levantamento da IA, 27 de novembro de 2026; ver Campos para o treino); o uso como atributo ou alvo depende de decisão do autor (D09, pendência 2). |
| Validação de lítio e terras raras | Como substância principal, as ocorrências do SGB têm só 34 de lítio e 14 de terras raras. |

## Qualidade

- Os binários espectrais têm tamanhos compatíveis com os cabeçalhos e nenhum valor não finito.
- Antes de normalizar, conferir:
  - valores negativos em bibliotecas de solo e vegetação;
  - valores acima de um na IGCP e na USGS;
  - comprimentos de onda fora de ordem na biblioteca de neve.
- As contagens das camadas nacionais conferem com o total informado por cada serviço.
- Não houve extração de imagens, ajuste de modelos nem validação preditiva.
