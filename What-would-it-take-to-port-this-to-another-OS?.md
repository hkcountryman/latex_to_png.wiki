## Analysis of setup.sh: Dependencies

### What setup.sh does on Debian Linux
The primary reason this program only runs on Debian-based Linux is its dependencies. Sure, some of the code would need to be rewritten to work on Windows or OSX, but I wrote it to work on Linux because I wanted to take advantage of the Debian package manager apt. The [setup.sh script](https://github.com/hkcountryman/latex_to_png/blob/main/setup.sh) uses apt to install the following:
  - [python3-tk](https://packages.ubuntu.com/search?keywords=python3-tk&searchon=names&exact=1&suite=all&section=all): So we can use Tkinter for the GUI. I'm gonna be honest; I had a terrible time getting this working but that's probably just poor Googling on my part.
  - [poppler-utils](https://packages.ubuntu.com/search?keywords=poppler-utils&searchon=names&exact=1&suite=all&section=all): To manipulate PDFs.
  - [texlive-latex-base](https://packages.ubuntu.com/search?keywords=texlive-latex-base&searchon=names&exact=1&suite=all&section=all): Most basic LaTeX packages.
  - [texlive-latex-extra](https://packages.ubuntu.com/search?keywords=texlive-latex-extra&searchon=names&exact=1&suite=all&section=all): Some additional LaTeX packages.
  - [texlive-extra-utils](https://packages.ubuntu.com/search?keywords=texlive-extra-utils&searchon=names&exact=1&suite=all&section=all): Some essential LaTeX utilities.

### Other Linux distros
Looking at setup.sh, it's obvious the easiest port would be to a non-Debian-based Linux distro. Rather than using ```apt```, we'd have to use that distro's package manager and cross our fingers that the packages exist for that distro, but it would theoretically be trivial to rewrite the shell script.
  - [python3-tk](https://tkdocs.com/tutorial/install.html#installlinux): This looks like the place I should have started looking when I was trying to get Tkinter working, but I have not yet tried these instructions.
  - poppler-utils: My useless advice is to Google "poppler-utils [your package management system/distro here]" because there are way too many things that aren't Debian, and I've never used any of them.
  - [texlive stuff](https://www.tug.org/texlive/pkginstall.html): Once again I have little in the way of good advice, but the [TeX Users Group](https://tug.org/) has this great source that mentions installing packages on Linux with all kinds of package managers right at the top!

### Windows
I understand Windows has batch scripts instead of bash scripts. I don't know how they work. Thanks for coming to my TED Talk.

Oh, and I don't know if installing any of this can be automated or if it would need lengthy manual install instructions. That's because I'm lazy and don't want to boot Windows and think about this stuff.
  - python3-tk: If you install the latest Python from Microsoft store, it will come with Tkinter. To verify everything is working, open PowerShell to call the Tkinter test window. Your shell will look something like this:
```
$ python
Python 3.9.1 (tags/v3.9.1:1e5d33e, Dec  7 2020, 17:08:21) [MSC v.1927 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>> import tkinter
>>> tkinter._test()
```
  - [poppler-utils](http://blog.alivate.com.au/poppler-windows/): Download the latest binary from here. At the time of writing that's poppler-0.68.0_x86. Now, run 7zip as an administrator and navigate to your downloads. Select the binary and extract it to C:\Program Files. Go ahead and find the install you just extracted. Look for bin (should be something like C:\Program Files\poppler-0.68.0_x86\poppler-0.68.0\bin). Next, hit the Windows key to get the start menu and start typing "edit the system environment variables" to find the relevant control panel window. A window called "System Properties" should pop up. Click on "Environment Variables" at the bottom to open a new window. Look under "System variables" for the word "Path," highlight it, and hit the "Edit" button. In the window that pops up, hit "New" and paste the path to bin into the text field that appears. Now hit "OK" on all windows and open a new PowerShell. You should be able to call various poppler-utils commands. To test, try typing ```pdf``` into PowerShell and tab-completing. For me, it fills in ```pdfdetach.exe```.
  - [texlive stuff](https://tug.org/texlive/windows.html): Installing this is absolutely terrible. It took about two hours to finish for me and as far as I can tell there isn't a way to install only the few modules we really need, but I'm never really sure what's going on in Windows so I may be wrong. You can get the executable from [here](https://tug.org/texlive/acquire-netinstall.html). Then follow the instructions [here](https://tug.org/texlive/windows.html), which will also direct you to the [documentation](https://tug.org/texlive/doc/texlive-en/texlive-en.html#x1-180003.1.3). It's not clear to me whether it's something that can be run from the shell, which is kind of critical. I'll probably get around to checking.

### OSX
From what I remember, OSX bash scripts are pretty straightforward, but again, I don't know how much of this can be installed from the command line with an easy, automated process.
  - [python3-tk](https://tkdocs.com/tutorial/install.html#installmac): This looks like the place I should have started looking when I was trying to get Tkinter working, but I have not yet tried these instructions.
  - [poppler-utils](https://formulae.brew.sh/formula/poppler): This allegedly works. I don't own a Mac so I wouldn't be able to check.
  - [texlive stuff](https://tug.org/mactex/): This is [recommended on the TUG website](https://tug.org/texlive/quickinstall.html) but I have no idea how it works and no way to try it out at the moment.

## Analysis of setup.sh: The symlink
So this is what enables us to call the executable from anywhere in the file system, without the .py extension. To my knowledge, adding all the modules to /usr/local and linking to usr/local/latex_to_png/ltxpng.py from /usr/local/bin should work on any Linux machine. I don't know anything about how to accomplish this in Windows or OSX and I'm not prepared to research that at this time. It's just really low priority and I don't even have a Mac to test it on. If those last few lines of setup.sh didn't exist, the program would still work; it would just need to be called by its path.

## The problems that would be really annoying to fix
Basically, I execute shell commands from within my python code. Any module in which you see ```import subprocess``` up at the top is gonna have these commands. I would guess that these commands work on a Mac (that is, if the aforementioned packages work on a Mac, and can be called from the shell in the same way...) but who knows? Someone with a Mac, probably, so unfortunately not me. For Windows, though, the commands would probably have to be largely rewritten.

Also, don't yell at me, but I think maybe the file paths I reference in the program won't work on Windows. I'm going to be reworking them in an update and I'll do my best to probably fix them while I'm doing that, but I will not claim that they definitely work because

<ol type="a">
  <li>the whole program doesn't even work on Windows so it's not like I'm currently testing it on Windows, and</li>
  <li>I don't feel like booting up Windows and playing with file IO things just so I can confidently say that my program, which does not work on Windows, would probably work on Windows if I fixed all the other reasons it doesn't work on Windows.</li>
  <li>Also it's Windows and you can't trust it to do what you want it to do.</li>
</ol>