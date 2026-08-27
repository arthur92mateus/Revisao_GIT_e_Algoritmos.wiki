# O que ´e um vetor?

# A)Explique o funcionamento de um vetor e como ele é tratado no C.

RESPOSTA:Um vetor é uma estrutura que armazena vários valores do mesmo tipo em uma única variável. No C, os elementos são armazenados em posições consecutivas da memória e o índice começa em 0.

Exemplo: int numeros[5] = {10, 20, 30, 40, 50};
No C, o tamanho do vetor deve ser definido na declaração (ou obtido por outras formas apropriadas), e não é possível acessar uma posição fora dos seus limites com segurança.


# B)Explique o que uma string e como ela é tratada em C.

RESPOSTA: Uma string em C é uma sequência de caracteres armazenada em um vetor de char e finalizada pelo caractere \0, que indica o fim do texto.

Exemplo: char nome[] = "Arthur"; Na memória, a string é armazenada como: A r t h u r \0



