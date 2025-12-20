# IA_Trabalho_Final_NeSy_e_LTN

Trabalho final da disciplina Inteligência Artificial.

## Sumário

- [Equipe](#alunos)
- [Conceitos: NeSy e LTN](#breve-descrição-de-nesy-e-ltn)
- [Sobre o Dataset CLEVR](#dataset-clevr)
- [Resultados: Dataset da Equipe](#satisfação-tabela-de-métricas-das-fórmulas-do-modelo-treinado-com-o-dataset-criado-pela-equipe)

Os resultados para datasets aleatórios estão presentes no notebook, com possibilidade de ser reproduzido.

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

Depois, em vez de treinar novas redes para cada problema difícil, aproveitamos esses predicados já existentes para construir o raciocínio complexo. Nós apenas combinamos o que o modelo já sabia usando conectores lógicos (como "E", "OU", "Implica", etc) para formar regras mais elaboradas. 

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

As métricas clássicas de classificação, como Acurácia, Precisão, Recall e F1-score, foram calculadas apenas para os predicados aprendidos que possuem ground truth explícito no dataset, como os predicados LeftOf e RightOf. Tratamos esses casos como problemas de classificação binária, pois existe um rótulo verdadeiro ou falso para cada par de objetos, permitindo a comparação direta entre as predições do modelo e os valores reais.

Para fórmulas compostas, macros lógicos e axiomas globais, essas métricas não foram aplicadas, pois não há ground truth supervisionado. Nesses casos, a avaliação foi feita exclusivamente por meio da satisfatibilidade fuzzy agregada SatAgg, que mede o grau de satisfação das fórmulas lógicas conforme o formalismo das Logic Tensor Networks, sendo a métrica adequada para avaliar consistência lógica e coerência global do modelo.

### Tarefa 1

| Tipo      | Nome                       | SatAgg   | Accuracy | Precision | Recall | F1 Score |
|-----------|----------------------------|----------|----------|-----------|--------|----------|
| Predicado | is_red                     | 0.999680 | 1.0      | 1.0       | 1.0    | 1.0      |
| Predicado | is_green                   | 0.999686 | 1.0      | 1.0       | 1.0    | 1.0      |
| Predicado | is_blue                    | 0.999678 | 1.0      | 1.0       | 1.0    | 1.0      |
| Predicado | is_circle                  | 0.999669 | 1.0      | 1.0       | 1.0    | 1.0      |
| Predicado | is_square                  | 0.999672 | 1.0      | 1.0       | 1.0    | 1.0      |
| Predicado | is_cylinder                | 0.999669 | 1.0      | 1.0       | 1.0    | 1.0      |
| Predicado | is_cone                    | 0.999677 | 1.0      | 1.0       | 1.0    | 1.0      |
| Predicado | is_triangle                | 0.999668 | 1.0      | 1.0       | 1.0    | 1.0      |
| Predicado | is_large                   | 0.999660 | 1.0      | 1.0       | 1.0    | 1.0      |
| Predicado | is_small                   | 0.999652 | 1.0      | 1.0       | 1.0    | 1.0      |
| Axioma    | Cobertura de Formas        | 0.999567 | N/A      | N/A       | N/A    | N/A      |
| Axioma    | Exclusão (Circle/Square)   | 0.999853 | N/A      | N/A       | N/A    | N/A      |
| Axioma    | Cobertura de Cores         | 0.999706 | N/A      | N/A       | N/A    | N/A      |
| Axioma    | Exclusão de Tamanho        | 0.999767 | N/A      | N/A       | N/A    | N/A      |


### Tarefa 2

| Tipo       | Nome                           | SatAgg   | Accuracy | Precision | Recall | F1 Score |
|------------|--------------------------------|----------|----------|-----------|--------|----------|
| Relação    | leftOf                         | 0.883906 | 0.9936   | 0.986711  | 1.0    | 0.993311 |
| Relação    | rightOf                        | 0.816771 | 0.9712   | 0.942857  | 1.0    | 0.970588 |
| Axioma     | Irreflexividade (Left)         | 0.959270 | N/A      | N/A       | N/A    | N/A      |
| Axioma     | Assimetria (Left)              | 0.942593 | N/A      | N/A       | N/A    | N/A      |
| Axioma     | Inverso (Left <-> Right)       | 0.832782 | N/A      | N/A       | N/A    | N/A      |
| Axioma     | Transitividade                 | 0.986399 | N/A      | N/A       | N/A    | N/A      |
| Definição  | Exists InBetween               | 0.541670 | N/A      | N/A       | N/A    | N/A      |
| Condicional| Square RightOf Circle          | 0.925878 | N/A      | N/A       | N/A    | N/A      |


### Tarefa 3

| Tipo       | Nome                               | SatAgg   | Accuracy | Precision | Recall | F1 Score |
|------------|------------------------------------|----------|----------|-----------|--------|----------|
| Relação    | below                              | 0.897768 | 1.0      | 1.0       | 1.0    | 1.0      |
| Relação    | above                              | 0.892326 | 1.0      | 1.0       | 1.0    | 1.0      |
| Axioma     | Inverso (Below <-> Above)          | 0.955817 | N/A      | N/A       | N/A    | N/A      |
| Axioma     | Transitividade (Vertical)          | 0.998997 | N/A      | N/A       | N/A    | N/A      |
| Axioma     | Irreflexividade (Above)            | 0.973860 | N/A      | N/A       | N/A    | N/A      |
| Definição  | Exists CanStack                    | 0.360878 | N/A      | N/A       | N/A    | N/A      |


### Tarefa 4

| Tipo          | Nome                                   | SatAgg   | Accuracy | Precision | Recall | F1 Score |
|---------------|----------------------------------------|----------|----------|-----------|--------|----------|
| Raciocínio    | Filtragem Composta (Exists)             | 0.067000 | N/A      | N/A       | N/A    | N/A      |
| Raciocínio    | Posição Absoluta (Exists)               | 0.109767 | N/A      | N/A       | N/A    | N/A      |
| Regra Global  | Restr. Proximidade (Triângulos)         | 0.999364 | N/A      | N/A       | N/A    | N/A      |