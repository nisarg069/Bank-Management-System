# Bank-Management-System
#include <iostream>
using namespace std;

class Bank {
public:
    virtual void getBalance() {
        cout << "Balance not available" << endl;
    }
};
class SBI : public Bank {
public:
    void getBalance() {
        cout << "SBI Balance: 5000" << endl;
    }
};
class HDFC : public Bank {
public:
    void getBalance() {
        cout << "HDFC Balance: 8000" << endl;
    }
};
class ICICI : public Bank {
public:
    void getBalance() {
        cout << "ICICI Balance: 10000" << endl;
    }
};

int main() {
    Bank* b;   
    SBI s;
    HDFC h;
    ICICI i;

    b = &s;
    b->getBalance();
    b = &h;
    b->getBalance();
    b = &i;
    b->getBalance();
    return 0;
}
