# Exceptions in Java

Exception Handling in Java is one of the effective means to handle the runtime errors so that the regular flow of the application can be preserved. Java Exception Handling is a mechanism to handle runtime errors such as ClassNotFoundException, IOException, SQLException, RemoteException, etc.

What is an Exception?
An exception is an unwanted or unexpected event, which occurs during the execution of a program
i.e at run time, that disrupts the normal flow of the program’s instructions.
When an exception occurs within a method, it creates an object.
This object is called the exception object.
It contains information about the exception such as the name and description of the exception and the state of the program when the exception occurred.

**What is an Error?** <br/>
**Error**: An Error indicates a serious problem that a reasonable application should not try to catch.

## Exception Hierarchy
<img width="1100" alt="image" src="https://user-images.githubusercontent.com/19195479/166167627-d2a4ef74-5ad1-4afe-a06f-5bb6af19d24a.png">

<img width="792" alt="image" src="https://user-images.githubusercontent.com/19195479/166168595-766d156a-025e-4fac-b01b-c357d5f8c423.png">


To fix the above program, we either need to specify a list of exceptions using throws, or we need to use a try-catch block. We have used throws in the below program. Since FileNotFoundException is a subclass of IOException, we can just specify IOException in the throws list and make the above program compiler-error-free.

Blocks & Keywords used for exception handling
**1. try**: The try block contains set of statements where an exception can occur.
```
try
{
    // statement(s) that might cause exception
} 
``` 
**2.catch** : Catch block is used to handle the uncertain condition of try block. A try block is always followed by a catch block, which handles the exception that occurs in associated try block.
```
catch
{
   // statement(s) that handle an exception
   // examples, closing a connection, closing
   // file, exiting the process after writing
   // details to a log file.
}
```
**3.throw**: Throw keyword is used to transfer control from try block to catch block.

**4.throws**: Throws keyword is used for exception handling without try & catch block. It specifies the exceptions that a method can throw to the caller and does not handle itself.

**5.finally**: It is executed after catch block. We basically use it to put some common code when there are multiple catch blocks.

https://stackify.com/best-practices-exceptions-java/

## Multiple Catch Blocks
A try block can be followed by multiple catch blocks. The syntax for multiple catch blocks looks like the following
```
try {
   // Protected code
} catch (ExceptionType1 e1) {
   // Catch block
} catch (ExceptionType2 e2) {
   // Catch block
} catch (ExceptionType3 e3) {
   // Catch block
}
```
