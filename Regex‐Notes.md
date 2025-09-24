<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PowerShell Regular Expressions (Regex)</h1>
<p><strong>Course:</strong> CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting</p>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#what-is-regex">What is Regex</a></li>
<li><a href="https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#powershell-regex-operators">PowerShell Regex Operators</a></li>
<li><a href="https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#basic-regex-patterns">Basic Regex Patterns</a></li>
<li><a href="https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#character-classes-and-quantifiers">Character Classes and Quantifiers</a></li>
<li><a href="https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#anchors-and-boundaries">Anchors and Boundaries</a></li>
<li><a href="https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#groups-and-capturing">Groups and Capturing</a></li>
<li><a href="https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#practical-examples">Practical Examples</a></li>
<li><a href="https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#advanced-regex-operations">Advanced Regex Operations</a></li>
<li><a href="https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#quick-reference">Quick Reference</a></li>
</ul>
<hr>
<h2>What is Regex</h2>
<p><strong>Regular Expressions (Regex)</strong> are powerful pattern-matching tools for searching, validating, and manipulating text.</p>
<p><strong>Use Cases:</strong></p>
<ul>
<li>Data validation (emails, phone numbers, IPs)</li>
<li>Log file parsing</li>
<li>Text extraction and replacement</li>
<li>Input sanitization</li>
<li>File filtering</li>
</ul>
<hr>
<h2>PowerShell Regex Operators</h2>
<h3>-match and -notmatch</h3>
<pre><code class="language-powershell"># Basic pattern matching
'PowerShell' -match 'Shell'           # True
'PowerShell' -notmatch 'Bash'         # True

# Case-sensitive variants
'PowerShell' -cmatch 'shell'          # False (case-sensitive)
'PowerShell' -match 'shell'           # True (case-insensitive default)
</code></pre>
<h3>-replace</h3>
<pre><code class="language-powershell"># Replace text using regex
'Hello World' -replace 'World', 'PowerShell'    # "Hello PowerShell"
'user@domain.com' -replace '@.*', '@company.com' # "user@company.com"

# Case-sensitive replace
'Hello hello' -creplace 'hello', 'Hi'           # "Hello Hi"
</code></pre>
<h3>-split</h3>
<pre><code class="language-powershell"># Split text using regex patterns
'apple,banana;orange' -split '[,;]'             # Split on comma or semicolon
'word1   word2    word3' -split '\s+'           # Split on whitespace
</code></pre>
<h3>$Matches Variable</h3>
<pre><code class="language-powershell"># Automatic variable populated after -match
'Version 2.1.4' -match '(\d+)\.(\d+)\.(\d+)'
$Matches[0]     # Full match: "2.1.4"
$Matches[1]     # First group: "2"
$Matches[2]     # Second group: "1"  
$Matches[3]     # Third group: "4"
</code></pre>
<hr>
<h2>Basic Regex Patterns</h2>
<h3>Literal Characters</h3>
<pre><code class="language-powershell">'PowerShell' -match 'Shell'           # Matches "Shell" exactly
'test@email.com' -match '@'           # Matches @ symbol
</code></pre>
<h3>Metacharacters (Special Characters)</h3>
<pre><code class="language-powershell"># Escape special characters with backslash
'file.txt' -match '\.'                # Match literal dot
'cost: $25' -match '\$'               # Match literal dollar sign
'C:\Windows' -match '\\'              # Match literal backslash
</code></pre>
<h3>Dot (.) - Any Character</h3>
<pre><code class="language-powershell">'cat' -match 'c.t'                    # Matches cat, cot, cut, c3t, etc.
'hello' -match 'h..lo'                # Matches hello, hallo, h12lo, etc.
</code></pre>
<hr>
<h2>Character Classes and Quantifiers</h2>
<h3>Character Classes</h3>
<pre><code class="language-powershell"># Predefined character classes
'abc123' -match '\d'                  # \d = digits [0-9]
'Hello!' -match '\w'                  # \w = word chars [a-zA-Z0-9_]  
'a b' -match '\s'                     # \s = whitespace [ \t\r\n]

# Negated classes
'abc' -match '\D'                     # \D = non-digits
'123' -match '\W'                     # \W = non-word chars
'abc' -match '\S'                     # \S = non-whitespace

# Custom character sets
'grade: A' -match '[A-F]'             # Match grades A through F
'binary: 101' -match '[01]'           # Match 0 or 1
'vowel' -match '[aeiou]'              # Match any vowel
'consonant' -match '[^aeiou]'         # Match non-vowels (negated set)
</code></pre>
<h3>Quantifiers</h3>
<pre><code class="language-powershell"># ? = 0 or 1 occurrence (optional)
'color' -match 'colou?r'              # Matches "color" or "colour"

# * = 0 or more occurrences
'goooal' -match 'go*al'               # Matches "gal", "goal", "goooal"

# + = 1 or more occurrences  
'PowerShell' -match 'l+'              # Matches one or more l's

# {n} = exactly n occurrences
'123-45-6789' -match '\d{3}-\d{2}-\d{4}'  # SSN format

# {n,m} = between n and m occurrences
'password123' -match '\d{1,3}'        # 1 to 3 digits
</code></pre>
<hr>
<h2>Anchors and Boundaries</h2>
<h3>Line Anchors</h3>
<pre><code class="language-powershell"># ^ = start of line
'PowerShell rocks' -match '^Power'    # True - starts with "Power"
'I love PowerShell' -match '^Power'   # False - doesn't start with "Power"

# $ = end of line
'script.ps1' -match '\.ps1$'          # True - ends with ".ps1"
'script.ps1.bak' -match '\.ps1$'      # False - doesn't end with ".ps1"

# Combined anchors
'admin' -match '^admin$'              # Exact match only
</code></pre>
<h3>Word Boundaries</h3>
<pre><code class="language-powershell"># \b = word boundary
'PowerShell' -match '\bShell\b'       # True - "Shell" as whole word
'Shells' -match '\bShell\b'           # False - "Shell" not whole word
'the cat' -match '\bcat\b'            # True - "cat" as whole word
</code></pre>
<hr>
<h2>Groups and Capturing</h2>
<h3>Parentheses for Grouping</h3>
<pre><code class="language-powershell"># Extract parts of a pattern
$email = 'user@domain.com'
$email -match '(\w+)@(\w+\.\w+)'
$username = $Matches[1]               # "user"
$domain = $Matches[2]                 # "domain.com"

# Named groups
$logEntry = '2024-01-15 ERROR: File not found'
$logEntry -match '(?&lt;date&gt;\d{4}-\d{2}-\d{2}) (?&lt;level&gt;\w+): (?&lt;message&gt;.*)'
$Matches['date']                      # "2024-01-15"
$Matches['level']                     # "ERROR"
$Matches['message']                   # "File not found"
</code></pre>
<h3>Non-Capturing Groups</h3>
<pre><code class="language-powershell"># (?:pattern) - group without capturing
'PowerShell 7.0' -match '(?:PowerShell|Bash) (\d+\.\d+)'
$Matches[1]                           # "7.0" (only numbered group captured)
</code></pre>
<hr>
<h2>Practical Examples</h2>
<h3>Email Validation</h3>
<pre><code class="language-powershell">function Test-Email($email) {
    $pattern = '^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    return $email -match $pattern
}

Test-Email 'user@domain.com'          # True
Test-Email 'invalid.email'            # False
</code></pre>
<h3>IP Address Extraction</h3>
<pre><code class="language-powershell">$logData = 'Connection from 192.168.1.100 at 10:30 AM'
$ipPattern = '\b(?:\d{1,3}\.){3}\d{1,3}\b'

if ($logData -match $ipPattern) {
    Write-Host "IP found: $($Matches[0])"
}
</code></pre>
<h3>Phone Number Formatting</h3>
<pre><code class="language-powershell">$phone = '1234567890'
$formatted = $phone -replace '(\d{3})(\d{3})(\d{4})', '($1) $2-$3'
# Result: "(123) 456-7890"
</code></pre>
<h3>Log File Parsing</h3>
<pre><code class="language-powershell">$logLines = @(
    '2024-01-15 10:30:15 INFO: User login successful',
    '2024-01-15 10:35:22 ERROR: Database connection failed',
    '2024-01-15 10:40:01 WARN: High memory usage detected'
)

$pattern = '^(?&lt;timestamp&gt;\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}) (?&lt;level&gt;\w+): (?&lt;message&gt;.*)$'

foreach ($line in $logLines) {
    if ($line -match $pattern) {
        [PSCustomObject]@{
            Timestamp = $Matches['timestamp']
            Level = $Matches['level']
            Message = $Matches['message']
        }
    }
}
</code></pre>
<hr>
<h2>Advanced Regex Operations</h2>
<h3>Select-String Cmdlet</h3>
<pre><code class="language-powershell"># Search files for patterns
Get-ChildItem *.log | Select-String -Pattern 'ERROR'
Select-String -Path 'system.log' -Pattern '\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}'

# Multiple patterns
Select-String -Path 'app.log' -Pattern 'ERROR|WARN|FATAL'
</code></pre>
<h3>Regex Class Methods</h3>
<pre><code class="language-powershell"># Using .NET Regex class directly
$pattern = [regex]'(\w+)@(\w+\.\w+)'
$text = 'Contact us at support@company.com'

$match = $pattern.Match($text)
if ($match.Success) {
    $match.Groups[1].Value            # "support"
    $match.Groups[2].Value            # "company.com"
}

# Multiple matches
$pattern = [regex]'\b\w+@\w+\.\w+\b'
$text = 'Emails: admin@site.com, user@domain.org'
$matches = $pattern.Matches($text)
foreach ($match in $matches) {
    Write-Host $match.Value
}
</code></pre>
<h3>Conditional Replacements</h3>
<pre><code class="language-powershell"># Replace with conditional logic
$text = 'Process IDs: 1234, 5678, 999'
$result = $text -replace '\b(\d+)\b', {
    param($match)
    $id = [int]$match.Groups[1].Value
    if ($id -lt 1000) { "LOW:$id" } else { "HIGH:$id" }
}
# Result: "Process IDs: HIGH:1234, HIGH:5678, LOW:999"
</code></pre>
<hr>
<h2>Quick Reference</h2>
<h3>Common Patterns</h3>

Pattern | Description | Example
-- | -- | --
\d+ | One or more digits | 'Age: 25' -match '\d+'
\w+ | One or more word characters | 'Hello' -match '\w+'
\s+ | One or more whitespace | 'a   b' -match '\s+'
.* | Any characters (greedy) | 'start...end' -match 'start.*end'
.*? | Any characters (non-greedy) | '<tag>text</tag>' -match '<.*?>'


<hr>
<h2>Related Topics</h2>
<ul>
<li>Advanced Text Processing</li>
<li>Log File Analysis</li>
<li>Data Validation</li>
<li>PowerShell Text Manipulation</li>
</ul>
<blockquote>
<p><strong>Note:</strong> Regular expressions are powerful but can be complex. Start with simple patterns and build complexity gradually. Test patterns thoroughly with various inputs.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># PowerShell Regular Expressions (Regex)

**Course:** CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting

## Table of Contents
- [[What is Regex](https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#what-is-regex)](#what-is-regex)
- [[PowerShell Regex Operators](https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#powershell-regex-operators)](#powershell-regex-operators)
- [[Basic Regex Patterns](https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#basic-regex-patterns)](#basic-regex-patterns)
- [[Character Classes and Quantifiers](https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#character-classes-and-quantifiers)](#character-classes-and-quantifiers)
- [[Anchors and Boundaries](https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#anchors-and-boundaries)](#anchors-and-boundaries)
- [[Groups and Capturing](https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#groups-and-capturing)](#groups-and-capturing)
- [[Practical Examples](https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#practical-examples)](#practical-examples)
- [[Advanced Regex Operations](https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#advanced-regex-operations)](#advanced-regex-operations)
- [[Quick Reference](https://claude.ai/chat/18c61ac0-4092-4e38-bcd9-9d345ae5bb25#quick-reference)](#quick-reference)

---

## What is Regex

**Regular Expressions (Regex)** are powerful pattern-matching tools for searching, validating, and manipulating text.

**Use Cases:**
- Data validation (emails, phone numbers, IPs)
- Log file parsing
- Text extraction and replacement
- Input sanitization
- File filtering

---

## PowerShell Regex Operators

### -match and -notmatch
```powershell
# Basic pattern matching
'PowerShell' -match 'Shell'           # True
'PowerShell' -notmatch 'Bash'         # True

# Case-sensitive variants
'PowerShell' -cmatch 'shell'          # False (case-sensitive)
'PowerShell' -match 'shell'           # True (case-insensitive default)
```

### -replace
```powershell
# Replace text using regex
'Hello World' -replace 'World', 'PowerShell'    # "Hello PowerShell"
'user@domain.com' -replace '@.*', '@company.com' # "user@company.com"

# Case-sensitive replace
'Hello hello' -creplace 'hello', 'Hi'           # "Hello Hi"
```

### -split
```powershell
# Split text using regex patterns
'apple,banana;orange' -split '[,;]'             # Split on comma or semicolon
'word1   word2    word3' -split '\s+'           # Split on whitespace
```

### $Matches Variable
```powershell
# Automatic variable populated after -match
'Version 2.1.4' -match '(\d+)\.(\d+)\.(\d+)'
$Matches[0]     # Full match: "2.1.4"
$Matches[1]     # First group: "2"
$Matches[2]     # Second group: "1"  
$Matches[3]     # Third group: "4"
```

---

## Basic Regex Patterns

### Literal Characters
```powershell
'PowerShell' -match 'Shell'           # Matches "Shell" exactly
'test@email.com' -match '@'           # Matches @ symbol
```

### Metacharacters (Special Characters)
```powershell
# Escape special characters with backslash
'file.txt' -match '\.'                # Match literal dot
'cost: $25' -match '\$'               # Match literal dollar sign
'C:\Windows' -match '\\'              # Match literal backslash
```

### Dot (.) - Any Character
```powershell
'cat' -match 'c.t'                    # Matches cat, cot, cut, c3t, etc.
'hello' -match 'h..lo'                # Matches hello, hallo, h12lo, etc.
```

---

## Character Classes and Quantifiers

### Character Classes
```powershell
# Predefined character classes
'abc123' -match '\d'                  # \d = digits [0-9]
'Hello!' -match '\w'                  # \w = word chars [a-zA-Z0-9_]  
'a b' -match '\s'                     # \s = whitespace [ \t\r\n]

# Negated classes
'abc' -match '\D'                     # \D = non-digits
'123' -match '\W'                     # \W = non-word chars
'abc' -match '\S'                     # \S = non-whitespace

# Custom character sets
'grade: A' -match '[A-F]'             # Match grades A through F
'binary: 101' -match '[01]'           # Match 0 or 1
'vowel' -match '[aeiou]'              # Match any vowel
'consonant' -match '[^aeiou]'         # Match non-vowels (negated set)
```

### Quantifiers
```powershell
# ? = 0 or 1 occurrence (optional)
'color' -match 'colou?r'              # Matches "color" or "colour"

# * = 0 or more occurrences
'goooal' -match 'go*al'               # Matches "gal", "goal", "goooal"

# + = 1 or more occurrences  
'PowerShell' -match 'l+'              # Matches one or more l's

# {n} = exactly n occurrences
'123-45-6789' -match '\d{3}-\d{2}-\d{4}'  # SSN format

# {n,m} = between n and m occurrences
'password123' -match '\d{1,3}'        # 1 to 3 digits
```

---

## Anchors and Boundaries

### Line Anchors
```powershell
# ^ = start of line
'PowerShell rocks' -match '^Power'    # True - starts with "Power"
'I love PowerShell' -match '^Power'   # False - doesn't start with "Power"

# $ = end of line
'script.ps1' -match '\.ps1$'          # True - ends with ".ps1"
'script.ps1.bak' -match '\.ps1$'      # False - doesn't end with ".ps1"

# Combined anchors
'admin' -match '^admin$'              # Exact match only
```

### Word Boundaries
```powershell
# \b = word boundary
'PowerShell' -match '\bShell\b'       # True - "Shell" as whole word
'Shells' -match '\bShell\b'           # False - "Shell" not whole word
'the cat' -match '\bcat\b'            # True - "cat" as whole word
```

---

## Groups and Capturing

### Parentheses for Grouping
```powershell
# Extract parts of a pattern
$email = 'user@domain.com'
$email -match '(\w+)@(\w+\.\w+)'
$username = $Matches[1]               # "user"
$domain = $Matches[2]                 # "domain.com"

# Named groups
$logEntry = '2024-01-15 ERROR: File not found'
$logEntry -match '(?<date>\d{4}-\d{2}-\d{2}) (?<level>\w+): (?<message>.*)'
$Matches['date']                      # "2024-01-15"
$Matches['level']                     # "ERROR"
$Matches['message']                   # "File not found"
```

### Non-Capturing Groups
```powershell
# (?:pattern) - group without capturing
'PowerShell 7.0' -match '(?:PowerShell|Bash) (\d+\.\d+)'
$Matches[1]                           # "7.0" (only numbered group captured)
```

---

## Practical Examples

### Email Validation
```powershell
function Test-Email($email) {
    $pattern = '^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    return $email -match $pattern
}

Test-Email 'user@domain.com'          # True
Test-Email 'invalid.email'            # False
```

### IP Address Extraction
```powershell
$logData = 'Connection from 192.168.1.100 at 10:30 AM'
$ipPattern = '\b(?:\d{1,3}\.){3}\d{1,3}\b'

if ($logData -match $ipPattern) {
    Write-Host "IP found: $($Matches[0])"
}
```

### Phone Number Formatting
```powershell
$phone = '1234567890'
$formatted = $phone -replace '(\d{3})(\d{3})(\d{4})', '($1) $2-$3'
# Result: "(123) 456-7890"
```

### Log File Parsing
```powershell
$logLines = @(
    '2024-01-15 10:30:15 INFO: User login successful',
    '2024-01-15 10:35:22 ERROR: Database connection failed',
    '2024-01-15 10:40:01 WARN: High memory usage detected'
)

$pattern = '^(?<timestamp>\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}) (?<level>\w+): (?<message>.*)$'

foreach ($line in $logLines) {
    if ($line -match $pattern) {
        [PSCustomObject]@{
            Timestamp = $Matches['timestamp']
            Level = $Matches['level']
            Message = $Matches['message']
        }
    }
}
```

---

## Advanced Regex Operations

### Select-String Cmdlet
```powershell
# Search files for patterns
Get-ChildItem *.log | Select-String -Pattern 'ERROR'
Select-String -Path 'system.log' -Pattern '\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}'

# Multiple patterns
Select-String -Path 'app.log' -Pattern 'ERROR|WARN|FATAL'
```

### Regex Class Methods
```powershell
# Using .NET Regex class directly
$pattern = [regex]'(\w+)@(\w+\.\w+)'
$text = 'Contact us at support@company.com'

$match = $pattern.Match($text)
if ($match.Success) {
    $match.Groups[1].Value            # "support"
    $match.Groups[2].Value            # "company.com"
}

# Multiple matches
$pattern = [regex]'\b\w+@\w+\.\w+\b'
$text = 'Emails: admin@site.com, user@domain.org'
$matches = $pattern.Matches($text)
foreach ($match in $matches) {
    Write-Host $match.Value
}
```

### Conditional Replacements
```powershell
# Replace with conditional logic
$text = 'Process IDs: 1234, 5678, 999'
$result = $text -replace '\b(\d+)\b', {
    param($match)
    $id = [int]$match.Groups[1].Value
    if ($id -lt 1000) { "LOW:$id" } else { "HIGH:$id" }
}
# Result: "Process IDs: HIGH:1234, HIGH:5678, LOW:999"
```

---

## Quick Reference

### Common Patterns
| Pattern | Description | Example |
|---------|-------------|---------|
| `\d+` | One or more digits | `'Age: 25' -match '\d+'` |
| `\w+` | One or more word characters | `'Hello' -match '\w+'` |
| `\s+` | One or more whitespace | `'a   b' -match '\s+'` |
| `.*` | Any characters (greedy) | `'start...end' -match 'start.*end'` |
| `.*?` | Any characters (non-greedy) | `'<tag>text</tag>' -match '<.*?>'` |

### Character Classes
| Class | Equivalent | Description |
|-------|------------|-------------|
| `\d` | `[0-9]` | Digits |
| `\w` | `[a-zA-Z0-9_]` | Word characters |
| `\s` | `[ \t\r\n]` | Whitespace |
| `\D` | `[^0-9]` | Non-digits |
| `\W` | `[^a-zA-Z0-9_]` | Non-word characters |
| `\S` | `[^ \t\r\n]` | Non-whitespace |

### Quantifiers
| Quantifier | Description | Example |
|------------|-------------|---------|
| `?` | 0 or 1 | `colou?r` matches "color" or "colour" |
| `*` | 0 or more | `go*` matches "g", "go", "gooo" |
| `+` | 1 or more | `go+` matches "go", "gooo" (not "g") |
| `{n}` | Exactly n | `\d{3}` matches exactly 3 digits |
| `{n,}` | n or more | `\d{3,}` matches 3 or more digits |
| `{n,m}` | Between n and m | `\d{3,5}` matches 3 to 5 digits |

### Operators
| Operator | Description | Example |
|----------|-------------|---------|
| `-match` | Test if matches | `'text' -match 'pattern'` |
| `-notmatch` | Test if doesn't match | `'text' -notmatch 'pattern'` |
| `-replace` | Replace matches | `'text' -replace 'old', 'new'` |
| `-split` | Split on pattern | `'a,b,c' -split ','` |

### Special Variables
| Variable | Description |
|----------|-------------|
| `$Matches` | Contains match results after `-match` |
| `$Matches[0]` | Full match |
| `$Matches[1]` | First capturing group |
| `$Matches['name']` | Named capturing group |

---

## Related Topics
- Advanced Text Processing
- Log File Analysis
- Data Validation
- PowerShell Text Manipulation

> **Note:** Regular expressions are powerful but can be complex. Start with simple patterns and build complexity gradually. Test patterns thoroughly with various inputs.