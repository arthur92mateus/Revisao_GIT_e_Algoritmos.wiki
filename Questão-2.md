# Crie um programa em C que receba os dados de um estudante e
# avalie se este estudante ´e aprovado se ele obtiver nota m´ınima de 7
# e frequˆencia m´ınima de 75%.
Adicione toda a l´ogica em um ´unico if.

# resposta:

#include <stdio.h>

int main() {
    float nota, frequencia;

    printf("Digite a nota: ");
    scanf("%f", &nota);

    printf("Digite a frequencia (%%): ");
    scanf("%f", &frequencia);

    if (nota >= 7 && frequencia >= 75) {
        printf("Aprovado!\n");
    } else {
        printf("Reprovado!\n");
    }

    return 0;
}
