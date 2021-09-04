# Setting Up Java

We will be mainly using jdk-11 for CS2030!

## Steps (WSL/Ubuntu)  


1. Run the following command to download the following package 
which contains the `.deb` file for `jdk-11.0.8` 

```
wget -c https://builds.openlogic.com/downloadJDK/openlogic-openjdk/11.0.8%2B10/openlogic-openjdk-11.0.8%2B10-linux-x64-deb.deb
```

2. Install the package in order to have the Java Development 
kit installed in your system. 

```
sudo apt install ./openlogic-openjdk-11.0.8+10-linux-x64-deb.deb
```

## Steps (MacOS)

```
brew tap AdoptOpenJDK/openjdk
brew install --cask adoptopenjdk11
```
