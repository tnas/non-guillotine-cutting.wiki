Foi implementada a metaheurística GRASP (*Greedy Randomized Adaptive Search Procedure*) para a solução do problema proposto. No procedimento GRASP, a cada iteração, a construção de uma solução é dada elemento a elemento e, em seguida, realizada uma busca local na vizinhança da solução construída, retornando um ótimo local daquela vizinhança. O GRASP, após todas as iterações realizadas (*GRASPmax*), retorna a melhor solução encontrada. O algoritmo *GRASP* apresenta o procedimento GRASP implementado.

**Procedure GRASP**<br/>
**Entrada:** g( &middot; ), GRASPmax)
  1. f* &larr; 0;
  2. s* &larr; &empty;;
  3. Ordene o conjunto *L* de itens candidatos de acordo com g( &middot; );
  4. For { Iter &larr; 1, GRASPmax }
    5. s' = *Construção (R, L, k)*;
    6. s = *Busca Local(s', f(s'))*;
    7. If { f(s) > f* }
      8. s* &larr; s;
      9. f* &larr; f(s);
    10. Fim If
  11. Fim For
  12. Retorne *(s*, f*)*;

**Fim Procedure**

O parâmetro *GRASPmax* que constrola o laço da linha (4) do algoritmo *GRASP* foi estaticamente definido no código do programa. 

Para a fase  de construção GRASP - linha (4.i) - foi usado o algoritmo *Contrução*. O parâmetro *k* que determina o tamanho do conjunto $LCR$ da linha (3) foi definido explicitamente no programa.

**Procedure Construção**<br/>
**Entradas:** R, L, k
  1. *Solução* &larr; &empty;;
  2. *LRC* = conjunto dos *k* melhores retângulos de *L*;
  3. While { *LRC* &ne; &empty; }
    4. *L* &larr; *L - LRC*;
    5. Selecione, aleatoriamente, um retângulo *r<sub>i</sub> &isin; LRC*;
    6. If { *r<sub>i</sub>* cabe em alguma subárea *R' &sub; R* }
      7. Aloque *r<sub>i</sub>* na menor *R'* que o comporte;
      8. *Solução* &larr; *Solução &cup; { r<sub>i</sub> }*;
      9. If { *L &ne; &empty;* }
        10. *LRC &larr; LRC &cup; { melhor retângulo r<sub>j</sub> &isin; L }*;
      11. Fim If
    12. Fim If
    13. *LRC &larr; LRC - { r<sub>i</sub> }*;
  14. Fim While 
  15. Retorne *Solução*;

**Fim Procedure**