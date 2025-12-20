# IA_Trabalho_Final_NeSy_e_LTN

Trabalho final da disciplina Inteligência Artificial.

## Sumário

- [Equipe](#alunos)
- [Conceitos: NeSy e LTN](#breve-descrição-de-nesy-e-ltn)
- [Sobre o Dataset CLEVR](#dataset-clevr)
- [Resultados: Dataset da Equipe](#satisfação-tabela-de-métricas-das-fórmulas-do-modelo-treinado-com-o-dataset-criado-pela-equipe)
- [Resultados: 5 Execuções Aleatórias](#os-resultados-para-5-execuções-com-datasets-aleatórios-distintos)
  - [Execução 1](#execução-1)
  - [Execução 2](#execução-2)
  - [Execução 3](#execução-3)
  - [Execução 4](#execução-4)
  - [Execução 5](#execução-5)

## Alunos:

- André Queiroz da Cruz Filho - 22352920
- Arthur Vinício Capucho Silva - 22351675
- Giovana Lins Cavalcanti - 22352925
- Pedro Barreto de Souza - 22351231
- Nycksandro Lima dos Santos - 22351228
- Rômulo Fernandes Torres - 22351220
- Ronald Vieira Cardoso da Silva - 22352934
- Victor Hugo Oliveira de Melo - 22352937

## Breve descrição de NeSy e LTN

### NeSy

A Inteligência Artificial Neurosimbólica (NeSy) é uma abordagem que integra redes neurais e inteligência artificial simbólica. Ela combina a capacidade de aprendizado de padrões a partir de dados com o raciocínio baseado em regras lógicas. Essa união permite um aprendizado mais eficiente com menos dados e aumenta a explicabilidade do modelo, tornando mais fácil entender como ele chega às suas conclusões.

### LTNs

Logic Tensor Networks (LTN) são um framework que possibilita a aplicação prática da NeSy. A ferramenta traduz regras lógicas (como proposições sobre o mundo) para operações matemáticas (tensores) que podem ser processadas por redes neurais durante o treinamento. Neste projeto, utilizamos LTNs para ensinar o modelo a identificar objetos e compreender as relações espaciais entre eles, unindo o aprendizado baseado em dados com regras lógicas pré-definidas.

### Um pouco sobre a nossa implementação

Primeiro, utilizamos redes neurais para treinar o modelo para identificar conceitos básicos como cores, formas e posições espaciais a partir dos dados brutos. Isso garantiu que o sistema tivesse uma base sólida, com predicados fundamentais capazes de interpretar corretamente as características simples de cada objeto.

Depois, em vez de treinar novas redes para cada problema difícil, aproveitamos esses predicados já existentes para construir o raciocínio complexo. Nós apenas combinamos o que o modelo já sabia usando conectores lógicos (como "E", "OU" e "Implica") para formar regras mais elaboradas. 

Dessa forma, o sistema consegue responder a perguntas compostas apenas articulando logicamente as peças de conhecimento que ele já domina, sem precisar aprender tudo do zero.

## Dataset CLEVR

Para este projeto, simulamos um ambiente CLEVR simplificado, usando vetores de características que representam as propriedades essenciais de cada objeto no cenário 2D.

Cada objeto é representado por um vetor de 11 posições contendo:

- Posição (índices 0-1): Coordenadas x e y normalizadas (0.0 a 1.0).
- Cor (índices 2-4): Codificação One-Hot para Vermelho, Verde e Azul.
- Forma (índices 5-9): Codificação One-Hot para Círculo, Quadrado, Cilindro, Cone e Triângulo.
- Tamanho (índice 10): Valor binário onde 0.0 representa Pequeno e 1.0 representa Grande.

### Dataset criado pela equipe

![image1.png](image1.png)

### Dataset mapeado no notebook

![image2.png](image2.png)

--- PLOT DO DATASET (25 itens) ---
ID 0: Large Red Cone at (0.12, 0.85)
ID 1: Small Blue Cylinder at (0.05, 0.30)
ID 2: Small Blue Triangle at (0.12, 0.60)
ID 3: Small Blue Cylinder at (0.28, 0.90)
ID 4: Small Blue Circle at (0.38, 0.88)
ID 5: Small Blue Square at (0.32, 0.77)
ID 6: Small Green Cone at (0.28, 0.57)
ID 7: Large Red Circle at (0.25, 0.40)
ID 8: Large Blue Circle at (0.40, 0.50)
ID 9: Large Red Triangle at (0.43, 0.10)
ID 10: Large Blue Cylinder at (0.50, 0.43)
ID 11: Large Red Triangle at (0.47, 0.93)
ID 12: Small Red Cylinder at (0.55, 0.80)
ID 13: Small Red Cone at (0.52, 0.62)
ID 14: Large Green Circle at (0.62, 0.47)
ID 15: Small Red Cylinder at (0.60, 0.15)
ID 16: Large Blue Cylinder at (0.68, 0.28)
ID 17: Small Green Cylinder at (0.75, 0.50)
ID 18: Large Red Square at (0.82, 0.90)
ID 19: Large Green Cylinder at (0.82, 0.65)
ID 20: Large Red Square at (0.93, 0.55)
ID 21: Large Green Triangle at (0.85, 0.35)
ID 22: Large Red Cylinder at (0.88, 0.20)
ID 23: Small Green Circle at (0.95, 0.08)
ID 24: Large Blue Cylinder at (0.17, 0.17)

## Satisfação (tabela de métricas) das fórmulas do modelo treinado com o dataset criado pela equipe

Existem três tipos de objetos avaliados:

- Predicados supervisionados como ``is_red`` e ``is_circle``.

- Axiomas universais: exclusão mútua, irreflexividade, etc.

- Consultas e regras específicas: ``LastOnTheLeft``, ``IsLeftOfAllSquares``, etc.

Para predicados supervisionados, avaliamos tanto métricas clássicas de classificação como Acurácia, Precisão, Recall e F1-score, quanto a satisfatibilidade média SatAgg, que indica o grau fuzzy com que o modelo satisfaz o predicado no conjunto de teste. Valores baixos de SatAgg, quando acompanhados de métricas perfeitas, refletem o desbalanceamento natural do dataset e não inconsistência do modelo.

Para axiomas universais, a avaliação principal é feita através da satisfatibilidade agregada SatAgg, que mede o grau de consistência lógica global do modelo. Métricas clássicas de classificação são apresentadas apenas como apoio, mas não são suficientes para detectar violações pontuais, já que um único contraexemplo pode reduzir significativamente a validade lógica de uma regra universal.

Para consultas e regras específicas, a satisfatibilidade não indica erro ou acerto absoluto, mas o grau com que o modelo encontra evidência daquela relação no conjunto de dados. Valores baixos refletem situações raras ou altamente restritivas, e não falha de aprendizado.

Os resultados mostram baixa variância entre execuções, indicando que o modelo apresenta comportamento estável mesmo sob diferentes amostragens do dataset.

### Tarefa 1: Atributos e Classificação

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **is_red** | 0.4000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_green** | 0.2400 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_blue** | 0.3600 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_circle** | 0.2000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_square** | 0.1200 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_cylinder** | 0.4000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_cone** | 0.1200 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_triangle** | 0.1600 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_small** | 0.4400 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_large** | 0.5600 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Not(And(is_red, is_green))* | 0.9999 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Or(is_red, Or(is_green, is_blue))* | 0.9998 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Not(And(is_small, is_large))* | 0.9998 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Mutex(Forma única)* | 0.9999 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

### Tarefa 2: Raciocínio Espacial (Horizontal)

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **LeftOf** | 0.5945 | 0.9667 | 0.9369 | 1.0000 | 0.9674 |
| **RightOf** | 0.5894 | 0.9500 | 0.9083 | 1.0000 | 0.9519 |
| **CloseTo** | 0.1093 | 0.9567 | 0.4800 | 1.0000 | 0.6486 |
| *Axioma: InBetween(x, y, z)* | 0.5488 | 0.9122 | 0.7864 | 1.0000 | 0.8804 |
| *Axioma: LastOnTheLeft(x)* | 0.5470 | 0.5600 | 0.0833 | 1.0000 | 0.1538 |
| *Axioma: LastOnTheRight(x)* | 0.5562 | 0.5200 | 0.0769 | 1.0000 | 0.1429 |
| *Axioma: Irreflexividade* | 0.9794 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Assimetria* | 0.8180 | 0.9456 | 1.0000 | 0.9456 | 0.9720 |
| *Axioma: Inverso* | 0.8682 | 0.9712 | 1.0000 | 0.9712 | 0.9854 |
| *Axioma: IsLeftOfAllSquares* | 0.8858 | 0.2800 | 0.2800 | 1.0000 | 0.4375 |
| *Axioma: SquareRightOfCircle* | 0.9968 | 0.9933 | 0.9933 | 1.0000 | 0.9966 |

### Tarefa 3: Raciocínio Vertical

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Below** | 0.5000 | 0.9967 | 0.9933 | 1.0000 | 0.9967 |
| **Above** | 0.5000 | 0.9967 | 0.9933 | 1.0000 | 0.9967 |
| **StableEquilibrium** | 0.2190 | 0.9733 | 0.8644 | 1.0000 | 0.9273 |
| *Axioma: CanStack(x, y)* | 0.1552 | 0.9800 | 0.8554 | 1.0000 | 0.9221 |
| *Axioma: Inverso Vertical* | 0.9927 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Transitividade* | 0.9999 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

### Tarefa 4: Raciocínio Composto

| Axioma (Query) | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Filtragem Composta** | 0.0064 | 0.9993 | 0.8765 | 1.0000 | 0.9342 |
| **Posição Absoluta** | 0.0227 | 0.9954 | 0.7377 | 1.0000 | 0.8491 |
| **Restrição Proximidade** | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

## Os resultados para 5 execuções com datasets aleatórios distintos

### Execução 1

#### Tarefa 1: Atributos e Classificação

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **is_red** | 0.1600 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_green** | 0.2797 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_blue** | 0.5578 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_circle** | 0.1600 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_square** | 0.1593 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_cylinder** | 0.3200 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_cone** | 0.1587 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_triangle** | 0.2000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_small** | 0.6399 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_large** | 0.3600 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Not(And(is_red, is_green))* | 0.9999 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Or(is_red, Or(is_green, is_blue))* | 0.9973 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Not(And(is_small, is_large))* | 0.9998 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Mutex(Unique Shape)* | 0.9999 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

#### Tarefa 2: Raciocínio Espacial (Horizontal)

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **LeftOf** | 0.6037 | 0.9050 | 0.8542 | 0.9767 | 0.9114 |
| **RightOf** | 0.5732 | 0.9333 | 0.8916 | 0.9867 | 0.9367 |
| **CloseTo** | 0.1323 | 0.9600 | 0.6471 | 1.0000 | 0.7857 |
| *Axioma: InBetween(x, y, z)* | 0.5502 | 0.8193 | 0.6587 | 0.9500 | 0.7780 |
| *Axioma: LastOnTheLeft(x)* | 0.5358 | 0.4000 | 0.0625 | 1.0000 | 0.1176 |
| *Axioma: LastOnTheRight(x)* | 0.4901 | 0.6400 | 0.1000 | 1.0000 | 0.1818 |
| *Axioma: Irreflexividade* | 0.9040 | 0.9200 | 1.0000 | 0.9200 | 0.9583 |
| *Axioma: Assimetria* | 0.7911 | 0.8544 | 1.0000 | 0.8544 | 0.9215 |
| *Axioma: Inverso* | 0.8767 | 0.9440 | 1.0000 | 0.9440 | 0.9712 |
| *Axioma: IsLeftOfAllSquares* | 0.8729 | 0.2400 | 0.2400 | 1.0000 | 0.3871 |
| *Axioma: SquareRightOfCircle* | 0.9945 | 0.9917 | 0.9916 | 1.0000 | 0.9958 |

#### Tarefa 3: Raciocínio Vertical

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Below** | 0.4976 | 0.9833 | 0.9866 | 0.9800 | 0.9833 |
| **Above** | 0.4949 | 0.9833 | 0.9932 | 0.9733 | 0.9832 |
| **StableEquilibrium** | 0.2166 | 0.9700 | 0.8636 | 1.0000 | 0.9268 |
| *Axioma: CanStack(x, y)* | 0.1418 | 0.9800 | 0.8667 | 1.0000 | 0.9286 |
| *Axioma: Inverso Vertical* | 0.9723 | 0.9872 | 1.0000 | 0.9872 | 0.9936 |
| *Axioma: Transitividade* | 0.9997 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

#### Tarefa 4: Raciocínio Composto

| Axioma (Query) | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Filtragem Composta** | 0.0100 | 0.9971 | 0.7643 | 0.9386 | 0.8425 |
| **Posição Absoluta** | 0.0223 | 0.9978 | 0.8951 | 1.0000 | 0.9446 |
| **Restrição Proximidade** | 0.9999 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

### Execução 2

#### Tarefa 1: Atributos e Classificação

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **is_red** | 0.2000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_green** | 0.3597 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_blue** | 0.4393 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_circle** | 0.1200 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_square** | 0.2793 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_cylinder** | 0.2000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_cone** | 0.1181 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_triangle** | 0.2800 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_small** | 0.3200 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_large** | 0.6800 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Not(And(is_red, is_green))* | 0.9999 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Or(is_red, Or(is_green, is_blue))* | 0.9987 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Not(And(is_small, is_large))* | 0.9998 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Mutex(Unique Shape)* | 0.9999 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

#### Tarefa 2: Raciocínio Espacial (Horizontal)

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **LeftOf** | 0.6019 | 0.9100 | 0.8661 | 0.9700 | 0.9151 |
| **RightOf** | 0.6180 | 0.8833 | 0.8194 | 0.9833 | 0.8939 |
| **CloseTo** | 0.1254 | 0.9567 | 0.6389 | 1.0000 | 0.7797 |
| *Axioma: InBetween(x, y, z)* | 0.5520 | 0.8114 | 0.6527 | 0.9283 | 0.7665 |
| *Axioma: LastOnTheLeft(x)* | 0.5378 | 0.5200 | 0.0769 | 1.0000 | 0.1429 |
| *Axioma: LastOnTheRight(x)* | 0.5360 | 0.5600 | 0.0833 | 1.0000 | 0.1538 |
| *Axioma: Irreflexividade* | 0.7924 | 0.8400 | 1.0000 | 0.8400 | 0.9130 |
| *Axioma: Assimetria* | 0.7836 | 0.8720 | 1.0000 | 0.8720 | 0.9316 |
| *Axioma: Inverso* | 0.8422 | 0.9008 | 1.0000 | 0.9008 | 0.9478 |
| *Axioma: IsLeftOfAllSquares* | 0.8072 | 0.0400 | 0.0400 | 1.0000 | 0.0769 |
| *Axioma: SquareRightOfCircle* | 0.9929 | 0.9933 | 0.9933 | 1.0000 | 0.9966 |

#### Tarefa 3: Raciocínio Vertical

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Below** | 0.4975 | 0.9800 | 0.9832 | 0.9767 | 0.9799 |
| **Above** | 0.4962 | 0.9717 | 0.9764 | 0.9667 | 0.9715 |
| **StableEquilibrium** | 0.2257 | 0.9667 | 0.8507 | 1.0000 | 0.9194 |
| *Axioma: CanStack(x, y)* | 0.1284 | 0.9867 | 0.8919 | 1.0000 | 0.9429 |
| *Axioma: Inverso Vertical* | 0.9679 | 0.9856 | 1.0000 | 0.9856 | 0.9927 |
| *Axioma: Transitividade* | 0.9990 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

#### Tarefa 4: Raciocínio Composto

| Axioma (Query) | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Filtragem Composta** | 0.0075 | 0.9993 | 0.9065 | 1.0000 | 0.9510 |
| **Posição Absoluta** | 0.0000 | 1.0000 | 0.0000 | 0.0000 | 0.0000 |
| **Restrição Proximidade** | 0.9948 | 0.9967 | 1.0000 | 0.9967 | 0.9983 |

### Execução 3

#### Tarefa 1: Atributos e Classificação

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **is_red** | 0.3600 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_green** | 0.3200 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_blue** | 0.3156 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_circle** | 0.2400 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_square** | 0.2000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_cylinder** | 0.2400 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_cone** | 0.1177 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_triangle** | 0.2000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_small** | 0.4400 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_large** | 0.5600 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Not(And(is_red, is_green))* | 0.9999 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Or(is_red, Or(is_green, is_blue))* | 0.9953 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Not(And(is_small, is_large))* | 0.9998 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Mutex(Unique Shape)* | 0.9999 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

#### Tarefa 2: Raciocínio Espacial (Horizontal)

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **LeftOf** | 0.5921 | 0.9250 | 0.8852 | 0.9767 | 0.9287 |
| **RightOf** | 0.6272 | 0.8633 | 0.7962 | 0.9767 | 0.8772 |
| **CloseTo** | 0.0990 | 0.9733 | 0.6667 | 1.0000 | 0.8000 |
| *Axioma: InBetween(x, y, z)* | 0.5326 | 0.8332 | 0.6807 | 0.9409 | 0.7899 |
| *Axioma: LastOnTheLeft(x)* | 0.5146 | 0.5600 | 0.0833 | 1.0000 | 0.1538 |
| *Axioma: LastOnTheRight(x)* | 0.5533 | 0.5600 | 0.0833 | 1.0000 | 0.1538 |
| *Axioma: Irreflexividade* | 0.8712 | 0.8800 | 1.0000 | 0.8800 | 0.9362 |
| *Axioma: Assimetria* | 0.8075 | 0.8896 | 1.0000 | 0.8896 | 0.9416 |
| *Axioma: Inverso* | 0.8438 | 0.9120 | 1.0000 | 0.9120 | 0.9540 |
| *Axioma: IsLeftOfAllSquares* | 0.7460 | 0.0000 | 0.0000 | 0.0000 | 0.0000 |
| *Axioma: SquareRightOfCircle* | 0.9913 | 0.9800 | 0.9798 | 1.0000 | 0.9898 |

#### Tarefa 3: Raciocínio Vertical

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Below** | 0.5020 | 0.9750 | 0.9703 | 0.9800 | 0.9751 |
| **Above** | 0.5030 | 0.9767 | 0.9735 | 0.9800 | 0.9767 |
| **StableEquilibrium** | 0.2185 | 0.9800 | 0.9091 | 1.0000 | 0.9524 |
| *Axioma: CanStack(x, y)* | 0.1522 | 0.9833 | 0.8925 | 1.0000 | 0.9432 |
| *Axioma: Inverso Vertical* | 0.9706 | 0.9808 | 1.0000 | 0.9808 | 0.9903 |
| *Axioma: Transitividade* | 0.9993 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

#### Tarefa 4: Raciocínio Composto

| Axioma (Query) | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Filtragem Composta** | 0.0096 | 0.9988 | 0.8661 | 1.0000 | 0.9283 |
| **Posição Absoluta** | 0.0151 | 0.9942 | 0.6186 | 0.9524 | 0.7500 |
| **Restrição Proximidade** | 0.9980 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

### Execução 4

#### Tarefa 1: Atributos e Classificação

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **is_red** | 0.2400 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_green** | 0.4400 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_blue** | 0.3163 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_circle** | 0.2000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_square** | 0.0398 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_cylinder** | 0.2400 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_cone** | 0.2382 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_triangle** | 0.2800 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_small** | 0.5600 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_large** | 0.4400 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Not(And(is_red, is_green))* | 0.9999 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Or(is_red, Or(is_green, is_blue))* | 0.9961 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Not(And(is_small, is_large))* | 0.9998 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Mutex(Unique Shape)* | 0.9999 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

#### Tarefa 2: Raciocínio Espacial (Horizontal)

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **LeftOf** | 0.5692 | 0.9117 | 0.8896 | 0.9400 | 0.9141 |
| **RightOf** | 0.5780 | 0.9067 | 0.8609 | 0.9700 | 0.9122 |
| **CloseTo** | 0.1209 | 0.9633 | 0.6562 | 1.0000 | 0.7925 |
| *Axioma: InBetween(x, y, z)* | 0.4899 | 0.8323 | 0.7033 | 0.8596 | 0.7736 |
| *Axioma: LastOnTheLeft(x)* | 0.4954 | 0.7200 | 0.1250 | 1.0000 | 0.2222 |
| *Axioma: LastOnTheRight(x)* | 0.5274 | 0.5200 | 0.0769 | 1.0000 | 0.1429 |
| *Axioma: Irreflexividade* | 0.9072 | 0.9600 | 1.0000 | 0.9600 | 0.9796 |
| *Axioma: Assimetria* | 0.8447 | 0.9296 | 1.0000 | 0.9296 | 0.9635 |
| *Axioma: Inverso* | 0.8558 | 0.9168 | 1.0000 | 0.9168 | 0.9566 |
| *Axioma: IsLeftOfAllSquares* | 0.9958 | 0.8000 | 0.8000 | 1.0000 | 0.8889 |
| *Axioma: SquareRightOfCircle* | 1.0000 | 0.9983 | 0.9983 | 1.0000 | 0.9992 |

#### Tarefa 3: Raciocínio Vertical

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Below** | 0.4957 | 0.9783 | 0.9832 | 0.9733 | 0.9782 |
| **Above** | 0.4960 | 0.9767 | 0.9799 | 0.9733 | 0.9766 |
| **StableEquilibrium** | 0.2456 | 0.9567 | 0.8219 | 1.0000 | 0.9023 |
| *Axioma: CanStack(x, y)* | 0.1402 | 0.9700 | 0.7882 | 1.0000 | 0.8816 |
| *Axioma: Inverso Vertical* | 0.9724 | 0.9872 | 1.0000 | 0.9872 | 0.9936 |
| *Axioma: Transitividade* | 0.9991 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

#### Tarefa 4: Raciocínio Composto

| Axioma (Query) | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Filtragem Composta** | 0.0034 | 0.9993 | 0.8125 | 0.9750 | 0.8864 |
| **Posição Absoluta** | 0.0813 | 0.9729 | 0.8245 | 0.8000 | 0.8121 |
| **Restrição Proximidade** | 0.9955 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

### Execução 5

#### Tarefa 1: Atributos e Classificação

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **is_red** | 0.1200 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_green** | 0.3998 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_blue** | 0.4799 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_circle** | 0.2800 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_square** | 0.3192 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_cylinder** | 0.2000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_cone** | 0.1189 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_triangle** | 0.0800 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_small** | 0.4000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **is_large** | 0.6000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Not(And(is_red, is_green))* | 0.9999 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Or(is_red, Or(is_green, is_blue))* | 0.9994 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Not(And(is_small, is_large))* | 0.9998 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| *Axioma: Mutex(Unique Shape)* | 0.9999 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

#### Tarefa 2: Raciocínio Espacial (Horizontal)

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **LeftOf** | 0.5903 | 0.9267 | 0.8926 | 0.9700 | 0.9297 |
| **RightOf** | 0.6166 | 0.8783 | 0.8110 | 0.9867 | 0.8902 |
| **CloseTo** | 0.1212 | 0.9700 | 0.6786 | 1.0000 | 0.8085 |
| *Axioma: InBetween(x, y, z)* | 0.5309 | 0.8399 | 0.6975 | 0.9174 | 0.7925 |
| *Axioma: LastOnTheLeft(x)* | 0.5372 | 0.6000 | 0.0909 | 1.0000 | 0.1667 |
| *Axioma: LastOnTheRight(x)* | 0.5580 | 0.4800 | 0.0714 | 1.0000 | 0.1333 |
| *Axioma: Irreflexividade* | 0.8570 | 0.9200 | 1.0000 | 0.9200 | 0.9583 |
| *Axioma: Assimetria* | 0.8098 | 0.9024 | 1.0000 | 0.9024 | 0.9487 |
| *Axioma: Inverso* | 0.8348 | 0.8880 | 1.0000 | 0.8880 | 0.9407 |
| *Axioma: IsLeftOfAllSquares* | 0.7835 | 0.2400 | 0.2400 | 1.0000 | 0.3871 |
| *Axioma: SquareRightOfCircle* | 0.9865 | 0.9917 | 0.9915 | 1.0000 | 0.9958 |

#### Tarefa 3: Raciocínio Vertical

| Predicado / Axioma | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Below** | 0.4971 | 0.9867 | 0.9899 | 0.9833 | 0.9866 |
| **Above** | 0.4941 | 0.9817 | 0.9865 | 0.9767 | 0.9816 |
| **StableEquilibrium** | 0.2200 | 0.9467 | 0.7647 | 1.0000 | 0.8667 |
| *Axioma: CanStack(x, y)* | 0.1781 | 0.9517 | 0.7411 | 1.0000 | 0.8513 |
| *Axioma: Inverso Vertical* | 0.9762 | 0.9904 | 1.0000 | 0.9904 | 0.9952 |
| *Axioma: Transitividade* | 0.9995 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

#### Tarefa 4: Raciocínio Composto

| Axioma (Query) | Sat (Agg) | Acurácia | Precisão | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Filtragem Composta** | 0.0130 | 0.9988 | 0.9138 | 0.9938 | 0.9521 |
| **Posição Absoluta** | 0.0391 | 0.9939 | 0.8824 | 0.9091 | 0.8955 |
| **Restrição Proximidade** | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |