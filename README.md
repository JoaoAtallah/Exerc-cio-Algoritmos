# Exerc-cio-Algoritmos
The algorithm registers up to 5 students, storing names and three grades in vectors. It calculates the average using a function, displays a table with grades, average, and status (passed or failed), and identifies the student with the highest average in the class.

#include <iostream>
#include <string>
using namespace std;

// Função para calcular a média
float calcularMedia(float n1, float n2, float n3) {
    return (n1 + n2 + n3) / 3;
}

int main() {
    const int MAX = 5;

    string nomes[MAX];
    float notas1[MAX], notas2[MAX], notas3[MAX], medias[MAX];

    int quantidade;

    cout << "Quantos alunos deseja cadastrar (max 5)? ";
    cin >> quantidade;

    if (quantidade > MAX) {
        quantidade = MAX;
    }

    // Entrada de dados
    for (int i = 0; i < quantidade; i++) {
        cout << "\nAluno " << i + 1 << endl;

        cout << "Nome: ";
        cin >> nomes[i];

        cout << "Nota 1: ";
        cin >> notas1[i];

        cout << "Nota 2: ";
        cin >> notas2[i];

        cout << "Nota 3: ";
        cin >> notas3[i];

        medias[i] = calcularMedia(notas1[i], notas2[i], notas3[i]);
    }

    // Encontrar maior média
    int indiceMaior = 0;
    for (int i = 1; i < quantidade; i++) {
        if (medias[i] > medias[indiceMaior]) {
            indiceMaior = i;
        }
    }

    // Exibição da tabela
    cout << "\n--- TABELA DE RESULTADOS ---\n";
    cout << "Nome\tN1\tN2\tN3\tMedia\tSituacao\n";

    for (int i = 0; i < quantidade; i++) {
        cout << nomes[i] << "\t"
             << notas1[i] << "\t"
             << notas2[i] << "\t"
             << notas3[i] << "\t"
             << medias[i] << "\t";

        if (medias[i] >= 7)
            cout << "Aprovado\n";
        else
            cout << "Reprovado\n";
    }

    // Aluno com maior média
    cout << "\nAluno com maior media: " << nomes[indiceMaior]
         << " (" << medias[indiceMaior] << ")\n";

    return 0;
}
