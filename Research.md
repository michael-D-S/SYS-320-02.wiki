<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PowerShell Flow Control</h1>
<p><strong>Course:</strong> CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting</p>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#ifelse-and-switch-statements">If/Else and Switch Statements</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#arrays">Arrays</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#functions">Functions</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#quick-reference">Quick Reference</a></li>
</ul>
<hr>
<h2>If/Else and Switch Statements</h2>
<h3>Basic If/Else Syntax</h3>
<pre><code class="language-powershell">if($age -gt 18) {
   # Executes if condition is true
}
elseif ($age -eq 18) {
   # Executes if first is false and this is true
}
else {
   # Executes if all conditions are false
}
</code></pre>
<h3>Comparison Operators</h3>
<pre><code class="language-powershell"># PowerShell uses different operators than most languages
-eq  # equal: $name -eq "John"
-ne  # not equal: $status -ne "Active" 
-gt  # greater than: $score -gt 85
-lt  # less than: $age -lt 21
-ge  # greater than or equal: $grade -ge 90
-le  # less than or equal: $attempts -le 3
</code></pre>
<h3>String Comparisons with -like</h3>
<h4>Wildcard Characters</h4>
<pre><code class="language-powershell"># Used with -like operator for pattern matching
$filename -like "*.txt"       # * = zero or more chars
$code -like "A?C"             # ? = exactly one char
$equation -like "12`*4"       # `* = literal * character
</code></pre>
<h4>Character Ranges and Sets</h4>
<pre><code class="language-powershell">$word -like "[a-l]ook"        # [a-l] = range a through l
$word -like "[bc]ook"         # [bc] = specific chars b or c
</code></pre>
<h3>Regular Expressions with -match</h3>
<pre><code class="language-powershell">'book' -match 'oo'            # True - 'oo' found in 'book'
'email@domain.com' -match '\w+@\w+\.\w+'  # Email pattern
# Note: populates $Matches variable with results
</code></pre>
<h3>Collection Operations</h3>
<pre><code class="language-powershell">$fruits = @("apple", "banana", "orange")
$fruits -contains "apple"     # True - collection contains value
"apple" -in $fruits          # True - value in collection
</code></pre>
<hr>
<h2>Arrays</h2>
<h3>Array Initialization</h3>
<pre><code class="language-powershell">$myArray = @()                           # Empty array
$fruits = @("apple", "banana", "orange") # Array with values
$numbers = @(1, 2, 3)                   # Multi-element array
</code></pre>
<h3>Array Properties and Methods</h3>
<pre><code class="language-powershell">$fruits = @("apple", "banana", "orange")
$fruits.Count                 # Returns 3
$fruits.Length               # Same as .Count
if ($myArray.Count -eq 0) { "Array is empty" }
</code></pre>
<h3>Array Access</h3>
<pre><code class="language-powershell">$fruits = @("apple", "banana", "orange", "grape")
$fruits[0]          # "apple" - first element
$fruits[-1]         # "grape" - last element
$fruits[1..3]       # Range: "banana", "orange", "grape"
$fruits[0,2]        # Specific indices: "apple", "orange"
</code></pre>
<h3>Array Operations</h3>
<pre><code class="language-powershell">$fruits = @("apple", "banana", "orange")
$fruits -join ", "           # "apple, banana, orange"
$fruits -contains "apple"    # True (case-insensitive)
"apple" -in $fruits         # True (reverse syntax)
$fruits -ccontains "APPLE"  # False (case-sensitive with 'c')
</code></pre>
<h3>Array Updates</h3>
<pre><code class="language-powershell">$fruits = @("apple", "banana", "orange")
$fruits[1] = "mango"         # Update element: "banana" → "mango"
$fruits += "grape"           # Add element (creates new array)
$fruits = $fruits | Where-Object { $_ -ne "apple" }  # Remove element
</code></pre>
<h3>Custom Objects</h3>
<pre><code class="language-powershell">$person = [pscustomobject]@{
    Name = "John Doe"; Age = 30; City = "New York"
}
$person.Name                 # "John Doe"

# Array of objects
$employees = @(
    [pscustomobject]@{ Name="Alice"; Dept="IT" },
    [pscustomobject]@{ Name="Bob"; Dept="HR" }
)
</code></pre>
<hr>
<h2>Functions</h2>
<h3>Function Definition</h3>
<pre><code class="language-powershell"># Basic function
function Write-Welcome {
    Write-Host "Welcome to PowerShell!"
}

# Function with parameters
function Get-UserInfo($Username, $Domain = "local") {
    Write-Host "User: $Username in domain: $Domain"
    return $Username  # Optional return
}
</code></pre>
<h3>Function Calls</h3>
<pre><code class="language-powershell">Write-Welcome                              # Simple call
Get-UserInfo "john.doe" "company.com"      # Positional parameters
Get-UserInfo -Username "john" -Domain "corp"  # Named parameters
$result = Add-Numbers 5 3                 # Store result
</code></pre>
<h3>Dot Sourcing (Script Importing)</h3>
<pre><code class="language-powershell">. .\MyFunctions.ps1             # Load from current directory
. "C:\Scripts\Utilities.ps1"    # Load from full path

# After dot sourcing, functions become available
. .\UserFunctions.ps1           
$userData = Get-UserData "alice" # Use imported function
</code></pre>
<hr>
<h2>Quick Reference</h2>
<h3>Comparison Operators</h3>

Operator | Description | Example
-- | -- | --
-eq | Equal to | $a -eq $b
-ne | Not equal to | $a -ne $b
-gt | Greater than | $a -gt $b
-lt | Less than | $a -lt $b
-ge | Greater than or equal | $a -ge $b
-le | Less than or equal | $a -le $b


<hr>
<h2>Related Topics</h2>
<ul>
<li>Functions and Event Logs (Assignment)</li>
<li>Advanced PowerShell Scripting</li>
<li>Error Handling in PowerShell</li>
</ul>
<blockquote>
<p><strong>Note:</strong> This wiki page covers fundamental PowerShell concepts for CSI-230/SYS-320. For advanced topics, see the <a href="https://claude.ai/chat/Advanced-PowerShell">Advanced PowerShell</a> wiki page.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># PowerShell Flow Control

**Course:** CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting

## Table of Contents
- [[If/Else and Switch Statements](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#ifelse-and-switch-statements)](#ifelse-and-switch-statements)
- [[Arrays](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#arrays)](#arrays) 
- [[Functions](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#functions)](#functions)
- [[Quick Reference](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#quick-reference)](#quick-reference)

---

## If/Else and Switch Statements

### Basic If/Else Syntax
```powershell
if($age -gt 18) {
   # Executes if condition is true
}
elseif ($age -eq 18) {
   # Executes if first is false and this is true
}
else {
   # Executes if all conditions are false
}
```

### Comparison Operators
```powershell
# PowerShell uses different operators than most languages
-eq  # equal: $name -eq "John"
-ne  # not equal: $status -ne "Active" 
-gt  # greater than: $score -gt 85
-lt  # less than: $age -lt 21
-ge  # greater than or equal: $grade -ge 90
-le  # less than or equal: $attempts -le 3
```

### String Comparisons with -like

#### Wildcard Characters
```powershell
# Used with -like operator for pattern matching
$filename -like "*.txt"       # * = zero or more chars
$code -like "A?C"             # ? = exactly one char
$equation -like "12`*4"       # `* = literal * character
```

#### Character Ranges and Sets
```powershell
$word -like "[a-l]ook"        # [a-l] = range a through l
$word -like "[bc]ook"         # [bc] = specific chars b or c
```

### Regular Expressions with -match
```powershell
'book' -match 'oo'            # True - 'oo' found in 'book'
'email@domain.com' -match '\w+@\w+\.\w+'  # Email pattern
# Note: populates $Matches variable with results
```

### Collection Operations
```powershell
$fruits = @("apple", "banana", "orange")
$fruits -contains "apple"     # True - collection contains value
"apple" -in $fruits          # True - value in collection
```

---

## Arrays

### Array Initialization
```powershell
$myArray = @()                           # Empty array
$fruits = @("apple", "banana", "orange") # Array with values
$numbers = @(1, 2, 3)                   # Multi-element array
```

### Array Properties and Methods
```powershell
$fruits = @("apple", "banana", "orange")
$fruits.Count                 # Returns 3
$fruits.Length               # Same as .Count
if ($myArray.Count -eq 0) { "Array is empty" }
```

### Array Access
```powershell
$fruits = @("apple", "banana", "orange", "grape")
$fruits[0]          # "apple" - first element
$fruits[-1]         # "grape" - last element
$fruits[1..3]       # Range: "banana", "orange", "grape"
$fruits[0,2]        # Specific indices: "apple", "orange"
```

### Array Operations
```powershell
$fruits = @("apple", "banana", "orange")
$fruits -join ", "           # "apple, banana, orange"
$fruits -contains "apple"    # True (case-insensitive)
"apple" -in $fruits         # True (reverse syntax)
$fruits -ccontains "APPLE"  # False (case-sensitive with 'c')
```

### Array Updates
```powershell
$fruits = @("apple", "banana", "orange")
$fruits[1] = "mango"         # Update element: "banana" → "mango"
$fruits += "grape"           # Add element (creates new array)
$fruits = $fruits | Where-Object { $_ -ne "apple" }  # Remove element
```

### Custom Objects
```powershell
$person = [pscustomobject]@{
    Name = "John Doe"; Age = 30; City = "New York"
}
$person.Name                 # "John Doe"

# Array of objects
$employees = @(
    [pscustomobject]@{ Name="Alice"; Dept="IT" },
    [pscustomobject]@{ Name="Bob"; Dept="HR" }
)
```

---

## Functions

### Function Definition
```powershell
# Basic function
function Write-Welcome {
    Write-Host "Welcome to PowerShell!"
}

# Function with parameters
function Get-UserInfo($Username, $Domain = "local") {
    Write-Host "User: $Username in domain: $Domain"
    return $Username  # Optional return
}
```

### Function Calls
```powershell
Write-Welcome                              # Simple call
Get-UserInfo "john.doe" "company.com"      # Positional parameters
Get-UserInfo -Username "john" -Domain "corp"  # Named parameters
$result = Add-Numbers 5 3                 # Store result
```

### Dot Sourcing (Script Importing)
```powershell
. .\MyFunctions.ps1             # Load from current directory
. "C:\Scripts\Utilities.ps1"    # Load from full path

# After dot sourcing, functions become available
. .\UserFunctions.ps1           
$userData = Get-UserData "alice" # Use imported function
```

---

## Quick Reference

### Comparison Operators
| Operator | Description | Example |
|----------|-------------|---------|
| `-eq` | Equal to | `$a -eq $b` |
| `-ne` | Not equal to | `$a -ne $b` |
| `-gt` | Greater than | `$a -gt $b` |
| `-lt` | Less than | `$a -lt $b` |
| `-ge` | Greater than or equal | `$a -ge $b` |
| `-le` | Less than or equal | `$a -le $b` |

### Wildcard Characters
| Character | Description | Example |
|-----------|-------------|---------|
| `*` | Zero or more characters | `a*` matches "apple" |
| `?` | Single character | `?n` matches "an" |
| `[a-z]` | Character range | `[a-l]ook` matches "book" |
| `[abc]` | Specific characters | `[bc]ook` matches "cook" |

### Array Operations
| Operation | Description | Example |
|-----------|-------------|---------|
| `-join` | Join elements | `$array -join ","` |
| `-contains` | Check if contains value | `$array -contains "value"` |
| `-in` | Check if value in array | `"value" -in $array` |

---

## Related Topics
- Functions and Event Logs (Assignment)
- [Advanced PowerShell](https://claude.ai/chat/Advanced-PowerShell) Scripting
- Error Handling in PowerShell

> **Note:** This wiki page covers fundamental PowerShell concepts for CSI-230/SYS-320. For advanced topics, see the [Advanced PowerShell](Advanced-PowerShell) wiki page.