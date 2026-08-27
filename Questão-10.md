# Sobre a seguinte estrutura:
Uma lista encadeada é uma estrutura de dados em que cada nó contém dois componentes.
• Os dados
• O endereço do próximo nó
A raiz (aluno root) contém o endereço do primeiro item da lista, a partir dai, cada elemento vai ter o endereço
do próximo elemento, o ´ultimo aponta para NULL.
Cada novo elemento inserido passa a ser o último elemento e seu endereço fica armazenado no antigo ´ultimo
elemento da lista.

# resposta:
#include <stdio.h>
#include <stdlib.h>

typedef struct Aluno {
    char nome[100];
    int faltas;
    float nota;
    struct Aluno *prox;
} aluno_t;

aluno_t *aluno_root = NULL;

int main() {
    aluno_t *novo, *atual;
    int opcao;

    do {
        novo = (aluno_t *)malloc(sizeof(aluno_t));

        if (novo == NULL) {
            printf("Erro ao alocar memoria.\n");
            return 1;
        }

        printf("Digite o nome do aluno: ");
        scanf(" %[^\n]", novo->nome);

        printf("Digite o numero de faltas: ");
        scanf("%d", &novo->faltas);

        printf("Digite a nota: ");
        scanf("%f", &novo->nota);

        novo->prox = NULL;

        if (aluno_root == NULL) {
            aluno_root = novo;
        } else {
            atual = aluno_root;

            while (atual->prox != NULL) {
                atual = atual->prox;
            }

            atual->prox = novo;
        }

        printf("Deseja cadastrar outro aluno? (1-Sim / 0-Nao): ");
        scanf("%d", &opcao);

    } while (opcao == 1);

    printf("\n--- ALUNOS ---\n");

    atual = aluno_root;

    while (atual != NULL) {
        printf("\nNome: %s\n", atual->nome);
        printf("Faltas: %d\n", atual->faltas);
        printf("Nota: %.2f\n", atual->nota);

        if (atual->nota >= 7 && atual->faltas <= 25) {
            printf("Aprovado!\n");
        } else {
            printf("Reprovado!\n");
        }

        atual = atual->prox;
    }

    atual = aluno_root;

    while (atual != NULL) {
        novo = atual->prox;
        free(atual);
        atual = novo;
    }

    return 0;
}

malloc() cria cada novo aluno na memória.
prox guarda o endereço do próximo aluno.
aluno_root aponta para o primeiro aluno da lista.
O while percorre a lista e exibe os dados.
free() libera a memória no final.
O aluno é aprovado se tiver nota ≥ 7 e até 25 faltas.
