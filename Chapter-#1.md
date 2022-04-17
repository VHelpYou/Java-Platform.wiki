## Introduction To Java.
**Java is a programming language and a platform. Java is a high level, robust, object-oriented and secure programming language.**
 > What is Platform ? <br/>
>  Any hardware or software environment in which a program runs, is known as a platform. Since Java has a runtime environment (JRE) and API, it is called a platform.

  
<img width="855" alt="image" src="https://user-images.githubusercontent.com/19195479/163727512-7b695b23-ec90-46c3-9a7c-567b70c8946c.png">


### High level overview of Java echo system

<img width="726" alt="image" src="https://user-images.githubusercontent.com/19195479/163727634-3c8c4287-402b-4b4e-8afa-a810924c09af.png">
 

<img width="789" alt="image" src="https://user-images.githubusercontent.com/19195479/163727715-ef427548-1778-4c6d-8b83-c3f35aa75907.png">

### Deep Insight to Platform and Environment. 

* What is JRE (Java Run Time Environment) ?
* JVM is Java virtual Machine 
<img width="626" alt="image" src="https://user-images.githubusercontent.com/19195479/163727801-8d46f35d-454e-41e6-9c84-225ccf1ebd08.png">

* What is JDK ( Java Development Kit ) ?

<img width="702" alt="image" src="https://user-images.githubusercontent.com/19195479/163727864-eed6f1d9-e92c-4582-bc4c-ab99baa6dd5e.png">

 ### How to install Java ?

[Install JDK](https://docs.oracle.com/en/java/javase/11/install/installation-jdk-microsoft-windows-platforms.html#GUID-61460339-5500-40CC-9006-D4FC3FBCFC0D) <br/>
[Video Tutorial ](https://www.youtube.com/watch?v=IJ-PJbvJBGs)

Java Command to verifying the Java is installed 
1. Go to Command Prompt ( CMD on Windows / Terminal on Mac)
2. Run `Java -version`
3. You should see the output as below <br/>
`java version "1.8.0_241"
Java(TM) SE Runtime Environment (build 1.8.0_241-b26)
Java HotSpot(TM) 64-Bit Server VM (build 25.241-b26, mixed mode)`

### My First Java Program 
1. Open any text Editor and type the below set of lines.<br/>
```
public class Hello 
{
   public static void main(String[] args) 
  {
    System.out.println("\n\n\n****************************************************");
    System.out.println("**************************Hello Java !! ******************");
    System.out.println("**********************************************************");
  } 
}
```

### Compile and Run Using Command Line interface 
```
cmd / terminal 
go to root folder where the java file is created 
use cd <dir path>
javac Hello.java
You should see the .class file created which is byte code 
java Hello
The above command print the Hello Java !! on the console.
```
