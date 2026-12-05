# Simulador de Custos Médicos – Análise de Sinistralidade em Planos de Saúde

**Autor:** Adriano Parente Machado <br>
**Área:** Análise de Dados e Business Intelligence

🔗 [Acesse a aplicação online](https://simulador-custos-medicos.streamlit.app) | 📊 [Veja o dashboard no Power BI](https://app.powerbi.com/view?r=eyJrIjoiOWM4MmViZWQtNWQxOS00NGY4LTliNjgtYWZhNjI5OWMxMTg5IiwidCI6ImI3MDVjNDQ4LTRiYTAtNDgzNi1iYWI2LWE4YTFlNjljY2UyZiJ9)

---

## Sobre o projeto

**Estudo de caso.** Uma empresa do ramo alimentício, com mais de 20 mil colaboradores no Brasil, viu o custo do plano de saúde aumentar e fez uma pesquisa interna com 1.338 colaboradores sorteados aleatoriamente. A hipótese da área de Benefícios era que fumo e obesidade elevam esse custo. A análise e a solução aqui apresentadas foram desenvolvidas de forma independente, a partir de um projeto prático da formação da Preditiva, para responder a duas perguntas:

1. Quais fatores estão mais relacionados ao custo do plano de saúde?
2. Que ações preventivas a empresa pode adotar para reduzir esse custo?

O projeto analisa os principais fatores que impulsionam os custos e transforma essa análise em ferramentas úteis para RH e gestão de orçamento: um modelo preditivo de custos, um simulador web e um painel executivo no Power BI.

O trabalho passou por três etapas:

1. **Análise exploratória em Python** — entender o comportamento dos dados e identificar os principais direcionadores de custo.
2. **Painel no Power BI** — visualização executiva dos indicadores da carteira.
3. **Modelo preditivo + aplicação web** — um modelo de machine learning integrado a um app em Streamlit, para simular o custo de um novo colaborador com base no seu perfil.

## Perguntas de negócio e respostas

> Os 1.337 registros são uma **amostra** dos colaboradores, não a carteira inteira. Os totais em R$ do painel (custo total, simulação de economia) se referem à amostra.

### Pergunta 1: quais fatores mais se relacionam com o custo?

Percentual da variação do custo explicado por cada fator, **isoladamente** (eta² para variáveis categóricas, r² para numéricas):

| Fator | Variação do custo explicada |
|---|---|
| **Tabagismo** | **62,0%** |
| **Idade** | **8,9%** |
| Faixa de IMC (IMC contínuo: 3,9%) | 4,7% |
| Número de filhos | 1,2% |
| Região | 0,7% |
| Sexo | 0,3% |

Leitura: o **tabagismo** é, de longe, o fator mais associado ao custo. A **idade** vem em segundo, à frente da obesidade quando analisada isoladamente. A obesidade pesa sobretudo **em combinação com o tabagismo** (ver "Recomendações de negócio"). Região, sexo e filhos praticamente não separam os custos.

### Pergunta 2: quais ações preventivas?

Resumo (detalhes em "Recomendações de negócio"): programa de cessação do tabagismo, com prioridade para fumantes com obesidade; ações de controle de peso; acompanhamento preventivo por faixa etária; e não segmentar ações por região, sexo ou número de filhos.

## Os dados

- **Fonte:** base do projeto prático da formação da plataforma educacional Preditiva (estudo de caso), usada aqui para fins de estudo e portfólio.
- **Volume:** 1.337 registros de colaboradores (a base original tinha 1.338).
- **Qualidade:** sem valores ausentes; um registro duplicado foi encontrado e removido na limpeza.
- **Variáveis:** idade, sexo, IMC, número de filhos, status de tabagismo, região e custo de saúde (variável-alvo).
- **Autodeclaração:** as características pessoais foram informadas pelos próprios colaboradores na pesquisa interna.

### Dicionário de dados

Arquivo `custo_saude.csv`, uma linha por colaborador.

| Coluna | Tipo | Descrição | Valores / intervalo |
|---|---|---|---|
| `Idade` | inteiro | Idade do colaborador, em anos | 18 a 64 |
| `Sexo` | texto | Sexo do colaborador | Masculino (675), Feminino (662) |
| `IMC` | decimal | Índice de Massa Corporal (kg/m²) | 15,96 a 53,13 |
| `Qte_Filhos` | inteiro | Número de filhos/dependentes | 0 a 5 |
| `Fumante` | texto | Status de tabagismo | Sim (274), Não (1.063) |
| `Região` | texto | Região do colaborador | Sudeste (364), Centro (325), Norte (324), Nordeste (324) |
| `Custo_Saude` | decimal | **Variável-alvo.** Custo de saúde do colaborador, em R$ | R$ 112,19 a R$ 6.377,04. A base não informa o período a que o valor se refere (ver Limitações) |
| `Classificacao_IMC` | texto | Faixa de IMC, derivada da coluna `IMC` | ver tabela abaixo |

**Faixas de IMC (`Classificacao_IMC`)**

| Faixa | Intervalo observado na base | Registros |
|---|---|---|
| Abaixo do normal | 15,96 a 18,34 | 20 |
| Peso normal (Ideal) | 18,50 a 24,89 | 222 |
| Sobrepeso | 24,97 a 29,83 | 377 |
| Obesidade Grau I | 29,90 a 34,87 | 398 |
| Obesidade Grau II | 34,90 a 39,82 | 226 |
| Obesidade Grau III | 39,90 a 53,13 | 94 |

> Cortes usados no notebook (`pd.cut`, limite inferior inclusivo): 18,5 / 24,9 / 29,9 / 34,9 / 39,9. São os limites publicados pela OMS arredondados a uma casa decimal. A OMS define as faixas a partir de 25, 30, 35 e 40, então os cortes daqui são ligeiramente mais baixos: com os valores exatos, 22 registros (1,6%) mudariam de faixa e o % de obesidade passaria de 53,7% para 52,8%.

**Cuidado com grupos pequenos:** "Abaixo do normal" tem só 20 pessoas (5 fumantes). Medianas de grupos com menos de 30 registros são indicativas, não conclusivas.

## Definição das métricas

| Métrica | Definição | Por que existe |
|---|---|---|
| **Total de Vidas** | Contagem de colaboradores | Tamanho da amostra no recorte filtrado |
| **Custo Mediano** | Mediana de `Custo_Saude` | Métrica principal. Não é distorcida pelos casos extremos |
| **Custo Médio** | Média de `Custo_Saude` | Apoio para provisionamento orçamentário (a média multiplicada pelas vidas dá o custo total) |
| **Custo Total** | Soma de `Custo_Saude` | Magnitude financeira da amostra |
| **% Fumantes** | Vidas fumantes ÷ total de vidas | Indicador de risco comportamental |
| **% Obesidade** | Vidas em Obesidade Grau I, II ou III ÷ total de vidas | Indicador de risco clínico |
| **Custo Mediano (Fumantes / Não Fumantes)** | Custo Mediano filtrado por status de tabagismo | Base para comparar os dois perfis |

**Mediana ou média?** A mediana é o valor do meio: metade dos colaboradores custa menos que R$ 938,62 e metade custa mais. A média (R$ 1.327,91) é 41% maior, porque uma parcela pequena de custos muito altos a puxa para cima. Por isso, o painel usa a mediana para mostrar o custo típico e comparar perfis. A média continua útil para orçamento: média × número de vidas = custo total.

## Análise exploratória

### Resumo estatístico do custo

| Estatística | Todos | Não fumantes | Fumantes |
|---|---|---|---|
| Registros | 1.337 | 1.063 | 274 |
| Mínimo | R$ 112 | R$ 112 | R$ 1.283 |
| 1º quartil | R$ 475 | R$ 399 | R$ 2.083 |
| **Mediana** | **R$ 939** | **R$ 735** | **R$ 3.446** |
| 3º quartil | R$ 1.666 | R$ 1.136 | R$ 4.102 |
| Máximo | R$ 6.377 | R$ 3.691 | R$ 6.377 |
| Média | R$ 1.328 | R$ 844 | R$ 3.205 |
| Desvio padrão | R$ 1.211 | R$ 599 | R$ 1.154 |

- **Distribuição assimétrica à direita** (assimetria de 1,52; coeficiente de variação de 0,91), com média 41% acima da mediana.
- **Os valores extremos não são aleatórios.** Pela regra do intervalo interquartil, são 139 casos acima de R$ 3.452 (10,4% da amostra), e **136 deles (98%) são fumantes**. A cauda de custos altos é, na prática, o grupo dos fumantes, e não uma coleção de eventos médicos isolados. Além disso, o menor custo entre fumantes (R$ 1.283) é maior que a mediana dos não fumantes (R$ 735).
- **Perfil da amostra:** idade média de 39 anos (18 a 64) e IMC médio de 30,7, com 54% dos colaboradores em algum grau de obesidade.

### Correlação e associação

Correlação das variáveis numéricas com o custo (e entre si):

| Variável | Correlação de Pearson | Correlação de Spearman |
|---|---|---|
| Idade | 0,30 | 0,53 |
| IMC | 0,20 | 0,12 |
| Número de filhos | 0,07 | 0,13 |

- A idade é a variável numérica mais correlacionada com o custo. A correlação é maior pelo método de Spearman (0,53) que pelo de Pearson (0,30), o que indica uma relação crescente, mas não linear.
- Idade, IMC e número de filhos são pouco correlacionados entre si (no máximo 0,11), então carregam informações independentes.
- Variáveis qualitativas (tabagismo, sexo, região, faixa de IMC) não entram nesse cálculo. A associação delas com o custo foi medida pela variação explicada, na tabela de "Perguntas de negócio e respostas".

## Principais achados

- **A média engana.** O gasto médio (R$ 1.328) é puxado para cima por casos extremos de sinistralidade. A mediana (R$ 939) representa melhor o comportamento típico da carteira, e foi a métrica adotada para decisões de negócio.
- **Tabagismo é o fator que mais pesa.** A mediana de custo do fumante (R$ 3.445,63) é **4,7 vezes** a do não fumante (R$ 734,57). Os fumantes são 20,5% das vidas e respondem por **49,5% do custo total**.
- **A cauda de custos altos é formada por fumantes.** Dos 139 casos acima do limite de valores extremos (R$ 3.452), 136 são fumantes. O custo extremo é um segmento identificável e acionável, não ruído.
- **Tabagismo e obesidade se potencializam.** O fumante com obesidade tem mediana de R$ 4.072, cerca de **6,4 vezes** a do não fumante com peso normal (R$ 634). Veja o detalhamento em "Recomendações de negócio".
- **A idade é o segundo fator.** A mediana de custo sobe de R$ 322 (18 a 29 anos) para R$ 1.263 (50 a 64 anos), **3,9 vezes**. O efeito é forte entre não fumantes (de R$ 271 para R$ 1.203, 4,4 vezes) e bem menor entre fumantes (de R$ 3.360 para R$ 4.370, 1,3 vez; grupos de 58 a 86 pessoas).
- **Os custos são concentrados.** Os 10% de vidas mais caras respondem por 31,8% do custo total, e os 20% mais caros por 51,6%.
- **Região, sexo e número de dependentes** têm correlação baixa com os picos de custo — não são bons preditores isoladamente.

## Recomendações de negócio

### Ações preventivas sugeridas (resposta à pergunta 2)

| Ação | Público prioritário | Base nos dados |
|---|---|---|
| Programa de cessação do tabagismo | Fumantes, com prioridade para os que têm obesidade (147 pessoas, 11% da amostra) | Fumantes: 20,5% das vidas e 49,5% do custo; 4,7x a mediana dos não fumantes |
| Programa de controle de peso (alimentação e atividade física) | Colaboradores com obesidade, principalmente fumantes | Obesidade soma pouco isolada e muito combinada ao tabagismo |
| Acompanhamento preventivo por faixa etária | 40 anos ou mais, principalmente não fumantes | A mediana de não fumantes sobe de R$ 271 para R$ 1.203 entre 18-29 e 50-64 anos |
| Medir o resultado | Toda a carteira | Piloto com indicadores antes/depois: % de fumantes, custo mediano e custo nas 10% vidas mais caras |

Região, sexo e número de filhos não devem orientar a segmentação das ações (diferenças pequenas ou sem padrão).

### 1. Tabagismo × obesidade: o efeito combinado é maior que a soma

Medianas de custo, em R$ (n = número de colaboradores):

| Perfil | Não fumante | Fumante |
|---|---|---|
| Peso normal | 634 (n=172) | 1.948 (n=50) |
| Obesidade (Graus I a III) | 806 (n=571) | 4.072 (n=147) |

Tomando o não fumante com peso normal como referência (R$ 634):

- Fumar, isoladamente, soma **+R$ 1.314**.
- Obesidade, isoladamente, soma **+R$ 173**.
- Somando os dois efeitos isolados, o esperado seria **+R$ 1.487**. O observado para quem tem os dois fatores é **+R$ 3.438, ou 2,3 vezes a soma**.

Ou seja, a obesidade pesa pouco para quem não fuma e muito para quem fuma. Isso indica que um programa de saúde teria mais retorno se priorizasse **fumantes com obesidade** (147 pessoas, 11% da amostra).

### 2. Simulação de economia com cessação do tabagismo

Estimativa do custo evitado se uma parte dos fumantes deixasse de fumar, usando a diferença entre o custo médio de fumantes (R$ 3.205) e de não fumantes (R$ 844), que é de R$ 2.361 por pessoa:

| Fumantes que deixam de fumar | Economia estimada | % do custo total |
|---|---|---|
| 5% (≈14 pessoas) | R$ 32,3 mil | 1,8% |
| 10% (≈27 pessoas) | R$ 64,7 mil | 3,6% |
| 20% (≈55 pessoas) | R$ 129,4 mil | 7,3% |

Em valores por colaborador da amostra, a redução de 10% equivale a **R$ 48 por colaborador**. Como a amostra é aleatória, o **percentual (3,6%)** é o número transferível para a empresa inteira. Em valores absolutos, o resultado precisa ser multiplicado pelo número real de colaboradores (por exemplo, com 20 mil pessoas, algo na ordem de R$ 970 mil no período da base), sempre como estimativa com margem de erro.

> **Limitação:** os valores estão na mesma unidade e no mesmo período (não informado) da base. É uma estimativa de ordem de grandeza. A diferença de médias não controla idade, IMC nem outros fatores, e a base é observacional, então não prova que parar de fumar causaria essa redução.

### 3. Monitorar a concentração, não só a média

Como 10% das vidas geram cerca de um terço do custo, o orçamento da carteira é sensível a poucos casos de alto custo. Acompanhar o percentual do custo nas 10% vidas mais caras ao longo do tempo é um indicador de risco financeiro complementar ao custo médio.

### Fatores sem efeito relevante isolado

Região (mediana entre R$ 880 e R$ 1.006), sexo (R$ 941 vs R$ 938) e número de filhos (sem tendência clara) não separam bem os custos, o que reforça que o foco da gestão deve estar em tabagismo e IMC.

## Modelo Preditivo

Foi utilizada uma **Regressão Linear**, treinada com 80% da base e validada nos 20% restantes.

| Métrica | Valor |
|---|---|
| R² (poder de explicação) | 0.80 |
| MAE (erro médio absoluto) | R$ 433,11 |
| RMSE (raiz do erro quadrático médio) | R$ 603,08 |

O modelo explica cerca de 80% da variação nos custos de saúde, com um erro médio de aproximadamente R$ 433 por colaborador — um resultado sólido considerando a simplicidade do modelo.

**Variáveis com maior peso no custo (coeficientes):**
- Ser fumante: +R$ 2.303,93
- Obesidade Grau II: +R$ 826,16
- Obesidade Grau III: +R$ 768,55
- Obesidade Grau I: +R$ 689,75

Esses coeficientes confirmam o que a análise exploratória já indicava: o tabagismo é, de longe, o maior direcionador de custo, e a obesidade vem logo depois entre as variáveis categóricas. Na análise isolada, a idade é o segundo fator mais associado ao custo (ver "Perguntas de negócio e respostas").

## Aplicação web

O simulador permite que gestores de RH estimem o custo de saúde de um novo colaborador a partir do seu perfil demográfico e clínico. O valor é estimado por colaborador, na mesma unidade e período da base de treino.

👉 [simulador-custos-medicos.streamlit.app](https://simulador-custos-medicos.streamlit.app)

![Demonstração da aplicação](images/aplicacao.gif)

## Dashboard (Power BI)

👉 [Abrir o dashboard interativo](https://app.powerbi.com/view?r=eyJrIjoiOWM4MmViZWQtNWQxOS00NGY4LTliNjgtYWZhNjI5OWMxMTg5IiwidCI6ImI3MDVjNDQ4LTRiYTAtNDgzNi1iYWI2LWE4YTFlNjljY2UyZiJ9)

O painel tem uma capa de navegação e três páginas. Os gráficos trazem um título que diz o que eles mostram e, na maioria, um subtítulo com a conclusão, calculado por medida DAX, então o texto se atualiza com os filtros.

![Capa do painel](<images/Capa.png>)

### 1. Visão Executiva: qual o tamanho do problema?

![Visão Executiva](<images/Visão Executiva.png>)

- **KPIs:** total de vidas, custo mediano, % de fumantes e % de obesidade.
- **Custo mediano por status de fumante:** o fumante custa 4,7x mais que o não fumante.
- **% das vidas x % do custo:** os fumantes são 20,5% das vidas e geram 49,5% do custo.
- **Principais conclusões:** três textos dinâmicos, também calculados por DAX.

### 2. Perfil de Risco: quem concentra o custo?

![Perfil de Risco](<images/Perfil de Risco.png>)

- **Faixa etária x status de fumante:** o custo cresce com a idade, sobretudo entre não fumantes.
- **Faixa de IMC x status de fumante:** entre fumantes, a mediana salta 85% do sobrepeso para a obesidade grau I.
- **Pareto por decil de custo:** as 10% vidas mais caras concentram 32% do custo.
- **Matriz IMC x fumante:** mediana e número de pessoas (n) por célula; valores em amarelo indicam n menor que 30.

### 3. Simulação: quanto se economizaria?

![Simulação](<images/Simulação.png>)

- **Parâmetro "e se?":** percentual de fumantes que deixam de fumar.
- **KPIs da simulação:** custo atual, economia simulada, custo projetado e % de economia.
- **Sensibilidade:** economia estimada para cada percentual de redução, de 0% a 50%.
- **Escala para a empresa:** estimativa a partir do número de colaboradores informado.
- **Premissas e limitações** descritas na própria página.

**Interatividade:** segmentações de região, sexo e dependentes, tooltips de página nos gráficos principais (n, mediana, média e participação do grupo) e navegação por ícones na barra lateral e na capa.

### Destaques técnicos (DAX e modelagem)

<details>
<summary><b>Medida que ignora o filtro certo (<code>% Fumantes</code>)</b></summary>

Num gráfico já dividido por status de fumante, `CALCULATE(..., Fumante = "Sim")` no numerador substitui o filtro da barra, mas o denominador continua filtrado. Resultado: a barra "Não" mostrava fumantes ÷ não fumantes. A correção faz o denominador ignorar o filtro de fumante também:

```dax
% Fumantes =
DIVIDE (
    CALCULATE ( [Total Vidas], Custo_Saude[Fumante] = "Sim" ),
    CALCULATE ( [Total Vidas], REMOVEFILTERS ( Custo_Saude[Fumante] ) ),
    0
)
```
</details>

<details>
<summary><b>Pareto com eixo desconectado (<code>Decis</code>)</b></summary>

O decil de custo é uma coluna calculada com `RANKX`. O eixo do gráfico vem de uma tabela própria (`Decis`, sem relacionamento), e cada medida aplica o seu filtro de decil na tabela de fatos:

```dax
Pareto % Acumulado =
VAR _d = MAX ( Decis[Decil] )
VAR _acum =
    CALCULATE (
        [Custo Total],
        REMOVEFILTERS ( Custo_Saude[Decil de Custo] ),
        Custo_Saude[Decil de Custo] <= _d
    )
VAR _total =
    CALCULATE ( [Custo Total], REMOVEFILTERS ( Custo_Saude[Decil de Custo] ) )
RETURN
    DIVIDE ( _acum, _total )
```
</details>

<details>
<summary><b>Simulação com parâmetro (<code>Economia Simulada</code>)</b></summary>

O percentual vem de uma tabela de parâmetro (`GENERATESERIES`), usada em uma segmentação. A economia usa a diferença de custo médio entre fumantes e não fumantes:

```dax
Economia Simulada =
[Fumantes] * [Redução Fumantes Valor] * [Dif Custo Médio Fumante]
```
</details>

📚 Documentação completa das medidas, com descrição e código DAX: [docs/dicionario_de_medidas.md](docs/dicionario_de_medidas.md).

Outros recursos: colunas calculadas para faixa etária e ordem do IMC (ordenação clínica dos eixos), tabela desconectada de cenários (atual x projetado), página de tooltip e formatação condicional na matriz.

### Como abrir o `.pbix` localmente

O relatório lê o CSV a partir de um parâmetro de pasta. Ao baixar o arquivo:

1. Baixe a pasta `dados/` do repositório para o seu computador.
2. No Power BI Desktop, vá em **Transformar dados → Gerenciar parâmetros**.
3. Em `Caminho_Pasta`, informe o caminho da pasta **terminando com barra invertida**, por exemplo `C:\projetos\health-cost-simulator\dados\`.
4. Clique em **Fechar e aplicar**.

Sem esse ajuste, a atualização dos dados retorna erro de arquivo não encontrado.

## Validação dos números

Os principais indicadores foram conferidos entre o Power BI (medidas DAX) e o Python (pandas), usando o mesmo arquivo `custo_saude.csv`:

| Indicador | Power BI (exibido) | Python |
|---|---|---|
| Total de vidas | 1.337 | 1.337 |
| Custo mediano | R$ 939 (valor exato: R$ 938,62) | R$ 938,62 |
| Custo mediano, fumantes | R$ 3.446 (valor exato: R$ 3.445,63) | R$ 3.445,63 |
| Custo mediano, não fumantes | R$ 735 (valor exato: R$ 734,57) | R$ 734,57 |
| % de fumantes | 20,49% | 20,49% |
| % de obesidade | 53,70% | 53,70% |
| % do custo total gerado por fumantes | 49,46% | 49,46% |

O painel exibe os valores em reais arredondados; os valores exatos conferem com os do Python.

Para reproduzir no notebook:

```python
df = pd.read_csv("dados/custo_saude.csv", sep=";", decimal=",")
print(len(df))
print(df["Custo_Saude"].median().round(2))
print(df.groupby("Fumante")["Custo_Saude"].median().round(2))
print((df["Fumante"] == "Sim").mean().round(4))
print(df["Classificacao_IMC"].str.startswith("Obesidade").mean().round(4))
print((df.loc[df["Fumante"] == "Sim", "Custo_Saude"].sum() / df["Custo_Saude"].sum()).round(4))
```

## Estrutura do Repositório

```
Power BI/           → relatório executivo (.pbix)
dados/              → bases usadas nas análises
models/             → modelo treinado (modelo_predicao_custos.pkl)
notebooks/          → análise exploratória e treinamento do modelo
docs/               → dicionário de medidas DAX
images/             → prints do painel e do app usados no README
app.py              → código principal da aplicação web
requirements.txt    → bibliotecas utilizadas na aplicação
```

## Como executar localmente

```bash
# Clone o repositório
git clone https://github.com/adrianopmachado/health-cost-simulator.git
cd health-cost-simulator

# Instale as dependências
pip install -r requirements.txt

# Rode a aplicação
streamlit run app.py
```

A aplicação abrirá automaticamente no navegador em `http://localhost:8501`.

## Stack utilizada

- **Python:** Pandas, Scikit-Learn e Joblib para construir e salvar o modelo preditivo.
- **Streamlit:** interface web e deploy em nuvem (Streamlit Community Cloud).
- **Power BI + DAX:** painel de 3 páginas com medidas DAX, tabelas de parâmetro (simulação "e se?"), tooltip de página e navegação por ícones.
- **UI:** tema escuro personalizado (paleta teal & beige).

## Limitações

- **Estudo de caso educacional.** O enunciado descreve uma amostra aleatória de uma empresa com mais de 20 mil colaboradores, mas a origem real dos dados não é verificável. Por isso, o modelo e as estimativas não devem ser usados para decisões financeiras reais de RH.
- **Base pequena.** O modelo foi treinado com 1.337 registros.
- **Dados autodeclarados.** Tabagismo, IMC e número de filhos foram informados pelos próprios colaboradores, então podem ter erro de declaração (por exemplo, subnotificação de tabagismo).
- **A base não informa o período do custo.** `Custo_Saude` é um valor em R$ por colaborador, sem data de referência, e o enunciado também não diz se é mensal, anual ou acumulado. Comparações entre perfis e proporções (4,7x, 49,5% do custo total) continuam válidas, mas os valores absolutos devem ser lidos como "R$ no período da base".
- **Associação não é causa.** A base é observacional, então os achados mostram relações, não efeitos de intervenções.
- **Um único algoritmo.** Foi testada apenas a Regressão Linear. Modelos não-lineares podem capturar melhor interações entre variáveis.
- **Generalização.** As previsões refletem os padrões da base de treino; podem não generalizar bem para perfis fora da faixa observada nos dados (ex: IMC muito extremo, idades muito altas).

## Próximos passos

**Análise e BI**
- Alinhar os cortes de IMC aos valores exatos da OMS (25 / 30 / 35 / 40) e reprocessar os indicadores.

**Fase Data Science**
- Aplicar validação cruzada para confirmar que as métricas do modelo são estáveis, e não dependem de uma única divisão entre treino e teste.
- Testar variáveis de interação (por exemplo, fumante x obesidade), já que a análise mostrou que a combinação dos dois fatores pesa mais do que a soma dos efeitos isolados.
- Comparar a Regressão Linear com outros algoritmos (Random Forest, Gradient Boosting) para avaliar ganhos de performance.
