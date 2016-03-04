Welcome to the iosOpenDevInstallTools wiki!
http://blog.csdn.net/u013583789/article/details/50396747 English Version

before:my english not well ,however,I'll try to clearly show the solution of how to install iOSOpenDev on Mac OS X 11 and Xcode 7

here is the complete solution

1.You need to install MacPorts from the http://www.macports.org/install.php,choose you OS X Version to Download Wait for the install finish

2.open terminal and input sudo port -v self update for update

3.install DPKG,input this in terminal sudo port -f install dpkg

4.install Theos , check this: http://iphonedevwiki.net/index.php/Theos/Setup I recommend to install on /opt/theos,it's official recommend location too

when you were install , don't execute official git statement /* don't USE THIS Using git: git clone git://github.com/DHowett/theos.git $THEOS Alternatively, you can use svn, if you prefer: svn co http://svn.howett.net/svn/theos/trunk $THEOS */ but try this git clone -b stableversion https://github.com/haorenqq/theos/ $THEOS

it's a branch by "逍遥笛子" because the latest theos version not support iosOpendev(losing file),so you need to git this theos for install

attention:

before to download ldid,there has some problem

1).default ldid folder NOT include OpenSSL folder ,but make.sh file has "#include "statement so you need to download this attachment and open it

http://dl.download.csdn.net/down11/20151228/1fc7f6cd1e708ddc2a66681c99bfa1f9.zip?response-content-disposition=attachment%3Bfilename%3DiosOpenDev安装附件-新.zip&OSSAccessKeyId=9q6nvzoJGowBj4q1&Expires=1457067723&Signature=F12uvVMffURjn74G9vjfbaH%2BFdQ%3D

in attachment,there has an folder which name is openssl , copy it to ldid folder

2). make.sh file is specify a version of Xcode,so when you input "./make.sh" on the terminal ,it will report error. solution is open make.sh,find out those line

sudo xcode-select --switch /Applications/Xcode5***.app

and clear The number after the Xcode.app,just like this

sudo xcode-select --switch /Applications/Xcode.app (change to you Xcode name in Applications folder)

or you can use attachment make.sh to replace the same file on the ldid folder

5.open attachment folder, and open Specifications folder, it should has 8 files there has four files begin with name iPhoneOS , put those files to

/Applications/Xcode/Content/Developer/Platforms/IphoneOS.platform/Developer/Library/Xcode/Specifications (if there not have the folder,just create a folder)

and the other four files begin with name ，iPhone Simulator,put those files to /Applications/Xcode/Content/Developer/Platforms/iPhoneSimulator.platform/Developer/Library/Xcode/Specifications (if there not have the folder,just create a folder)

after that,create a folder name usr ,and create a folder name bin in usr put the usr folder to /Applications/Xcode/Content/Developer/Platforms/iPhoneSimulator.platform/Developer/

after you create,there should had path like this: /Applications/Xcode/Content/Developer/Platforms/iPhoneSimulator.platform/Developer/usr/bin

The other error you could check this page: https://github.com/kokoabim/iOSOpenDev/wiki/Troubleshoot

6.after that,you could start to install iOSOpenDev.pkg good luck!