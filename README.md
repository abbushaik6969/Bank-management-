#include <iostream>
#include <fstream>
#include <cstring>
using namespace std;

class BankAccount {
private:
    int accNo;
    char name[50];
    float balance;

public:
    void createAccount() {
        cout << "Enter Account Number: ";
        cin >> accNo;

        cout << "Enter Customer Name: ";
        cin.ignore();
        cin.getline(name, 50);

        cout << "Enter Initial Balance: ";
        cin >> balance;
    }

    void displayAccount() {
        cout << "\nAccount Number: " << accNo;
        cout << "\nCustomer Name : " << name;
        cout << "\nBalance       : " << balance << endl;
    }

    int getAccNo() {
        return accNo;
    }

    float getBalance() {
        return balance;
    }

    void deposit(float amount) {
        balance += amount;
    }

    bool withdraw(float amount) {
        if (amount <= balance) {
            balance -= amount;
            return true;
        }
        return false;
    }
};

void addAccount() {
    BankAccount acc;
    ofstream file("bank.dat", ios::binary | ios::app);

    acc.createAccount();
    file.write((char*)&acc, sizeof(acc));

    file.close();
    cout << "\nAccount Created Successfully!\n";
}

void displayAccount(int accNo) {
    BankAccount acc;
    ifstream file("bank.dat", ios::binary);

    while (file.read((char*)&acc, sizeof(acc))) {
        if (acc.getAccNo() == accNo) {
            acc.displayAccount();
            file.close();
            return;
        }
    }

    cout << "\nAccount Not Found!\n";
    file.close();
}

int main() {
    int choice, accNo;

    do {
        cout << "\n===== BANK MANAGEMENT SYSTEM =====";
        cout << "\n1. Create Account";
        cout << "\n2. Balance Inquiry";
        cout << "\n3. Exit";
        cout << "\nEnter Choice: ";
        cin >> choice;

        switch (choice) {
        case 1:
            addAccount();
            break;

        case 2:
            cout << "Enter Account Number: ";
            cin >> accNo;
            displayAccount(accNo);
            break;

        case 3:
            cout << "Thank You!";
            break;

        default:
            cout << "Invalid Choice!";
        }

    } while (choice != 3);

    return 0;
}
