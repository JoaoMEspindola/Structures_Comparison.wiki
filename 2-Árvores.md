<div align = "justify">

# Estruturas em árvore

## Árvore de pesquisa

É uma estrutura de dados muito eficiente para armazenar informações quando há necessidade de considerar estes itens:

- Acesso direto e sequencial eficiente.
- Facilidade de inserção e remoção de dados.
- Baixa utilização de memória.
- Utilização de memória primária e secundária.

A árvore é formada por nós, o primeiro nó é chamado de raiz, e cada nó aponta para outros dois, que são chamados de filhos esquerdo e direito. Os elementos maiores ficam na subárvore direita e os menores na subárvore esquerda.

<p align = center> <img src="imgs/exemploArvorePesquisa.png"> </p>
<p align = center> <i>Figura 1: Exemplo de uma árvore de pesquisa </i></p>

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
Para garantir o balanceamento, a AVL calcula o desequilíbrio a partir da profundidade (nível) do nó mais distante de cada subárvore. Caso esse se encontre com um índice de desbalanceamento maior ou igual a 2, a árvore é recomposta por rotações para tratamento do problema.

### Rotações

``` pascal
entrada : t → raiz da arvore
saida: arvore balanceada
aux = t.left;
t.left = aux.right;
aux.right = t;
t.peso = MaxWeight(getWeight(t.left), getWeight(t.right)) + 1;
aux.peso = MaxWeight(getWeight(aux.left), t.peso) + 1;
t = aux;
```

Para que seja alterado o sentido da rotação basta apenas trocar o ponteiro dos filhos, os que apontam para o filho esquerdo apontará para o direito e vice-versa.

#### Rotações duplas

```pascal
entrada : t → raiz da arvore
saida: arvore balanceada
rotacaoSimplesEsquerda(t.left);
rotacaoSimplesDireita(t);
```

### Pesquisa, Inserção e Remoção

Estas funções na árvore AVL são basicamente a mesma coisa da Árvore Binária padrão, porém, terá uma detecção de desbalaceamento que acionará as rotações anteriormente citadas.

<p align = center> <img src="imgs/exInsercaoAVL.png" width = 60%> </p>
<p align = center> <i>Figura 2: Exemplo de uma inserção em uma árvore AVL</i></p>

<p align = center> <img src="imgs/exemploRotacao.png" width = 60%> </p>
<p align = center> <i>Figura 3: Exemplo de uma rotação dupla em uma árvore AVL</i></p>

## Árvore Red-Black

As Árvores Red-Black são mais uma estrutura de dados que apresenta uma forma própria de balancear e amenizar a maior desvantagem da Árvore Binária.

Ao restringir suas inserções e remoções pela coloração de seus nós, a árvore vermelho e preta garante que nenhum de seus caminhos terá comprimento maior que duas vezes (2x) o comprimento de qualquer outro caminho existente na árvore. Tornando-a assim, uma Árvore parcialmente balanceada.

Para garantir a integridade da Árvore Red-Black, a mesma possui algumas propriedades:

* Todo nó é vermelho ou preto.
* A raiz é sempre preta, mesmo sendo o único nó.
* Todo nó folha define seus filhos em nill como sendo pretos
* Se um nó é vermelho, então ambos os vizinhos são pretos
* Para todo nó, todos os caminhos até as folhas apresentam o mesmo número de nós pretos
* Para cada nova inserção, o nó criado começa com a cor vermelha.

### Inserção

Para representar a inserção, fora feito um Fluxograma que segue cada condição apresentada pelos casos da Árvore RB. 

<p align = center> <img src="imgs/R.B Insertion.jpeg" width = 70%> </p>
<p align = center> <i>Figura 4: Fluxograma da inserção de um nó da Árvore Red-Black</i></p>


### Remoção

O método de remoção desta estrutura é o que a torna algo de complicada implementação, para tanto, adaptou-se o código apresentado em [1] para a linguagem C++. Segue os três métodos necessários para a remoção de um nó da Árvore Red-Black segundo Cormen.

#### RB-Transplant

<p align = center> <img src="imgs/exTransplant.png" width = 30%> </p>
<p align = center> <i>Figura 5: Método RB-Transplant da Árvore Red-Black. Retirado de [1]</i></p>

<p align = center> <img src="imgs/exDeleteRB.png" width = 30%> </p>
<p align = center> <i>Figura 6: Método Delete da Árvore Red-Black</i></p>

<p align = center> <img src="imgs/exDeleteFixup.png" width = 50%> </p>
<p align = center> <i>Figura 7: Método Delete-Fixup da Árvore Red-Black</i></p>

# Referências

[1] CORMEN, Thomas</b>. Algoritmos - Teoria e Prática 3º Ed. São Paulo: ELSEVIER ISBN13, 2012.

</div>