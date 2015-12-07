To start working with Tralus, you should configure it on your computer. The configurations contains:
* Creating Database
* Creating Website on IIS
* Creating `TralusLocal\Win` and `TralusLocal\Web` folders

All these jobs are automated via some PowerShell scripts. To use it follow these instructions:

1. You should be admin on your computer.
2. Find PowerShell module scripts from: `Tralus/Scripts`: `Tralus.psd1` and `Tralus.psm1`
3. Run _PowerShell ISE_ (Run -> powershell_ise)
4. Import the module ([Repo] is the address of your repository): 
``` PowerShell
Set-ExecutionPolicy -ExecutionPolicy Unrestricted
Import-Module [Repo]\Tralus\Scripts\Tralus.psd1
C:
TralusBootstrap -Verbose
Set-ExecutionPolicy -ExecutionPolicy Default
```