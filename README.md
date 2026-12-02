# Cimb-with-Decorator-Pattern
## UML Class Diagram

```mermaid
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
