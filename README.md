# YOLO - Traffic Analytics
**Detecção de Veículos em Tráfego**

Este repositório contém o pipeline completo de treinamento do projeto **YOLO - Traffic Analytics**, um sistema de Visão Computacional para detecção, classificação e contagem de veículos em imagens de tráfego.

## Tópicos
- Descrição do Projeto
- Metodologia
- Análise Exploratória (EDA)
- Tratamento do Dataset: Fusão de Classes
- Escolha do Modelo (YOLOv8s vs. YOLOv8m)
- Considerações sobre a Interface Gráfica (GUI)
- Ferramentas Utilizadas
- Resultados: Análise Comparativa
- Como Usar este Repositório
- Autor

## Descrição do Projeto
O projeto busca automatizar a detecção e contagem de veículos em imagens urbanas utilizando modelos da família **YOLOv8**. As categorias utilizadas foram:
- Carro
- Ônibus
- Caminhão
- Moto
- Bicicleta

## Metodologia
O foco principal foi a construção de um pipeline robusto, com ênfase no pré-processamento do dataset.

## Análise Exploratória (EDA)
Foram identificados dois problemas principais:
1. **Desbalanceamento severo** das 21 classes originais.
2. **Alta granularidade**, com classes redundantes para o objetivo do projeto.

![Gráfico Desbalanceamento das 21 classes originais](img/labels-21.jpg)


## Tratamento do Dataset — Fusão de Classes
As 21 classes originais foram mapeadas para 5 superclasses funcionais.  
Classes irrelevantes foram removidas e arquivos inconsistentes foram filtrados.

![Gráfico Distribuição das 5 classes finais](img/labels.jpg)

## Escolha do Modelo — YOLOv8s vs. YOLOv8m
Comparação entre:
- **YOLOv8s**: rápido, leve, bom para edge.
- **YOLOv8m**: mais pesado, porém mais preciso.

## Resultados — Análise Comparativa
| Modelo  | mAP@.50 | Tempo de Treino |
|---------|---------|----------------|
| YOLOv8s | 0.643   | 1h 28m 52s     |
| YOLOv8m | 0.666   | 3h 17m 00s     |

## Curvas de Treinamento (Loss & mAP)
As curvas de treinamento mostram como os modelos aprenderam ao longo das épocas. Ambos convergiram bem, com as perdas de validação (val_loss) estabilizando, indicando que o Early Stopping funcionou e evitou o overfitting.

![Gráfico Curvas de Treinamento Small](img/results-small.png)
![Gráfico Curvas de Treinamento Medium](img/results-medium.png)

## Análise de Performance (Curvas PR)
O ganho de precisão do Medium foi visto principalmente nas classes 'bus', 'motorcycle' e 'bicycle'.

![Gráfico Curvas PR Small](img/PR_curve-small.png)
![Gráfico Curvas PR Medium](img/PR_curve-medium.png)

## Análise de Erros (Matriz de Confusão)
A análise da matriz de confusão mostrou que o principal erro de ambos os modelos não foi confundir uma classe com outra, mas sim falsos negativos (prever 'background').

![Gráfico Matriz de Confusão Small](img/confusion_matrix-small.png)
![Gráfico Matriz de Confusão Medium](img/confusion_matrix-medium.png)

## Como Usar este Repositório
O notebook principal:
```
yolo-traffic-analytics.ipynb
```
contém todas as etapas do pipeline.

Os resultados gerados estão na pasta:
```
results/
```

## Autor

Vinícius Santos Monteiro
* [GitHub - Projeto Traffic Analytics](https://github.com/vini-mon/YOLO-Traffic-Analytics)
* [Kaggle - Projeto Traffic Analytics](https://www.kaggle.com/code/viniciusjamal/yolo-traffic-analytics)
* [LinkedIn](https://www.linkedin.com/in/vinicius-santos-monteiro-a3a88a1aa/)