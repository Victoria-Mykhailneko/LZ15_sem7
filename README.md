#Лабораторна робота №15: Реалізація черги

**Виконав:** студенка групи 4 СОМ Вікторія Михайленко (Варіант № 9)

**Мета:** ознайомитись з поняттям черга, навчитись створювати програми
реалізації черги

##  Завдання.
**Завдання:** <img width="367" height="15" alt="image" src="https://github.com/user-attachments/assets/c7916b51-d0e8-4941-8654-05c6ab6344a6" />

### 💻 Код програми:
```cpp
#include <iostream>
#include <queue>

using namespace std;

int main() {
    queue<int> q;
    int n, x, sum = 0;

    cout << "Введіть розмір черги: ";
    cin >> n;

    cout << "Введіть " << n << " цілих чисел:\n";
    for (int i = 0; i < n; i++) {
        cin >> x;
        q.push(x);
    }

    while (!q.empty()) {
        if (q.front() > 5) {
            sum += q.front();
        }
        q.pop();
    }

    cout << "Сума елементів черги, більших за 5: " << sum << endl;

    return 0;
}
```

**Результат:** <img width="344" height="184" alt="image" src="https://github.com/user-attachments/assets/28a00612-39aa-4b36-92f1-6c19d6691f1d" />

**Висновок:** У ході виконання лабораторної роботи 15 я створила чергу цілих чисел std::queue<int> із заповненням елементами через push() 
і послідовною обробкою за принципом FIFO (front() та pop()) для обчислення суми значень, більших за 5. 
