## Purpose
To easily copy your files from the PE Nodes to your personal computer at the end of the lab session.

## How to do it?
<details>
<summary>Windows</summary>

1. Using `Windows Explorer`, go the the directory you want your files to be copied to
1. Hold `Shift` key and right-click, then select `Open PowerShell window here`
1. (Alternatively, you may open `cmd` and then `cd` to the desired directory)
1. Type `scp plabxxxx@pexxx:* .` (please fill in the xxx according to your account slip) and press `Enter`
1. When prompted, enter your password for your PE Nodes (refer to account slip again)
1. Done! All files are copied form PE Nodes to your computer

</details>

<details>
<summary>UNIX/Linux</summary>

1. Open your terminal (`Ctrl` + `Alt` + `T` for Ubuntu)
1. `cd` to the directory you want your files to be copied to
1. Type `scp plabxxxx@pexxx:* .` (please fill in the xxx according to your account slip) and press `Enter`
1. When prompted, enter your password for your PE Nodes (refer to account slip again)
1. Done! All files are copied form PE nodes to your computer

</details>

#### Assumptions
* You used some kind of terminal to SSH into the PE Nodes
* (Untested for [other methods](https://github.com/nus-cs2030/2122-s1/wiki/Setting-Up-Stu) of acessing PE Nodes)

## Notes
* Contributions are welcomed, especially in the Mac section.
* Mac users may attempt to adapt this method for their OS, since the logic should be similar.

<details>
<summary>Tips for advanced users</summary>

* Lazy to type? Create your own script file (like `.bat` for Windows)
* You can also modify the command to `scp plabxxxx@pexxx:* ./<Labxx>/` where `<Labxx>` is basically according to file structure you have on your PC.
Path is relative to where you `cd` to (or placed your script file)

</details>