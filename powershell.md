####sleep:
`Start-Sleep -milliseconds 100`

####send keypress:
```
Add-Type -AssemblyName System.Windows.Forms
[System.Windows.Forms.SendKeys]::SendWait("z")
```

####bring program to front:
```
Add-Type @"
  using System;
  using System.Runtime.InteropServices;
  public class Tricks {
     [DllImport("user32.dll")]
     [return: MarshalAs(UnmanagedType.Bool)]
     public static extern bool SetForegroundWindow(IntPtr hWnd);
  }
"@
$h = (Get-Process [PROGRAM_NAME]).MainWindowHandle
[Tricks]::SetForegroundWindow($h)
```
