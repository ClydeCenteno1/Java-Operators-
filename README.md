# Java Operators Reference Guide

A comprehensive educational project demonstrating the fundamental operators in Java, including arithmetic, augmented assignment, and increment/decrement operators.

## 🎯 Overview

This repository serves as a practical reference guide for understanding and implementing various operators in Java. Perfect for beginners learning Java fundamentals or as a quick reference for experienced developers.

## 📚 What's Covered

### Arithmetic Operators
- **Addition** (`+`) - Combines two values
- **Subtraction** (`-`) - Finds the difference between values
- **Multiplication** (`*`) - Multiplies two values
- **Division** (`/`) - Divides one value by another
- **Modulus** (`%`) - Returns the remainder of division

### Augmented Assignment Operators
- `+=` - Add and assign
- `-=` - Subtract and assign
- `*=` - Multiply and assign
- `/=` - Divide and assign
- `%=` - Modulus and assign

### Increment & Decrement Operators
- `++` - Increment by 1
- `--` - Decrement by 1

## 💻 Code Examples

### Basic Arithmetic
```java
int x = 10;
int y = 20;
int z;

z = x + y;  // z = 30
z = x - y;  // z = -10
z = x * y;  // z = 200
z = y / x;  // z = 2
z = x % y;  // z = 10
```

### Augmented Assignment
```java
int x = 10;
int y = 3;

x += y;  // x = 13 (equivalent to x = x + y)
x -= y;  // x = 7  (equivalent to x = x - y)
x *= y;  // x = 30 (equivalent to x = x * y)
x /= y;  // x = 3  (equivalent to x = x / y)
x %= y;  // x = 1  (equivalent to x = x % y)
```

### Increment/Decrement
```java
int x = 1;

x++;  // x = 2
x++;  // x = 3
x++;  // x = 4

x--;  // x = 3
x--;  // x = 2
```

## 🚀 Getting Started

### Prerequisites
- Java Development Kit (JDK) 8 or higher
- Any text editor or Java IDE

### Running the Code

1. Clone the repository
```bash
git clone https://github.com/yourusername/java-operators-guide.git
```

2. Navigate to the project directory
```bash
cd java-operators-guide
```

3. Compile the program
```bash
javac Main.java
```

4. Run the program
```bash
java Main
```

5. Experiment by uncommenting different sections to see each operator in action

## 🔍 How to Use This Repository

This project is designed as a learning tool. To get the most out of it:

1. **Read through the comments** - Each section is clearly labeled
2. **Uncomment sections one at a time** - This helps isolate and understand each operator
3. **Modify the values** - Experiment with different numbers to see how operators behave
4. **Predict before running** - Try to guess the output before executing the code

## 📝 Key Concepts

### Division Behavior
When dividing integers, Java performs **integer division** (truncates decimal points):
```java
int result = 7 / 2;  // result = 3, not 3.5
```

### Modulus Use Cases
The modulus operator is useful for:
- Determining if a number is even or odd
- Cycling through arrays
- Finding remainders in mathematical operations

### Augmented Operators Benefits
- **Cleaner code**: `x += 5` is more concise than `x = x + 5`
- **Performance**: Can be more efficient in some cases
- **Readability**: Clear intent for self-modifying operations

## 🛠️ Technical Details

- **Language:** Java
- **Complexity:** Beginner-friendly
- **Focus:** Operator fundamentals and best practices

## 📚 What I Learned

- Understanding the difference between arithmetic and augmented assignment operators
- How integer division works in Java
- Practical applications of the modulus operator
- The importance of code organization and commenting
- Writing clean, educational code for others to learn from

## 🔮 Future Enhancements

- [ ] Add logical operators (&&, ||, !)
- [ ] Include comparison operators (==, !=, <, >, <=, >=)
- [ ] Demonstrate operator precedence with complex expressions
- [ ] Add bitwise operators (&, |, ^, ~, <<, >>)
- [ ] Create interactive examples with user input
- [ ] Include unit tests to demonstrate expected behavior

## 💡 Common Pitfalls

**Integer Division:**
```java
int result = 5 / 2;  // result = 2 (not 2.5!)
```
Use `double` for decimal results:
```java
double result = 5.0 / 2.0;  // result = 2.5
```

**Post vs Pre Increment:**
```java
int x = 5;
int y = x++;  // y = 5, x = 6 (post-increment)
int z = ++x;  // z = 7, x = 7 (pre-increment)
```

## 📖 Resources

- [Oracle Java Documentation - Operators](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/operators.html)
- [Java Language Specification](https://docs.oracle.com/javase/specs/)

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Your Name**

- GitHub: [@ClydeCenteno1](https://github.com/ClydeCenteno1)
- Email: centenoclydeamiel@gmail.com

## 🤝 Contributing

Contributions are welcome! If you have suggestions for additional operator examples or improvements:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

⭐ If this helped you understand Java operators better, please give it a star!

**Happy Coding!** 💻
