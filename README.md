# Biblioteca de Grafos

Biblioteca em Python para grafos não direcionados e ponderados, com um menu no terminal para testar cada operação. Os algoritmos foram implementados do zero, sem bibliotecas externas.

## Funcionalidades

- Ordem, tamanho e densidade do grafo
- Vizinhos e grau de um vértice
- Verificação de articulação, com busca em profundidade
- Busca em largura, com as arestas fora da árvore de busca
- Componentes conexas
- Detecção de ciclos
- Distâncias e caminhos mínimos, com Floyd-Warshall

## Como rodar

Precisa do Python 3.10 ou mais recente.

```bash
cd "TP1 - Grafos"
python main.py
```

Quando o programa pedir o caminho do arquivo, digite `teste.txt`.

## Formato do arquivo

A primeira linha tem o número de vértices. As demais têm uma aresta cada, com origem, destino e peso.

```text
7
1 2 1.2
2 5 2.3
3 4 -0.3
```


Trabalho prático da graduação em Ciência da Computação, UFV - Campus Florestal (2024).
