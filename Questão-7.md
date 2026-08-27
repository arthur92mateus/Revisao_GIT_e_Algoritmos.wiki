# Acerca de Manipulação de Arquivos.

# a) Explique os diferentes modos de abertura de arquivos.

resposta:
Os principais modos usados com fopen() são:

"r" — abre o arquivo para leitura. O arquivo precisa existir.
"w" — abre para escrita. Se o arquivo existir, seu conteúdo é apagado.
"a" — abre para adicionar conteúdo ao final do arquivo. Se não existir, cria um novo.
"r+" — permite leitura e escrita, sem apagar o conteúdo.
"w+" — permite leitura e escrita, mas apaga o conteúdo existente.
"a+" — permite leitura e escrita, adicionando novos dados ao final.


# b) Explique o funcionamento das funções fgets, fprintf, fread, fwrite .

resposta:
fgets(): lê uma linha ou uma sequência de caracteres de um arquivo e armazena em uma string.
fprintf(): escreve dados formatados em um arquivo, de forma semelhante ao printf().
fread(): lê uma quantidade de dados de um arquivo, geralmente utilizada para arquivos binários.
fwrite(): grava uma quantidade de dados em um arquivo, também muito utilizada com arquivos binários.