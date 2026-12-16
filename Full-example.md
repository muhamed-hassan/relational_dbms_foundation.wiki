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

![ERD](https://github.com/user-attachments/assets/f438471b-e1df-461b-91b3-c61a1f737982)

***

# ERD mapping to schema:

![ERD mapping to schema](https://github.com/user-attachments/assets/97e305f7-7215-400c-96b3-f6fd6364fd2f)

***

# init_db.sql:

Open **MySQL Commandline**, then execute the below.

```
CREATE SCHEMA `bank_xyz`;

USE `bank_xyz`;

-- Example: 
-- SOURCE D:/data_definition.sql 
SOURCE <PARTITION_NAME>:/<PATH_TO>/data_definition.sql 

-- Example: 
-- SOURCE D:/initialize_system_settings.sql 
SOURCE <PARTITION_NAME>:/<PATH_TO>/initialize_system_settings.sql
```

# data_definition.sql:

```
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
  UNIQUE KEY (`type`)
);

CREATE TABLE `loan` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `type` VARCHAR(8) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY (`type`)
);

CREATE TABLE `bank_transaction` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `type` VARCHAR(10) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY (`type`)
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
  UNIQUE KEY (`national_id`),
  UNIQUE KEY (`mobile`),
  UNIQUE KEY (`email`),
  UNIQUE KEY (`account_number`)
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

CREATE TABLE `web_service` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(50) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY (`name`)
);

CREATE TABLE `validator` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(100) NOT NULL,
  `web_service_id` INT UNSIGNED NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY (`name`, `web_service_id`),
  FOREIGN KEY (`web_service_id`) REFERENCES `web_service` (`id`)
);

CREATE TABLE `validation_rule` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `field_name` VARCHAR(100) NOT NULL,
  `validation_message` VARCHAR(5000) NOT NULL,
  `validator_id` INT UNSIGNED NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY (`field_name`),  
  FOREIGN KEY (`validator_id`) REFERENCES `validator` (`id`)
);

CREATE TABLE `textual_validation_rule` (
  `textual_validation_rule_id` INT UNSIGNED NOT NULL,
  `required_message` VARCHAR(5000) NOT NULL,
  `validation_regex_pattern` VARCHAR(150) NOT NULL,  
  FOREIGN KEY (`textual_validation_rule_id`) REFERENCES `validation_rule` (`id`)
);

CREATE TABLE `numeric_validation_rule` (
  `numeric_validation_rule_id` INT UNSIGNED NOT NULL,  
  `validation_comparison_operator` VARCHAR(2) NOT NULL,
  `validation_threshold_value` FLOAT UNSIGNED NOT NULL,
  FOREIGN KEY (`numeric_validation_rule_id`) REFERENCES `validation_rule` (`id`)
);
```

# initialize_system_settings.sql:

```
INSERT INTO `iban_configuration` ( `country_code`, `check_digits`, `bank_code`, `sort_code` ) 
    VALUES ( 'GB', '29', 'NWBK', '601613' );

INSERT INTO `bank_card` ( `type` ) VALUES ( 'Debit card' );
INSERT INTO `bank_card` ( `type` ) VALUES ( 'Credit card' );
INSERT INTO `bank_card` ( `type` ) VALUES ( 'Prepaid card' );
INSERT INTO `bank_card` ( `type` ) VALUES ( 'Virtual card' );

INSERT INTO `loan` ( `type` ) VALUES ( 'Personal' );
INSERT INTO `loan` ( `type` ) VALUES ( 'Mortgage' );
INSERT INTO `loan` ( `type` ) VALUES ( 'Student' );
INSERT INTO `loan` ( `type` ) VALUES ( 'Payday' );
INSERT INTO `loan` ( `type` ) VALUES ( 'Car' );

INSERT INTO `bank_transaction` ( `type` ) VALUES ( 'Deposit' );
INSERT INTO `bank_transaction` ( `type` ) VALUES ( 'Withdrawal' );
INSERT INTO `bank_transaction` ( `type` ) VALUES ( 'Transfer' );

INSERT INTO `web_service` ( `name` ) VALUES ( 'ex01_restful_web-service' );

INSERT INTO `validator` ( `name`, `web_service_id` ) VALUES ( 'CustomerValidator',  (SELECT `id` FROM `web_service` WHERE `name` = 'ex01_restful_web-service') );

INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'name', 'Name contains invalid characters which shall contain letters with minimum of 5 characters and maximum of 250 characters.', (SELECT `id` FROM `validator` WHERE `name` = 'CustomerValidator') );
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'nationalId', 'National ID contains invalid characters which shall contain 14 digits only.', (SELECT `id` FROM `validator` WHERE `name` = 'CustomerValidator') );
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'mobile', 'Mobile contains invalid characters which shall be in the form of 07123456789.', (SELECT `id` FROM `validator` WHERE `name` = 'CustomerValidator') );
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'email', 'Email format is invalid.', (SELECT `id` FROM `validator` WHERE `name` = 'CustomerValidator') );
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'mailingAddress', 'Mailing address contains invalid characters which shall contain alphanumeric characters with minimum of 15 characters and maximum of 500 characters.', (SELECT `id` FROM `validator` WHERE `name` = 'CustomerValidator') );
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'dateOfBirth', 'Date of birth contains invalid characters which shall be in the form of yyyy-MM-dd.', (SELECT `id` FROM `validator` WHERE `name` = 'CustomerValidator') );    
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'balance', 'Initial balance should be 1,000.0 £', (SELECT `id` FROM `validator` WHERE `name` = 'CustomerValidator') );
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'joinedOn', 'Date of joining-on contains invalid characters which shall be in the form of yyyy-MM-dd.', (SELECT `id` FROM `validator` WHERE `name` = 'CustomerValidator') );        
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'beneficiaryAccountNumber', 'Beneficiary account number contains invalid characters which shall consist of 8 digits.', (SELECT `id` FROM `validator` WHERE `name` = 'CustomerValidator') );
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'notes', 'Notes contains invalid characters which shall contain alphanumeric characters with minimum of 50 characters and maximum of 1000 characters.', (SELECT `id` FROM `validator` WHERE `name` = 'CustomerValidator') );
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'dateOfIssuance', 'Date of issuance contains invalid characters which shall be in the form of yyyy-MM-dd.', (SELECT `id` FROM `validator` WHERE `name` = 'CustomerValidator') );
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'amount', 'Amount should be a positive value.', (SELECT `id` FROM `validator` WHERE `name` = 'CustomerValidator') );
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'borrowingDate', 'Borrowing date contains invalid characters which shall be in the form of yyyy-MM-dd.', (SELECT `id` FROM `validator` WHERE `name` = 'CustomerValidator') );
INSERT INTO `validation_rule` ( `field_name`, `validation_message`, `validator_id` ) 
    VALUES ( 'occurredOn', 'Date of occurred-on contains invalid characters which shall be in the form of yyyy-MM-dd.', (SELECT `id` FROM `validator` WHERE `name` = 'CustomerValidator') );

INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'name' ), 'Name is required.', '[a-zA-Z\\ ]{5,250}' );
INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'nationalId' ), 'National ID is required.', '[0-9]{14}' );            
INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'mobile' ), 'Mobile is required.', '(07)[0-9]{9}' );
INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'email' ), 'Email is required.', '[a-zA-Z0-9_\\.]+(\\@)[a-zA-Z0-9]+(\\.)[a-zA-Z]+' );  
INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'mailingAddress' ), 'Mailing address is required.', '[a-zA-Z0-9-,\\ ]{15,500}' );   
INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'dateOfBirth' ), 'Date of birth is required.', '((19[7-9][0-9])|(2[0-9][0-9][0-9]))-(0[1-9]|1[0-2])-(0[1-9]|([1-2][0-9])|3[0-1])' );
INSERT INTO `numeric_validation_rule` ( `numeric_validation_rule_id`, `validation_comparison_operator`, `validation_threshold_value` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'balance' ), '!=', 1000 );     
INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'joinedOn' ), 'Date of joining-on is required.', '(2[0-9][0-9][0-9])-(0[1-9]|1[0-2])-(0[1-9]|([1-2][0-9])|3[0-1])' );
INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'beneficiaryAccountNumber' ), 'Beneficiary account number is required.', '[1-9]{1}[0-9]{7}' );
INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'notes' ), 'Notes is required.', '[a-zA-Z0-9-,\\ ]{50,1000}' );
INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'dateOfIssuance' ), 'Date of issuance is required.', '(2[0-9][0-9][0-9])-(0[1-9]|1[0-2])-(0[1-9]|([1-2][0-9])|3[0-1])' );
INSERT INTO `numeric_validation_rule` ( `numeric_validation_rule_id`, `validation_comparison_operator`, `validation_threshold_value` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'amount' ), '<=', 0 );
INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'borrowingDate' ), 'Borrowing date is required.', '(2[0-9][0-9][0-9])-(0[1-9]|1[0-2])-(0[1-9]|([1-2][0-9])|3[0-1])' );
INSERT INTO `textual_validation_rule` ( `textual_validation_rule_id`, `required_message`, `validation_regex_pattern` ) 
    VALUES ( (SELECT `id` FROM `validation_rule` WHERE `field_name` = 'occurredOn' ), 'Occurred-on date is required.', '(2[0-9][0-9][0-9])-(0[1-9]|1[0-2])-(0[1-9]|([1-2][0-9])|3[0-1])' );     
```
