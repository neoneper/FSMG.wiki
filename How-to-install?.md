FSMG uses the XNode framework. Before of install this pack, it is necessary to have XNode also installed in your project. It is possible to install both packages through the Unity PackageManager.
[XNode](https://github.com/neoneper/xNode)

### Install Git from git page adress.
It is important to have some version of git installed on your computer.
[Git download page](https://git-scm.com/downloads)
### From Unity 2019.3+:
- To Choice Add PackageManager from URL:
![PackageManager](https://i.gyazo.com/278ed62a86f06aa9c37c3f5910e03dc2.png)
- If you have not installed xNode previously, do this now, paste: https://github.com/neoneper/xNode.git
- And now Paste this respository clone adress: https://github.com/neoneper/FSMG.git

### From Unity Previous versions:
Find and edit the (mainifest) file at root folder of the your project.

Paste this:
If you have not installed xNode previously, do this now:
`"com.github.siccity.xnode": "https://github.com/neoneper/xNode.git",`
And FSMG Pack:
` "com.neoneper.fsmg": "https://github.com/neoneper/FSMG.git",`
Save and go to your unity project. The package will be installed automaticaly.



