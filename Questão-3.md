# Qual a saída do seguinte código?

#include <stdio.h>

int main() {
int a = 5; 
int b = 11; 
float c;

scanf("%d %d", &a, &b);

if(a > b || !(a > 0)) {
c = (float)(b / a);
} else {
c = (float)(a / b);
}
printf("%.2f\n", c); return 0;

# RESOLUÇÃO:
0.00

Isso considerando os valores iniciais a = 5 e b = 11.