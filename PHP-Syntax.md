Welcome to the PHP-syntax wiki!
Here’s how a basic PHP script looks in a file:

```php
<!DOCTYPE html>
<html>
<head>
    <title>Basic PHP Syntax</title>
</head>
<body>
    <?php
    // This is a single-line comment
    /* This is a multi-line comment
       spanning multiple lines */
    
    // PHP script starts here
    echo "Hello World!";
    ?>
</body>
</html>
```

### Key Points:
1. **PHP Tags**: 
   - PHP code starts with `<?php` and ends with `?>`.
   - This allows the PHP interpreter to recognize and execute the PHP code.

2. **File Extension**:
   - PHP files use the `.php` extension.

3. **Mixing PHP and HTML**:
   - A PHP file can include HTML tags.
   - You can intersperse PHP code within the HTML for dynamic content generation.

4. **Built-in PHP Functions**:
   - The `echo` function outputs data to the browser. For example:
     ```php
     echo "Welcome to PHP!";
     ```
   
5. **Comments**:
   - Use `//` for single-line comments.
   - Use `/* */` for multi-line comments.

When this code runs on a server supporting PHP, it will display `Hello World!` on the webpage. Make sure the server is properly set up to handle PHP files.

### PHP Case Sensitivity

1. **Keywords, Functions, and Classes**:
   - In PHP, keywords like `if`, `else`, `while`, and functions like `echo` are **not case-sensitive**.
   - This means you can use `ECHO`, `echo`, or `EcHo` interchangeably, and they will all work the same way.

2. **Variables**:
   - **Variables are case-sensitive** in PHP. For example, `$name` and `$NAME` would be treated as two different variables.

---

### Example Code: Case Insensitivity for Keywords

```php
<!DOCTYPE html>
<html>
<body>

<?php
// All these echo statements are valid and will output the same result
ECHO "Hello World!<br>";
echo "Hello World!<br>";
EcHo "Hello World!<br>";
?>

</body>
</html>
```

#### Output:
```
Hello World!
Hello World!
Hello World!
```

---

### Example Code: Case Sensitivity for Variables

```php
<!DOCTYPE html>
<html>
<body>

<?php
// Variables are case-sensitive
$name = "Alice";
$NAME = "Bob";

echo "Lowercase: $name<br>";  // Outputs: Alice
echo "Uppercase: $NAME<br>"; // Outputs: Bob
?>

</body>
</html>
```

#### Output:
```
Lowercase: Alice
Uppercase: Bob
```

### Key Takeaway:
- Keywords, classes, and functions: **Not case-sensitive**.
- Variables: **Case-sensitive**.

### Comments in PHP

A **comment** in PHP is a line (or lines) of text in your code that is ignored by the PHP interpreter. Comments are meant to make the code easier to understand for humans, whether it's for other developers or your future self.

---

### **Uses of Comments**
1. **Explain Code Functionality**: Help others (or yourself) understand the purpose of the code.
2. **Add Notes for Future Reference**: Remind yourself of why certain decisions were made.
3. **Temporarily Disable Code**: Exclude parts of code from execution without deleting them.

---

### **Types of Comments in PHP**
PHP provides the following types of comments:

#### **1. Single-Line Comments**
Use either `//` or `#` to write single-line comments.

Example:
```php
<?php
// This is a single-line comment using double slashes

# This is also a single-line comment using a hash
echo "Hello, World!";
?>
```

#### **2. Multi-Line Comments**
Use `/* */` to comment out multiple lines.

Example:
```php
<?php
/* This is a multi-line comment
   It can span multiple lines
   and is often used for longer explanations */
echo "Hello, World!";
?>
```

---

### **Practical Example**

```php
<?php
// Display a welcome message
echo "Welcome to PHP!<br>";

# Display today's date
echo "Today's date is " . date("Y-m-d") . "<br>";

/* The following code is commented out for now
   echo "This line will not be executed.";
*/
?>
```

#### Output:
```
Welcome to PHP!
Today's date is YYYY-MM-DD
```

---

### **Best Practices**
- Use meaningful and concise comments.
- Avoid redundant comments that merely state what the code is doing.
- Use comments to explain *why* the code is written a certain way rather than *how* it works.

Creating (Declaring) PHP Variables
In PHP, a variable starts with the $ sign, followed by the name of the variable:

### PHP Variables

Variables in PHP are used to store data that can be used and manipulated throughout your script. They are prefixed with a dollar sign (`$`) followed by the name of the variable.

---

### **Rules for PHP Variable Names**
1. **Start with a `$` sign**:
   - Example: `$name`, `$value`.

2. **Must begin with a letter or underscore**:
   - Valid: `$name`, `$_name`.
   - Invalid: `$1name`, `$-name`.

3. **Cannot start with a number**:
   - Valid: `$var1`.
   - Invalid: `$1var`.

4. **Can only contain alphanumeric characters and underscores**:
   - Valid: `$user_name`, `$age123`.
   - Invalid: `$user-name`, `$user name`.

5. **Case-sensitive**:
   - `$name` and `$NAME` are treated as two different variables.

---

### **Example of Variables**

```php
<?php
// Valid variable names
$name = "John";
$age = 25;
$_location = "New York";

// Using variables
echo "Name: " . $name . "<br>";
echo "Age: " . $age . "<br>";
echo "Location: " . $_location . "<br>";

// Case sensitivity
$AGE = 30;
echo "Age with different case: " . $AGE; // Outputs: 30
?>
```

#### Output:
```
Name: John
Age: 25
Location: New York
Age with different case: 30
```

---

### **Best Practices for Variable Naming**
1. Use descriptive names that make the code easier to understand.
   - Instead of `$x`, use `$userName`.
2. Follow consistent naming conventions:
   - Use camelCase (`$totalVolume`) or snake_case (`$total_volume`).
3. Avoid overly long names but ensure clarity.

By following these rules and best practices, your PHP code will be more readable and maintainable!

### Output Variables in PHP

The `echo` statement is a common way to output data to the screen in PHP. You can use it to display both text and the values of variables.

---

### **Example: Outputting Text and Variables**

```php
<?php
// Define variables
$txt = "Hello, World!";
$number = 42;

// Output text
echo "This is a text example.<br>";

// Output a variable
echo $txt . "<br>";

// Combine text and variables
echo "The number is " . $number . ".<br>";
?>
```

#### Output:
```
This is a text example.
Hello, World!
The number is 42.
```

---

### **Explanation**
1. **Output Text**:
   - Use `echo` to display a string enclosed in double or single quotes.
   - Example: `echo "Hello, World!";`

2. **Output a Variable**:
   - Pass the variable directly to `echo`.
   - Example: `echo $txt;`

3. **Combine Text and Variables**:
   - Concatenate text and variables using the `.` operator.
   - Example: `echo "The number is " . $number;`

---

### **Shortcut: Double Quotes for Interpolation**
You can include variables directly within double-quoted strings, avoiding the need for concatenation.

```php
<?php
$name = "Alice";
$age = 30;

echo "My name is $name and I am $age years old.<br>";
?>
```

#### Output:
```
My name is Alice and I am 30 years old.
```

---

### **Best Practices**
- Use double quotes for simple strings with variables for better readability.
- Use concatenation when combining multiple expressions or for clarity in complex cases.

### PHP Variable Types

In PHP, variables do not need explicit declarations for their data types. The type is determined automatically based on the value assigned.

---

### **Example of Dynamic Typing**

```php
<?php
$x = 5;       // $x is an integer
$y = "John";  // $y is a string

echo $x;      // Outputs: 5
echo $y;      // Outputs: John
?>
```

---

### **Getting the Data Type**
To check the data type of a variable, use the `var_dump()` function. It displays both the data type and the value of the variable.

#### **Example: Using `var_dump()`**

```php
<?php
$x = 5;
$y = "John";
$z = 3.14;
$flag = true;
$array = [2, 3, 56];
$nullValue = NULL;

var_dump($x);       // int(5)
var_dump($y);       // string(4) "John"
var_dump($z);       // float(3.14)
var_dump($flag);    // bool(true)
var_dump($array);   // array(3) { [0]=> int(2) [1]=> int(3) [2]=> int(56) }
var_dump($nullValue); // NULL
?>
```

#### **Output**:
```
int(5)
string(4) "John"
float(3.14)
bool(true)
array(3) { [0]=> int(2) [1]=> int(3) [2]=> int(56) }
NULL
```

---

### **Assigning Multiple Values**
You can assign the same value to multiple variables in one line using chained assignment.

#### **Example: Chained Assignment**

```php
<?php
$x = $y = $z = "Fruit";

echo $x; // Outputs: Fruit
echo $y; // Outputs: Fruit
echo $z; // Outputs: Fruit
?>
```

---

### **Key PHP Data Types**
1. **String**: Text data, e.g., `"Hello, World!"`
2. **Integer**: Whole numbers, e.g., `42`
3. **Float (Double)**: Decimal numbers, e.g., `3.14`
4. **Boolean**: `true` or `false`
5. **Array**: Collection of values, e.g., `[1, 2, 3]`
6. **NULL**: A special type representing no value.

---

### **Summary**
- PHP automatically assigns a type based on the value.
- Use `var_dump()` to inspect types and values.
- Variables can hold different types at different times (dynamic typing).