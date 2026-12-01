# HotelPulse — previsão de cancelamentos

Projeto acadêmico para estimar a possibilidade de cancelamento de reservas. A base contém 119.390 reservas, com chegadas entre 2015 e 2017. O alvo `is_canceled` indica cancelamento (1) ou não cancelamento (0).

## Estrutura

- `dados/hotels.csv`: base de reservas.
- `notebooks/treinamento_hotelpulse.ipynb`: preparação, seis experimentos, avaliação e treinamento do modelo publicado.
- `resultados_experimentos.csv`: tabela produzida pelo notebook.
- `modelos/hotelpulse_hgb.joblib`: pipeline treinado do experimento 6.
- `app.py`: aplicativo Streamlit.
- `requirements.txt`: dependências.
- `Slides.pdf`: apresentação do trabalho.
- `registros_previsoes.csv`: histórico criado na primeira previsão pelo aplicativo.

## Instalação e execução

Na pasta do projeto, usando PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app.py
```

Para consultar ou executar o treinamento:

```powershell
.\.venv\Scripts\python.exe -m jupyter lab
```

Abra `notebooks/treinamento_hotelpulse.ipynb` e execute as células em ordem. O notebook encontra os arquivos a partir da raiz ou da pasta `notebooks`. O treinamento pode demorar. A célula de publicação retreina o experimento 6 e **substitui o modelo salvo**.

## Experimentos

Os seis experimentos foram avaliados sobre o mesmo conjunto de teste, obtido por divisão estratificada e agrupada por perfis de entrada idênticos. Foram testados quatro algoritmos e duas mudanças nos dados: remoção de `company` e uso de metade das linhas de treino. As métricas abaixo foram produzidas pela execução registrada no notebook.

| Nº | O que mudou | Acurácia | Precisão | Recall | F1 | VP | FP | VN | FN | Observação |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | Regressão logística: Modelo de referência; todas as variáveis | 79,25% | 78,99% | 59,92% | 68,15% | 5300 | 1410 | 13624 | 3545 | Avaliado no mesmo conjunto de teste |
| 2 | Árvore de decisão: Árvore com pesos balanceados | 78,62% | 66,08% | 86,87% | 75,06% | 7684 | 3944 | 11090 | 1161 | Avaliado no mesmo conjunto de teste |
| 3 | Random Forest: 100 árvores com pesos balanceados | 79,38% | 70,61% | 75,91% | 73,17% | 6714 | 2794 | 12240 | 2131 | Avaliado no mesmo conjunto de teste |
| 4 | Árvore sem company: Mesma árvore do experimento 2, sem a coluna company | 78,61% | 66,07% | 86,87% | 75,06% | 7684 | 3946 | 11088 | 1161 | Avaliado no mesmo conjunto de teste |
| 5 | Árvore com metade do treino: Mesma árvore do experimento 2, com 50% das linhas de treino | 79,22% | 67,70% | 83,98% | 74,97% | 7428 | 3544 | 11490 | 1417 | Avaliado no mesmo conjunto de teste |
| 6 | HistGradientBoosting: Codificação ordinal e pesos balanceados | 80,46% | 69,11% | 85,43% | 76,41% | 7556 | 3377 | 11657 | 1289 | Modelo publicado |

VP: cancelamentos identificados; FP: alertas de cancelamento para reservas que não cancelaram; VN: reservas não canceladas corretamente classificadas; FN: cancelamentos não identificados. Acurácia é a proporção de acertos, precisão é a proporção de cancelamentos reais entre os alertas e recall é a proporção dos cancelamentos reais identificados. F1 combina precisão e recall.

## Conclusão

No teste, o experimento 6 (HistGradientBoosting) obteve o maior F1 (76,41%). O maior resultado em acurácia foi o do experimento 6 (80,46%), enquanto o maior recall foi do experimento 2 (86,87%). Essas medidas respondem a perguntas diferentes e devem ser analisadas em conjunto.

O experimento 6, HistGradientBoosting, foi escolhido para publicação. No mesmo teste, obteve 80,46% de acurácia, 69,11% de precisão, 85,43% de recall e 76,41% de F1. Identificou 7556 cancelamentos, gerou 3377 alertas incorretos e deixou de identificar 1289 cancelamentos. A escolha considera o equilíbrio entre F1 e a identificação de cancelamentos; não garante que seja a melhor opção em qualquer hotel.

O teste foi usado para comparar os modelos. Antes de uso operacional, é necessário avaliar dados novos, preferencialmente separados por tempo, e conferir a calibração das probabilidades.

## Aplicativo e registro

O aplicativo recebe uma reserva, apresenta a classificação e a probabilidade estimada. A cada previsão, registra em `registros_previsoes.csv` a data e hora, as entradas, o resultado, a probabilidade e o número do experimento. O modelo é um pipeline scikit-learn salvo com joblib. Os resultados são estimativas e não garantem o resultado de uma reserva.

## Origem

Projeto baseado no repositório [HotelPulse_MLOps](https://github.com/K-ai-86/HotelPulse_MLOps).
