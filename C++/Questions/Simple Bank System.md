

## *Problem statement*
https://leetcode.com/problems/simple-bank-system/description/?envType=daily-question&envId=2025-10-26
## *Approach*

## *Code*
```cpp
class Bank {
private:
    vector<long long> balance; // stores the balances of all accounts

public:
    // Constructor: initialize bank with given balances
    Bank(vector<long long>& balance) {
        this->balance = balance;
    }

    // Transfers money from account1 to account2
    bool transfer(int account1, int account2, long long money) {
        if (!isValidAccount(account1) || !isValidAccount(account2))
            return false; // invalid account numbers

        if (balance[account1 - 1] < money)
            return false; // insufficient balance

        balance[account1 - 1] -= money;
        balance[account2 - 1] += money;
        return true;
    }

    // Deposits money into an account
    bool deposit(int account, long long money) {
        if (!isValidAccount(account))
            return false;

        balance[account - 1] += money;
        return true;
    }

    // Withdraws money from an account
    bool withdraw(int account, long long money) {
        if (!isValidAccount(account))
            return false;

        if (balance[account - 1] < money)
            return false; // insufficient balance

        balance[account - 1] -= money;
        return true;
    }

private:
    // Helper function: checks if account number is valid
    bool isValidAccount(int account) {
        return account >= 1 && account <= (int)balance.size();
    }
};
```



