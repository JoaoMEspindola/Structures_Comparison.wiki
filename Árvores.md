# Estruturas em árvore

## Árvore de pesquisa

<p align = "justify">É uma estrutura de dados muito eficiente para armazenar informações quando há necessidade de considerar estes itens:</p>

- Acesso direto e sequencial eficiente.
- Facilidade de inserção e remoção de dados.
- Baixa utilização de memória.
- Utilização de memória primária e secundária.

<p align = "justify">A árvore é formada por nós, o primeiro nó é chamado de raiz, e cada nó aponta para outros dois, que são chamados de filhos esquerdo e direito. Os elementos maiores ficam na subárvore direita e os menores na subárvore esquerda.</p>

<img src = "imgs/exemploArvorePesquisa.png">

## Árvore binária de pesquisa

### Pesquisa

``` pascal
input : k → Investigated key
input : p → No
output: record in binary search tree
if p == null:
    print(’[Error]: Record does not present in the tree’)
else if k < p.reg.key:
    BinarySearch(k, p.left)
else if k > p.reg.key:
    BinarySearch(k, p.right)
else:
    return p.reg;
```