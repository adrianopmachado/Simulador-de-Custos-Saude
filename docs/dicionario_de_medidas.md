# Dicionário de medidas (Power BI)

Documentação das medidas DAX do painel **Health Analytics**. As descrições e o código vêm do próprio modelo (`Power BI/Projeto - Health Analytics.pbix`), organizados pelas mesmas pastas de exibição.

## Visão geral do modelo

| Tabela | Tipo | Papel |
|---|---|---|
| `Custo_Saude` | Fatos | Um colaborador por linha (1.337 registros) |
| `Medidas` | Medidas | Tabela vazia que agrupa as medidas DAX |
| `Decis` | Desconectada | Eixo do gráfico de Pareto (decis de 1 a 10) |
| `Cenários` | Desconectada | "Atual" e "Projetado", para o gráfico de custo atual x projetado |
| `Redução Fumantes` | Parâmetro | Percentual de fumantes que deixam de fumar (0% a 50%) |
| `Nº Colaboradores` | Parâmetro | Número de colaboradores da empresa (1.000 a 60.000) |

O modelo não tem relacionamentos: há uma tabela de fatos e tabelas auxiliares desconectadas, cujos valores são lidos pelas medidas com `MAX` ou `SELECTEDVALUE`.

## Índice de medidas

| Pasta | Medida | Descrição | Aparece em |
|---|---|---|---|
| `1. Indicadores base` | **Total Vidas** | Número de colaboradores no recorte de filtro atual. É o "n" das comparações. | Visão Executiva, Perfil de Risco, Tooltip Perfil |
| `1. Indicadores base` | **% Fumantes** | Fumantes ÷ todas as vidas do recorte. O denominador ignora o filtro de Fumante, então a medida funciona também em visuais divididos por status de fumante. | Visão Executiva |
| `1. Indicadores base` | **% Obesidade** | Vidas em Obesidade Grau I, II ou III ÷ total de vidas. | Visão Executiva |
| `1. Indicadores base` | **Custo Mediano** | Mediana do custo de saúde. Métrica principal para o colaborador típico, pois não é distorcida pelos custos extremos. | Visão Executiva, Perfil de Risco, Tooltip Perfil |
| `1. Indicadores base` | **Custo Total** | Soma do custo de saúde no recorte. Magnitude financeira da amostra. | Simulação |
| `1. Indicadores base` | **Custo Médio** | Média do custo de saúde. Usada para estimar o custo total (média × vidas) e na simulação. | Tooltip Perfil |
| `2. Fumantes (comparação)` | **Custo Mediano (Fumantes)** | Mediana de custo calculada só entre fumantes, independentemente do filtro de Fumante do visual. | apoio a outras medidas |
| `2. Fumantes (comparação)` | **Custo Mediano (Não Fumantes)** | Mediana de custo calculada só entre não fumantes, independentemente do filtro de Fumante do visual. | apoio a outras medidas |
| `2. Fumantes (comparação)` | **Multiplicador Fumante** | Mediana de custo dos fumantes ÷ mediana dos não fumantes. Referência na base completa: 4,7. | apoio a outras medidas |
| `2. Fumantes (comparação)` | **% Vidas** | Participação do grupo (status de fumante) no total de vidas do recorte. | Visão Executiva |
| `2. Fumantes (comparação)` | **% do Custo** | Participação do grupo (status de fumante) no custo total do recorte. | Visão Executiva |
| `2. Fumantes (comparação)` | **% Custo Fumantes** | Participação dos fumantes no custo total do recorte. Referência na base completa: cerca de 49,5%. | apoio a outras medidas |
| `2. Fumantes (comparação)` | **% do Grupo** | Quanto o grupo do visual (por exemplo, não fumantes) representa dentro da categoria (faixa etária, faixa de IMC). Usada no tooltip. | Tooltip Perfil |
| `3. Concentração (Pareto)` | **% Fumantes no Decil 1** | Percentual de fumantes entre as 10% vidas mais caras da amostra. Referência: cerca de 98%. | apoio a outras medidas |
| `3. Concentração (Pareto)` | **Pareto % Decil** | Percentual do custo total concentrado em cada decil de custo (decil 1 = 10% dos colaboradores mais caros). O eixo vem da tabela desconectada Decis. | Perfil de Risco |
| `3. Concentração (Pareto)` | **Pareto % Acumulado** | Percentual acumulado do custo até o decil do eixo. Referência: decil 1 = 31,8% e decil 2 = 51,6%. | Perfil de Risco |
| `4. Simulação` | **Economia Simulada** | Fumantes × % que deixam de fumar × diferença de custo médio. Estimativa de ordem de grandeza: não controla idade nem IMC e não prova causalidade. | Simulação |
| `4. Simulação` | **Custo Projetado** | Custo total menos a economia simulada. | Simulação |
| `4. Simulação` | **% Economia** | Economia simulada ÷ custo total. É o número transferível para a empresa inteira, por ser amostra aleatória. | Simulação |
| `4. Simulação` | **Custo Cenário** | Alterna entre custo atual e projetado conforme o cenário da tabela desconectada Cenários. | Simulação |
| `4. Simulação` | **Economia por Cenário** | Economia para cada percentual do eixo do gráfico de sensibilidade. Exige a interação desligada com a segmentação de redução. | Simulação |
| `4. Simulação` | **Custo Total Estimado Empresa** | Custo médio da amostra × número de colaboradores informado. Estimativa de ordem de grandeza. | Simulação |
| `4. Simulação` | **Economia Estimada Empresa** | % de economia × custo total estimado da empresa. | Simulação |
| `4. Simulação\Apoio` | **Fumantes** | Número de fumantes no recorte, mesmo em visuais divididos por status de fumante. | apoio a outras medidas |
| `4. Simulação\Apoio` | **Dif Custo Médio Fumante** | Custo médio dos fumantes menos o dos não fumantes (cerca de 2.361 na base completa). Base da simulação. | apoio a outras medidas |
| `4. Simulação\Parâmetros` | **Redução Fumantes Valor** | Percentual de fumantes que deixam de fumar, escolhido na segmentação (padrão 10%). | apoio a outras medidas |
| `4. Simulação\Parâmetros` | **Nº Colaboradores Valor** | Número de colaboradores da empresa, escolhido na segmentação (padrão 20.000). | apoio a outras medidas |
| `5. Títulos e textos` | **Título Multiplicador** | Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises. | Visão Executiva |
| `5. Títulos e textos` | **Título Contraste** | Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises. | Visão Executiva |
| `5. Títulos e textos` | **Conclusão 1** | Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises. | Visão Executiva |
| `5. Títulos e textos` | **Conclusão 2** | Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises. | Visão Executiva |
| `5. Títulos e textos` | **Conclusão 3** | Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises. | Visão Executiva |
| `5. Títulos e textos` | **Título Pareto** | Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises. | Perfil de Risco |
| `5. Títulos e textos` | **Título Simulação** | Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises. | Simulação |
| `5. Títulos e textos` | **Título Idade** | Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises. | Perfil de Risco |
| `5. Títulos e textos` | **Título IMC** | Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises. | Perfil de Risco |
| `5. Títulos e textos` | **Título Matriz** | Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises. | Perfil de Risco |

## Código DAX por pasta

### 1. Indicadores base

#### Total Vidas

Número de colaboradores no recorte de filtro atual. É o "n" das comparações.

**Aparece em:** Visão Executiva, Perfil de Risco, Tooltip Perfil · **Usada por:** % Fumantes, % Obesidade, % Vidas, Fumantes, % do Grupo

```dax
Total Vidas =
COUNTROWS('Custo_Saude')
```

#### % Fumantes

Fumantes ÷ todas as vidas do recorte. O denominador ignora o filtro de Fumante, então a medida funciona também em visuais divididos por status de fumante.

**Aparece em:** Visão Executiva · **Usada por:** Título Contraste, Conclusão 1, % Fumantes no Decil 1

```dax
% Fumantes =
DIVIDE (
    CALCULATE ( [Total Vidas], Custo_Saude[Fumante] = "Sim" ),
    CALCULATE ( [Total Vidas], REMOVEFILTERS ( Custo_Saude[Fumante] ) ),
    0
)
```

#### % Obesidade

Vidas em Obesidade Grau I, II ou III ÷ total de vidas.

**Aparece em:** Visão Executiva

```dax
% Obesidade =
DIVIDE(
    CALCULATE(
        [Total Vidas], 
        'Custo_Saude'[Classificacao_IMC] IN {"Obesidade Grau I", "Obesidade Grau II", "Obesidade Grau III"}
    ),
    [Total Vidas],
    0
)
```

#### Custo Mediano

Mediana do custo de saúde. Métrica principal para o colaborador típico, pois não é distorcida pelos custos extremos.

**Aparece em:** Visão Executiva, Perfil de Risco, Tooltip Perfil · **Usada por:** Custo Mediano (Fumantes), Custo Mediano (Não Fumantes), Título Idade, Título IMC, Título Matriz

```dax
Custo Mediano =
MEDIAN('Custo_Saude'[Custo_Saude])
```

#### Custo Total

Soma do custo de saúde no recorte. Magnitude financeira da amostra.

**Aparece em:** Simulação · **Usada por:** % do Custo, % Custo Fumantes, Título Pareto, Custo Projetado, % Economia, Custo Cenário, Pareto % Decil, Pareto % Acumulado

```dax
Custo Total =
SUM('Custo_Saude'[Custo_Saude])
```

#### Custo Médio

Média do custo de saúde. Usada para estimar o custo total (média × vidas) e na simulação.

**Aparece em:** Tooltip Perfil · **Usada por:** Dif Custo Médio Fumante, Custo Total Estimado Empresa

```dax
Custo Médio =
AVERAGE('Custo_Saude'[Custo_Saude])
```

### 2. Fumantes (comparação)

#### Custo Mediano (Fumantes)

Mediana de custo calculada só entre fumantes, independentemente do filtro de Fumante do visual.

**Usada por:** Multiplicador Fumante, Conclusão 2

```dax
Custo Mediano (Fumantes) =
CALCULATE(
    [Custo Mediano],
    'Custo_Saude'[Fumante] = "Sim"
)
```

#### Custo Mediano (Não Fumantes)

Mediana de custo calculada só entre não fumantes, independentemente do filtro de Fumante do visual.

**Usada por:** Multiplicador Fumante, Conclusão 2

```dax
Custo Mediano (Não Fumantes) =
CALCULATE(
    [Custo Mediano],
    'Custo_Saude'[Fumante] = "Não"
)
```

#### Multiplicador Fumante

Mediana de custo dos fumantes ÷ mediana dos não fumantes. Referência na base completa: 4,7.

**Usada por:** Título Multiplicador, Conclusão 2

```dax
Multiplicador Fumante =
DIVIDE ( [Custo Mediano (Fumantes)], [Custo Mediano (Não Fumantes)] )
```

#### % Vidas

Participação do grupo (status de fumante) no total de vidas do recorte.

**Aparece em:** Visão Executiva

```dax
% Vidas =
DIVIDE (
    [Total Vidas],
    CALCULATE ( [Total Vidas], ALLSELECTED ( Custo_Saude[Fumante] ) )
)
```

#### % do Custo

Participação do grupo (status de fumante) no custo total do recorte.

**Aparece em:** Visão Executiva

```dax
% do Custo =
DIVIDE (
    [Custo Total],
    CALCULATE ( [Custo Total], ALLSELECTED ( Custo_Saude[Fumante] ) )
)
```

#### % Custo Fumantes

Participação dos fumantes no custo total do recorte. Referência na base completa: cerca de 49,5%.

**Usada por:** Título Contraste, Conclusão 1

```dax
% Custo Fumantes =
DIVIDE (
    CALCULATE ( [Custo Total], Custo_Saude[Fumante] = "Sim" ),
    [Custo Total],
    0
)
```

#### % do Grupo

Quanto o grupo do visual (por exemplo, não fumantes) representa dentro da categoria (faixa etária, faixa de IMC). Usada no tooltip.

**Aparece em:** Tooltip Perfil

```dax
% do Grupo =
DIVIDE (
    [Total Vidas],
    CALCULATE ( [Total Vidas], REMOVEFILTERS ( Custo_Saude[Fumante] ) ),
    0
)
```

### 3. Concentração (Pareto)

#### % Fumantes no Decil 1

Percentual de fumantes entre as 10% vidas mais caras da amostra. Referência: cerca de 98%.

**Usada por:** Conclusão 3

```dax
% Fumantes no Decil 1 =
CALCULATE ( [% Fumantes], Custo_Saude[Decil de Custo] = 1 )
```

#### Pareto % Decil

Percentual do custo total concentrado em cada decil de custo (decil 1 = 10% dos colaboradores mais caros). O eixo vem da tabela desconectada Decis.

**Aparece em:** Perfil de Risco

```dax
Pareto % Decil =
VAR _d = MAX ( Decis[Decil] )
VAR _decil =
    CALCULATE (
        [Custo Total],
        REMOVEFILTERS ( Custo_Saude[Decil de Custo] ),
        Custo_Saude[Decil de Custo] = _d
    )
VAR _total =
    CALCULATE ( [Custo Total], REMOVEFILTERS ( Custo_Saude[Decil de Custo] ) )
RETURN
    DIVIDE ( _decil, _total )
```

#### Pareto % Acumulado

Percentual acumulado do custo até o decil do eixo. Referência: decil 1 = 31,8% e decil 2 = 51,6%.

**Aparece em:** Perfil de Risco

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

### 4. Simulação

#### Economia Simulada

Fumantes × % que deixam de fumar × diferença de custo médio. Estimativa de ordem de grandeza: não controla idade nem IMC e não prova causalidade.

**Aparece em:** Simulação · **Usada por:** Custo Projetado, % Economia

```dax
Economia Simulada =
[Fumantes] * [Redução Fumantes Valor] * [Dif Custo Médio Fumante]
```

#### Custo Projetado

Custo total menos a economia simulada.

**Aparece em:** Simulação · **Usada por:** Custo Cenário

```dax
Custo Projetado =
[Custo Total] - [Economia Simulada]
```

#### % Economia

Economia simulada ÷ custo total. É o número transferível para a empresa inteira, por ser amostra aleatória.

**Aparece em:** Simulação · **Usada por:** Título Simulação, Economia Estimada Empresa

```dax
% Economia =
DIVIDE ( [Economia Simulada], [Custo Total], 0 )
```

#### Custo Cenário

Alterna entre custo atual e projetado conforme o cenário da tabela desconectada Cenários.

**Aparece em:** Simulação

```dax
Custo Cenário =
SWITCH (
    SELECTEDVALUE ( 'Cenários'[Cenário] ),
    "Atual", [Custo Total],
    "Projetado", [Custo Projetado]
)
```

#### Economia por Cenário

Economia para cada percentual do eixo do gráfico de sensibilidade. Exige a interação desligada com a segmentação de redução.

**Aparece em:** Simulação

```dax
Economia por Cenário =
[Fumantes]
    * SELECTEDVALUE ( 'Redução Fumantes'[Redução Fumantes], 0 )
    * [Dif Custo Médio Fumante]
```

#### Custo Total Estimado Empresa

Custo médio da amostra × número de colaboradores informado. Estimativa de ordem de grandeza.

**Aparece em:** Simulação · **Usada por:** Economia Estimada Empresa

```dax
Custo Total Estimado Empresa =
[Custo Médio] * [Nº Colaboradores Valor]
```

#### Economia Estimada Empresa

% de economia × custo total estimado da empresa.

**Aparece em:** Simulação

```dax
Economia Estimada Empresa =
[% Economia] * [Custo Total Estimado Empresa]
```

### 4. Simulação\Apoio

#### Fumantes

Número de fumantes no recorte, mesmo em visuais divididos por status de fumante.

**Usada por:** Economia Simulada, Economia por Cenário

```dax
Fumantes =
CALCULATE ( [Total Vidas], Custo_Saude[Fumante] = "Sim" )
```

#### Dif Custo Médio Fumante

Custo médio dos fumantes menos o dos não fumantes (cerca de 2.361 na base completa). Base da simulação.

**Usada por:** Economia Simulada, Economia por Cenário

```dax
Dif Custo Médio Fumante =
CALCULATE ( [Custo Médio], Custo_Saude[Fumante] = "Sim" )
    - CALCULATE ( [Custo Médio], Custo_Saude[Fumante] = "Não" )
```

### 4. Simulação\Parâmetros

#### Redução Fumantes Valor

Percentual de fumantes que deixam de fumar, escolhido na segmentação (padrão 10%).

**Usada por:** Economia Simulada, Título Simulação

```dax
Redução Fumantes Valor =
SELECTEDVALUE ( 'Redução Fumantes'[Redução Fumantes], 0.1 )
```

#### Nº Colaboradores Valor

Número de colaboradores da empresa, escolhido na segmentação (padrão 20.000).

**Usada por:** Custo Total Estimado Empresa

```dax
Nº Colaboradores Valor =
SELECTEDVALUE ( 'Nº Colaboradores'[Nº Colaboradores], 20000 )
```

### 5. Títulos e textos

#### Título Multiplicador

Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises.

**Aparece em:** Visão Executiva

```dax
Título Multiplicador =
"Um fumante custa " & FORMAT ( [Multiplicador Fumante], "0.0" )
    & "x mais que um não fumante (mediana)"
```

#### Título Contraste

Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises.

**Aparece em:** Visão Executiva

```dax
Título Contraste =
FORMAT ( [% Fumantes], "0.0%" ) & " das vidas são fumantes e geram "
    & FORMAT ( [% Custo Fumantes], "0.0%" ) & " do custo"
```

#### Conclusão 1

Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises.

**Aparece em:** Visão Executiva

```dax
Conclusão 1 =
"Fumantes são " & FORMAT ( [% Fumantes], "0.0%" ) & " das vidas, mas geram "
    & FORMAT ( [% Custo Fumantes], "0.0%" ) & " do custo total."
```

#### Conclusão 2

Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises.

**Aparece em:** Visão Executiva

```dax
Conclusão 2 =
"O custo mediano de um fumante (R$" & UNICHAR ( 160 ) & FORMAT ( [Custo Mediano (Fumantes)], "#,0" )
    & ") é " & FORMAT ( [Multiplicador Fumante], "0.0" ) & "x o de um não fumante (R$" & UNICHAR ( 160 )
    & FORMAT ( [Custo Mediano (Não Fumantes)], "#,0" ) & ")."
```

#### Conclusão 3

Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises.

**Aparece em:** Visão Executiva

```dax
Conclusão 3 =
"Entre as 10% vidas mais caras da amostra, "
    & FORMAT ( [% Fumantes no Decil 1], "0.0%" ) & " são fumantes."
```

#### Título Pareto

Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises.

**Aparece em:** Perfil de Risco

```dax
Título Pareto =
VAR _top = CALCULATE ( [Custo Total], Custo_Saude[Decil de Custo] = 1 )
VAR _tot = CALCULATE ( [Custo Total], ALLSELECTED ( Custo_Saude ) )
RETURN
    "As 10% vidas mais caras concentram " & FORMAT ( DIVIDE ( _top, _tot ), "0%" ) & " do custo"
```

#### Título Simulação

Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises.

**Aparece em:** Simulação

```dax
Título Simulação =
"Se " & FORMAT ( [Redução Fumantes Valor], "0%" ) & " dos fumantes pararem de fumar, o custo cai "
    & FORMAT ( [% Economia], "0.0%" )
```

#### Título Idade

Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises.

**Aparece em:** Perfil de Risco

```dax
Título Idade =
"No geral o custo mediano é "
    & FORMAT (
        DIVIDE (
            CALCULATE ( [Custo Mediano], Custo_Saude[Faixa_Etaria] = "50-64" ),
            CALCULATE ( [Custo Mediano], Custo_Saude[Faixa_Etaria] = "18-29" )
        ),
        "0.0"
    )
    & "x maior aos 50-64 anos do que aos 18-29"
```

#### Título IMC

Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises.

**Aparece em:** Perfil de Risco

```dax
Título IMC =
VAR _sobre =
    CALCULATE ( [Custo Mediano], Custo_Saude[Classificacao_IMC] = "Sobrepeso", Custo_Saude[Fumante] = "Sim" )
VAR _ob1 =
    CALCULATE ( [Custo Mediano], Custo_Saude[Classificacao_IMC] = "Obesidade Grau I", Custo_Saude[Fumante] = "Sim" )
RETURN
    "Entre fumantes, a mediana salta " & FORMAT ( DIVIDE ( _ob1, _sobre ) - 1, "0%" )
        & " do sobrepeso para a obesidade grau I"
```

#### Título Matriz

Texto dinâmico usado como subtítulo ou conclusão em visuais do painel. Não usar em análises.

**Aparece em:** Perfil de Risco

```dax
Título Matriz =
VAR _obeso =
    CALCULATE (
        [Custo Mediano],
        Custo_Saude[Fumante] = "Sim",
        Custo_Saude[Classificacao_IMC] IN { "Obesidade Grau I", "Obesidade Grau II", "Obesidade Grau III" }
    )
VAR _normal =
    CALCULATE (
        [Custo Mediano],
        Custo_Saude[Fumante] = "Não",
        Custo_Saude[Classificacao_IMC] = "Peso normal (Ideal)"
    )
RETURN
    "Fumantes obesos custam cerca de " & FORMAT ( DIVIDE ( _obeso, _normal ), "0.0" )
        & "x mais que não fumantes com peso normal"
```

## Colunas calculadas (`Custo_Saude`)

#### Faixa_Etaria

Faixa etária (18-29, 30-39, 40-49, 50-64) derivada da idade.

```dax
Faixa_Etaria =
SWITCH (
    TRUE (),
    Custo_Saude[Idade] < 30, "18-29",
    Custo_Saude[Idade] < 40, "30-39",
    Custo_Saude[Idade] < 50, "40-49",
    "50-64"
)
```

#### Ordem_Faixa_Etaria

Ordem numérica da faixa etária. Usada só para ordenar o eixo.

```dax
Ordem_Faixa_Etaria =
SWITCH (
    TRUE (),
    Custo_Saude[Idade] < 30, 1,
    Custo_Saude[Idade] < 40, 2,
    Custo_Saude[Idade] < 50, 3,
    4
)
```

#### Ordem IMC

Ordem numérica da faixa de IMC (1 a 6), calculada a partir do IMC com os mesmos cortes do notebook. Usada só para ordenar.

```dax
Ordem IMC =
SWITCH (
    TRUE (),
    Custo_Saude[IMC] < 18.5, 1,
    Custo_Saude[IMC] < 24.9, 2,
    Custo_Saude[IMC] < 29.9, 3,
    Custo_Saude[IMC] < 34.9, 4,
    Custo_Saude[IMC] < 39.9, 5,
    6
)
```

#### Decil de Custo

Decil de custo do colaborador na amostra inteira (1 = 10% mais caros), calculado por `RANKX`.

```dax
Decil de Custo =
VAR _rank = RANKX ( ALL ( Custo_Saude ), Custo_Saude[Custo_Saude], , DESC, Skip )
VAR _n    = COUNTROWS ( ALL ( Custo_Saude ) )
RETURN
    ROUNDUP ( DIVIDE ( _rank, _n / 10 ), 0 )
```

## Tabelas calculadas

#### Redução Fumantes

Tabela de parâmetro (0% a 50%) lida pela medida `Redução Fumantes Valor`.

```dax
Redução Fumantes =
GENERATESERIES(0, 0.5, 0.05)
```

#### Cenários

Tabela desconectada com "Atual" e "Projetado", lida pela medida `Custo Cenário`.

```dax
Cenários =
DATATABLE ( "Cenário", STRING, { { "Atual" }, { "Projetado" } } )
```

#### Nº Colaboradores

Tabela de parâmetro (1.000 a 60.000) lida pela medida `Nº Colaboradores Valor`.

```dax
Nº Colaboradores =
GENERATESERIES(1000, 60000, 1000)
```

#### Decis

Tabela desconectada com os decis de 1 a 10, usada como eixo do Pareto.

```dax
Decis =
SELECTCOLUMNS ( GENERATESERIES ( 1, 10, 1 ), "Decil", [Value] )
```
