A heurística de melhoramento implementada tem a sua etapa de refinamento baseada na varredura da vizinhança de uma solução inicial encontrada. Essa etapa é descrita pelo algoritmo *Busca Local*.

**Procedure Busca Local**<br/>
**Entradas:** s, f(s)

  1. Gerar V = { s' &isin; N(s) };  // Gerando vizinhança de s
  2. while ( V &ne; &empty; )
    3. Selecione s' &isin; V;
    4. if ( f(s') > f(s) )
      5. s &larr; s';
    6. Fim if
  7. Fim while 
  8. Retorne s;

**Fim Procedure**

Para a exploração da vizinhança de uma dada solução **s**, é aplicado o movimento de troca de dois de seus itens. Assim, a estrutura utilizada para calcular a vizinhança da solução **s** permuta cada item desta solução com os demais itens, conforme algoritmo apresentado em [D. G. Coelho](http://www.files.scire.net.br/atrio/cefet-mg-ppgmmc_upl/THESIS/110/dayannegouveiacoelho.pdf). Como exemplo, se a solução é s = (5  1  3  2  4), então  s' = (2  1  3  5  4) é um vizinho de **s**, obtido pela troca dos itens 5 e 2.  O algortimo **Melhoramento** descreve a heurística de melhoramento implementada.

Na linha (2) do algoritmo **Melhoramento**, a lista *L* de retângulos é ordenada em conformidade com uma função g( &middot; ) adotada, a qual atribui a cada *r<sub>i</sub> &isin; L* um valor de eficiência dado por
**g(r<sub>i</sub>) = (l<sub>i</sub> \* w<sub>i</sub>) / v<sub>i</sub>**

Assim, após atribuir uma nota a cada elemento de *L*, esses elementos são ordenados, de acordo com a nota
gerada pela função g( &middot; ), de forma decrescente.

**Procedure Melhoramento**<br/>
**Entrada:** Lista de retângulos (L), Área retangular (R)
  1. f &larr; 0;
  2. Ordene o conjunto *L* de retângulos de acordo com g( &middot; );
  3. *(s', f')* &larr; *First-Fit(L, R)*;
  4. s &larr; *Busca Local(s', f')*;
  5. Retorne f( s );

**Fim Procedure**

