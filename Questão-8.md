# Acerca de alocação dinâmica de memória

# a) Qual o comportamento da funcão free?
resposta:
A função free() libera a memória que foi alocada dinamicamente, permitindo que ela seja reutilizada pelo sistema.

# b) Após chamar free, o ponteiro pode ser utilizado?
v
Não. Após free(), o ponteiro passa a apontar para uma área de memória que já foi liberada. Utilizá-lo pode causar comportamento indefinido. É recomendado atribuir NULL ao ponteiro depois de liberar a memória.

# c) O que causa vazamentos de memória?
resposta:
Ocorrem quando uma memória é alocada dinamicamente e não é liberada com free(), fazendo com que ela permaneça ocupada desnecessariamente.

# d) O que a instrução malloc retorna quando não consegue realizar a alocação?
resposta:
A função malloc() retorna NULL quando não consegue alocar a quantidade de memória solicitada.

# e) Explique a instrução calloc.
resposta:
calloc() aloca memória para vários elementos e inicializa todos os bytes da memória com zero.

# f) Qual a diferença entre as instruções malloc e calloc?
resposta:
malloc() aloca uma quantidade de memória, mas não inicializa seu conteúdo. Já calloc() aloca memória para vários elementos e inicializa a memória com zero.