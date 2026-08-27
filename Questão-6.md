Sobre estruturas de repetição

# a) Qual a saída do programa acima?

resposta: 
while: 0
while: 1
while: 2
while: 3
while: 4
while: 5
while: 6
while: 7
while: 8
while: 9
do: 10

# b) Qual a diferença entre while e do...while?

resposta:
O while verifica a condição antes de executar o bloco. Já o do...while executa o bloco primeiro e só depois verifica a condição. Por isso, o do...while executa pelo menos uma vez.

# c) Como fica a implementação do bloco?

resposta:while (i < 10) {
    printf("while: %d\n", i);
    i++;
} 
Ou usando do...while:
do {
    printf("do: %d\n", i);
    i++;
} while (i < 10);

# d) Qual a diferença entre while e for? Quando usar um ou outro?

resposta:
O while é mais indicado quando não sabemos exatamente quantas vezes o bloco será repetido, dependendo de uma condição. O for é mais indicado quando sabemos ou controlamos a quantidade de repetições, pois reúne inicialização, condição e incremento em uma única estrutura.