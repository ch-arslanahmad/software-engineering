<h1 align ='center'>Unified Modeling Language (UML) Tutorial</h1>

United Modeling Language **(UML)** is a graphical general language (often used in OOP) which provides a way to visualize application/software architecture as a design of a system.

It's basically a blueprint not of a house but a software.

## Why use UML?
- Gives your program structure, so you know based on how a program will flow.
- Easier to (understand) explain your idea visually.
- It helps visualize complex systems in an software.
- Helpful in finding design & logic flaws.


## Types of UML
As you know UML includes different kinds of diagram with different rules:
<details>
  <summary>List of UML types></summary>
  
1. Class diagram
2. Object diagram 
3. Use case diagram
4. Sequence diagram 
5. Collaboration diagram
6. Statechart diagram 
7. Activity diagram 
8. Component diagram 
9. Deployment diagram
 
</details>

> [!Note]
> Don't try to learn every UML diagram type at once. Master Class Diagrams first, then expand your knowledge.

## Prerequisites
You can make **UML** either:
- By drawing on a piece of paper (easiest and simple).
- Using Graphic Tools like _**draw.io**_.
- ⭐ Using graphic languages like **Mermaid**:

**Mermaid** basically provides a coding way to graphically represent systems e.g., Markdown but for software design, best for a start.

- Use UML specific graphic languages like **PlantUML**
Even though _Mermaid is more intiuitive, it does not support all UML diagrams or flowcharts_, so there you can insteal use **PlantUML**.

> [!important]
> Mermaid works directly in Markdown of Github making it perfect for documenting your project.

### Example:
This is a class diagram of Animals (Dog & Cat).

```mermaid
classDiagram
  class Animal {
String color
int age
    run()
speak()
  }
  class Dog {
String color
int age
    run()
speak()
  }
  class Cat {
String color
int age
    run()
    speak()
  }
  Animal <-- Dog
  Animal <-- Cat

  ```

---

<h2 align ='center'>Basic Rules of UML (Class Diagrams)</h2>
They are as following,

## Modifiers
| Symbol | Modifier | My Memory Trick |
|--------|----------|-----------------|
| `-` | Private | "Minus" = "Take away" = Hidden |
| `+` | Public | "Plus" = "Add/Share" = Open to all |
| `#` | Protected | "Hash" = "Family only" = Subclasses |

For _Abstract methods_ you italicize them, like for _`run()`_.

## DataTypes
- You write only datatypes of variables or methods,
i.e., `int age`, `int calculateSpeed()`
- The Methods arguments/parameter variables should be datatype not a variable name e.g., `int getSpeed(int)`
- Adding semicolons is not necessary.

## Relationships - The Heart of Class UML
This took me the longest to understand. Here's the simplified explanation:

### 1. Inheritance (→)
- _`Is-a` relationship_

```mermaid
classDiagram
 class Dog {
 }
 class Animal {
 }

 Dog <-- Animal

```

A Dog IS AN Animal (gets all Animal properties + its own)

### 2. Composition ( ◆– )

- _`Has-a` or Cannot exist without_ relationship

```mermaid
classDiagram
    class House {
    }
    class Rooms {
    }

    House *-- Rooms : has

```
 A House has rooms, A room cannot exist without a house.
### 3. Aggregation (◇–)

- _`Has-a` but can exist independently_ relationship
```mermaid

classDiagram
    class Car {
    }
    class Passenger {
    }

    Car o-- Passenger : has
```
A car has passengers.
### 4. Association (——)

- _Related by soemthing_ relationship
```mermaid
classDiagram
    class Bank {
    }
    class Money {
    }

    Bank -- Money : has

```
A bank has money.

Now you have basics down,

### Step-by-Step: Building Your First UML Diagram

Lets build Practice modeling small systems:
1. Library
2. Bank





I chose, **Banking System**.

#### Step 1: Identifying Main Entities,
- Bank
- Users -> `Customers, Admin, Manager`

#### Step 2: Define Properties & Methods (with Access)

For each entity, _**ask**_:

1. What information does it store? (properties)
2. What can it do? (methods)

The properties & methods of the entities is as follows:

**Bank**

- BranchID
- Access (from 1-3, lowest to highest access)

**Users**

- ID
- Username
- Name
- Password
<!-- methods -->
- sign_up(String, String)
- login(String, String)

**Customer**

- balance
<!-- methods -->
- Withdraw(int)
- Deposit(int)
- seebalance()
- balancelimit()

**Manager**

- Branch ID
<!-- methods -->
- approveLoan(int)
- viewAllAccounts()

**Admin**
  
- getAuth()
- int setAccess()
- setLimits()

#### Step 3: Identify Relationships

_**Ask yourself:**_

1. How do these entities relate to each other?
2. Who owns what?
3. What depends on what?

---

**Logic:**

- A Bank has _Abstract_ Users which may be Customer, Manager, Admin.
- A bank must have a BranchID and defined access to users.
- The customer can do transactions &
- manager can do administration in the bank
- The admin has absolute control of the bank.



Now we have to convert this into UML,
We get this:

```mermaid
---
config:
  layout: dagre
title: Banking System Model - UML
---
classDiagram
direction TB
    class Bank {
        +int branchID
        +int access
    }
    class Users {
        -int id
        -String username
        -String name
        -String password
        -int access
        +signup(String, String)
        +login(String, String)
    }
    class Customer {
        +int access = 1
        -int balance
        +withdraw(int)
        +deposit(int)
        +seeBalance()
        +balanceLimit()
    }
    class Manager {
        +int access = 2
        +int branchID
        +approveLoan(int)
        +viewAllAccounts()
    }
    class Admin {
        +int access = 3
        +getAuth()
        +setAccess()
        +setLimits()
    }

    Bank *-- Users : has
    Users <|-- Customer
    Users <|-- Manager
    Users <|-- Admin

```






