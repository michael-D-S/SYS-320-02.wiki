<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Menu Loops and Credential Operations</h1>
<p><strong>Course:</strong> CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting</p>
<h2>Prompt Strings</h2>
<p>Create multi-line prompts using backtick (<code>`</code>) for special characters and line breaks.</p>
<pre><code class="language-powershell"># ` → PowerShell backtick character (escape character)
# `n is for New Line breaks in a string
# Assignment by addition operator += either
#   increments the value of a variable or appends 
#   the specified value to the existing value

$Prompt = "`n"
$Prompt += "Please choose your operation:`n"
$Prompt += "1 - Option 1`n"
$Prompt += "2 - Option 2`n"
$Prompt += "3 - Option 3`n"
$Prompt += "n - Exit`n"
</code></pre>
<hr>
<h2>While Loops</h2>
<p>Create menu-driven scripts with while loops.</p>
<pre><code class="language-powershell">$operation = $true      # Starting with true to enter the loop 

while($operation){
    Write-Host $Prompt | Out-String
    $choice = Read-Host

    # Good idea to start with exit condition
    if($choice -eq "n"){
        Write-Host "Goodbye" | Out-String
        exit                    # Either option
        $operation = $false     # Or this option
    }
    elseif($choice -eq 1){
        # Perform operation 1
    }
    elseif($choice -eq 2){
        # Perform operation 2
    }
}
</code></pre>
<hr>
<h2>Function Calls in Menus</h2>
<p>Menu loops can have great complexity. For modularity, reusability, and maintainability, it is recommended to have functions in a separate script file.</p>
<h3>Dot Sourcing Functions</h3>
<pre><code class="language-powershell"># Load functions from external file using dot sourcing
. (Join-Path $PSScriptRoot Users.ps1)
</code></pre>
<h3>Using Imported Functions</h3>
<pre><code class="language-powershell"># After dot sourcing, functions become available
elseif($choice -eq 1){
    $enabledUsers = getEnabledUsers
    Write-Host ($enabledUsers | Format-Table | Out-String)
}
</code></pre>
<hr>
<h2>Credential Operations</h2>
<h3>The Automation Challenge</h3>
<p>Automating is great with PowerShell... until you need to pass credentials into a script.</p>
<blockquote>
<p><strong>⚠️ Security Warning:</strong> In production scripts, putting your passwords in cleartext is a beyond terrifying situation that violates many security principles.</p>
</blockquote>
<p><strong>Get familiar with Secure Passwords and Credentials</strong></p>
<h3>The Problem</h3>
<p>Plain credential prompts kill automation:</p>
<pre><code class="language-powershell"># This stops the script and waits for user input
Get-Credential
</code></pre>
<hr>
<h2>Secure Password Handling</h2>
<h3>Reading Secure Password Input</h3>
<pre><code class="language-powershell"># As a value is being entered, asterisks (*) appear on the console 
# in place of the input
$pass = Read-Host -AsSecureString "Enter password"

# When the Enter key is pressed, the value is stored as a 
# SecureString object in the $pass variable
</code></pre>
<h3>Creating Credentials</h3>
<pre><code class="language-powershell"># Create PSCredential object
$username = "domain\user"
$securePassword = Read-Host -AsSecureString "Enter password"
$credential = New-Object System.Management.Automation.PSCredential($username, $securePassword)
</code></pre>
<hr>
<h2>Converting SecureStrings</h2>
<h3>Convert Plain Text to Secure String</h3>
<pre><code class="language-powershell"># WTH? (What The Heck?)
# Transforms a plain text password IN THE SCRIPT into a SecureString
$plainPassword = "MyPassword123"
$securePassword = ConvertTo-SecureString $plainPassword -AsPlainText -Force

# Create credential from plain text
$credential = New-Object System.Management.Automation.PSCredential($username, $securePassword)
</code></pre>
<blockquote>
<p><strong>Note:</strong> This should only be used for testing, never in production.</p>
</blockquote>
<h3>Convert Secure String to Encrypted String</h3>
<pre><code class="language-powershell"># Converts a Secure String (System.Security.SecureString) 
# into an encrypted standard string (System.String)
$securePassword = Read-Host -AsSecureString "Enter password"
$encryptedPassword = ConvertFrom-SecureString $securePassword

# Save to file (encrypted, user-specific)
$encryptedPassword | Out-File "C:\Secure\password.txt"

# Load from file
$encryptedPassword = Get-Content "C:\Secure\password.txt"
$securePassword = ConvertTo-SecureString $encryptedPassword
</code></pre>
<h3>Convert Secure String to Plain Text</h3>
<pre><code class="language-powershell"># Can be achieved utilizing some libraries
# BSTR =&gt; Basic STRing or Binary STRing

# Converts the SecureString to an unmanaged BSTR pointer
$BSTR = [System.Runtime.InteropServices.Marshal]::SecureStringToBSTR($securePassword)

# Reads the unmanaged BSTR pointer as a plain text string
$plainPassword = [System.Runtime.InteropServices.Marshal]::PtrToStringAuto($BSTR)

# Clean up sensitive data from memory
[System.Runtime.InteropServices.Marshal]::ZeroFreeBSTR($BSTR)
</code></pre>
<hr>
<h2>Quick Reference</h2>
<h3>Special Characters</h3>

Character | Description | Example
-- | -- | --
` | Escape character | `n = newline
`n | New line | "Line1nLine2"`
`t | Tab | "Col1tCol2"`


<h3>Security Best Practices</h3>
<ul>
<li>✅ Use <code>Read-Host -AsSecureString</code> for password input</li>
<li>✅ Store encrypted passwords with <code>ConvertFrom-SecureString</code></li>
<li>✅ Use PSCredential objects for authentication</li>
<li>✅ Clean up BSTR pointers after converting to plain text</li>
<li>❌ Never store plain text passwords in production scripts</li>
<li>❌ Never commit credentials to version control</li>
</ul>
<hr>
<h2>See Also</h2>
<ul>
<li><a href="https://claude.ai/chat/PowerShell-Flow-Control">PowerShell Flow Control</a></li>
<li><a href="https://claude.ai/chat/PowerShell-Flow-Control#functions">PowerShell Functions</a></li>
<li><a href="https://claude.ai/chat/Intro-Bash-PowerShell">Introduction to PowerShell</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Menu Loops and Credential Operations

**Course:** CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting

## Table of Contents
- [[Prompt Strings](https://claude.ai/chat/9ea0a670-a68e-4557-854a-8fa2fb4d0ba5#prompt-strings)](#prompt-strings)
- [[While Loops](https://claude.ai/chat/9ea0a670-a68e-4557-854a-8fa2fb4d0ba5#while-loops)](#while-loops)
- [[Function Calls in Menus](https://claude.ai/chat/9ea0a670-a68e-4557-854a-8fa2fb4d0ba5#function-calls-in-menus)](#function-calls-in-menus)
- [[Credential Operations](https://claude.ai/chat/9ea0a670-a68e-4557-854a-8fa2fb4d0ba5#credential-operations)](#credential-operations)
- [[Secure Password Handling](https://claude.ai/chat/9ea0a670-a68e-4557-854a-8fa2fb4d0ba5#secure-password-handling)](#secure-password-handling)
- [[Converting SecureStrings](https://claude.ai/chat/9ea0a670-a68e-4557-854a-8fa2fb4d0ba5#converting-securestrings)](#converting-securestrings)
- [[Quick Reference](https://claude.ai/chat/9ea0a670-a68e-4557-854a-8fa2fb4d0ba5#quick-reference)](#quick-reference)

---

## Prompt Strings

Create multi-line prompts using backtick (`` ` ``) for special characters and line breaks.

```powershell
# ` → PowerShell backtick character (escape character)
# `n is for New Line breaks in a string
# Assignment by addition operator += either
#   increments the value of a variable or appends 
#   the specified value to the existing value

$Prompt = "`n"
$Prompt += "Please choose your operation:`n"
$Prompt += "1 - Option 1`n"
$Prompt += "2 - Option 2`n"
$Prompt += "3 - Option 3`n"
$Prompt += "n - Exit`n"
```

---

## While Loops

Create menu-driven scripts with while loops.

```powershell
$operation = $true      # Starting with true to enter the loop 

while($operation){
    Write-Host $Prompt | Out-String
    $choice = Read-Host

    # Good idea to start with exit condition
    if($choice -eq "n"){
        Write-Host "Goodbye" | Out-String
        exit                    # Either option
        $operation = $false     # Or this option
    }
    elseif($choice -eq 1){
        # Perform operation 1
    }
    elseif($choice -eq 2){
        # Perform operation 2
    }
}
```

---

## Function Calls in Menus

Menu loops can have great complexity. For modularity, reusability, and maintainability, it is recommended to have functions in a separate script file.

### Dot Sourcing Functions
```powershell
# Load functions from external file using dot sourcing
. (Join-Path $PSScriptRoot Users.ps1)
```

### Using Imported Functions
```powershell
# After dot sourcing, functions become available
elseif($choice -eq 1){
    $enabledUsers = getEnabledUsers
    Write-Host ($enabledUsers | Format-Table | Out-String)
}
```

---

## Credential Operations

### The Automation Challenge

Automating is great with PowerShell... until you need to pass credentials into a script.

> **⚠️ Security Warning:** In production scripts, putting your passwords in cleartext is a beyond terrifying situation that violates many security principles.

**Get familiar with Secure Passwords and Credentials**

### The Problem
Plain credential prompts kill automation:
```powershell
# This stops the script and waits for user input
Get-Credential
```

---

## Secure Password Handling

### Reading Secure Password Input
```powershell
# As a value is being entered, asterisks (*) appear on the console 
# in place of the input
$pass = Read-Host -AsSecureString "Enter password"

# When the Enter key is pressed, the value is stored as a 
# SecureString object in the $pass variable
```

### Creating Credentials
```powershell
# Create PSCredential object
$username = "domain\user"
$securePassword = Read-Host -AsSecureString "Enter password"
$credential = New-Object System.Management.Automation.PSCredential($username, $securePassword)
```

---

## Converting SecureStrings

### Convert Plain Text to Secure String
```powershell
# WTH? (What The Heck?)
# Transforms a plain text password IN THE SCRIPT into a SecureString
$plainPassword = "MyPassword123"
$securePassword = ConvertTo-SecureString $plainPassword -AsPlainText -Force

# Create credential from plain text
$credential = New-Object System.Management.Automation.PSCredential($username, $securePassword)
```

> **Note:** This should only be used for testing, never in production.

### Convert Secure String to Encrypted String
```powershell
# Converts a Secure String (System.Security.SecureString) 
# into an encrypted standard string (System.String)
$securePassword = Read-Host -AsSecureString "Enter password"
$encryptedPassword = ConvertFrom-SecureString $securePassword

# Save to file (encrypted, user-specific)
$encryptedPassword | Out-File "C:\Secure\password.txt"

# Load from file
$encryptedPassword = Get-Content "C:\Secure\password.txt"
$securePassword = ConvertTo-SecureString $encryptedPassword
```

### Convert Secure String to Plain Text
```powershell
# Can be achieved utilizing some libraries
# BSTR => Basic STRing or Binary STRing

# Converts the SecureString to an unmanaged BSTR pointer
$BSTR = [System.Runtime.InteropServices.Marshal]::SecureStringToBSTR($securePassword)

# Reads the unmanaged BSTR pointer as a plain text string
$plainPassword = [System.Runtime.InteropServices.Marshal]::PtrToStringAuto($BSTR)

# Clean up sensitive data from memory
[System.Runtime.InteropServices.Marshal]::ZeroFreeBSTR($BSTR)
```

---

## Quick Reference

### Special Characters
| Character | Description | Example |
|-----------|-------------|---------|
| `` ` `` | Escape character | `` `n `` = newline |
| `` `n `` | New line | `"Line1`nLine2"` |
| `` `t `` | Tab | `"Col1`tCol2"` |

### Assignment Operators
| Operator | Description | Example |
|----------|-------------|---------|
| `=` | Assignment | `$x = 5` |
| `+=` | Add and assign | `$x += 3` (increment) |
| `+=` | Append to string | `$text += "more"` |

### Credential Commands
| Command | Purpose |
|---------|---------|
| `Read-Host -AsSecureString` | Read password securely (shows asterisks) |
| `ConvertTo-SecureString` | Plain text → SecureString |
| `ConvertFrom-SecureString` | SecureString → Encrypted string |
| `New-Object PSCredential` | Create credential object |

### Security Best Practices
- ✅ Use `Read-Host -AsSecureString` for password input
- ✅ Store encrypted passwords with `ConvertFrom-SecureString`
- ✅ Use PSCredential objects for authentication
- ✅ Clean up BSTR pointers after converting to plain text
- ❌ Never store plain text passwords in production scripts
- ❌ Never commit credentials to version control

---

## See Also
- [[PowerShell Flow Control](https://claude.ai/chat/PowerShell-Flow-Control)](PowerShell-Flow-Control)
- [[PowerShell Functions](https://claude.ai/chat/PowerShell-Flow-Control#functions)](PowerShell-Flow-Control#functions)
- [[Introduction to PowerShell](https://claude.ai/chat/Intro-Bash-PowerShell)](Intro-Bash-PowerShell)