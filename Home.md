## Problema do Corte Bidimensional Não Guilhotinado
Seja uma lista *L* com n retângulos onde cada retângulo *r<sub>i</sub>* tem
dimensão (*l<sub>i</sub>*; *w<sub>i</sub>*) e um valor *v<sub>i</sub>*, e R uma área retangular dada de tamanho *R = (L; W)*. Deve-se tomar um conjunto de retângulos de *L* e arrumar-los dentro da área retangular de forma a maximizar o valor total dos retângulos colocados em *R*.

## Implementação 
O programa implementado dispõe de um arquivo *Makefile* para facilitar a compilação do código
e execução dos testes sobre a instância utilizada. O código pode ser compilado através do comando

<code>
make build
</code>

Cada comando listado a seguir, executa, respectivamente, a Heurística Construtiva *First-Fit*, a Heurística Construtiva *Best-Fit*, a Heurística de Melhoramento e a Meta-heurística GRASP. Todas as execuções fazem uso de uma instância do problema proposto que é disponibilizada juntamente com o código do programa. 

<code>
make run_default_test_ff;
</code><br/>
<code>
make run_default_test_bf;
</code><br/>
<code>
make run_default_test_hm;
</code><br/>
<code>
make run_default_test_mh;
</code><br/>

Para que o programa possa ser testado por meio de outras instâncias do problema, estas devem ser descritas
num arquivo de texto e colocadas no sub-diretório *./in* do diretório onde o programa foi compilado. A estrutura do arquivo de instância é descrita pelo quadro a seguir

|            |     L      |    W       |     n     |
|----------- | ---------- | ---------- |-----------|
|id<sub>1</sub> | l<sub>1</sub> | w<sub>1</sub> | v<sub>1</sub>|
|id<sub>2</sub> | l<sub>2</sub> | w<sub>2</sub> | v<sub>2</sub>|
|&hellip;|&hellip;|&hellip;|&hellip;|
|id<sub>n</sub> | l<sub>n</sub> | w<sub>n</sub> | v<sub>n</sub>|

onde,
* L: comprimento da área retangular R;
* W: largura da área retangular R;
* n: número de peças a serem alocadas na área R;
* id<sub>i</sub>: númeiro inteiro que identifica a peça *i* a ser alocada;
* l<sub>i</sub>: comprimento da peça *i*;
* w<sub>i</sub>: largura da peça *i*;
* v<sub>i</sub>: valor da peça *i*;