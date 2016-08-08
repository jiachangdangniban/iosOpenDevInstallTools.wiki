Welcome to the iosOpenDevInstallTools wiki!
http://blog.csdn.net/u013583789/article/details/50396747 Chinese Version

Thanks for ashish1405,He write a new install wiki in https://gist.github.com/ashish1405/8744a1cf9d3d78af3a75559042f7eb54
There are few minor changes though in my steps,so you guys could check his wiki:)



Warning:the documents has a few minor error now, before he's(@ashish1405) agree, I will update this page , you could take look his first


before:my english not well ,however,I'll try to clearly show the solution of how to install iOSOpenDev on Mac OS X 11 and Xcode 7

here is the complete solution

1.You need to install MacPorts from the http://www.macports.org/install.php,choose you OS X Version to Download Wait for the install finish

2.open terminal and input **sudo port -v self update** for update

3.install DPKG,input this in terminal **sudo port -f install dpkg**

4.Install other tools:
a. Open terminal
b. install Theos , check this: **http://iphonedevwiki.net/index.php/Theos/Setup**
 I recommend to install on /opt/theos,it's official recommend location too

But when installing , don't execute official git statement  /* _DONT USE THIS git: git clone git://github.com/DHowett/theos.git $THEOS_
_Alternatively, you can use svn, if you prefer: **svn co http://svn.howett.net/svn/theos/trunk $THEOS/** _ */

but try this **git clone -b stableversion https://github.com/haorenqq/theos/ $THEOS**

(it's a branch by "逍遥笛子" because the latest theos version not support iosOpendev(losing file),so you need to git this theos for install)

c.Build ldid:
*  Download **git clone git://git.saurik.com/ldid.git**
*  **cd ldid**
*  **git submodule update --init**

* default ldid folder NOT include OpenSSL folder ,but make.sh file has "#include "statement so you need to download this attachment and open it
**https://github.com/535064094/iosOpenDevInstallTools**

in attachment,there has an folder which name is openssl , copy it to ldid folder

*  make.sh file is specify a version of Xcode,so when you input "./make.sh" on the terminal ,it will report error. solution is open make.sh,find out those line

 **sudo xcode-select --switch /Applications/Xcode5***.app**

and clear The number after the Xcode.app,just like this

**sudo xcode-select --switch /Applications/Xcode.app** (change to you Xcode name in Applications folder)

or you can use attachment make.sh to replace the same file on the ldid folder

*  **./make.sh**
*  **cp -f ./out/ldid $THEOS/bin/ldid**

d. open attachment folder, and open Specifications folder, it should has 8 files there has four files begin with name **iPhoneOS** , put those files to

**/Applications/Xcode/Content/Developer/Platforms/IphoneOS.platform/Developer/Library/Xcode/Specifications** (if there not have the folder,just create a folder)

and the other four files begin with name ，**iPhone Simulator**,put those files to **/Applications/Xcode/Content/Developer/Platforms/iPhoneSimulator.platform/Developer/Library/Xcode/Specifications** (if there not have the folder,just create a folder)

create a folder name usr ,and create a folder name bin in usr put the usr folder to **/Applications/Xcode/Content/Developer/Platforms/iPhoneSimulator.platform/Developer/**

after that ,there should had path like this: **/Applications/Xcode/Content/Developer/Platforms/iPhoneSimulator.platform/Developer/usr/bin**

The other error you could check this page: https://github.com/kokoabim/iOSOpenDev/wiki/Troubleshoot

6.you could start to install iOSOpenDev.pkg good luck!