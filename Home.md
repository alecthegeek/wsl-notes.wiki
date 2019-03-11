## Useful links and info

https://youtu.be/Zi0eofqAkXU

https://blogs.msdn.microsoft.com/commandline/
OR
https://blogs.msdn.microsoft.com/commandline/tag/wsl/

https://nickjanetakis.com/blog/conemu-vs-hyper-vs-terminus-vs-mobaxterm-terminator-vs-ubuntu-wsl

https://docs.microsoft.com/en-us/windows/wsl/wsl-config


## Docker related notes

https://nickjanetakis.com/blog/setting-up-docker-for-windows-and-wsl-to-work-flawlessly

Useful aliases. Put in $enf:USERPROFILE\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1

```Powershell
Function f-docc {&"c:\Program Files\Docker\Docker\Resources\bin\docker.exe" container $Args}
Function f-doci {&"c:\Program Files\Docker\Docker\Resources\bin\docker.exe" image $Args}

Set-Alias -Name docc -Value f-docc
Set-Alias -Name doci -Value f-doci
```

## Vim related notes

Vim will try and use the value of $HOME, which may not be available
if you your Windows Profile had your home directory as a mapped networked drive.
Set $VIM=$USERPROFILE/.vim to fix this (make sure you create the .vim directory.
 