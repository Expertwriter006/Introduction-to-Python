# Introduction-to-Python
## Introduction
Python is a general-purpose programming language used to build applications, automate repetitive tasks, and analyse data. Its syntax is designed to be readable, which makes it a practical first language for people who have never programmed before.
In data analytics, Python works with libraries. to organise information, perform calculations, and create visualisations. It can also automate work that might otherwise be done manually in a spreadsheet.
By the end of this article, you will have Python installed, an editor configured, a virtual environment created, and a small program that takes input, calculates, and makes decisions. Each step explains what you do and why it matters.

### What is Python, and why learn it?

Python is a programming language that reads close to plain English. It is free and used in data analysis and automation.
Readable: print("Hello") does exactly what it says.
Powerful libraries: tools such as pandas and NumPy turn Python into a data-analysis workhorse.
Beginner-friendly: one can write useful programs within days.

## Step 1: Install Python

Python is the interpreter, the program that reads your code and runs it. Without it, nothing else works. Python 3.14 or newer is fine. If a library refuses to install on the very latest release, use the version before it.

### Windows

Install the Python install manager from the Microsoft Store, or use the classic installer from python.org.
With the classic installer, tick "Add python.exe to PATH" on the first screen. This is the step beginners miss most. PATH tells Windows where to find Python, so skipping it produces 'python' is not recognized.

### Verify the installation. 
Open a new terminal (an old one may not see the change) and run:

```shell
python --version      # Windows
```

![Install](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/lgvh800jyuf9wfxw9u9e.png)

This one command tells you whether Python is installed, whether PATH is correct, and which version installed.

## Step 2: Install and set up VS Code

VS Code is a free code editor. It colours your code, spots mistakes and runs programs with one click.

1. I downloaded it from code.visualstudio.com and installed it. On Windows, keep **Add to PATH** ticked.
2. Open the Extensions panel (Ctrl + Shift + X) and install the **Python** extension by Microsoft. It teaches VS Code to understand Python.
3. Installed the **Jupyter** extension by Microsoft if you want to use notebooks later.
4. Installed extensions only from trusted publishers, since extensions can run code on your machine.

VS Code with the Python extension

**Create a project folder**. Make a folder such as python-101, then choose File → Open Folder. Working in one folder per project keeps files organised and lets VS Code find everything.

## Step 3: Create a virtual environment

A virtual environment is a private set of libraries for one project. Without one, every project shares the same libraries, and upgrading a library for one project can break another.


## Step 4: Run your first program

Create a file called hello.py. The .py ending tells VS Code it is Python.

## 5. Understanding variables, names, and data types

A variable is a name that refers to a value. The equals sign (=) assigns a value; it does not ask whether two mathematical expressions are equal. For example:

![Variables](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/epzmp9ufy1vfjyngob4n.png)

These examples introduce four common data types: `str` (text), `int` (whole numbers), `float` (numbers with a decimal point) and `bool` (True or False). 
Python also has `None`, which represents the absence of a value. You can inspect a value's type using `type()`.



Choose clear variable names. Python identifiers may contain letters, digits, and underscores, but cannot begin with a digit or contain spaces. Names are case-sensitive, so **`sales`** and **`Sales`** are different. A common style is snake_case, in which lowercase words are joined by underscores, such as total_revenue or customer_name. Avoid using reserved Python keywords such as if, for and class as variable names.

## 6. Get input and display useful output

The input() function pauses a program and accepts text typed by the user. It returns a string, even when the user enters digits. Convert the value when you need to calculate with it. The next example asks for a product and quantity, then prints a simple message:

![Output](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/r1hs10shp7j20jcrhlrn.png)

The f before the quotation mark creates an `f-string`. Expressions inside curly braces are evaluated and inserted into the text. This is a readable way to display variables and calculated results.

## 7. Use operators to calculate and compare

Operators perform actions on values. 

**Arithmetic operators** include `+ (addition)`, `- (subtraction)`, `* (multiplication)`, `/ (division)`, `// (floor division)`,` % (remainder)` and `** (power)`. For example, a shop can calculate the value of an order by multiplying quantity by unit price.

**Comparison operators** such as `==`,` !=`, `>`, `<`, `>=` and `<=` compare values and return True or False. 

**Logical operators** combine conditions: and requires both conditions to be true, or requires at least one, and not reverses a Boolean result. The following example combines a calculation and a comparison:


![IOperators](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/5kd8ywx23zud2s7hv645.png)

The comma in the format specification makes large numbers easier to read, while .2f displays two decimal places. Be careful when dividing: division by zero raises `ZeroDivisionError`, so check that a divisor is greater than zero before dividing by a value taken from data.

## Decision-making with if, elif, and else

Programs become useful when they can respond differently to different information. An `if` statement runs a block when its condition is true. `elif `checks another condition if the earlier one was false, and `else` provides a fallback


![Comparison](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/f36l8kzuxhnk58lli9mg.png)

It is important to note that:
A line starting with # is ignored by Python and written for humans. Good comments explain why, not what the code already says.

## Shop-order summary

A proper small program can combine variables, input, conversion, arithmetic, and formatted output. The repository includes a reusable example that calculates an order total and adds a simple delivery charge. Read the code, run it, and change the values to see how the output changes.


![Program](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/dbw05gkonsa9vmmqnjo4.png)

## Common beginner errors and next steps

A `SyntaxError` usually means Python cannot understand the structure of a line: check quotation marks, brackets, colons, and spelling. A NameError often means a variable has not been created or its name has been typed differently. A `TypeError` can occur when an operation is not supported between two data types. An `IndentationError` means the spacing of a code block is inconsistent. Read the final line of an error message first; it often identifies the error type and line number.

Save your work regularly, use meaningful names, add comments when they explain why something is being done, and run small pieces of code as you build. When a program behaves unexpectedly, change one thing at a time and test again. Do not be discouraged by errors, debugging is a normal part of programming.

Once you are comfortable with these foundations, practise lists, loops and functions. Then explore pandas for working with tables, NumPy for numerical operations, and Matplotlib or Seaborn for visualisation. If you are interested in data analytics, start with a small, non-sensitive dataset and document each step of your analysis.

## Conclusion

You have moved from choosing a Python environment to installing the interpreter, running a script, storing values, accepting input, calculating results, and making decisions. The best way to make these ideas stick is to type the examples yourself and experiment with them. Use the repository linked at the beginning of this article to access the scripts and notebook, and keep building small projects. Every confident Python programmer started with a first program.



