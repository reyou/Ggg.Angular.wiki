### vscode-recipes/Angular-CLI at master · microsoft/vscode-recipes
Url:	https://github.com/microsoft/vscode-recipes/tree/master/Angular-CLI

### Debugging Angular CLI Applications in Visual Studio Code ― Scotch.io
  * Url:	https://scotch.io/tutorials/debugging-angular-cli-applications-in-visual-studio-code

**startProject.ps1**
```
Set-Location .\SportsStore
ng serve --port 3000 --open
Set-Location .\..
```

**.vscode\launch.json**
```
{
  // Use IntelliSense to learn about possible attributes.
  // Hover to view descriptions of existing attributes.
  // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
  "version": "0.2.0",
  "configurations": [
    {
      "type": "chrome",
      "request": "launch",
      "name": "Launch Chrome",
      "url": "http://localhost:3000",
      "webRoot": "${workspaceFolder}/SportsStore"
    }
  ]
}

```