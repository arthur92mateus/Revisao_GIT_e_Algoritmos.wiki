# Sobre a seguinte estrutura:
typedef struct Aluno {
 char nome[100];
 int faltas;
 float nota;
 }aluno_t;
Crie um programa em C que carregue dinamicamente (via malloc) um novo aluno, carregue os dados dele e
exiba em um printf.
Apresente também se ele foi ou não aprovado.

# resposta:

#include <stdio.h>
#include <stdlib.h>

typedef struct Aluno {
    char nome[100];
    int faltas;
    float nota;
} aluno_t;

int main() {
    aluno_t *aluno;

    aluno = (aluno_t *)malloc(sizeof(aluno_t));

    if (aluno == NULL) {
        printf("Erro ao alocar memoria.\n");
        return 1;
    }

    printf("Digite o nome do aluno: ");
    scanf(" %[^\n]", aluno->nome);

    printf("Digite o numero de faltas: ");
    scanf("%d", &aluno->faltas);

    printf("Digite a nota: ");
    scanf("%f", &aluno->nota);

    printf("\n--- Dados do Aluno ---\n");
    printf("Nome: %s\n", aluno->nome);
    printf("Faltas: %d\n", aluno->faltas);
    printf("Nota: %.2f\n", aluno->nota);

    if (aluno->nota >= 7 && aluno->faltas <= 25) {
        printf("Aprovado!\n");
    } else {
        printf("Reprovado!\n");
    }

    free(aluno);

    return 0;
}

malloc() cria espaço na memória para um aluno.
scanf() carrega nome, faltas e nota.
printf() exibe os dados.
O if verifica se a nota é ≥ 7 e se as faltas são ≤ 25.
free() libera a memória no final.
