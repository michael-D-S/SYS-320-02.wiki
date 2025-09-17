<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PowerShell File Content</h1>
<p><strong>Course:</strong> CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting</p>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/31b2e7fd-984b-4d2e-bdc8-34aab6a7f525#get-content">Get-Content</a></li>
<li><a href="https://claude.ai/chat/31b2e7fd-984b-4d2e-bdc8-34aab6a7f525#select-string">Select-String</a></li>
<li><a href="https://claude.ai/chat/31b2e7fd-984b-4d2e-bdc8-34aab6a7f525#select-string-with--notmatch">Select-String with -NotMatch</a></li>
<li><a href="https://claude.ai/chat/31b2e7fd-984b-4d2e-bdc8-34aab6a7f525#string-object-functions">String Object Functions</a></li>
<li><a href="https://claude.ai/chat/31b2e7fd-984b-4d2e-bdc8-34aab6a7f525#apache-log-parsing">Apache Log Parsing</a></li>
<li><a href="https://claude.ai/chat/31b2e7fd-984b-4d2e-bdc8-34aab6a7f525#quick-reference">Quick Reference</a></li>
</ul>
<hr>
<h2>Get-Content</h2>
<p>The <code>Get-Content</code> cmdlet reads file content line by line (PowerShell equivalent to <code>cat</code> or <code>echo</code>).</p>
<pre><code class="language-powershell">Get-Content "C:\logs\access.log"           # Read entire file
Get-Content "access.log" -TotalCount 10    # First 10 lines
Get-Content "access.log" -Tail 5           # Last 5 lines
gc "access.log"                            # Alias for Get-Content
</code></pre>
<h3>Real-time File Monitoring</h3>
<pre><code class="language-powershell">Get-Content "access.log" -Wait             # Monitor file (like tail -f)
Get-Content "access.log" -Wait -Tail 20    # Monitor last 20 lines
</code></pre>
<h3>Working with Multiple Files</h3>
<pre><code class="language-powershell">Get-Content *.txt                          # Read all .txt files
Get-Content file1.txt, file2.txt          # Read specific files
</code></pre>
<hr>
<h2>Select-String</h2>
<p>PowerShell's equivalent to <code>grep</code> - searches for patterns in files and strings.</p>
<pre><code class="language-powershell">Select-String "error" "access.log"         # Find lines containing "error"
Select-String "404" *.log                  # Search all .log files for "404"
Get-Content "access.log" | Select-String "GET"  # Pipeline usage
</code></pre>
<h3>Pattern Matching</h3>
<pre><code class="language-powershell">Select-String "error|warning" "log.txt"    # Multiple patterns (regex)
Select-String "^ERROR" "log.txt"           # Lines starting with "ERROR"
Select-String "\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}" "access.log"  # IP addresses
</code></pre>
<h3>Output Information</h3>
<pre><code class="language-powershell">$results = Select-String "404" "access.log"
$results[0].Filename        # File where match was found
$results[0].LineNumber      # Line number of match
$results[0].Line           # Full line content
$results[0].Pattern        # Search pattern used
</code></pre>
<h3>Case Sensitivity</h3>
<pre><code class="language-powershell">Select-String "Error" "log.txt"            # Case-insensitive (default)
Select-String "Error" "log.txt" -CaseSensitive  # Case-sensitive search
</code></pre>
<hr>
<h2>Select-String with -NotMatch</h2>
<p>Return lines that do <strong>not</strong> contain the specified pattern.</p>
<pre><code class="language-powershell">Select-String "debug" "app.log" -NotMatch  # Exclude debug lines
Select-String "^#" "config.txt" -NotMatch  # Exclude comment lines
</code></pre>
<h3>Filtering Log Files</h3>
<pre><code class="language-powershell"># Get all non-successful HTTP responses
Get-Content "access.log" | Select-String " 200 " -NotMatch

# Exclude internal IP addresses
Select-String "192\.168\." "access.log" -NotMatch

# Remove empty lines and comments
Get-Content "config.conf" | Select-String "^\s*$|^#" -NotMatch
</code></pre>
<hr>
<h2>String Object Functions</h2>
<p>Strings in PowerShell are .NET objects with built-in methods and properties.</p>
<pre><code class="language-powershell">$logLine = "192.168.1.100 - GET /index.html 200"

# String methods
$logLine.Length                    # Get string length
$logLine.ToUpper()                # Convert to uppercase  
$logLine.ToLower()                # Convert to lowercase
$logLine.Split(" ")               # Split into array
$logLine.Replace("GET", "POST")   # Replace text
$logLine.Contains("200")          # Check if contains text
$logLine.StartsWith("192")        # Check start of string
$logLine.EndsWith("200")          # Check end of string
</code></pre>
<h3>String Manipulation for Log Processing</h3>
<pre><code class="language-powershell">$apacheLog = '192.168.1.100 - - [25/Dec/2023:10:00:00 +0000] "GET /index.html HTTP/1.1" 200 1234'

# Extract components
$parts = $apacheLog.Split(" ")
$ipAddress = $parts[0]            # 192.168.1.100
$httpMethod = $parts[5].Trim('"') # GET
$statusCode = $parts[8]           # 200

# Clean and format
$cleanLine = $apacheLog.Replace('[', '').Replace(']', '')
$upperLine = $apacheLog.ToUpper()
</code></pre>
<hr>
<h2>Apache Log Parsing</h2>
<p>Practical examples for parsing Apache access logs.</p>
<h3>Common Apache Log Format</h3>
<pre><code>192.168.1.100 - - [25/Dec/2023:10:00:00 +0000] "GET /index.html HTTP/1.1" 200 1234
</code></pre>
<h3>Parsing Techniques</h3>
<pre><code class="language-powershell"># Find all 404 errors
Select-String " 404 " "access.log"

# Get unique IP addresses
Get-Content "access.log" | ForEach-Object { 
    ($_ -split " ")[0] 
} | Sort-Object -Unique

# Count requests by status code
Get-Content "access.log" | ForEach-Object {
    ($_ -split " ")[8]  # Status code position
} | Group-Object | Sort-Object Count -Descending

# Find POST requests
Select-String '"POST ' "access.log"

# Extract requested files
Get-Content "access.log" | ForEach-Object {
    if ($_ -match '"[A-Z]+ (.+?) HTTP') {
        $matches[1]  # Extracted URL path
    }
} | Sort-Object -Unique
</code></pre>
<h3>Advanced Log Analysis</h3>
<pre><code class="language-powershell"># Find suspicious activity (multiple 404s from same IP)
$logs = Get-Content "access.log" | Select-String " 404 "
$logs | ForEach-Object {
    ($_.Line -split " ")[0]  # Extract IP
} | Group-Object | Where-Object { $_.Count -gt 10 }

# Peak traffic hours
Get-Content "access.log" | ForEach-Object {
    if ($_ -match '\[(\d{2})/(\w{3})/(\d{4}):(\d{2})') {
        $matches[4]  # Extract hour
    }
} | Group-Object | Sort-Object Count -Descending
</code></pre>
<hr>
<h2>Quick Reference</h2>
<h3>File Reading Commands</h3>

Command | Description | Example
-- | -- | --
Get-Content | Read file content | gc "file.txt"
Select-String | Search patterns | Select-String "error" "log.txt"
Select-String -NotMatch | Exclude patterns | Select-String "debug" -NotMatch


<hr>
<h2>Related Topics</h2>
<ul>
<li>Regular Expressions in PowerShell</li>
<li>Advanced Log Analysis</li>
<li>File System Operations</li>
<li>Data Processing and Filtering</li>
</ul>
<blockquote>
<p><strong>Note:</strong> Essential file content operations for log analysis and system monitoring in CSI-230/SYS-320.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># PowerShell File Content

**Course:** CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting

## Table of Contents
- [[Get-Content](https://claude.ai/chat/31b2e7fd-984b-4d2e-bdc8-34aab6a7f525#get-content)](#get-content)
- [[Select-String](https://claude.ai/chat/31b2e7fd-984b-4d2e-bdc8-34aab6a7f525#select-string)](#select-string)
- [[Select-String with -NotMatch](https://claude.ai/chat/31b2e7fd-984b-4d2e-bdc8-34aab6a7f525#select-string-with--notmatch)](#select-string-with--notmatch)
- [[String Object Functions](https://claude.ai/chat/31b2e7fd-984b-4d2e-bdc8-34aab6a7f525#string-object-functions)](#string-object-functions)
- [[Apache Log Parsing](https://claude.ai/chat/31b2e7fd-984b-4d2e-bdc8-34aab6a7f525#apache-log-parsing)](#apache-log-parsing)
- [[Quick Reference](https://claude.ai/chat/31b2e7fd-984b-4d2e-bdc8-34aab6a7f525#quick-reference)](#quick-reference)

---

## Get-Content

The `Get-Content` cmdlet reads file content line by line (PowerShell equivalent to `cat` or `echo`).

```powershell
Get-Content "C:\logs\access.log"           # Read entire file
Get-Content "access.log" -TotalCount 10    # First 10 lines
Get-Content "access.log" -Tail 5           # Last 5 lines
gc "access.log"                            # Alias for Get-Content
```

### Real-time File Monitoring
```powershell
Get-Content "access.log" -Wait             # Monitor file (like tail -f)
Get-Content "access.log" -Wait -Tail 20    # Monitor last 20 lines
```

### Working with Multiple Files
```powershell
Get-Content *.txt                          # Read all .txt files
Get-Content file1.txt, file2.txt          # Read specific files
```

---

## Select-String

PowerShell's equivalent to `grep` - searches for patterns in files and strings.

```powershell
Select-String "error" "access.log"         # Find lines containing "error"
Select-String "404" *.log                  # Search all .log files for "404"
Get-Content "access.log" | Select-String "GET"  # Pipeline usage
```

### Pattern Matching
```powershell
Select-String "error|warning" "log.txt"    # Multiple patterns (regex)
Select-String "^ERROR" "log.txt"           # Lines starting with "ERROR"
Select-String "\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}" "access.log"  # IP addresses
```

### Output Information
```powershell
$results = Select-String "404" "access.log"
$results[0].Filename        # File where match was found
$results[0].LineNumber      # Line number of match
$results[0].Line           # Full line content
$results[0].Pattern        # Search pattern used
```

### Case Sensitivity
```powershell
Select-String "Error" "log.txt"            # Case-insensitive (default)
Select-String "Error" "log.txt" -CaseSensitive  # Case-sensitive search
```

---

## Select-String with -NotMatch

Return lines that do **not** contain the specified pattern.

```powershell
Select-String "debug" "app.log" -NotMatch  # Exclude debug lines
Select-String "^#" "config.txt" -NotMatch  # Exclude comment lines
```

### Filtering Log Files
```powershell
# Get all non-successful HTTP responses
Get-Content "access.log" | Select-String " 200 " -NotMatch

# Exclude internal IP addresses
Select-String "192\.168\." "access.log" -NotMatch

# Remove empty lines and comments
Get-Content "config.conf" | Select-String "^\s*$|^#" -NotMatch
```

---

## String Object Functions

Strings in PowerShell are .NET objects with built-in methods and properties.

```powershell
$logLine = "192.168.1.100 - GET /index.html 200"

# String methods
$logLine.Length                    # Get string length
$logLine.ToUpper()                # Convert to uppercase  
$logLine.ToLower()                # Convert to lowercase
$logLine.Split(" ")               # Split into array
$logLine.Replace("GET", "POST")   # Replace text
$logLine.Contains("200")          # Check if contains text
$logLine.StartsWith("192")        # Check start of string
$logLine.EndsWith("200")          # Check end of string
```

### String Manipulation for Log Processing
```powershell
$apacheLog = '192.168.1.100 - - [25/Dec/2023:10:00:00 +0000] "GET /index.html HTTP/1.1" 200 1234'

# Extract components
$parts = $apacheLog.Split(" ")
$ipAddress = $parts[0]            # 192.168.1.100
$httpMethod = $parts[5].Trim('"') # GET
$statusCode = $parts[8]           # 200

# Clean and format
$cleanLine = $apacheLog.Replace('[', '').Replace(']', '')
$upperLine = $apacheLog.ToUpper()
```

---

## Apache Log Parsing

Practical examples for parsing Apache access logs.

### Common Apache Log Format
```
192.168.1.100 - - [25/Dec/2023:10:00:00 +0000] "GET /index.html HTTP/1.1" 200 1234
```

### Parsing Techniques
```powershell
# Find all 404 errors
Select-String " 404 " "access.log"

# Get unique IP addresses
Get-Content "access.log" | ForEach-Object { 
    ($_ -split " ")[0] 
} | Sort-Object -Unique

# Count requests by status code
Get-Content "access.log" | ForEach-Object {
    ($_ -split " ")[8]  # Status code position
} | Group-Object | Sort-Object Count -Descending

# Find POST requests
Select-String '"POST ' "access.log"

# Extract requested files
Get-Content "access.log" | ForEach-Object {
    if ($_ -match '"[A-Z]+ (.+?) HTTP') {
        $matches[1]  # Extracted URL path
    }
} | Sort-Object -Unique
```

### Advanced Log Analysis
```powershell
# Find suspicious activity (multiple 404s from same IP)
$logs = Get-Content "access.log" | Select-String " 404 "
$logs | ForEach-Object {
    ($_.Line -split " ")[0]  # Extract IP
} | Group-Object | Where-Object { $_.Count -gt 10 }

# Peak traffic hours
Get-Content "access.log" | ForEach-Object {
    if ($_ -match '\[(\d{2})/(\w{3})/(\d{4}):(\d{2})') {
        $matches[4]  # Extract hour
    }
} | Group-Object | Sort-Object Count -Descending
```

---

## Quick Reference

### File Reading Commands
| Command | Description | Example |
|---------|-------------|---------|
| `Get-Content` | Read file content | `gc "file.txt"` |
| `Select-String` | Search patterns | `Select-String "error" "log.txt"` |
| `Select-String -NotMatch` | Exclude patterns | `Select-String "debug" -NotMatch` |

### String Methods
| Method | Description | Example |
|--------|-------------|---------|
| `.Split()` | Split string | `$line.Split(" ")` |
| `.Replace()` | Replace text | `$line.Replace("old", "new")` |
| `.Contains()` | Check substring | `$line.Contains("error")` |
| `.ToUpper()` | Uppercase | `$line.ToUpper()` |

### Log Analysis Patterns
| Task | PowerShell | Bash Equivalent |
|------|------------|----------------|
| Find pattern | `Select-String "pattern" file` | `grep "pattern" file` |
| Exclude pattern | `Select-String "pattern" -NotMatch` | `grep -v "pattern"` |
| Count matches | `(Select-String "pattern").Count` | `grep -c "pattern"` |

---

## Related Topics
- Regular Expressions in PowerShell
- Advanced Log Analysis
- File System Operations
- Data Processing and Filtering

> **Note:** Essential file content operations for log analysis and system monitoring in CSI-230/SYS-320.