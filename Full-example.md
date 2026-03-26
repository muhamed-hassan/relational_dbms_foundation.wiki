# Business requirements:

Bank xyz is responsible of managing the bank accounts of its customers. 

### A customer can use those banking services:

* Open a bank account.
  - a bank account shall be opened with the local currency and only one shall be opened.

* Issue a bank card.
  - a card can be issued n times.

* Do a transaction.
  - the transactions are limited to the bank itself.
  - available transactions:
    - a customer can deposit cash into a beneficiary account.
    - a customer can withdraw cash from a bank account based on an authorization from the account holder.
    - a customer can transfer an amount from his/her account to another account.

* Ask for a loan.
  - a customer can ask for a loan n times.

### So, the bank would like to keep track of:

* customer information like name, national id, date of birth, mobile, mailing address, email, balance and account number.

* bank card information like type of issued bank card, the customer that issued that bank card and date of issuance.
  - available types: {Debit Card, Credit Card, Prepaid Card, Virtual Card}.

* transaction information:
  - available types: {deposit, withdrawal, transfer}.
  - available transactions:
    - deposit 
      - increases the balance of the beneficiary by the deposit amount.
      - amount of transaction, account holder number and transaction date.
    - withdrawal 
      - decreases the balance of the account holder by the withdrawn amount.
      - amount of transaction, account holder number and transaction date. 
    - transfer
      - decreases the balance of the transferer by the transferred amount.
      - increases the balance of the transferee by the transferred amount.
      - amount of transaction, transferer account number, beneficiary account number and transaction date.

* loan information like amount, loan type, the customer that asked for that loan and borrowing date.
  - available types: {Personal, Mortgage, Student, Payday, Car}.

***

# Converting business requirements into ERD model :

![ERD](https://github.com/user-attachments/assets/5090b0e1-9771-4c39-bffe-79959cc5f4be)

***

# ERD mapping to schema:

![ERD mapping to schema](https://github.com/user-attachments/assets/5ea84a88-182d-403a-b2f1-c4220232f057)


