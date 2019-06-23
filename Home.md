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
Function docc {&"c:\Program Files\Docker\Docker\Resources\bin\docker.exe" container $Args}
Function doci {&"c:\Program Files\Docker\Docker\Resources\bin\docker.exe" image $Args}
```

Getting network timeouts when pull images etc?  Open up Docker network settings and change DNS to a public DNS (e.g. 8.8.8.8)

## Vim related notes

Vim will try and use the value of $HOME, which may not be available
if your Windows Profile had your home directory as a mapped networked drive.
Set the Windows Environment variables `$VIM=$USERPROFILE\.vim` (make sure you create the `.vim` directory.
and `$VIMRUNTIME=<Vim Install Dir>` (e.g. `C:\Program Files (x86)\vim\vim80`).
 
Make sure that the installed version of vim is in the PATH before any versions installed
by tools like Git. Use the command `get-command vim` to discover which binary is being run.

## Apt package manager notes

Update Debian sources

```
deb http://deb.debian.org/debian stretch main contrib non-free
deb http://deb.debian.org/debian stretch-updates main contrib non-free
deb http://security.debian.org/debian-security/ stretch/updates main contrib non-free
deb http://ftp.debian.org/debian stretch-backports main contrib non-free
```

# Using WSLENV

https://devblogs.microsoft.com/commandline/share-environment-vars-between-wsl-and-windows/

# Windows Terminal

Is Powershell running inside Windows Terminal? https://twitter.com/r_keith_hill/status/1142871145852440576
 
