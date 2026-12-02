# Cimb-with-Decorator-Pattern
CIMB is a digital bank that offers GSave and UpSave savings accounts.   As with a typical Savings Account, it contains accountNumber, accountName, and a balance for that account.

The typical savings account offers an interest rate of 1%.
The benefits of the typical savings account is the same with the "Standard Savings Account" as compared to other banks.

The GSave account offers an interest rate of 2.5%.
Benefits include the "Standard Savings Account" plus access to "GCash transfer".

The UpSave account offers the highest interest rate of 4.0%.
Benefits include the "Standard Savings Account" plus "with Insurance".

## Output
<img width="690" height="650" alt="image" src="https://github.com/user-attachments/assets/8367e736-0dc6-4e15-ab7c-5d22c9fcc2ed" />

## UML Class Diagram

```mermaid
%%{init: {'theme': 'neutral'}}%%
classDiagram
    class BankAccount {
        <<interface>>
        +showAccountType() String
        +getInterestRate() Double
        +getBalance() Double
        +showBenefits() String
        +computeBalanceWithInterest() Double
        +showInfo() String
    }

    class BankAccountDecorator {
        <<interface>>
        +setBankAccount(BankAccount) void
    }

    class SavingsAccount {
        -accountNumber: int
        -accountName: String
        -balance: Double
        +getAccountNumber() int
        +setAccountNumber(int) void
        +getAccountName() String
        +setAccountName(String) void
        +getBalance() Double
        +setBalance(Double) void
        +showAccountType() String
        +getInterestRate() Double
        +showBenefits() String
        +computeBalanceWithInterest() Double
        +showInfo() String
    }

    class GSave {
        -bankAccount: BankAccount
        +GSave(BankAccount)
        +setBankAccount(BankAccount) void
        +showAccountType() String
        +getInterestRate() Double
        +getBalance() Double
        +showBenefits() String
        +computeBalanceWithInterest() Double
        +showInfo() String
    }

    class UpSave {
        -bankAccount: BankAccount
        +UpSave(BankAccount)
        +setBankAccount(BankAccount) void
        +showAccountType() String
        +getInterestRate() Double
        +getBalance() Double
        +showBenefits() String
        +computeBalanceWithInterest() Double
        +showInfo() String
    }

    class Cimb {
        +main(String[]) void
    }

    BankAccount <|-- BankAccountDecorator : extends
    BankAccountDecorator *-- BankAccount : wraps
    BankAccount <|.. SavingsAccount : implements
    BankAccountDecorator <|.. GSave : implements
    BankAccountDecorator <|.. UpSave : implements
    Cimb --> BankAccount : uses
```
