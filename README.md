#include <iostream>
#include <cstring>

using namespace std;

// Функція редагування речення: видаляє символи, що зустрічаються підряд більше одного разу
// Використовуються вказівники при зверненні до рядків
void removeConsecutiveDuplicates(const char *src, char *dst)
{
    int len = static_cast<int>(strlen(src)); // стандартна функція визначення довжини рядка
    if (len == 0)
    {
        *dst = '\0';
        return;
    }

    const char *pRead = src; // вказівник для читання вихідного рядка
    char *pWrite = dst;      // вказівник для запису відредагованого рядка

    // Записуємо перший символ рядка
    *pWrite = *pRead;
    pWrite++;
    pRead++;

    // Проходимо по решті символів до кінця рядка ('\0')
    while (*pRead != '\0')
    {
        // Якщо поточний символ не збігається з попереднім записаним символом
        if (*pRead != *(pWrite - 1))
        {
            *pWrite = *pRead; // копіюємо символ
            pWrite++;         // зміщуємо вказівник запису
        }
        pRead++; // переходимо до наступного символу
    }

    *pWrite = '\0'; // завершуємо сформований C-рядок нуль-термінатором
}

int main()
{
    const int MAX_LEN = 256; // максимум 255 символів + символ кінця рядка '\0'
    char text[MAX_LEN];
    char edited[MAX_LEN];

    cout << "=== Practical Work 11 (Variant 17) ===" << endl;
    cout << "Enter a sentence (max 255 chars, ends with '.'):" << endl;

    // Зчитуємо рядок із пробілами до 255 символів
    cin.getline(text, MAX_LEN);

    // Викликаємо функцію обробки рядка через вказівники
    removeConsecutiveDuplicates(text, edited);

    cout << "Edited sentence:" << endl;
    cout << edited << endl;

    return 0;
}
