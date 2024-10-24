# How to switch java version
#### Authors: Armaan, Aditi
#### Date: 9/12/24

# Steps
## Install Java
1. Install java from here https://jdk.java.net/archive/
    - For Mac: download Arm 64 if you are using a M-series chip, otherwise download x64
2. If your computer is currently on a version of java other than 17 follow the below steps 
    - This step does not apply if this is the first time downloading java


## Mac:
2. open terminal
3. `sudo mv downloads/jdk-<version>.jdk /Library/Java/JavaVirtualMachines/jdk-<version>.jdk` to move the java into the correct path
4. https://medium.com/@devkosal/switching-java-jdk-versions-on-macos-80bc868e686a 
    - use `/usr/libexec/java_home -V` to make sure that your java is in the correct place
5. `touch .zshrc`
6. `nano .zshrc`
7. add: 
<img width="675" alt="Screenshot 2024-10-23 at 5 31 01 PM" src="https://github.com/user-attachments/assets/ec9d2ac3-3226-4ced-bb4b-bad18c777bf7">
and change 1.8 to 17.0.x

8. Save, quit, check with `java -version`
- if you get a malware popup go to privacy and settings in your settings and approve the jdk
- switch to open ~/.zshrc if it doesn't permanently set using open ~/.bash_profile

## Windows: 
2. https://www.happycoders.eu/java/how-to-switch-multiple-java-versions-windows/
