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


