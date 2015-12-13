The entry point to run a Tralus application is executing `Tralus.Shell.Win.exe` (for desktop application) or `Tralus.Shell.Web.dll` (for web application).

Tralus is organized in a way that you don't need to have source code for _Desktop Application_ or _Web Application_. All you need is to have `Tralus.Shell.Win.exe` and `Tralus.Shell.Web.dll`.

When you configure Tralus on your system, a `TralusLocal` folder will be created on your `%UserProfile%` like this:

```
%UserProfile%\TralusLocal
* Win
 * Tralus.Shell.Win.exe
* Web
 * bin
    * Tralus.Shell.Web.dll
    * [All other files]
 * web.config
 * Default.aspx
 * [All other files like Content, Scripts, Images]
```

To make a project affect Tralus, you should copy it to the proper folders. Adding following commands to the **Post Build Event** will do this automatically.

Post Build events:
``` PowerShell
powershell -noprofile -command "& {Copy-Item '$(TargetPath)' (Join-Path $HOME 'TralusLocal\win') -Force -Recurse}"
powershell -noprofile -command "& {Copy-Item '$(TargetPath)' (Join-Path $HOME 'TralusLocal\web\bin') -Force -Recurse}"
```