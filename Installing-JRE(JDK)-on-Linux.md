## Introduction
For the correct operation of Credits software, in particular Desktop Wallet app and Executor, it is necessary to have the following installed on the user's computer:

**JRE 8** (the minimum virtual machine implementation required to run Java applications without a compiler and other development tools. Consists of a virtual machine) or

**JDK 8** (free Java applications developer kit, distributed by Oracle Corporation (earlier Sun Microsystems) that includes Java compiler (javac), standard Java class libraries) version 1.8.

This article shows how to install these products on a computer with Ubuntu 16.04-18.04 operating system.

## Installation

Because Oracle has changed the terms of its Java implementation, the Ubuntu repository does not contain Oracle Java components. There is a PPA organized by the webupd8.org website containing a tool that will automatically check the version of Java on the Oracle site and compare it with the version installed on your computer. This allows you to bypass the restrictions imposed on the distribution of Oracle Java.
To add this repository and use the latest version of Java from the Oracle site, perform the following actions in the terminal:

sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer

In addition, this repository modifies dependencies of Java-based packages so that it is possible to safely remove OpenJDK from the system.

## Verifying installation

java -version

javac -version

![](https://lh5.googleusercontent.com/KFrcSNNCqZtNKoo8xJEvlpq2_S7XXgY7qp1GT875GH7cDll_7QiTR0XX8Pc1ytXWJpiH8QqAN35qMiEnE6hXM72VKm7-mpE2pzUh6f3VSMMXN9jhjbhJVYSV9xYA84AHJvK9mtM)

Launch of Credits Desktop Wallet app is shown below:

![](https://lh5.googleusercontent.com/TTAZaCNhKarkrMxD8RQrcp6WfkMtD35bgCZHziSO3vFzzjGxZKNzHt4zLmCCI0eQHq6SzfUdBnbyO7GCAuzKzooQzrEj2wsnkXYeFJ6ruJddAswcU-y1H-wO4qisKX0OxEJFmps)

![](https://lh5.googleusercontent.com/CtsSba5ahLa7UccZYEw4QF0nwDlHgQc1V2jfkrtFPMF3zdTGM-8H--JIogKZ-JOXTOkx060r73tc3egVwoDAdLX-Xlm1IBCth30YWkH2yKhCXnTIjoLZTEHrH02reG9BphIITI0)

and Executor utility:

![](https://lh5.googleusercontent.com/li7hSEBNucr8QzXABv39ZH_PDlQwmdOo6dMz2UG9D_s6GkN1QE9dq36KxawR7shgFRCP89a9jpF75fBDhng25Bg4mGbpOnIGHUQ1NyHuZosVAs8cP4uWe3OrzWwOvy8Vh8PrfqM)