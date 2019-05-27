## **Installing Java**

## Java 8
Due to the Oracle changing terms of use for Java 8, we offer the following solution:

**Use Java 11 (installation guide is below)**

This solution suggests that the user has Java 8 archive

unzip archive

then use script
```
sudo update-alternatives --install "/usr/bin/java" "java" "/srv/jdk1.8.0_211/bin/java" 1

sudo update-alternatives --install "/usr/bin/javac" "javac" "/srv/jdk1.8.0_211/bin/javac" 1

sudo update-alternatives --install "/usr/bin/javaws" "javac" "/srv/jdk1.8.0_211/bin/javaws" 1

sudo update-alternatives --config java

/srv -  folder containing unzipped Java archive.
```
## Java 11
Scripts for Java 11 installation
```
sudo add-apt-repository ppa:linuxuprising/java

sudo apt-get update

sudo apt-get install oracle-java11-installer

sudo apt-get install oracle-java11-set-default
```
Uninstall:
```
sudo apt-get remove oracle-java11-installer
```
## Installation of the Credits software.

Download tar file for OS Linux 64:
```
[TestNet for Linux](https://credits.com/Content/file_users/Credits_Node_linux_x64_ver_4.2.412.3_test.tar.gz)

[MainNet for Linux](https://credits.com/Content/file_users/Credits_Network_for_Linux_x64_4_2_410.tar.gz)
```
After downloading the archive (e.g. Credits_Network_for_Linux_x64_4_2_410.tar.gz), you should unzip it to a user specified folder (e.g. ~/temp”). Results are displayed on the figure below:

![](https://lh6.googleusercontent.com/ddVVVvWnZcblthvTfL2tEaOeumCApuut8YpEs5mqqvr7aifFFI2JrO36t8dTqJ4_0dU2OgiOpy7zOtqgRCA2Q2k_8kCnluJU7Oge-UUOhxlVaYbgn-IBOfIuRTq8XhiHYqgw7kLt)

Then we move to “client” folder and check its contents:

![](https://lh4.googleusercontent.com/Ze2umE63-cyP_R-TubQ4LkQFBqyUFF4QCcU1O4bsXaQR37-MvuJDnVMfDp00NMohAhUa-oAcrNNtBQY8h9hxK7jhSBOsCx85bpTENWs40uvUjkwru73TEkueOg9-61-RYhQnibon)

Node launching parameters “./client” are in the configuration file “config.ini” where user specifies signal server, input and output ports and whether or not IPv6 protocol is used.

To launch the node in the folder where you unzipped the archive you should type “./client” in the terminal:

![](https://lh3.googleusercontent.com/zpfkWD5Qlm0GwIG8M7tvE5rRWrfLOhI2awWCnZrR7kr7gSoq_WkGN0xS9Ug99nMn4pNzrmz_DcucSwJP-7ddI6Iumy3WZ3jp1gVPO0e35cSJEm5FwUZHXSDX2zEQ-9Gvf4FRhuDi)

Upon the first launch of the node (client.exe), users will be offered to create a new node public key (press button “g”), or quit (press button “q”) as displayed on the figure below:

![](https://lh6.googleusercontent.com/jeu8-HLElhhDVYPTOghpuIXBkTwUitYFpctNwaso7e83L95GS0sG7hSu85nGWdC9n1WM8keCy3lcMfcXBNjftecv3HgyXCR2pTf5Uq49gtHHfMVDGFKWhLshVl0Y0kjK6a4aRBz2)

## When selecting option 1 (Private key encryption)

![](https://lh3.googleusercontent.com/917ry60L91e45U_VKzkiPjQAuWpHpP33_xUuzFuh0ORyAYdsWn2iD9PzV3s7IodkAXVBDkKrhvf00Hvdn19fsXEm6T1kkIe5zFaqP8CLJUUM14R_-mZrMr1OF8XQgDRSMuOcX2ID)

Then input password to generate keys and press “Enter”.

## When selecting option 2 (Without private key encryption)

![](https://lh3.googleusercontent.com/L-I36ST3HREhwfcua7s6zx5CCVOQ9g92mthaHybbT0yB0k1XCnb9nZ670ORrENl4eJwn8WLqeVLuRMwQGGS6ucRb8mL53PZGmRjEm7tStS5rkkil6n7j2uarOGkai4063WvSR38J)

Keys are generated without entering the password. After that, the node will try to connect to the network.

Successful connection is displayed on the figure below:

![](https://lh3.googleusercontent.com/O5z9rbaabm6SvAienyb53o4Jgv4Gk3mZeRWHJbKa--2XG7J2FQkJ9QRUtfb6QqXfqCPNVlBI_4546LyIohFsNqm4XTRuo_BWb95YK4uHhmZB1n2zDHz-eiAY7ZHl_ZnLsOObSja-)

## Launching Credits Software Components

Node
```
./client
```

Executor
```
java -jar contract-executor.jar
```
Wallet
```
java -jar wallet-desktop.jar
```


