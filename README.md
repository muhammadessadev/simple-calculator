# Simple Calculator

A basic command-line calculator application written in C++ that performs arithmetic operations on two numbers.

## Features

- **Addition (+)**: Add two numbers
- **Subtraction (-)**: Subtract the second number from the first
- **Multiplication (*)**: Multiply two numbers
- **Division (/)**: Divide the first number by the second
- **Error Handling**: Prevents division by zero and validates operations

## Requirements

- C++ compiler (g++, clang++, or any C++11 compatible compiler)
- Standard C++ library

## Installation

1. Clone the repository:
```bash
git clone https://github.com/muhammadessadev/simple-calculator.git
cd simple-calculator
```

2. Compile the program:
```bash
g++ calculator.cpp -o calculator
```

## Usage

1. Run the compiled program:
```bash
./calculator
```

2. Follow the prompts:
   - Enter the first number
   - Enter the second number
   - Enter the operation (+, -, *, /)

3. The result will be displayed on the screen

### Example

```
Enter first number: 10
Enter second number: 5
Enter operation (+, -, *, /): +
Result: 15
```

## Error Handling

- **Division by Zero**: If you attempt to divide by zero, the program will display an error message
- **Invalid Operation**: If you enter an operation other than +, -, *, or /, the program will display an error message

## License

This project is open source and available for educational purposes.

## Author

Muhammad Essa

## Contributing

Feel free to fork this project and submit pull requests for any improvements!
