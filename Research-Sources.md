Home of Research & sources.

# # PowerShell Flow Control Notes
## CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting

---

## Part 1: If/Else and Switch Statements

### Basic If/Else Syntax
```powershell
if(Boolean_expression) {
   # Executes if Boolean_expression is true
}
elseif (Boolean_expression2) {
   # Executes if Boolean_expression is false,
   # and if Boolean_expression2 is true
}
else {
   # Executes if all conditions are false
}
```

### Comparison Operators
- `-eq` → checks if equal
- `-ne` → checks if not equal
- `-gt` → greater than
- `-lt` → less than
- `-ge` → greater than or equal to
- `-le` → less than or equal to

### String Comparisons with -like

#### Wildcard Characters
- `*` → Match zero or more characters
  - `a*` matches "aA", "ag", and "Apple"
  - `a*` doesn't match "banana"

- `?` → Match one character in that position
  - `?n` matches "an", "in", and "on"
  - `?n` doesn't match "ran"

- `` `* `` → Match any character as a literal (not a wildcard)
  - ``12`*4`` matches "12*4"
  - ``12`*4`` doesn't match "1234"

#### Character Ranges and Sets
- `[ ]` → Match a range of characters
  - `[a-l]ook` matches "book", "cook", and "look"
  - `[a-l]ook` doesn't match "took"

- `[ ]` → Match specific characters
  - `[bc]ook` matches "book" and "cook"
  - `[bc]ook` doesn't match "hook"

### Regular Expressions with -match
- `-match` checks if string contains regex pattern
- Example: `'book' -match 'oo'` → returns true

### Collection Operations
- `-contains` → checks if a value is in a collection
- `-in` → checks if a value is in a collection (reverse syntax)

---

## Part 2: Arrays

### Array Initialization
```powershell
# Using @ sign to define arrays and collections
$myArray = @()

# Multiple ways to initialize
$fruits = @("apple", "banana", "orange")

# Multiple lines work
$numbers = @(
    1,
    2,
    3
)
```

### Array Properties and Methods
- `.Count` → gives number of elements in array

### Array Access
```powershell
# Strings are arrays and can be accessed with Write-Output
Write-Output $myArray[0]  # Access first element

# Different ways of access
$myArray[0]        # First element
$myArray[-1]       # Last element
$myArray[1..3]     # Range of elements
```

### Array Operations
- `-join` → joins array elements into a string
- `-contains` → checks if array contains a value
- `-in` → checks if value is in array

### Array Updates
Arrays can be updated by assigning new values to specific indices.

### Custom Objects
```powershell
[pscustomobject]
# Used to create custom PowerShell objects
```

---

## Part 3: Functions

### Function Definition
```powershell
function FunctionName {
    # Function body
    # Commands and logic here
}

# Function with parameters
function FunctionName($param1, $param2) {
    # Function body using parameters
}
```

### Function Calls
```powershell
# Simple function call
FunctionName

# Function call with parameters
FunctionName -param1 "value1" -param2 "value2"
```

### Dot Notation (Script Sourcing)
```powershell
. .\ScriptName.ps1
```
- Dot notation helps call functions from other script files
- After using dot notation, functions from other script files become available in the current script
- Enables code reusability and modular programming

---

## Assignment Topics
- Functions and Event Logs
- Practical application of flow control concepts

---

## Key Takeaways
1. **Flow Control**: Use if/else statements and comparison operators for decision making
2. **Arrays**: Powerful data structures with multiple access and manipulation methods
3. **Functions**: Enable code reusability and organization
4. **Dot Sourcing**: Allows importing functions from external scripts
5. **String Matching**: Multiple options including wildcards, regex, and collection operations