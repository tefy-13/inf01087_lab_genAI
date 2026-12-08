# Relatório – Laboratório de IA Generativa

## Parte 0 – Preparação do relatório

Este relatório tem como objetivo documentar as atividades realizadas ao longo do laboratório de Inteligência Artificial Generativa.

 nome da ferramenta utilizada: Gemini
- data de uso: 08/12/2026
- versão gratuita ou paga: Gratuita
- O link para sua conversa. Para isso, use a ferramenta de compartilhar do seu assistente: 
https://share.gemini.google/zbQ8Uypn0yAY

- 
- Comente em seu relatório: como as respostas diferem? na primera vez quando pedi para gemini explicar que são Redes Neurais ele me
  explico do jeito geral, Depois cuando especifiquei e coloque mais informações Gemini melhoro um poquito. Para obter melhores
   resultados tenho que seguir adicionando informações.

  
- O relatório deve conter:
- prompt utilizado: Escreva um programa que leia do teclado três números inteiros e informe qual deles
é o maior. Utilize apenas três variáveis e construa as condições com operadores
relacionais e lógicos; não é necessário o uso de vetores.
Caso os três valores lidos sejam iguais, o programa deve informar essa situação em vez de apontar
um maior. Caso apenas dois deles sejam os maiores e iguais entre si, o programa deve informar que
há empate no maior valor.

- código gerado:#include <stdio.stdio.h> // Apenas <stdio.h> no seu código real

#include <stdio.h>

int main() {
    int a, b, c;

    printf("Digite o primeiro numero inteiro: ");
    scanf("%d", &a);

    printf("Digite o segundo numero inteiro: ");
    scanf("%d", &b);

    printf("Digite o terceiro numero inteiro: ");
    scanf("%d", &c);

    // Caso 1: Todos os três números são iguais
    if (a == b && b == c) {
        printf("Os tres valores lidos sao iguais: %d\n", a);
    }
    // Caso 2: Um único número é estritamente maior que os outros dois
    else if (a > b && a > c) {
        printf("O maior numero e: %d\n", a);
    }
    else if (b > a && b > c) {
        printf("O maior numero e: %d\n", b);
    }
    else if (c > a && c > b) {
        printf("O maior numero e: %d\n", c);
    }
    // Caso 3: Empate no maior valor (dois são maiores e iguais entre si)
    else if (a == b && a > c) {
        printf("Ha empate no maior valor entre o primeiro e o segundo: %d\n", a);
    }
    else if (a == c && a > b) {
        printf("Ha empate no maior valor entre o primeiro e o terceiro: %d\n", a);
    }
    else if (b == c && b > a) {
        printf("Ha empate no maior valor entre o segundo e o terceiro: %d\n", b);
    }

    return 0;
}
  
- explicação do código (você mesmo deve explicar): Gemini geró um programa em C que não e muito elaborado e como tenho conhecimento
  que ja fiz, consigo entender.
  
- análise crítica da solução produzida (e.g. simples demais, lógica complexa, construções avançadas, etc).
Modifique o prompt anterior para tornar a resposta mais útil:
PRONT MODIFICADO: ahora vas a hacerlo en Python,como si fueras experto em programación,
 con comentários;
- exemplos de entrada e saída;
- tratamento de erros;
- Possíveis vulnerabilidades de segurança.

- (1) como as respostas diferem? Gemini consiguió  fazer o código as duas vezes,só que no caso do segundo código fiz mais extenso
  e com muita mais informação e dificultou o entendimento de todo o código. Só quem tiver conhecimento em Python possa entender o código.

  (2) O assistente de IA foi fiel ao seu comando? ele sempre coloca coisas demais.

  (3) Você compreendeu a solução proposta pela IA? na primera vez comprendi, a segunda vez já não.

  (4) Como você verificou se os programas estavam corretos e adequados? o primeiro ja tinha resposta no lab de programação,
  no segundo não verifiquei a resposta se estava certa.


  

