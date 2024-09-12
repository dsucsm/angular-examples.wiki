## Sample Angular Examples  
  
  
  
  
# vscode default terminal settings  

1. Edit the user settings.json file located at : C:\Users\\{user}\AppData\Roaming\Code\User  
2. Configure the integrated windows profiles  
<pre>
  "terminal.integrated.profiles.windows": {
        "pwsh": {
            "path": "pwsh",
            "icon": "terminal-powershell"
        },
        "cmd": {
            "path": "< replace it with the cmd terminal path >",
            "icon": "terminal-cmd"
        },
        "bash": {
            "path": "< replace it with the bash terminal path >",
            "icon": "terminal-bash"
        },
    },
</pre>  
   

3. Set the default profile e.g. cmd, bash, pwsh etc  
<pre>
"terminal.integrated.defaultProfile.windows": "bash",
</pre>
