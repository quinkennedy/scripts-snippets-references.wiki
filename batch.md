####get script directory:
`set pwd=%~dp0`

`cd /d "%~dp0"`

####activate Admin account and allow for password-less login:
```
net user administrator password
net user administrator /active:yes
runas /user:administrator /savecred "whoami"
```
Then you can call programs as administrator as follows: `runas /user:administrator /savecred "[COMMAND]"`

The initial 3 lines need to be run as administrator, I used the next script for that...

####launch something with administrator UAC prompt:
```
@if (1==1) @if(1==0) @ELSE
@echo off&SETLOCAL ENABLEEXTENSIONS
>nul 2>&1 "%SYSTEMROOT%\system32\cacls.exe" "%SYSTEMROOT%\system32\config\system"||(
    cscript //E:JScript //nologo "%~f0" %*
    @goto :EOF
)
FOR %%A IN (%*) DO (
    "%%A"
)
@goto :EOF
@end @ELSE
args = WScript.Arguments;
newargs = "";
for (var i = 0; i < args.length; i++) {
    newargs += "\"" + args(i) + "\" ";
}
ShA=new ActiveXObject("Shell.Application");
ShA.ShellExecute("cmd.exe","/c \""+WScript.ScriptFullName+" "+newargs+"\"","","runas",5);
@end
```
Then you launch the program like: `runas-admin.bat "notepad" "cmd"`