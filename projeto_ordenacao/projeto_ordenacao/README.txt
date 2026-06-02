=========================================
  COMPARATIVO DE ALGORITMOS DE ORDENACAO
=========================================

Como compilar e executar:
--------------------------
1. Abra o terminal na pasta raiz do projeto (onde esta o README)

2. Compile:
   javac -d out src/ordenacao/Main.java

3. Execute (estando na raiz do projeto, para achar a pasta dados/):
   java -cp out ordenacao.Main

4. O resultado aparece no console E um arquivo "resultados.csv" e gerado
   na pasta raiz do projeto.

Estrutura de pastas:
---------------------
projeto_ordenacao/
  src/
    ordenacao/
      Main.java       <- codigo fonte com todos os algoritmos
  dados/
    array_5.txt       <- arrays de teste fornecidos pelo professor
    array_100.txt
    array_1000.txt
    array_10000.txt
    array_50000.txt
    array_100000.txt
    array_500000.txt
  resultados/         <- coloque aqui o CSV gerado
  README.txt

Algoritmos implementados:
--------------------------
  1. Insertion Sort
  2. Bubble Sort
  3. Selection Sort
  4. Comb Sort
  5. Shell Sort
  6. Gnome Sort
  7. Cocktail Sort
  8. Quick Sort
  9. Merge Sort
 10. Radix Sort
 11. Radix Sort LSD
 12. Radix Sort MSD
 13. Bucket Sort
 14. Tim Sort

Observacao:
-----------
Algoritmos O(n^2) (Bubble, Selection, Insertion, Gnome, Cocktail)
sao pulados para tamanhos > 10.000 pois levariam varios minutos.
