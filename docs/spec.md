Koris — Language Specification

Version: 0.1
Status: Initial Design

1. Introduction

Koris is a minimalist backend programming language focused on component-oriented architecture, data security, and independent entities.

Its fundamental principles are:

- Clean and minimal syntax.
- Component-oriented architecture.
- Stable typing with automatic type inference.
- Explicit visibility control.
- Independent entities.
- No classes.
- No inheritance.

2. Variables and Visibility

Koris has two visibility modifiers:

- "private"
- "public"

Types are automatically inferred from assigned values.

Example:

private number = 12
public table = [0, 1, 2, 3]
public data = {n: 4}
public word = "text"

A variable cannot change its type after declaration.

number = 34       // Valid
word = true       // Type error

Built-in Types

- "number"
- "string"
- "bool"
- "array"
- "dict"

3. Operators

Arithmetic Operators

"+", "-", "/", "%"

Comparison Operators

">", "<", ">=", "<=", "==", "!="

Logical Operators

"not", "and", "or"

4. Control Flow

Conditional Statements

if condition {
    // block
}
else {
    // block
}

While Loop

while condition {
    // block
}

For Loop

for element in collection {
    // block
}

Loop Control

- "break"
- "continue"

5. Input and Output

Koris provides basic input and output operations.

print(value)
input(value)

6. Component Architecture: Box

A Box represents a unique and independent entity.

Each Box has:

- Its own data.
- Its own functions.
- Its own state.
- Its own visibility rules.

A Box exists as a single entity and cannot be instantiated multiple times from its definition.

Example:

private Account {

    private balance = 5000
    private owner = "Yao"
    public active = false

    public getBalance() {
        give #balance
    }
}

7. Signatures and Access Control

The "#" symbol represents signed access to private resources.

Example:

print(Account.active)       // Accessible
print(Account.owner)        // Access denied

The "private" modifier also acts as a propagation mechanism.

A private entity propagates its private visibility to entities associated with it.

The exact signature validation and propagation rules remain to be formally defined.

8. Functions

Functions can only exist inside a Box.

Example:

private Account {

    private balance = 5000

    public getBalance() {
        give #balance
    }

    private getOwner() {
        give #balance
    }
}

The "give" keyword returns a value from a function.

Private functions require signed access when accessed externally.

9. Main Entry Point

Koris programs use a main component as their entry point.

Example:

public main {

    public start() {
        print("Hello Koris")
    }
}

10. Pattern

A Pattern is a reusable template used exclusively to create Boxes.

It is the only structural reuse mechanism in Koris.

Example:

private pattern User {

    private init(name, age) {
        private name = name
        private age = age
    }

    public introduce() {
        print(name)
    }
}

public Jean = User("Jean", 20)
public Marie = User("Marie", 25)

Pattern Rules

1. Every Box created from a Pattern is independent.
2. Every Box owns its own data.
3. Every Box owns its own functions.
4. Each instance must be initialized through "init()".
5. Pattern functions are independently included in each created Box.
6. Patterns cannot inherit from other Patterns.
7. Boxes cannot inherit from other Boxes.
8. Koris does not support classes or inheritance.

11. Future Features

Task

A mechanism designed to organize operations that may fail.

Undo

A mechanism associated with Task, designed to handle cancelled or compensated operations.

These features will be formally specified in future versions.

---

End of Koris Language Specification — Version 0.1
