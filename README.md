# MVP — Análise de Dados: Precificação Implícita e Elasticidade de Ticket Médio (Cinema no Brasil, 2009–2017)

MVP da sprint de **Análise de Dados** da pós-graduação em Ciência de Dados e Analytics — **PUC-RJ**.

## Objetivo

A base não traz preço de tabela; a razão `RENDA / PUBLICO` recupera o **ticket médio implícito** praticado nas sessões (meia-entrada, VIP/3D/IMAX, promoções incluídos). O trabalho responde quais gêneros e perfis de lançamento sustentam ticket médio mais alto sem perder tração de público — e onde o aumento de preço médio coincide com retração de ocupação por sala — via seis hipóteses (H1–H6).

## Dataset

**Bilheteria de Obras por Semana** — ANCINE (Dados Abertos do Governo Federal / OCA), obtido em novembro de 2026. O mesmo arquivo é espelhado no Kaggle (`syfonseca/dados-abertos-ancine`), fonte alternativa usada pelo notebook em template Colab.

- ~51 mil registros × 15 colunas — unidade: obra (`CPB_ROE`) × semana de exibição
- 3.876 obras, anos cinematográficos 2009–2017
- **Recorte ativo:** `PUBLICO > 0` e `RENDA > 0` (51.096 registros — condição de existência do ticket médio)
- O notebook principal lê o arquivo pela **URL raw deste repositório**; `data/` contém a cópia versionada

## Estrutura

```
├── MVP_Precificacao_Ticket_Medio.ipynb         # notebook/relatório — entregável
├── MVP — Análise de Dados e Boas Práticas.ipynb # versão no template oficial, editada via Colab
├── data/BilheteriaObrasSemana.csv              # dataset versionado
├── data/bilheteria_ativo_ticket_2009_2017.csv  # visão derivada (gerada pelo notebook)
├── requirements.txt
└── README.md
```

## Como executar

```bash
pip install -r requirements.txt
jupyter notebook MVP_Precificacao_Ticket_Medio.ipynb
```

**Google Colab:** abrir diretamente em
`https://colab.research.google.com/github/danielsiqueiradev/MVP_Analise_De_Dados_PUCRJ/blob/main/MVP_Precificacao_Ticket_Medio.ipynb`
— o dataset é carregado pela URL raw do próprio repositório, sem upload manual.

O notebook em template (`MVP — Análise de Dados e Boas Práticas.ipynb`) foi editado no Colab e carrega os dados via `kagglehub` — no Colab a dependência já vem pré-instalada.

## Principais achados

- Ticket implícito subiu **todos os anos**: R$ 8,61 → R$ 15,00 (**+74%**) vs público +61% — a renda cresce **pelo preço**
- Prêmio é de **formato, não de gênero**: animação tem sessão típica barata (mediana R$ 7,2) mas blockbusters 3D a R$ 11,7 ponderado; `Vídeomusical` é o único caso de ticket alto (R$ 21,5 ponderado) com ocupação baixa (~48/sala) — comportamento de evento premium
- Estrangeiras sustentam **ticket ~+12% e ocupação ~+69%** sobre as nacionais — sem trade-off explorado pelo cinema nacional
- **Preço rígido, quantidade ajusta**: da estreia à semana 12 o ticket cai −23~28% enquanto a ocupação despenca −47~54%; no calendário, o ticket oscila 1,10× contra 1,49× da ocupação
- Elasticidade **diverge por origem**: nas estrangeiras, ticket maior co-move com maior ocupação (+0,15 — prêmio de blockbuster); nas nacionais a associação é **nula** (−0,04) — **não há evidência de retração de ocupação por preço**; ocupação baixa em nacional/nicho é demanda e mix, não tarifa
- Uso futuro: a visão exportada em `data/` alimenta a regressão de `RENDA` com split temporal prescrito (treino ≤2015 / teste 2016–2017)

**Autor:** Daniel Siqueira
