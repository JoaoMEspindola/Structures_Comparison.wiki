<div align = "justify">

# Estruturas em árvore

## Árvore de pesquisa

É uma estrutura de dados muito eficiente para armazenar informações quando há necessidade de considerar estes itens:

- Acesso direto e sequencial eficiente.
- Facilidade de inserção e remoção de dados.
- Baixa utilização de memória.
- Utilização de memória primária e secundária.

A árvore é formada por nós, o primeiro nó é chamado de raiz, e cada nó aponta para outros dois, que são chamados de filhos esquerdo e direito. Os elementos maiores ficam na subárvore direita e os menores na subárvore esquerda.

![Scrennshot](imgs/exemploArvorePesquisa.png "fig-1")

## Árvore binária de pesquisa

### Pesquisa

A pesquisa da árvore binária possui como caso médio $O$($log_{n}$)

``` pascal
entrada : k → elemento a ser pesquisado
entrada : p → No
saida: registro em uma arvore binaria de pesquisa
if p == null:
    print(’[Error]: registro nao esta presente na arvore’)
else if k < p.reg.key:
    pesquisaBinaria(k, p.left)
else if k > p.reg.key:
    pesquisaBinaria(k, p.right)
else:
    return p.reg;
```

### Inserção

``` pascal
entrada : reg → registro para inserir
entrada : p → No
output: arvore que sera inserido o novo registro
if p == null:
    new(p);
    p.left = null;
    p.right = null;
    p.reg = reg;
else if reg.key < p.reg.key:
    Insert(reg, p.left)
else if reg.key > p.reg.key:
    Insert(reg, p.right)
else:
    print(’[Error]: Registro ja esta presente na arvore!’);
```

### Remoção

Para fazer a remoção de um nó da árvore binária precisa-se de um outro método, o predecessor, que encontra o nó que substituirá o que será removido.

#### Predecessor

``` pascal
entrada : root → start pointer of the tree
entrada : p → pointer in the tree
saida: a pointer with predecessor
if root.right != null:
    predecessor(p, root.right)
else:
    p.reg = root.reg;
    p = root;
    root = root.left;
    dispose(p)
```

#### Remover

```pascal
entrada : t → start pointer of the tree
entrada : reg → record to remove
saida: binary search tree without the record
if t == null:
    print(’[Error]: The searched record is not in the binary tree’)
if reg.key < t.reg.key:
    Remove(reg, t.left)
if reg.key > t.reg.key:
    Remove(reg, t.right)
if t.right == null
    aux = t;
    t = t.left;
    dispose(aux);
if t.left != null:
    predecessor(t, t.left);
aux = t;
t = t.right;
dispose(aux);
```

# Árvore AVL

## Balanceamento

As árvores binárias possuem a desvantagem de diretamente ligada ao conjunto de dados utilizados, por exemplo, ao utilizar uma entrada com elementos previamente ordenados, a árvore se igualará a uma estrutura de vetor. Com isso, criou-se estruturas de balanceamento para amenizar esta desvantagem.
O objetivo da Árvore AVL está em manter as subárvores esquerda e direita com altura aproximada $O$($log_{n}$).
Para garantir o balanceamento, a AVL calcula o desequilíbrio a partir da profundidade (nível) do nó mais distante de cada subárvore. Caso esse se encontre com um índice de desbalanceamento maior ou igual a 2, a árvore é recomposta por rotações

</div>