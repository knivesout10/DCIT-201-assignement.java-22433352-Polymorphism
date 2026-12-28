# Staff Payroll

## How to run (Java 16 or later)

    javac *.java
    java PayrollTest

## Compile-time polymorphism (overloading)

`Payroll` has two methods named `calculateBonus`:

- `calculateBonus(Employee e)`
- `calculateBonus(Employee e, double percent)`

The compiler chooses between them from the arguments in the call.

## Run-time polymorphism (overriding)

`HourlyEmployee` and `CommissionEmployee` override `calculatePay()` and
`getRole()`. `Intern` overrides `getRole()`. The calls to these methods in
`toString()`, `totalPayroll()` and `calculateBonus()` run the version that
belongs to the actual object.

## Why each employee prints the correct role

The type `Employee[]` only controls what the compiler allows us to call. Each
element still refers to an object of its own class. When `getRole()` is called,
Java looks at the object's class while the program is running and uses that
class's method. This is called dynamic method dispatch. It also works for the
calls inside `Employee.toString()`.