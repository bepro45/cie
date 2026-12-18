Maven jar..
File exp-> this pc-> c-> program files-> java-> jdk21-> bin-> java-> copy as path
Paste in cmd->  -jar Jenkins.war drag(c:\users\name\downloads\jenkins.war
Browser-> localhost:8080 

Create the Java class
In the Project panel:
1. Expand src.
2. Expand main.
3. Right-click java.
4. Select New → Package.
5. Enter:
com.example
6. Right-click the new package.
7. Select New → Java Class.
8. Name it App.
Paste this code:

package com.example;

public class App {
    public static void main(String[] args) {
        System.out.println("Hello World!");
        System.out.println("My First Maven Application");
    }
}

Step 3: Check pom.xml
Open pom.xml. Make sure it has the basic Maven configuration:


<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>JavaMavenApp</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-jar-plugin</artifactId>
                <version>3.4.2</version>
            </plugin>
        </plugins>
    </build>

</project>

If you selected JDK 21, change both 17 values to 21.
Step 4: Run the application
1. Open App.java.
2. Click the green Run button beside main().
3. Check the Run console.
Expected output:
Hello World!
My First Maven Application

Step 5: Build using Maven
Open the IntelliJ Terminal at the bottom.

Run:
mvn clean package

If successful, Maven will create a target folder.
Step 6: Push to GitHub
First, create a repository called JavaMavenApp on GitHub.

Then open IntelliJ Terminal and execute:
git init
git add .
git commit -m "Initial Maven project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/JavaMavenApp.git
git push -u origin main
Replace YOUR_USERNAME with your GitHub username.

In Jenkins->name-> freestyl-> git-> repository url-> main/master match->build step-> man clean install-> apply save-> build now
