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

## Os dados

- **Fonte:** base disponibilizada pela plataforma educacional Preditiva, usada aqui para fins de estudo e portfólio.
- **Volume:** 1.337 registros de colaboradores.
- **Qualidade:** sem valores ausentes; um registro duplicado foi encontrado e removido na limpeza.
- **Variáveis:** idade, sexo, IMC, número de filhos, status de tabagismo, região e custo de saúde (variável-alvo).

## Principais achados

- **A média engana.** O gasto médio (R$ 1.327) é puxado para cima por casos extremos de sinistralidade. A mediana (R$ 938) representa melhor o comportamento típico da carteira, e foi a métrica adotada para decisões de negócio.
- **Tabagismo é o fator que mais pesa.** Sozinho, já é o maior direcionador de custo. Combinado com obesidade, o custo mediano chega a quadruplicar em relação a um perfil não fumante e com peso normal.
- **Região, gênero e número de dependentes** têm correlação baixa com os picos de custo — não são bons preditores isoladamente.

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

Esses coeficientes confirmam o que a análise exploratória já indicava: tabagismo e obesidade são, de longe, os maiores direcionadores de custo.

## Aplicação web

O simulador permite que gestores de RH estimem o impacto financeiro mensal de um novo colaborador a partir do seu perfil demográfico e clínico.

👉 [simulador-custos-medicos.streamlit.app](https://simulador-custos-medicos.streamlit.app)

![Demonstração da aplicação](images/aplicacao.gif)

## Dashboard (Power BI)

👉 [Abrir o dashboard interativo](https://app.powerbi.com/view?r=eyJrIjoiOWM4MmViZWQtNWQxOS00NGY4LTliNjgtYWZhNjI5OWMxMTg5IiwidCI6ImI3MDVjNDQ4LTRiYTAtNDgzNi1iYWI2LWE4YTFlNjljY2UyZiJ9)

![Dashboard](images/Dashboard.png)


O painel foi organizado em quatro blocos:

1. **Filtros de contexto** — segmentação por região, sexo e dependentes.
2. **KPIs principais** — volume de vidas, custo mediano, % fumantes, % obesidade.
3. **Análise causal** — gráficos mostrando o impacto do tabagismo e a progressão de custo por faixa de IMC.
4. **Mapa de risco combinado** — heatmap cruzando tabagismo x IMC, destacando os grupos de maior custo.

## Estrutura do Repositório

```
Power BI/           → relatório executivo (.pbix)
dados/              → bases usadas nas análises
models/             → modelo treinado (modelo_predicao_custos.pkl)
notebooks/          → análise exploratória e treinamento do modelo
images/             → imagens usadas no README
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
- **Power BI + DAX:** camada de visualização e cálculo de KPIs.
- **UI:** tema escuro personalizado (paleta teal & beige).

## Limitações

- O modelo foi treinado em uma base pequena (1.337 registros), disponibilizada para fins educacionais, cuja origem e forma de coleta não foram detalhadas — por isso, não deve ser usado para decisões financeiras reais de RH.
- Foi testado apenas um algoritmo (Regressão Linear). Modelos não-lineares podem capturar melhor interações entre variáveis.
- As previsões refletem os padrões da base de treino; podem não generalizar bem para perfis fora da faixa observada nos dados (ex: IMC muito extremo, idades muito altas).

## Próximos passos

- Aplicar validação cruzada para confirmar que as métricas do modelo são estáveis, e não dependem de uma única divisão entre treino e teste.
- Testar variáveis de interação (por exemplo, fumante x obesidade), já que a análise mostrou que a combinação dos dois fatores pesa mais do que a soma dos efeitos isolados.
- Comparar a Regressão Linear com outros algoritmos (Random Forest, Gradient Boosting) para avaliar ganhos de performance.
