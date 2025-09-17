<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Introduction to Bash and PowerShell</h1>
<p><strong>Course:</strong> CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting</p>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#course-overview">Course Overview</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#operating-systems-review">Operating Systems Review</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#linux-and-bash">Linux and Bash</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#windows-and-powershell">Windows and PowerShell</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#powershell-basics">PowerShell Basics</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#execution-policies">Execution Policies</a></li>
<li><a href="https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#quick-reference">Quick Reference</a></li>
</ul>
<hr>
<h2>Course Overview</h2>
<p><strong>Objective:</strong> Automate systems administration using PowerShell and Bash scripting.</p>
<p><strong>Focus:</strong> Process monitoring, connectivity testing, cross-platform automation.</p>
<hr>
<h2>Operating Systems Review</h2>
<p>Operating system acts as layer between hardware and applications.</p>
<pre><code>User → Application → Operating System → Hardware
</code></pre>
<hr>
<h2>Linux and Bash</h2>
<p><strong>Linux:</strong> Open-source OS family based on Linux kernel (Linus Torvalds, 1991).</p>
<p><strong>Distributions:</strong> Ubuntu, Kali (Debian family), Fedora (Red Hat family), SUSE, Arch.</p>
<h3>Bash Shell</h3>
<pre><code class="language-bash">whoami                    # Current user
ls -la                   # List files
cd /path                 # Change directory
pwd                      # Current directory
</code></pre>
<p><strong>Bash = Bourne-Again SHell</strong> (pun on Stephen Bourne's shell)</p>
<h3>Shell Scripts</h3>
<pre><code class="language-bash">#!/bin/bash
echo "Hello, World!"
date
ls -l
</code></pre>
<p>Scripts automate repetitive tasks and can run with/without user input.</p>
<hr>
<h2>Windows and PowerShell</h2>
<p><strong>Windows:</strong> Microsoft OS family built on NT kernel.</p>
<p><strong>PowerShell Evolution:</strong> Microsoft Shell → Windows PowerShell → PowerShell Core → PowerShell</p>
<p><strong>Features:</strong> Cross-platform, object-oriented, combines CLI + scripting + configuration.</p>
<hr>
<h2>PowerShell Basics</h2>
<p><strong>ISE:</strong> Integrated Scripting Environment with GUI, syntax highlighting, debugging.</p>
<h3>Variables</h3>
<pre><code class="language-powershell">$name = "John"               # String
$age = 25                    # Number
$services = Get-Service      # Object
Write-Host "Name: $name"     # Display
</code></pre>
<h3>Commands</h3>
<pre><code class="language-powershell">dir                          # List (old CMD)
Get-ChildItem               # List (PowerShell)
cls / Clear-Host            # Clear screen
Get-Alias                   # Show command aliases
</code></pre>
<h3>Paths</h3>
<pre><code class="language-powershell">C:\Scripts\script.ps1       # Windows style
C:/Scripts/script.ps1       # Cross-platform (recommended)
</code></pre>
<hr>
<h2>Execution Policies</h2>
<p>Control script execution for security.</p>
<pre><code class="language-powershell">Get-ExecutionPolicy                    # Check current policy
Set-ExecutionPolicy RemoteSigned      # Set policy (admin required)
</code></pre>
<p><strong>Policy Types:</strong></p>
<ul>
<li><strong>AllSigned:</strong> All scripts must be signed (high security)</li>
<li><strong>RemoteSigned:</strong> Remote scripts signed, local can run (recommended)</li>
<li><strong>Bypass:</strong> No restrictions (low security)</li>
</ul>
<hr>
<h2>Quick Reference</h2>
<h3>Command Comparison</h3>

Task | Bash | PowerShell
-- | -- | --
List files | ls | dir / Get-ChildItem
Clear screen | clear | cls / Clear-Host
Current user | whoami | whoami / $env:USERNAME


<h3>File Extensions</h3>
<p><strong>Bash:</strong> <code>.sh</code> | <strong>PowerShell:</strong> <code>.ps1</code></p>
<hr>
<h2>Related Topics</h2>
<ul>
<li>Advanced Scripting, Cross-Platform Automation, System Administration</li>
</ul>
<blockquote>
<p><strong>Note:</strong> Foundation concepts for CSI-230/SYS-320.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># Introduction to Bash and PowerShell

**Course:** CSI-230/SYS-320 - Linux/Unix Programming, Automation and Scripting

## Table of Contents
- [[Course Overview](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#course-overview)](#course-overview)
- [[Operating Systems Review](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#operating-systems-review)](#operating-systems-review)
- [[Linux and Bash](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#linux-and-bash)](#linux-and-bash)
- [[Windows and PowerShell](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#windows-and-powershell)](#windows-and-powershell)
- [[PowerShell Basics](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#powershell-basics)](#powershell-basics)
- [[Execution Policies](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#execution-policies)](#execution-policies)
- [[Quick Reference](https://claude.ai/chat/718f34d0-71ba-4bdb-b2c4-c4f36b2136c1#quick-reference)](#quick-reference)

---

## Course Overview

**Objective:** Automate systems administration using PowerShell and Bash scripting.

**Focus:** Process monitoring, connectivity testing, cross-platform automation.

---

## Operating Systems Review

Operating system acts as layer between hardware and applications.

```
User → Application → Operating System → Hardware
```

---

## Linux and Bash

**Linux:** Open-source OS family based on Linux kernel (Linus Torvalds, 1991).

**Distributions:** Ubuntu, Kali (Debian family), Fedora (Red Hat family), SUSE, Arch.

### Bash Shell
```bash
whoami                    # Current user
ls -la                   # List files
cd /path                 # Change directory
pwd                      # Current directory
```

**Bash = Bourne-Again SHell** (pun on Stephen Bourne's shell)

### Shell Scripts
```bash
#!/bin/bash
echo "Hello, World!"
date
ls -l
```

Scripts automate repetitive tasks and can run with/without user input.

---

## Windows and PowerShell

**Windows:** Microsoft OS family built on NT kernel.

**PowerShell Evolution:** Microsoft Shell → Windows PowerShell → PowerShell Core → PowerShell

**Features:** Cross-platform, object-oriented, combines CLI + scripting + configuration.

---

## PowerShell Basics

**ISE:** Integrated Scripting Environment with GUI, syntax highlighting, debugging.

### Variables
```powershell
$name = "John"               # String
$age = 25                    # Number
$services = Get-Service      # Object
Write-Host "Name: $name"     # Display
```

### Commands
```powershell
dir                          # List (old CMD)
Get-ChildItem               # List (PowerShell)
cls / Clear-Host            # Clear screen
Get-Alias                   # Show command aliases
```

### Paths
```powershell
C:\Scripts\script.ps1       # Windows style
C:/Scripts/script.ps1       # Cross-platform (recommended)
```

---

## Execution Policies

Control script execution for security.

```powershell
Get-ExecutionPolicy                    # Check current policy
Set-ExecutionPolicy RemoteSigned      # Set policy (admin required)
```

**Policy Types:**
- **AllSigned:** All scripts must be signed (high security)
- **RemoteSigned:** Remote scripts signed, local can run (recommended)
- **Bypass:** No restrictions (low security)

---

## Quick Reference

### Command Comparison
| Task | Bash | PowerShell |
|------|------|------------|
| List files | `ls` | `dir` / `Get-ChildItem` |
| Clear screen | `clear` | `cls` / `Clear-Host` |
| Current user | `whoami` | `whoami` / `$env:USERNAME` |

### Variables
| System | Syntax | Example |
|--------|--------|---------|
| **Bash** | `$var` | `name="John"` |
| **PowerShell** | `$var` | `$name = "John"` |

### File Extensions
**Bash:** `.sh` | **PowerShell:** `.ps1`

---

## Related Topics
- Advanced Scripting, Cross-Platform Automation, System Administration

> **Note:** Foundation concepts for CSI-230/SYS-320.