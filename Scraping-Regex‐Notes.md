<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PowerShell Programming Guide</h1>
<p><strong>Course:</strong> CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting</p>
<h2>Getting Started</h2>
<h3>Basic Commands</h3>
<pre><code class="language-powershell">Get-ChildItem           # List files (dir)
Set-Location C:\path    # Change directory (cd)
Clear-Host              # Clear screen (cls)
Get-Process             # Running processes
Get-Service             # System services
</code></pre>
<h3>Variables</h3>
<pre><code class="language-powershell">$name = "John"          # String
$age = 25              # Number
$isActive = $true      # Boolean

Write-Host "Name: $name, Age: $age"
</code></pre>
<h3>Execution Policy</h3>
<pre><code class="language-powershell">Get-ExecutionPolicy                   # Check current policy
Set-ExecutionPolicy RemoteSigned      # Allow local scripts
</code></pre>
<hr>
<h2>Flow Control</h2>
<h3>If/Else Statements</h3>
<pre><code class="language-powershell">if ($age -gt 18) {
    Write-Host "Adult"
} else {
    Write-Host "Minor"
}
</code></pre>
<h3>Comparison Operators</h3>
<pre><code class="language-powershell">-eq     # Equal: $name -eq "John"
-ne     # Not equal: $status -ne "Active"
-gt     # Greater than: $age -gt 18
-lt     # Less than: $score -lt 100
-like   # Wildcard: $file -like "*.txt"
-match  # Regex: $email -match "\w+@\w+"
</code></pre>
<h3>Switch Statements</h3>
<pre><code class="language-powershell">switch ($day) {
    "Monday"  { "Work day" }
    "Friday"  { "TGIF!" }
    default   { "Regular day" }
}
</code></pre>
<hr>
<h2>Arrays</h2>
<h3>Creating Arrays</h3>
<pre><code class="language-powershell">$empty = @()                        # Empty array
$fruits = @("apple", "banana")      # Array with values
$numbers = 1,2,3,4,5               # Shorthand
</code></pre>
<h3>Array Operations</h3>
<pre><code class="language-powershell">$fruits = @("apple", "banana", "orange")

$fruits[0]              # First element: "apple"
$fruits[-1]             # Last element: "orange"
$fruits.Count           # Number of elements: 3

$fruits -join ", "      # Join: "apple, banana, orange"
$fruits -contains "apple"  # Check if contains: True
$fruits += "grape"      # Add element
</code></pre>
<hr>
<h2>Functions</h2>
<h3>Basic Function</h3>
<pre><code class="language-powershell">function Get-UserInfo {
    param($Username, $Domain = "local")
    
    Write-Host "User: $Username@$Domain"
    return "$Username@$Domain"
}

# Call function
Get-UserInfo -Username "john" -Domain "company"
</code></pre>
<h3>Loading Scripts</h3>
<pre><code class="language-powershell">. .\MyFunctions.ps1     # Load functions from file
</code></pre>
<hr>
<h2>Objects and Cmdlets</h2>
<h3>Working with Objects</h3>
<pre><code class="language-powershell"># Get object information
Get-Process | Get-Member           # Show properties/methods
Get-Process | Select-Object Name, CPU  # Select specific properties

# Filter objects
Get-Process | Where-Object CPU -gt 100
Get-Service | Where-Object Status -eq "Running"
</code></pre>
<h3>Pipeline Operations</h3>
<pre><code class="language-powershell">Get-EventLog System -Newest 100 |
    Where-Object EntryType -eq "Error" |
    Select-Object TimeGenerated, Message |
    Export-Csv "errors.csv"
</code></pre>
<hr>
<h2>Regular Expressions</h2>
<h3>Basic Regex</h3>
<pre><code class="language-powershell"># -match uses regex, -like uses wildcards
"PowerShell" -match "Power"     # True - contains "Power"
"PowerShell" -like "Power*"     # True - starts with "Power"
</code></pre>
<h3>Common Patterns</h3>
<pre><code class="language-powershell">\d      # Any digit (0-9)
\w      # Word character (letters, numbers, _)
\s      # Whitespace (space, tab, newline)
.       # Any character
^       # Start of string
$       # End of string
</code></pre>
<h3>Quantifiers</h3>
<pre><code class="language-powershell">*       # Zero or more: "go*" matches "g", "go", "gooo"
+       # One or more: "go+" matches "go", "gooo"
?       # Zero or one: "colou?r" matches "color", "colour"
{3}     # Exactly 3: "\d{3}" matches "123"
{2,4}   # Between 2-4: "\d{2,4}" matches "12", "123", "1234"
</code></pre>
<h3>Practical Examples</h3>
<pre><code class="language-powershell"># Email validation
$email = "user@domain.com"
$email -match "^\w+@\w+\.\w+$"     # True

# Extract numbers
$text = "Price: $25.99"
$text -match "\$(\d+)\.(\d+)"      # True
$Matches[1]  # "25"
$Matches[2]  # "99"
</code></pre>
<hr>
<h2>Web Scraping</h2>
<h3>Static Content (Invoke-WebRequest)</h3>
<pre><code class="language-powershell">$response = Invoke-WebRequest "https://example.com"
$response.Links                    # All links on page
$response.Content                  # Raw HTML

# Filter links
$newsLinks = $response.Links | Where-Object href -like "*/news/*"
</code></pre>
<h3>Dynamic Content (COM Object)</h3>
<pre><code class="language-powershell"># Create Internet Explorer object
$ie = New-Object -ComObject InternetExplorer.Application
$ie.Visible = $false
$ie.Navigate("https://dynamic-site.com")

# Wait for page load
while ($ie.Busy) { Start-Sleep -Milliseconds 100 }

# Access page elements
$document = $ie.Document
$tables = $document.getElementsByTagName("table")

# Clean up
$ie.Quit()
</code></pre>
<hr>
<h2>Quick Reference</h2>
<h3>Essential Cmdlets</h3>

Cmdlet | Purpose
-- | --
Get-ChildItem | List files
Get-Process | Running processes
Get-Service | System services
Get-Member | Object properties
Select-Object | Choose properties
Where-Object | Filter objects


<hr>
<h2>Best Practices</h2>
<ol>
<li><strong>Use approved verbs</strong>: <code>Get-</code>, <code>Set-</code>, <code>New-</code>, <code>Remove-</code></li>
<li><strong>Parameter validation</strong>: Use <code>[Parameter(Mandatory=$true)]</code></li>
<li><strong>Error handling</strong>: Use <code>-ErrorAction SilentlyContinue</code></li>
<li><strong>Comments</strong>: Document your code with <code>#</code></li>
<li><strong>Testing</strong>: Test in safe environments first</li>
</ol>
<h2>Help System</h2>
<pre><code class="language-powershell">Get-Help Get-Process              # Get cmdlet help
Get-Help Get-Process -Examples    # Show examples
Get-Command *process*             # Find commands
</code></pre>
<hr>
<p><em>This guide covers fundamental PowerShell concepts for CSI-230/SYS-320. Practice with real examples to build expertise.</em></p></body></html><!--EndFragment-->
</body>
</html># PowerShell Programming Guide

**Course:** CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting

## Table of Contents

- [[Getting Started](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#getting-started)](#getting-started)
- [[Flow Control](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#flow-control)](#flow-control)
- [[Arrays](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#arrays)](#arrays)
- [[Functions](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#functions)](#functions)
- [[Objects and Cmdlets](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#objects-and-cmdlets)](#objects-and-cmdlets)
- [[Regular Expressions](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#regular-expressions)](#regular-expressions)
- [[Web Scraping](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#web-scraping)](#web-scraping)
- [[Quick Reference](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#quick-reference)](#quick-reference)

---

## Getting Started

### Basic Commands

```powershell
Get-ChildItem           # List files (dir)
Set-Location C:\path    # Change directory (cd)
Clear-Host              # Clear screen (cls)
Get-Process             # Running processes
Get-Service             # System services
```

### Variables

```powershell
$name = "John"          # String
$age = 25              # Number
$isActive = $true      # Boolean

Write-Host "Name: $name, Age: $age"
```

### Execution Policy

```powershell
Get-ExecutionPolicy                   # Check current policy
Set-ExecutionPolicy RemoteSigned      # Allow local scripts
```

---

## Flow Control

### If/Else Statements

```powershell
if ($age -gt 18) {
    Write-Host "Adult"
} else {
    Write-Host "Minor"
}
```

### Comparison Operators

```powershell
-eq     # Equal: $name -eq "John"
-ne     # Not equal: $status -ne "Active"
-gt     # Greater than: $age -gt 18
-lt     # Less than: $score -lt 100
-like   # Wildcard: $file -like "*.txt"
-match  # Regex: $email -match "\w+@\w+"
```

### Switch Statements

```powershell
switch ($day) {
    "Monday"  { "Work day" }
    "Friday"  { "TGIF!" }
    default   { "Regular day" }
}
```

---

## Arrays

### Creating Arrays

```powershell
$empty = @()                        # Empty array
$fruits = @("apple", "banana")      # Array with values
$numbers = 1,2,3,4,5               # Shorthand
```

### Array Operations

```powershell
$fruits = @("apple", "banana", "orange")

$fruits[0]              # First element: "apple"
$fruits[-1]             # Last element: "orange"
$fruits.Count           # Number of elements: 3

$fruits -join ", "      # Join: "apple, banana, orange"
$fruits -contains "apple"  # Check if contains: True
$fruits += "grape"      # Add element
```

---

## Functions

### Basic Function

```powershell
function Get-UserInfo {
    param($Username, $Domain = "local")
    
    Write-Host "User: $Username@$Domain"
    return "$Username@$Domain"
}

# Call function
Get-UserInfo -Username "john" -Domain "company"
```

### Loading Scripts

```powershell
. .\MyFunctions.ps1     # Load functions from file
```

---

## Objects and Cmdlets

### Working with Objects

```powershell
# Get object information
Get-Process | Get-Member           # Show properties/methods
Get-Process | Select-Object Name, CPU  # Select specific properties

# Filter objects
Get-Process | Where-Object CPU -gt 100
Get-Service | Where-Object Status -eq "Running"
```

### Pipeline Operations

```powershell
Get-EventLog System -Newest 100 |
    Where-Object EntryType -eq "Error" |
    Select-Object TimeGenerated, Message |
    Export-Csv "errors.csv"
```

---

## Regular Expressions

### Basic Regex

```powershell
# -match uses regex, -like uses wildcards
"PowerShell" -match "Power"     # True - contains "Power"
"PowerShell" -like "Power*"     # True - starts with "Power"
```

### Common Patterns

```powershell
\d      # Any digit (0-9)
\w      # Word character (letters, numbers, _)
\s      # Whitespace (space, tab, newline)
.       # Any character
^       # Start of string
$       # End of string
```

### Quantifiers

```powershell
*       # Zero or more: "go*" matches "g", "go", "gooo"
+       # One or more: "go+" matches "go", "gooo"
?       # Zero or one: "colou?r" matches "color", "colour"
{3}     # Exactly 3: "\d{3}" matches "123"
{2,4}   # Between 2-4: "\d{2,4}" matches "12", "123", "1234"
```

### Practical Examples

```powershell
# Email validation
$email = "user@domain.com"
$email -match "^\w+@\w+\.\w+$"     # True

# Extract numbers
$text = "Price: $25.99"
$text -match "\$(\d+)\.(\d+)"      # True
$Matches[1]  # "25"
$Matches[2]  # "99"
```

---

## Web Scraping

### Static Content (Invoke-WebRequest)

```powershell
$response = Invoke-WebRequest "https://example.com"
$response.Links                    # All links on page
$response.Content                  # Raw HTML

# Filter links
$newsLinks = $response.Links | Where-Object href -like "*/news/*"
```

### Dynamic Content (COM Object)

```powershell
# Create Internet Explorer object
$ie = New-Object -ComObject InternetExplorer.Application
$ie.Visible = $false
$ie.Navigate("https://dynamic-site.com")

# Wait for page load
while ($ie.Busy) { Start-Sleep -Milliseconds 100 }

# Access page elements
$document = $ie.Document
$tables = $document.getElementsByTagName("table")

# Clean up
$ie.Quit()
```

---

## Quick Reference

### Essential Cmdlets

| Cmdlet | Purpose |
|--------|---------|
| `Get-ChildItem` | List files |
| `Get-Process` | Running processes |
| `Get-Service` | System services |
| `Get-Member` | Object properties |
| `Select-Object` | Choose properties |
| `Where-Object` | Filter objects |

### Comparison Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `-eq` | Equal | `$a -eq "test"` |
| `-ne` | Not equal | `$a -ne "test"` |
| `-gt` | Greater than | `$num -gt 10` |
| `-lt` | Less than | `$num -lt 100` |
| `-like` | Wildcard match | `$file -like "*.txt"` |
| `-match` | Regex match | `$email -match "@"` |

### Regex Patterns

| Pattern | Matches | Example |
|---------|---------|---------|
| `\d` | Digits | `\d{3}` = 123 |
| `\w` | Word chars | `\w+` = hello |
| `\s` | Whitespace | `\s+` = spaces |
| `*` | Zero or more | `a*` = "", "aaa" |
| `+` | One or more | `a+` = "a", "aaa" |
| `?` | Zero or one | `a?` = "", "a" |

### Wildcard Characters

| Character | Description | Example |
|-----------|-------------|---------|
| `*` | Zero or more chars | `*.txt` |
| `?` | One character | `file?.txt` |
| `[abc]` | Specific chars | `[123].txt` |

### Common Variables

| Variable | Purpose |
|----------|---------|
| `$_` | Current pipeline object |
| `$env:USERNAME` | Current user |
| `$Matches` | Regex match results |

---

## Best Practices

1. **Use approved verbs**: `Get-`, `Set-`, `New-`, `Remove-`
2. **Parameter validation**: Use `[Parameter(Mandatory=$true)]`
3. **Error handling**: Use `-ErrorAction SilentlyContinue`
4. **Comments**: Document your code with `#`
5. **Testing**: Test in safe environments first

## Help System

```powershell
Get-Help Get-Process              # Get cmdlet help
Get-Help Get-Process -Examples    # Show examples
Get-Command *process*             # Find commands
```

---

*This guide covers fundamental PowerShell concepts for CSI-230/SYS-320. Practice with real examples to build expertise.*