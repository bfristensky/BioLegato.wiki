# BioLegato Development Protocols

## Creating a new release

### Changing the version number

In NetBeans, the version number is set in three files. 

**src/ants.properties**

`app.version=1.0.6`

During a build, the ant script tells ant to replace variables in the source
code such as @VERSION@ with the values from this file. New .java files are
created in a number of build directories, and these are the java files
that actually get compiled.

**src/nbproject/project.xml**

There are two lines where this needs to be changed. Both look like

`            <name>BioLegato-1.0.6/name>`

**src/nbprojects/nbjdk.xml**

`<project basedir=".." name="BioLegato-1.1.1">`

## Security

We want to ensure that each BioLegato release is safe for the end user and for the developer. We need to establish best practices for code review and code scanning to prevent, for example, Trojan horses or security leaks from being included in a Jar file.

