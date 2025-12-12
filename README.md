# #include <stdio.h>

int main() {
    int N, M;
    
    // Ввод достоинства и масти карты
    printf("Введите достоинство карты (6-14):\n");
    printf("6-10: соответствующие числа\n");
    printf("11 - валет, 12 - дама, 13 - король, 14 - туз\n");
    printf("Достоинство: ");
    scanf("%d", &N);
    
    printf("\nВведите масть карты (1-4):\n");
    printf("1 - пики, 2 - трефы, 3 - бубны, 4 - червы\n");
    printf("Масть: ");
    scanf("%d", &M);
    
    // Проверка корректности ввода
    if (N < 6 || N > 14) {
        printf("Ошибка! Достоинство должно быть от 6 до 14.\n");
        return 1;
    }
    
    if (M < 1 || M > 4) {
        printf("Ошибка! Масть должна быть от 1 до 4.\n");
        return 1;
    }
    
    // Вывод названия карты
    printf("\nВаша карта: ");
    
    // Вывод достоинства
    switch (N) {
        case 6: printf("шестерка"); break;
        case 7: printf("семерка"); break;
        case 8: printf("восьмерка"); break;
        case 9: printf("девятка"); break;
        case 10: printf("десятка"); break;
        case 11: printf("валет"); break;
        case 12: printf("дама"); break;
        case 13: printf("король"); break;
        case 14: printf("туз"); break;
    }
    
    printf(" ");
    
    // Вывод масти
    switch (M) {
        case 1: printf("пик"); break;      // пики
        case 2: printf("треф"); break;     // трефы
        case 3: printf("бубен"); break;    // бубны
        case 4: printf("червей"); break;   // червы
    }
    
    printf("\n");
    
    return 0;
}
