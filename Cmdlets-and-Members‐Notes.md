<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PowerShell Cmdlets and Members</h1>
<p><strong>Course:</strong> CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting</p>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#powershell-cmdlets">PowerShell Cmdlets</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#properties-and-members">Properties and Members</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#extended-properties">Extended Properties</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#methods">Methods</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#where-object">Where-Object</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#custom-output">Custom Output</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#powershell-switches">PowerShell Switches</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#help-system">Help System</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#quick-reference">Quick Reference</a></li>
</ul>
<hr>
<h2>PowerShell Cmdlets</h2>
<p>Cmdlets are native PowerShell commands that return .NET objects using <strong>Verb-Noun</strong> naming.</p>
<pre><code class="language-powershell">Get-Process     # Get running processes
Get-Service     # Get system services
Stop-Process    # Stop a process
</code></pre>
<hr>
<h2>Properties and Members</h2>
<p>Properties contain object data. Use <code>Get-Member</code> to explore objects.</p>
<pre><code class="language-powershell">Get-Process | Get-Member              # Show all members
Get-Process | Select ProcessName, Id  # Select specific properties
Get-Process | Select *                # Show all properties
</code></pre>
<hr>
<h2>Extended Properties</h2>
<p>Special property types that extend objects:</p>
<pre><code class="language-powershell"># ScriptProperty - value from script execution
# AliasProperty - new name for existing property  
# NoteProperty - static value property

Get-Process | Get-Member | Where MemberType -like "*Property"
</code></pre>
<hr>
<h2>Methods</h2>
<p>Methods perform actions on objects.</p>
<pre><code class="language-powershell">$notepad = Get-Process notepad
$notepad.Kill()                       # Terminate process

$text = "CSI-230 course"
$text.Replace("CSI-230", "SYS-320")   # Replace text
$text.ToUpper()                       # Convert to uppercase

$processes = Get-Process
$processes.Count                      # Count items
</code></pre>
<hr>
<h2>Where-Object</h2>
<p>Filter objects using <code>$_</code> variable (current pipeline object).</p>
<pre><code class="language-powershell"># Script block format
Get-Process | Where-Object { $_.CPU -gt 100 }
Get-Service | Where-Object { $_.Status -eq "Running" }

# Comparison format
Get-Process | Where ProcessName -eq "notepad"
Get-Service | Where Status -eq "Stopped"

# OR logic and save to variable
$running = Get-Service | Where { $_.Status -eq "Running" }
</code></pre>
<hr>
<h2>Custom Output</h2>
<p>Create custom attributes and conditional output.</p>
<pre><code class="language-powershell"># Conditional output
Get-Process | ForEach-Object {
    if ($_.ProcessName -eq "notepad") { "Found: $($_.Id)" }
}

# Custom properties
Get-Process | Select ProcessName, @{Name="Status"; Expression={
    if($_.Responding) {"OK"} else {"Not Responding"}
}}
</code></pre>
<hr>
<h2>PowerShell Switches</h2>
<p>Switch statements for flow control.</p>
<pre><code class="language-powershell">$process = "notepad"
switch ($process) {
    "notepad"  { "Text Editor" }
    "calc"     { "Calculator" }
    default    { "Unknown" }
}

Get-Command *process*                 # Find commands with "process"
</code></pre>
<hr>
<h2>Help System</h2>
<p>PowerShell's built-in help system.</p>
<pre><code class="language-powershell">Get-Help Get-Process                  # Help for cmdlet
help *service*                       # Find commands with "service"
Get-Help Get-Process -Examples        # Show examples
Clear-Host                           # Clear screen (cls)
</code></pre>
<hr>
<h2>Quick Reference</h2>
<h3>Common Cmdlets</h3>

Cmdlet | Description
-- | --
Get-Member | Show object properties/methods
Select-Object | Choose specific properties
Where-Object | Filter objects
ForEach-Object | Process each object


<hr>
<h2>Related Topics</h2>
<ul>
<li>Object-Oriented PowerShell</li>
<li>Pipeline Processing</li>
<li>Advanced Filtering</li>
</ul>
<blockquote>
<p><strong>Note:</strong> Fundamental PowerShell object manipulation for CSI-230/SYS-320.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># PowerShell Cmdlets and Members

**Course:** CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting

## Table of Contents
- [[PowerShell Cmdlets](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#powershell-cmdlets)](#powershell-cmdlets)
- [[Properties and Members](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#properties-and-members)](#properties-and-members)
- [[Extended Properties](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#extended-properties)](#extended-properties)
- [[Methods](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#methods)](#methods)
- [[Where-Object](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#where-object)](#where-object)
- [[Custom Output](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#custom-output)](#custom-output)
- [[PowerShell Switches](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#powershell-switches)](#powershell-switches)
- [[Help System](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#help-system)](#help-system)
- [[Quick Reference](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#quick-reference)](#quick-reference)

---

## PowerShell Cmdlets

Cmdlets are native PowerShell commands that return .NET objects using **Verb-Noun** naming.

```powershell
Get-Process     # Get running processes
Get-Service     # Get system services
Stop-Process    # Stop a process
```

---

## Properties and Members

Properties contain object data. Use `Get-Member` to explore objects.

```powershell
Get-Process | Get-Member              # Show all members
Get-Process | Select ProcessName, Id  # Select specific properties
Get-Process | Select *                # Show all properties
```

---

## Extended Properties

Special property types that extend objects:

```powershell
# ScriptProperty - value from script execution
# AliasProperty - new name for existing property  
# NoteProperty - static value property

Get-Process | Get-Member | Where MemberType -like "*Property"
```

---

## Methods

Methods perform actions on objects.

```powershell
$notepad = Get-Process notepad
$notepad.Kill()                       # Terminate process

$text = "CSI-230 course"
$text.Replace("CSI-230", "SYS-320")   # Replace text
$text.ToUpper()                       # Convert to uppercase

$processes = Get-Process
$processes.Count                      # Count items
```

---

## Where-Object

Filter objects using `$_` variable (current pipeline object).

```powershell
# Script block format
Get-Process | Where-Object { $_.CPU -gt 100 }
Get-Service | Where-Object { $_.Status -eq "Running" }

# Comparison format
Get-Process | Where ProcessName -eq "notepad"
Get-Service | Where Status -eq "Stopped"

# OR logic and save to variable
$running = Get-Service | Where { $_.Status -eq "Running" }
```

---

## Custom Output

Create custom attributes and conditional output.

```powershell
# Conditional output
Get-Process | ForEach-Object {
    if ($_.ProcessName -eq "notepad") { "Found: $($_.Id)" }
}

# Custom properties
Get-Process | Select ProcessName, @{Name="Status"; Expression={
    if($_.Responding) {"OK"} else {"Not Responding"}
}}
```

---

## PowerShell Switches

Switch statements for flow control.

```powershell
$process = "notepad"
switch ($process) {
    "notepad"  { "Text Editor" }
    "calc"     { "Calculator" }
    default    { "Unknown" }
}

Get-Command *process*                 # Find commands with "process"
```

---

## Help System

PowerShell's built-in help system.

```powershell
Get-Help Get-Process                  # Help for cmdlet
help *service*                       # Find commands with "service"
Get-Help Get-Process -Examples        # Show examples
Clear-Host                           # Clear screen (cls)
```

---

## Quick Reference

### Common Cmdlets
| Cmdlet | Description |
|--------|-------------|
| `Get-Member` | Show object properties/methods |
| `Select-Object` | Choose specific properties |
| `Where-Object` | Filter objects |
| `ForEach-Object` | Process each object |

### Extended Properties
| Type | Description |
|------|-------------|
| **ScriptProperty** | Value from script execution |
| **AliasProperty** | Alternate name for property |
| **NoteProperty** | Static value property |

### Key Variables
| Variable | Usage |
|----------|-------|
| `$_` | Current pipeline object |
| `$PSItem` | Same as `$_` |

---

## Related Topics
- Object-Oriented PowerShell
- Pipeline Processing
- Advanced Filtering

> **Note:** Fundamental PowerShell object manipulation for CSI-230/SYS-320.