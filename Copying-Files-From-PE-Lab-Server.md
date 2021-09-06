## Purpose
To easily copy your files from the PE lab server to your computer at the end of the lab session.

## How to do it?
1. Using `Windows Explorer`, go the the directory you want your files to be copied to
1. Hold `Shift` key and right-click, then select `Open PowerShell window here`
1. (Alternatively, you may open `cmd` and then `cd` to the desired directory)
1. Type `scp plabxxxx@pexxx:* .` (please fill in the xxx according to your account slip) and press `Enter`)
1. When prompted, enter your password for your PE Lab server (refer to account slip again)
1. Done! All files are copied form PE Lab server to your computer

#### Assumptions
* You are using Windows
* You used Command Prompt (cmd) or PowerShell to ssh into the PE lab server (Untested for other methods)

## Notes
* Contributions are welcomed, especially in the Mac section.
* UNIX & Mac users may attempt to adapt this method for their respective OS, since the logic should be similar.
* Expert Tip: you can help automate this typing process by creating your own script file (like `.bat` for Windows)