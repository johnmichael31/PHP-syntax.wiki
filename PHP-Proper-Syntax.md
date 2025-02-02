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