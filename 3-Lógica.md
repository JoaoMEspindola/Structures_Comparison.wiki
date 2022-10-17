<div align = "justify">

# Lógica

## Inserção no arquivo

Para que sejam gerados os pontos flutuantes aleátorios nos arquivos, fora feito aplicação que transforma números inteiros da função <code>rand()</code> do C++ em variáveis tipo <i>double</i>. 

```c++
double rand_double(){ //esta função divide um número aleatório inteiro pelo maior número que a função rand() aceita (RAND_MAX).
    return ((double)rand()) / ((double)RAND_MAX);
}

double rand_double_interval(double a, double b){ //esta função recebe um intervalo de números fornecido pelo usuário para que sejam feitos pontos flutuantes neste meio.
    return rand_double() * (b - a) + a;
}
```

## Inserção nas estruturas

A inserção dos pontos flutuantes parte de uma mesma função que foi adaptada para cada estrutura corretamente. Esta função recebe o nome do arquivo escolhido pelo usuário e escreve diretamente dele na variável desejada sendo repetida até o fim do arquivo.

```c++
void insertOnRBRecord(RBTree **t, string file, RBRecord r){//exemplo de inserção na Árvore Red-Black
  ifstream f;
  f.open(file + ".txt");
  while (f >> r.key){
    insertRBTree(t, t, t, r);
  }
  f.close();
}
```

## Map, Unordered_Map e Vector

Como foi dito na página de [Árvores](https://github.com/JoaoMEspindola/Structures_Comparison/wiki/2-%C3%81rvores) as implementações das mesmas, exceto a remoção da Árvore Red-Black, fora proporcionada pelo nosso professor <a href = "https://github.com/mpiress"> Michel</a>. Porém, há também a implementação de outras três estruturas no trabalho, o <code>Map</code> que simula uma Árvore RB, o <code>Unordered_Map</code> que simula uma Hash e o <code>Vector</code>, todas essas são funções próprias da linguagem C++ e podem ser encontradas nas seguintes bibliotecas, respectivamente.

- <code>#include "map"</code>
- <code>#include "unordered_map"</code>
- <code>#include "vector"</code>

### Map e Unordered_Map

A implementação de ambos é extremamente parecida, utilizando uma varíavel do tipo <code>auto</code>, que recebe qualquer tipo, é possíver criar um <i>iterador</i> que percorrerá a estrutura e utilizando <code>find()</code> e <code>erase()</code> pode-se encontrar e deletar, respectivamente, aquela posição da estrutura.

```c++
void searchOnUnMap(double value, unordered_map <double, double>* unMap){
    auto it = (*unMap).find(value);

    if (it != (*unMap).end()){ // se a posição atual for a última posição do mapa logo não terá encontrado o elemento
        return;
    }
}

void deleteOnUnMap(double value, unordered_map <double, double>* unMap){
    auto it = (*unMap).find(value);

    if (it != (*unMap).end()){
        (*unMap).erase(it);
    }
    return;
}
```

### Vector

A implementação do vector é também bem simples, visto que o C++ também disponibiliza funções prontas para a <b>Pesquisa Binária</b> necessária. Há atualmente três tipos de funções que fazem a Pesquisa Binária no C++, porém utiliza-se apenas duas neste programa:
- <a href = "https://cplusplus.com/reference/algorithm/binary_search/"> binary_search() </a>que retorna se aquele elemento a ser pesquisado existe ou não no vetor ordenado.
- <a href = "https://cplusplus.com/reference/algorithm/lower_bound/"> lower_bound() </a>que retorna a posição daquele elemento a ser pesquisado.

Para que seja possível a utilização destas funções no programa, o vetor deve estar completamente ordenado, e para isso, a linguagem se mostra útil novamente, disponibilizando a função <a href = "https://cplusplus.com/reference/algorithm/sort/?kw=sort"> sort()</a> que ordenará o <code>vector</code> diretamente no espaço de memória alocado pelo mesmo.

#### Remoção e Pesquisa

Assim como nos <code>Maps</code>, o <code>vector</code> também possui a função <code>erase()</code> que removerá a posição retornada pela <b>Pesquisa Binária</b>.

```c++
bool searchVector(double value, vector <double>* vet){
    return binary_search((*vet).begin(), (*vet).end(), value);
}

void deleteVector(double value, vector <double>* vet){
    if (searchVector(value, vet)){
        (*vet).erase(lower_bound((*vet).begin(), (*vet).end(), value));
    }
    return;
}
```

</div>