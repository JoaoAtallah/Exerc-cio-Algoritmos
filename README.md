# Exerc-cio-Algoritmos
The algorithm registers up to 5 students, storing names and three grades in vectors. It calculates the average using a function, displays a table with grades, average, and status (passed or failed), and identifies the student with the highest average in the class.

#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

// Função para calcular média
float calcularMedia(float n1, float n2, float n3) {
    return (n1 + n2 + n3) / 3;
}

int main() {
    const int MAX = 5;

    string nomes[MAX];
    float n1[MAX], n2[MAX], n3[MAX], media[MAX];

    int qtd;

    cout << "Quantos alunos deseja cadastrar (max 5)? ";
    cin >> qtd;

    if (qtd > MAX) qtd = MAX;

    // Entrada de dados
    for (int i = 0; i < qtd; i++) {
        cout << "\nDigite o nome do aluno " << i + 1 << ": ";
        cin >> nomes[i];

        cout << "Digite as 3 notas de " << nomes[i] << ": ";
        cin >> n1[i] >> n2[i] >> n3[i];

        media[i] = calcularMedia(n1[i], n2[i], n3[i]);
    }

    // Encontrar maior média
    int maior = 0;
    for (int i = 1; i < qtd; i++) {
        if (media[i] > media[maior]) {
            maior = i;
        }
    }

    // Exibição da tabela
    cout << "\n----------------------------------------\n";
    cout << left << setw(10) << "ALUNO"
         << setw(5) << "N1"
         << setw(5) << "N2"
         << setw(5) << "N3"
         << setw(8) << "MEDIA"
         << "SITUACAO\n";

    for (int i = 0; i < qtd; i++) {
        cout << left << setw(10) << nomes[i]
             << setw(5) << n1[i]
             << setw(5) << n2[i]
             << setw(5) << n3[i]
             << setw(8) << fixed << setprecision(1) << media[i];

        // Condicional
        if (media[i] >= 7) {
            cout << "Aprovado\n";
        } else {
            cout << "Reprovado\n";
        }
    }

    cout << "----------------------------------------\n";

    // Resultado final
    cout << "\nAluno com maior média: " << nomes[maior]
         << " (" << fixed << setprecision(1) << media[maior] << ")\n";

    return 0;
}
