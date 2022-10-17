<div align = "justify">

# Resultados

A fim de comparar a eficiência das estruturas para tal tarefa, deve-se comparar o tempo de processamento de cada uma e tirar uma conclusão de qual poderia ser a melhor escolha para a realização deste exercício. Porém, levarei também em consideração a dificuldade de implementação visto que as estruturas apresentadas na página [Lógica](https://github.com/JoaoMEspindola/Structures_Comparison/wiki/3-L%C3%B3gica) são extremamente simples comparando-as com as Árvores.

Como em todo teste de processamento de um determinado programa, deve-se levar em consideração a implementação da estrutura em código e a máquina na qual rodará o programa. Para efeito comparativo dos resultados dos testes a seguir, deve-se mostrar a configuração do computador que os obteve:

- Processador: AMD Ryzen 5 3400G
- Memória RAM: 16GB 3000mhz

Para a realização de testes, foi utilizado um arquivo <i>.txt</i> adicional denominado <i><b>consulta.txt</i></b> que contém 10.000 pontos flutuantes em que 60% destes estão presentes nos arquivos que o usuário selecionará. Nos arquivos que possuem menos de 10.000 entradas, 60% deste terá pontos que existem no arquivo <i>consulta</i>.

| Entrada: 500|Inserção |Pesquisa| Busca | Total| Dificuldade|
|-|-|-|-|-|-|
|<i><p align = center>Árvore AVL</p></i>|0,0003447s|0,0021055s|0,0019439s|0,0043942s|<p align = center>Alta</p>
|<i><p align = center>Árvore Binária</p></i>|0,0003944s|0,0022811s|0,0023517s|0,0050272s|<p align = center>Média</p>
|<i><p align = center>Árvore RB</p></i>|0,0002987s|0,0020913s|0,0016710s|0,0040610s|<p align = center>Muito Alta</p>
|<i><p align = center>Unordered_Map</p></i>| 0,0004812s |0,0030039s |0,0028722s|0,0063573s |<p align = center>Baixa</p>
|<i><p align = center>Map</p></i> | 0,0006884s |0,0039256s |0,0028437s |0,0074576s |<p align = center>Baixa</p>
|<i><p align = center>Vector</p></i>| 0,0002926s |0,0035580s |0,0029654s |0,0068160s |<p align = center>Baixa</p>
</hr>

| Entrada: 5000|Inserção |Pesquisa| Busca | Total| Dificuldade|
|-|-|-|-|-|-|
|<i><p align = center>Árvore AVL</p></i>| 0,0037765s|0,0027660s |0,0027926s |0,0093351s |<p align = center>Alta</p>
|<i><p align = center>Árvore Binária</p></i>| 0,0029268s|0,0027690s |0,0025079s |0,0082040s |<p align = center>Média</p>
|<i><p align = center>Árvore RB</p></i>| 0,0031713s|0,0031602s |0,0021443s|0,0084758s |<p align = center>Muito Alta</p>
|<i><p align = center>Unordered_Map</p></i>| 0,0046750s|0,0032629s |0,0042205s |0,0121585s |<p align = center>Baixa</p>
|<i><p align = center>Map</p></i>| 0,0071481s|0,0050116s |0,0045288s|0,0166885s |<p align = center>Baixa</p>
|<i><p align = center>Vector</p></i> | 0,0031267s|0,0036071s |0,0049732s |0,0117069s |<p align = center>Baixa</p>
</hr>

| Entrada: 50000 |Inserção |Pesquisa| Busca | Total| Dificuldade|
|-|-|-|-|-|-|
|<i><p align = center>Árvore AVL</p></i>| 0,0483411s|0,0038469s |0,0044144s|0,0566024s |<p align = center>Alta</p>
|<i><p align = center>Árvore Binária</p></i>| 0,0393133s|0,0037024s |0,0040017s |0,0470174s |<p align = center>Média</p>
|<i><p align = center>Árvore RB</p></i>| 0,0352896s|0,0036761s |0,0018904s |0,0408562s |<p align = center>Muito Alta</p>
|<i><p align = center>Unordered_Map</p></i>| 0,0529513s|0,0031187s |0,0054852s |0,0615552s |<p align = center>Baixa</p>
|<i><p align = center>Map</p></i>| 0,0699169s|0,0055012s |0,0080330s |0,0834511s |<p align = center>Baixa</p>
|<i><p align = center>Vector</p></i> | 0,0342992s|0,0045497s |0,0216945s |0,0605434s |<p align = center>Baixa</p>
</hr>

| Entrada: 500000|Inserção |Pesquisa| Busca | Total| Dificuldade|
|-|-|-|-|-|-|
|<i><p align = center>Árvore AVL</p></i>| 0,8068781s |0,0048172s |0,0079588s |0,819654s |<p align = center>Alta</p>
|<i><p align = center>Árvore Binária</p></i>| 0,5482564s |0,0041830s|0,0072549s |0,559694s |<p align = center>Média</p>
|<i><p align = center>Árvore RB</p></i>| 0,5098747s |0,0052700s| 0,0016138s |0,516758s |<p align = center>Muito Alta</p>
|<i><p align = center>Unordered_Map</p></i>| 0,5710423s|0,0039305s |0,0059003s |0,580873s |<p align = center>Baixa</p>
|<i><p align = center>Map</p></i>| 0,7824501s|0,0087321s |0,0106019s |0,801782s |<p align = center>Baixa</p>
|<i><p align = center>Vector</p></i> | 0,3843882s |0,0067361s |0,2850490s |0,676173s |<p align = center>Baixa</p>
</hr>


Observando os dados inseridos nas tabelas, pode-se construir os seguintes gráficos:

<p float="left">
<img src="imgs/Grafico500.png" width="49%"/>
<img src="imgs/Grafico5000.png" width="48.05%"/>
</p>

<p float="left">
<img src="imgs/Grafico50000.png" width="48.93%"/>
<img src="imgs/Grafico500000.png" width="49%"/>
</p>

# Conclusão

Após a análise de todos os dados plotados e demonstrados, pode-se chegar na conclusão que a Árvore Red-Black teve a melhor perfomance dentre as estruturas utilizadas, porém, como sua implementação é bem mais complicada em relação as outras, pode-se trazer como melhor perfomance a Árvore Binária, que demonstrou ótimos tempos e possui um nivel médio de implementação.

Além deste teste, foram feitos outros dois: 
- O arquivo de consulta possuía quase nenhum ponto flutuante em comum com o arquivo de 500.000 entradas.
- O arquivo de consulta estava completamente dentro do arquivo de 500.000

O resultado de ambos os novos testes foram coerentes ao teste geral.

</div>