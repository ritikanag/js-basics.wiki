# Variables in JavaScript

Variables are used to store data values that can be used and manipulated throughout a program.

JavaScript variables can store different types of values such as:
* Numbers
* Strings
* Booleans
* Arrays
* Objects
* Functions

## 1. Ways to Declare Variables

JavaScript provides three keywords to declare variables:
* var
* let
* const

**Example:**

`var name = "Ritika"`

`let id = 2223`

`const country = "India"`

## 2. var vs let vs const

Feature | var | let | const
-- | -- | -- | --
Scope | Function | Block | Block
Redeclaration | Allowed | Not allowed | Not allowed
Reassignment | Allowed | Allowed | Not allowed
Hoisting | Yes | Yes (TDZ) | Yes (TDZ)

-- note: 
1. A temporal dead zone (TDZ) is the area of a block where a variable is inaccessible until the moment the computer completely initializes it with a value.
2. const prevents reassignment, but object or array values can still change.

`const user = {
  name: "Ritika"
}
user.name = "Ankit"
console.log(user.name)`

## 3. Variable Naming Rules
Valid variable names:
* Can contain letters, numbers, _, $
* Cannot start with numbers
* Cannot use reserved keywords



# DataTypes in JavaScript

A data type defines the type of value a variable can hold. The type is determined automatically when the value is assigned (dynamically typed language).

## Types of Data in JavaScript

JavaScript data types are broadly divided into two categories:
1. Primitive Data Types
2. Non-Primitive (Reference) Data Types

### 1. Primitive Data Types (store single values and are immutable)
* String - represents textual data. Can be created using double quotes, single quotes and backticks.
* Number - represents both integers and floating-point numbers
* Boolean - represents true or false values.
* Undefined - variable declared but not assigned a value

    `let x`
    `console.log(x)`
* Null - intentional absence of value

    `let data = null`
* BigInt - represent very large integers beyond the safe limit of Number

    `let bigNumber = 123456789012345678901234567890n`
* Symbol - used to create unique identifiers for objects

    `let id = Symbol("userId")`


### 2. Non-Primitive (Reference) Data Types
Non-primitive data types store collections of data or complex structures.They are called reference types because variables store a reference to the object rather than the actual value.

Common reference types:
* Object
* Array
* Function
