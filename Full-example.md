# Business requirements:

Bank xyz is responsible of managing the bank accounts of its customers. 

### A customer can use those banking services:

* Open a bank account.
  - a bank account shall be opened with the local currency and only one shall be opened.
  - a bank account is opened with an initial balance of 1,000 £.

* Issue a bank card.
  - a card can be issued n times.

* Do a transaction.
  - the transactions are limited to the bank itself.
  - available transactions:
    - a customer can deposit cash into a beneficiary account which can be himself/herself or another person.
    - a customer can withdraw cash from his/her bank account.
    - a customer can transfer an amount from his/her account to another account.

* Ask for a loan.
  - a customer can ask for a loan n times.

### So, the bank would like to keep track of:

* customer information like name, national id, date of birth, mobile, mailing address, email, balance account number and join date.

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
      - decreases the balance of the transferrer by the transferred amount.
      - increases the balance of the transferee by the transferred amount.
      - amount of transaction, transferrer account number, beneficiary account number and transaction date.

* loan information like amount, loan type, the customer that asked for that loan and borrowing date.
  - available types: {Personal, Mortgage, Student, Payday, Car}.

***

# Converting business requirements into ERD model :

![ERD](https://github.com/user-attachments/assets/efe21536-884b-4436-8a4a-86e80bc5b3e3)

***

# ERD mapping to schema:

![ERD mapping to schema](https://github.com/user-attachments/assets/c0742b86-442d-4c60-8a32-b8b57e3d7231)

***

# Data definition script:

```
CREATE SCHEMA `bank_xyz`;

USE bank_xyz;

/* ********************************************************************************************************* */
/* ********************************************************************************************************* */

CREATE TABLE `iban_configuration` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `country_code` CHAR(2) NOT NULL,
  `check_digits` CHAR(2) NOT NULL,
  `bank_code` CHAR(4) NOT NULL,
  `sort_code` CHAR(6) NOT NULL,
  PRIMARY KEY (`id`)
);

CREATE TABLE `bank_card` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `type` VARCHAR(12) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `type_UQ` (`type`)
);

CREATE TABLE `loan` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `type` VARCHAR(8) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `type_UQ` (`type`)
);

CREATE TABLE `bank_transaction` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `type` VARCHAR(10) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `type_UQ` (`type`)
);

CREATE TABLE `customer` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(250) NOT NULL,
  `national_id` CHAR(14) NOT NULL,
  `date_of_birth` DATE NOT NULL,
  `mobile` CHAR(11) NOT NULL,
  `email` VARCHAR(50) NOT NULL,
  `mailing_address` VARCHAR(500) NOT NULL,
  `account_number` CHAR(8) NOT NULL,
  `balance` FLOAT UNSIGNED NOT NULL,
  `joined_on` DATE NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `national_id_UQ` (`national_id`),
  UNIQUE KEY `mobile_UQ` (`mobile`),
  UNIQUE KEY `email_UQ` (`email`),
  UNIQUE KEY `account_number_UQ` (`account_number`)
);

CREATE TABLE `initiated_transaction` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,  
  `amount` FLOAT UNSIGNED NOT NULL,
  `occurred_on` DATE NOT NULL,
  `initiator_id` INT UNSIGNED NOT NULL,
  `beneficiary_id` INT UNSIGNED NOT NULL,
  `bank_transaction_type_id` INT UNSIGNED NOT NULL,
  `notes` VARCHAR(1000) NOT NULL,
  PRIMARY KEY (`id`),
  FOREIGN KEY (`initiator_id`) REFERENCES `customer` (`id`),
  FOREIGN KEY (`beneficiary_id`) REFERENCES `customer` (`id`),
  FOREIGN KEY (`bank_transaction_type_id`) REFERENCES `bank_transaction` (`id`)
);

CREATE TABLE `issued_bank_card` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `customer_id` INT UNSIGNED NOT NULL,
  `bank_card_type_id` INT UNSIGNED NOT NULL,
  `date_of_issuance` DATE NOT NULL,
  PRIMARY KEY (`id`),
  FOREIGN KEY (`customer_id`) REFERENCES `customer` (`id`),
  FOREIGN KEY (`bank_card_type_id`) REFERENCES `bank_card` (`id`)
);

CREATE TABLE `borrowed_loan` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `customer_id` INT UNSIGNED NOT NULL,
  `loan_type_id` INT UNSIGNED NOT NULL,
  `amount` FLOAT UNSIGNED NOT NULL,
  `borrowing_date` DATE NOT NULL,
  PRIMARY KEY (`id`),
  FOREIGN KEY (`customer_id`) REFERENCES `customer` (`id`),
  FOREIGN KEY (`loan_type_id`) REFERENCES `loan` (`id`)
);
```

***

# Initialization of system settings script:

```
INSERT INTO `iban_configuration` (`country_code`, `check_digits`, `bank_code`, `sort_code`) 
    VALUES ('GB', '29', 'NWBK', '601613');

INSERT INTO `bank_card` (`type`) VALUES ('Debit card');
INSERT INTO `bank_card` (`type`) VALUES ('Credit card');
INSERT INTO `bank_card` (`type`) VALUES ('Prepaid card');
INSERT INTO `bank_card` (`type`) VALUES ('Virtual card');

INSERT INTO `loan` (`type`) VALUES ('Personal');
INSERT INTO `loan` (`type`) VALUES ('Mortgage');
INSERT INTO `loan` (`type`) VALUES ('Student');
INSERT INTO `loan` (`type`) VALUES ('Payday');
INSERT INTO `loan` (`type`) VALUES ('Car');

INSERT INTO `bank_transaction` (`type`) VALUES ('Deposit');
INSERT INTO `bank_transaction` (`type`) VALUES ('Withdrawal');
INSERT INTO `bank_transaction` (`type`) VALUES ('Transfer');
```
