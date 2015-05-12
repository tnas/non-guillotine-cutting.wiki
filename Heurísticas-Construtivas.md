A heurística construtiva implementada foi do tipo *First-Fit*. Após a inserção do 
primeiro retângulo *r<sub>i</sub>* da lista *L*, uma nova subárea que comporte o próximo retângulo *r<sub>i+1</sub>* de *L* é pesquisada dentro da área retangular *R*. A procedure *First-Fit* descreve a implementação realizada.

**Procedure First-Fit**<br/>
**Entrada:** Lista de retângulos (L), Área retangular (R)
  1. f &larr; 0;
  2. s &larr; &empty;;
  3. for i = 1 até quantidade de itens de L
    4. if (r<sub>i</sub> = (l<sub>i</sub>, w<sub>i</sub>) cabe em alguma subárea R' &sup; R)
      5. Aloque r<sub>i</sub> na primeira R' encontrada que o comporte;
      6. f &larr; f + f(r<sub>i</sub>);
      7. s &larr; s &cup; {r<sub>i</sub>};
  8. Retorne (s, f);

**Fim Procedure**

Uma segunda heurística construtiva foi implementada baseada nos fundamentos da heurística *Best-Fit*.
Após a inserção do primeiro retângulo *r<sub>i</sub>*, o algoritmo construído efetua a busca da menor subárea
disponível interna ao retângulo *R* a fim de alocar o próximo item *r<sub>i+i</sub>*, conforme apresentado em [L. F. N. S. Ferraz](http://www.feg.unesp.br/~elfsenne/alunos/2009-ferraz.pdf). O algoritmo *Best-Fit* apresenta o funcionamento da heurística construída.

**Procedure Best-Fit**<br/>
**Entrada:** Lista de retângulos (L), Área retangular (R)

  1. f &larr; 0;
  2. s &larr; &empty;;
  3. Aloque *r<sub>1</sub> &isin;* L na área retangular *R*;
  4. For { *i &larr; 2, quantidade de itens de L* }
    5. *SL &larr;* lista de subáreas disponíveis de *L*;
    6. If { *r<sub>i</sub>* cabe em alguma subárea *SL<sub>j</sub> &isin; SL* }
      7. Aloque *r<sub>i</sub>* na menor *SL<sub>j</sub>* que o comporte;
      8. f &larr; f + f(*r<sub>i</sub>*);
      9. s &larr; s &cup; {*r<sub>i</sub>*};
    10. Fim If
  11. Fim For
  12. Retorne *(s, f)*;

**Fim Procedure**