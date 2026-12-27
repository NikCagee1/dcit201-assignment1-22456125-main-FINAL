# DCIT 201 Assignment 1: Object-Oriented Programming in Java

**Name:** OKUMKO NICHOLAS TEYE-MENSAH
**Student ID:** 22456125
**Repository:** https://github.com/YOUR_USERNAME/dcit201-assignment1-java-YOUR_STUDENT_ID

## How to run
Requires JDK 17 or newer. Start each set of commands from the top folder of the repository.

### q1-encapsulation
```
cd q1-encapsulation
javac *.java
java WalletTest
```
### q2-inheritance
```
cd q2-inheritance
javac *.java
java VehicleTest
```
### q3-polymorphism
```
cd q3-polymorphism
javac *.java
java PayrollTest
```
### q4-abstraction
```
cd q4-abstraction
javac *.java
java NotificationTest
```

## Output

### q1-encapsulation
```
--- Deposits ---
Deposit 8000: true
Deposit -50: false
Deposit 0: false
--- Withdrawals ---
Withdraw 100, wrong PIN: false
Withdraw 500, correct PIN: true
Withdraw 0: false
--- Transfers ---
Transfer 1000 to Kofi: true
Transfer to null: false
Transfer to same wallet: false
--- Limits ---
Kofi withdraws 2000 (more than balance): false
Ama withdraws 4000 (breaks daily limit): false
--- PIN change ---
Wrong old PIN: false
New PIN not 4 digits: false
Correct change: true
Withdraw 10 with old PIN: false
Withdraw 10 with new PIN: true
--- Invalid wallets ---
Caught: Phone number must be 10 digits starting with 0
Caught: PIN must be exactly 4 digits
--- Final wallets ---
Ama Mensah (024****567): GHS 6490.00
Kofi Boateng (020****543): GHS 1000.00
Ama's transactions: 4
Kofi's transactions: 1
```
### q2-inheritance
```
Vehicle: Reg: GR-1234-24 | Capacity: 15
Fare for 20 km: GHS 35.00

Trotro: Reg: GT-2345-23 | Capacity: 18 | Route: Madina - Circle
Fare for 20 km: GHS 19.00

Taxi: Reg: GW-3456-22 | Capacity: 4 | A/C: Yes
Fare for 20 km: GHS 48.00

IntercityBus: Reg: AS-5678-24 | Capacity: 50 | Company: STC
Fare for 20 km: GHS 70.00

VipBus: Reg: GN-6789-25 | Capacity: 40 | Company: VIP Jeoun | Wi-Fi: Yes
Fare for 20 km: GHS 105.00

Extra check: Reg: GE-4567-21 | Capacity: 4 | A/C: No
Fare for 20 km: GHS 40.00
```
### q3-polymorphism
```
--- Staff ---
S001 | Akosua Owusu | Salaried | GHS 3500.00
H002 | Yaw Asante | Hourly | GHS 3500.00
C003 | Efua Quaye | Commission | GHS 2500.00
I004 | Kwame Addo | Intern | GHS 1200.00

Total payroll: GHS 10700.00

--- Bonus for Akosua Owusu ---
Default (10%): GHS 350.00
Custom (15%): GHS 525.00

--- Descriptions ---
Akosua Owusu is on a fixed amount.
Yaw Asante worked 170.0 hours.
Efua Quaye sold GHS 20000.00.
Kwame Addo is on a fixed amount.
```
### q4-abstraction
```
Long SMS length: 225 characters

--- Sending ---
SMS to 0241234567: Lecture moved to 2pm. (Cost: GHS 0.05)
SMS to 0209876543: Dear student, registration clo... (Cost: GHS 0.10)
FAILED: invalid SMS recipient: 12345
Email to ama@st.ug.edu.gh: Your results are now available... (Cost: GHS 0.00)
FAILED: invalid Email recipient: kofi.ug.edu.gh
Push to tok_abc123456: New assignment posted. (Cost: GHS 0.00)
FAILED: invalid Push recipient: tok_1
Total cost: GHS 0.15

--- Scheduling ---
SMS to 0241234567 scheduled for 2027-01-15 09:00
SMS to 0209876543 scheduled for 2027-01-15 09:00
Email to ama@st.ug.edu.gh scheduled for 2027-01-15 09:00
```

## Answers

### Question 1
There is no `setBalance()` because the balance should only change through deposit, withdraw and transfer, which check the rules first. A setter would let any code set any amount, even a negative one, without a PIN, a daily limit or a transaction count.

There is no `getPin()` because no other code needs to know the PIN. The wallet checks it itself. If the PIN could be read, any code holding the wallet could use it to withdraw money.

If `balance` were public, code such as `wallet.balance = 1000000;` or `wallet.balance = -50;` would compile and run, skipping every check.

### Question 2
```
Vehicle
|-- Trotro
|-- Taxi
|-- IntercityBus
    |-- VipBus
```

Compiler error after trying to override `getRegistrationNumber()` in `Taxi`:
```
Taxi.java:28: error: getRegistrationNumber() in Taxi cannot override getRegistrationNumber() in Vehicle
    public String getRegistrationNumber() {
                  ^
  overridden method is final
1 error
```
The method is declared `final` in `Vehicle`, so no subclass may replace it. This guarantees that every vehicle reports its real registration number.

### Question 3
**Compile-time polymorphism (overloading):** the two `calculateBonus` methods in `Payroll`. The compiler chooses one from the arguments given.

**Run-time polymorphism (overriding):** the subclasses override `calculatePay()` and `getRole()`. The calls in `toString()` and `totalPayroll()` run the version belonging to the actual object.

The array type `Employee[]` only decides which methods the compiler lets us call. When the program runs, Java looks at the real class of each object (dynamic method dispatch), so an `Intern` returns "Intern" even though it is stored as an `Employee`.

### Question 4
Compiler error after trying `new Notification("a", "b")` in `main`:
```
NotificationTest.java:8: error: Notification is abstract; cannot be instantiated
        Notification n = new Notification("a", "b");
                         ^
1 error
```
`Notification` is only a general idea. It has methods with no body (`getChannel`, `isValidRecipient`, `getCost`), so Java does not allow an object of it to be created.

`Notification` is an abstract class because all notifications share fields, a constructor and the code in `send()`. `Schedulable` is an interface because it only describes an ability that some notifications have (SMS and email) and others do not (push). A class can extend only one class but can implement several interfaces.

## AI use statement
I used Claude (an AI tool by Anthropic) to test programs and a draft of this README, and to guide me through GitHub. 