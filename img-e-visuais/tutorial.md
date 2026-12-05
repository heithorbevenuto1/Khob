<h1 align=center>KARNAUGH</h1>
<h2 align=center>Índice</h2>

<ul>
  <li>O que é</li>
  <li>Tabela verdade e variáveis de entrada e saída</li>
  <li>Como usar Karnaugh
    <ul>
      <li>1 variável  (1x2 - 2 bits)</li>
      <li>2 variáveis (2x2 - 4 bits)</li>
      <li>3 variáveis (2x4 - 8 bits)</li>
      <li>4 variáveis (4x4 - 16 bits)</li>
      <li>5 variáveis (4x8 - 32 bits)</li>
      <li>6 variáveis (8x8 - 64 bits)</li>
      <li>7 variáveis (8x16 - 128 bits)</li>
    </ul>
  </li>
  <li>Como usa a aplicação</li>
</ul>

# Sobre a aplicação

## Como utilizar
<li>Mapa de Karnaugh: Acesse a ferramenta pelo menu inicial, insira uma sequência de valores binários (0 e 1), podendo utilizar X para condições indiferentes. Escolha o tamanho do mapa ou utilize a opção automática e gere o resultado para visualizar o mapa e a tabela verdade.

<li>Conversor de Bases: Acesse o conversor, digite o número desejado, selecione sua base de origem (Binária, Decimal, Octal ou Hexadecimal) e clique em converter. O programa apresentará os valores equivalentes nas outras bases.

<li>Módulo de Treinamento: Utilize essa opção para estudar os conceitos de Mapas de Karnaugh, variáveis, tabelas verdade e formação de grupos.

<li>Configurações: Permite configurar e personalizar a aparência do programa, por exemplo, escolhendo entre os temas claro, escuro ou automático.


# Sobre o assunto
## O que é
O Mapa de Karnaugh é um método de simplificação lógica em eletrônica digital mais eficiente e fácil que o uso de expressões booleanas.<br>Enquanto a álgebra booleana exige aplicar dezenas de regras (De Morgan, absorção, distribuição...), o mapa resolve a mesma simplificação apenas visualmente, agrupando células vizinhas. <br>O mapa de Karnaugh pega os bits da saída e organiza em um mapa. Essa organização é feita para achar a fórmula do circuito lógico.

## Tabela verdade e variáveis de entrada e saída

O mapa de Karnaugh é utilizado até 6 variáveis, o mais comum de se ver é de 2, 3 e 4 variáveis. Mais do que 6 perde a vantagem visual. Entretanto, o programa suporta até 7 variáveis (128 bits) por futuras intenções de resolução por fórmula automática
### S
Neste artigo usaremos o S como saída, enquanto as letras iniciando em A serão a entrada, por ir até 6 elas são: A, B, C, D, E e F. Entretanto, o uso de 5 ou 6 variáveis é pouco usado, logo a aplicação usará <br>A saída não segue um valor fixo, ela vai variar dependendo das necessidades do circuito, portanto neste arquivo ela será representada com espaços vazios.


### Tabela verdade 
A tabela é onde se organiza a saída lógica por meio da decisão de cada entrada, temos as variáveis (ABCDEF) no modelo padrão e o adotado pelo programa KHOB e sua equipe de desenvolvimento. Cada variável é uma entrada, podendo ser ligado (1) ou desligado (0). Com isso pode-se analisar para achar a saída desejada, exemplo: quando o botão A estiver ligado (1) e B desligado (0) quero que a saída esteja ligada (1), logo:
|A|B|S|
|-|-|-|
|1|0|1|


a organização das portas vai de A até F (depende do número de variáveis), da esquerda para a direita, o pulo a organização varia de 0 e 1, onde o do lado é metade da anterior, exemplo:

|A|B|C|S|
|-|-|-|-|
|0|0|0| |
|0|0|1| |
|0|1|0| |
|0|1|1| |
|1|0|0| |
|1|0|1| |
|1|1|0| |
|1|1|1| |
### 1 variável
A tabela verdade com uma variável possui apenas 1 entrada e dois estados, desligado (0) e ligado (1), junto a isso possui poucas possibilidades de circuito.<br>Seu uso pode ser resumido a ligado e desligado.
|A|S|
|-|-|
|0| |
|1| |

### 2 variáveis
A tabela verdade de 2 variáveis começa a ser mais usual, a cada variável adicionada a tabela dobra
|A|B|S|
|-|-|-|
|0|0| |
|0|1| | 
|1|0| |
|1|1| |
### 3 variáveis
|A|B|C|S|
|-|-|-|-|
|0|0|0| |
|0|0|1| |
|0|1|0| | 
|0|1|1| | 
|1|0|0| |
|1|0|1| |
|1|1|0| |  
|1|1|1| | 

### 4 variáveis

|A|B|C|D|S|
|-|-|-|-|-|
|0|0|0|0| |
|0|0|0|1| |
|0|0|1|0| |
|0|0|1|1| |
|0|1|0|0| | 
|0|1|0|1| |
|0|1|1|0| |
|0|1|1|1| |
|1|0|0|0| |
|1|0|0|1| |
|1|0|1|0| |
|1|0|1|1| |
|1|1|0|0| |
|1|1|0|1| |
|1|1|1|0| |
|1|1|1|1| | 

### 5 variáveis

|A|B|C|D|E|S|
|-|-|-|-|-|-|
|0|0|0|0|0| |
|0|0|0|0|1| | 
|0|0|0|1|0| | 
|0|0|0|1|1| |   
|0|0|1|0|0| |  
|0|0|1|0|1| |  
|0|0|1|1|0| |  
|0|0|1|1|1| |  
|0|1|0|0|0| |  
|0|1|0|0|1| |  
|0|1|0|1|0| |  
|0|1|0|1|1| | 
|0|1|1|0|0| |
|0|1|1|0|1| |
|0|1|1|1|0| |
|0|1|1|1|1| |
|1|0|0|0|0| |
|1|0|0|0|1| |
|1|0|0|1|0| |
|1|0|0|1|1| |
|1|0|1|0|0| |
|1|0|1|0|1| |
|1|0|1|1|0| |
|1|0|1|1|1| |
|1|1|0|0|0| |
|1|1|0|0|1| |
|1|1|0|1|0| |
|1|1|0|1|1| |
|1|1|1|0|0| |
|1|1|1|0|1| | 
|1|1|1|1|0| | 
|1|1|1|1|1| |

## Karnaugh

O mapa de Karnaugh como anteriormente dito, é uma simplificação visual e simples de encontrar a equação lógica a partir da saída. <br> O mapa de Karnaugh pode ser expandido, a cada variável ele dobra, primeiro para a direita e depois para baixo, uma cópia do anterior só que invertido. exemplo:

|A/B|0|1|
|-|-|-|  
|**0**|||
|**1**|||    

|A/BC|0 +"0" = 00|"0" +"1" = 01|+|11|10|
|-|-|-|-|-|-|
|**0**| | | | | |
|**1**| | | | | |

|A/BC|00|01|11|10|
|-|-|-|-|-|
|**0**| | | | |
|**1**| | | | | 

como podemos observar, ao passar de 2 variáveis para 3, o mapa duplicou para a direita e os números inverteram, onde era 0 virou 1 e onde era 1 virou 0 (00 → 11 e 01 → 10). Além disso, foi adicionado a variável C, para se guiar é só analisar a posição, como é BC, o primeiro dígito é para o B e o segundo para o C. Esses números você utiliza para encontrar na tabela verdade e posicionar na casa exata do Karnaugh, como se fossem coordenadas, exemplo:

|A|B|C|S|
|-|-|-|-|
|1|0|1|X|

Essa posição diz que o X está na linha onde A é 1, B é 0 e C é 1, no caso essa:

|A/BC|00|01|11|10|
|-|-|-|-|-|
|**0**| | | | |
|**1**| |X| | |

O próximo caso é de 4x4, depois dele a lógica de expansão se mantém igual

|AB/CD|00|01|11|10|
|-|-|-|-|-|
|**00**||||||
|**01**||||||
|**11**||||||
|**10**||||||

Para o local das variáveis, se nota que o B passou de lado, a lógica disso é simples, as linhas podem ter somente 1 variável a menos que as colunas, caso o número de variáveis aumentar para ímpar, a nova variável é acrescentada ao lado que representa as colunas (em caso de estarem juntas na célula, ela está à direita da barra), e quando o valor aumentar 1 variável e virar par, a primeira variável à direita passa a ser a última da esquerda. Exemplo

|(2x4): A/BC| &rarr; |(4x4): AB/CD |
|-|-|-|

como podemos analisar, a variável D foi acrescentada no final da região das colunas (direita da barra) e a variável B passou para última posição da região das linhas (esquerda da barra)

## Formação de grupos

Para formar grupos com Karnaugh você deve identificar um conjunto de linhas, colunas ou grupos quadrados, seus tamanhos permitidos são feitos com valores de 2<sup>X</sup>, como por exemplo 1 elemento (2<sup>0</sup>), 2 elementos (2<sup>1</sup>), 4 elementos (2<sup>2</sup>), 8 elementos (2<sup>3</sup>) e etc.
|1111|
|:-:|    

|1|
|:-:|
|**1**|
|**1**|
|**1**|

|1|1|
|-|-|
|**1**|**1**|

Nos exemplos acima ambos são grupos de quatro elementos.<br>

<br> Dentro dos grupos só podem conter 1 ou X. No caso do X ele pode ser 1 ou 0, você só deve considerar como 1 caso ele auxilie na formação de um grupo maior, exemplo:

|1|1|
|-|-|
|**1**|**X**|

Nesse caso o X auxiliaria em transformar os dois grupos de dois elementos cada em apenas um grupo com quatro elementos, reduzindo o número de portas do circuito final

Para transformar os grupos em equação você deve considerar as regras, como podemos analisar, os grupos seguem um padrão de 2<sup>X</sup>. Exemplo:

|Saída 1|||||
|-|-|-|-|-|
|AB|00|01|11|10|
| |1|1|1|1|

|Saída 1|||||
|-|-|-|-|-|
|AB|00|01|11|10|
| |1|1|1|1|

|Saída 1|||||
|-|-|-|-|-|
|AB|00|01|11|10|
| |1|1|1|1|

|Saída A`|||||
|-|-|-|-|-|
|AB|00|01|11|10|
| |1|1|0|0|

|Saída B`|||||
|-|-|-|-|-|
|AB|00|01|11|10|
| |1|0|0|1|

|Saída AB|||||
|-|-|-|-|-|
|AB|00|01|11|10|
| |0|0|1|0|

caso sobre 1 variável, você pode reaproveitar outro grupo para criar um grupo maior

|Saída A` + B|||||
|-|-|-|-|-|
|AB|00|01|11|10|
| |1|1|1|0|

Nesse caso são dois grupos menores que aproveitam a mesma casa para formar grupos maiores

Como podemos ver, só foi analisado as casas onde a saída era 1 e agrupamos se guiando pela organização superior. É notório também que a cada vez que reduzimos o tamanho do grupo, a equação se expande
