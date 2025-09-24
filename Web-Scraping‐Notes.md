<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PowerShell Programming Guide</h1>
<p><strong>Course:</strong> CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting</p>
<h2>Course Overview</h2>
<p><strong>Objective:</strong> Automate systems administration using PowerShell and Bash scripting.</p>
<p><strong>Focus:</strong> Process monitoring, connectivity testing, cross-platform automation, and web scraping.</p>
<h3>Why PowerShell?</h3>
<p>PowerShell combines the power of a command-line interface with scripting capabilities and configuration management. Key features include:</p>
<ul>
<li><strong>Cross-platform compatibility</strong> (Windows, Linux, macOS)</li>
<li><strong>Object-oriented</strong> approach (not just text)</li>
<li><strong>Extensive cmdlet library</strong></li>
<li><strong>Integration with .NET framework</strong></li>
</ul>
<hr>
<h2>Getting Started</h2>
<h3>PowerShell vs Traditional Shells</h3>

Feature | Bash | PowerShell
-- | -- | --
Data Type | Text-based | Object-based
File Listing | ls | Get-ChildItem / dir
Clear Screen | clear | Clear-Host / cls
Variables | name="John" | $name = "John"
File Extension | .sh | .ps1


<hr>
<h2>Additional Resources</h2>
<h3>Help System</h3>
<pre><code class="language-powershell"># Get help for any cmdlet
Get-Help Get-Process
Get-Help Get-Process -Examples
Get-Help Get-Process -Full
Get-Help Get-Process -Online

# Find commands
Get-Command *process*
Get-Command -Verb Get
Get-Command -Noun Service
</code></pre>
<h3>Best Practices</h3>
<ol>
<li><strong>Use approved verbs</strong>: <code>Get-ApprovedVerb</code> shows standard verbs</li>
<li><strong>Error handling</strong>: Use <code>try/catch</code> and <code>-ErrorAction</code> parameter</li>
<li><strong>Parameter validation</strong>: Use <code>[Parameter()]</code> attributes</li>
<li><strong>Comments</strong>: Document your scripts with <code>#</code> comments</li>
<li><strong>Testing</strong>: Test scripts in safe environments first</li>
</ol>
<h3>Advanced Topics to Explore</h3>
<ul>
<li><strong>PowerShell Modules</strong>: Creating and importing custom modules</li>
<li><strong>Remote Management</strong>: Using <code>Invoke-Command</code> for remote systems</li>
<li><strong>Scheduled Tasks</strong>: Automating script execution</li>
<li><strong>REST APIs</strong>: Using <code>Invoke-RestMethod</code> for web services</li>
<li><strong>Error Handling</strong>: Robust error management techniques</li>
<li><strong>Performance</strong>: Optimizing scripts for large data sets</li>
</ul>
<hr>
<h2>Related Course Topics</h2>
<ul>
<li><strong>Functions and Event Logs Assignment</strong></li>
<li><strong>Cross-Platform Automation</strong></li>
<li><strong>Advanced Scripting Techniques</strong></li>
<li><strong>System Monitoring and Alerting</strong></li>
</ul>
<blockquote>
<p><strong>Note:</strong> This guide covers fundamental PowerShell concepts for CSI-230/SYS-320. Continue practicing with real-world scenarios to build expertise.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># PowerShell Programming Guide

**Course:** CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting

## Table of Contents

- [[Course Overview](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#course-overview)](#course-overview)
- [[Getting Started](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#getting-started)](#getting-started)
- [[Flow Control](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#flow-control)](#flow-control)
- [[Arrays](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#arrays)](#arrays)
- [[Functions](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#functions)](#functions)
- [[Cmdlets and Object Management](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#cmdlets-and-object-management)](#cmdlets-and-object-management)
- [[Web Scraping](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#web-scraping)](#web-scraping)
- [[Quick Reference](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#quick-reference)](#quick-reference)
- [[Additional Resources](https://claude.ai/chat/0f3f0cd7-fa5d-4992-873e-bdc34516093b#additional-resources)](#additional-resources)

---

## Course Overview

**Objective:** Automate systems administration using PowerShell and Bash scripting.

**Focus:** Process monitoring, connectivity testing, cross-platform automation, and web scraping.

### Why PowerShell?

PowerShell combines the power of a command-line interface with scripting capabilities and configuration management. Key features include:

- **Cross-platform compatibility** (Windows, Linux, macOS)
- **Object-oriented** approach (not just text)
- **Extensive cmdlet library**
- **Integration with .NET framework**

---

## Getting Started

### PowerShell vs Traditional Shells

| Feature | Bash | PowerShell |
|---------|------|------------|
| **Data Type** | Text-based | Object-based |
| **File Listing** | `ls` | `Get-ChildItem` / `dir` |
| **Clear Screen** | `clear` | `Clear-Host` / `cls` |
| **Variables** | `name="John"` | `$name = "John"` |
| **File Extension** | `.sh` | `.ps1` |

### Basic Commands

```powershell
# Navigation and file operations
Get-ChildItem                 # List files (same as 'dir')
Set-Location C:\Scripts       # Change directory (same as 'cd')
Get-Location                  # Current directory (same as 'pwd')
Clear-Host                    # Clear screen (same as 'cls')

# System information
$env:USERNAME                 # Current user
Get-Process                   # Running processes
Get-Service                   # System services
```

### Variables

```powershell
$name = "John"               # String
$age = 25                    # Number
$services = Get-Service      # Object collection
$isActive = $true           # Boolean

# Display variables
Write-Host "Name: $name, Age: $age"
"User $name is $age years old"  # String interpolation
```

### Execution Policies

Control script execution for security:

```powershell
Get-ExecutionPolicy                    # Check current policy
Set-ExecutionPolicy RemoteSigned       # Set policy (admin required)
Set-ExecutionPolicy Bypass -Scope CurrentUser  # For current user only
```

**Policy Types:**
- `AllSigned` - All scripts must be signed (highest security)
- `RemoteSigned` - Remote scripts signed, local can run (recommended)
- `Restricted` - No scripts allowed (default)
- `Bypass` - No restrictions (lowest security)

---

## Flow Control

### If/Else Statements

```powershell
$age = 25

if ($age -gt 18) {
    Write-Host "Adult"
}
elseif ($age -eq 18) {
    Write-Host "Just turned adult"
}
else {
    Write-Host "Minor"
}
```

### Comparison Operators

PowerShell uses unique comparison operators:

```powershell
# Numeric and string comparisons
-eq    # Equal: $name -eq "John"
-ne    # Not equal: $status -ne "Active"
-gt    # Greater than: $score -gt 85
-lt    # Less than: $age -lt 21
-ge    # Greater than or equal: $grade -ge 90
-le    # Less than or equal: $attempts -le 3

# String pattern matching
-like    # Wildcard matching: $filename -like "*.txt"
-notlike # Wildcard not matching
-match   # Regular expression: $email -match '\w+@\w+\.\w+'
-notmatch # Regular expression not matching

# Collection operations
-contains  # Collection contains value: $fruits -contains "apple"
-in       # Value in collection: "apple" -in $fruits
```

### Pattern Matching with -like

```powershell
# Wildcard characters
$filename -like "*.txt"        # * = zero or more characters
$code -like "A?C"              # ? = exactly one character
$equation -like "12`*4"        # `* = literal asterisk

# Character ranges and sets
$word -like "[a-l]ook"         # [a-l] = range a through l
$word -like "[bc]ook"          # [bc] = specific characters b or c
```

### Switch Statements

```powershell
$day = "Monday"

switch ($day) {
    "Monday"    { "Start of work week" }
    "Friday"    { "TGIF!" }
    "Saturday"  { "Weekend!" }
    "Sunday"    { "Weekend!" }
    default     { "Regular day" }
}

# Multiple conditions
switch ($number) {
    {$_ -lt 0}  { "Negative" }
    0           { "Zero" }
    {$_ -gt 0}  { "Positive" }
}
```

---

## Arrays

### Array Creation and Initialization

```powershell
# Different ways to create arrays
$empty = @()                           # Empty array
$fruits = @("apple", "banana", "orange") # Array with values
$numbers = 1,2,3,4,5                   # Shorthand syntax
$mixed = @("text", 123, $true)         # Mixed data types
$range = 1..10                         # Range operator
```

### Array Properties and Access

```powershell
$fruits = @("apple", "banana", "orange", "grape")

# Properties
$fruits.Count                 # Returns 4
$fruits.Length               # Same as Count

# Accessing elements
$fruits[0]                   # "apple" - first element
$fruits[-1]                  # "grape" - last element
$fruits[1..3]               # Range: "banana", "orange", "grape"
$fruits[0,2]                # Specific indices: "apple", "orange"
```

### Array Operations

```powershell
$fruits = @("apple", "banana", "orange")

# Join elements
$fruits -join ", "           # "apple, banana, orange"
$fruits -join "|"           # "apple|banana|orange"

# Check contents
$fruits -contains "apple"    # True (case-insensitive)
"apple" -in $fruits         # True (reverse syntax)
$fruits -ccontains "APPLE"  # False (case-sensitive)

# Modify arrays
$fruits[1] = "mango"         # Update: "banana" → "mango"
$fruits += "grape"           # Add element (creates new array)
$fruits = $fruits | Where-Object { $_ -ne "apple" }  # Remove element
```

### Working with Objects in Arrays

```powershell
# Array of custom objects
$employees = @(
    [PSCustomObject]@{ Name="Alice"; Department="IT"; Salary=70000 },
    [PSCustomObject]@{ Name="Bob"; Department="HR"; Salary=65000 },
    [PSCustomObject]@{ Name="Charlie"; Department="IT"; Salary=75000 }
)

# Access object properties
$employees[0].Name           # "Alice"
$employees | Where-Object Department -eq "IT"  # IT employees only
$employees | Select-Object Name, Salary        # Specific properties
```

---

## Functions

### Basic Function Syntax

```powershell
# Simple function
function Write-Welcome {
    Write-Host "Welcome to PowerShell!"
}

# Function with parameters
function Get-UserInfo {
    param(
        [string]$Username,
        [string]$Domain = "local"  # Default value
    )
    
    Write-Host "User: $Username in domain: $Domain"
    return "$Username@$Domain"
}

# Advanced function with parameter validation
function Add-Numbers {
    param(
        [Parameter(Mandatory=$true)]
        [int]$FirstNumber,
        
        [Parameter(Mandatory=$true)]
        [int]$SecondNumber
    )
    
    return $FirstNumber + $SecondNumber
}
```

### Function Calls

```powershell
# Different ways to call functions
Write-Welcome                                    # Simple call
Get-UserInfo "john.doe" "company.com"           # Positional parameters
Get-UserInfo -Username "john" -Domain "corp"    # Named parameters

# Store results
$result = Add-Numbers -FirstNumber 5 -SecondNumber 3
$userInfo = Get-UserInfo -Username "alice"
```

### Script Loading and Dot Sourcing

```powershell
# Load functions from external scripts
. .\MyFunctions.ps1             # Load from current directory
. "C:\Scripts\Utilities.ps1"    # Load from full path

# After dot sourcing, functions become available globally
. .\UserFunctions.ps1           
$userData = Get-UserData "alice"  # Use imported function
```

---

## Cmdlets and Object Management

### Understanding PowerShell Objects

PowerShell cmdlets return .NET objects, not just text:

```powershell
# Get detailed information about objects
Get-Process | Get-Member              # Show all properties and methods
Get-Service | Get-Member -MemberType Property  # Properties only
```

### Working with Properties

```powershell
# Select specific properties
Get-Process | Select-Object ProcessName, Id, CPU
Get-Service | Select-Object Name, Status, StartType

# Select all properties
Get-Process | Select-Object *

# Create custom properties
Get-Process | Select-Object ProcessName, @{
    Name="Status"
    Expression={if($_.Responding) {"Running"} else {"Not Responding"}}
}
```

### Filtering with Where-Object

```powershell
# Filter using script blocks
Get-Process | Where-Object { $_.CPU -gt 100 }
Get-Service | Where-Object { $_.Status -eq "Running" }

# Simplified comparison syntax
Get-Process | Where-Object ProcessName -eq "notepad"
Get-Service | Where-Object Status -eq "Stopped"
Get-EventLog -LogName System -Newest 100 | Where-Object EntryType -eq "Error"

# Multiple conditions
Get-Process | Where-Object { $_.CPU -gt 50 -and $_.ProcessName -like "*svc*" }
```

### Working with Methods

```powershell
# Object methods perform actions
$notepad = Get-Process notepad -ErrorAction SilentlyContinue
if ($notepad) {
    $notepad.Kill()              # Terminate process
}

# String methods
$text = "PowerShell Scripting"
$text.ToUpper()                  # "POWERSHELL SCRIPTING"
$text.Replace("Shell", "House")  # "PowerHouse Scripting"
$text.Split(" ")                 # ["PowerShell", "Scripting"]

# Array methods
$processes = Get-Process
$processes.Count                 # Number of processes
```

### Pipeline Processing

```powershell
# Chain commands together
Get-EventLog -LogName System -Newest 1000 |
    Where-Object EntryType -eq "Error" |
    Select-Object TimeGenerated, Source, Message |
    Sort-Object TimeGenerated -Descending |
    Export-Csv -Path "SystemErrors.csv" -NoTypeInformation

# Process each object individually
Get-Service | ForEach-Object {
    if ($_.Status -eq "Stopped") {
        Write-Warning "$($_.Name) service is stopped"
    }
}
```

---

## Web Scraping

### Method 1: Invoke-WebRequest (Static Content)

Use `Invoke-WebRequest` for static web pages:

```powershell
# Basic web request
$response = Invoke-WebRequest -Uri "https://example.com"
$response.Content           # Raw HTML content
$response.StatusCode        # HTTP status (200 = OK)
$response.Links             # All links on the page

# Scraping links
$webpage = Invoke-WebRequest -Uri "https://news.website.com"
$links = $webpage.Links | Where-Object href -like "*/article/*"

foreach ($link in $links) {
    Write-Host "Title: $($link.innerText)"
    Write-Host "URL: $($link.href)"
    Write-Host "---"
}
```

### HTML DOM Properties

When scraping, you can access various HTML element properties:

```powershell
# Common properties for web elements
$element.innerText    # Visible text content
$element.innerHTML    # HTML content inside element
$element.outerHTML    # Entire element including tags
$element.href         # Link URL (for anchor tags)
$element.tagName      # HTML tag name
$element.className    # CSS class name
```

### Method 2: COM Objects (Dynamic Content)

For dynamic/JavaScript-heavy pages, use Internet Explorer COM object:

```powershell
# Create IE COM object
$ie = New-Object -ComObject InternetExplorer.Application
$ie.Visible = $false    # Run in background
$ie.Navigate("https://dynamic-website.com")

# Wait for page to load
while ($ie.Busy -or $ie.ReadyState -ne 4) {
    Start-Sleep -Milliseconds 500
}

# Access DOM elements
$document = $ie.Document
$tables = $document.getElementsByTagName("table")

# Extract table data
foreach ($table in $tables) {
    $rows = $table.getElementsByTagName("tr")
    
    foreach ($row in $rows) {
        $cells = $row.getElementsByTagName("td")
        $rowData = @()
        
        foreach ($cell in $cells) {
            $rowData += $cell.innerText
        }
        
        Write-Host ($rowData -join " | ")
    }
}

# Interact with page elements
$dropdown = $document.getElementById("locationSelect")
$dropdown.value = "Building-A"
$dropdown.fireEvent("onchange")  # Trigger JavaScript

# Clean up
$ie.Quit()
```

### Advanced Web Scraping Example

```powershell
function Get-CourseSchedule {
    param(
        [string]$Building,
        [string]$Day
    )
    
    $ie = New-Object -ComObject InternetExplorer.Application
    $ie.Visible = $false
    $ie.Navigate("https://schedule.university.edu")
    
    # Wait for load
    while ($ie.Busy) { Start-Sleep -Milliseconds 100 }
    
    # Select building
    $buildingSelect = $ie.Document.getElementById("building")
    $buildingSelect.value = $Building
    $buildingSelect.fireEvent("onchange")
    
    Start-Sleep -Seconds 2  # Wait for JavaScript
    
    # Get course data
    $courseTable = $ie.Document.getElementById("courseTable")
    $courses = @()
    
    foreach ($row in $courseTable.getElementsByTagName("tr")) {
        $cells = $row.getElementsByTagName("td")
        if ($cells.Count -ge 4) {
            $courses += [PSCustomObject]@{
                Course = $cells[0].innerText
                Time = $cells[1].innerText
                Room = $cells[2].innerText
                Day = $cells[3].innerText
            }
        }
    }
    
    $ie.Quit()
    return $courses | Where-Object Day -eq $Day
}

# Usage
$wednesdayClasses = Get-CourseSchedule -Building "Foster" -Day "Wednesday"
$wednesdayClasses | Format-Table -AutoSize
```

---

## Quick Reference

### Essential Cmdlets

| Category | Cmdlet | Description |
|----------|---------|-------------|
| **Files** | `Get-ChildItem` | List files/folders |
| | `Copy-Item` | Copy files |
| | `Move-Item` | Move/rename files |
| | `Remove-Item` | Delete files |
| **Processes** | `Get-Process` | List running processes |
| | `Stop-Process` | Kill a process |
| | `Start-Process` | Launch a program |
| **Services** | `Get-Service` | List system services |
| | `Start-Service` | Start a service |
| | `Stop-Service` | Stop a service |
| **Objects** | `Get-Member` | Show object properties/methods |
| | `Select-Object` | Choose specific properties |
| | `Where-Object` | Filter objects |
| | `ForEach-Object` | Process each object |

### Comparison Operators Quick Reference

| Operator | Description | Example |
|----------|-------------|---------|
| `-eq` | Equal | `$a -eq "test"` |
| `-ne` | Not equal | `$a -ne "test"` |
| `-gt` | Greater than | `$num -gt 10` |
| `-lt` | Less than | `$num -lt 100` |
| `-ge` | Greater/equal | `$score -ge 90` |
| `-le` | Less/equal | `$age -le 65` |
| `-like` | Wildcard match | `$file -like "*.txt"` |
| `-match` | Regex match | `$email -match ".*@.*"` |
| `-contains` | Collection contains | `$array -contains "item"` |
| `-in` | Item in collection | `"item" -in $array` |

### Wildcard Characters

| Character | Description | Example |
|-----------|-------------|---------|
| `*` | Zero or more chars | `*.log` matches any .log file |
| `?` | Exactly one char | `file?.txt` matches file1.txt |
| `[a-z]` | Character range | `[a-m]*.txt` |
| `[abc]` | Specific chars | `[123]*.log` |

### Common Variables

| Variable | Description |
|----------|-------------|
| `$_` | Current pipeline object |
| `$PSItem` | Same as `$_` |
| `$env:USERNAME` | Current user |
| `$env:COMPUTERNAME` | Computer name |
| `$PWD` | Current directory |
| `$HOME` | User home directory |

---

## Additional Resources

### Help System

```powershell
# Get help for any cmdlet
Get-Help Get-Process
Get-Help Get-Process -Examples
Get-Help Get-Process -Full
Get-Help Get-Process -Online

# Find commands
Get-Command *process*
Get-Command -Verb Get
Get-Command -Noun Service
```

### Best Practices

1. **Use approved verbs**: `Get-ApprovedVerb` shows standard verbs
2. **Error handling**: Use `try/catch` and `-ErrorAction` parameter
3. **Parameter validation**: Use `[Parameter()]` attributes
4. **Comments**: Document your scripts with `#` comments
5. **Testing**: Test scripts in safe environments first

### Advanced Topics to Explore

- **PowerShell Modules**: Creating and importing custom modules
- **Remote Management**: Using `Invoke-Command` for remote systems  
- **Scheduled Tasks**: Automating script execution
- **REST APIs**: Using `Invoke-RestMethod` for web services
- **Error Handling**: Robust error management techniques
- **Performance**: Optimizing scripts for large data sets

---

## Related Course Topics

- **Functions and Event Logs Assignment**
- **Cross-Platform Automation** 
- **Advanced Scripting Techniques**
- **System Monitoring and Alerting**

> **Note:** This guide covers fundamental PowerShell concepts for CSI-230/SYS-320. Continue practicing with real-world scenarios to build expertise.