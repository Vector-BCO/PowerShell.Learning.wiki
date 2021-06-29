[Goto topics list](https://github.com/Vector-BCO/PowerShell.Learning/wiki)

# Links and books
## Basic help
[Help about_regular_expressions](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_regular_expressions?view=powershell-7)

## Great book about regular expressions
[Jeffrey E.F. Friedl "Mastering Regular Expressions" \[O'Reilly\]](https://www.oreilly.com/library/view/mastering-regular-expressions/0596528124/)

## Cool article which describe how regex work in PowerShell
[Kevin Marquette Blog](https://powershellexplained.com/2017-07-31-Powershell-regex-regular-expression/)

## Online helper
[regex101](https://regex101.com/)

## Ready to use regex Library
[regexlib](http://regexlib.com/)

# Cmdlets, comparison operators, \[regex\] class, variable $Match
## Select-String -Pattern 'Exp1'
https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/select-string?view=powershell-7

## -match -replace -split и -cmatch -creplace -csplit 
https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_comparison_operators?view=powershell-5.1

## \[regex\] class
https://docs.microsoft.com/en-us/dotnet/api/system.text.regularexpressions.regex?view=netcore-3.1

## Methods "String": .Match(), .Split(), .Replace()
```PowerShell
"" | Get-Member
```