# Day 15 Classroom Assignment
*Name*: Prachi
*Roll No*: 25EARAD112
*Branch*:- AIDS 
*Section*:- B 
*College*: Arya College Of Engineering & IT

Program 1: Hello World

#include <iostream>
using namespace std;

int main()
{
    cout << "Hello, World!";
    return 0;
}


---

Program 2: Input/Output Using cin and cout

#include <iostream>
using namespace std;

int main()
{
    int num;
    cout << "Enter a number: ";
    cin >> num;

    cout << "You entered: " << num;

    return 0;
}


---

Program 3: Swap Two Numbers Using Temporary Variable

#include <iostream>
using namespace std;

int main()
{
    int a, b, temp;

    cout << "Enter two numbers: ";
    cin >> a >> b;

    temp = a;
    a = b;
    b = temp;

    cout << "After swapping:\n";
    cout << "a = " << a << endl;
    cout << "b = " << b;

    return 0;
}


---

Program 4: Swap Two Numbers Without Temporary Variable

#include <iostream>
using namespace std;

int main()
{
    int a, b;

    cout << "Enter two numbers: ";
    cin >> a >> b;

    a = a + b;
    b = a - b;
    a = a - b;

    cout << "After swapping:\n";
    cout << "a = " << a << endl;
    cout << "b = " << b;

    return 0;
}


---

Program 5: Prime Number Check

#include <iostream>
using namespace std;

int main()
{
    int n, i;
    bool prime = true;

    cout << "Enter a number: ";
    cin >> n;

    if (n <= 1)
        prime = false;

    for (i = 2; i <= n / 2; i++)
    {
        if (n % i == 0)
        {
            prime = false;
            break;
        }
    }

    if (prime)
        cout << "Prime Number";
    else
        cout << "Not a Prime Number";

    return 0;
}


---

Program 6: Factorial Using Loop

#include <iostream>
using namespace std;

int main()
{
    int n;
    long long fact = 1;

    cout << "Enter a number: ";
    cin >> n;

    for (int i = 1; i <= n; i++)
        fact *= i;

    cout << "Factorial = " << fact;

    return 0;
}


---

Program 7: Even or Odd

#include <iostream>
using namespace std;

int main()
{
    int n;

    cout << "Enter a number: ";
    cin >> n;

    if (n % 2 == 0)
        cout << "Even Number";
    else
        cout << "Odd Number";

    return 0;
}


---

Program 8: Leap Year Checker

#include <iostream>
using namespace std;

int main()
{
    int year;

    cout << "Enter year: ";
    cin >> year;

    if ((year % 400 == 0) || (year % 4 == 0 && year % 100 != 0))
        cout << "Leap Year";
    else
        cout << "Not a Leap Year";

    return 0;
}


---

Program 9: Simple Calculator

#include <iostream>
using namespace std;

int main()
{
    float a, b;
    char op;

    cout << "Enter expression (e.g. 5 + 2): ";
    cin >> a >> op >> b;

    switch (op)
    {
    case '+':
        cout << "Result = " << a + b;
        break;
    case '-':
        cout << "Result = " << a - b;
        break;
    case '*':
        cout << "Result = " << a * b;
        break;
    case '/':
        if (b != 0)
            cout << "Result = " << a / b;
        else
            cout << "Division by zero is not allowed.";
        break;
    default:
        cout << "Invalid Operator";
    }

    return 0;
}


---

Program 10: Reverse a Number

#include <iostream>
using namespace std;

int main()
{
    int n, reverse = 0, rem;

    cout << "Enter a number: ";
    cin >> n;

    while (n != 0)
    {
        rem = n % 10;
        reverse = reverse * 10 + rem;
        n /= 10;
    }

    cout << "Reversed Number = " << reverse;

    return 0;
}

---

Program 11: Palindrome Number

#include <iostream>
using namespace std;

int main()
{
    int num, temp, rem, rev = 0;

    cout << "Enter a number: ";
    cin >> num;

    temp = num;

    while (num != 0)
    {
        rem = num % 10;
        rev = rev * 10 + rem;
        num /= 10;
    }

    if (temp == rev)
        cout << "Palindrome Number";
    else
        cout << "Not a Palindrome Number";

    return 0;
}


---

Program 12: Leap Year Checker

#include <iostream>
using namespace std;

int main()
{
    int year;

    cout << "Enter year: ";
    cin >> year;

    if ((year % 400 == 0) || (year % 4 == 0 && year % 100 != 0))
        cout << "Leap Year";
    else
        cout << "Not a Leap Year";

    return 0;
}


---

Program 13: Calculator

#include <iostream>
using namespace std;

int main()
{
    float a, b;
    char op;

    cout << "Enter expression (e.g. 5 + 2): ";
    cin >> a >> op >> b;

    switch(op)
    {
        case '+': cout << a + b; break;
        case '-': cout << a - b; break;
        case '*': cout << a * b; break;
        case '/':
            if(b != 0)
                cout << a / b;
            else
                cout << "Division by zero not allowed";
            break;
        default:
            cout << "Invalid operator";
    }

    return 0;
}


---

Program 14: Reverse a Number

#include <iostream>
using namespace std;

int main()
{
    int n, rev = 0, rem;

    cout << "Enter a number: ";
    cin >> n;

    while(n != 0)
    {
        rem = n % 10;
        rev = rev * 10 + rem;
        n /= 10;
    }

    cout << "Reverse = " << rev;

    return 0;
}


---

Program 15: String Palindrome

#include <iostream>
#include <string>
using namespace std;

int main()
{
    string str, rev = "";

    cout << "Enter a string: ";
    cin >> str;

    for(int i = str.length() - 1; i >= 0; i--)
        rev += str[i];

    if(str == rev)
        cout << "Palindrome";
    else
        cout << "Not Palindrome";

    return 0;
}


---

Program 16: Factorial Using Recursion

#include <iostream>
using namespace std;

int factorial(int n)
{
    if(n == 0 || n == 1)
        return 1;
    return n * factorial(n - 1);
}

int main()
{
    int n;

    cout << "Enter a number: ";
    cin >> n;

    cout << "Factorial = " << factorial(n);

    return 0;
}


---

Program 17: Fibonacci Series

#include <iostream>
using namespace std;

int main()
{
    int n, a = 0, b = 1, c;

    cout << "Enter number of terms: ";
    cin >> n;

    cout << "Fibonacci Series: ";

    for(int i = 1; i <= n; i++)
    {
        cout << a << " ";
        c = a + b;
        a = b;
        b = c;
    }

    return 0;
}


---

Program 18: GCD and LCM

#include <iostream>
using namespace std;

int main()
{
    int a, b, gcd, lcm;

    cout << "Enter two numbers: ";
    cin >> a >> b;

    int x = a, y = b;

    while(y != 0)
    {
        int temp = y;
        y = x % y;
        x = temp;
    }

    gcd = x;
    lcm = (a * b) / gcd;

    cout << "GCD = " << gcd << endl;
    cout << "LCM = " << lcm;

    return 0;
}


---

Program 19: Class and Object

#include <iostream>
using namespace std;

class Student
{
public:
    void display()
    {
        cout << "Welcome to C++ Programming";
    }
};

int main()
{
    Student s;
    s.display();

    return 0;
}


---

Program 20: Constructor and Destructor

#include <iostream>
using namespace std;

class Demo
{
public:
    Demo()
    {
        cout << "Constructor Called" << endl;
    }

    ~Demo()
    {
        cout << "Destructor Called";
    }
};

int main()
{
    Demo obj;

    return 0;
}

---

Program 21: Access Modifiers (Public, Private, Protected)

#include <iostream>
using namespace std;

class Student
{
private:
    int roll;

protected:
    int age;

public:
    void setData(int r, int a)
    {
        roll = r;
        age = a;
    }

    void display()
    {
        cout << "Roll No = " << roll << endl;
        cout << "Age = " << age << endl;
    }
};

int main()
{
    Student s;
    s.setData(101, 20);
    s.display();

    return 0;
}


---

Program 22: Encapsulation Example

#include <iostream>
using namespace std;

class Employee
{
private:
    int salary;

public:
    void setSalary(int s)
    {
        salary = s;
    }

    int getSalary()
    {
        return salary;
    }
};

int main()
{
    Employee e;
    e.setSalary(25000);

    cout << "Salary = " << e.getSalary();

    return 0;
}


---

Program 23: Data Abstraction

#include <iostream>
using namespace std;

class Car
{
public:
    void start()
    {
        cout << "Car Started";
    }
};

int main()
{
    Car c;
    c.start();

    return 0;
}


---

Program 24: Inline Function in Class

#include <iostream>
using namespace std;

class Demo
{
public:
    inline int square(int x)
    {
        return x * x;
    }
};

int main()
{
    Demo d;

    cout << "Square = " << d.square(5);

    return 0;
}


---

Program 25: Static Data Member and Static Function

#include <iostream>
using namespace std;

class Test
{
public:
    static int count;

    Test()
    {
        count++;
    }

    static void show()
    {
        cout << "Objects Created = " << count;
    }
};

int Test::count = 0;

int main()
{
    Test t1, t2, t3;
    Test::show();

    return 0;
}


---

Program 26: Friend Function

#include <iostream>
using namespace std;

class Demo
{
private:
    int num;

public:
    Demo()
    {
        num = 50;
    }

    friend void display(Demo);
};

void display(Demo d)
{
    cout << "Number = " << d.num;
}

int main()
{
    Demo d;
    display(d);

    return 0;
}


---

Program 27: This Pointer

#include <iostream>
using namespace std;

class Student
{
    int id;

public:
    void setId(int id)
    {
        this->id = id;
    }

    void display()
    {
        cout << "ID = " << id;
    }
};

int main()
{
    Student s;
    s.setId(101);
    s.display();

    return 0;
}


---

Program 28: Const Member Function

#include <iostream>
using namespace std;

class Demo
{
    int x;

public:
    Demo()
    {
        x = 10;
    }

    void display() const
    {
        cout << "Value = " << x;
    }
};

int main()
{
    Demo d;
    d.display();

    return 0;
}


---

Program 29: Single Inheritance

#include <iostream>
using namespace std;

class Parent
{
public:
    void show()
    {
        cout << "Parent Class";
    }
};

class Child : public Parent
{
};

int main()
{
    Child c;
    c.show();

    return 0;
}


---

Program 30: Multiple Inheritance

#include <iostream>
using namespace std;

class A
{
public:
    void displayA()
    {
        cout << "Class A" << endl;
    }
};

class B
{
public:
    void displayB()
    {
        cout << "Class B" << endl;
    }
};

class C : public A, public B
{
};

int main()
{
    C obj;
    obj.displayA();
    obj.displayB();

    return 0;
}
